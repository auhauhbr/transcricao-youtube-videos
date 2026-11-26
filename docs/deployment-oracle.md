# Deploy do Transcrev na Oracle Cloud

## 1. VM e Docker

Prepare uma única VM Ampere Always Free com Ubuntu 24.04 LTS ARM64, IPv4
público, acesso SSH e espaço em disco para imagens Docker e volumes. No
firewall da Oracle e da VM, permita entrada TCP em 22 (SSH), 80 (HTTP) e 443
(HTTPS). Restrinja o SSH ao seu IP quando possível. No Compose, Caddy é o
único serviço que publica portas no host.

Confirme a arquitetura com `dpkg --print-architecture` (deve retornar
`arm64`). Configure o repositório APT oficial do Docker seguindo
[as instruções para Ubuntu](https://docs.docker.com/engine/install/ubuntu/#install-using-the-apt-repository).
Depois, instale e confira as ferramentas:

```bash
sudo apt install git docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo docker version
sudo docker compose version
```

Os comandos seguintes presumem que seu usuário tem acesso ao Docker. Caso o
acesso à API do Docker exija privilégios, adicione `sudo` ao comando na função
`prod` abaixo.

## 2. Código, domínio e configuração

```bash
git clone https://github.com/auhauhbr/transcricao-youtube-videos.git
cd transcricao-youtube-videos
install -m 600 .env.production.example .env.production
```

No DNS, aponte o registro A do domínio para o IPv4 público da VM. Configure
AAAA somente se a VM tiver IPv6 público funcional. Depois, edite
`.env.production`:

- Preencha `APP_DOMAIN` com o hostname, sem protocolo ou barra.
- Use `APP_URL=https://SEU_DOMINIO`, com o mesmo hostname.
- Preencha `DB_PASSWORD` com uma senha exclusiva para este banco. Use valores
  coerentes em `DB_DATABASE` e `DB_USERNAME`.
- Mantenha `APP_DEBUG=false`, sessão em PostgreSQL com cookie seguro e
  `MAIL_MAILER=log`. Redis serve ao cache e à fila.
- Guarde o arquivo fora do Git e mantenha uma cópia privada das credenciais
  e da chave da aplicação.

Caddy obtém e renova certificados públicos quando o DNS aponta para a VM
e as portas 80 e 443 estão acessíveis. Ele encaminha o host, o protocolo e o
IP do cliente ao web. Laravel aceita esses cabeçalhos apenas do IP fixo de
Caddy na rede Docker compartilhada exclusivamente por Caddy e web. Se a
sub-rede `172.30.81.0/28` colidir com uma rede existente, ajuste `subnet`,
`ip_range` e o IP fixo de Caddy no Compose. Mantenha o IP fixo fora do
intervalo de atribuição dinâmica. [HTTPS automático do Caddy](https://caddyserver.com/docs/automatic-https)

Use esta função a partir da raiz do projeto em cada sessão de operação:

```bash
prod() {
    docker compose --env-file .env.production -f docker-compose.production.yml "$@"
}
prod config --quiet
prod build
```

## 3. Chave e primeira inicialização

Com `APP_KEY=` ainda vazia e a imagem web já construída, execute em uma
sessão privada, com o rastreamento de comandos desativado. O comando grava
a chave diretamente em `.env.production` sem imprimi-la no terminal.

```bash
grep -qx 'APP_KEY=' .env.production &&
    transcrev_app_key="$(prod run --rm --no-deps -T web php artisan key:generate --show --no-ansi)" &&
    printf 's|^APP_KEY=$|APP_KEY=%s|\n' "$transcrev_app_key" | sed -i -f - .env.production
unset transcrev_app_key
grep -q '^APP_KEY=base64:' .env.production
```

Preserve essa chave entre atualizações e restaurações. Com a chave confirmada,
inicie o banco e Redis, aplique as migrations em um container temporário e
suba a stack:

```bash
prod up -d --wait postgres redis
prod run --rm --no-deps -T web php artisan migrate --force
prod up -d --wait
```

Com a stack já em execução, a forma manual equivalente é
`prod exec web php artisan migrate --force`. As migrations são uma etapa
explícita de operação.

## 4. Healthcheck, logs, cache e worker

```bash
prod ps
curl -fsS -o /dev/null -w '%{http_code}\n' https://SEU_DOMINIO/up
prod logs --tail 100 caddy web worker postgres redis
prod logs -f worker
```

`/up` deve retornar HTTP 200. O healthcheck do web consulta a mesma rota
internamente. PostgreSQL e Redis têm verificações próprias. O worker roda
como `www-data`, consome `transcripts,default` por Redis e executa o
`yt-dlp` com Python e Node. Web apenas despacha a extração. Ela depende da
disponibilidade do YouTube para a VM.

O fluxo padrão usa as configurações em tempo de execução. Se quiser
pré-compilar rotas e views, faça isso no web após cada recriação:

```bash
prod exec --user www-data web php artisan route:cache
prod exec --user www-data web php artisan view:cache
```

`config:cache` é dispensável. Ele gravaria os valores do ambiente, inclusive
segredos, no cache individual de cada container.

## 5. Login social

O cadastro e o login por e-mail e senha funcionam sem confirmação por e-mail.
Para habilitar Google OAuth, registre manualmente o callback
`https://SEU_DOMINIO/auth/google/callback` no Google Cloud. Em
`.env.production`, preencha `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` e
`GOOGLE_REDIRECT_URI` com esse callback exato. Execute
`prod up -d --wait web worker` para aplicar a configuração.

Para Microsoft, configure `MICROSOFT_CLIENT_ID`, `MICROSOFT_CLIENT_SECRET`,
`MICROSOFT_REDIRECT_URI=https://SEU_DOMINIO/auth/microsoft/callback` e
`MICROSOFT_TENANT_ID` conforme o registro do aplicativo. O botão aparece
quando o provedor está configurado.

## 6. Atualizações

Faça um backup antes de atualizar. Para migrations compatíveis com a
versão que está no ar, compile a nova imagem com os serviços atuais em
execução e aplique as migrations antes de recriar web e worker:

```bash
git pull --ff-only
prod build
prod up -d --wait postgres redis
prod run --rm --no-deps -T web php artisan migrate --force
prod up -d --wait
curl -fsS https://SEU_DOMINIO/up > /dev/null
prod ps
```

Se a migration for incompatível com a versão antiga, pare
`caddy web worker` depois do build e antes da migration. Se a migration
falhar, resolva a falha antes de recriar a aplicação. Alterações no conteúdo
do Caddyfile podem ser aplicadas com
`prod exec caddy caddy reload --config /etc/caddy/Caddyfile --adapter caddyfile`.

## 7. Persistência, backup e restore

O PostgreSQL guarda os dados de aplicação e sessões no volume
`postgres_data`. Redis usa `redis_data` com AOF para persistência da fila
e do cache. Caddy guarda certificados e estado em `caddy_data` e
`caddy_config`. O web e o worker usam diretórios locais graváveis por
`www-data` para arquivos transitórios. Documentos e transcrições são
persistidos no banco, e as extrações usam temporários do worker.

Para salvar um dump manual fora do repositório, com acesso restrito ao
seu usuário:

```bash
umask 077
mkdir -p "$HOME/transcrev-backups"
dump="$HOME/transcrev-backups/transcrev-$(date -u +%Y%m%dT%H%M%SZ).dump"
prod exec -T postgres sh -ec 'exec pg_dump -Fc -U "$POSTGRES_USER" -d "$POSTGRES_DB"' > "$dump"
```

Para restaurar, verifique que o dump e o ambiente de destino são os
corretos. Faça um backup do estado atual e pare os consumidores antes de
repor os objetos do dump. A restauração abaixo substitui os objetos
presentes no backup, em uma transação, no banco configurado.

```bash
prod stop caddy web worker
prod up -d --wait postgres redis
prod exec -T postgres sh -ec 'exec pg_restore --clean --if-exists --single-transaction --exit-on-error --no-owner -U "$POSTGRES_USER" -d "$POSTGRES_DB"' < "$dump"
prod run --rm --no-deps -T web php artisan migrate --force
prod up -d --wait
```

O dump cobre o banco. Ao voltar para um ponto anterior, confira a fila Redis
antes de iniciar o worker, pois jobs pendentes podem referenciar dados
posteriores ao dump.

## 8. Parar ou reiniciar

```bash
prod stop
prod up -d --wait
prod restart
prod down
```

`stop` mantém containers e volumes. `down` remove os containers e redes da
stack e preserva os volumes nomeados. Reserve `down --volumes` para quando
quiser apagar também os dados.
