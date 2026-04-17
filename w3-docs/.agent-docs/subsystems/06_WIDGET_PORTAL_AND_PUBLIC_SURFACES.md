# Subsistema — Widget, Portal and Public Surfaces

## Escopo

Este subsistema cobre tudo que o cliente final vê diretamente fora do dashboard interno: widget embutido, SDK público, help center portal, páginas públicas e survey/CSAT.

## Arquivos centrais

- ../chatwoot/app/javascript/widget/
- ../chatwoot/app/javascript/entrypoints/widget.js
- ../chatwoot/app/javascript/entrypoints/sdk.js
- ../chatwoot/app/controllers/widgets_controller.rb
- ../chatwoot/app/controllers/api/v1/widget/configs_controller.rb
- ../chatwoot/app/models/portal.rb
- ../chatwoot/app/models/article.rb
- ../chatwoot/app/controllers/public/api/v1/portals/
- ../chatwoot/app/views/public/api/v1/portals/
- ../chatwoot/app/controllers/survey/responses_controller.rb

## Por que este subsistema é especial

É a face pública do produto. Diferente do dashboard, aqui qualquer regressão afeta clientes finais, embeds em sites e integrações distribuídas.

## Widget

O widget depende de:
- configuração global exposta por widget configs controller;
- inbox web widget e seu token;
- fluxo de criação/localização de contato;
- SDK público e limites de bundle.

Pontos sensíveis:
- branding exibido para cliente final;
- pre-chat form;
- comportamento de disponibilidade e mensagem fora de horário;
- compatibilidade de browsers e embeds externos.

## Portal / Help Center

Portal e artigos compõem a documentação pública e podem operar com custom domain.

Pontos sensíveis:
- logo do portal e branding global no footer;
- custom domain e SSL;
- localization;
- estrutura category/folder/article;
- SEO e páginas públicas servidas pelo Rails.

## Survey e CSAT

- usam branding/inbox avatar e rotas públicas;
- dependem de Conversation/CSAT e podem receber customização visual;
- são superfícies públicas fáceis de esquecer em um fork white-label.

## Riscos para fork

- O SDK/widget é contrato público implícito.
- Mudanças visuais espalhadas entre widget, portal, survey e layouts públicos geram inconsistência de marca.
- Help center e widget podem parecer "detalhes", mas normalmente são a primeira parte que um white-label quer alterar.

## Estratégia de mudança segura

- Centralize branding global e depois aplique exceções específicas de widget/portal.
- Trate o SDK como produto versionado: qualquer alteração de contrato precisa de changelog interno.
- Se o fork não usar help center, documente claramente se ele será removido, escondido ou mantido com branding mínimo.
- Revise sempre powered by, favicons, titles, meta descriptions e logos públicos.

## O que validar

- widget embedded em página externa
- fluxo de novo contato no widget
- páginas públicas do help center
- portal com logo e footer corretos
- survey/CSAT após resposta real de conversa
