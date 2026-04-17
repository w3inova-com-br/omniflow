# Subsistema — Enterprise, AI and Extension System

## Escopo

Este é o subsistema que mais muda a estratégia de fork. O Chatwoot não trata enterprise/ como pasta decorativa; ele injeta comportamento no core com prepend/include/extend e ainda prevê uma camada custom/ adicional.

## Arquivos centrais

- ../chatwoot/config/initializers/01_inject_enterprise_edition_module.rb
- ../chatwoot/lib/chatwoot_app.rb
- ../chatwoot/config/application.rb
- ../chatwoot/enterprise/
- ../chatwoot/app/models/account.rb
- ../chatwoot/app/models/conversation.rb
- ../chatwoot/app/models/message.rb
- ../chatwoot/lib/captain/
- ../chatwoot/enterprise/app/models/captain/
- ../chatwoot/enterprise/app/services/

## Mecanismo de extensão

O ponto-chave é ChatwootApp.extensions:
- se houver custom/, a ordem é enterprise e custom;
- se não houver custom/, a ordem é enterprise;
- classes e módulos chamam prepend_mod_with, include_mod_with e extend_mod_with para injetar extensão por convenção.

Isso significa que o produto já tem uma base nativa para customizações isoladas, ainda que ela não elimine a necessidade de editar core em todos os casos.

## Impacto direto no fork

- Nem toda alteração precisa viver como diff bruto no core.
- Em muitos casos, um fork sustentável deve preferir custom/ e pontos de extensão antes de reescrever arquivos centrais.
- O custo de merge sobe muito quando o fork ignora esse mecanismo e edita diretamente tudo o que poderia ser sobreposto.

## Captain / IA

Captain é profundamente acoplado ao domínio e ao Enterprise:
- assistants
- documents
- tools
- copilot threads/messages
- tasks de rewrite, summarize, suggestion
- embeddings e integrações LLM

Se o fork não pretende usar Captain, isso precisa virar decisão explícita de produto e de código.

## Outros pontos Enterprise críticos

- SAML/SSO
- custom roles
- SLA policies
- billing e plan limits
- reporting enrichments
- views e rotas condicionadas a enterprise
- audit classes enterprise

## Riscos principais

- conflitos de method resolution order com prepend;
- comportamento divergente entre community, enterprise e custom;
- rotas e UI condicionadas a ChatwootApp.enterprise?;
- acoplamento escondido em models, presenters e jobs aparentemente OSS.

## Estratégia prática para o fork

- Antes de editar core, pergunte: isso pode viver em custom/?
- Catalogue quais módulos já recebem prepend_mod_with/include_mod_with.
- Defina logo no início se o fork será:
  - community simplificado;
  - self-hosted enterprise-like;
  - fork híbrido com custom layer própria.
- Se o fork remover Captain ou partes Enterprise, mapeie rotas, policies, menus, jobs e settings afetados.

## Regra de ouro

Sem entender extension system, qualquer fork do Chatwoot vira uma coleção de conflitos manuais com upstream.
