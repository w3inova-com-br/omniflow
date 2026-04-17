# Chatwoot — Workflows

## Pré-requisitos

- Ruby 3.4.4 configurado, idealmente via rbenv
- Bundler compatível com a versão do Ruby
- Node.js 24.x
- pnpm 10.x
- PostgreSQL 16
- Redis
- Opcional para desenvolvimento local completo: Docker/Docker Compose e MailHog

## Setup de Desenvolvimento

```bash
git clone <repo>
cd chatwoot
rbenv install $(cat .ruby-version)
eval "$(rbenv init -)"
bundle install
pnpm install
cp .env.example .env
bundle exec rails db:create db:migrate db:seed
pnpm dev
```

Alternativas de execução local:

```bash
overmind start -f ./Procfile.dev
# ou
pnpm dev
# ou, com Docker
docker compose up
```

## O que sobe em desenvolvimento

Procfile.dev inicia:
- backend: bin/rails s -p 3000
- worker: dotenv bundle exec sidekiq -C config/sidekiq.yml
- vite: bin/vite dev

docker-compose.yaml sobe:
- rails
- sidekiq
- vite
- postgres (pgvector/pg16)
- redis
- mailhog

## Variáveis de Ambiente Principais

| Variável | Obrigatória | Descrição | Exemplo |
|----------|------------|-----------|---------|
| SECRET_KEY_BASE | Sim | chave de integridade de cookies e app | hex longo |
| FRONTEND_URL | Sim | URL base usada por app e links | http://0.0.0.0:3000 |
| RAILS_ENV | Sim | ambiente Rails | development |
| POSTGRES_HOST | Sim | host do banco | postgres |
| POSTGRES_USERNAME | Sim | usuário do banco | postgres |
| POSTGRES_PASSWORD | Depende | senha do banco | vazio em dev |
| REDIS_URL | Sim | conexão Redis | redis://redis:6379 |
| REDIS_PASSWORD | Depende | senha Redis | vazio em dev |
| MAILER_SENDER_EMAIL | Recomendado | remetente padrão | Chatwoot <accounts@chatwoot.com> |
| SMTP_ADDRESS | Depende | SMTP de saída | mailhog ou servidor real |
| ACTIVE_STORAGE_SERVICE | Sim | storage local/cloud | local |
| ENABLE_ACCOUNT_SIGNUP | Depende | habilita criação de contas | false |
| FORCE_SSL | Depende | forçar SSL | false |
| CW_API_ONLY_SERVER | Opcional | desabilita dashboard e serve só API | false |
| LOG_LEVEL | Recomendado | nível de log | info |
| ENABLE_PUSH_RELAY_SERVER | Opcional | relay para mobile oficial | true |
| STRIPE_SECRET_KEY | Opcional | billing | valor secreto |
| SENTRY_DSN | Opcional | observabilidade | DSN |

## Scripts Disponíveis

### package.json

| Script | Descrição |
|--------|-----------|
| pnpm dev | sobe o stack de desenvolvimento com Overmind |
| pnpm start:dev | inicia Foreman com Procfile.dev |
| pnpm start:test | inicia Procfile.test |
| pnpm eslint | lint JS/Vue |
| pnpm eslint:fix | corrige lint JS/Vue |
| pnpm test | testes frontend |
| pnpm test:watch | testes frontend em watch |
| pnpm test:coverage | cobertura frontend |
| pnpm ruby:prettier | executa rubocop -a |
| pnpm build:sdk | build do SDK/widget |
| pnpm story:dev | Histoire local |
| pnpm story:build | build de stories |
| pnpm sync:i18n | sincronização i18n |

### Makefile

| Alvo | Descrição |
|------|-----------|
| make setup | instala bundler, bundle e pnpm |
| make db_create | cria DB |
| make db_migrate | roda migrações |
| make db_seed | roda seeds |
| make db_reset | reset do DB |
| make db | prepara DB do Chatwoot |
| make console | console Rails |
| make server | sobe Rails na porta 3000 |
| make run | overmind start com proteção de socket |
| make force_run | limpa processos/socket e sobe novamente |
| make debug | conecta no processo backend via Overmind |
| make debug_worker | conecta no worker |
| make docker | build da imagem Docker |

## Como executar testes

### Backend

```bash
bundle exec rspec spec/path/to/file_spec.rb
bundle exec rspec spec/path/to/file_spec.rb:123
bundle exec rake spec
```

### Frontend

```bash
pnpm test
pnpm test:coverage
```

### Hooks

- Husky executa pre-push com bin/validate_push.
- O workflow de CI separa lint backend, lint frontend, testes frontend e testes backend paralelizados.

## Build de Produção

### Docker

```bash
docker build -t chatwoot -f ./docker/Dockerfile .
```

### SDK/widget

```bash
pnpm build:sdk
```

### Publicação automatizada

- Há workflows para publish de imagens Docker foss e enterprise.
- Existem verificações específicas para build Docker, lint e size limit.

## Deploy

Opções documentadas ou indicadas no repositório:
- Heroku one-click deploy
- DigitalOcean Kubernetes app
- Deploys self-hosted orientados pela documentação do produto
- Docker e pipelines GitHub Actions

## Fluxo de mudança recomendado para um agente

1. Ler Procfile.dev, config/routes.rb e arquivos de domínio afetados.
2. Ajustar .env ou variáveis necessárias para o fluxo sob teste.
3. Rodar o menor conjunto de testes relevante.
4. Verificar impacto em enterprise/ e swagger/ quando aplicável.
5. Validar contratos de webhook e realtime se a mudança tocar mensagens ou conversas.
