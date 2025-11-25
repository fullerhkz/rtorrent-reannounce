# reannounce-rtorrent

Script de reannounce para o rTorrent que anuncia novamente apenas torrents sem peers conectados ou pendentes.

## Arquivos
- `scripts/rt-reannouce/rt-reannouce`: script Python que consulta o rTorrent via XML-RPC (httprpc do ruTorrent) e reanuncia torrents sem peers.
- `systemd/rt-reannouce.service`: unidade systemd do serviço em modo *oneshot*.
- `systemd/rt-reannouce.timer`: timer systemd que executa o serviço a cada 1 hora.

## Variáveis de ambiente
Defina as credenciais e a URL no arquivo `/etc/rt-reannouce.env` (lido pelo systemd) ou exporte antes de executar o script manualmente:

```
RT_RTORRENT_RPC_URL="https://seu-host/rutorrent/plugins/httprpc/action.php"
RT_RTORRENT_USERNAME="usuario"           # opcional, se o servidor exigir autenticação HTTP
RT_RTORRENT_PASSWORD="senha"             # opcional, se o servidor exigir autenticação HTTP
RT_RTORRENT_TIMEOUT=30                    # opcional, tempo de espera em segundos
```

## Passo a passo para instalar no servidor
1. **Copie ou crie os arquivos**
   - Crie o diretório do script (com o nome `rt-reannouce`): `sudo install -d -m 755 /home/fuller/scripts/rt-reannouce`
   - Se você **possui o repositório clonado**, rode na raiz dele:
     - `sudo install -m 755 ./scripts/rt-reannouce/rt-reannouce /home/fuller/scripts/rt-reannouce/`
     - `sudo install -m 644 systemd/rt-reannouce.service /etc/systemd/system/`
     - `sudo install -m 644 systemd/rt-reannouce.timer /etc/systemd/system/`

   - Se você **não tem o repositório no servidor** (por exemplo, só copiou o README), crie os arquivos manualmente:

     ```bash
     # Script principal (em um diretório dedicado)
     sudo install -d -m 755 /home/fuller/scripts/rt-reannouce
     sudo tee /home/fuller/scripts/rt-reannouce/rt-reannouce > /dev/null <<'EOF'
     #!/usr/bin/env python3
     """
     Reannounce rTorrent torrents that currently have no peers.

     This script queries rTorrent over XML-RPC (commonly exposed via the ruTorrent
     httprpc plugin) and triggers a tracker announce for any torrent that has zero
     connected or queued peers. Connection details are supplied through environment
     variables so credentials never live in the script itself.

     Environment variables:
         RT_RTORRENT_RPC_URL   (required) Full XML-RPC endpoint, e.g.:
                                https://example.com/rutorrent/plugins/httprpc/action.php
         RT_RTORRENT_USERNAME  (optional) HTTP basic auth username.
         RT_RTORRENT_PASSWORD  (optional) HTTP basic auth password.
         RT_RTORRENT_TIMEOUT   (optional) Request timeout in seconds (default: 30).
     """

     import os
     import sys
     import xmlrpc.client
     from typing import List, Sequence, Tuple

     import requests


     class RequestsTransport:
         """XML-RPC transport that delegates HTTP calls to ``requests``.

         This keeps basic-auth credentials out of the URL while reusing a session
         across requests.
         """

         def __init__(self, session: requests.Session, timeout: float) -> None:
             self.session = session
             self.timeout = timeout

         def __call__(self, url: str, method: str, params: Sequence) -> Tuple:
             body = xmlrpc.client.dumps(params, methodname=method)
             response = self.session.post(
                 url,
                 data=body,
                 headers={"Content-Type": "text/xml"},
                 timeout=self.timeout,
             )
             response.raise_for_status()
             payload, _ = xmlrpc.client.loads(response.content)
             return payload


     def get_env(name: str, default: str = "") -> str:
         value = os.getenv(name, default)
         return value.strip()


     def build_rpc_client() -> Tuple[str, RequestsTransport]:
         rpc_url = get_env("RT_RTORRENT_RPC_URL")
         if not rpc_url:
             raise SystemExit("RT_RTORRENT_RPC_URL must be set")

         username = get_env("RT_RTORRENT_USERNAME")
         password = get_env("RT_RTORRENT_PASSWORD")
         timeout_str = get_env("RT_RTORRENT_TIMEOUT", "30")
         try:
             timeout = float(timeout_str)
         except ValueError:
             raise SystemExit("RT_RTORRENT_TIMEOUT must be a number")

         session = requests.Session()
         if username or password:
             session.auth = (username, password)

         return rpc_url, RequestsTransport(session, timeout)


     def fetch_torrents(rpc_url: str, transport: RequestsTransport) -> List[Tuple[str, str, int, int]]:
         # Call d.multicall2 to retrieve torrent information in a single request.
         result = transport(
             rpc_url,
             "d.multicall2",
             (
                 "",  # default view
                 "main",
                 "d.hash=",
                 "d.name=",
                 "d.peers_connected=",
                 "d.peers_not_connected=",
             ),
         )

         torrents: List[Tuple[str, str, int, int]] = []
         for entry in result:
             torrent_hash, name, peers_connected, peers_not_connected = entry
             torrents.append(
                 (
                     str(torrent_hash),
                     str(name),
                     int(peers_connected),
                     int(peers_not_connected),
                 )
             )
         return torrents


     def reannounce_torrent(rpc_url: str, transport: RequestsTransport, torrent_hash: str) -> None:
         transport(rpc_url, "d.tracker_announce", (torrent_hash,))


     def main() -> int:
         try:
             rpc_url, transport = build_rpc_client()
         except SystemExit as exc:
             print(exc, file=sys.stderr)
             return 1

         try:
             torrents = fetch_torrents(rpc_url, transport)
         except requests.RequestException as exc:
             print(f"Failed to reach rTorrent: {exc}", file=sys.stderr)
             return 1
         except Exception as exc:  # noqa: BLE001
             print(f"Unexpected response from rTorrent: {exc}", file=sys.stderr)
             return 1

         reannounced = 0
         for torrent_hash, name, peers_connected, peers_not_connected in torrents:
             total_peers = peers_connected + peers_not_connected
             if total_peers == 0:
                 try:
                     reannounce_torrent(rpc_url, transport, torrent_hash)
                     reannounced += 1
                     print(f"Reannounced: {name} ({torrent_hash})")
                 except requests.RequestException as exc:
                     print(f"Network error reannouncing {name}: {exc}", file=sys.stderr)
                 except Exception as exc:  # noqa: BLE001
                     print(f"Unexpected error reannouncing {name}: {exc}", file=sys.stderr)

         print(f"Finished. Reannounced {reannounced} torrent(s) with zero peers.")
         return 0


     if __name__ == "__main__":
         raise SystemExit(main())
     EOF
    sudo chmod 755 /home/fuller/scripts/rt-reannouce/rt-reannouce

     # Serviço systemd
     sudo tee /etc/systemd/system/rt-reannouce.service > /dev/null <<'EOF'
     [Unit]
     Description=Reannounce rTorrent torrents with zero peers
     After=network-online.target
     Wants=network-online.target

     [Service]
     Type=oneshot
     EnvironmentFile=/etc/rt-reannouce.env
     ExecStart=/home/fuller/scripts/rt-reannouce/rt-reannouce
     # Avoid accidental credential leaks in logs by keeping output in the journal only.
     StandardOutput=journal
     StandardError=journal

     [Install]
     WantedBy=multi-user.target
     EOF

     # Timer systemd (a cada 1h)
     sudo tee /etc/systemd/system/rt-reannouce.timer > /dev/null <<'EOF'
     [Unit]
     Description=Hourly reannounce for rTorrent torrents without peers

     [Timer]
     OnCalendar=hourly
     Persistent=true
     Unit=rt-reannouce.service

     [Install]
     WantedBy=timers.target
     EOF
     ```

2. **Configure variáveis de ambiente**
   - Edite `/etc/rt-reannouce.env` com as variáveis mostradas acima (uma por linha). Garanta permissões restritas: `sudo chmod 600 /etc/rt-reannouce.env`.

3. **Recarregue o systemd e habilite o timer**
   - `sudo systemctl daemon-reload`
   - `sudo systemctl enable --now rt-reannouce.timer`

4. **Testes manuais**
   - Execute uma rodada manual para validar credenciais: `sudo systemctl start rt-reannouce.service`
   - Verifique os logs: `journalctl -u rt-reannouce.service -n 50`

Com isso, o reannounce será disparado automaticamente a cada hora apenas para torrents sem peers.
