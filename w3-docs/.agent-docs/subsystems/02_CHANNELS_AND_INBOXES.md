# Subsistema — Channels and Inboxes

## Escopo

Este subsistema é a camada omnichannel do Chatwoot. Ele reúne inboxes, tipos de canal, autenticação com provedores, recebimento de mensagens externas, envio outbound e saúde operacional de integrações.

## Arquivos centrais

- ../chatwoot/app/models/inbox.rb
- ../chatwoot/app/models/channel/
- ../chatwoot/app/controllers/api/v1/accounts/inboxes_controller.rb
- ../chatwoot/app/controllers/api/v1/accounts/channels/
- ../chatwoot/app/controllers/api/v1/accounts/callbacks_controller.rb
- ../chatwoot/app/services/base/send_on_channel_service.rb
- ../chatwoot/app/services/whatsapp/
- ../chatwoot/app/services/facebook/
- ../chatwoot/app/services/instagram/
- ../chatwoot/app/services/email/
- ../chatwoot/app/services/twilio/
- ../chatwoot/config/installation_config.yml

## Modelo mental

Inbox é o ponto operacional dentro da conta; channel é a implementação concreta do meio de comunicação.

Isso permite:
- um padrão comum de gestão na UI;
- provedores muito diferentes compartilhando conceitos como assignment, webhook, bot, health e templates;
- acoplamento forte entre configuração de canal, credenciais e fluxo de mensagem.

## Tipos de canal observados

- API
- Email
- Facebook Page
- Instagram
- Line
- SMS/Twilio
- Telegram
- TikTok
- Twitter profile
- WebWidget
- WhatsApp

## Fluxo inbound simplificado

1. O provedor chama webhook ou callback do Chatwoot.
2. O controller de integração autentica o request e delega ao service do canal.
3. O service localiza ou cria ContactInbox, Contact, Conversation e Message.
4. Eventos e jobs subsequentes atualizam UI, webhooks outbound e automações.

## Fluxo outbound simplificado

1. Um agente responde no dashboard.
2. A conversa cria Message outgoing.
3. SendOnChannelService resolve o canal da conversa.
4. O adapter do canal conversa com a API externa e atualiza status/resultados.

## Chokepoints

- app/models/inbox.rb
- app/models/channel/*
- app/services/base/send_on_channel_service.rb
- app/controllers/api/v1/accounts/inboxes_controller.rb
- app/controllers/api/v1/accounts/callbacks_controller.rb
- services por canal, principalmente whatsapp, facebook, instagram, email e twilio

## Riscos altos para fork

- Mudanças frequentes de API em Meta e WhatsApp.
- Schema evolutivo em inboxes e channels.
- Dependência de installation configs para app IDs, API versions e segredos.
- Cada canal tem exceções operacionais que não aparecem no modelo comum.
- Falhas aqui geram impacto direto em entrada e saída de mensagens, que é a proposta central do produto.

## Estratégia recomendada para fork

- Não edite todos os canais se o fork só usa alguns; selecione um subset suportado explicitamente.
- Isole customizações por provider em services ou subclasses de channel, não no core genérico.
- Se um canal não será suportado, esconda-o na UI, remova ou desative rotas/configs correspondentes e documente isso.
- Trate versão de API de Meta/WhatsApp como decisão de produto do fork, com calendário de revisão.

## Onde customizar com segurança relativa

- installation_config.yml para app IDs, versões e segredos globais.
- feature flags e menu/UI para canais expostos.
- services específicos por canal quando o fork tiver integração própria.
- health checks e regras de retry sem alterar o contrato comum de inbox.

## Checklist antes de editar

- A mudança é num canal específico ou no conceito geral de inbox?
- Há webhook inbound e send outbound para o mesmo provider?
- O controller, model e service desse canal estão alinhados?
- A UI de configuração do inbox também precisa mudar?
- Existe override Enterprise em Inbox ou channel relacionado?
