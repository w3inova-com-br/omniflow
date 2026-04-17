# Chatwoot — Subsystems Index

Este índice é a Fase 2 da documentação do fork. O objetivo aqui não é só descrever a arquitetura, mas mapear os subsistemas que realmente concentram risco, esforço de merge e pontos de customização.

## Como usar este conjunto

1. Leia primeiro os subsistemas centrais do domínio.
2. Só depois leia frontend público e overlay Enterprise.
3. Se a intenção for fork de longa duração, leia em seguida 30_FORK_STRATEGY.md e 31_UPSTREAM_SYNC_PLAYBOOK.md.
4. Se a intenção for white-label ou produto derivado, leia 40_CUSTOMIZATION_MAP.md e 41_WHITE_LABEL_CHECKLIST.md.

## Ordem recomendada

1. subsystems/03_CONVERSATIONS_AND_MESSAGES.md
2. subsystems/02_CHANNELS_AND_INBOXES.md
3. subsystems/04_CONTACTS_AUTOMATION_AND_REPORTING.md
4. subsystems/01_AUTH_AND_ACCESS.md
5. subsystems/05_DASHBOARD_FRONTEND.md
6. subsystems/06_WIDGET_PORTAL_AND_PUBLIC_SURFACES.md
7. subsystems/07_ENTERPRISE_AI_AND_EXTENSION_SYSTEM.md

## Mapa rápido dos subsistemas

| Subsistema | Função | Risco de fork |
|-----------|--------|---------------|
| Auth e acesso | login, tokens, SSO, roles, policies | alto |
| Channels e inboxes | conectividade omnichannel e provedores | muito alto |
| Conversations e messages | núcleo operacional do produto | crítico |
| Contacts, automation e reporting | CRM leve, regras, métricas e jobs | alto |
| Dashboard frontend | UI principal do agente | alto |
| Widget, portal e superfícies públicas | SDK público, help center e páginas públicas | muito alto |
| Enterprise, AI e extension system | overlay, Captain, SLAs, billing e prepend modules | crítico |

## Pergunta prática que este bloco responde

Se vocês forem alterar qualquer parte do produto, estes documentos mostram:
- onde o fluxo realmente começa;
- quais arquivos concentram decisões centrais;
- quais áreas quebram fácil em merge com upstream;
- onde customizar com menor custo de manutenção.
