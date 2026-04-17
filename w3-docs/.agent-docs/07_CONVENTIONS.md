# Chatwoot — Conventions

## Linguagem do código

- Código, nomes de classes, métodos e arquivos: majoritariamente em inglês.
- Documentação pública e copy de produto: inglês.
- Traduções: backend em YAML e frontend em JSON/estrutura específica, com outras línguas geridas via Crowdin.

## Estrutura de arquivos

- Ruby segue convenção Rails, com módulos compactos quando possível.
- Vue usa PascalCase para componentes.
- Eventos Vue usam camelCase.
- Controllers, services, models, presenters, jobs e policies seguem árvore previsível por domínio.
- Novos componentes de interface devem preferir app/javascript/dashboard/components-next/ quando o fluxo for o novo padrão.

## Padrões de código identificados

### Backend

- Rails MVC + service objects.
- Uso forte de callbacks ActiveRecord.
- Enums para estados de domínio.
- JSONB para atributos flexíveis.
- Policies Pundit para autorização.
- Builders, finders e presenters para evitar controllers excessivamente gordos, embora existam áreas ainda em refactor.
- Pub/sub com Wisper e listeners para eventos de domínio.

### Frontend

- Vue 3 com Composition API e <script setup> como direção preferida.
- SPA bootstrapped por entrypoints do Vite.
- Coexistência de Pinia e Vuex.
- Axios centralizado por helper.
- Tailwind como sistema principal de styling.
- Proibição prática de CSS customizado e inline styles no fluxo novo.

## Tratamento de erros

- Backend usa exceções customizadas em lib/custom_exceptions/ e respostas JSON padronizadas em controllers.
- Frontend integra Sentry quando configurado.
- Monitoramento opcional inclui Datadog, Elastic APM, NewRelic e Scout.

## Logging

- Rails logger por padrão; lograge pode ser habilitado para logging estruturado.
- Logs e jobs assíncronos são parte do comportamento normal do sistema; mudanças em jobs devem preservar rastreabilidade.

## Validação

- Models usam validates, custom validators e JSON schema validation.
- Message usa JsonSchemaValidator para template params.
- Strong params em controllers Rails.
- ESLint reforça regras de markup, eventos, macros e i18n no frontend.

## Testes

### Backend

- RSpec sob spec/ por camada.
- Uso de FactoryBot.
- Helpers e suporte em spec/support/.
- Execução recomendada com bundle exec rspec.

### Frontend

- Vitest com jsdom.
- Vue Test Utils para componentes.
- Testes via pnpm test e cobertura via pnpm test:coverage.

## Configuração de lint e formatação

### Ruby

- RuboCop com plugins rails, rspec, performance e factory_bot.
- Line length: 150.
- Class length: 175, com exceções para Message e Conversation.
- Method length: 19, com exceções pontuais.
- Estilo de módulos/classes: compact.
- Regra customizada de uma classe por arquivo.

### Vue/JS

- ESLint baseado em airbnb-base/legacy + prettier + vue3-recommended + vitest + vue-i18n.
- Ordem preferida de blocos Vue: script, template, style.
- Componentes em template: PascalCase.
- Eventos customizados: camelCase.
- Proibição de bare strings em templates, salvo allowlist e stories.
- no-console: error.
- no static inline styles: error.

## Convenções operacionais de git

- Branching model: git-flow.
- Base branch: develop.
- Hooks git com Husky.
- Pre-push executa validações via bin/validate_push.
- Preferência documentada por Conventional Commits.

## Convenções importantes específicas do projeto

- Atualize apenas en.yml e en.json para traduções novas; outras línguas são mantidas externamente.
- Sempre usar bundle exec em ferramentas Ruby.
- Preferir mudanças mínimas e orientadas ao happy path.
- Evitar escrever specs novas sem necessidade explícita, mas respeitar os contratos existentes.
- Ao tocar core, verificar enterprise/ antes e depois.
- Para branding/white-label, preferir utilidades de branding já existentes em vez de texto hardcoded.

## Sinais de inconsistência conhecidos

- Há componentes Vue muito grandes no dashboard que já possuem TODO de decomposição.
- Ainda existe coexistência de padrões novos e legados em frontend e APIs.
- Alguns controllers carregam TODOs explícitos para extração de services/finders.

## O que isso significa para um agente

- Siga a convenção local, não a convenção idealizada.
- Preserve contratos de API, webhook e realtime.
- Introduza extensões em pontos previsíveis: service, policy, presenter, route, model e spec correspondentes.
- Trate enterprise/ como parte da superfície de manutenção, não como detalhe opcional.
