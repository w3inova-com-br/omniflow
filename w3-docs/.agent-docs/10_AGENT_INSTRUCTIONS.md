# Instruções para Agente de IA

> Este arquivo foi gerado para acelerar manutenção e customização do Chatwoot sem perder contexto operacional.

## Contexto rápido

Chatwoot é uma aplicação Rails + Vue de grande porte, centrada em atendimento omnichannel, com forte superfície de API, realtime via ActionCable, jobs via Sidekiq e overlay Enterprise paralelo. O coração do domínio está em Conversation, Message, Contact, Inbox e Account. Mudanças aparentemente pequenas podem impactar dashboard, widget, integrações externas, webhooks e relatórios.

## Arquivos que você DEVE ler antes de qualquer mudança

1. ../chatwoot/config/routes.rb — define toda a superfície HTTP e ajuda a localizar o domínio certo.
2. ../chatwoot/app/models/conversation.rb — estado e lifecycle da conversa.
3. ../chatwoot/app/models/message.rb — contratos de mensagem, webhook e anexos.
4. ../chatwoot/app/controllers/dashboard_controller.rb — shell do frontend e configuração global.
5. ../chatwoot/app/javascript/entrypoints/dashboard.js — bootstrap real da SPA.
6. ../chatwoot/AGENTS.md — regras práticas do time para build, lint, testes e frontend.
7. ../chatwoot/Gemfile e ../chatwoot/package.json — stack e tooling ativos.
8. ../chatwoot/enterprise/ — verificar sempre que a mudança tocar core.

## Padrões que DEVEM ser seguidos

- Siga a estrutura Rails existente: route -> controller -> service/finder/policy -> model/presenter.
- Preserve contratos de webhook e realtime quando tocar Message ou Conversation.
- Use bundle exec para qualquer comando Ruby.
- No frontend, prefira Composition API com <script setup> quando o contexto local já seguir isso.
- Use Tailwind e componentes existentes; não introduza CSS customizado desnecessário.
- Para strings novas, respeite i18n e atualize apenas en.yml/en.json conforme o lado afetado.
- Ao alterar comportamento do core, faça busca paralela em enterprise/ para manter compatibilidade.

## O que NUNCA fazer neste projeto

- Nunca editar db/schema.rb manualmente.
- Nunca alterar rotas centrais sem revisar impacto em dashboard, widget, Swagger e integrações.
- Nunca refatorar Conversation ou Message em bloco sem uma necessidade explícita e delimitada.
- Nunca assumir que uma mudança OSS está completa sem verificar enterprise/.
- Nunca quebrar payloads de webhook_data ou push_event_data sem tratar compatibilidade.
- Nunca introduzir strings hardcoded no frontend onde já existe i18n.

## Como adicionar um novo endpoint

1. Identifique o namespace correto em config/routes.rb.
2. Implemente ou estenda o controller adequado sob app/controllers/.
3. Se houver regra de negócio, extraia para service ou finder em vez de inflar o controller.
4. Aplique policy/authorization se o recurso for account-scoped.
5. Ajuste presenter/Jbuilder ou serialização equivalente.
6. Verifique se enterprise/ precisa estender ou sobrescrever algo.
7. Se o endpoint for público/documentado, atualize swagger/.
8. Rode o conjunto mínimo de testes relevantes.

## Como adicionar uma nova entidade de domínio

1. Modele a migration em db/migrate/.
2. Crie o model com validações, enums e relações explícitas.
3. Considere impacto em Account, Conversation, Contact, Inbox ou Message se a nova entidade se acoplar a esses agregados.
4. Adicione service/finder/presenter se a entidade tiver fluxo não trivial.
5. Atualize rotas, controller e policy se houver exposição via API.
6. Verifique compatibilidade com Enterprise e documentação da API.

## Onde ficam as coisas

| O que preciso | Onde está |
|---------------|-----------|
| Rotas HTTP | ../chatwoot/config/routes.rb |
| Configuração Rails | ../chatwoot/config/ |
| Modelos centrais | ../chatwoot/app/models/ |
| Lógica de negócio | ../chatwoot/app/services/ |
| Jobs assíncronos | ../chatwoot/app/jobs/ |
| Realtime | ../chatwoot/app/channels/ |
| Frontend dashboard | ../chatwoot/app/javascript/dashboard/ |
| Entrypoints frontend | ../chatwoot/app/javascript/entrypoints/ |
| Widget público | ../chatwoot/app/javascript/widget/ |
| Policies | ../chatwoot/app/policies/ |
| Specs backend | ../chatwoot/spec/ |
| Swagger/OpenAPI | ../chatwoot/swagger/ |
| Overlay Enterprise | ../chatwoot/enterprise/ |

## Perguntas frequentes de agente

### Como localizar um fluxo de conversa?

Comece por config/routes.rb, encontre o controller da área de conversas, depois siga para Conversation, Message, services relacionados e specs correspondentes.

### Como saber se algo impacta realtime?

Se a mudança tocar mensagens, presença, assignee, unread count ou payloads do inbox, revise app/channels/room_channel.rb, callbacks de model e qualquer push_event_data/webhook_data.

### Como saber se algo impacta o frontend?

Se a rota for usada pelo dashboard, verifique app/javascript/dashboard/, o entrypoint dashboard.js e as APIs/helpers do frontend.

### Como saber se preciso atualizar o Enterprise?

Sempre que o core mudar. Procure nomes semelhantes em enterprise/app, enterprise/lib e specs Enterprise antes de concluir o trabalho.

## Estratégia prática de trabalho

1. Delimite o fluxo exato antes de editar.
2. Leia a spec mais próxima da área.
3. Faça mudança mínima compatível com contratos existentes.
4. Valide impacto em enterprise/, swagger, webhooks e realtime.
5. Só depois considere refactor adjacente, se realmente necessário.
