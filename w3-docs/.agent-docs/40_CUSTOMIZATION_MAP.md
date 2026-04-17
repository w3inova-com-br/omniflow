# Chatwoot Customization Map

## Objetivo

Este documento separa claramente três tipos de mudança no fork:
- white-label e branding
- customização de produto
- customização estrutural

Misturar essas três categorias é a forma mais rápida de perder capacidade de sync com upstream.

## Matriz de customização

| Área | Tipo | Onde mexer primeiro | Risco |
|------|------|---------------------|-------|
| Nome, logo, favicon, links legais | white-label | installation_config.yml, brand-assets, globalConfig | baixo |
| Tema visual principal | white-label | theme/colors.js, Tailwind, assets específicos | baixo-médio |
| Login, signup, logout redirect | produto/white-label | devise overrides, v3 auth views, installation config | médio |
| Menu, navegação e seções do dashboard | produto | dashboard routes, menus, feature exposure | médio |
| Widget visual e UX pública | produto/white-label | widget/, widget configs, assets | médio-alto |
| Help center portal | produto/white-label | portal model/views/controllers | médio |
| Canais suportados | produto | inbox UI + services por canal + configs | alto |
| Billing e limites | produto estrutural | account limits, enterprise billing, configs | alto |
| Regras operacionais e automação | produto | services, automation, reporting | alto |
| Domínio central de conversa e mensagem | estrutural | core models/controllers/builders | crítico |

## 1. White-label puro

### Fontes principais

- ../chatwoot/config/installation_config.yml
- ../chatwoot/theme/colors.js
- ../chatwoot/app/javascript/shared/store/globalConfig.js
- ../chatwoot/app/controllers/dashboard_controller.rb
- ../chatwoot/app/controllers/api/v1/widget/configs_controller.rb
- ../chatwoot/app/views/layouts/vueapp.html.erb
- ../chatwoot/app/views/widgets/show.html.erb
- ../chatwoot/app/views/public/api/v1/portals/

### Elementos já preparados para troca

- INSTALLATION_NAME
- BRAND_NAME
- BRAND_URL
- WIDGET_BRAND_URL
- LOGO
- LOGO_DARK
- LOGO_THUMBNAIL
- TERMS_URL
- PRIVACY_URL
- LOGOUT_REDIRECT_LINK
- API_CHANNEL_NAME
- API_CHANNEL_THUMBNAIL

### Estratégia ideal

- trocar primeiro installation configs e assets;
- depois revisar onde a UI consome globalConfig;
- só por último corrigir hardcodes residuais.

## 2. Tema visual e identidade

### Onde está

- theme/colors.js
- tailwind.config.js
- brand-assets servidos pelo app
- componentes públicos e de login que mostram logos explícitos

### Como abordar

- definir identidade do fork em tokens e assets antes de mexer em componentes;
- manter uma política de design para não espalhar valores hardcoded;
- revisar dark logo, thumbnail, favicon, share images e mailers.

## 3. Auth e onboarding

### Pontos de customização

- habilitar ou remover signup
- redefinir logout redirect
- restringir provedores OAuth
- adicionar OIDC corporativo
- endurecer política de auth
- ajustar onboarding inicial da instalação

### Onde começar

- installation_config.yml
- config/initializers/omniauth.rb
- devise_overrides/
- app/javascript/v3/views/login/
- app/javascript/v3/views/auth/

## 4. Widget e superfícies públicas

### Customizações típicas

- layout do launcher
- pre-chat form
- textos públicos
- regras de disponibilidade
- powered by
- branding do portal e CSAT

### Onde começar

- app/javascript/widget/
- app/controllers/api/v1/widget/configs_controller.rb
- app/controllers/widgets_controller.rb
- app/models/portal.rb
- views públicas do portal

## 5. Dashboard e produto interno

### Customizações típicas

- esconder módulos
- alterar navegação
- adicionar painéis próprios
- alterar onboarding e defaults por account
- expor settings específicas do produto derivado

### Onde começar

- dashboard routes/components/store
- dashboard apps
- account settings/custom_attributes/limits
- globalConfig e guards de rota

## 6. Canais e integrações

### Decisões de produto que precisam ser explícitas

- quais canais serão suportados no fork
- quais serão descontinuados
- quais integrações de terceiros serão mantidas
- se haverá providers próprios

### Onde começar

- app/models/channel/
- app/services por canal
- inboxes controller/UI
- installation configs e env vars

## 7. Billing, planos e feature gates

### Perguntas que o fork precisa responder

- o fork terá planos?
- vai usar Stripe ou outro billing?
- vai manter a semântica community/enterprise/custom?
- vai substituir gates enterprise por gates próprios?

### Onde isso vive hoje

- account limits/settings
- installation pricing plan configs
- enterprise billing services
- feature checks no backend e frontend

## 8. Customização estrutural

### Só entre aqui se realmente necessário

- Conversation
- Message
- Account
- Inbox
- routes centrais
- dispatchers/listeners/jobs nucleares
- extension system

### Motivo

Essas áreas definem o comportamento sistêmico do produto. O custo de manutenção do fork cresce de forma desproporcional quando o time personaliza demais esse nível.

## Regra prática

Sempre classifique a mudança primeiro:
- é branding?
- é produto?
- é estrutural?

Se a equipe não consegue classificar a mudança, ainda não entendeu bem onde ela deveria ser implementada.
