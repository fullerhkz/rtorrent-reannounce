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
sudo chown -R fuller:fuller /home/fuller/scripts/rt-reannouce
cd /home/fuller/scripts/rt-reannouce
[ -d reannounce-rtorrent ] || sudo -u fuller git clone <URL-do-repo> reannounce-rtorrent
```

2) **Garantir propriedade do script para o usuário `fuller` e permissão de execução**
```bash
sudo chown fuller:fuller /home/fuller/scripts/rt-reannouce/reannounce-rtorrent/scripts/rt-reannouce/rt-reannouce
sudo chmod 755 /home/fuller/scripts/rt-reannouce/reannounce-rtorrent/scripts/rt-reannouce/rt-reannouce
```

> Caso esteja sem o repositório e precise gerar o script manualmente, crie-o exatamente em
> `/home/fuller/scripts/rt-reannouce/reannounce-rtorrent/scripts/rt-reannouce/rt-reannouce` com o usuário `fuller` (ex.: `sudo -u fuller tee ...`) e finalize com `chown fuller:fuller` e `chmod 755`.

3) **Criar o arquivo de ambiente em `/etc/rt-reannouce.env` (requerido para o serviço rodar)**
```bash
sudo tee /etc/rt-reannouce.env > /dev/null <<'EOF'
RT_RTORRENT_RPC_URL="https://seu-host/rutorrent/plugins/httprpc/action.php"
RT_RTORRENT_USERNAME="usuario"           # opcional
RT_RTORRENT_PASSWORD="senha"             # opcional
RT_RTORRENT_TIMEOUT=30                    # opcional
EOF
sudo chmod 600 /etc/rt-reannouce.env
```
O unit agora roda como usuário `fuller`, então garanta que ele tenha permissão de leitura nesse arquivo. Se você precisar testar antes de
criar o env file, o serviço ainda sobe e mostrará no journal o erro de variável obrigatória faltando.

4) **Instalar as unidades systemd a partir do repositório clonado**
```bash
cd /home/fuller/scripts/rt-reannouce/reannounce-rtorrent
sudo install -m 644 systemd/rt-reannouce.service /etc/systemd/system/
sudo install -m 644 systemd/rt-reannouce.timer /etc/systemd/system/
```

Como o serviço executa como `fuller`, essas unidades podem ficar no `/etc/systemd/system/` sem alterar o usuário padrão do systemd.

5) **Recarregar o systemd e habilitar o timer horário**
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now rt-reannouce.timer
```

6) **Testar manualmente (opcional)**
```bash
sudo systemctl start rt-reannouce.service
sudo journalctl -u rt-reannouce.service -n 50
```

Com isso, o reannounce roda a cada hora apenas para torrents sem peers.

## Atualizar este checkout com a versão do GitHub
Caso este diretório local não tenha o repositório remoto configurado (por exemplo, `git remote -v` não mostra `origin`), adicione o remoto e puxe as alterações que você já subiu no GitHub:

```bash
cd /home/fuller/scripts/rt-reannouce/reannounce-rtorrent
# configure o remoto apenas uma vez (substitua pela URL correta do seu GitHub)
git remote add origin <URL-do-seu-repo>

# baixar e incorporar as alterações publicadas
git fetch origin
git merge origin/main   # ou o branch que você usa
```

Depois de atualizado, você pode reinstalar as unidades systemd se houver mudanças nelas:

```bash
sudo install -m 644 systemd/rt-reannouce.service /etc/systemd/system/
sudo install -m 644 systemd/rt-reannouce.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl restart rt-reannouce.timer
```
