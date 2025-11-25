# reannounce-rtorrent

Script de reannounce para o rTorrent que anuncia novamente apenas torrents sem peers conectados ou pendentes.

## Onde ficam os arquivos
- Script: `scripts/rt-reannouce/rt-reannouce`
- Service: `systemd/rt-reannouce.service`
- Timer: `systemd/rt-reannouce.timer`

## Variáveis de ambiente necessárias
Crie `/etc/rt-reannouce.env` (lido pelo systemd) ou exporte antes de rodar o script manualmente:

```
RT_RTORRENT_RPC_URL="https://seu-host/rutorrent/plugins/httprpc/action.php"
RT_RTORRENT_USERNAME="usuario"           # opcional
RT_RTORRENT_PASSWORD="senha"             # opcional
RT_RTORRENT_TIMEOUT=30                    # opcional
```

## Passo a passo usando o layout solicitado
Diretórios fixos:
- Base: `/home/fuller/scripts/rt-reannouce/`
- Repositório clonado: `/home/fuller/scripts/rt-reannouce/reannounce-rtorrent/`

1) **Preparar o diretório e garantir o clone nesse caminho**
```bash
sudo install -d -m 755 /home/fuller/scripts/rt-reannouce
cd /home/fuller/scripts/rt-reannouce
[ -d reannounce-rtorrent ] || git clone <URL-do-repo> reannounce-rtorrent
```

2) **Garantir permissão de execução do script**
```bash
sudo chmod 755 /home/fuller/scripts/rt-reannouce/reannounce-rtorrent/scripts/rt-reannouce/rt-reannouce
```

> Caso esteja sem o repositório e precise gerar o script manualmente, crie-o exatamente em
> `/home/fuller/scripts/rt-reannouce/reannounce-rtorrent/scripts/rt-reannouce/rt-reannouce` usando o conteúdo deste repositório.

3) **Criar o arquivo de ambiente em `/etc/rt-reannouce.env`**
```bash
sudo tee /etc/rt-reannouce.env > /dev/null <<'EOF'
RT_RTORRENT_RPC_URL="https://seu-host/rutorrent/plugins/httprpc/action.php"
RT_RTORRENT_USERNAME="usuario"           # opcional
RT_RTORRENT_PASSWORD="senha"             # opcional
RT_RTORRENT_TIMEOUT=30                    # opcional
EOF
sudo chmod 600 /etc/rt-reannouce.env
```

4) **Instalar as unidades systemd a partir do repositório clonado**
```bash
cd /home/fuller/scripts/rt-reannouce/reannounce-rtorrent
sudo install -m 644 systemd/rt-reannouce.service /etc/systemd/system/
sudo install -m 644 systemd/rt-reannouce.timer /etc/systemd/system/
```

5) **Recarregar o systemd e habilitar o timer horário**
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now rt-reannouce.timer
```

6) **Testar manualmente (opcional)**
```bash
sudo systemctl start rt-reannouce.service
journalctl -u rt-reannouce.service -n 50
```

Com isso, o reannounce roda a cada hora apenas para torrents sem peers.
