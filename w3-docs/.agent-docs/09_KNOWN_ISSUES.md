# Chatwoot — Known Issues

## Leituras desta seção

Os itens abaixo foram compilados a partir de comentários TODO/FIXME/DEPRECATED/HACK/BUG e da estrutura do repositório. Eles indicam áreas de atenção, não necessariamente bugs ativos em produção.

## Sinais quantitativos encontrados

### Marcadores por diretório

- app: 181
- spec: 69
- config: 15
- lib: 13
- enterprise: 7
- db: 2

### Marcadores por palavra-chave

- TODO: 133
- BUG: 79
- DEPRECATED: 54
- FIXME: 9
- HACK: 7
- XXX: 5

Observação: parte dos hits de BUG vem de stories, fixtures ou texto estático e não representa falha funcional real.

## TODOs críticos

- config/application.rb
  Há TODOs ligados à migração de plaintext para Active Record Encryption obrigatória. Mudanças em autenticação, MFA ou secrets devem tratar esse contexto com cuidado.

- app/controllers/api/v1/accounts/conversations_controller.rb
  Existe FIXME explícito para mover lógica para service object. Isso sugere acoplamento excessivo em uma área crítica do domínio.

- app/models/conversation.rb
  Há TODO para migrar precisão temporal e FIXME pedindo state machine para toggle_status. Não altere status de conversa sem revisar impactos de callbacks e relatórios.

- app/models/message.rb
  Há TODO para remover default_scope. Mudanças de ordenação e consultas devem considerar esse comportamento global.

- app/controllers/api/v1/widget/*
  Existem TODOs para limpeza de rotas, ajustes de payload e correções temporárias no widget público.

## TODOs de melhoria relevantes

- app/controllers/api/v1/accounts/contacts_controller.rb
  Indicativos de extração para finder/controller específico de custom attributes.

- app/controllers/api/v1/accounts/bulk_actions_controller.rb
  Payload de ações ainda pede alinhamento estrutural.

- lib/chatwoot_hub.rb
  TODO sugere troca futura de RestClient por HTTParty.

- lib/global_config_service.rb e lib/vapid_service.rb
  Há lógica legada marcada para depreciação.

- app/javascript/dashboard/components/ChatList.vue
  Componente grande com TODO explícito de decomposição.

- app/javascript/dashboard/components/widgets/WootWriter/*
  Editor e painel de resposta são apontados como grandes/hacky e pedem reestruturação.

## Limitações conhecidas

- Coexistência de padrões novos e legados no frontend.
  Há presença simultânea de Pinia, Vuex, components-next e componentes antigos.

- Overlay Enterprise.
  O core OSS não pode ser tratado isoladamente; há risco de drift se mudanças ignorarem enterprise/.

- Alta centralidade de Conversation e Message.
  Grande parte do comportamento operacional depende desses modelos, tornando regressões mais prováveis.

- APIs extensas e heterogêneas.
  O arquivo config/routes.rb concentra muitas superfícies públicas, privadas, widget e integrações.

## Dívida técnica estrutural

- Controllers com lógica ainda pedindo extração para services/finders.
- Componentes Vue grandes e parcialmente legados.
- Feature flags depreciadas ainda presentes em config/features.yml.
- Partes do sistema continuam em transição entre padrões antigos e novos.
- Dependência forte de callbacks em models complexos.

## Issues abertas inferidas pelo código

- Migração gradual para criptografia mais rígida.
- Limpeza de APIs antigas/deprecadas em inboxes e widget.
- Consolidação de frontend novo em components-next.
- Redução de complexidade de componentes de escrita e listagem de chats.
- Refinamento da separação entre controller e service em fluxos críticos de conversa.

## O que um agente deve fazer com isso

- Tratar comentários TODO em áreas centrais como contexto de arquitetura, não como licença para refactor amplo.
- Evitar limpar tudo de uma vez; mudanças devem ser cirúrgicas e focadas no fluxo realmente necessário.
- Se tocar widget, accounts API, conversas ou mensagens, revisar cuidadosamente TODOs locais antes de editar.
