# reannounce-rtorrent

Script de reannounce para rTorrent que **reanuncia somente torrents sem peers** para um tracker específico, definido via variável de ambiente. Ele conversa com o rTorrent pelo endpoint XML-RPC (plugin `httprpc` do ruTorrent), consulta os torrents e chama `d.tracker_announce` apenas quando o tracker corresponde ao filtro configurado.

## Visão geral

- Alvo: torrents com `peers_connected + peers_not_connected == 0`.
- Filtro: só reanuncia se alguma URL de tracker contiver a substring de `RT_TRACKER_FILTER` (comparação case-insensitive). Se estiver vazia/não definida, o padrão é `bj-share`.
- Chamada ao rTorrent:
  - Lista torrents com `d.multicall2`.
  - Busca os trackers de cada torrent com `t.multicall`.
  - Reanuncia com `d.tracker_announce`.
- Log: cada execução adiciona uma linha em `~/.config/rt-reannouce/rt-reannouce.log`.

## Estrutura dos arquivos

- `scripts/rt-reannouce/rt-reannouce`
- `systemd/rt-reannouce.service`
- `systemd/rt-reannouce.timer`

---

## Instalação passo a passo

1) **Pré-requisitos**
   - Python **3.10+** com o módulo `requests` instalado (ex.: `python3 -m pip install requests`).
   - rTorrent exposto via XML-RPC (plugin `httprpc` do ruTorrent).
   - Justificativa do requisito 3.10+: o script usa anotações de tipo com `list[str]` e o operador `str | None`, que são válidos apenas a partir do Python 3.10. Em versões 3.8/3.9 o serviço falhará com `SyntaxError` antes mesmo de contatar o rTorrent.

   Comandos sugeridos:

   ```bash
   python3 --version
   python3 -m pip install --user requests
   ```

2) **Clonar e posicionar o projeto**
   - Baixe este repositório em um diretório acessível pelo usuário que executará o serviço, por exemplo:

```bash
git clone https://github.com/fullerhkz/reannounce-rtorrent.git
cd reannounce-rtorrent
chmod +x scripts/rt-reannouce/rt-reannouce
```

3) **Configurar variáveis de ambiente**
   - Crie `/etc/rt-reannouce.env` (opcional, porém recomendado) contendo:

```ini
RT_RTORRENT_RPC_URL="http://127.0.0.1/rutorrent/plugins/httprpc/action.php"
RT_RTORRENT_USERNAME="SEU_USUARIO"
RT_RTORRENT_PASSWORD="SUA_SENHA"
RT_RTORRENT_TIMEOUT=30
RT_TRACKER_FILTER="bj-share"
```

   - O serviço carrega esse arquivo se existir, mas também funciona se você exportar as variáveis no ambiente.

   Comando sugerido para criar o arquivo **executando como o mesmo usuário que roda o rTorrent** (não use `sudo` diretamente; o root já consegue ler o arquivo):

   ```bash
   umask 077
   tee /etc/rt-reannouce.env >/dev/null <<'EOF'
   RT_RTORRENT_RPC_URL="http://127.0.0.1/rutorrent/plugins/httprpc/action.php"
   RT_RTORRENT_USERNAME="SEU_USUARIO"
   RT_RTORRENT_PASSWORD="SUA_SENHA"
   RT_RTORRENT_TIMEOUT=30
   RT_TRACKER_FILTER="bj-share"
   EOF
   ```

   O `umask 077` garante que o arquivo seja criado com permissões `-rw-------` (0600), evitando que outros usuários locais leiam as credenciais.

4) **Instalar as units systemd**
   - Copie ou crie links das units para `/etc/systemd/system/`:

```bash
sudo cp systemd/rt-reannouce.service /etc/systemd/system/
sudo cp systemd/rt-reannouce.timer /etc/systemd/system/
```

   - Ajuste no service (`WorkingDirectory` e `ExecStart`) o caminho onde você clonou o repositório e o usuário que deve executar.

5) **Recarregar systemd e habilitar o timer**

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now rt-reannouce.timer
```

Pronto: o serviço rodará a cada 30 minutos e seguirá o comportamento descrito abaixo.

---

## Configuração por variáveis de ambiente

### Referência rápida das variáveis

- `RT_RTORRENT_RPC_URL` (obrigatório): URL completa do endpoint XML-RPC. Ex.: `https://seu.dominio/rutorrent/plugins/httprpc/action.php`.
- `RT_RTORRENT_USERNAME` (opcional): usuário para HTTP basic auth.
- `RT_RTORRENT_PASSWORD` (opcional): senha para HTTP basic auth.
- `RT_RTORRENT_TIMEOUT` (opcional): timeout das requisições, em segundos (padrão: `30`).
- `RT_TRACKER_FILTER` (opcional): substring para filtrar URLs de tracker (case-insensitive). Se vazia ou ausente, o script usa `"bj-share"` como padrão.

Exemplo consolidado (via arquivo ou export):

```ini
RT_RTORRENT_RPC_URL="http://127.0.0.1/rutorrent/plugins/httprpc/action.php"
RT_RTORRENT_USERNAME="SEU_USUARIO"
RT_RTORRENT_PASSWORD="SUA_SENHA"
RT_RTORRENT_TIMEOUT=30
RT_TRACKER_FILTER="bj-share"
```

---

## Fluxo de execução do script

1. Consulta todos os torrents com `d.multicall2` para obter hash, nome e contagens de peers.
2. Seleciona apenas os torrents com `peers_connected + peers_not_connected == 0`.
3. Para cada torrent elegível, busca todas as URLs de tracker via `t.multicall`.
4. Reanuncia somente se pelo menos uma das URLs conter a substring configurada em `RT_TRACKER_FILTER` (padrão: `bj-share`).
5. Executa `d.tracker_announce` para cada torrent que passa no filtro.
6. Registra no log quantos torrents foram reanunciados e qual tracker foi alvo.

---

## Log detalhado

- Caminho: `~/.config/rt-reannouce/rt-reannouce.log`
- Formato de cada linha:

```
YYYY-MM-DD HH:MM:SS | tracker=<valor-de-RT_TRACKER_FILTER-ou-default> | reannounced=<quantidade>
```

Exemplo:

```
2025-11-25 20:21:15 | tracker=bj-share | reannounced=715
```

O diretório `~/.config/rt-reannouce` é criado automaticamente, se necessário.

---

## Serviço systemd

Exemplo de unit em `/etc/systemd/system/rt-reannouce.service`:

```
[Unit]
Description=Reannounce rTorrent torrents com zero peers para um tracker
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

Exemplo de timer em `/etc/systemd/system/rt-reannouce.timer`:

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

Para ativar:

```
sudo systemctl daemon-reload
sudo systemctl enable --now rt-reannouce.timer
```

---

## Alias útil para consultar o log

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
- A próxima execução programada pelo timer systemd (a cada **30 minutos**).

Usa cores ANSI: título em azul claro, tracker em magenta e quantidade de torrents em amarelo.

Após salvar, recarregue o arquivo de aliases:

```
source ~/.bash_aliases
```

---

## Licença

Livre uso.
