# Subsistema — Auth and Access

## Escopo

Este subsistema cobre identidade, login, sessão, tokens de API, autorização por papel, MFA, SSO e o efeito do Enterprise sobre permissões e rotas protegidas.

## Arquivos centrais

- ../chatwoot/config/initializers/devise.rb
- ../chatwoot/config/initializers/omniauth.rb
- ../chatwoot/app/controllers/devise_overrides/
- ../chatwoot/app/models/user.rb
- ../chatwoot/app/models/account_user.rb
- ../chatwoot/app/policies/
- ../chatwoot/app/controllers/auth/
- ../chatwoot/enterprise/app/models/account_saml_settings.rb

## Modelo mental

O Chatwoot separa identidade global de vínculo operacional.

- User representa a identidade principal.
- AccountUser representa o vínculo de um usuário com uma conta específica, incluindo role, disponibilidade e políticas adicionais.
- Policies Pundit e checks de current_account_user definem o que o usuário pode fazer em cada account.
- Devise e devise_token_auth sustentam login web e uso de tokens em APIs.

## Fluxos principais

### Login web

1. A UI v3 chama os endpoints em /auth.
2. DeviseOverrides processa sessão, confirmação, password reset e callbacks OAuth.
3. O frontend recebe user + account context e monta store/router.
4. Policies passam a governar acesso fino por recurso.

### Autenticação de API

1. O cliente envia api_access_token.
2. Controllers base validam o usuário ou bot.
3. A autorização real acontece por account scope, policy e role.

### SSO/Enterprise

- SAML e alguns fluxos avançados vivem no overlay Enterprise.
- A UI v3 já contém rotas condicionadas a isEnterprise.
- Isso significa que customizar auth sem pensar no variant enterprise/community produz regressões de navegação e autorização.

## Chokepoints

- devise_overrides/sessions_controller.rb
- devise_overrides/omniauth_callbacks_controller.rb
- app/policies/application_policy.rb e policies específicas
- app/models/account_user.rb
- enterprise/app/models/account_saml_settings.rb
- app/javascript/v3/views/login/ e app/javascript/v3/helpers/RouteHelper.js

## O que costuma quebrar em fork

- Inclusão de OIDC/SAML/custom auth sem alinhar sessão web, token API e UI de login.
- Mudança de roles sem revisar policies e payloads de user/account_user.
- Redirecionamentos de logout e login social sem revisar installation configs.
- Tentativa de remover Enterprise auth paths sem revisar guards de frontend.

## Regras para customização segura

- Se precisar trocar o provedor de identidade, faça isso em torno de Devise/OmniAuth; não espalhe lógica nova por controllers de domínio.
- Se precisar alterar permissões, trate AccountUser e Pundit como fonte de verdade operacional.
- Se o fork exigir SSO corporativo, documente claramente se ele será community-only, enterprise-like ou substituto do fluxo atual.
- Se desativar algum provedor, remova também botões e rotas correspondentes do frontend.

## Checklist antes de editar

- A mudança impacta login web, tokens API ou ambos?
- Existe path Enterprise envolvido?
- Há dependência em installation_config.yml ou GlobalConfig?
- O frontend v3 precisa esconder ou mostrar novos caminhos?
- Policies existentes já cobrem o caso?
