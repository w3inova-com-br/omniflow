# Subsistema — Dashboard Frontend

## Escopo

Este subsistema cobre a SPA principal usada por agentes, admins e operadores. É onde o produto se materializa para a maior parte dos usuários internos.

## Arquivos centrais

- ../chatwoot/app/javascript/entrypoints/dashboard.js
- ../chatwoot/app/javascript/dashboard/
- ../chatwoot/app/javascript/v3/
- ../chatwoot/app/javascript/shared/store/globalConfig.js
- ../chatwoot/app/controllers/dashboard_controller.rb
- ../chatwoot/vite.config.ts
- ../chatwoot/package.json

## Modelo mental

Rails entrega o shell e o globalConfig.
Vite entrega os bundles.
Vue renderiza a experiência completa.

O frontend atual mistura:
- dashboard legado maduro;
- superfícies v3 para auth e partes novas;
- coexistência de Vuex e Pinia;
- components antigos e components-next.

## Áreas mais importantes

- store/modules/: estado de contas, agentes, conversas, inboxes, relatórios, integrações.
- routes/: navegação do app.
- components/ e components-next/: UI e transição de design system.
- shared/store/globalConfig.js: ponto central para branding e feature exposure.
- dashboard helper/API layer: ponte com endpoints Rails.

## Riscos para fork

- Diffs frequentes do upstream em UI e store.
- Mudanças de estrutura no estado global geram conflitos amplos.
- Branding mal feito no frontend costuma ficar espalhado em views, assets e helpers.
- Há coexistência de padrões novos e legados; refatorar "o frontend inteiro" é má estratégia para manter um fork vivo.

## Estratégia recomendada

- Se a mudança é visual, concentre-a em branding tokens, globalConfig, assets e componentes-alvo.
- Se a mudança é de navegação, trate routes, guards e menus como contrato.
- Se a mudança é de funcionalidade, revise endpoint + store + componente de tela, nessa ordem.
- Preserve a direção do projeto: components-next e v3 devem receber prioridade quando houver escolha real.

## Pontos de atenção específicos

- logoutRedirectLink e disableUserProfileUpdate já são configuráveis em installation_config.yml.
- login/signup/reset no v3 já usam replaceInstallationName e global logos.
- o dashboard depende pesadamente de globalConfig vindo do Rails; qualquer rebranding sério precisa começar nessa interface.

## O que validar

- login e logout
- carregamento do dashboard principal
- navegação entre inbox, conversa, contato e settings
- telas com branding/logo
- componentes de alto tráfego após qualquer mudança de design
