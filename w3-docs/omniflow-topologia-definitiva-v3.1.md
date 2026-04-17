# Briefing Técnico — Topologia Definitiva Omniflow W3
## Versão 3.1 — Revisão de Roles, Robôs, Coexistência e Status de Conversas

> Substitui `omniflow-topologia-definitiva-v3.md` (v3.0).
> Ajustes: redefinição de roles (sem CRUD), modelo de Robô desacoplado da Conta,
> estrutura de conta flexível, dois eixos de status de conversa, WhatsApp Groups no radar.

---

## Decisões Confirmadas

| # | Decisão | Status |
|---|---------|--------|
| D-01 | Fork do Chatwoot como produto Omniflow | ✅ Confirmada |
| D-02 | Chatwoot Fork como único entry point do webhook Meta | ✅ Confirmada |
| D-03 | `nfm_reply` preservado via fix cirúrgico no fork | ✅ Confirmada |
| D-04 | OmniflowWebhookJob (Sidekiq async) para dispatch ao Windmill | ✅ Confirmada |
| D-05 | API REST do Chatwoot para injeção de mensagens do Windmill | ✅ Confirmada — zero esforço |
| D-06 | Traefik sem bifurcação — um destino único | ✅ Confirmada |
| D-07 | Embedded Signup com Meta App Omniflow | ✅ Já funciona — reclassificado para config |
| D-08 | Roles existentes mantidos — sem criar ou excluir roles | ✅ Confirmada nesta versão |
| D-09 | Trigger de provisionamento é criação de Robô, não de Conta | ✅ Confirmada nesta versão |
| D-10 | Status de conversa gerido exclusivamente pelo Omniflow/PostgreSQL | ✅ Confirmada nesta versão |

---

## 1. Arquitetura de Mensagens — Fluxos Completos

O projeto define **dois caminhos de envio** que nunca se misturam.

---

### 1.1 Caminho ROBÔ → WhatsApp

```
Windmill processa lógica de negócio
  │
  ├─► Meta Cloud API (envio primário — todos os tipos suportados)
  │     POST /messages
  │       type: text | interactive (button/list/flow) | template | image | document | audio
  │
  └─► Chatwoot API (replicação para histórico)
        POST /api/v1/accounts/{id}/conversations/{conv_id}/messages
        { message_type: "outgoing", content: "...", private: false }
```

**Regras:**
- O Windmill é o único remetente direto ao WhatsApp API neste caminho.
- Toda mensagem enviada ao WhatsApp DEVE ser replicada ao Chatwoot (histórico unificado).
- O Chatwoot não envia por conta própria enquanto a conversa está em `handler_type: robot`.

---

### 1.2 Caminho HUMANO → WhatsApp

```
Agente humano digita resposta no Chatwoot UI
  │
  └─► Chatwoot envia via Meta Cloud API (nativo — sem mudança)
        │
        └─► Windmill NÃO é notificado
              Nenhum webhook outbound disparado para este evento
              Justificativa: conversa humano ↔ usuário é escopo exclusivo do Chatwoot
```

**Regras:**
- Respostas humanas são responsabilidade exclusiva do Chatwoot.
- Windmill não monitora, não reage, não é notificado de replies de agentes.
- **Exceção futura explícita:** automações pós-atendimento (ex: pesquisa de satisfação
  disparada após conversa humana fechada) usarão evento específico `conversation_resolved`
  no MOD-WEBHOOK-INBOX, configurado **explicitamente** por inbox. Não é comportamento padrão.

---

### 1.3 Diagrama Consolidado

```
WhatsApp Cloud API (Meta)
        │
        ▼
Chatwoot Fork (único entry point)
        │
        ├─► Abre/atualiza conversa no Omniflow
        │     conversation.handler_type derivado do modo do inbox
        │
        ├─► [handler_type == robot]
        │     OmniflowWebhookJob → Windmill (eventos assinados no inbox webhook)
        │       └─► Windmill processa
        │             ├─► Meta API → mensagem ao usuário        [caminho 1.1]
        │             └─► Chatwoot API → registra no histórico  [caminho 1.1]
        │
        └─► [handler_type == human]
              Conversa entra na fila de atendimento
              Agente responde → Chatwoot → Meta API             [caminho 1.2]
              (Windmill não é acionado)
```

---

## 2. Status de Conversas — Dois Eixos

A gestão de status das conversas é **responsabilidade exclusiva do Omniflow/PostgreSQL**.
O Windmill pode ler e atualizar via API, mas não armazena estado de conversa próprio além
do que o Redis do Windmill precisa para sua máquina de estados interna.

---

### 2.1 Eixo 1 — handler_type (HUMANO ou ROBÔ)

Define quem está conduzindo a conversa neste momento.

| handler_type | Webhook para Windmill? | Visível para Agent? | Visível para Supervisor? | Cor na UI |
|---|---|---|---|---|
| `human` | ❌ Não | ✅ Sim, na fila | ✅ Sim | Cor padrão (a definir) |
| `robot` | ✅ Sim (eventos configurados) | ❌ Não — fora da fila | ✅ Sim — read-only "Monitoramento" | Cor diferenciada (a definir) |

**Regra de visibilidade:**
- Agents veem apenas conversas `handler_type: human` em sua fila.
- Supervisors veem todas as conversas: humanas (na fila) e de robô (em painel de monitoramento, somente leitura).
- A separação visual é por cor e/ou seção na sidebar.

**Transição de handler_type:**
- `robot → human`: Supervisor pode "assumir" uma conversa robô. A conversa entra na fila de atendimento e o Windmill para de receber webhooks para ela.
- `human → robot`: SuperAdmin ou Supervisor pode delegar uma conversa humana de volta ao robô (se o inbox tiver robô associado).
- Toda transição é registrada no histórico da conversa com timestamp e autor.

---

### 2.2 Eixo 2 — Status por handler_type

**Para conversas HUMANAS — status gerido pelo Omniflow/PostgreSQL:**

| Status | Descrição |
|--------|-----------|
| `Aberta` | Aguardando ou em atendimento por agente |
| `Pendente` | Aguardando resposta do usuário |
| `Fechada` | Atendimento encerrado |

Estes são os statuses existentes do Chatwoot (`open`, `pending`, `resolved`).
Nenhuma mudança de modelo necessária.

**Para conversas ROBÔ — status gerido pelo Windmill via Redis:**

O status do robô é a fase atual na máquina de estados do workflow (ex: `coletando_dados`,
`aguardando_confirmacao`, `agendado`, `erro_clinnet`). Esses estados são definidos por
cada tipo de Robô (veja Seção 7) e gerenciados pelo Windmill em Redis.

O Omniflow armazena apenas o **status_label** (string livre) que o Windmill envia via API
para exibição no painel de monitoramento do Supervisor. Não há enum fixo no PostgreSQL para
status de robô — a string vem do Windmill.

```
Migration (MOD-CONV-STATUS):
conversations tabela
  + handler_type  :integer, default: 0  (enum: human: 0, robot: 1)
  + robot_status_label :string          (null quando human; atualizado pelo Windmill via API)
  + handler_changed_at :datetime
  + handler_changed_by_id :integer (FK account_users)
```

---

### 2.3 MOD-CONV-STATUS — Implementação

```
Arquivo: db/migrate/XXXXXX_add_handler_type_to_conversations.rb
Arquivo: app/models/conversation.rb (adicionar enum + scopes)
Arquivo: app/javascript/... (cor por handler_type na lista de conversas)
Arquivo: app/javascript/... (painel "Monitoramento Robô" para supervisores)
Novo endpoint: PATCH /api/v1/accounts/{id}/conversations/{conv_id}/handler
  body: { handler_type: "human" | "robot", reason: "..." }
  autorização: apenas administrator ou superadmin
```

---

## 3. Webhook por Inbox com Filtros de Eventos (MOD-WEBHOOK-INBOX)

### 3.1 Problema com as alternativas atuais

| Opção | Limitação |
|-------|-----------|
| Webhook global (account level) | Recebe eventos de TODOS os inboxes — não filtrável por inbox |
| Webhook por inbox (nativo Chatwoot) | Não existe para outbound — só inbound (URL do Meta) |

### 3.2 Solução no fork

```
MOD-WEBHOOK-INBOX
Model novo: app/models/inbox_webhook.rb
Migration: inbox_webhooks (inbox_id, url, subscriptions jsonb, secret, active)
UI: aba "Webhooks" nas configurações de cada inbox (acesso: SuperAdmin apenas)
```

**Schema JSON:**

```json
{
  "inbox_id": 42,
  "url": "https://windmill.w3.sampa.br/api/w/ecossistema-omniflow-w3inova/webhooks/p/...",
  "secret": "...",
  "active": true,
  "subscriptions": [
    "message_created",
    "conversation_created",
    "conversation_status_changed",
    "wa_flow_response",
    "handler_type_changed"
  ]
}
```

**Catálogo de subscriptions:**

| Evento | Descrição |
|--------|-----------|
| `message_created` | Nova mensagem recebida do usuário |
| `conversation_created` | Nova conversa aberta |
| `conversation_status_changed` | Mudança de status humano (open/pending/resolved) |
| `conversation_assigned` | Atribuição de agente |
| `wa_flow_response` | Resposta de WA Flow (nfm_reply) — novo no fork |
| `handler_type_changed` | Conversa transitou entre robot↔human — novo no fork |
| `contact_created` | Novo contato criado |

---

## 4. Remoção Enterprise — Sprint Urgente

**Prioridade: MÁXIMA. Executar em paralelo com o Fork base (Etapa 0).**

### 4.1 O que remover

| Alvo | Localização | Identificação |
|------|-------------|---------------|
| Diretório `/enterprise` inteiro | Raiz do projeto | `rm -rf enterprise/` |
| Guards enterprise em models | `app/models/**/*.rb` | `grep -r "enterprise?\|EE::" --include="*.rb"` |
| Guards enterprise em controllers | `app/controllers/**/*.rb` | `grep -r "EE::\|current_account\.enterprise" --include="*.rb"` |
| Banners "Upgrade to Enterprise" | `app/javascript/**` | `grep -ri "upgrade\|enterprise\|premium" --include="*.vue"` |
| Modais de licença/compra | `app/javascript/**` | `grep -ri "license\|billing\|plan_" --include="*.vue"` |
| Avisos de nova versão disponível | `app/javascript/**` | `grep -ri "version_check\|update_available\|newVersion"` |
| Check remoto de versão/telemetria | `app/services/**` | `grep -r "version_check\|telemetry\|chatwoot\.com" --include="*.rb"` |
| Limites de plano por conta | Models e controllers | `grep -r "plan_limit\|max_agents\|seats_" --include="*.rb"` |

### 4.2 O que preservar intacto

- Todo o sistema de canais (`Channel::*`)
- `Conversation`, `Contact`, `Message`, `Account`
- Sistema de automações, labels, times, relatórios nativos
- API REST completa (`/api/v1/`)
- Console `/super_admin` (preservar, validar funcionamento sem enterprise)
- Sistema de webhooks global (base para MOD-WEBHOOK-INBOX)

### 4.3 Critério de conclusão

Build passa sem referências a `EE::`, `enterprise?`, `upgrade_plan`, `license_key`.
Nenhum banner, modal ou menu aponta para features enterprise.
`/super_admin` funciona plenamente sem módulo enterprise carregado.

---

## 5. Estrutura de uma Conta Omniflow

### 5.1 Estado inicial

Uma conta recém-criada nasce **completamente vazia**:
- Sem usuários (nenhum agente ou supervisor)
- Sem inboxes
- Sem robôs
- Sem conversas

Todos os componentes são adicionados pelo SuperAdmin conforme a necessidade do cliente.

### 5.2 Componentes da conta (todos opcionais e independentes)

```
Account
  ├── Agents (0..N)       — adicionados pelo SuperAdmin
  ├── Supervisors (0..N)  — adicionados pelo SuperAdmin
  ├── Inboxes (0..N)      — criados pelo SuperAdmin
  │     ├── WhatsApp API
  │     ├── WhatsApp API Coexistência
  │     └── Outros canais (Email, Telegram, Instagram, etc.)
  └── Robots (0..N)       — criados pelo SuperAdmin
        └── associados a um ou mais Inboxes
```

**Combinações válidas:**
- Conta com apenas 1 inbox WhatsApp e 1 robô (sem agentes)
- Conta com vários agentes e inboxes sem nenhum robô
- Conta com robô em 1 inbox e atendimento humano em outro
- Conta com apenas supervisores (sem agentes) para monitoramento

### 5.3 Tipos de Inbox WhatsApp

| Tipo | Descrição | Observação |
|------|-----------|------------|
| **WhatsApp API** | Conexão padrão via Meta Cloud API | Modo usual |
| **WhatsApp API Coexistência** | Mesmo número compartilhado com outra solução Meta | ⚠️ Incompatível com WhatsApp Groups API |

O tipo de inbox é definido na criação. Impacta as funcionalidades disponíveis
(ex: coexistência bloqueia Groups API).

### 5.4 Configuração de modo do inbox (automation_mode)

Ao criar um inbox, o SuperAdmin define o modo de operação padrão para novas conversas
iniciadas por aquele inbox. É uma **configuração de criação** editável posteriormente:

| Modo | Comportamento padrão de novas conversas |
|------|----------------------------------------|
| `human` | Conversa nasce com `handler_type: human` — entra na fila de atendimento |
| `robot` | Conversa nasce com `handler_type: robot` — enviada ao Windmill; agents não veem |
| `hybrid` | Conversa nasce com `handler_type: robot`; supervisor pode transitar para human |

**Importante:** esta configuração define o *ponto de partida* da conversa.
O `handler_type` da conversa individual pode ser alterado por Supervisor/SuperAdmin
a qualquer momento, independente do modo do inbox.

---

## 6. Robôs — Modelo e Provisionamento (MOD-07 revisado)

### 6.1 O Robô como entidade própria

Um Robô é um recurso criado **pelo SuperAdmin dentro de uma conta**, associado
a um ou mais inboxes. Uma conta pode ter múltiplos robôs, e pode não ter nenhum.

```
Migration (MOD-07):
omniflow_robots tabela
  account_id         :integer, FK
  name               :string
  robot_type         :string   (ex: "AgendamentoClinnet", "GenericEmpty", "AtendimentoFAQ")
  status             :integer  (enum: provisioning: 0, ready: 1, configuring: 2, error: 3)
  windmill_workspace :string   (retornado pelo Windmill após provisionamento)
  windmill_path      :string   (path do flow/script no Windmill)
  provisioned_at     :datetime
  notes              :text     (campo livre para anotações dos analistas)
```

### 6.2 Trigger: criação do Robô (não da Conta)

O provisionamento no Windmill acontece quando o **SuperAdmin cria um novo Robô**,
não quando a conta é criada. Uma conta pode existir indefinidamente sem robôs.

```
Trigger: after_create em OmniflowRobot
Job: app/jobs/omniflow_robot_provisioned_job.rb

Payload enviado ao Windmill:
{
  account_id: ...,
  robot_id: ...,
  robot_type: "AgendamentoClinnet",  // determina qual template de workflow usar
  robot_name: "...",
  provisioned_at: ISO8601
}
```

### 6.3 Tipos de Robô e o que o Windmill provisiona

| Tipo | O que o Windmill cria | Scripts incluídos? |
|------|-----------------------|-------------------|
| `AgendamentoClinnet` | Workspace + flow skeleton de agendamento + variáveis de ambiente | Scripts de template (configurar Clinnet depois) |
| `GenericEmpty` | Workspace + áreas vazias (inputs, scripts, outputs) | ❌ Nenhum script — analistas W3 configuram |
| `AtendimentoFAQ` | Workspace + flow skeleton de FAQ + KB placeholder | Scripts de template mínimos |

**Fluxo pós-provisionamento (tipo GenericEmpty ou qualquer tipo):**

```
SuperAdmin cria Robô → OmniflowRobotProvisionedJob
  │
  └─► Windmill cria infraestrutura:
        - Workspace isolado por robô
        - Áreas/seções provisionadas e nomeadas
        - Variáveis de ambiente criadas (vazias ou com defaults)
        - Flow skeleton sem scripts funcionais
        robot.status → :configuring
        robot.windmill_workspace, robot.windmill_path ← retornados pelo Windmill
  │
  └─► Analista W3 entra no Windmill
        - Acessa workspace do robô
        - Configura scripts nas áreas já provisionadas
        - Testa o flow
        - Notifica SuperAdmin
  │
  └─► SuperAdmin associa o Robô ao Inbox desejado
        robot.status → :ready
        inbox.automation_mode → "robot" ou "hybrid"
```

### 6.4 Associação Robô → Inbox

Um robô pode ser associado a múltiplos inboxes da mesma conta.
Um inbox pode ter no máximo um robô ativo por vez.

```
omniflow_robot_inboxes tabela
  robot_id  :integer, FK
  inbox_id  :integer, FK
  active    :boolean, default: true
  UNIQUE (inbox_id) onde active = true
```

---

## 7. Multi-Tenant — Revisão

### 7.1 O que o Chatwoot já oferece

O Chatwoot isola dados por `Account`. Cada conta tem seus próprios:
inboxes, contatos, agentes, conversas, labels, times e automações.
Este modelo é preservado integralmente no fork.

### 7.2 O que precisa ser revisado

| Item | Status | Ação no fork |
|------|--------|-------------|
| Isolamento de dados por Account | ✅ Nativo | Verificar ausência de vazamentos cross-account |
| Console `/super_admin` | ⚠️ Validar sem enterprise | Testar criação/edição de contas sem módulo EE |
| Limites de plano por conta | ❌ Enterprise | Remover (Omniflow flat — sem tiers) |
| Cadastro de agentes/supervisores | ⚠️ Qualquer admin hoje | Restringir ao SuperAdmin (ver Seção 8) |
| Criação de Robôs por conta | ❌ Não existe | MOD-07 |

---

## 8. Roles — Redefinição de Permissões

### 8.1 Premissa: sem criar nem excluir roles

Os três roles existentes são mantidos. O que muda é o **conjunto de permissões**
atribuído a cada um no fork.

### 8.2 Mapeamento de capacidades por role

| Capacidade | Agent | Supervisor | SuperAdmin |
|-----------|-------|-----------|-----------|
| Ver e responder suas próprias conversas | ✅ | ✅ | ✅ |
| Ver conversas de todos os agentes | ❌ | ✅ | ✅ |
| Ver conversas em modo robô (monitoramento) | ❌ | ✅ read-only | ✅ |
| Transitar conversa robot→human | ❌ | ✅ | ✅ |
| Transitar conversa human→robot | ❌ | ✅ | ✅ |
| Adicionar/remover agents e supervisors | ❌ | ❌ | ✅ |
| Criar/editar/excluir Inboxes | ❌ | ❌ | ✅ |
| Criar/excluir Robôs | ❌ | ❌ | ✅ |
| Associar Robô a Inbox | ❌ | ❌ | ✅ |
| Configurar webhooks por inbox | ❌ | ❌ | ✅ |
| Configurar automações, labels, times | ❌ | ✅ | ✅ |
| Exportar conversas e relatórios | ❌ | ✅ | ✅ |
| Acessar `/super_admin` | ❌ | ❌ | ✅ |
| Criar/excluir contas (outros clientes) | ❌ | ❌ | ✅ (via /super_admin) |

### 8.3 Mudanças em relação ao Chatwoot upstream

No Chatwoot upstream, o role `administrator` (= Supervisor no Omniflow) tem acesso a
configurações de inboxes, agentes e conta. No fork, essas capacidades são **removidas**
do `administrator` e **restritas ao `superadmin`**.

```
MOD-ROLES-PERMISSIONS
Arquivos a modificar:
  app/policies/inbox_policy.rb
  app/policies/account_user_policy.rb
  app/controllers/api/v1/accounts/inboxes_controller.rb
  app/javascript/.../settings/ (ocultar seções para administrator)
Critério: administrator não acessa Settings > Inboxes, Settings > Agents, Settings > Robots
```

### 8.4 Cadastro de agentes e supervisores

**Apenas SuperAdmin** pode adicionar ou remover usuários de uma conta.
Implicação: a conta cliente não tem self-service de gestão de usuários.
A W3 Inova gerencia o provisionamento via `/super_admin`.

---

## 9. MOD-06 — Embedded Signup: Configuração, não Código

> O Chatwoot community atual já tem Embedded Signup habilitado com o Meta App do Omniflow.
> O App Meta está aprovado, configurado e funcionando em produção.
> Não há desenvolvimento necessário.

```
FORK_DEPLOY_CHECKLIST.md — Embedded Signup
  ☐ WHATSAPP_APP_ID = <app_id do Meta App Omniflow>
  ☐ WHATSAPP_APP_SECRET = <keyring: PRD.SVC.META.omniflow.app_secret>
  ☐ Testar fluxo de Embedded Signup em staging antes de produção
```

---

## 10. WhatsApp Groups API — No Radar

**Sem sprint comprometido.** Registrado para análise futura.

**Potencial de uso:** módulo de gestão de grupos de ofertas e de comunidades por conta.

**Restrições que precisam ser avaliadas antes de qualquer comprometimento:**

| Restrição | Impacto |
|-----------|---------|
| Máximo 8 participantes por grupo | Limita casos de uso a grupos pequenos |
| Requer Official Business Account (OBA) | Processo de aprovação Meta por cliente |
| **Incompatível com WhatsApp API Coexistência** | Clientes em coexistência não podem usar |
| Sem mensagens interativas ou WA Flow | Robô no grupo limitado a texto e templates |

**Schema do BD precisaria de novo modelo** (`Channel::WhatsappGroup`, `GroupParticipant`,
`GroupMessage`) pois o schema atual é 1-to-1 e grupos são N-to-N.

**Ativação:** demanda explícita de cliente com OBA verificado.

---

## 11. Modificações Consolidadas do Fork

### Prioridade Máxima — viabilizam topologia e fork limpo

| ID | Nome | Sprint |
|----|------|--------|
| MOD-ENTERPRISE | Remoção de `/enterprise`, UI premium e avisos de versão | Sprint 1 ⚡ |
| MOD-01 | Preservar `nfm_reply` no pipeline WhatsApp | Etapa 1 |
| MOD-02 | `OmniflowFlowListener` (Wisper) | Etapa 1 |
| MOD-03 | `OmniflowWebhookJob` com retry Sidekiq | Etapa 1 |

### Prioridade Alta — operação e estrutura de conta

| ID | Nome | Sprint |
|----|------|--------|
| MOD-04 | Injeção de mensagens Windmill → Chatwoot via API REST | ✅ Zero esforço — já funciona |
| MOD-05 | Captura de flows desconhecidos (`unknown_flows`) | Etapa 2 |
| MOD-CONV-STATUS | `handler_type` + `robot_status_label` em `conversations` | Sprint 2 |
| MOD-07 | `OmniflowRobot` model + `OmniflowRobotProvisionedJob` | Sprint 2 |
| MOD-WEBHOOK-INBOX | Webhook outbound por inbox com event subscriptions | Sprint 3 |

### Prioridade Média — roles e coexistência

| ID | Nome | Sprint |
|----|------|--------|
| MOD-08 | `automation_mode` por inbox (configuração de criação) | Sprint 3 |
| MOD-ROLES-PERMISSIONS | Redefinição de permissões por role (sem criar roles novos) | Sprint 4 |

### Configuração — não é código, é checklist de deploy

| ID | Nome |
|----|------|
| MOD-06 | Embedded Signup com Meta App Omniflow → `FORK_DEPLOY_CHECKLIST.md` |

### Futuro — gatilho por demanda

| ID | Nome | Gatilho |
|----|------|---------|
| MOD-GROUPS | WhatsApp Groups API — aderência de schema + módulo de grupos | Demanda de cliente + OBA verificado |

---

## 12. Plano de Sprints Consolidado

```
╔══════════════════════════════════════════════════════════════════════╗
║ ETAPA 0  (semana 1)                                                  ║
║   Fork base, CI, FORK_CHANGES.md, FORK_DEPLOY_CHECKLIST.md          ║
╠══════════════════════════════════════════════════════════════════════╣
║ SPRINT 1  (semana 1 — paralelo ao Etapa 0)  ⚡ URGENTE              ║
║   MOD-ENTERPRISE: remover /enterprise + UI premium + avisos versão   ║
║   Validar /super_admin funciona sem módulo enterprise               ║
╠══════════════════════════════════════════════════════════════════════╣
║ ETAPA 1  (semanas 2–3)                                               ║
║   MOD-01: preservar nfm_reply                                        ║
║   MOD-02: OmniflowFlowListener                                       ║
║   MOD-03: OmniflowWebhookJob + retry policy                          ║
║   Teste: WA Flow response chega ao Windmill com payload completo     ║
║   Remover bifurcação Traefik (após MOD-03 testado)                   ║
╠══════════════════════════════════════════════════════════════════════╣
║ SPRINT 2  (semanas 2–3 — paralelo ao Etapa 1)                        ║
║   Multi-tenant review (isolamento, super_admin, remoção de tiers)    ║
║   MOD-CONV-STATUS: handler_type + robot_status_label + endpoint      ║
║   MOD-07: OmniflowRobot model + RobotProvisionedJob + associação     ║
╠══════════════════════════════════════════════════════════════════════╣
║ ETAPA 2  (semanas 3–4)                                               ║
║   MOD-05: unknown_flows model + migration                            ║
║   Refatorar Windmill receiver (payload agora vem do Chatwoot Fork)   ║
║   Atualizar chatwoot_api.ts no Windmill (injetar mensagens)          ║
║   Testar matriz de resiliência                                       ║
╠══════════════════════════════════════════════════════════════════════╣
║ SPRINT 3  (semanas 3–4 — paralelo ao Etapa 2)                        ║
║   MOD-08: automation_mode por inbox + UI de criação de inbox         ║
║   MOD-WEBHOOK-INBOX: webhook outbound por inbox com event subs       ║
║   Tipos de inbox WhatsApp (API vs Coexistência)                      ║
╠══════════════════════════════════════════════════════════════════════╣
║ SPRINT 4  (semanas 4–5)                                              ║
║   MOD-ROLES-PERMISSIONS: redefinição de capacidades por role         ║
║   UI: ocultar configurações de conta para role administrator         ║
║   UI: painel "Monitoramento Robô" para supervisores (read-only)      ║
║   UI: indicador de cor por handler_type na lista de conversas        ║
╠══════════════════════════════════════════════════════════════════════╣
║ ETAPA 3  (semanas 5–6)                                               ║
║   Estabilização em produção, monitoramento ativo                     ║
║   Documentar todos os arquivos em FORK_CHANGES.md                   ║
╠══════════════════════════════════════════════════════════════════════╣
║ SPRINT FUTURO  (sem data — gatilho: demanda de cliente)              ║
║   MOD-GROUPS: WhatsApp Groups API — módulo de grupos/comunidades     ║
╚══════════════════════════════════════════════════════════════════════╝
```

---

## 13. Decisões em Aberto — ADR Pendente

| # | Decisão | Opções | Recomendação |
|---|---------|--------|--------------|
| 1 | Timeout de sessão WA Flow sem resposta | 5 / 15 / 30 min | 15 min com mensagem de retomada |
| 2 | Mensagem de fallback quando Windmill offline | Genérica / Por tipo de falha | Por tipo de falha |
| 3 | Retry policy `OmniflowRobotProvisionedJob` | 3x backoff / 5x linear | 3x backoff (5s, 30s, 5min) |
| 4 | WA Flow display para supervisores | JSON bruto / Campos formatados | Campos formatados + toggle JSON |
| 5 | Cor das conversas por handler_type na UI | Definir paleta | A definir com identidade W3 Inova |
| 6 | Quem pode alterar handler_type de uma conversa | Supervisor / SuperAdmin / Ambos | Ambos — Supervisor no dia a dia |
| 7 | robot_status_label atualizado pelo Windmill: polling ou push | Polling Omniflow → Windmill / Push Windmill → Chatwoot API | Push via PATCH no endpoint MOD-CONV-STATUS |
| 8 | Inbox WhatsApp Coexistência: warning no UI | Sim (bloquear Groups API) / Não | Sim — avisar na criação |
| 9 | Gatilho de ativação de canais não-WhatsApp (Email, TG) | Volume / Demanda de cliente | Demanda explícita |
| 10 | Groups API: `Channel::Whatsapp` extendido vs `Channel::WhatsappGroup` novo | Extender / Separar | Separar — evita acoplamento de schema |

---

## 14. Instruções para o Agente Implementador

1. **Etapa 0 e Sprint 1 em paralelo** — fork limpo de enterprise é pré-requisito para qualquer ambiente público ou de staging.
2. **MOD-01 é o desbloqueador da topologia** — sem preservar `nfm_reply`, nada funciona. Implementar e testar antes de qualquer outra modificação de fluxo.
3. **Não remover bifurcação Traefik antes de MOD-03 testado** — remoção prematura deixa WA Flows sem roteamento.
4. **Windmill receiver muda de assinatura** — antes acionado pelo Meta via Traefik, agora acionado pelo Chatwoot Fork. Scripts existentes precisam ser adaptados para o novo formato de payload.
5. **`FORK_CHANGES.md` é obrigatório** — cada arquivo modificado tem entrada antes do commit.
6. **Testar sempre com Chatwoot 4.9+** — versão anterior mascara o bug de forward da comunidade.
7. **MOD-06 é checklist de deploy, não código** — verificar `FORK_DEPLOY_CHECKLIST.md` antes de qualquer deploy de staging.
8. **MOD-07: trigger é Robot, não Account** — não adicionar hook em `Account::after_create`. O job só dispara quando SuperAdmin cria um `OmniflowRobot`.
9. **handler_type default deriva do inbox.automation_mode** — ao criar uma conversa, o sistema lê o modo do inbox e atribui o handler_type correspondente automaticamente.
10. **Roles: ajuste de permissão, não de modelo** — não criar tabelas novas de roles. Alterar policies e ocultar UI para o role `administrator`.
