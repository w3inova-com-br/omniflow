# Chatwoot — Codebase Map

## Estrutura de Diretórios

```text
Git-Chatwoot/
├── .agent-docs/                  # Documentação gerada para agentes de IA
└── chatwoot/                     # Repositório analisado
    ├── app/
    │   ├── actions/              # Ações orientadas a fluxo/domínio
    │   ├── builders/             # Builders para montagem de entidades e payloads
    │   ├── channels/             # ActionCable e presença em tempo real
    │   ├── controllers/          # APIs, dashboard shell, auth, widget, webhooks
    │   ├── dispatchers/          # Publicação de eventos via Wisper
    │   ├── finders/              # Consultas encapsuladas e filtros complexos
    │   ├── jobs/                 # Sidekiq jobs e tarefas assíncronas
    │   ├── javascript/           # SPA Vue, widget, portal, survey, SDK
    │   ├── listeners/            # Consumidores de eventos de domínio
    │   ├── mailboxes/            # ActionMailbox para email inbound
    │   ├── mailers/              # Entrega de emails
    │   ├── models/               # ActiveRecord models centrais
    │   ├── policies/             # Autorização Pundit
    │   ├── presenters/           # Serialização e formatação para resposta/UI
    │   ├── services/             # Lógica de negócio e integrações externas
    │   └── views/                # Jbuilder, layouts e views auxiliares
    ├── config/
    │   ├── application.rb        # Configuração global da aplicação Rails
    │   ├── routes.rb             # Registro da superfície HTTP
    │   ├── sidekiq.yml           # Filas e execução de jobs
    │   ├── cable.yml             # ActionCable
    │   ├── schedule.yml          # Jobs agendados
    │   ├── locales/              # Traduções backend
    │   └── initializers/         # Bootstrapping e integrações
    ├── db/
    │   ├── migrate/              # Migrações ActiveRecord
    │   ├── schema.rb             # Estado atual do schema
    │   └── seeds.rb              # Seeds mínimas
    ├── docker/                   # Dockerfiles e entrypoints
    ├── enterprise/               # Overlay Enterprise (extensões pagas)
    ├── lib/                      # Bibliotecas internas, exceções, utilitários
    ├── spec/                     # Testes RSpec por camada
    ├── swagger/                  # OpenAPI 3.1 e paths/schemas da API
    ├── .github/workflows/        # CI, lint, testes, build de imagens
    ├── Procfile.dev              # Rails + Sidekiq + Vite em desenvolvimento
    ├── Makefile                  # Tarefas comuns de setup e execução
    ├── Gemfile                   # Dependências Ruby
    ├── package.json              # Dependências frontend e scripts
    ├── docker-compose.yaml       # Stack local com Rails, Vite, Sidekiq, Postgres, Redis
    └── README.md                 # Visão geral do produto e links externos
```

## Subárvore Frontend

```text
app/javascript/
├── dashboard/                    # SPA operacional principal
├── design-system/                # Componentes e primitives compartilhados
├── entrypoints/                  # Entradas Vite/Rails: dashboard, widget, portal, survey
├── portal/                       # Help center frontend
├── sdk/                          # SDK/widget assets públicos
├── shared/                       # Helpers e componentes compartilhados
├── superadmin_pages/             # Telas administrativas específicas
├── survey/                       # Fluxos de CSAT/pesquisa
├── v3/                           # Superfície nova de autenticação/app shell
└── widget/                       # Widget público de chat
```

## Arquivos de alta relevância

- ../chatwoot/config/routes.rb
  Mapa central das rotas. Define dashboard, widget, APIs versionadas, callbacks OAuth e webhooks de canais.

- ../chatwoot/app/models/conversation.rb
  Entidade central de negócio. Controla status, prioridade, atribuição, relações, callbacks e links com mensagens e SLA.

- ../chatwoot/app/models/message.rb
  Controla tipos de mensagem, anexos, payloads para webhook, indexação e atualização de conversa.

- ../chatwoot/app/javascript/entrypoints/dashboard.js
  Bootstrap da SPA do dashboard, incluindo router, i18n, Pinia, Vuex, DOMPurify, analytics e Sentry.

- ../chatwoot/app/controllers/dashboard_controller.rb
  Faz a ponte entre Rails e frontend, injeta configuração global e escolhe o pack adequado.

- ../chatwoot/app/channels/room_channel.rb
  Canal principal de presença e pubsub em tempo real para usuários e contatos.

- ../chatwoot/docker-compose.yaml
  Melhor retrato operacional do ambiente local: Rails, Sidekiq, Vite, Postgres, Redis e MailHog.

- ../chatwoot/swagger/index.yml
  Porta de entrada da especificação OpenAPI mantida no próprio repositório.

## Diretórios que merecem atenção especial

- enterprise/
  Se algo do core mudar, verifique se há extensão paralela aqui.

- app/services/
  Grande parte das integrações e regras importantes fica fora de controllers/models, então mudanças de fluxo exigem leitura prévia.

- app/controllers/api/v1/accounts/
  Camada com enorme superfície pública para agentes, conversas, contatos, inboxes e automações.

- spec/
  A melhor forma de entender contratos implícitos e casos-limite do sistema.

## Escala do repositório analisado

- Arquivos totais identificados: 7867
- Extensões dominantes: .json, .rb, .vue, .js, .yml, .jbuilder
- Estrutura: monorepo de aplicação única com overlay Enterprise, não um workspace multi-app isolado
