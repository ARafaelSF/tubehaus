# TubeHaus — teste privado no HomeLab

Esta configuração é específica para o Docker do HomeLab (`192.168.3.21`). Ela
usa o modo doméstico documentado pelo TubeHaus, com as imagens fixadas em
`2.7.0`, sem Cloudflare WARP e sem `NET_ADMIN`.

## Preparação local

Na revisão local, copie o exemplo e preencha apenas os valores necessários:

```sh
cp .env.homelab.example .env.homelab
```

O arquivo `.env.homelab` é ignorado pelo Git. Não coloque senhas, tokens ou
segredos neste repositório.

## Primeiro deploy — não executado nesta etapa

Depois da revisão e autorização explícita, no checkout do servidor:

```sh
docker compose --env-file .env.homelab \
  -f deploy/docker-compose.homelab.yml pull
docker compose --env-file .env.homelab \
  -f deploy/docker-compose.homelab.yml up -d
docker compose --env-file .env.homelab \
  -f deploy/docker-compose.homelab.yml logs tubehaus
```

Abra `http://192.168.3.21:8796` somente na rede LAN. O primeiro acesso pede o
código de configuração mostrado nos logs e depois permite concluir a escolha
de uso familiar. Não há configuração de Nginx Proxy Manager, Cloudflare Tunnel
ou Home Assistant nesta proposta.

## Atualização

Verifique primeiro uma nova versão existente no release upstream, altere as
tags de imagem em `deploy/docker-compose.homelab.yml` e valide o Compose antes
de atualizar. Um procedimento autorizado seria:

```sh
docker compose --env-file .env.homelab \
  -f deploy/docker-compose.homelab.yml pull
docker compose --env-file .env.homelab \
  -f deploy/docker-compose.homelab.yml up -d
```

## Backup e restore

O estado persistente fica exclusivamente no volume Docker
`tubehaus_homelab_data`. Antes de qualquer atualização, faça um backup do
volume usando a rotina de backup já adotada no HomeLab. Exemplos de comandos
(não executados):

```sh
docker run --rm \
  -v tubehaus_homelab_data:/data:ro \
  -v /opt/container-ops/backups:/backup \
  debian:bookworm-slim \
  tar czf /backup/tubehaus_homelab_data-$(date +%F).tar.gz -C /data .
```

Para restaurar, pare apenas esta stack, extraia um backup verificado no volume
dedicado e suba novamente a mesma stack. Nunca reutilize volumes de outro
serviço e nunca remova um volume sem confirmar o backup.

## Troubleshooting

- `address already in use`: escolha outra `TUBEHAUS_PORT`; não use 80/443.
- Página indisponível: confirme que o bind address corresponde à interface LAN
  e que o firewall permite o acesso privado.
- Primeiro acesso sem código: consulte somente `docker compose --env-file .env.homelab -f deploy/docker-compose.homelab.yml logs tubehaus`.
- Erros de YouTube: confirme que `HT_WARP=0` e `HT_PROXY` está vazio; WARP não
  faz parte deste teste inicial.
- Serviço unhealthy: consulte os logs do container e o endpoint interno de
  saúde; não reinicie outras stacks do HomeLab.
