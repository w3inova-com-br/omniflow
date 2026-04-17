# Chatwoot — Data Models

## Entidades Principais

### Account

Workspace ou tenant raiz do sistema.

Campos relevantes:
- name
- locale
- domain
- support_email
- feature_flags
- limits jsonb
- custom_attributes jsonb
- internal_attributes jsonb
- settings jsonb
- status

### User e AccountUser

User representa a identidade global; AccountUser representa a associação do usuário a uma conta com papel e disponibilidade.

Campos relevantes em AccountUser:
- account_id
- user_id
- role
- availability
- auto_offline
- custom_role_id
- agent_capacity_policy_id

### Contact

Cliente final que interage com um canal. Pode ter atributos customizados, histórico e múltiplas relações com inboxes.

Campos típicos esperados no domínio:
- name
- email
- phone_number
- identifier/source_id
- custom_attributes jsonb

### ContactInbox

Relaciona um contato a um inbox/canal e guarda tokens e identificadores externos, como pubsub_token e source_id.

### Inbox

Canal de comunicação configurado dentro de uma conta.

Exemplos de tipos:
- web widget
- email
- WhatsApp
- Facebook
- Instagram
- Twitter/X
- Twilio/SMS

Campos e comportamentos relevantes:
- channel_type e channel_id polimórfico
- working hours
- auto assignment
- secrets/tokens por integração

### Conversation

Agregado central do atendimento.

Campos confirmados em app/models/conversation.rb:
- uuid
- display_id
- status enum: open, resolved, pending, snoozed
- priority enum: low, medium, high, urgent
- additional_attributes jsonb
- custom_attributes jsonb
- waiting_since
- first_reply_created_at
- assignee_id
- assignee_agent_bot_id
- account_id
- inbox_id
- contact_id
- contact_inbox_id
- team_id
- campaign_id
- sla_policy_id

Relações principais:
- belongs_to account, inbox, contact, contact_inbox
- belongs_to assignee User opcional
- belongs_to assignee_agent_bot opcional
- has_many messages, mentions, notifications, participants, attachments via messages, reporting_events

### Message

Unidade básica de conteúdo conversacional.

Campos confirmados em app/models/message.rb:
- content
- processed_message_content
- content_attributes json
- additional_attributes jsonb
- external_source_ids jsonb
- message_type enum: incoming, outgoing, activity, template
- content_type enum: text, input_text, input_textarea, input_email, input_select, cards, form, article, incoming_email, input_csat, integrations, sticker, voice_call
- status enum: sent, delivered, read, failed
- private boolean
- sender_type e sender_id polimórficos
- source_id
- account_id
- conversation_id
- inbox_id

Relações principais:
- belongs_to conversation, account, inbox
- belongs_to sender polimórfico
- has_many attachments
- has_many notifications

### Attachment

Anexos associados a mensagens.

Campos confirmados em schema:
- file_type
- external_url
- coordinates_lat / coordinates_long
- fallback_title
- extension
- meta jsonb
- message_id
- account_id

### Team

Agrupamento de agentes para distribuição operacional e ownership de conversas.

### Label

Tags de categorização de conversas/contatos. O modelo usa acts-as-taggable-on e cache em conversation.cached_label_list.

### Webhook

Assinatura de eventos emitidos pelo sistema.

Campos esperados pelo domínio:
- url
- secret
- subscriptions
- webhook_type

### AutomationRule

Regras automatizadas de workflow.

Campos confirmados em schema:
- account_id
- name
- description
- event_name
- conditions jsonb
- actions jsonb
- active

### AgentBot

Bots e integrações automatizadas atribuíveis a inboxes e conversas.

Campos confirmados em schema:
- name
- description
- outgoing_url
- account_id
- bot_type
- bot_config jsonb
- secret

### Help Center e IA

Modelos relevantes adicionais:
- articles
- article_embeddings
- captain assistants
- captain documents
- copilot threads/messages
- custom_attribute_definitions
- csat survey responses
- reporting events

## Diagrama de Relações

```text
Account (1) ──── (*) Inbox
   │                │
   │                └──── (*) Conversation
   │                          │
   │                          ├──── (*) Message
   │                          │        └──── (*) Attachment
   │                          │
   │                          ├──── (0..1) Assignee User
   │                          ├──── (0..1) AgentBot
   │                          ├──── (0..1) Team
   │                          └──── (1) Contact
   │                                   │
   │                                   └──── (*) ContactInbox ──── (*) Inbox
   │
   ├──── (*) User via AccountUser
   ├──── (*) Webhook
   ├──── (*) AutomationRule
   ├──── (*) Label
   └──── (*) Article / Portal / AI artifacts
```

## Schemas de API e Payloads Relevantes

### Conversation payloads

Tendem a incluir:
- metadados da conversa
- contato associado
- inbox
- assignee
- labels
- unread_count
- timestamps operacionais

### Message payloads

Tendem a incluir:
- content e processed_message_content
- message_type e content_type
- sender
- attachments
- conversation resumida
- additional_attributes e content_attributes

### Webhooks emitidos

A normalização de Message para webhook usa webhook_push_event_data e webhook_data em Message, o que indica que consumidores externos dependem desses contratos.

## Enums e Tipos Customizados

### Conversation.status
- open
- resolved
- pending
- snoozed

### Conversation.priority
- low
- medium
- high
- urgent

### Message.message_type
- incoming
- outgoing
- activity
- template

### Message.status
- sent
- delivered
- read
- failed

### Message.content_type
- text
- input_text
- input_textarea
- input_email
- input_select
- cards
- form
- article
- incoming_email
- input_csat
- integrations
- sticker
- voice_call

## Migrações e estado do schema

- Schema atual: ActiveRecord::Schema version 2026_04_10_092753
- Extensões habilitadas: pg_stat_statements, pg_trgm, pgcrypto, plpgsql, vector
- Fonte de verdade para leitura atual: db/schema.rb
- Regra operacional: não editar schema.rb manualmente; evoluir o banco apenas com migrações em db/migrate/

## Observações para agentes

- Conversation e Message concentram muita lógica em callbacks e métodos de instância; trate alterações como mudanças de domínio, não só de persistência.
- Há uso forte de JSONB e stores com accessors; mudanças de estrutura precisam considerar compatibilidade retroativa.
- Recursos de IA e help center introduzem vetores, embeddings e novas relações que convivem com o core de atendimento.
