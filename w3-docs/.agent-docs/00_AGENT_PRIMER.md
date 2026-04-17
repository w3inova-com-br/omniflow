# Chatwoot — Agent Primer

> TL;DR para agentes: plataforma open source de atendimento omnichannel, escrita principalmente em Ruby on Rails 7.1 + Vue 3, em produção ativa e com overlay Enterprise que precisa ser considerado em mudanças centrais.

## O que é este projeto

Chatwoot é uma plataforma moderna de suporte ao cliente, self-hosted e open source, posicionada como alternativa a Intercom, Zendesk e ferramentas similares. O produto centraliza conversas de múltiplos canais em uma única caixa de entrada, adiciona automações, relatórios, help center e integrações externas.

O core do sistema é um backend Rails multi-tenant com PostgreSQL, Redis, Sidekiq e ActionCable. O dashboard operacional é uma SPA Vue 3 servida pelo próprio Rails, com build e dev server via Vite. Há ainda uma camada Enterprise em paralelo, sob o diretório enterprise/, que estende o comportamento OSS sem duplicar toda a aplicação.

O repositório analisado está em ../chatwoot. Esta documentação foi gerada em ../.agent-docs para evitar alterações dentro do clone.

## Stack em 30 segundos

- Linguagem principal: Ruby 3.4.4
- Framework backend: Rails 7.1
- Frontend: Vue 3.5 + Vite + Pinia + Vuex legado
- Banco de dados: PostgreSQL 16 com extensões pgvector, pg_trgm e pgcrypto
- Cache e fila: Redis + Sidekiq
- Tempo real: ActionCable
- APIs externas: WhatsApp, Facebook, Instagram, Slack, Google, Stripe, Shopify, Twilio e outras integrações por serviço/canal
- Documentação de API: OpenAPI 3.1 em swagger/

## Onde começar a ler o código

1. ../chatwoot/Procfile.dev — mostra como a aplicação sobe localmente: Rails, Sidekiq e Vite.
2. ../chatwoot/config/routes.rb — registra a superfície HTTP principal, incluindo dashboard, widget, APIs v1 e integrações.
3. ../chatwoot/app/models/conversation.rb — modelo central do domínio de atendimento.
4. ../chatwoot/app/models/message.rb — ciclo de vida das mensagens, payloads de webhook e conteúdo.
5. ../chatwoot/app/javascript/entrypoints/dashboard.js — bootstrap da SPA do dashboard.
6. ../chatwoot/app/controllers/dashboard_controller.rb — ponte entre Rails e a SPA Vue.

## O que NÃO tocar sem entender antes

- config/routes.rb: contratos HTTP são amplos e usados por dashboard, widget, APIs públicas e integrações.
- app/models/conversation.rb e app/models/message.rb: concentram enums, callbacks, relações e eventos críticos de negócio.
- app/jobs/ e app/services/: mudanças podem quebrar processamento assíncrono e canais externos.
- app/channels/room_channel.rb e ActionCable: impactam presença, tempo real e sincronização do inbox.
- db/schema.rb e db/migrate/: o projeto é grande e depende de migrações previsíveis; nunca edite schema.rb manualmente.
- enterprise/: qualquer alteração de core deve ser validada contra extensões Enterprise para evitar drift funcional.

## Estado atual do projeto

- Maturidade: produção
- Último commit analisado: 2026-04-16 19:03:04 +0530
- HEAD: 5e82f24be57cb81687aff3c1eb69b80fc016884d
- Versão da aplicação: 4.13.0
- Total de commits: 6031
- Dívida técnica conhecida: há concentração de TODO/FIXME em controllers de contas, widget, componentes grandes do dashboard e algumas áreas de configuração legada; o overlay Enterprise também exige atenção contínua.

## Leitura rápida recomendada

1. 02_ARCHITECTURE.md
2. 03_CODEBASE_MAP.md
3. 10_AGENT_INSTRUCTIONS.md
4. 20_SUBSYSTEMS_INDEX.md
5. 30_FORK_STRATEGY.md
6. 40_CUSTOMIZATION_MAP.md

## Para mais detalhes

- Arquitetura: 02_ARCHITECTURE.md
- Modelos de dados: 05_DATA_MODELS.md
- APIs e webhooks: 06_API_SURFACE.md
- Subsistemas detalhados: 20_SUBSYSTEMS_INDEX.md
- Estratégia de fork: 30_FORK_STRATEGY.md
- Customização e white-label: 40_CUSTOMIZATION_MAP.md
- Instruções específicas para agente: 10_AGENT_INSTRUCTIONS.md
