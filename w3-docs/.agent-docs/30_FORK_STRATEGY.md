# Chatwoot Fork Strategy

## Objetivo

Este documento define a estratégia recomendada para transformar o Chatwoot em um fork sustentável, reduzindo conflito com upstream e evitando que toda customização vire dívida estrutural.

## Decisão central

O fork não deve ser pensado como "copiar o Chatwoot e editar tudo". A base do repositório já indica três camadas possíveis:
- core OSS
- overlay enterprise
- overlay custom

A presença de ChatwootApp.extensions e do mecanismo prepend/include/extend indica que a estratégia ideal é preservar o máximo possível de compatibilidade e empurrar customizações para camadas isoláveis sempre que viável.

## Três modelos possíveis de fork

### Modelo A — Fork leve

- mantém upstream muito próximo
- usa branding, configs e alguns patches pequenos
- melhor para white-label e pequenas adaptações
- menor custo de merge

### Modelo B — Fork de produto derivado

- mantém upstream próximo no core
- cria customizações próprias em fluxos, UI, integrações e billing
- usa custom/ e pontos de extensão quando possível
- é o modelo mais equilibrado para produto próprio baseado em Chatwoot

### Modelo C — Fork duro

- altera domínio central, engine de canais, UI principal e contratos internos
- custo de merge alto e crescente
- só faz sentido se vocês aceitarem reduzir drasticamente a capacidade de sync com upstream

## Recomendação para vocês

Pelo objetivo de conhecer profundamente o projeto antes de criar um fork, a recomendação é o Modelo B.

Ou seja:
- preservar core e contratos o máximo possível;
- customizar marca, UX, seleção de canais, billing, auth e fluxos específicos em pontos previsíveis;
- usar diffs cirúrgicos em core apenas quando não houver outra opção.

## Princípios do fork

1. Tudo que puder ficar em config deve ficar em config.
2. Tudo que puder ficar em assets/theme/globalConfig deve ficar lá.
3. Tudo que puder viver em custom/ deve evitar patch direto no core.
4. Mudanças em Conversation, Message, routes, inboxes e extension system exigem decisão arquitetural, não improviso.
5. Toda divergência relevante do upstream deve ser catalogada por motivo de negócio.

## Camadas de mudança recomendadas

### Camada 1 — Sem patch estrutural

- installation_config.yml
- env vars
- brand assets
- theme/colors.js
- portal logos/colors
- widgets e configs visuais

### Camada 2 — Patch de produto controlado

- frontend menus e fluxos
- canais suportados
- onboarding
- auth providers
- billing e feature exposure
- páginas públicas e white-label

### Camada 3 — Patch estrutural

- routes centrais
- models Conversation/Message/Account/Inbox
- dispatchers, listeners, jobs nucleares
- webhooks e payloads globais
- extension system ou enterprise gates

## Zonas que exigem governança forte

- db/migrate e schema evolutivo
- feature flags e plan limits
- API contracts
- realtime / ActionCable
- jobs Sidekiq críticos
- widget SDK
- enterprise prepend/include patterns

## O que documentar como política do fork

- quais canais serão oficialmente suportados;
- quais features Enterprise serão mantidas, removidas ou substituídas;
- quais áreas serão custom-only;
- qual é o SLA interno para sync com upstream;
- quem aprova patch estrutural em core.

## Resultado esperado

Se essa estratégia for seguida, o fork continua sendo um produto derivado do Chatwoot. Se não for, ele rapidamente deixa de ser um fork sustentável e vira um produto independente que ainda carrega custo de merge sem usufruir da proximidade com upstream.
