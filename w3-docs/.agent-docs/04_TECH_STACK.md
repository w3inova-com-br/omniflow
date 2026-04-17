# Chatwoot — Tech Stack

## Runtime e Linguagem

| Item | Versão | Propósito |
|------|--------|-----------|
| Ruby | 3.4.4 | Runtime principal do backend Rails |
| Rails | ~> 7.1 | Framework web, ORM, jobs, mailers, views e estrutura principal |
| Node.js | 24.x | Runtime do frontend, Vite, testes JS e tooling |
| pnpm | 10.x | Gerenciador de pacotes JavaScript |
| PostgreSQL | 16 | Persistência relacional principal |
| Redis | alpine/latest em compose | Cache, presença e backend de Sidekiq |

## Framework Principal

| Item | Versão | Propósito |
|------|--------|-----------|
| Rails | 7.1 | Backend HTTP, models, autenticação, views, ActionCable |
| Vue | 3.5.12 | Dashboard, widget, portal e flows client-side |
| Vite | 5.4.21 | Bundling e dev server frontend |
| vite_rails | gem | Integração entre Vite e Rails |
| Pinia | 3.0.4 | Estado moderno do frontend |
| Vuex | 4.1.0 | Estado legado ainda presente no dashboard |
| Vue Router | 4.4.5 | Roteamento da SPA |

## Banco de Dados e Storage

| Item | Versão | Propósito |
|------|--------|-----------|
| pg gem | sem pin explícito | Driver PostgreSQL para Rails |
| pgvector | gem | Vetores e embeddings para recursos de IA |
| Active Storage | Rails | Uploads e anexos |
| aws-sdk-s3 | gem | Storage S3 |
| azure-storage-blob | branch chatwoot | Storage Azure Blob |
| google-cloud-storage | >= 1.48.0 | Storage GCS |
| Searchkick | gem | Busca avançada quando habilitada |
| opensearch-ruby | gem | Backend de busca para Searchkick/OpenSearch |

## Dependências de Produção Principais no Backend

- devise >= 4.9.4: autenticação de usuários.
- devise_token_auth >= 1.2.3: tokens para APIs e clientes.
- devise-two-factor >= 5.0.0: MFA/2FA.
- pundit: autorização por policy.
- sidekiq >= 7.3.1: execução de jobs.
- sidekiq-cron >= 1.12.0: jobs agendados.
- wisper 2.0.0: pub/sub interno e eventos de domínio.
- rack-attack >= 6.7.0: throttling e proteção.
- jbuilder: serialização JSON em views/API docs.
- faraday_middleware-aws-sigv4: integrações AWS assinadas.
- stripe ~> 18.0: billing e assinaturas.
- ruby-openai e ai-agents >= 0.9.1: recursos de IA.
- shopify_api: integração com Shopify.
- twilio-ruby, koala, slack-ruby-client, google-cloud-dialogflow-v2: integrações de canais e bots.
- lograge ~> 0.14.0: logging estruturado quando habilitado.

## Dependências de Produção Principais no Frontend

- axios ^1.15.0: cliente HTTP.
- @rails/actioncable 6.1.3: realtime no frontend.
- @formkit/core e @formkit/vue ^1.7.2: formulários.
- @sentry/vue ^8.55.0: rastreamento de erro frontend.
- vue-i18n 9.14.5: internacionalização.
- floating-vue ^5.2.2: popovers/tooltips.
- @vueuse/core ^12.0.0: utilitários reativos.
- @tanstack/vue-table ^8.20.5: tabelas avançadas.
- chart.js ~4.4.4 e vue-chartjs 5.3.1: gráficos e relatórios.
- dompurify e vue-dompurify-html: sanitização de HTML.
- tailwindcss 3.4.19: styling utilitário.

## Dependências de Desenvolvimento

| Item | Versão | Propósito |
|------|--------|-----------|
| Vitest | 3.0.5 | Testes frontend |
| @vue/test-utils | 2.4.6 | Testes de componentes Vue |
| jsdom | 27.2.0 | Ambiente DOM para testes JS |
| ESLint | 8.57.0 | Lint JS/Vue |
| Prettier | 3.3.3 | Formatação frontend |
| RuboCop | via bundle | Lint Ruby |
| rubocop-rails / rspec / performance / factory_bot | via bundle | Regras especializadas Ruby |
| Husky | ^7.0.0 | Hooks git |
| Histoire | 0.17.15 | Story-driven UI development |

## Ferramentas de Infra e Deploy

- docker-compose.yaml: ambiente local com Rails, Sidekiq, Vite, Postgres, Redis e MailHog.
- Dockerfiles em docker/: build para Rails, Vite e imagens relacionadas.
- .github/workflows/: lint, testes paralelos, verificação de Docker e publicação de imagens.
- Procfile.dev, Procfile.test e Procfile.tunnel: orquestração de processos locais.
- Makefile: tarefas operacionais comuns para setup, DB, run e debug.
- Foreman/Overmind: processo multiprocess para desenvolvimento.

## Versões mínimas e pressupostos operacionais

- Ruby: 3.4.4, idealmente via rbenv.
- Node: 24.x.
- pnpm: 10.x.
- PostgreSQL: 16 com extensão vector disponível.
- Redis: acessível para Sidekiq e presença.
- Navegador moderno para dashboard e widget.

## Notas de compatibilidade importantes

- O frontend ainda convive com Pinia e Vuex; não assuma migração completa.
- O backend usa overlay Enterprise; novas abstrações devem permitir extensão, não acoplamento rígido ao OSS.
- Há dependências opcionais baseadas em variáveis de ambiente, especialmente observabilidade, storage e canais externos.
