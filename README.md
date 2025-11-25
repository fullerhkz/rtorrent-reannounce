# reannounce-rtorrent

Script de reannounce para rTorrent que anuncia novamente apenas torrents sem peers conectados ou pendentes.

Ele utiliza o endpoint XML-RPC do plugin `httprpc` do ruTorrent para consultar torrents e enviar `d.tracker_announce` apenas quando necessário.

## Estrutura dos arquivos

- `scripts/rt-reannouce/rt-reannouce`
- `systemd/rt-reannouce.service`
- `systemd/rt-reannouce.timer`

---

## Variáveis de Ambiente

Crie `/etc/rt-reannouce.env` com:

```
RT_RTORRENT_RPC_URL="http://127.0.0.1/rutorrent/plugins/httprpc/action.php"
RT_RTORRENT_USERNAME="SEU_USUARIO"
RT_RTORRENT_PASSWORD="SUA_SENHA"
RT_RTORRENT_TIMEOUT=30
```

O arquivo é opcional, mas recomendado. Caso não exista, o serviço ainda inicia.

---

## Como funciona

O script chama:

```
d.multicall2("", "main", "d.hash=", "d.name=", "d.peers_connected=", "d.peers_not_connected=")
```

E para cada torrent:

- Soma `peers_connected + peers_not_connected`
- Se for `0`, envia:  
  `d.tracker_announce <hash>`

Exemplo de saída:

```
Reannounced: Nome.do.Torrent...(HASH)
Finished. Reannounced 939 torrent(s) with zero peers.
```

---

## Log resumido em `~/logs/rt-reannouce.log`

Cada execução grava:

```
YYYY-MM-DD HH:MM:SS | reannounced=N
```

Exemplo:

```
2025-11-25 19:59:22 | reannounced=933
2025-11-25 20:00:30 | reannounced=915
2025-11-25 20:09:38 | reannounced=939
```

O diretório `~/logs` é criado automaticamente.

---

## Serviço systemd

Arquivo: `/etc/systemd/system/rt-reannouce.service`

```
[Unit]
Description=Reannounce rTorrent torrents with zero peers
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
User=SEU_USUARIO
EnvironmentFile=-/etc/rt-reannouce.env
WorkingDirectory=/home/SEU_USUARIO/scripts/rt-reannouce/reannounce-rtorrent
ExecStart=/home/SEU_USUARIO/scripts/rt-reannouce/reannounce-rtorrent/scripts/rt-reannouce/rt-reannouce
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

---

## Timer systemd

Arquivo: `/etc/systemd/system/rt-reannouce.timer`

```
[Unit]
Description=Run rt-reannouce every hour

[Timer]
OnCalendar=hourly
Persistent=true

[Install]
WantedBy=timers.target
```

Ativar:

```
sudo systemctl daemon-reload
sudo systemctl enable --now rt-reannouce.timer
```

---

## Alias útil

Adicione ao `~/.bash_aliases`:

```
alias rt-reannounce-log='
 echo "=== LOG DO REANNOUNCE rTorrent ===";
 LAST_LINE=$(tail -n 1 ~/logs/rt-reannouce.log 2>/dev/null);
 LAST_TS=$(echo "$LAST_LINE" | cut -d"|" -f1 | xargs);
 LAST_COUNT=$(echo "$LAST_LINE" | grep -oP "reannounced=\K\d+");
 NEXT=$(systemctl list-timers | grep rt-reannouce | awk "{print \$3, \$4, \$5, \$6, \$7}");
 echo "Última execução: $LAST_TS";
 echo "Torrents reanunciados: $LAST_COUNT";
 echo "Próxima execução: $NEXT";
'
```

Recarregar:

```
source ~/.bash_aliases
```

Exemplo de saída:

```
Última execução: 2025-11-25 20:09:38
Torrents reanunciados: 939
Próxima execução: Tue 2025-11-25 21:00:00 -03
```

---

## Licença

Livre uso.

