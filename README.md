# reannounce-rtorrent

Script de reannounce para rTorrent que anuncia novamente apenas torrents sem peers conectados ou pendentes **para um tracker específico**.

Ele utiliza o endpoint XML-RPC do plugin `httprpc` do ruTorrent para consultar torrents e enviar `d.tracker_announce` somente quando o tracker alvo corresponde ao filtro configurado.

## Estrutura dos arquivos

- `scripts/rt-reannouce/rt-reannouce`
- `systemd/rt-reannouce.service`
- `systemd/rt-reannouce.timer`

---

## Variáveis de Ambiente

Crie `/etc/rt-reannouce.env` com, por exemplo:

```
RT_RTORRENT_RPC_URL="http://127.0.0.1/rutorrent/plugins/httprpc/action.php"
RT_RTORRENT_USERNAME="SEU_USUARIO"
RT_RTORRENT_PASSWORD="SUA_SENHA"
RT_RTORRENT_TIMEOUT=30
RT_TRACKER_FILTER="bj-share"
```

O arquivo é opcional, mas recomendado. Caso não exista, o serviço ainda inicia.

### O que cada variável faz

- `RT_RTORRENT_RPC_URL`: URL completa do endpoint XML-RPC (ex.: `https://seu.dominio/rutorrent/plugins/httprpc/action.php`). **Obrigatório.**
- `RT_RTORRENT_USERNAME`: usuário para HTTP basic auth, se necessário. Opcional.
- `RT_RTORRENT_PASSWORD`: senha para HTTP basic auth, se necessário. Opcional.
- `RT_RTORRENT_TIMEOUT`: timeout das requisições, em segundos (padrão: `30`). Opcional.
- `RT_TRACKER_FILTER`: substring usada para filtrar as URLs dos trackers (case-insensitive). Se estiver vazia ou não for definida, o script assume o valor padrão `"bj-share"`.

---

## Como funciona

1. O script chama:

    ```
    d.multicall2("", "main", "d.hash=", "d.name=", "d.peers_connected=", "d.peers_not_connected=")
    ```

2. Ele considera **somente torrents sem peers** (`peers_connected + peers_not_connected == 0`).
3. Para cada torrent elegível, busca todas as URLs de tracker com:

    ```
    t.multicall(<hash>, "", "t.url=")
    ```

4. Apenas reanuncia quando **pelo menos uma URL de tracker contém** a substring configurada em `RT_TRACKER_FILTER` (padrão: `bj-share`).
5. O reannounce é feito com:

    ```
    d.tracker_announce <hash>
    ```

---

## Log detalhado em `~/.config/rt-reannouce/rt-reannouce.log`

Cada execução grava uma linha no formato:

```
YYYY-MM-DD HH:MM:SS | tracker=<valor-de-RT_TRACKER_FILTER-ou-default> | reannounced=<quantidade>
```

Exemplo:

```
2025-11-25 20:21:15 | tracker=bj-share | reannounced=715
```

O diretório `~/.config/rt-reannouce` é criado automaticamente.

---

## Serviço systemd

Arquivo: `/etc/systemd/system/rt-reannouce.service`

```
[Unit]
Description=Reannounce rTorrent torrents with zero peers for a tracker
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

## Timer systemd (a cada 30 minutos)

Arquivo: `/etc/systemd/system/rt-reannouce.timer`

```
[Unit]
Description=Reannounce rTorrent torrents without peers every 30 minutes

[Timer]
OnBootSec=5min
OnUnitActiveSec=30min
Unit=rt-reannouce.service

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
    echo
    echo -e "\033[1;36m=== LOG DO REANNOUNCE rTorrent ===\033[0m"
    LOG_FILE="$HOME/.config/rt-reannouce/rt-reannouce.log"

    if [[ ! -f "$LOG_FILE" ]]; then
        echo "Nenhuma execução registrada ainda."
    else
        last_line=$(tail -n 1 "$LOG_FILE")

        # 1) Timestamp: tudo antes do primeiro "|"
        last_time=$(echo "$last_line" | cut -d"|" -f1 | sed "s/^ *//;s/ *$//")

        # 2) Tracker: o que vier depois de tracker= até antes do próximo "|"
        last_tracker=$(echo "$last_line" | sed -n "s/.*tracker=\([^|]*\).*/\1/p" | sed "s/^ *//;s/ *$//")

        # 3) Quantidade: depois de reannounced=
        last_count=$(echo "$last_line" | sed -n "s/.*reannounced=\([0-9]\+\).*/\1/p")

        echo "Última execução: $last_time"
        echo -e "Tracker: \033[1;35m$last_tracker\033[0m"
        echo -e "Torrents reanunciados: \033[1;33m$last_count\033[0m"
    fi

    echo -n "Próxima execução: "
    systemctl list-timers rt-reannouce.timer --no-pager 2>/dev/null | awk "NR==2"
    echo
'
```

Esse alias mostra:

- A última execução do script de reannounce.
- O tracker alvo usado na execução.
- O número de torrents reanunciados.
- A próxima execução programada pelo timer systemd (agora a cada **30 minutos**).

Usa cores ANSI: título em azul claro, tracker em magenta e quantidade de torrents em amarelo.

Recarregar:

```
source ~/.bash_aliases
```

---

## Licença

Livre uso.
