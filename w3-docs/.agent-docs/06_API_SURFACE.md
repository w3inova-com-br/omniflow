# Chatwoot — API Surface

## Visão geral

A superfície pública do Chatwoot é ampla e mistura APIs internas do dashboard, APIs públicas para clientes/widget, provisionamento de plataforma, documentação OpenAPI e webhooks de entrada e saída.

### Fontes principais

- ../chatwoot/config/routes.rb
- ../chatwoot/swagger/index.yml
- ../chatwoot/app/models/message.rb
- ../chatwoot/app/models/conversation.rb

## Documentação OpenAPI

- Especificação raiz: ../chatwoot/swagger/index.yml
- Versão do spec: OpenAPI 3.1.0
- UI: rota /api/docs
- JSON/paths/schemas são compostos a partir de swagger/paths/, swagger/definitions/ e arquivos relacionados

## Esquemas de autenticação

### userApiKey

- Header: api_access_token
- Uso: ações em nome de usuários com permissões do dashboard

### agentBotApiKey

- Header: api_access_token
- Uso: bots com escopo limitado

### platformAppApiKey

- Header: api_access_token
- Uso: provisionamento de contas, usuários, bots e papéis em nível de plataforma

### Auth web padrão

- Baseado em Devise + devise_token_auth
- Endpoints montados em /auth
- Inclui confirmações, passwords, sessions, validação de token e callbacks OmniAuth

## Superfície HTTP por grupo

### Dashboard e shell web

- GET /
- GET /app
- GET /app/*params
- Rotas de onboarding/configuração de inbox que devolvem a SPA
- GET /health
- GET /api

### Widget e superfícies públicas

- resource :widget
- namespaces survey/responses
- APIs widget em api/v1/widget/*
- fluxo público de conversa/contato/mensagem para webchat embutido

### Platform/Admin APIs

Exemplos:
- POST /api/v1/accounts
- GET /api/v1/accounts/:id
- POST /api/v1/accounts/agents
- SAML settings
- platform apps e bots

### Account-scoped APIs principais

#### Conversas

- GET /api/v1/accounts/:account_id/conversations
- POST /api/v1/accounts/:account_id/conversations
- GET /api/v1/accounts/:account_id/conversations/:id
- PATCH/PUT implícito via update
- coleções: meta, search, filter
- membros: mute, unmute, transcript, toggle_status, toggle_priority, toggle_typing_status, update_last_seen, unread, custom_attributes, attachments, inbox_assistant

#### Mensagens

- GET /api/v1/accounts/:account_id/conversations/:conversation_id/messages
- POST /api/v1/accounts/:account_id/conversations/:conversation_id/messages
- DELETE / update de mensagens
- membros: translate, retry

#### Contatos

- GET /api/v1/accounts/:account_id/contacts
- POST /api/v1/accounts/:account_id/contacts
- GET /api/v1/accounts/:account_id/contacts/:id
- update e destroy
- ações extras: active, search, filter, import, export, contactable_inboxes, destroy_custom_attributes, avatar delete

#### Inboxes

- GET /api/v1/accounts/:account_id/inboxes
- POST /api/v1/accounts/:account_id/inboxes
- GET /api/v1/accounts/:account_id/inboxes/:id
- update/destroy
- ações extras: assignable_agents, campaigns, agent_bot, set_agent_bot, sync_templates, health, register_webhook, reset_secret

#### Agentes, times, labels e automação

- agents
- assignable_agents
- teams e team_members
- labels
- canned_responses
- macros
- automation_rules
- assignment_policies
- agent_capacity_policies
- custom_roles
- sla_policies
- campaigns
- dashboard_apps

#### Captain / IA

- preferences
- assistants
- assistant_responses
- custom_tools com test
- documents
- copilot_threads e copilot_messages
- tasks: rewrite, summarize, reply_suggestion, label_suggestion, follow_up

## APIs públicas documentadas no Swagger

Pelos grupos do spec:
- Accounts
- Account Users
- AgentBots
- Users
- Agents
- Canned Responses
- Contacts
- Contact Labels
- Conversation Assignments
- Conversation Labels
- Conversations
- Custom Attributes
- Custom Filters
- Inboxes
- Integrations
- Labels
- Messages
- Profile
- Reports
- Teams
- Webhooks
- Automation Rule
- Help Center
- Contacts API
- Conversations API
- Messages API
- CSAT Survey Page

## WebSockets / Tempo real

- ActionCable em app/channels/
- Canal principal observado: RoomChannel
- Funções-chave:
  - subscribed
  - update_presence
  - broadcast_presence
  - ensure_stream
- O canal usa pubsub_token e account context para presença de usuários e contatos

## Webhooks recebidos

Exemplos inferidos pela rota e pelos serviços:
- Facebook Messenger
- Instagram
- WhatsApp
- Microsoft
- Google
- Twitter/X
- TikTok
- Notion
- ActionMailbox para email inbound

## Webhooks emitidos

- Modelo de assinatura: Webhook
- Processamento assíncrono por job
- Eventos típicos:
  - conversation_created
  - conversation_updated
  - conversation_status_changed
  - message_created
  - message_updated
  - contact_created
  - contact_updated
  - inbox_created
  - inbox_updated
  - webwidget_triggered
  - typing on/off

## Pontos de contrato sensíveis

- config/routes.rb: mudanças aqui têm alto potencial de regressão transversal.
- app/models/message.rb: webhook_data e webhook_push_event_data são contratos consumidos externamente.
- app/controllers/api/v1/accounts/*: endpoints do dashboard e integrações internas usam esses contratos intensamente.
- swagger/: mudanças funcionais deveriam, idealmente, refletir documentação atualizada.

## Como um agente deve abordar mudanças na API

1. Confirmar se a rota já existe em config/routes.rb.
2. Verificar controller, presenter/Jbuilder e policy correspondente.
3. Validar se Message ou Conversation expõem payload derivado consumido por webhooks/realtime.
4. Checar impacto em enterprise/.
5. Revisar swagger/ se a mudança alterar contrato público.
