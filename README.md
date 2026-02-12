# reannounce-rtorrent

![Python](https://img.shields.io/badge/python-3.10+-blue)
![License](https://img.shields.io/badge/license-MIT-blue)
![Platform](https://img.shields.io/badge/platform-linux-lightgrey)

Script de reannounce para rTorrent que **reanuncia somente torrents sem peers** para um tracker específico, definido via variável de ambiente. Ele conversa com o rTorrent pelo endpoint XML-RPC (plugin `httprpc` do ruTorrent), consulta os torrents e chama `d.tracker_announce` apenas quando o tracker corresponde ao filtro configurado.

> [!IMPORTANT]
> A variável `RT_TRACKER_FILTER` deve ser configurada com o nome do seu tracker antes de usar o script. O valor padrão `NOME_DO_TRACKER` é apenas um placeholder e **deve ser substituído**.

## Visão geral

- **Alvo:** torrents com `peers_connected + peers_not_connected == 0`.
- **Filtro:** só reanuncia se alguma URL de tracker contiver a substring de `RT_TRACKER_FILTER` (comparação case-insensitive).
- **Chamada ao rTorrent:**
  - Lista torrents com `d.multicall2`.
  - Busca os trackers de cada torrent com `t.multicall`.
  - Reanuncia com `d.tracker_announce`.
- **Log:** cada execução adiciona uma linha em `~/.config/rt-reannouce/rt-reannouce.log`.

## Como funciona

```mermaid
flowchart TD
    A[Início] --> B[Carregar variáveis de ambiente]
    B --> C[Conectar ao rTorrent via XML-RPC]
    C --> D{Conexão OK?}
    D -->|Não| E[Erro: falha na conexão]
    D -->|Sim| F["Buscar torrents com d.multicall2"]
    F --> G["Filtrar: peers_connected + peers_not_connected == 0"]
    G --> H[Para cada torrent elegível]
    H --> I["Buscar URLs de tracker via t.multicall"]
    I --> J{URL contém RT_TRACKER_FILTER?}
    J -->|Não| K[Pular torrent]
    J -->|Sim| L["Executar d.tracker_announce"]
    K --> M{Mais torrents?}
    L --> M
    M -->|Sim| H
    M -->|Não| N[Gravar log + resumo]
    N --> O[Fim]
```

## Estrutura dos arquivos

```
├── scripts/rt-reannouce/rt-reannouce    ← script Python principal
├── systemd/rt-reannouce.service         ← unit systemd (oneshot)
├── systemd/rt-reannouce.timer           ← timer systemd (hourly)
└── README.md
```

---

## Requisitos

- **Debian/Ubuntu** (ou qualquer distribuição Linux com systemd)
- **Python 3.10+** (o script usa `list[str]` e `str | None`, incompatíveis com versões anteriores)
- Biblioteca `requests` para Python
- rTorrent exposto via XML-RPC (plugin `httprpc` do ruTorrent)
- Permissão para executar scripts e registrar serviços systemd

### Instalar dependências

```bash
sudo apt update
sudo apt install -y python3 python3-pip
python3 --version
python3 -m pip install --user requests
```

---

## Instalação passo a passo

### 1. Clonar e posicionar o projeto

```bash
git clone https://github.com/fullerhkz/rtorrent-reannounce.git
cd rtorrent-reannounce
chmod +x scripts/rt-reannouce/rt-reannouce
```

### 2. Configurar variáveis de ambiente

Crie `/etc/rt-reannouce.env` contendo:

```bash
umask 077
tee /etc/rt-reannouce.env >/dev/null <<'EOF'
RT_RTORRENT_RPC_URL="http://127.0.0.1/rutorrent/plugins/httprpc/action.php"
RT_RTORRENT_USERNAME="SEU_USUARIO"
RT_RTORRENT_PASSWORD="SUA_SENHA"
RT_RTORRENT_TIMEOUT=30
RT_TRACKER_FILTER="NOME_DO_TRACKER"
EOF
```

> [!CAUTION]
> **Substitua `NOME_DO_TRACKER`** pelo trecho identificador da URL do seu tracker (ex.: `meu-tracker`). O script não funcionará corretamente com o valor padrão.

O `umask 077` garante que o arquivo seja criado com permissões `-rw-------` (0600), evitando que outros usuários locais leiam as credenciais.

### 3. Instalar as units systemd

```bash
sudo cp systemd/rt-reannouce.service /etc/systemd/system/
sudo cp systemd/rt-reannouce.timer /etc/systemd/system/
```

Ajuste no `.service` os campos `WorkingDirectory`, `ExecStart` e `User` conforme o caminho onde você clonou o repositório e o usuário que deve executar.

### 4. Recarregar systemd e habilitar o timer

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now rt-reannouce.timer
```

---

## Variáveis de ambiente

| Variável | Padrão | Obrigatória | Descrição |
|----------|--------|:-----------:|-----------|
| `RT_RTORRENT_RPC_URL` | *(vazio)* | **Sim** | URL completa do endpoint XML-RPC do rTorrent |
| `RT_RTORRENT_USERNAME` | *(vazio)* | Não | Usuário para HTTP basic auth |
| `RT_RTORRENT_PASSWORD` | *(vazio)* | Não | Senha para HTTP basic auth |
| `RT_RTORRENT_TIMEOUT` | `30` | Não | Timeout das requisições em segundos |
| `RT_TRACKER_FILTER` | `NOME_DO_TRACKER` | **Sim** | Substring para filtrar URLs de tracker (case-insensitive) |

> [!WARNING]
> `RT_TRACKER_FILTER` deve ser alterado obrigatoriamente. O valor padrão é um placeholder. Substitua pelo trecho que identifica a URL do seu tracker.

---

## Configuração com systemd

### Arquivos de ambiente: `.env` vs `/etc/rt-reannouce.env`

- **Execução manual**: carregue as variáveis e execute:
  ```bash
  set -a
  source /etc/rt-reannouce.env
  set +a
  ./scripts/rt-reannouce/rt-reannouce
  ```
- **Execução via systemd**: o service usa `EnvironmentFile=-/etc/rt-reannouce.env` (sem `export`, apenas `VAR=VAL`).

### Serviço systemd (template)

O arquivo `systemd/rt-reannouce.service` deste repositório:

```ini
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

> Substitua `SEU_USUARIO` pelo seu nome de usuário e ajuste os paths conforme onde clonou o repositório.

### Timer systemd (template)

O arquivo `systemd/rt-reannouce.timer`:

```ini
[Unit]
Description=Hourly reannounce for rTorrent torrents without peers

[Timer]
OnCalendar=hourly
Persistent=true
Unit=rt-reannouce.service

[Install]
WantedBy=timers.target
```

### Ativar e validar

```bash
# Recarregar systemd
sudo systemctl daemon-reload

# Habilitar e iniciar o timer
sudo systemctl enable --now rt-reannouce.timer

# Testar o serviço manualmente
sudo systemctl start rt-reannouce.service
sudo systemctl status rt-reannouce.service

# Verificar timer
systemctl list-timers | grep rt-reannouce
```

---

## Exemplo de saída

```
[INFO] Connecting to rTorrent XML-RPC at http://127.0.0.1/rutorrent/plugins/httprpc/action.php (timeout=30s, tracker_filter='meu-tracker')
[INFO] Found 42 torrents with zero peers.
[INFO] Reannouncing ABC123... | Ubuntu.24.04.Server.ISO | trackers=https://tracker.exemplo.com/announce
[INFO] Reannouncing DEF456... | Debian.12.DVD.ISO | trackers=https://tracker.exemplo.com/announce
[INFO] Done. Reannounced 2 torrents for tracker filter 'meu-tracker'.
```

### Códigos de saída

| Código | Significado |
|--------|-------------|
| `0` | Execução bem-sucedida ou nada a fazer |
| `1` | Variáveis obrigatórias ou dependências ausentes (`RT_RTORRENT_RPC_URL` / `requests`) |

---

## Log detalhado

- **Caminho:** `~/.config/rt-reannouce/rt-reannouce.log`
- **Formato:**

```
YYYY-MM-DD HH:MM:SS | tracker=<valor-de-RT_TRACKER_FILTER> | reannounced=<quantidade>
```

Exemplo:

```
2025-11-25 20:21:15 | tracker=meu-tracker | reannounced=715
```

O diretório `~/.config/rt-reannouce` é criado automaticamente, se necessário.

---

## Segurança

| Camada | Mecanismo | Detalhes |
|--------|-----------|----------|
| **Credenciais** | Arquivo `.env` externo | Credenciais ficam fora do script, em `/etc/rt-reannouce.env` com permissão `0600` |
| **Rede** | Conexão local | Pode usar `127.0.0.1` para evitar exposição externa |
| **Sessão HTTP** | `requests.Session` | Conexão reutilizada com basic auth |
| **Variáveis obrigatórias** | Validação no início | Script aborta se `RT_RTORRENT_RPC_URL` não estiver definida |

### Recomendações

- Crie o `.env` com `umask 077` para permissões `0600`
- Nunca coloque credenciais diretamente no script
- Use `127.0.0.1` sempre que possível

---

## Solução de problemas

| Problema | Causa | Solução |
|----------|-------|---------|
| `RT_RTORRENT_RPC_URL is not set` | Variável não configurada | Defina no `.env` ou export manual |
| `SyntaxError` ao iniciar | Python < 3.10 | Atualize para Python 3.10+: `python3 --version` |
| `requests` não encontrado | Biblioteca não instalada | `python3 -m pip install --user requests` |
| Falha de conexão HTTP | URL ou porta incorreta | Verifique `RT_RTORRENT_RPC_URL` e teste com `curl` |
| `NOME_DO_TRACKER` nos logs | Placeholder não substituído | Edite `/etc/rt-reannouce.env` e substitua `RT_TRACKER_FILTER` |
| Nenhum torrent reanunciado | Todos têm peers ou filtro incorreto | Verifique `RT_TRACKER_FILTER` e se há torrents sem peers |

### Debug manual

```bash
# Testar conectividade XML-RPC
curl -u "SEU_USUARIO:SUA_SENHA" \
  "http://127.0.0.1/rutorrent/plugins/httprpc/action.php"

# Verificar logs do systemd
journalctl -u rt-reannouce.service -n 20 --no-pager

# Ver log do script
tail -n 20 ~/.config/rt-reannouce/rt-reannouce.log
```

---

## Alias útil para consultar o log

Adicione ao `~/.bash_aliases`:

```bash
alias rt-reannounce-log='
    echo
    echo -e "\033[1;36m=== LOG DO REANNOUNCE rTorrent ===\033[0m"
    LOG_FILE="$HOME/.config/rt-reannouce/rt-reannouce.log"

    if [[ ! -f "$LOG_FILE" ]]; then
        echo "Nenhuma execução registrada ainda."
    else
        last_line=$(tail -n 1 "$LOG_FILE")

        last_time=$(echo "$last_line" | cut -d"|" -f1 | sed "s/^ *//;s/ *$//")
        last_tracker=$(echo "$last_line" | sed -n "s/.*tracker=\([^|]*\).*/\1/p" | sed "s/^ *//;s/ *$//")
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

Recarregue:

```bash
source ~/.bash_aliases
```

---

## Desinstalação

```bash
# 1. Parar e desabilitar o timer e serviço
sudo systemctl disable --now rt-reannouce.timer
sudo systemctl stop rt-reannouce.service

# 2. Remover units do systemd
sudo rm /etc/systemd/system/rt-reannouce.service
sudo rm /etc/systemd/system/rt-reannouce.timer
sudo systemctl daemon-reload

# 3. Remover script e configuração
rm -rf /caminho/para/rtorrent-reannounce
sudo rm -f /etc/rt-reannouce.env

# 4. Remover logs
rm -rf ~/.config/rt-reannouce
```

---

## Licença

MIT License — use e modifique livremente.
