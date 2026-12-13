# 05. Arquitetura funcional da Clint CRM

Data da coleta: 13/12/2026. Escopo: relações observáveis entre módulos, entidades, regras de integridade, eventos e integrações da Clint, reconstruídas a partir da central de ajuda (ajuda.clint.digital), da referência pública da API (clint-api.readme.io, 90 operações) e do site comercial (useclint.com). Nenhum teste em conta real foi feito nesta etapa.

---

## 1. Como ler este documento

> **Aviso importante.** Tudo o que este documento disser sobre a arquitetura **interna** da Clint (bancos de dados, filas, serviços, provedores de nuvem, forma de armazenamento) é **inferência técnica**. A Clint não publica sua arquitetura. O que está descrito aqui são **relações observáveis**: o que a interface, os artigos de ajuda e a API mostram que acontece quando algo acontece. As hipóteses sobre o funcionamento interno estão isoladas na seção 9, cada uma com o indício que a originou.

### 1.1 Legenda de classificação

| Marca | Significado |
|---|---|
| **[DOC]** | Confirmada por documentação oficial: artigo da central de ajuda com passo a passo ou regra explícita, ou referência da API. |
| **[DOC-PROMO]** | Está em fonte oficial, mas é texto comercial ou promocional (site, artigos do tipo "A Clint é um CRM com IA que..."). Vale como promessa, não como funcionalidade descrita passo a passo. |
| **[DEM]** | Confirmada por demonstração: captura de tela oficial publicada num artigo. Vale para a data da captura. |
| **[INF]** | Inferência técnica: dedução a partir de indícios. Não confirmada. |
| **[NV]** | Não verificada: citada de passagem ou só em imagem, sem confirmação em texto. |
| **[NI]** | Não identificada: procurada e não encontrada em nenhuma fonte. |

Nos diagramas Mermaid, o rótulo de cada aresta ou mensagem começa com **doc** (documentado) ou **inf** (inferido). "doc" ali cobre tanto [DOC] quanto [DEM]; quando a fonte é só promocional, o rótulo diz "promo".

### 1.2 Notação das fontes

- `AJ 11334931` = artigo da central de ajuda com esse id. A URL completa de cada id citado está no Apêndice A.
- `API post_v1-deals-id` = operação da referência da API, em `https://clint-api.readme.io/reference/post_v1-deals-id`.
- `SITE /planos` = página `https://www.useclint.com/planos`.

### 1.3 Cuidados de leitura

- **Versão da plataforma.** A Clint lançou uma versão nova; a anterior deixou de funcionar em 02/11/2026. Vários artigos ainda descrevem telas antigas (por exemplo o caminho "menu superior > Mais"). Quando um passo pode estar desatualizado, isso está sinalizado.
- **Datas de atualização.** Cerca de 40% dos artigos têm "Atualizado em" 16/09/2026 com segundos de diferença. Foi uma republicação em lote; a data não prova que o conteúdo foi revisado.
- **Planos.** Artigos antigos citam Starter, Growth e Elite; o site atual (24/11/2026) usa BASIC, PRO e MAX.
- **API.** A referência da API é mais nova e mais completa que o artigo "Como funciona a API da Clint" (AJ 11200658, 01/07/2026), que fala em 8 grupos, sem atividades e com chave só no plano Elite. Neste documento prevalece a referência.

---

## 2. Mapa de módulos

### 2.1 Módulos e responsabilidades observáveis

O menu principal visto em captura oficial tem Negócios, Contatos, Atividades, Atendimento, Automações, Campanhas, Indicadores e Mais [DEM] (AJ 12844101). Os demais módulos aparecem em configurações, no site ou no app.

| Módulo | O que faz (observável) | Entidades principais | Classificação e fontes |
|---|---|---|---|
| **Negócios / pipeline** | Kanban por origem, etapas, status, dono, valor, campos, histórico, distribuição de dono, alertas de tempo, campos obrigatórios | Grupo de origens, Origem, Etapa, Negócio, Motivo de perda | [DOC] AJ 9741298, AJ 5764258, AJ 13916097, API grupo Deals |
| **Contatos** | Cadastro de pessoas, organização, tags, anexos, importação, exportação, mescla de duplicados | Contato, Organização, Tag, Arquivo | [DOC] AJ 5945703, AJ 6634184, AJ 13123117, API grupo Contacts |
| **Atividades** | Cadência de tarefas humanas por etapa (modelo de etapas e atividades) e atividades avulsas | Modelo, Atividade | [DOC] AJ 10362123, AJ 11642894, API grupo Activities |
| **Atendimento** (na versão nova também chamado "Conversas") | Caixa unificada de WhatsApp (oficial e por QR Code) e Instagram, setores, atendentes, notas, agendamento, respostas rápidas | Canal (dispositivo), Chat, Mensagem, Mensagem agendada, Setor | [DOC] AJ 8156771, AJ 8156772, AJ 8306932, API grupos Chats e Messages |
| **Automações** | Fluxos com gatilho, condição, atraso, ações e envios por canal; versões publicadas; Insights | Automação (fluxo), Versão | [DOC] AJ 13892138, AJ 12893406, AJ 11970306 |
| **Campanhas** | Disparo em massa por WhatsApp Oficial (template), SMS, SMS Flash e mensagem de voz | Campanha, Template | [DOC] AJ 11155266, AJ 6170675, AJ 6170676, API grupo Campaigns |
| **Indicadores** | Dashboards com charts, metas, projeções, detalhamento e exportação | Dashboard, Chart, Meta | [DOC] AJ 8380801, AJ 17152245, API grupo Dashboards |
| **Agentes de IA / Aura** | Agentes que conversam com o contato (dentro de fluxos) e copiloto Aura para o usuário | Agente, Base de conhecimento | [DOC] versão anterior AJ 12052502, AJ 12044946; [DOC-PROMO] versão nova AJ 17604347, SITE /clint-ia |
| **Integrações** | Webhooks de entrada e saída, checkouts nativos, formulários, API pública | Integração, URL de webhook | [DOC] AJ 6495685, AJ 8265286, AJ 6560777 |
| **Conta** | Usuários, assentos, permissões, moeda, idioma, fuso, plano, cobrança | Conta, Usuário, Grupo de usuários | [DOC] AJ 9762670, AJ 10305391, AJ 10593252 |
| **Carteira Clint** | Saldo pré-pago em reais que paga IA, SMS, voz, WhatsApp Oficial e transcrições | Carteira, Lançamento | [DOC] AJ 12578508, AJ 17234890, AJ 12884043 |
| **App mobile** | Negócios, Atendimentos, Indicadores, ligações, e-mail, Copiloto, notificações | (usa as entidades acima) | [DOC] AJ 15649366, AJ 15649345 |

### 2.2 Como os módulos se comunicam

```mermaid
flowchart LR
    subgraph EXT["Fora da Clint"]
        META["Meta: WhatsApp Oficial e Instagram"]
        CHK["Checkouts e formulários"]
        SYS["Sistemas do cliente via API"]
        DEST["Destinos de webhook: n8n, Zapier, Pluga"]
    end

    CONTA["Conta: usuários, permissões, moeda"]
    CART["Carteira Clint"]
    CONT["Contatos"]
    NEG["Negócios e pipeline"]
    ATV["Atividades"]
    ATD["Atendimento"]
    AUT["Automações"]
    CAMP["Campanhas"]
    IND["Indicadores"]
    IA["Agentes de IA e Aura"]
    INT["Integrações"]
    APP["App mobile"]

    CONT -->|"doc: 0..N negócios por contato"| NEG
    NEG -->|"doc: modelo da etapa gera atividades"| ATV
    ATD -->|"doc: conversa ligada ao contato"| CONT
    ATD -->|"doc: cria negócio na 1a mensagem"| NEG
    NEG -->|"doc: gatilhos criado, etapa, status, tempo"| AUT
    CONT -->|"doc: gatilhos de tag, campo e data"| AUT
    ATD -->|"doc: gatilho mensagem recebida"| AUT
    AUT -->|"doc: cria, move, muda status, salva campos"| NEG
    AUT -->|"doc: envia mensagens, muda atendente e status"| ATD
    AUT -->|"doc: bloco Conversação"| IA
    IA -->|"doc: responde e transfere"| ATD
    IA -->|"doc: preenche campos mapeados"| NEG
    IA -->|"doc: Aura monta automações, sem passo a passo"| AUT
    IA -->|"doc: Aura gera gráficos"| IND
    CAMP -->|"doc: cada contato entra no fluxo"| AUT
    CAMP -->|"doc: cria ou atualiza negócio"| NEG
    CHK -->|"doc: webhook de entrada"| INT
    INT -->|"doc: cria ou atualiza negócio"| NEG
    NEG -->|"doc: webhook de saída da origem"| DEST
    AUT -->|"doc: ação Enviar webhook"| DEST
    SYS -->|"doc: API v1 e v2"| NEG
    SYS -->|"doc: API de mensagens"| ATD
    ATD -->|"doc: eventos received e de status"| SYS
    META -->|"doc: mensagens recebidas"| ATD
    ATD -->|"doc: envio como BSP"| META
    CAMP -->|"doc: templates aprovados"| META
    AUT -->|"doc: conversão CAPI"| META
    ATD -->|"doc: débito por mensagem entregue"| CART
    CAMP -->|"doc: confere saldo antes do disparo"| CART
    IA -->|"doc: débito por interação"| CART
    CART -->|"doc: saldo zero suspende fluxos pagos"| AUT
    NEG -->|"doc: negócios, ganhos, perdas"| IND
    ATV -->|"doc: atividades concluídas"| IND
    ATD -->|"doc: dashboard de atendimento"| IND
    CONTA -->|"doc: permissões por origem e módulo"| NEG
    CONTA -->|"doc: acesso mobile por organização"| APP
    APP -->|"doc: Negócios, Atendimentos, Indicadores"| NEG
    NEG -.->|"inf: mesmo evento alimenta gatilho, webhook e histórico"| INT
    ATD -.->|"inf: tempo de primeira resposta calculado do chat"| IND
```

Leitura do diagrama, em poucas frases:

- O **negócio** é o centro. Quase tudo cria, move ou lê negócios: atendimento (criação automática), integrações (webhooks e checkouts), campanhas (opção de criar ou atualizar negócio), automações (ações de CRM) e agentes de IA (preenchimento de campos). [DOC] AJ 9015029, AJ 6495685, AJ 11155266, AJ 11970306, AJ 12044946.
- As **automações** são o integrador interno: recebem eventos do pipeline, dos contatos e das conversas e devolvem ações em todos esses módulos. As atividades da cadência são tarefas humanas cujo prazo conta a partir da entrada do negócio na etapa [DOC] AJ 11704970, AJ 10365143. Não foi encontrado gatilho de automação ligado a atividade; o vínculo entre os dois módulos se dá pelo pipeline [INF].
- A **Carteira** é transversal: tudo o que tem custo variável debita dela, e saldo zero ou negativo pausa fluxos com IA, voz, SMS e modelos de WhatsApp [DOC] AJ 12884043, AJ 17234890.
- A **Meta** fica fora, mas define regras que atravessam Atendimento, Campanhas e Automações (janela de 24 h, templates, limites, cobrança por categoria).

---

## 3. Modelo de entidades

### 3.1 Tabela de entidades

| Entidade | Atributos observáveis | Relações | Classificação | Fonte |
|---|---|---|---|---|
| Conta | moeda, fuso, idioma padrão, plano, assentos, configurações gerais (motivos de perda padrão, tags, regras de dono) | tem usuários, grupos de origens, tags, modelos, dashboards, uma Carteira, uma URL de webhook da API | [DOC] | AJ 10305391, AJ 10593252, AJ 5599489, API put_v2-webhooks |
| Usuário | perfil administrador ou comum, permissões granulares, identificador, "Dispositivo Principal" | dono de negócios, atendente de chats, executa atividades, participa da distribuição | [DOC] | AJ 9762670, AJ 8680064, AJ 8688226, API get_v1-users |
| Grupo de origens (agrupador) | nome, cor, ícone, moeda, permissões, configuração de checkout | 1:N origens | [DOC] | AJ 8112938, AJ 8113576 |
| Origem (pipeline) | nome, moeda, modelo vinculado ou "customizada", motivos de perda, campos obrigatórios, permissões, notificações, distribuição, atribuição de ganho, alerta de tempo, integrações | N:1 grupo; 1:N etapas; 1:N negócios; 1:N integrações | [DOC] | AJ 13916097, AJ 14659449, AJ 8113895, API get_v1-origins |
| Etapa | nome, posição; primeira e última fixas ("Base" e "Fechado" quando não há modelo) | N:1 origem; 1:N negócios | [DOC] | AJ 10365143, AJ 13916097 |
| Modelo de etapas e atividades | etapas, atividades com tipo, dia relativo e script; compartilhável | aplicado a 0..N origens | [DOC] | AJ 10362123, AJ 10374984 |
| Contato | `name`, `ddi`, `phone`, `email`, `username` (Instagram), `organization_id`, `fields`, tags, anexos | 0..N negócios; 0..1 organização; N tags; N chats | [DOC] | API post_v1-contacts, AJ 8092285 |
| Organização (empresa) | nome (chave na importação), campos | 1:N contatos | [DOC] | API post_v1-organizations-id, AJ 8456934 |
| Negócio | `origin_id` (obrigatório na criação), `stage_id`, `user_id`, `contact_id`, `value`, `status`, `lost_status_id`, `fields`; datas `created_at`, `updated_at`, `updated_stage_at`, `won_at`, `lost_at`; flag arquivado (na interface) | N:1 contato, origem, etapa; 0..1 dono; 1:N atividades, notas, eventos de histórico | [DOC] | API post_v1-deals, API get_v1-deals, AJ 7142808 |
| Motivo de perda | texto; lista padrão da conta copiada para cada origem | negócio perdido referencia 1 | [DOC] | AJ 5599489, API get_v1-lost-status |
| Atividade | tipo, título, conteúdo, prazo, etapa, concluída por, criada por modelo ou "customizada" | N:1 negócio; etapa da mesma origem do negócio | [DOC] | API post_v2-activities, AJ 10370330 |
| Tag | nome, cor (16 cores fixas na API) | N:N contatos | [DOC] | API post_v1-tags, AJ 6879867 |
| Campo personalizado | entidade-alvo (contato, negócio, organização), tipo, grupo, chave | valores por registro | [DOC] parcial; armazenamento [INF] | API get_v1-account-fields, AJ 4895554 |
| Arquivo (anexo) | nome, tamanho, tipo, data, usuário | N:1 contato | [DOC] | AJ 13123117, API post_v1-contacts-id-attachments |
| Evento de histórico | `category`, `date`, `system`, `user`, `body`, `summary` em português | N:1 negócio ou contato | [DOC] | API get_v2-deals-id-history, AJ 11334931 |
| Canal (dispositivo, "channel account") | tipo `WHATSAPP_OFFICIAL`, `WHATSAPP`, `INSTAGRAM`; status; setor | 1:N chats; 1:N templates (oficial) | [DOC] | API get_v2-channel-accounts, AJ 8156772 |
| Setor de atendimento | nome, usuários, dispositivos | agrupa dispositivos e atendentes | [DOC] | AJ 8306932 |
| Chat (conversa) | status, `state` de orquestração, atendente, `last_message_at`, `last_response_at`, `closed_at` | N:1 contato; N:1 canal; 1:N mensagens | [DOC] | API get_v2-chats-id, API post_v2-chats-id |
| Mensagem | origem (`USER`, `CUSTOMER`, `EVENT`, `NOTE`), formato, status, `external_id` (wamid) | N:1 chat | [DOC] | API get_v2-messages-chat-chatid, API put_v2-webhooks-whatsapp |
| Mensagem agendada | `scheduled_to`, status, `not_sent_reason`, origem `API` ou `APP` | N:1 chat e contato; N:1 template | [DOC] | API post_v2-messages-scheduled |
| Template (modelo de mensagem) | categoria, status, variáveis com fonte `field` ou `fixed`, idioma | N:1 canal oficial | [DOC] | API put_v2-message-templates-id-variables, AJ 15503467 |
| Campanha | tipo, status, data, público, template | N:1 canal; N:1 template | [DOC] | API get_v2-campaigns-scheduled-id, AJ 11155266 |
| WhatsApp Flow | status, categorias, JSON (até 5 MB) | N:1 canal oficial | [DOC] | API post_v2-whatsapp-flows |
| Transcrição | tipo `MEETING` ou `VOIP`, status, turnos | ligada a negócio, contato e usuário | [DOC] | API get_v2-transcriptions |
| Automação (fluxo) | gatilhos, nós, rascunho, versões publicadas | lê e escreve negócios, contatos, chats | [DOC] | AJ 13892138 |
| Agente de IA | instruções (até 5.000 caracteres), avatar, modelo, bases | usado em fluxos; N:N bases | [DOC] versão anterior | AJ 12052502, AJ 12044946 |
| Base de conhecimento | até 50 arquivos de 4 MB | N:N agentes | [DOC] | AJ 12052517 |
| Carteira e lançamentos | saldo, recarga manual ou automática, histórico de uso com tipo, data e identificador | 1 por conta | [DOC] | AJ 12578508, AJ 12069761 |
| Integração de entrada | nome, modo (criar, atualizar, criar ou atualizar), alvo (negócio ou contato), mapeamento, histórico | N:1 origem | [DOC] | AJ 6495685, AJ 13452350 |
| Webhook de saída da origem | gatilho, método GET ou POST, URL, campos | N:1 origem | [DOC] | AJ 6495685, AJ 8106259 |
| Configuração de webhook da API | uma URL por conta, eventos inscritos, segredo HMAC | 1 por conta | [DOC] | API put_v2-webhooks |
| Dashboard e Chart | filtros padrão, charts, metas, formato | 1:N charts | [DOC] | AJ 8380801, API get_v2-dashboards-id |

### 3.2 Diagrama ER

Cada relação traz no rótulo "doc" (documentada) ou "inf" (inferida). O diagrama descreve comportamento observável, não tabelas reais da Clint.

```mermaid
erDiagram
    CONTA ||--o{ USUARIO : "doc possui"
    CONTA ||--|| CARTEIRA : "doc uma por conta"
    CARTEIRA ||--o{ LANCAMENTO : "doc historico de uso"
    CONTA ||--o| WEBHOOK_API : "doc uma URL por conta"
    CONTA ||--o{ GRUPO_ORIGENS : "doc possui"
    CONTA ||--o{ TAG : "doc possui"
    CONTA ||--o{ DASHBOARD : "doc possui"
    GRUPO_ORIGENS ||--|{ ORIGEM : "doc agrupa"
    MODELO_ETAPAS |o--o{ ORIGEM : "doc aplicado a"
    ORIGEM ||--|{ ETAPA : "doc minimo 2"
    ORIGEM ||--o{ MOTIVO_PERDA : "doc lista por origem"
    ORIGEM ||--o{ INTEGRACAO_ENTRADA : "doc uma URL por integracao"
    ORIGEM ||--o{ WEBHOOK_SAIDA : "doc gatilhos por origem"
    ORIGEM ||--o{ NEGOCIO : "doc contem"
    ETAPA ||--o{ NEGOCIO : "doc etapa atual"
    CONTATO ||--o{ NEGOCIO : "doc 0..N negocios"
    USUARIO |o--o{ NEGOCIO : "doc dono opcional"
    MOTIVO_PERDA |o--o{ NEGOCIO : "doc so com LOST"
    ORGANIZACAO |o--o{ CONTATO : "doc vinculo"
    CONTATO }o--o{ TAG : "doc tags no contato"
    CONTATO ||--o{ ARQUIVO : "doc anexos"
    NEGOCIO ||--o{ ATIVIDADE : "doc"
    ETAPA ||--o{ ATIVIDADE : "doc etapa da mesma origem"
    USUARIO |o--o{ ATIVIDADE : "doc concluiu, nulo via API"
    NEGOCIO ||--o{ EVENTO_HISTORICO : "doc"
    CONTATO ||--o{ EVENTO_HISTORICO : "doc"
    SETOR ||--o{ CANAL : "doc dispositivo no setor"
    CANAL ||--o{ CHAT : "doc"
    CONTATO ||--o{ CHAT : "doc um por dispositivo"
    USUARIO |o--o{ CHAT : "doc atendente"
    CHAT ||--o{ MENSAGEM : "doc"
    CHAT ||--o{ MENSAGEM_AGENDADA : "doc"
    CANAL ||--o{ TEMPLATE : "doc WABA do canal"
    TEMPLATE ||--o{ MENSAGEM_AGENDADA : "doc"
    TEMPLATE ||--o{ CAMPANHA : "doc"
    CANAL ||--o{ CAMPANHA : "doc dispositivo de envio"
    CANAL ||--o{ WHATSAPP_FLOW : "doc"
    NEGOCIO |o--o{ TRANSCRICAO : "doc filtro por negocio"
    AUTOMACAO }o--o{ ORIGEM : "doc gatilho aponta origem e etapa"
    AUTOMACAO }o--o{ AGENTE_IA : "doc bloco Conversacao"
    AGENTE_IA }o--o{ BASE_CONHECIMENTO : "doc vincula"
    DASHBOARD ||--o{ CHART : "doc"
    CAMPO_PERSONALIZADO ||--o{ VALOR_CAMPO : "inf armazenamento"
    NEGOCIO ||--o{ VALOR_CAMPO : "inf"
    CONTATO ||--o{ VALOR_CAMPO : "inf"
    LANCAMENTO }o--o| MENSAGEM : "inf debito por mensagem entregue"

    NEGOCIO {
        uuid id "doc"
        uuid origin_id "doc obrigatorio na criacao"
        string status "doc OPEN WON LOST"
        decimal value "doc moeda da origem"
        datetime updated_stage_at "doc"
        datetime won_at "doc"
        datetime lost_at "doc"
        bool arquivado "doc so na interface"
    }
    CONTATO {
        uuid id "doc"
        string ddi "doc padrao 55"
        string phone "doc congelado apos validacao WhatsApp"
        string email "doc"
        string username "doc Instagram"
    }
    CHAT {
        string status "doc OPEN CLOSED WAITING SNOOZED REOPENED"
        string state "doc idle owned"
        datetime closed_at "doc"
    }
    MENSAGEM {
        string type "doc USER CUSTOMER EVENT NOTE"
        string content_type "doc"
        string status "doc QUEUED SENT DELIVERED READ"
        string external_id "doc wamid"
    }
```

### 3.3 Estados de cada entidade (API)

Fonte geral: referência da API, operações citadas na última coluna [DOC]. Onde a interface usa outro vocabulário, a correspondência entre os dois é [INF] salvo quando dito.

| Entidade | Estados ou tipos na API | Vocabulário da interface | Observações | Fonte |
|---|---|---|---|---|
| Negócio | `OPEN`, `WON`, `LOST`; aceita também `ABERTO`, `GANHO`, `PERDIDO` em qualquer caixa | Aberto (ou "Em aberto"), Ganho, Perdido; arquivado é um estado à parte na interface | `lost_status_id` só vale com `LOST`; string vazia ou `null` mantém o status | API post_v1-deals-id, AJ 4891402, AJ 7142808 |
| Atividade | tipos `CALL`, `MAIL`, `SCHEDULE`, `TASK`, `MEETING`, `WHATSAPP`, `INSTAGRAM`; filtros `due`, `created`, `won`, `lost`, `completed` | Em dia, Atrasado, Concluído; reunião pode virar No-Show (AJ 12597455) | conclusão pela API grava `completed_by` nulo | API get_v2-activities, API post_v2-activities-id-complete, AJ 11642894 |
| Chat | `OPEN`, `CLOSED`, `WAITING`, `SNOOZED`, `REOPENED`; escrita aceita `OPEN`, `SNOOZED`, `CLOSED`; `state` `idle` ou `owned` | Em aberto, Em espera, Fechadas; automação usa Aberto, Em espera, Encerrado | correspondência "Em espera" com `SNOOZED` ou `WAITING`: [NV] | API post_v2-chats-id, API get_v2-chats-contact-contactid, AJ 16110916 |
| Mensagem | origem `USER`, `CUSTOMER`, `EVENT`, `NOTE`; formato `TEXT`, `IMAGE`, `AUDIO`, `VIDEO`, `DOCUMENT`; status `QUEUED`, `SENT`, `DELIVERED`, `READ` | marcações de envio no chat | mensagem recusada por orquestração fica no chat "com status de erro", valor não listado [NV]; o evento `received` aceita mais tipos (`STICKER`, `CONTACT`, `CONTACT_ARRAY`, `LOCATION`, `FLOW_RESPONSE`) | API get_v2-messages-chat-chatid, API post_v2-messages-audio, API put_v2-webhooks-whatsapp |
| Mensagem agendada | `SCHEDULED`, `NOT_SENT`, `EXPIRED`; motivos `WINDOW_CLOSED`, `TEMPLATE_UNAVAILABLE`, `CONTACT_REPLIED`; origem `API` ou `APP` | lista de mensagens agendadas | `EXPIRED` = passou mais de 24 h do horário sem envio | API post_v2-messages-scheduled, API get_v2-messages-scheduled |
| Campanha WhatsApp | `DRAFT`, `SCHEDULED`, `PROCESSING`, `PAUSED`, `COMPLETE`, `CANCELED`, `ERROR` | Agendado, Cancelado, Completo, Em progresso, Erro de processamento | cancelar pela API é final; cancelar na tela devolve a campanha a Rascunho [DOC] | API delete_v2-campaigns-scheduled-id, AJ 11158267 |
| Template | categoria `MARKETING`, `UTILITY`, `AUTHENTICATION`; status `APPROVED`, `PENDING`, `REJECTED`, `PENDING_VARIABLES`, `PAUSED`, `DISABLED` | aprovado, "Em análise", "{} Variáveis pendentes" | ao mapear todas as variáveis de um template aprovado pela Meta, ele passa a `APPROVED` na hora | API put_v2-message-templates-id-variables, AJ 15503467 |
| Canal | tipos `WHATSAPP_OFFICIAL`, `WHATSAPP`, `INSTAGRAM`; status `CONNECTED`, `DISCONNECTED`, `CANCELLED` | "Conectado", "Aguardando migração", "Dispositivo criado, mas não conectado"; número "Pendente" ou "Ativo" na Meta | arquivar dispositivo mantém histórico; excluir apaga as conversas | API get_v2-channel-accounts, AJ 13942104, AJ 8688226 |
| Transcrição | tipo `MEETING`, `VOIP`; status `READY`, `PENDING`, `FAILED` | n/a | atrás da flag `TRANSCRIPTIONS_API` | API get_v2-transcriptions |
| WhatsApp Flow | `DRAFT`, `PUBLISHED`, `DEPRECATED`, `BLOCKED`, `THROTTLED` | gestão de Flows | publicar é irreversível na Meta; exige plano PRO ou MAX | API post_v2-whatsapp-flows-flow-id-publish |
| Envio de SMS e voz | aceito como `QUEUED`; resultado final só por webhook | relatórios com status por número | lote de até 1.000 itens com aceitos e recusados separados | API post_v2-sms, API post_v2-sms-bulk, API post_v2-voice-bulk |
| Chart | `line`, `area`, `bar`, `stackedBar`, `table`, `number`, `kpiPanel`, `pie`, `donut`, `funnel` | Linha, Área, Barra, Barra empilhada, Tabela, Número, Painel KPI, Pizza, Donut, Funil | falha de um chart não derruba o dashboard | API get_v2-dashboards-id-data, AJ 13762374 |
| Histórico de webhook de entrada | n/a | Sucesso, Erro, Pendente; Ativo Sim ou Não | guardado por até 3 meses | AJ 13452350 |

---

## 4. Regras de identidade e integridade

### 4.1 Identidade do contato

- **Chaves de identidade observadas: e-mail e telefone.** O e-mail é "um dos validadores" do contato [DOC] AJ 5679776. Na importação, a Clint reconhece o mesmo contato por e-mail igual ou por telefone igual e combina os dados [DOC] AJ 6634184. A API fala em "identidade de contato" como o **hash do e-mail ou do telefone** [DOC] API post_v1-deals-id.
- **Instagram usa o @.** Contatos vindos do Instagram têm `username`; a mescla de contatos do Instagram tem regras próprias (ver 4.2) [DOC] AJ 9827111, API post_v1-contacts.
- **Telefone é a chave da conversa.** Trocar o telefone de um contato com conversa no WhatsApp exige decidir o que fazer com o histórico (4.4) [DOC] AJ 9612709. Cada dispositivo abre sua própria conversa com o contato; dois chats no mesmo dispositivo significam dois contatos com números diferentes [DOC] AJ 9402483.
- **Normalização do telefone.** Pela API, número com menos de 11 dígitos contando o DDI é recusado e número sem `+` e DDI é lido como brasileiro [DOC] API post_v1-deals-id. Na importação e nas campanhas o DDI é um campo separado, com padrão 55 [DOC] AJ 15345418. Tratamento do nono dígito: [NI].
- **WhatsApp por QR Code (não oficial) e LID.** O WhatsApp passou a identificar usuários por um código interno (LID) em vez do número (JID). Na conexão não oficial, contatos que chegam só com LID podem não aparecer, sincronizar incompletos ou duplicar; a API oficial não é afetada. O artigo de 28/11/2025 previa suporte completo "no início de 2026"; o estado em dezembro de 2026 não está documentado [DOC] AJ 12945864.
- **Unicidade do telefone validado.** A API recusa trocar o número de um contato para um número que outro contato já validou no WhatsApp (`phone_in_use_whatsapp`) [DOC] API post_v1-contacts-id. Ou seja: há unicidade de telefone **entre contatos validados no WhatsApp**. Se existe unicidade de e-mail ou de telefone entre contatos comuns: [NI].
- **Exclusão não apaga o rastro.** Contato excluído e recriado mantém o histórico anterior, inclusive o registro da exclusão [DOC] AJ 4891422.

### 4.2 Duplicidade e mescla

| Regra | Classificação | Fonte |
|---|---|---|
| A listagem de contatos mostra quantos duplicados existem e abre um modal de mescla | [DOC] | AJ 6634184 |
| Mescla um a um (escolhendo campos) ou em lote com ordem de prioridade: Adicionados por último, Adicionados primeiro, Atualizados por último, Atualizados primeiro | [DOC] | AJ 6634184 |
| Na importação, arquivos diferentes do mesmo contato são combinados; com telefone igual e e-mail diferente, prevalece o e-mail mais recente | [DOC] | AJ 6634184 |
| Mescla de Instagram bloqueada se os dois contatos têm chat aberto; se só um tem, é obrigatório manter o identificador desse chat | [DOC] | AJ 9827111 |
| Artigo de 2024 diz que basta pôr o mesmo número nos dois contatos e mesclar; artigo mais específico do Instagram impõe as restrições acima | [DOC], contraditório | AJ 9402483, AJ 9827111 |
| Destino dos negócios, chats, tags e anexos do contato que some na mescla; reversibilidade da mescla | [NI] | lacuna registrada nas notas de CRM |
| Critério exato de "duplicado" na listagem (só e-mail? só telefone? normalizado?) | [NI] | idem |

### 4.3 Quantos negócios um contato pode ter (reconciliação)

Este é o ponto em que as fontes parecem se contradizer. A leitura cuidadosa mostra que elas descrevem **caminhos diferentes de criação e movimentação**, e que a regra "um negócio por origem" só está confirmada para um desses caminhos.

**O que está confirmado:**

| # | Afirmação | Classificação | Fonte |
|---|---|---|---|
| 1 | Um contato pode ter mais de um negócio em andamento ao mesmo tempo, aparecendo em etapas diferentes do pipeline. O artigo diz "diferentes etapas", **sem dizer** se em origens diferentes ou na mesma | [DOC] | AJ 11334931 |
| 2 | As causas citadas são integrações (Webhook, Hotmart), criação manual pelo atendimento de WhatsApp, importações e automações. Para evitar, a orientação é revisar automações, fluxos manuais e integrações; não há trava nativa mencionada | [DOC] | AJ 11334931 |
| 3 | O histórico do negócio, filtrado por "Negócio criado", mostra a via de criação ("via Webhook", "por importação", "via atendimento WhatsApp [dispositivo]") e o responsável; sem nome, foi integração | [DOC] | AJ 11334931 |
| 4 | Negócio é "um contato cadastrado em alguma origem"; um contato pode estar associado a diversos negócios | [DOC] | AJ 8092285 |
| 5 | **Mover** um negócio para outra origem pela API falha com 409 `deal_already_in_origin` quando já existe ali um negócio com a mesma identidade de contato (hash do e-mail ou do telefone). Um negócio removido por `DELETE /v1/deals/{id}` continua ocupando essa vaga | [DOC] | API post_v1-deals-id |
| 6 | **Criar** negócio pela API (`POST /v1/deals`) não documenta erro equivalente | [DOC] por omissão | API post_v1-deals |
| 7 | Webhook de entrada no modo **Criar negócio** cria um negócio novo "independente se existe ou não" um negócio do mesmo contato (e-mail e/ou telefone) **na origem** | [DOC] | AJ 6495685 |
| 8 | Webhook de entrada nos modos **Atualizar** e **Criar ou atualizar** procura negócio do mesmo contato (e-mail e/ou telefone) **na origem** e atualiza em vez de criar | [DOC] | AJ 6495685 |
| 9 | Checkout nativo: cada evento cria um negócio novo na origem do evento e encerra ou arquiva o anterior (máquina de estados por origem de evento) | [DOC] | AJ 6560777 |
| 10 | Campanha de WhatsApp com "criar negócios em uma origem" atualiza o negócio existente | [DOC] | AJ 11155266 |
| 11 | Criação automática pelo atendimento só acontece na primeira mensagem e não acontece se já havia conversa | [DOC] | AJ 9015029 |
| 12 | Ação de automação **Criar negócio**: um artigo de 2025 diz que sempre cria; um de 2026 diz que, se já houver negócio vinculado, só atualiza. A condição "Não possui negócio" é sugerida antes de criar, e ela não filtra por pipeline | [DOC], contraditório | AJ 11672609, AJ 11970306, AJ 15502817 |
| 13 | Ações de automação têm um seletor para contato com vários negócios: "Negócio referente à automação", "Negócio mais recente", "Primeiro negócio", "Negócio com última atualização" | [DOC] | AJ 11970306 |

**O que as fontes permitem concluir (inferências, todas [INF]):**

- **Vários negócios por contato em origens diferentes** é o caso normal e está bem sustentado (itens 1, 4, 9 e 13). Exemplo documentado: um comprador passa por Abandono de carrinho, Compras aprovadas e Pedidos de reembolso, com um negócio em cada origem.
- **"Um negócio por origem" não é uma regra universal.** Ele vale, comprovadamente, só no movimento entre origens pela API (item 5). Pelo menos dois caminhos documentados podem gerar dois negócios do mesmo contato na mesma origem:
  - o webhook de entrada no modo Criar (item 7), que é explícito sobre isso;
  - a máquina de estados do checkout: quando um pedido de reembolso é revertido, o artigo manda criar "novo negócio em Compras aprovadas", e o negócio anterior dessa origem tinha sido apenas movido para "Fechado", não arquivado (AJ 6560777). Isso deixa dois negócios do contato em Compras aprovadas, um fechado e um novo.
- **O padrão dominante é "deduplicar por origem quando se pede para deduplicar".** Os caminhos de upsert (webhook Atualizar ou Criar ou atualizar, campanhas, provavelmente a ação de automação na versão nova) procuram o negócio do contato **dentro da origem**. O caminho "Criar" não procura.
- **A vaga ocupada por negócio removido** sugere que a verificação do item 5 olha registros com exclusão lógica (ver hipótese H6). Como o webhook Criar consegue duplicar na mesma origem, a verificação por hash provavelmente é uma checagem de aplicação no caminho de movimentação, e não uma restrição de unicidade no banco (hipótese H7).
- **A chave é a identidade, não o id do contato.** Como o conflito é pelo hash de e-mail ou telefone, dois contatos distintos que compartilhem um e-mail colidiriam na mesma origem. Não testado.

**Para confirmar em teste autorizado futuro:** criar dois negócios do mesmo contato na mesma origem pela API, pelo webhook Criar e pela interface; mover pela interface e pela ação "Mover para origem" um negócio para uma origem que já tem outro do mesmo contato; mover um negócio para origem onde só existe um negócio excluído.

### 4.4 Telefone congelado após validação no WhatsApp e contato cópia

Fonte: API post_v1-deals-id e API post_v1-contacts-id [DOC]; comportamento da interface em AJ 9612709 [DOC, artigo de 2024].

1. Contato validado no WhatsApp tem telefone **imutável**.
2. Sem flag, atualizar o telefone pela API responde **200 e mantém o número antigo em silêncio**.
3. Com `validate_phone_update: true`, a mesma tentativa responde 400 (`phone_frozen_whatsapp`).
4. Com `force_phone_update: true`, a troca acontece "do jeito que o app faz": se houver conversa no WhatsApp, o contato fica com o número novo **e com os negócios**, e um **contato cópia** fica com o número antigo **e com a conversa**; a resposta traz `duplicate_contact_id`. Sem conversa, a trava é removida e o número é gravado.
5. A referência orienta apagar o contato cópia com `DELETE /v1/contacts/{id}` usando esse id, o que "descarta os dois" (o contato cópia e a conversa).
6. Recusas possíveis: número inválido, número já validado por outro contato, contato sem telefone anterior, tentativa de apagar o telefone, troca já em andamento. Falha no meio responde 500 `phone_update_failed` e pode ficar parcial.
7. Na interface (artigo de 2024), trocar o telefone de contato com conversa abre três opções: criar negócio para arquivar o histórico, inserir tag e criar novo contato identificado, ou excluir contato e atendimento; ignorar cria um contato separado com o número antigo. É o mesmo desenho do contato cópia, visto pelo lado da tela [INF].

### 4.5 Moeda por origem

- Moeda configurável na conta, no agrupador e na origem; alteração só por administrador ou por quem tem permissão nas configurações da origem ou do agrupador [DOC] AJ 10305391.
- O negócio usa a moeda da origem [DOC] AJ 10305391.
- **Mover negócio entre origens de moedas diferentes não converte o valor**: R$ 200 vira US$ 200, com aviso na tela e botão "Continuar" [DOC] AJ 10305391.
- **Eventos de checkout convertem**: se o agrupador está em dólar e o produto é vendido em reais, o valor chega convertido pela cotação atual [DOC] AJ 10305391. Fonte da cotação: [NI].
- A Visão Única soma o topo de cada etapa só na moeda da conta e mostra "+N" para outras moedas; o detalhe por moeda aparece ao passar o mouse [DOC] AJ 10514043.
- A ação de automação que envia conversão para a Meta usa a moeda de Configurações > Moeda [DOC] AJ 15263583.
- A cobrança da própria Clint é sempre em reais [DOC-PROMO] AJ 18493316.

### 4.6 Campos obrigatórios e validações de entrada

| Regra | Classificação | Fonte |
|---|---|---|
| Campos obrigatórios configurados por origem, valendo em etapas específicas, no status "Perdido" ou em ambos; aplicam-se a campos de texto, número e data, inclusive campos de integrações de checkout | [DOC] | AJ 14659449 |
| Ao arrastar o negócio, um modal pede os campos pendentes; "Cancelar" mantém o negócio na etapa | [DOC] | AJ 14659449 |
| Campo configurado como obrigatório não pode ser excluído | [DOC] | AJ 14659449 |
| Se a API, as automações, os webhooks e os checkouts respeitam os campos obrigatórios ao mover ou perder um negócio | [NI] | nenhuma fonte trata |
| Criar negócio pela API exige só `origin_id` | [DOC] | API post_v1-deals |
| Integrações precisam de e-mail ou telefone para criar negócio | [DOC] | AJ 8680064 |
| Importação: linha sem Nome, Telefone nem E-mail não entra; Nome da Empresa mapeado e vazio gera erro | [DOC] | AJ 8456934 |
| `lost_status_id` só é aceito com status `LOST`; etapa desconhecida, `user_id` inválido ou inexistente respondem 400 | [DOC] | API post_v1-deals-id |
| `stage_id` de atividade precisa pertencer à origem do negócio | [DOC] | API post_v2-activities |
| Reabrir pela API atividade criada pelo modelo, quando o negócio já saiu daquela etapa, é recusado (400) | [DOC] | API post_v2-activities-id-complete |
| Dono do negócio: um artigo diz que todo card deve ter responsável; na prática existem filtro "sem dono" e regras que deixam negócio sem dono. Dono é opcional | [DOC] contraditório; conclusão [INF] | AJ 9741298, AJ 7897396 |
| Negócios de integração recebem o mesmo dono do contato quando a regra macro está ativa, exceto compras aprovadas e assinaturas ativas, que entram sem dono | [DOC] | AJ 7897396 |
| Integrações entre origens da Clint: o status chega sempre "Aberto", salvo se a integração enviar outro valor | [DOC], com nuance | AJ 6495685, AJ 7884105 |
| Valores enviados pela integração prevalecem sobre a configuração da integração | [DOC] | AJ 7884105 |
| Template sem todas as variáveis mapeadas não fica disponível para envio na interface; pela API, um template `PENDING_VARIABLES` pode ser enviado se a requisição trouxer todos os valores | [DOC] | AJ 9462866, API post_v2-messages-template |

---

## 5. Eventos observáveis

Um "evento observável" aqui é qualquer acontecimento que a documentação mostra disparando outra coisa: um fluxo de automação, uma chamada externa, um registro de histórico ou uma mudança de estado. A tabela não afirma que exista um barramento de eventos único dentro da Clint; essa é a hipótese H1 da seção 9.

### 5.1 Gatilhos de automação

| Evento | Origem | Consumidor | Classificação | Fonte |
|---|---|---|---|---|
| Negócio criado (origem e etapa) | Pipeline | Automações | [DOC], [DEM] | AJ 11146305, AJ 12893406 |
| Negócio mudou de etapa / entrou na etapa (origem) | Pipeline | Automações | [DOC], [DEM] | AJ 11146305, AJ 12893406 |
| Negócio atualizou o status (aberto, ganho, perdido) | Pipeline | Automações | [DOC] | AJ 11146305 |
| Dono do negócio alterado (origem) | Pipeline | Automações | [DEM] só em captura | AJ 12893406 |
| Tempo na etapa (minutos, horas ou dias; só negócios que entram depois da criação do gatilho) | Pipeline (tempo) | Automações | [DOC] | AJ 15345388 |
| Contato envia mensagem no WhatsApp (É, Contém, Contém palavra inteira, Começa com, Não contém) | Atendimento | Automações | [DOC] | AJ 11146305 |
| Clique em anúncio para WhatsApp (CTWA) | Meta, via Atendimento | Automações | [DOC] | AJ 14998038 |
| Contato fica sem responder (1 minuto a 30 dias, uma vez ou repetido) | Atendimento | Automações | [DOC-PROMO]; nome na interface [NV] | AJ 18621500, AJ 12062792 |
| Instagram: mensagem, comentário em post, marcação em story, resposta a story | Meta, via Atendimento | Automações | [DOC] | AJ 16074880 |
| Valor do campo foi alterado (contato ou negócio) | Contatos, Negócios | Automações | [DOC] | AJ 14978921 |
| Gatilho baseado em data (antes, depois, no dia; repetição anual) | Campos de data | Automações | [DOC] | AJ 15436623 |
| Tag adicionada, tag removida | Contatos | Automações | [DEM] | AJ 12893406 |
| Contato criado, contato entrou em uma lista | Contatos | Automações | [NV], citados de passagem | AJ 15502817 |
| Contato recebe campanha do tipo "Fluxo de automação" | Campanhas | Automações | [DOC] | AJ 15961131 |

Observações: gatilhos de um mesmo fluxo são combinados por OU [DOC] AJ 12893406; o fluxo precisa estar publicado, e quem entra segue a versão ativa no momento da entrada [DOC] AJ 13892138. Não há gatilho de "atividade concluída" nem de agenda fixa (por exemplo "toda segunda às 9h") [DOC por omissão] nas notas de automações.

### 5.2 Eventos de webhook de saída de CRM (por origem)

| Evento | Origem | Consumidores | Classificação | Fonte |
|---|---|---|---|---|
| Negócio criado | Origem configurada | URL externa (n8n, Pluga, BotConversa, planilhas, Asaas) ou outra origem da Clint | [DOC] | AJ 8106259, AJ 6495685 |
| Entrou na etapa X | idem | idem | [DOC] | AJ 8106259 |
| Qualquer mudança de etapa (não inclui a criação) | idem | idem | [DOC] | AJ 8106259 |
| Mudou para o status X | idem | idem | [DOC] | AJ 8106259 |
| "Atualização de dados" | idem | idem | [NV]: citado em um artigo, ausente das listas de gatilhos | AJ 13918694 |

Além desses, a ação de automação **Enviar webhook** (só POST, com mapeamento) leva qualquer gatilho de automação para fora [DOC] AJ 11970306. A referência da API **não** tem eventos de saída de CRM [DOC por omissão].

### 5.3 Eventos de webhook da API (mensagens, SMS e voz)

Todos vão para **uma única URL por conta**, compartilhada entre WhatsApp e SMS/voz [DOC] API get_v2-webhooks-whatsapp.

| Evento | Origem | Conteúdo | Assinado? | Classificação | Fonte |
|---|---|---|---|---|---|
| `sent`, `delivered`, `read` | Mensagens de WhatsApp Oficial **enviadas pela API** | `chat_id`, `message_id`, `event` | **Não** | [DOC] | API put_v2-webhooks-whatsapp |
| `error` | idem | idem mais `error_code` e `error_message` | **Não** | [DOC] | idem |
| `received` | Mensagem do contato no WhatsApp Oficial | canal, chat, mensagem, `external_id` (wamid), contato, canal, conteúdo e tipo | **Sim** (HMAC) | [DOC] | idem |
| `sms.delivered`, `sms.undelivered`, `sms.error` | SMS enviados pela API | canal, `message_id`, evento, telefone, status, horário | Sim | [DOC] | API put_v2-webhooks |
| `voice.answered`, `voice.no_answer`, `voice.failed` | Ligações de voz pela API | idem | Sim | [DOC] | API put_v2-webhooks |

Regras: `received` é opcional, pode não estar liberado para a conta (403) e é entregue "pelo menos uma vez", por isso deve ser deduplicado por `message_id`; reações, mensagens editadas ou apagadas e retornos de status não o disparam. A lista de eventos enviada na configuração é sempre o conjunto completo: o que ficar de fora deixa de ser entregue [DOC] API put_v2-webhooks-whatsapp, API put_v2-webhooks.

### 5.4 Eventos de checkout

| Evento de checkout (exemplos de código: Herospark) | Origem de destino na Clint | O que acontece com o negócio anterior | Fonte |
|---|---|---|---|
| Abandono de carrinho (`PURCHASE_OUT_OF_SHOPPING_CART`) | Abandono de carrinho | n/a | AJ 6752091, AJ 6560777 |
| Boleto ou Pix gerado (`PURCHASE_BILLET_PRINTED`) | Compras em aberto | anterior arquivado | idem |
| Cartão recusado (`PURCHASE_CANCELED`) | Cartão recusado | anterior arquivado | idem |
| Compra aprovada (`PURCHASE_APPROVED`) | Compras aprovadas | anterior vai para Fechado e Ganho | idem |
| Compra expirada (`PURCHASE_EXPIRED`) | Compras expiradas | anterior arquivado | idem |
| Pedido de reembolso / reembolsada (`PURCHASE_CHARGEBACK`, `PURCHASE_REFUNDED`) | Pedidos de reembolso | anterior em Compras aprovadas vai para Fechado; reembolso concluído vira Perdido | idem |
| Assinatura ativa, cancelada, em atraso (`SUBSCRIPTION_CANCELED` e equivalentes) | Assinaturas ativas, canceladas, em atraso | cancelada: anterior arquivado; pagamento em atraso ou recuperado: Fechado e Ganho | idem |

Classificação: [DOC] para a tabela de transições (AJ 6560777) e para os códigos da Herospark (AJ 6752091). Os códigos variam por plataforma; a Hubla só aceita eventos "(V2)" exceto abandono, e a XGrow não envia expiradas e assinaturas em atraso ou canceladas [DOC] AJ 9511972, AJ 9558316. Integrações de checkout por webhook genérico (Stripe, Yampi, PrincipiaPay e outras) **não** têm essas transições automáticas [INF] a partir da forma de configuração descrita nas notas de integrações.

### 5.5 Outros eventos internos documentados

| Evento | Efeito | Classificação | Fonte |
|---|---|---|---|
| Primeira mensagem de um contato novo num dispositivo com regra ativa | Cria negócio na origem e etapa configuradas (áudio, foto e vídeo não acionam; dispositivo desconectado não cria) | [DOC] | AJ 9015029 |
| Atendente responde pelo chat | Automações do contato suspensas por 30 minutos | [DOC] | AJ 12070107 |
| Saldo da Carteira chega a R$ 15,00 | Aviso na tela e por e-mail | [DOC] | AJ 12578508 |
| Saldo zero ou negativo | Fluxos com IA, voz, SMS, SMS Flash e modelos de WhatsApp suspensos; agendamentos sem saldo cancelados; campanha sem saldo para o envio completo não dispara | [DOC] | AJ 12884043, AJ 17234890 |
| Webhook de saída falha 3 vezes seguidas | Webhook desativado | [DOC] | AJ 6495685 |
| Template removido com "Excluir e Suspender" (fluxo antigo) | Automações que usam o modelo são suspensas | [DOC], artigo de 2025 | AJ 12885024 |
| Mensagem de WhatsApp não entregue por bloqueio temporário (131049 e outros códigos) | Reenvio automático em 24 h ou caminho alternativo no fluxo | [DOC] | AJ 16107937 |
| Contato responde antes de uma mensagem agendada | Mensagem agendada vira `NOT_SENT` com `CONTACT_REPLIED` | [DOC] | API post_v2-messages-scheduled |
| Recarga automática recusada | Nova tentativa após 24 h | [DOC] | AJ 12860999 |
| Negócio criado, mudança de etapa, status, dono, nota, tag, e-mail, SMS, ligação, atividade concluída, evento de integração | Item no Histórico do negócio, legível pela API com `summary` em português | [DOC] | API get_v2-deals-id-history |

---

## 6. Integrações

### 6.1 API pública

**Visão geral** [DOC] (referência em https://clint-api.readme.io/, índice em https://clint-api.readme.io/llms.txt):

- Servidor `https://api.clint.digital`. Especificação OpenAPI 3.0.2.
- 90 operações em 21 grupos: Messages 17, Contacts 10, Activities 6, Deals 6, WhatsApp Flows 6, Chats 5, Campaigns 4, Dashboards 4, Tags 4, Webhooks 4, Message Templates 3, Organizations 3, VOICE 3, Channel Accounts 2, Groups 2, Lost Status 2, Origins 2, SMS 2, Transcriptions 2, Users 2, Account 1. Métodos: 43 GET, 34 POST, 8 DELETE, 3 PUT, 2 PATCH (contagem sobre `anexos/api-endpoints.csv`).
- **Autenticação**: cabeçalho `api-token` com o token da conta, em todas as operações. Na interface, o token é copiado em Conta > API > "Copiar" [DOC] AJ 11200658 (artigo com telas da versão anterior). Rotação ou múltiplos tokens: [NI].
- **Escopos**: parte das operações exige escopos no token: `contacts:write`, `deals:read`, `messages:read`, `messages:write`, `chats:write`, `activities:read`, `activities:write`, `transcriptions:read`, `message-templates:write`, `whatsapp-flows:read`, `whatsapp-flows:write`. A resposta 403 diz qual escopo falta. Onde se configuram os escopos: [NI]. Envio de texto e de template **não** declaram escopo na referência.
- **Feature flags e liberações**: `ACTIVITIES_API`, `TRANSCRIPTIONS_API`, `WHATSAPP_OFFICIAL_DIRECT_SEND`; "SMS & Voice" habilitado pela equipe da Clint; evento `received` pode não estar liberado; a nota interna pode responder "attendance API feature is not enabled"; WhatsApp Flows exige PRO ou MAX (`FEATURE_NOT_IN_PLAN`).
- **Versões convivendo**: `/v1` para CRM (contatos, negócios, grupos, origens, tags, usuários, status de perda, organizações, campos da conta) e `/v2` para mensagens, chats, campanhas, atividades, dashboards, transcrições, webhooks, SMS, voz, Flows e histórico do negócio.
- **Estilo**: no v1 a atualização é feita com `POST /v1/<recurso>/{id}`, não PUT nem PATCH. A paginação do v1 usa `limit`, `offset`, `page` e envelope `totalCount`, `page`, `totalPages`, `hasNext`, `hasPrevious`, `data`; a do v2 usa os mesmos parâmetros e envelope em snake_case (`total_count`, `total_pages`, `has_next`, `has_previous`).
- **Filtros incrementais**: negócios por `created_at`, `updated_at`, `updated_stage_at`, `won_at`, `lost_at`; chats por `last_message_at` e `last_response_at`; mensagens por `created_at` e `updated_at` (que muda quando o status de entrega muda) [DOC] API get_v1-deals, API get_v2-messages-chat-chatid.
- **Planos**: o site lista "API e webhooks" já no BASIC [DOC-PROMO] SITE /planos; o artigo de 01/07/2026 diz que só o Elite tem chave [DOC] AJ 11200658. Nomenclatura mudou; o que vale hoje precisa de conta real [NV].

**Limites publicados** [DOC]:

| Limite | Valor | Fonte |
|---|---|---|
| SMS e voz | 10.000 requisições por minuto, por conta e por canal (SMS, voz e upload de áudio contados à parte); lote conta pelo número de itens; excesso responde 429 | API post_v2-sms, API post_v2-voice-bulk |
| Lote de SMS ou voz | até 1.000 itens por requisição, com sucesso parcial | API post_v2-sms-bulk |
| Indicador "digitando..." | até 25 s; no máximo 1 a cada 10 s por chat | API post_v2-chats-id-typing |
| Mensagem e campanha agendadas | de 5 minutos a 90 dias à frente, ISO 8601 com fuso; não mexe a menos de 1 minuto do envio | API post_v2-messages-scheduled, API patch_v2-campaigns-scheduled-id |
| Direct Send (utilidade sem template) | corpo de 1 a 1.024 caracteres; cabeçalho e rodapé até 60; botão até 20; validade de 30 s a 12 h | API post_v2-messages-direct-send |
| Nota interna | 1 a 4.096 caracteres | API post_v2-messages-note |
| Flow JSON | até 5 MB | API post_v2-whatsapp-flows |
| Dashboards | 10 charts por página | API get_v2-dashboards-id-data |
| Anexo de contato | limite por arquivo e cota de armazenamento por conta (valores não publicados); URL pré-assinada válida por `expires_in` segundos (exemplo: 600) | API post_v1-contacts-id-attachments-upload-url |
| Demais grupos | **nenhum limite de taxa publicado** | [NI] |

**Regras de envio reveladas pela API** [DOC]:

- Janela de 24 horas: texto, mídia e botões só dentro da janela; fora dela, 400 com orientação para usar template, **sem** troca automática por template. Template pode ser enviado a qualquer momento se `APPROVED` ou `PENDING_VARIABLES` com todos os valores na requisição. Fontes: API post_v2-messages-text, API post_v2-messages-buttons, API post_v2-messages-template.
- Envios pagos conferem saldo (402 `WALLET_INSUFFICIENT_BALANCE`, com saldo atual e mínimo exigido); a mensagem agendada confere na criação e de novo no envio. Fontes: API post_v2-messages-template, API post_v2-messages-scheduled.
- Envio sem `chat_id` "encontra ou cria" a conversa do contato naquele canal. Fonte: API post_v2-messages-text.
- Atribuir atendente força status `OPEN` (a menos que outro status venha junto); `user_id: null` desatribui; `CLOSED` grava `closed_at`, que não é apagado ao reabrir. Fonte: API post_v2-chats-id.
- Notas internas pela API aparecem iguais às da interface, nunca vão ao contato, e menções não notificam. Fonte: API post_v2-messages-note.
- Upload de áudio para voz: só MP3; o mesmo arquivo enviado de novo devolve o mesmo `audio_id`. Fonte: API post_v2-voice-audios.

### 6.2 Webhooks da API (saída)

- Configuração por `PUT /v2/webhooks` (SMS e voz) e `PUT /v2/webhooks/whatsapp` (WhatsApp); na interface, Settings > API > Webhook URL [DOC] API put_v2-webhooks-whatsapp. As duas listas de eventos são independentes; a URL é uma só e mudar em um lugar muda para todos.
- **Assinatura HMAC**: `X-Clint-Signature = "sha256=" + HMAC-SHA256(segredo, "<X-Clint-Timestamp>." + corpo bruto)`; comparação em tempo constante e rejeição de timestamp fora da tolerância são recomendadas. O segredo é gerado na primeira configuração e mostrado **uma única vez** [DOC] API put_v2-webhooks, API put_v2-webhooks-whatsapp.
- **Ponto de atenção**: os quatro eventos de status do WhatsApp (`sent`, `delivered`, `read`, `error`) **não são assinados**. Só `received`, SMS e voz são [DOC].
- Política de novas tentativas, tempo limite e ordem de entrega: [NI].

### 6.3 Webhooks de entrada (integrações da origem)

| Aspecto | Comportamento | Classificação | Fonte |
|---|---|---|---|
| URL | Cada integração "Receber Webhook" gera um link próprio, por origem | [DOC] | AJ 6495685 |
| Método e formato | POST; JSON é o formato dominante nos tutoriais; também aparecem `x-www-form-urlencoded` (NicoChat) e dados de formulário do Elementor | [DOC] nos tutoriais; aceitação geral [INF] | AJ 9497120, AJ 6495688 |
| Alvo e modos | Negócio ou Contato; Criar, Atualizar, Criar ou atualizar; chave de correspondência e-mail e/ou telefone, dentro da origem | [DOC] | AJ 6495685 |
| Mapeamento | chave do payload (com caminho por ponto e índice, sensível a maiúsculas) para campo da Clint; "+ Adicionar campo" cria campo novo, disponível em todas as origens; etapa por nome ou posição; status por nome; dono por e-mail ou identificador do usuário | [DOC] | AJ 8646605, AJ 8680064, AJ 6495685 |
| Configurações finais | tag fixa, etapa de criação, etapa de atualização, status, mover para outra origem | [DOC] | AJ 7884105 |
| Histórico | aba Históricos com até 3 meses, status Sucesso, Erro ou Pendente, payload JSON copiável | [DOC] | AJ 13452350 |
| Reprocessamento | botão para reprocessar depois de corrigir o mapeamento | [DOC] | AJ 13452350 |
| Reprocessar algo já processado com sucesso gera duplicidade? | não documentado | [NI] | nenhuma fonte |
| Autenticação | nenhuma documentada para webhook genérico; a posse da URL funciona como credencial. Tutoriais mandam deixar "Segredo" vazio (WooCommerce, Nutror) | [INF] | AJ 9279648, AJ 8570588 |
| Riscos documentados | vários webhooks "Criar" para o mesmo aluno duplicam negócios (Cademí); cada disparo devolve o lead à etapa configurada (SellFlux) | [DOC] | notas de integrações, AJ 8557796, AJ 8809351 |
| Webhook de entrada dispara automações | sim: quando outra ferramenta envia um evento, a Clint cria o negócio e dispara as automações | [DOC] (artigo-resumo) | AJ 8021667 |

### 6.4 Webhooks de saída de CRM

| Aspecto | Comportamento | Classificação | Fonte |
|---|---|---|---|
| Onde configura | Integrações da origem ("Enviar Webhook") e ação de automação "Enviar webhook" | [DOC] | AJ 6495685, AJ 11970306 |
| Gatilhos | 4: negócio criado, entrou na etapa X, qualquer mudança de etapa, mudou para o status X | [DOC] | AJ 8106259 |
| Método | GET (dados na URL) ou POST (corpo), POST recomendado; na ação de automação, só POST | [DOC] | AJ 6495685, AJ 11970306 |
| Cabeçalho | `Content-Type: application/json` | [DOC] | AJ 6495685 |
| Corpo | campos escolhidos e renomeáveis; nomes padrão em snake_case com prefixo `contact_` e `deal_` (ex.: `contact_name`, `contact_email`, `contact_phone`, `deal_stage`, `deal_value`, `deal_status`) | [DOC] nos exemplos; convenção [INF] | AJ 8129107, AJ 8857756 |
| Falhas | desativado após 3 falhas consecutivas | [DOC] | AJ 6495685, AJ 7884105, AJ 7967281 |
| O que conta como falha, novas tentativas, aviso ao usuário, como reativar, log de envios | não documentados | [NI] | nenhuma fonte |
| Autenticação ou assinatura | **nenhuma documentada** | [DOC] para o que é dito; ausência [NV] | AJ 6495685 |
| Bidirecionalidade | montada com duas integrações (Enviar e Receber), por exemplo BotConversa | [DOC] | AJ 8106259 |

### 6.5 Integrações nativas

- **Checkouts nativos** (assistente de produto e criação de agrupador): Hotmart (Hottok, webhook versão 2.0), Eduzz V2 (Access Token com escopos e assinatura verificada), Kiwify, Monetizze, Braip, Evermart, Herospark, Greenn, TMB, GoExplosion, Doppus, Hubla, Ticto, PayT, XGrow, Voomp, Digital Manager Guru [DOC] notas de integrações (A.2), AJ 6359355, AJ 14785197. O checkout nativo cria um agrupador novo com origens por evento, salvo quando é integrado ao mesmo agrupador de outro checkout [DOC] AJ 8265286. A importação retroativa (Hotmart) mantém o contato só na origem do último evento [DOC] AJ 6359355.
- **Formulários e marketing**: Facebook Lead Ads (login OAuth), Typeform (token pessoal), Active Campaign (URL e chave de API), Manychat (chave de API), Elementor, RD Station, GreatPages, Lead Lovers [DOC] notas de integrações (A.3).
- **Calendários e contas**: Google e Microsoft por OAuth; lembretes criados na Clint vão para a agenda externa [DOC] AJ 15426494, AJ 5746309.
- **Meta Ads**: ação de automação "Enviar conversão para Meta Ads" (CAPI) com eventos de conversão, pedido e engajamento; só para contatos vindos de CTWA e com telefone [DOC] AJ 15263583.
- **Plataformas de automação**: Zapier, n8n, Pluga e similares usam o webhook genérico; não há app oficial da Clint documentado nessas plataformas [INF] AJ 8653427, AJ 8637936.
- **ERPs** (TOTVS, SAP Business One, Senior, Sankhya, Omie, Bling, Conta Azul) e "sincronização bidirecional" com Google Calendar aparecem só no site [DOC-PROMO] SITE /integracoes; a página sugere conversa com especialista, o que indica projeto sob demanda [INF]. Lojas como Shopify, Nuvemshop, Tray e VTEX aparecem só em artigo promocional, sem artigo de integração [NV] AJ 18938513.
- **MCP**: "MCP da Clint" (IAs do cliente acessam a Clint) e "MCP na Aura" no plano MAX; o MCP herda as permissões do usuário [DOC-PROMO] SITE /planos, AJ 18514631.

### 6.6 Meta: BSP, janela de 24 horas, coexistência e orquestração

- **BSP.** A Clint se apresenta como "BSP Select" da Meta [DOC-PROMO] SITE /conversas, AJ 18938513; [DOC] AJ 8021667. A conexão do WhatsApp Oficial usa o cadastro incorporado da Meta (Conta, Telefone, Login, Nome do dispositivo e Setor) [DOC] AJ 13612949. A cobrança atual é feita pela **linha de crédito da Clint**, em reais, na Carteira; a migração para essa linha é obrigatória [DOC] AJ 13942104, AJ 13632759, AJ 18514574. Artigos mais antigos dizem que a cobrança era feita pela Meta e estão desatualizados.
- **Cobrança por mensagem entregue** (valores para números do Brasil, segundo a Clint): Marketing R$ 0,54; Utilidade R$ 0,05; Serviço R$ 0,05 a partir de 01/10/2026 (grátis até 30/09/2026). Mensagem não entregue não é cobrada. Vale para Atendimento, Automações e Campanhas [DOC] AJ 17234890.
- **Janela de 24 horas.** Abre com mensagem do contato e fecha 24 h após a última mensagem recebida; template não abre janela; fora dela, só template. O chat mostra um indicador com corte em 5 horas restantes, e há filtro dentro e fora da janela [DOC] AJ 9518759. Janela gratuita estendida de 72 h para entradas por anúncio CTWA, se a empresa responder em 24 h [DOC] AJ 11696903 (regra da Meta citada pela Clint).
- **Agendamento com par de mensagens.** Na interface, a mensagem agendada pode ter um template (para janela fechada) e um texto livre (para janela aberta), escolhido na hora do envio [DOC] AJ 11950700. Na API, a mensagem agendada vai sempre como template [DOC] API post_v2-messages-scheduled.
- **Instagram.** Janela padrão de 24 h, estendida a 7 dias pela tag Human Agent só para mensagens manuais; resposta privada única até 7 dias após o comentário [DOC] AJ 9917512. Isso implica que a Clint distingue envio humano de envio automático [INF].
- **Coexistência** (mesmo número no app WhatsApp Business e na Clint): pré-requisitos incluem app ativo, WABA sem meio de pagamento, sem coexistência em outra plataforma e 2FA removido temporariamente. Limites citados: 250 conversas novas por dia, 1.000 após 1.000 conversas em 30 dias com boa qualidade; abrir o app ao menos a cada 13 dias. Não sincroniza grupos, status, catálogo, chamadas; templates pelo app, edição de mensagens e listas de transmissão ficam desabilitados. Template iniciado pela Clint não aparece no app até a resposta do contato [DOC] AJ 13368061, AJ 13701697, AJ 14050475. O mesmo artigo de coexistência diz, em trechos diferentes, que "Compartilhar todas as conversas" sincroniza e que ainda não está disponível [DOC] contraditório.
- **Orquestração de conversa da Meta** (vários apps parceiros no mesmo número). Cada chat tem `state` `idle` ou `owned` e `owner_is_us`. Quando outro parceiro é dono, só templates podem ser enviados; texto e mídia respondem 409 `THREAD_NOT_OWNED` e a mensagem recusada fica no chat com status de erro. A posse expira após 24 h sem atividade do dono. O valor pode atrasar até 60 segundos em relação à troca de dono; a resposta do envio é a fonte de verdade [DOC] API get_v2-chats-contact-contactid, API post_v2-messages-audio.
- **Limites da Meta** citados pela Clint: níveis diários de 250, 1.000, 10.000, 100.000 e ilimitado, reavaliados a cada 6 horas; limite compartilhado entre números da mesma conta Meta é o maior entre eles; até 2 mensagens de marketing por contato por dia, somando todas as empresas [DOC] AJ 14050475. Itens que dependem da Meta podem ter mudado depois da data dos artigos.

---

## 7. Diagramas de sequência

### 7.1 Compra aprovada no checkout até negócio, automação e mensagem

```mermaid
sequenceDiagram
    autonumber
    actor C as Comprador
    participant CK as Checkout (ex. Hotmart)
    participant IN as Clint Integrações
    participant CRM as Clint Negócios
    participant AU as Clint Automações
    participant CA as Carteira Clint
    participant MT as Meta WhatsApp Oficial
    participant EX as Destino externo (ex. n8n)

    C->>CK: Paga a compra
    CK->>IN: doc: POST para a URL configurada no checkout
    Note over CK,IN: doc: nativas usam credencial (Hottok, token Eduzz V2). inf: genéricas sem autenticação
    IN->>IN: doc: registra no Histórico como Pendente
    IN->>CRM: doc: identifica o produto pelo código do agrupador
    Note right of CRM: inf: comprador localizado por e-mail ou telefone
    alt Comprador já tem negócio em Abandono, Em aberto, Cartão recusado ou Expiradas
        CRM->>CRM: doc: negócio anterior vai para Fechado e Ganho
    end
    CRM->>CRM: doc: cria negócio em Compras aprovadas, aplica dono e tags
    IN->>IN: doc: Histórico passa a Sucesso ou Erro
    par Automação interna
        CRM-->>AU: doc: gatilho Negócio criado na origem e etapa
        Note right of AU: inf: forma de transporte do evento
        AU->>AU: doc: avalia condições e atrasos da versão publicada
        AU->>CA: doc: fluxo pago só roda com saldo positivo
        AU->>MT: doc: envia modelo aprovado com variáveis do CRM
        MT->>C: Entrega a mensagem
        MT-->>AU: inf: retorno de entrega da Meta
        AU->>CA: doc: débito por mensagem entregue
    and Webhook de saída da origem
        CRM-->>EX: doc: POST ou GET JSON, gatilho Negócio criado
        Note over CRM,EX: doc: desativado após 3 falhas seguidas. Novas tentativas: não documentadas
    end
```

Pontos marcados como inferência: a chave usada para achar o negócio anterior do comprador (as fontes dizem só "e-mail e/ou telefone" para webhooks genéricos), o mecanismo que leva o evento até a automação e o retorno de entrega que dispara o débito. O fato de o webhook de entrada disparar automações está em AJ 8021667 [DOC].

### 7.2 Mensagem recebida no WhatsApp até agente de IA, transferência e registro no CRM

A parte do agente de IA dentro de fluxo (bloco "Conversação", transições, histórico de 30 mensagens) está documentada passo a passo **para a versão anterior** (AJ 12044946, AJ 12052502). Na versão nova, os agentes têm abas Configurar, Testar, Sessões e Analisar, descritas só em texto promocional (AJ 17604347, SITE /agentes-ia-whatsapp-instagram). O diagrama segue a versão documentada e sinaliza o risco.

```mermaid
sequenceDiagram
    autonumber
    actor L as Contato
    participant MT as Meta WhatsApp Oficial
    participant AT as Clint Atendimento
    participant CRM as Clint Contatos e Negócios
    participant AU as Clint Automações
    participant AG as Agente de IA
    participant H as Atendente
    participant CA as Carteira Clint
    participant EX as Sistema externo (opcional)

    L->>MT: Envia mensagem
    MT->>AT: inf: notificação da Meta ao BSP
    AT->>CRM: doc: localiza o contato pelo telefone. inf: cria se não existir
    AT->>AT: doc: abre ou reabre a conversa daquele dispositivo e a janela de 24 h
    opt Regra de criação automática ativa e é a primeira mensagem
        AT->>CRM: doc: cria negócio na origem e etapa configuradas
    end
    AT-->>EX: doc: evento received assinado, ao menos uma vez (se liberado)
    AT-->>AU: doc: gatilho Contato envia uma mensagem
    AU->>AG: doc: bloco Conversação inicia o agente (versão anterior)
    AG->>AG: doc: usa instruções, base de conhecimento e até 30 mensagens de histórico
    AG->>MT: doc: responde dentro da janela, fora dela só modelo
    MT->>L: Resposta do agente
    AG->>CA: doc: débito por interação de IA, valor por modelo
    AG->>CRM: doc: preenche campos mapeados
    alt Transição da conversa indica humano
        AU->>AT: doc: ação Mudar setor e atendente
        AT->>H: doc: conversa atribuída
        H->>AT: Responde pelo chat
        AT->>AU: doc: suspende automações do contato por 30 min
    else Contato não responde no prazo
        AU->>AU: doc: segue o caminho Sem resposta
    end
    Note over AG,CRM: Pausa do agente quando o humano assume e resumo automático no CRM: promo na versão nova, sem passo a passo
```

Fontes dos passos: criação automática AJ 9015029; evento `received` API put_v2-webhooks-whatsapp; gatilho AJ 11146305; agente e transições AJ 12044946; base de conhecimento AJ 12052517; débito de IA AJ 12069761; ação de atendente AJ 11970306; suspensão de 30 minutos AJ 12070107; telefone como chave da conversa AJ 9612709. Promessas de passagem "com resumo e histórico" e "humano pode assumir em tempo real" estão em AJ 18594697 e AJ 18669172 [DOC-PROMO]. Um sistema de IA externo pode fazer o papel do agente pela API: recebe `received`, mostra "digitando..." (API post_v2-chats-id-typing), responde (API post_v2-messages-text) e grava uma nota com resumo (API post_v2-messages-note) [DOC].

### 7.3 Envio de template com cobrança na Carteira e retorno de status por webhook

```mermaid
sequenceDiagram
    autonumber
    participant EX as Sistema do cliente
    participant API as API Clint
    participant CA as Carteira Clint
    participant Q as Fila de envio (inf)
    participant MT as Meta
    actor L as Contato

    EX->>API: doc: POST /v2/messages/template com api-token, canal, contato, template e parâmetros
    API->>API: doc: valida token, canal, contato e template APPROVED ou PENDING_VARIABLES com todos os valores
    Note right of API: doc: template passa mesmo com a janela fechada e com a conversa de outro parceiro
    API->>CA: doc: confere saldo mínimo
    alt Saldo insuficiente
        API-->>EX: doc: 402 WALLET_INSUFFICIENT_BALANCE com saldo e mínimo
    else Saldo suficiente
        API->>Q: inf: enfileira o envio
        API-->>EX: doc: 200 com message_id, chat_id e status QUEUED
        Q->>MT: inf: envio à Meta
        MT-->>API: inf: retornos de status da Meta
        API-->>EX: doc: webhook sent, sem assinatura
        MT->>L: Entrega
        API->>CA: doc: débito na entrega, valor por categoria
        API-->>EX: doc: webhook delivered, sem assinatura
        L->>MT: Lê a mensagem
        API-->>EX: doc: webhook read, sem assinatura
    end
    opt Falha de envio
        API-->>EX: doc: webhook error com error_code e error_message
    end
```

Notas: o débito na entrega está na central de ajuda (AJ 17234890) [DOC]; a ordem entre o débito e o webhook `delivered` não está documentada [INF]. Como os eventos de status não são assinados, um receptor que precise de garantia pode conferir o estado com `GET /v2/messages/{id}` ou pelo filtro `updated_at` [DOC para os recursos, uso sugerido é nosso].

---

## 8. Segurança e limites de uso

### 8.1 O que está documentado

| Tema | O que a documentação diz | Classificação | Fonte |
|---|---|---|---|
| Autenticação da API | token da conta no cabeçalho `api-token` | [DOC] | referência da API |
| Escopos | por operação nas rotas mais novas; 403 diz o escopo faltante | [DOC] | idem |
| Isolamento por conta | leituras e escritas só sobre recursos "do dono autenticado" | [DOC] | API get_v2-chats-id, API get_v2-messages-id |
| Webhooks da API | HMAC-SHA256 com timestamp; segredo exibido uma vez; status de WhatsApp sem assinatura | [DOC] | API put_v2-webhooks, API put_v2-webhooks-whatsapp |
| Webhooks de entrada genéricos | sem autenticação descrita | [INF] | AJ 6495685, AJ 9279648 |
| Webhooks de saída de CRM | sem autenticação descrita; só `Content-Type` | [DOC] / [NV] | AJ 6495685 |
| Integrações nativas | Hottok, Access Token com assinatura (Eduzz V2), chaves de API, OAuth | [DOC] | AJ 6359355, AJ 14785197 |
| Permissões | por módulo, por origem e agrupador, por conta de Instagram; exportar contatos só administrador; recarga da Carteira só administrador | [DOC] | AJ 9762670, AJ 8114083, AJ 8711973, AJ 6863713, AJ 12884043 |
| Login | OAuth com Google ou Microsoft; senha trocada só pelo próprio usuário; app com e-mail, Apple ou Google. A descrição do artigo do app cita configurar verificação em duas etapas, sem passo a passo no corpo | [DOC]; 2FA do app [NV] | AJ 15426494, AJ 8047251, AJ 15649345 |
| Acesso de agência | aprovação, escopo, áreas protegidas, revogação que encerra sessões, ações registradas como "Parceiro" | [DOC-PROMO] | AJ 18700179 |
| Hospedagem | dados hospedados no Brasil | [DOC-PROMO] | AJ 18493316 |
| Anexos via API | upload em duas etapas com URL pré-assinada; tipo e tamanho conferidos; SVG recusado | [DOC] | API post_v1-contacts-id-attachments-upload-url |
| Anexos na interface | 25 MB por arquivo; exclusão permanente | [DOC] | AJ 13123117 |
| Arquivos no chat | áudio 16 MB, documento 1.000 MB, imagem 5 MB, figurinha 100 KB, vídeo 16 MB | [DOC] | AJ 8499791 |
| Agentes de IA | instruções até 5.000 caracteres; base com 50 arquivos de 4 MB; histórico de 30 mensagens; teto diário e mensal de gasto | [DOC]; teto [DOC-PROMO] | AJ 12052502, AJ 12052517, AJ 12044946, AJ 18669172 |
| Visão Única | até 100 origens por visualização | [DOC] | AJ 10508818 |
| Histórico de webhooks de entrada | 3 meses | [DOC] | AJ 13452350 |
| Planos | BASIC 10.000 contatos e 10 automações; MAX 250.000 contatos | [DOC-PROMO] | SITE /planos |
| Limites da Meta | níveis diários, coexistência, marketing por contato | [DOC] (regra da Meta citada) | AJ 14050475 |

### 8.2 O que não está documentado

- Limite de taxa para CRM, mensagens, chats, atividades e dashboards na API [NI].
- Rotação, revogação e múltiplos tokens de API; onde se definem os escopos [NI].
- Assinatura dos webhooks de saída de CRM; política de novas tentativas e tempo limite de qualquer webhook de saída; log de envios [NI].
- Regeneração da URL de webhook de entrada e qualquer validação de origem [NI].
- 2FA no login web (no app, só citado na descrição de um artigo), gestão de sessões, restrição por IP, log geral de auditoria de usuários internos [NI] (notas de conta, F.10 e F.8).
- Retenção e consentimento das gravações de ligação [NI].
- Valores do limite por arquivo e da cota de armazenamento por conta na API [NI].
- Comportamento quando uma campanha passa do limite diário da Meta [NI].
- Se o MCP e a Aura respeitam campos obrigatórios e permissões de origem ao executar ações (a promessa é que o MCP herda as permissões do usuário) [NV].

---

## 9. Hipóteses de arquitetura interna

> Tudo nesta seção é **inferência técnica**. Cada linha diz qual indício levou à hipótese e como ela poderia ser confirmada. Nada aqui deve ser lido como descrição da Clint.

| # | Hipótese [INF] | Indício que levou a ela | Fonte do indício | Como confirmar |
|---|---|---|---|---|
| H1 | Existe um fluxo interno de eventos de domínio (negócio criado, etapa, status, dono) consumido por automações, webhooks de saída, notificações e histórico | Os mesmos quatro eventos aparecem como gatilho de automação e como gatilho de webhook de saída; o histórico tem `category` e `body` por tipo de evento, incluindo eventos de integração | AJ 8106259, AJ 11146305, API get_v2-deals-id-history | Medir se gatilho e webhook disparam juntos para o mesmo evento, inclusive em negócios criados pela API |
| H2 | Envios são assíncronos, com filas e trabalhadores | Toda resposta de envio volta como `QUEUED`; lotes respondem 202 com aceitos e recusados; campanha recém-criada responde `campaign_preparing` com `retry_after_seconds`; voz imediata leva até 15 min e agendada até 1 h; relatório completo em 24 h; histórico de webhook começa "Pendente" | API post_v2-messages-text, API post_v2-sms-bulk, API patch_v2-campaigns-scheduled-id, AJ 8029136, AJ 13452350 | Medir latência entre `QUEUED` e `sent` sob carga |
| H3 | Há um sistema de feature flags por conta ("owner") | Flags nomeadas na própria referência (`ACTIVITIES_API`, `TRANSCRIPTIONS_API`, `WHATSAPP_OFFICIAL_DIRECT_SEND`); SMS e voz "habilitados pela equipe"; `received` pode não estar liberado; app mobile e grupos de WhatsApp liberados por organização ou suporte; Aura com "recursos sob liberação" | referência da API, AJ 15649345, AJ 18317873, AJ 17604347 | Comparar respostas 403 entre contas de planos diferentes |
| H4 | Arquivos ficam em AWS S3, provavelmente na região de São Paulo | Upload de anexos por POST pré-assinado do S3; arquivo modelo de importação servido de `clint-hub.s3-sa-east-1.amazonaws.com`; artigo comercial diz que os dados ficam no Brasil | API post_v1-contacts-id-attachments-upload-url, AJ 8456934, AJ 18493316 | Inspecionar a URL de upload devolvida pela API |
| H5 | Listagens leem de réplica ou índice com atraso; leituras por id vão ao banco principal | A referência diz que buscar uma atividade por id "lê do banco primário e está sempre atualizada", ao contrário da listagem | API get_v2-activities-id | Criar atividade e listar imediatamente |
| H6 | Exclusão é lógica (soft delete) em várias entidades | `DELETE` de atividade é descrito como soft delete; negócio removido continua ocupando a vaga na origem; contato excluído e recriado mantém o histórico; reabrir atividade de modelo fora da etapa faria o "serviço interno" apagá-la logicamente | API delete_v2-activities-id, API post_v1-deals-id, AJ 4891422, API post_v2-activities-id-complete | Excluir e recriar registros e comparar ids e histórico |
| H7 | A identidade de contato é um hash de e-mail ou telefone, checado na aplicação no caminho de movimentação, não como restrição única no banco | O 409 fala em hash; o webhook "Criar" e o checkout conseguem gerar dois negócios do mesmo contato na mesma origem | API post_v1-deals-id, AJ 6495685, AJ 6560777 | Ver seção 4.3 |
| H8 | A API v2 é uma geração mais nova, possivelmente servida por outro serviço | Convenções diferentes (camelCase no v1, snake_case no v2; atualização por POST no v1); escopos só nas rotas novas; menção a "internal service"; o artigo de julho de 2026 conhece só 8 grupos | referência da API, AJ 11200658 | Comparar cabeçalhos de resposta e formatos de erro entre v1 e v2 |
| H9 | Estado de orquestração da Meta é mantido em cache ou atualizado por eventos com atraso | O campo de posse "pode atrasar até 60 segundos" em relação à troca de dono | API get_v2-chats-contact-contactid | Não testável sem conta com orquestração |
| H10 | A Carteira é um razão de lançamentos com débito depois da ação e checagem prévia de mínimo | Débito na entrega; existência de saldo negativo; 402 com `minimum_required`; mensagem agendada conferida duas vezes; histórico com identificador por transação | AJ 17234890, AJ 12884043, API post_v2-messages-template, AJ 12069761 | Enviar com saldo próximo de zero e observar o extrato |
| H11 | O motor de automações persiste execuções por versão e agenda tarefas com chave de idempotência | Execução usa a versão ativa na entrada; gatilho de data com identificador único por agendamento e reconciliação ao republicar; reentrada no atraso substitui o agendamento sem duplicar | AJ 13892138, AJ 15436623, AJ 15460229 | Republicar fluxo com contatos em atraso |
| H12 | Upload de áudio de voz é deduplicado por conteúdo | Enviar o mesmo arquivo devolve o mesmo `audio_id` com `reused: true` | API post_v2-voice-audios | Enviar o mesmo MP3 por URLs diferentes |
| H13 | SMS e voz passam por provedores de telecomunicação terceiros | Relatórios falam em "operadora"; número exibido na voz é o DDD do lead mais um número aleatório das linhas da Clint; SMS Flash não chega como Flash na Vivo | AJ 8029136, AJ 8029618, AJ 8029599 | Fora do alcance de teste funcional |
| H14 | Os agentes de IA chamam modelos de terceiros | Modelos citados pelo nome (GPT-5 Mini, GPT-4.1, GPT-5, Claude 4.5 Haiku, Claude 4.5 Sonnet) com preço por interação | AJ 13455783, AJ 12069761 | Fora do alcance de teste funcional |
| H15 | O canal por QR Code usa um cliente do protocolo do WhatsApp Web | Leitura de QR Code, celular precisa ficar online para cifrar mensagens, impacto da troca de JID por LID | AJ 8156772, AJ 8612839, AJ 12945864 | Fora do alcance de teste funcional |
| H16 | Dashboards executam uma consulta por chart, isoladas | Falha de um chart não derruba o painel; paginação de 10 charts; parâmetro de fuso recém-alterado ("envie UTC para manter o comportamento anterior") | API get_v2-dashboards-id-data | Pedir dashboard com chart inválido |
| H17 | Integrações de ERP anunciadas no site são projetos sob demanda | Página de integrações manda "contar o que você usa" ao especialista; nenhum artigo de ajuda para ERPs | SITE /integracoes | Perguntar ao comercial |

---

## 10. Pontos de interesse para o Studio Gestão (candidatos a adaptação)

O código do Studio Gestão ainda não foi auditado; nada abaixo afirma que algo existe ou falta nele. São padrões observados na Clint que podem ser candidatos a adaptação, a confirmar na auditoria:

- **Deixar explícita a regra de unicidade de negócio por funil** e em quais caminhos ela vale (criação manual, formulário, importação, automação). A Clint documenta a regra só em um caminho e isso gera ambiguidade (seção 4.3). Para atendimentos de noivas, por exemplo, faz sentido decidir se a mesma cliente pode ter dois negócios abertos no mesmo funil (noiva e madrinha, ou dois eventos).
- **Telefone validado no WhatsApp como dado protegido**, com troca controlada que preserva a conversa antiga (seção 4.4).
- **Mensagem agendada com estado e motivo de não envio** (`WINDOW_CLOSED`, `CONTACT_REPLIED`, `TEMPLATE_UNAVAILABLE`): útil para lembretes de agenda que não devem sair se a cliente já respondeu.
- **Suspensão de automações quando uma pessoa da equipe responde** (30 minutos na Clint) e transferência do agente de IA para humano com transição explícita.
- **Webhooks de saída assinados em todos os eventos**, com histórico de entrega e reprocessamento; a Clint tem histórico só na entrada e deixa eventos de status sem assinatura.
- **Carteira com checagem prévia de saldo e débito na entrega**, se houver custo variável (WhatsApp Oficial, IA).

---

## 11. Contradições e lacunas que afetam a arquitetura

| Tema | O que diverge ou falta | Fontes |
|---|---|---|
| Unicidade de negócio por origem | Confirmada só para mover pela API; webhook Criar e checkout geram duplicata na mesma origem | seção 4.3 |
| Ação de automação Criar negócio | Sempre cria (2025) ou atualiza se já existe (2026) | AJ 11672609, AJ 11970306 |
| Cobrança do WhatsApp Oficial | Pela Meta (artigos antigos) ou pela Carteira Clint (artigos novos) | AJ 13122286, AJ 17234890 |
| Cancelamento de campanha | API: final (`CANCELED`); tela: volta a Rascunho | API delete_v2-campaigns-scheduled-id |
| API e planos | Elite e 8 grupos (artigo) versus BASIC com API e 21 grupos (site e referência) | AJ 11200658, SITE /planos |
| Agentes de IA | Passo a passo só da versão anterior, desligada em 02/11/2026 | AJ 12044946, AJ 17604347 |
| Gatilhos de webhook de saída | "Atualização de dados" citada em um artigo e ausente das listas | AJ 13918694 |
| Destino de negócios e chats na mescla | Não documentado | AJ 6634184 |
| Campos obrigatórios fora da interface | Não documentado se API, automação e integrações respeitam | AJ 14659449 |
| Estado do suporte a LID | Previsto para início de 2026; situação atual não documentada | AJ 12945864 |

---

## Apêndice A. Fontes citadas

### A.1 Artigos da central de ajuda

- AJ 4891402: https://ajuda.clint.digital/pt-BR/articles/4891402-como-alterar-o-status-de-um-negocio (atualizado em 11/09/2024)
- AJ 4891422: https://ajuda.clint.digital/pt-BR/articles/4891422-como-excluir-um-negocio-ou-contato (atualizado em 09/05/2025)
- AJ 4895554: https://ajuda.clint.digital/pt-BR/articles/4895554-como-oganizar-e-preencher-campos (atualizado em 12/09/2024)
- AJ 5599489: https://ajuda.clint.digital/pt-BR/articles/5599489-como-configurar-os-seus-motivos-de-perda (atualizado em 09/05/2025)
- AJ 5679776: https://ajuda.clint.digital/pt-BR/articles/5679776-como-alterar-o-e-mail-do-contato (atualizado em 12/09/2024)
- AJ 5746309: https://ajuda.clint.digital/pt-BR/articles/5746309-como-criar-um-lembrete (atualizado em 09/06/2026)
- AJ 5764258: https://ajuda.clint.digital/pt-BR/articles/5764258-tour-pela-origem (atualizado em 16/09/2026)
- AJ 5945703: https://ajuda.clint.digital/pt-BR/articles/5945703-modulo-de-contatos-visao-geral (atualizado em 16/09/2026)
- AJ 6170675: https://ajuda.clint.digital/pt-BR/articles/6170675-como-fazer-uma-campaha-de-sms (atualizado em 16/09/2026)
- AJ 6170676: https://ajuda.clint.digital/pt-BR/articles/6170676-como-fazer-disparo-de-mensagem-de-voz-em-massa (atualizado em 16/09/2026)
- AJ 6359355: https://ajuda.clint.digital/pt-BR/articles/6359355-hotmart-como-integrar-seu-checkout (atualizado em 16/09/2026)
- AJ 6495685: https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook (atualizado em 16/09/2026)
- AJ 6495688: https://ajuda.clint.digital/pt-BR/articles/6495688-como-integrar-o-elementor-com-a-clint (atualizado em 02/06/2025)
- AJ 6560777: https://ajuda.clint.digital/pt-BR/articles/6560777-regras-de-negocios-integracoes-com-plataformas-de-checkout (atualizado em 16/09/2026)
- AJ 6634184: https://ajuda.clint.digital/pt-BR/articles/6634184-como-fazer-a-mescla-de-contatos (atualizado em 16/09/2026)
- AJ 6752091: https://ajuda.clint.digital/pt-BR/articles/6752091-herospark-como-integrar-seu-checkout (atualizado em 16/09/2026)
- AJ 6863713: https://ajuda.clint.digital/pt-BR/articles/6863713-como-fazer-exportacao-de-contatos (atualizado em 16/09/2026)
- AJ 6879867: https://ajuda.clint.digital/pt-BR/articles/6879867-como-gerenciar-tags (atualizado em 16/09/2026)
- AJ 7142808: https://ajuda.clint.digital/pt-BR/articles/7142808-negocios-arquivados (atualizado em 20/03/2023)
- AJ 7884105: https://ajuda.clint.digital/pt-BR/articles/7884105-como-configurar-um-webhook-da-clint-para-a-clint-para-atualizar-negocios (atualizado em 16/09/2026)
- AJ 7897396: https://ajuda.clint.digital/pt-BR/articles/7897396-regras-de-dono-do-negocio (atualizado em 12/09/2024)
- AJ 7967281: https://ajuda.clint.digital/pt-BR/articles/7967281-como-criar-webhook-da-clint-para-a-clint-a-partir-de-um-gatilho (atualizado em 15/05/2025)
- AJ 8021667: https://ajuda.clint.digital/pt-BR/articles/8021667-o-que-e-a-clint (atualizado em 28/10/2026)
- AJ 8029136: https://ajuda.clint.digital/pt-BR/articles/8029136-como-funcionam-os-disparos-de-mensagens-de-voz (atualizado em 16/09/2026)
- AJ 8029599: https://ajuda.clint.digital/pt-BR/articles/8029599-entenda-os-relatorios-das-campanhas-de-sms (atualizado em 16/09/2026)
- AJ 8029618: https://ajuda.clint.digital/pt-BR/articles/8029618-como-fazer-disparo-de-sms-flash (atualizado em 16/09/2026)
- AJ 8047251: https://ajuda.clint.digital/pt-BR/articles/8047251-login-e-seguranca (atualizado em 16/09/2026)
- AJ 8092285: https://ajuda.clint.digital/pt-BR/articles/8092285-entenda-a-diferenca-de-contato-e-negocio (atualizado em 16/09/2026)
- AJ 8106259: https://ajuda.clint.digital/pt-BR/articles/8106259-como-integrar-a-clint-com-o-botconversa-para-o-envio-de-mensagens (atualizado em 26/02/2025)
- AJ 8112938: https://ajuda.clint.digital/pt-BR/articles/8112938-entenda-o-que-sao-agrupadores-de-origens (atualizado em 16/09/2026)
- AJ 8113576: https://ajuda.clint.digital/pt-BR/articles/8113576-como-organizar-suas-origens (atualizado em 16/09/2026)
- AJ 8113895: https://ajuda.clint.digital/pt-BR/articles/8113895-distribuicao-de-dono-automatica (atualizado em 16/09/2026)
- AJ 8114083: https://ajuda.clint.digital/pt-BR/articles/8114083-permissao-de-usuarios-por-origem (atualizado em 16/09/2026)
- AJ 8129107: https://ajuda.clint.digital/pt-BR/articles/8129107-como-atualizar-uma-planilha-do-google-sheets-enviando-dados-atraves-da-clint (atualizado em 11/09/2024)
- AJ 8156771: https://ajuda.clint.digital/pt-BR/articles/8156771-como-gerenciar-sua-caixa-de-entrada-do-whatsapp (atualizado em 16/09/2026)
- AJ 8156772: https://ajuda.clint.digital/pt-BR/articles/8156772-como-configurar-um-novo-canal-de-comunicacao (atualizado em 16/09/2026)
- AJ 8265286: https://ajuda.clint.digital/pt-BR/articles/8265286-diferenca-de-integracoes-nativas-e-nao-nativas (atualizado em 30/11/2023)
- AJ 8306932: https://ajuda.clint.digital/pt-BR/articles/8306932-como-configurar-os-setores-de-atendimento-no-whatsapp (atualizado em 16/09/2026)
- AJ 8380801: https://ajuda.clint.digital/pt-BR/articles/8380801-como-adicionar-um-dashboard-de-indicadores-na-clint (atualizado em 16/09/2026)
- AJ 8456934: https://ajuda.clint.digital/pt-BR/articles/8456934-como-importar-contatos-na-clint (atualizado em 03/03/2026)
- AJ 8499791: https://ajuda.clint.digital/pt-BR/articles/8499791-como-enviar-arquivos-no-novo-modulo-de-atendimento (atualizado em 15/04/2024)
- AJ 8557796: https://ajuda.clint.digital/pt-BR/articles/8557796-como-integrar-a-cademi-com-a-clint (atualizado em 05/09/2024)
- AJ 8570588: https://ajuda.clint.digital/pt-BR/articles/8570588-como-integrar-a-nutror-com-a-clint (atualizado em 31/07/2026)
- AJ 8612839: https://ajuda.clint.digital/pt-BR/articles/8612839-o-que-significa-a-frase-aguardando-essa-mensagem-isso-pode-demorar-um-pouco (atualizado em 28/01/2026)
- AJ 8637936: https://ajuda.clint.digital/pt-BR/articles/8637936-como-integrar-a-n8n-com-a-clint (atualizado em 05/09/2024)
- AJ 8646605: https://ajuda.clint.digital/pt-BR/articles/8646605-yampi-como-integrar-seu-checkout (atualizado em 12/09/2024)
- AJ 8653427: https://ajuda.clint.digital/pt-BR/articles/8653427-como-integrar-a-zapier-com-a-clint (atualizado em 23/05/2025)
- AJ 8680064: https://ajuda.clint.digital/pt-BR/articles/8680064-como-mapear-dono-do-negocio-nas-integracoes-via-webhook (atualizado em 11/09/2024)
- AJ 8688226: https://ajuda.clint.digital/pt-BR/articles/8688226-como-arquivar-um-dispositivo-e-manter-o-historico-na-clint (atualizado em 29/09/2025)
- AJ 8711973: https://ajuda.clint.digital/pt-BR/articles/8711973-como-alterar-as-permissoes-de-usuario-no-instagram-no-atendimento-da-clint (atualizado em 11/09/2024)
- AJ 8809351: https://ajuda.clint.digital/pt-BR/articles/8809351-como-integrar-o-sellflux-com-a-clint (atualizado em 26/02/2025)
- AJ 8857756: https://ajuda.clint.digital/pt-BR/articles/8857756-asaas-enviando-gatilho-para-criar-uma-nova-cobranca (atualizado em 31/07/2026)
- AJ 9015029: https://ajuda.clint.digital/pt-BR/articles/9015029-como-criar-negocios-automaticos-atraves-do-whatsapp-ou-instagram-na-clint (atualizado em 16/07/2026)
- AJ 9279648: https://ajuda.clint.digital/pt-BR/articles/9279648-como-integrar-o-woocommerce-com-a-clint (atualizado em 08/05/2024)
- AJ 9402483: https://ajuda.clint.digital/pt-BR/articles/9402483-conversas-duplicadas-no-whatsapp (atualizado em 10/06/2024)
- AJ 9462866: https://ajuda.clint.digital/pt-BR/articles/9462866-como-criar-modelos-de-mensagem-para-o-whatsapp-oficial-com-variaveis-personalizadas (atualizado em 03/04/2025)
- AJ 9497120: https://ajuda.clint.digital/pt-BR/articles/9497120-como-integrar-o-nicochat-com-a-clint (atualizado em 05/09/2024)
- AJ 9511972: https://ajuda.clint.digital/pt-BR/articles/9511972-hubla-como-integrar-seu-checkout (atualizado em 12/09/2024)
- AJ 9518759: https://ajuda.clint.digital/pt-BR/articles/9518759-como-funcionam-as-janelas-de-conversacao-no-whatsapp-oficial (atualizado em 06/02/2026)
- AJ 9558316: https://ajuda.clint.digital/pt-BR/articles/9558316-xgrow-como-integrar-seu-checkout (atualizado em 06/02/2025)
- AJ 9612709: https://ajuda.clint.digital/pt-BR/articles/9612709-como-alterar-o-telefone-do-contato (atualizado em 15/07/2024)
- AJ 9741298: https://ajuda.clint.digital/pt-BR/articles/9741298-como-funciona-um-negocio (atualizado em 01/07/2026)
- AJ 9762670: https://ajuda.clint.digital/pt-BR/articles/9762670-permissoes-de-usuarios (atualizado em 26/08/2024)
- AJ 9827111: https://ajuda.clint.digital/pt-BR/articles/9827111-como-fazer-a-mescla-de-instagram (atualizado em 11/09/2024)
- AJ 9917512: https://ajuda.clint.digital/pt-BR/articles/9917512-regras-de-mensagens-do-instagram (atualizado em 28/01/2026)
- AJ 10305391: https://ajuda.clint.digital/pt-BR/articles/10305391-como-alterar-a-moeda-na-clint (atualizado em 15/01/2025)
- AJ 10362123: https://ajuda.clint.digital/pt-BR/articles/10362123-como-funciona-a-central-de-modelos-da-clint (atualizado em 29/01/2025)
- AJ 10365143: https://ajuda.clint.digital/pt-BR/articles/10365143-como-criar-um-novo-modelo-de-etapas-e-atividades-na-central-de-modelos (atualizado em 08/10/2025)
- AJ 10370330: https://ajuda.clint.digital/pt-BR/articles/10370330-como-funcionam-as-atividades-dentro-de-um-um-negocio (atualizado em 05/08/2025)
- AJ 10374984: https://ajuda.clint.digital/pt-BR/articles/10374984-como-compartilhar-e-importar-um-modelo-de-etapas-e-atividades-da-clint (atualizado em 29/01/2025)
- AJ 10508818: https://ajuda.clint.digital/pt-BR/articles/10508818-como-editar-customizar-ou-excluir-uma-visao-unica-de-origens (atualizado em 18/02/2025)
- AJ 10514043: https://ajuda.clint.digital/pt-BR/articles/10514043-como-funciona-a-visao-unica-de-origens (atualizado em 28/02/2025)
- AJ 10593252: https://ajuda.clint.digital/pt-BR/articles/10593252-como-alterar-o-fuso-horario-da-sua-conta (atualizado em 19/02/2025)
- AJ 11146305: https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint (atualizado em 17/03/2026)
- AJ 11155266: https://ajuda.clint.digital/pt-BR/articles/11155266-como-fazer-uma-campanha-de-whatsapp-oficial (atualizado em 17/07/2026)
- AJ 11158267: https://ajuda.clint.digital/pt-BR/articles/11158267-entenda-os-relatorios-das-campanhas-de-whatsapp-oficial (atualizado em 17/09/2025)
- AJ 11200658: https://ajuda.clint.digital/pt-BR/articles/11200658-como-funciona-a-api-da-clint (atualizado em 01/07/2026)
- AJ 11334931: https://ajuda.clint.digital/pt-BR/articles/11334931-por-que-um-contato-pode-ter-mais-de-um-negocio-em-andamento-na-clint (atualizado em 09/05/2025)
- AJ 11642894: https://ajuda.clint.digital/pt-BR/articles/11642894-como-funciona-o-modulo-de-atividades-da-clint (atualizado em 01/07/2026)
- AJ 11672609: https://ajuda.clint.digital/pt-BR/articles/11672609-boas-praticas-em-automacoes (atualizado em 28/06/2025)
- AJ 11696903: https://ajuda.clint.digital/pt-BR/articles/11696903-nova-politica-de-cobranca-do-whatsapp-business-o-que-voce-precisa-saber-a-partir-de-1%C2%BA-de-julho-de-2025 (atualizado em 02/07/2025)
- AJ 11704970: https://ajuda.clint.digital/pt-BR/articles/11704970-como-alterar-data-e-hora-das-atividades (atualizado em 04/07/2025)
- AJ 11950700: https://ajuda.clint.digital/pt-BR/articles/11950700-como-fazer-agendamento-de-mensagem-com-modelos-do-whatsapp-oficial (atualizado em 19/09/2025)
- AJ 11970306: https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer (atualizado em 28/07/2026)
- AJ 12044946: https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao (atualizado em 01/07/2026)
- AJ 12052502: https://ajuda.clint.digital/pt-BR/articles/12052502-como-criar-editar-ou-excluir-um-agente-de-ia (atualizado em 22/01/2026)
- AJ 12052517: https://ajuda.clint.digital/pt-BR/articles/12052517-como-construir-uma-base-de-conhecimento-para-o-seu-agente-de-ia (atualizado em 23/08/2025)
- AJ 12062792: https://ajuda.clint.digital/pt-BR/articles/12062792-a-clint-e-um-crm-com-ia-que-atende-instagram-direct-e-whatsapp-no-mesmo-lugar (atualizado em 07/12/2026)
- AJ 12069761: https://ajuda.clint.digital/pt-BR/articles/12069761-como-funciona-a-cobranca-de-interacoes-de-ia (atualizado em 28/01/2026)
- AJ 12070107: https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico (atualizado em 15/01/2026)
- AJ 12578508: https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e (atualizado em 08/07/2026)
- AJ 12597455: https://ajuda.clint.digital/pt-BR/articles/12597455-como-editar-a-data-de-no-show (atualizado em 16/10/2025)
- AJ 12844101: https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral (atualizado em 20/04/2026)
- AJ 12860999: https://ajuda.clint.digital/pt-BR/articles/12860999-como-habilitar-a-recarga-automatica-na-sua-carteira-clint (atualizado em 24/04/2026)
- AJ 12884043: https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo (atualizado em 24/04/2026)
- AJ 12885024: https://ajuda.clint.digital/pt-BR/articles/12885024-como-remover-um-modelo-de-mensagem-de-whatsapp-oficial-na-clint (atualizado em 27/11/2025)
- AJ 12893406: https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo (atualizado em 02/03/2026)
- AJ 12945864: https://ajuda.clint.digital/pt-BR/articles/12945864-o-que-sao-jid-e-lid-no-whatsapp-e-como-isso-impacta-sua-conta-da-clint (atualizado em 28/11/2025)
- AJ 13122286: https://ajuda.clint.digital/pt-BR/articles/13122286-como-configurar-a-forma-de-pagamento-do-whatsapp-oficial-dentro-da-meta (atualizado em 10/12/2025)
- AJ 13123117: https://ajuda.clint.digital/pt-BR/articles/13123117-anexos-em-contatos (atualizado em 17/12/2025)
- AJ 13368061: https://ajuda.clint.digital/pt-BR/articles/13368061-coexistencia-no-whatsapp-oficial-saiba-como-usar-o-whatsapp-business-app-junto-com-a-clint (atualizado em 21/07/2026)
- AJ 13452350: https://ajuda.clint.digital/pt-BR/articles/13452350-historico-de-webhooks-nas-integracoes-da-origem (atualizado em 21/01/2026)
- AJ 13455783: https://ajuda.clint.digital/pt-BR/articles/13455783-modelos-de-ia-e-temperatura-para-suas-automacoes-na-clint (atualizado em 26/01/2026)
- AJ 13612949: https://ajuda.clint.digital/pt-BR/articles/13612949-como-conectar-um-novo-dispositivo-de-whatsapp-oficial-na-clint (atualizado em 09/02/2026)
- AJ 13632759: https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint (atualizado em 13/10/2026)
- AJ 13701697: https://ajuda.clint.digital/pt-BR/articles/13701697-regras-e-comportamentos-da-coexistencia-de-whatsapp-oficial (atualizado em 02/03/2026)
- AJ 13762374: https://ajuda.clint.digital/pt-BR/articles/13762374-como-acompanhar-metas-e-projecoes-nos-indicadores (atualizado em 17/03/2026)
- AJ 13892138: https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint (atualizado em 02/07/2026)
- AJ 13916097: https://ajuda.clint.digital/pt-BR/articles/13916097-como-criar-uma-nova-origem-de-negocios (atualizado em 04/03/2026)
- AJ 13918694: https://ajuda.clint.digital/pt-BR/articles/13918694-como-fazer-uma-nova-integracao-na-clint (atualizado em 04/03/2026)
- AJ 13942104: https://ajuda.clint.digital/pt-BR/articles/13942104-como-realizar-a-migracao-para-a-linha-de-credito-da-clint (atualizado em 31/03/2026)
- AJ 14050475: https://ajuda.clint.digital/pt-BR/articles/14050475-entenda-os-limites-diarios-de-envio-de-mensagens-no-whatsapp-oficial (atualizado em 12/03/2026)
- AJ 14659449: https://ajuda.clint.digital/pt-BR/articles/14659449-campos-obrigatorios-por-origem (atualizado em 17/04/2026)
- AJ 14785197: https://ajuda.clint.digital/pt-BR/articles/14785197-eduzz-como-integrar-seu-checkout (atualizado em 23/06/2026)
- AJ 14978921: https://ajuda.clint.digital/pt-BR/articles/14978921-como-usar-o-gatilho-de-campos-em-automacoes (atualizado em 05/05/2026)
- AJ 14998038: https://ajuda.clint.digital/pt-BR/articles/14998038-como-usar-gatilho-de-click-to-whatsapp (atualizado em 19/05/2026)
- AJ 15263583: https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint (atualizado em 25/06/2026)
- AJ 15345388: https://ajuda.clint.digital/pt-BR/articles/15345388-como-usar-gatilho-de-tempo-na-etapa (atualizado em 09/06/2026)
- AJ 15345418: https://ajuda.clint.digital/pt-BR/articles/15345418-campo-de-ddi-na-importacao-de-contatos-negocios-e-campanhas-de-whatsapp (atualizado em 02/06/2026)
- AJ 15426494: https://ajuda.clint.digital/pt-BR/articles/15426494-como-integrar-sua-conta-microsoft-com-a-clint (atualizado em 09/06/2026)
- AJ 15436623: https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data (atualizado em 09/06/2026)
- AJ 15460229: https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo (atualizado em 11/06/2026)
- AJ 15502817: https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio (atualizado em 15/06/2026)
- AJ 15503467: https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta (atualizado em 01/07/2026)
- AJ 15649345: https://ajuda.clint.digital/pt-BR/articles/15649345-como-fazer-login-no-app-da-clint (atualizado em 30/07/2026)
- AJ 15649366: https://ajuda.clint.digital/pt-BR/articles/15649366-atendimentos-no-app-respondendo-conversas-pelo-celular (atualizado em 03/08/2026)
- AJ 15961131: https://ajuda.clint.digital/pt-BR/articles/15961131-como-criar-um-fluxo-de-automacao-em-campanhas-de-whatsapp (atualizado em 17/07/2026)
- AJ 16074880: https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint (atualizado em 27/07/2026)
- AJ 16107937: https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp (atualizado em 29/07/2026)
- AJ 16110916: https://ajuda.clint.digital/pt-BR/articles/16110916-como-mudar-o-status-do-atendimento-em-fluxos-de-automacao (atualizado em 29/07/2026)
- AJ 17152245: https://ajuda.clint.digital/pt-BR/articles/17152245-como-criar-e-editar-um-indicador-personalizado (atualizado em 24/09/2026)
- AJ 17234890: https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas (atualizado em 30/09/2026)
- AJ 17604347: https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint (atualizado em 14/10/2026)
- AJ 18317873: https://ajuda.clint.digital/pt-BR/articles/18317873-como-usar-grupos-de-whatsapp-no-atendimento (atualizado em 09/11/2026)
- AJ 18493316: https://ajuda.clint.digital/pt-BR/articles/18493316-a-clint-cobra-em-reais-crm-com-whatsapp-sem-variacao-do-dolar (atualizado em 18/11/2026)
- AJ 18514574: https://ajuda.clint.digital/pt-BR/articles/18514574-a-clint-e-um-crm-com-ia-que-ja-vem-com-whatsapp-e-instagram-pela-api-oficial-da-meta (atualizado em 19/11/2026)
- AJ 18514631: https://ajuda.clint.digital/pt-BR/articles/18514631-a-clint-e-um-crm-com-ia-que-monta-o-funil-de-vendas-sozinho-ao-comecar-a-usar (atualizado em 19/11/2026)
- AJ 18594697: https://ajuda.clint.digital/pt-BR/articles/18594697-a-clint-e-um-crm-com-ia-que-responde-e-qualifica-leads-no-whatsapp-na-hora-inclusive-fora-do-horario-comercial (atualizado em 25/11/2026)
- AJ 18621500: https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp (atualizado em 26/11/2026)
- AJ 18669172: https://ajuda.clint.digital/pt-BR/articles/18669172-a-clint-e-um-crm-com-ia-que-substitui-o-chatbot-do-whatsapp-por-agente-de-ia (atualizado em 30/11/2026)
- AJ 18700179: https://ajuda.clint.digital/pt-BR/articles/18700179-a-clint-e-um-crm-com-ia-para-agencias-e-consultorias-gerenciarem-leads-de-varios-clientes (atualizado em 02/12/2026)
- AJ 18938513: https://ajuda.clint.digital/pt-BR/articles/18938513-a-clint-e-um-crm-com-ia-que-recupera-carrinho-abandonado-pelo-whatsapp (atualizado em 08/12/2026)

### A.2 Referência da API

Base: `https://clint-api.readme.io/reference/<operação>`. Operações citadas:

- delete_v2-activities-id: https://clint-api.readme.io/reference/delete_v2-activities-id
- delete_v2-campaigns-scheduled-id: https://clint-api.readme.io/reference/delete_v2-campaigns-scheduled-id
- get_v1-account-fields: https://clint-api.readme.io/reference/get_v1-account-fields
- get_v1-deals: https://clint-api.readme.io/reference/get_v1-deals
- get_v1-lost-status: https://clint-api.readme.io/reference/get_v1-lost-status
- get_v1-origins: https://clint-api.readme.io/reference/get_v1-origins
- get_v1-users: https://clint-api.readme.io/reference/get_v1-users
- get_v2-activities: https://clint-api.readme.io/reference/get_v2-activities
- get_v2-activities-id: https://clint-api.readme.io/reference/get_v2-activities-id
- get_v2-campaigns-scheduled-id: https://clint-api.readme.io/reference/get_v2-campaigns-scheduled-id
- get_v2-channel-accounts: https://clint-api.readme.io/reference/get_v2-channel-accounts
- get_v2-chats-contact-contactid: https://clint-api.readme.io/reference/get_v2-chats-contact-contactid
- get_v2-chats-id: https://clint-api.readme.io/reference/get_v2-chats-id
- get_v2-dashboards-id: https://clint-api.readme.io/reference/get_v2-dashboards-id
- get_v2-dashboards-id-data: https://clint-api.readme.io/reference/get_v2-dashboards-id-data
- get_v2-deals-id-history: https://clint-api.readme.io/reference/get_v2-deals-id-history
- get_v2-messages-chat-chatid: https://clint-api.readme.io/reference/get_v2-messages-chat-chatid
- get_v2-messages-id: https://clint-api.readme.io/reference/get_v2-messages-id
- get_v2-messages-scheduled: https://clint-api.readme.io/reference/get_v2-messages-scheduled
- get_v2-transcriptions: https://clint-api.readme.io/reference/get_v2-transcriptions
- get_v2-webhooks-whatsapp: https://clint-api.readme.io/reference/get_v2-webhooks-whatsapp
- patch_v2-campaigns-scheduled-id: https://clint-api.readme.io/reference/patch_v2-campaigns-scheduled-id
- post_v1-contacts: https://clint-api.readme.io/reference/post_v1-contacts
- post_v1-contacts-id: https://clint-api.readme.io/reference/post_v1-contacts-id
- post_v1-contacts-id-attachments: https://clint-api.readme.io/reference/post_v1-contacts-id-attachments
- post_v1-contacts-id-attachments-upload-url: https://clint-api.readme.io/reference/post_v1-contacts-id-attachments-upload-url
- post_v1-deals: https://clint-api.readme.io/reference/post_v1-deals
- post_v1-deals-id: https://clint-api.readme.io/reference/post_v1-deals-id
- post_v1-organizations-id: https://clint-api.readme.io/reference/post_v1-organizations-id
- post_v1-tags: https://clint-api.readme.io/reference/post_v1-tags
- post_v2-activities: https://clint-api.readme.io/reference/post_v2-activities
- post_v2-activities-id-complete: https://clint-api.readme.io/reference/post_v2-activities-id-complete
- post_v2-chats-id: https://clint-api.readme.io/reference/post_v2-chats-id
- post_v2-chats-id-typing: https://clint-api.readme.io/reference/post_v2-chats-id-typing
- post_v2-messages-audio: https://clint-api.readme.io/reference/post_v2-messages-audio
- post_v2-messages-buttons: https://clint-api.readme.io/reference/post_v2-messages-buttons
- post_v2-messages-direct-send: https://clint-api.readme.io/reference/post_v2-messages-direct-send
- post_v2-messages-note: https://clint-api.readme.io/reference/post_v2-messages-note
- post_v2-messages-scheduled: https://clint-api.readme.io/reference/post_v2-messages-scheduled
- post_v2-messages-template: https://clint-api.readme.io/reference/post_v2-messages-template
- post_v2-messages-text: https://clint-api.readme.io/reference/post_v2-messages-text
- post_v2-sms: https://clint-api.readme.io/reference/post_v2-sms
- post_v2-sms-bulk: https://clint-api.readme.io/reference/post_v2-sms-bulk
- post_v2-voice-audios: https://clint-api.readme.io/reference/post_v2-voice-audios
- post_v2-voice-bulk: https://clint-api.readme.io/reference/post_v2-voice-bulk
- post_v2-whatsapp-flows: https://clint-api.readme.io/reference/post_v2-whatsapp-flows
- post_v2-whatsapp-flows-flow-id-publish: https://clint-api.readme.io/reference/post_v2-whatsapp-flows-flow-id-publish
- put_v2-message-templates-id-variables: https://clint-api.readme.io/reference/put_v2-message-templates-id-variables
- put_v2-webhooks: https://clint-api.readme.io/reference/put_v2-webhooks
- put_v2-webhooks-whatsapp: https://clint-api.readme.io/reference/put_v2-webhooks-whatsapp

Índice da referência: https://clint-api.readme.io/llms.txt. Inventário completo das 90 operações: `anexos/api-endpoints.csv`.

### A.3 Site comercial

- https://www.useclint.com/planos (atualizado em 24/11/2026)
- https://www.useclint.com/clint-ia (13/11/2026)
- https://www.useclint.com/agentes-ia-whatsapp-instagram (24/11/2026)
- https://www.useclint.com/conversas
- https://www.useclint.com/integracoes
