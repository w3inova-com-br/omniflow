# Subsistema — Conversations and Messages

## Escopo

Este é o núcleo do Chatwoot. Quase todo o produto converge para Conversation e Message: inbox, contatos, assignment, macros, bots, relatórios, webhooks, realtime e UI do agente.

## Arquivos centrais

- ../chatwoot/app/models/conversation.rb
- ../chatwoot/app/models/message.rb
- ../chatwoot/app/controllers/api/v1/accounts/conversations_controller.rb
- ../chatwoot/app/controllers/api/v1/accounts/conversations/messages_controller.rb
- ../chatwoot/app/services/conversations/
- ../chatwoot/app/builders/messages/
- ../chatwoot/app/listeners/
- ../chatwoot/app/dispatchers/
- ../chatwoot/app/channels/room_channel.rb

## Modelo mental

Conversation é o agregado operacional.
Message é o evento persistido que move esse agregado.

Quase todas as outras áreas dependem deles:
- contacts e contact_inboxes
- agents e teams
- labels e macros
- auto assignment
- webhooks outbound
- widget e dashboard
- reporting e CSAT
- Captain e assistentes

## Estados e enums relevantes

### Conversation

- status: open, resolved, pending, snoozed
- priority: low, medium, high, urgent

### Message

- message_type: incoming, outgoing, activity, template
- status: sent, delivered, read, failed
- content_type: múltiplos tipos, incluindo text, article, form, incoming_email e voice_call

## Fluxo central de negócio

1. Um contato inicia ou continua uma conversa.
2. Conversation é localizada ou criada.
3. Message é persistida com content, sender, content_attributes e additional_attributes.
4. Callbacks e dispatchers notificam listeners e jobs.
5. UI e integrações observam esse evento por API, webhook e ActionCable.
6. Atualizações de status, assignee, labels e unread count derivam disso.

## Chokepoints

- app/models/conversation.rb
- app/models/message.rb
- app/models/concerns/activity_message_handler.rb
- app/builders/messages/message_builder.rb
- app/controllers/api/v1/accounts/conversations_controller.rb
- app/controllers/api/v1/accounts/conversations/messages_controller.rb
- app/listeners/action_cable_listener.rb
- app/presenters/conversations/event_data_presenter.rb

## Por que este subsistema é crítico para o fork

- Quase toda mudança de produto impacta Conversation ou Message direta ou indiretamente.
- O modelo usa enums, callbacks, JSONB, stores e concerns sobrepostos.
- Payloads de webhook_data e push_event_data viram contratos externos de fato.
- Realtime e reporting dependem desses objetos com forte acoplamento implícito.

## Riscos reais já visíveis no código

- TODO para state machine em toggle_status.
- TODO para precisão temporal em last_activity_at.
- default_scope em Message ainda é dívida técnica.
- TODOs de extração de service object em controllers de conversas.

## Como mexer com segurança

- Para lógica nova, prefira service, builder ou presenter antes de inflar controller/model ainda mais.
- Preserve os enums e qualquer compatibilidade de serialização necessária para clientes existentes.
- Se alterar payload de mensagem, revise webhook_data, push_event_data, Jbuilder e consumidores frontend.
- Se alterar status ou assignment, revise auto assignment, notifications, reporting e CSAT.

## Testes e validações mínimas

- requests de conversas e mensagens
- models Conversation e Message
- listeners/jobs afetados
- widget e dashboard onde houver renderização de payload
- webhooks ou integrações outbound relacionadas

## Regra prática

Se o fork tocar em Conversation ou Message, considere isso uma mudança de plataforma, não uma mudança local de feature.
