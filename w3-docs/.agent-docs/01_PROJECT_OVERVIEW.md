# Chatwoot — Project Overview

## Descrição do projeto

Chatwoot é uma plataforma moderna de atendimento ao cliente, open source e self-hosted, voltada para operações de suporte que precisam consolidar conversas de diferentes canais em um inbox único. O projeto combina atendimento humano, automações, relatórios operacionais, help center e uma camada crescente de IA por meio do Captain.

A proposta do produto é entregar controle operacional e de dados sem depender de um SaaS fechado. Isso explica a forte ênfase em deploy self-hosted, integrações, canais de mensageria e extensibilidade via APIs, webhooks e apps internos.

## Problema que resolve

- Centralizar conversas fragmentadas entre webchat, email e canais sociais.
- Dar contexto operacional para agentes e equipes dentro de um único workspace.
- Automatizar parte do fluxo com regras, bots, respostas prontas, campanhas e IA.
- Permitir deploy próprio, integrações customizadas e controle sobre dados e infraestrutura.

## Usuários e clientes alvo

- Times de suporte ao cliente
- Operações de atendimento e CX
- Empresas que precisam de solução omnichannel self-hosted
- Times que querem substituir ferramentas como Intercom ou Zendesk por uma stack controlável
- Equipes que precisam embutir IA, automações e integrações no atendimento

## Funcionalidades principais

- Inbox omnichannel para website, email, WhatsApp, Facebook, Instagram, Twitter, Telegram, Line, SMS e outros canais.
- Gestão de conversas com status, prioridade, labels, teams, assignee e notas internas.
- Gestão de contatos com atributos customizados, segmentação e histórico.
- Automação com regras, macros, canned responses, auto-assignment e capacity policies.
- Help center com artigos, categorias, portais e embeddings para busca/IA.
- APIs e webhooks para integração externa e provisionamento.
- Tempo real com ActionCable para inbox, presença e atualização instantânea.
- Camada de IA Captain para assistentes, documentos, tarefas e copilot threads.
- Relatórios, CSAT, métricas operacionais e exportação.

## Funcionalidades fora do escopo

- Não é uma biblioteca headless pequena; trata-se de uma aplicação de produto completa.
- Não é um CRM generalista de vendas; o foco principal é suporte e atendimento conversacional.
- Não é apenas widget web; o valor central está na orquestração omnichannel.
- Não é apenas um backend API-only por padrão; o dashboard web é parte estrutural do produto, embora exista modo API-only.

## Links externos relevantes

- Site e documentação do produto: https://www.chatwoot.com/help-center
- Documentação geral: https://www.chatwoot.com/docs
- Deploy: https://chatwoot.com/deploy
- Variáveis de ambiente: https://www.chatwoot.com/docs/self-hosted/configuration/environment-variables/
- Captain AI docs: https://chwt.app/captain-docs
- Guia de tradução: https://www.chatwoot.com/docs/contributing/translating-chatwoot-to-your-language

## Histórico de versões e release state

- package.json: 4.13.0
- VERSION_CW: 4.13.0
- Branching model documentado: git-flow com develop como branch base e master como linha estável.
- Último commit analisado: 2026-04-16 19:03:04 +0530

## Sinais de maturidade

- Mais de 6000 commits no histórico analisado.
- CI paralela para backend e frontend.
- Cobertura de rotas API documentada em swagger/.
- Padrões claros de lint, test, hooks e organização por domínio.
- Forte presença de infraestrutura de observabilidade, integrações e deployment.
