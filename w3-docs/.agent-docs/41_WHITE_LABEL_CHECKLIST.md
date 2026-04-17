# White-label Checklist

## Objetivo

Este checklist serve para executar um white-label do Chatwoot sem esquecer pontos públicos, e-mails, widget, portal e flows de autenticação.

## Bloco 1 — Identidade global

- Definir INSTALLATION_NAME.
- Definir BRAND_NAME.
- Definir BRAND_URL.
- Definir WIDGET_BRAND_URL.
- Definir TERMS_URL.
- Definir PRIVACY_URL.
- Definir LOGO, LOGO_DARK e LOGO_THUMBNAIL.
- Decidir se DISPLAY_MANIFEST continua true.

## Bloco 2 — Assets e tema

- Substituir arquivos em brand-assets.
- Definir paleta principal em theme/colors.js.
- Validar dark mode.
- Validar favicon e thumbnail.
- Revisar imagens hardcoded em componentes específicos.

## Bloco 3 — Login e auth

- Validar telas v3 de login, signup e reset.
- Revisar logout redirect.
- Revisar provedores OAuth visíveis.
- Revisar textos legais e de política.
- Decidir se signup ficará habilitado.

## Bloco 4 — Dashboard interno

- Revisar cabeçalho, sidebar e telas de settings.
- Revisar menus com feature gates.
- Revisar dados de globalConfig consumidos no frontend.
- Validar branding em telas de onboarding e super admin.

## Bloco 5 — Widget

- Validar launcher e cabeçalho do widget.
- Revisar textos de powered by.
- Validar pre-chat form.
- Validar comportamento mobile.
- Validar limite e branding de anexos.

## Bloco 6 — Portal e páginas públicas

- Validar logo do portal.
- Validar footer com brand url correta.
- Validar favicon das páginas públicas.
- Validar títulos e meta descriptions.
- Validar survey/CSAT com identidade correta.

## Bloco 7 — E-mails e notificações

- Revisar base mailer layout.
- Revisar BRAND_NAME em mails de convite, confirmação e fluxos de conta.
- Validar MAILER_SENDER_EMAIL.
- Revisar powered by em templates.

## Bloco 8 — Produto derivado

- Definir canais que farão parte do produto.
- Definir integrações que serão expostas.
- Definir quais recursos Enterprise serão mantidos, removidos ou substituídos.
- Definir nome comercial do API channel, se necessário.

## Bloco 9 — Validação final

- login/logout
- dashboard principal
- uma conversa end-to-end
- widget em site externo
- portal/help center
- e-mail transacional
- página pública de survey
- pelo menos um canal de produção do fork

## Regra operacional

Só considerar o white-label concluído quando o sistema inteiro parecer um produto coeso, e não um Chatwoot renomeado com resíduos visuais e comportamentais do original.
