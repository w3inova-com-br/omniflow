# Subsistema — Contacts, Automation and Reporting

## Escopo

Este bloco cobre o CRM leve do Chatwoot, atributos customizados, regras de automação, macros, etiquetas, campanhas e a geração de eventos/métricas usados em relatórios.

## Arquivos centrais

- ../chatwoot/app/models/contact.rb
- ../chatwoot/app/models/contact_inbox.rb
- ../chatwoot/app/models/custom_attribute_definition.rb
- ../chatwoot/app/models/automation_rule.rb
- ../chatwoot/app/models/reporting_event.rb
- ../chatwoot/app/services/contacts/
- ../chatwoot/app/services/automation_rules/
- ../chatwoot/app/services/macros/
- ../chatwoot/app/services/reporting_events/
- ../chatwoot/app/controllers/api/v1/accounts/contacts_controller.rb
- ../chatwoot/app/controllers/api/v1/accounts/automation_rules_controller.rb
- ../chatwoot/app/controllers/api/v1/accounts/macros_controller.rb

## Papel no produto

- Contact e ContactInbox sustentam identidade do cliente ao longo de múltiplos canais.
- CustomAttributeDefinition permite expandir o modelo sem mudar schema principal a cada campo.
- AutomationRule e macros operacionalizam ações em massa e fluxos repetitivos.
- ReportingEvent e rollups alimentam dashboards, relatórios e métricas operacionais.

## Chokepoints

- contacts_controller.rb
- custom_attribute_definition.rb
- automation_rule.rb
- reporting_event.rb
- serviços de bulk action, sync de atributos e filtros

## Riscos para fork

- Uso extensivo de JSONB e atributos customizados facilita produto derivado, mas aumenta risco de incompatibilidade semântica com upstream.
- Contact merge e sync de atributos podem causar perda de dados se o fork alterar regra de deduplicação.
- Automações atravessam vários subsistemas: conversa, contato, assignment, labels e notificações.
- Reporting costuma falhar silenciosamente quando novas ações não emitem eventos equivalentes.

## Como customizar com cuidado

- Se o fork precisar de novos campos de negócio, priorize custom attributes antes de alterar tabelas centrais.
- Se precisar de nova automação, tente expressar a regra dentro do mecanismo existente antes de criar um job paralelo fora do modelo do produto.
- Se adicionar nova ação operacional, defina desde o início quais reporting events ela deve emitir.

## O que validar

- criação/edição de contato
- import/export e filtros
- regras disparadas automaticamente
- métricas impactadas pela feature
- serialização em APIs e UI
