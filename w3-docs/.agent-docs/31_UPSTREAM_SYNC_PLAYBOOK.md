# Upstream Sync Playbook

## Objetivo

Definir como acompanhar chatwoot upstream sem transformar cada atualização em crise operacional.

## Branch model recomendado

- upstream/develop: referência principal do projeto original
- fork/main ou fork/develop: branch principal do produto de vocês
- fork/release-x.y: branches de release interna quando necessário
- feature/*: trabalho normal do fork
- sync/upstream-YYYY-MM: branches temporárias para incorporar upstream

## Política de sincronização

### Cadência mínima recomendada

- monitoramento semanal de mudanças upstream
- sync técnico mensal em ambiente de integração
- sync extraordinário para correções críticas de segurança, canais ou compatibilidade externa

### O que não fazer

- ficar muitos meses sem sync e tentar absorver tudo de uma vez
- misturar feature do fork com merge de upstream na mesma branch
- resolver conflito sem registrar a decisão arquitetural por trás

## Processo recomendado de sync

1. Atualizar remoto upstream.
2. Criar branch temporária de sync.
3. Merge ou rebase do upstream para a branch de sync.
4. Resolver conflitos por categoria.
5. Rodar checklist mínima de validação.
6. Registrar divergências preservadas do fork.
7. Integrar a branch de sync ao branch principal do fork.

## Classificação de conflitos

### Classe A — baixo risco

- README, docs, badges, metadata
- testes não afetados por customizações do fork
- pequenos ajustes de lint sem impacto funcional

### Classe B — risco médio

- configs frontend
- ajustes visuais no dashboard
- rotas novas sem choque direto com customização
- novas installation configs

### Classe C — alto risco

- migrations
- models centrais
- controllers de contas, conversas, inboxes e widget
- services de canais
- extension system
- policies e auth
- widget SDK

## Checklist técnica de sync

### Banco e schema

- existem migrations novas?
- alguma migration conflita com tabelas ou campos customizados do fork?
- installation configs novas precisam ser absorvidas?
- houve mudança em enums ou JSONB usados pelo fork?

### APIs e rotas

- config/routes.rb mudou em áreas customizadas?
- houve mudança em endpoints do dashboard, widget, auth ou public APIs?
- algum payload de webhook, message ou conversation mudou?

### Frontend

- houve mudança em globalConfig?
- menus, auth v3, widget ou portal foram alterados?
- algum asset ou referência a brand assets foi reintroduzido?

### Enterprise e extension system

- novos prepend_mod_with/include_mod_with foram adicionados?
- novos gates enterprise? foram introduzidos no core?
- o fork ainda consegue manter sua política de variant?

### Integrações externas

- Meta/WhatsApp/Facebook API version mudou?
- auth providers tiveram ajuste?
- novos canais foram adicionados?

## Estratégia de resolução de conflito

- prefira manter upstream intacto e reaplicar patch do fork em cima dele, quando o patch for pequeno e bem entendido;
- prefira manter o patch do fork quando ele expressar decisão de produto explícita;
- se o conflito toca em arquitetura central, documente a decisão no mesmo momento.

## Teste mínimo após sync

- login e logout
- load do dashboard
- listagem e abertura de conversa
- envio e recebimento de mensagem em pelo menos um canal principal
- widget embedded
- webhook outbound básico
- jobs Sidekiq principais
- telas ou fluxos customizados do fork

## Registro de divergências

Mantenham um changelog interno por sync com quatro blocos:
- mudanças absorvidas do upstream
- conflitos resolvidos preservando upstream
- conflitos resolvidos preservando o fork
- conflitos adiados com risco conhecido

## Recomendação operacional

Se o fork começar a acumular muitas resoluções Classe C por ciclo, isso é sinal de que a estratégia de customização precisa ser reavaliada e empurrada mais para custom/, configs ou camadas de apresentação.
