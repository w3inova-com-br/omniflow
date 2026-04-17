# Chatwoot — Architecture

## Diagrama de Componentes

```text
┌─────────────────────────────────────────────────────────────────────┐
│ Clients                                                             │
│ Browser dashboard | Widget público | Mobile | APIs externas         │
└───────────────────────────────┬─────────────────────────────────────┘
                                │ HTTP / WebSocket / Webhooks
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│ Rails 7.1 Application                                                │
│ config/routes.rb                                                     │
│ - DashboardController para SPA                                       │
│ - API v1/v2                                                          │
│ - Widget endpoints                                                   │
│ - OAuth/Auth                                                         │
│ - Incoming webhooks                                                  │
└───────────────┬───────────────────────────────┬─────────────────────┘
                │                               │
                ▼                               ▼
┌────────────────────────────┐        ┌──────────────────────────────┐
│ Domain / HTTP Layer        │        │ Realtime Layer               │
│ controllers/               │        │ ActionCable channels/        │
│ presenters/                │        │ room_channel.rb              │
│ policies/                  │        └──────────────────────────────┘
└───────────────┬────────────┘
                ▼
┌─────────────────────────────────────────────────────────────────────┐
│ Business Layer                                                       │
│ models/ + concerns + builders + finders + services + dispatchers    │
│ Wisper pub/sub, automations, channel adapters, reporting, Captain   │
└───────────────┬───────────────────────────────┬─────────────────────┘
                │                               │
                ▼                               ▼
┌────────────────────────────┐        ┌──────────────────────────────┐
│ Async Layer                │        │ Frontend Layer               │
│ jobs/ + Sidekiq + Redis    │        │ Vue 3 + Vite + Pinia/Vuex    │
│ retries, webhooks, emails  │        │ dashboard/, widget/, portal/ │
└───────────────┬────────────┘        └──────────────────────────────┘
                ▼
┌─────────────────────────────────────────────────────────────────────┐
│ Data and Integrations                                                │
│ PostgreSQL + pgvector | Redis | Active Storage | OpenSearch opt.    │
│ WhatsApp, Meta, Slack, Google, Twilio, Stripe, Shopify, etc.        │
└─────────────────────────────────────────────────────────────────────┘
```

## Fluxo de Dados Principal

### Fluxo típico de uma conversa

1. Um contato chega por widget, email ou canal externo.
2. O Rails recebe o evento via rota pública, callback ou webhook de canal.
3. Controllers e services normalizam o payload e criam ou localizam Contact, ContactInbox e Conversation.
4. A mensagem é persistida em Message, com anexos, atributos extras e metadados de origem.
5. Callbacks de model e dispatchers publicam eventos para listeners, jobs assíncronos e ActionCable.
6. O dashboard Vue recebe atualização em tempo real e reflete presença, unread count, status e conteúdo.
7. Respostas de agentes seguem o caminho inverso: UI -> API -> model/service -> provider externo -> atualização de status.

### Fluxo do dashboard web

1. A rota /app cai em DashboardController#index.
2. O controller injeta configuração global e escolhe o pack frontend.
3. app/javascript/entrypoints/dashboard.js sobe a SPA Vue, i18n, store, router, plugins e API helper.
4. A UI interage com /api/v1/* e recebe eventos por ActionCable.

## Camadas da Aplicação

### Apresentação

- app/controllers/: endpoints HTML, JSON, auth, integrações e widget.
- app/views/: Jbuilder e views auxiliares.
- app/javascript/: dashboard, widget, help center, survey e design system.

### Negócio

- app/models/: entidades centrais com callbacks, enums, validações e relações.
- app/services/: lógica de negócio e integrações por domínio/canal.
- app/builders/, app/finders/, app/presenters/: composição, consulta e serialização.
- app/policies/: autorização com Pundit.

### Eventos e assíncrono

- app/dispatchers/ + app/listeners/: padrão pub/sub com Wisper.
- app/jobs/: execução assíncrona com Sidekiq.
- app/channels/: ActionCable para atualizações em tempo real.

### Dados e infraestrutura

- PostgreSQL para persistência transacional.
- Redis para filas, presença e caches.
- Active Storage para anexos em disco local ou cloud.
- OpenSearch/Searchkick opcional para busca avançada.
- enterprise/ adiciona capacidades pagas sem substituir toda a árvore OSS.

## Padrões Arquiteturais Identificados

- MVC Rails como espinha dorsal da aplicação.
- Service objects para regras de negócio e integrações externas.
- Pub/Sub com Wisper para desacoplamento de eventos.
- SPA híbrida: Rails entrega shell HTML, Vue assume a aplicação interativa.
- Multi-tenancy por Account.
- Overlay Enterprise via módulos/extensões em enterprise/.
- Uso extensivo de JSONB para atributos flexíveis e configuração dinâmica.

## Pontos de Integração Externa

- Social/messaging: WhatsApp, Facebook, Instagram, Twitter, Line, Twilio.
- Comunicação interna: Slack, apps/integrations, webhooks customizados.
- IA e automação: Captain, OpenAI/ruby-openai, embeddings com pgvector.
- Billing e terceiros: Stripe, Shopify, Google Translate, Google OAuth, SAML.
- Infra: Sentry, Datadog, NewRelic, Elastic APM, Scout.

## Decisões Arquiteturais Notáveis

- O dashboard não é um frontend separado por deploy; ele é acoplado ao Rails por entrypoints e configuração global.
- Message e Conversation são altamente centrais e acumulam muita lógica; qualquer mudança aí tem grande raio de impacto.
- A documentação de API é mantida no próprio repositório em swagger/ ao invés de depender apenas de documentação externa.
- O modo Enterprise coexistente exige compatibilidade por extensão, não por fork manual dentro do core OSS.
- O projeto mantém coexistência de Pinia e Vuex, indicando uma transição gradual no frontend.
