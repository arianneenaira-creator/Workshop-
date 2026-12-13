# 06. Experiência do usuário

Investigação funcional da Clint CRM, coleta de 13/12/2026. Este documento descreve como a Clint organiza menus, telas, fluxos e componentes, segundo a central de ajuda, as capturas oficiais publicadas nela e as notas por módulo (`anexos/notas-por-modulo/`). Nenhuma tela foi aberta em conta real: tudo o que segue vem de documentação e de imagens oficiais.

---

## 1. Como ler

### 1.1 Legenda de classificação

| Marca | Significado |
|---|---|
| **[DOC]** | Confirmada por documentação oficial (artigo passo a passo da central de ajuda ou referência da API). |
| **[DEM]** | Confirmada por demonstração (captura de tela oficial aberta nesta etapa ou citada nas notas). Vale para a data da captura. |
| **[PROMO]** | Texto oficial, mas de natureza promocional (artigos "A Clint é um CRM com IA que...", site comercial), sem passo a passo nem imagem da tela. Tratar como promessa. |
| **[INF]** | Inferência técnica nossa, a partir de evidências indiretas. |
| **[NV]** | Não verificada: citada, mas sem como confirmar sem conta autenticada. |
| **[NI]** | Não identificada nas fontes. |

Quando a tabela de passos diz "contagem nossa", o artigo descreve o fluxo e nós contamos as ações do usuário (clique, escolha ou preenchimento). Quando diz "nota", a contagem já vinha da seção G de `04-central-de-atendimento.md`.

### 1.2 Ressalva de versão (ler antes de tudo)

A Clint convive com duas gerações de interface. A versão anterior (domínio app.clint.digital, menu horizontal no topo) deixou de funcionar em 02/11/2026; a nova (app.useclint.com) tem menu lateral recolhível, busca global e a Aura como elemento central ([17604347](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint)) [DOC].

Consequências para este documento:

- **Quase todas as capturas oficiais são da versão anterior.** Na base coletada (430 artigos), 280 dos 311 artigos com data anterior a 16/09/2026 têm capturas; dos 30 artigos atualizados depois de 20/09/2026, só 2 têm capturas, e os demais trazem apenas uma imagem de capa [INF, contagem nossa sobre os arquivos coletados]. Resultado: a nova interface está descrita em texto, quase sem imagem.
- **O nome do módulo de mensagens varia.** A maioria dos artigos fala em menu superior **Atendimento**; artigos de 2026-09 a 2026-12 falam em **Conversas** no menu lateral ([17152264](https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial), [12062792](https://ajuda.clint.digital/pt-BR/articles/12062792-a-clint-e-um-crm-com-ia-que-atende-instagram-direct-e-whatsapp-no-mesmo-lugar)) [DOC]. Caminhos como "menu superior > Mais > Conta" podem estar desatualizados.
- **Cerca de 40% dos artigos têm data 16/09/2026 com segundos de diferença.** É republicação em lote; a data não prova que o texto ou a imagem foram revistos.
- **Nomes de planos**: artigos antigos citam Starter, Growth, Elite; o site atual usa BASIC, PRO e MAX.

Em cada tela da seção 3 indicamos de que geração vem a descrição.

---

## 2. Arquitetura de informação

### 2.1 Menu principal na versão anterior (visto em capturas)

As capturas mostram uma barra horizontal fixa no topo, com o logotipo à esquerda e, na ordem: **Negócios, Contatos, Atividades, Atendimento** (com contador vermelho "99+"), **Automações, Campanhas, Indicadores, Mais** ([12844101](https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral), captura de 14/11/2025; [11642894](https://ajuda.clint.digital/pt-BR/articles/11642894-como-funciona-o-modulo-de-atividades-da-clint), captura de 23/06/2025) [DEM]. À direita ficam um botão de ajuda "?", o botão azul **Novo +** e o avatar do usuário com seta.

Detalhes que as capturas acrescentam:

- O item **Atividades** também pode ter contador (captura de [11155266](https://ajuda.clint.digital/pt-BR/articles/11155266-como-fazer-uma-campanha-de-whatsapp-oficial) mostra "Atividades 42") [DEM].
- **Campanhas** abre um submenu com **Mensagem de voz, SMS, SMS Flash, WhatsApp** (mesma captura) [DEM].
- O avatar abre um menu curto com **Conta, Ajuda, Sair** e o número da versão ("Versão 1.8.30") numa captura de 20/08/2024 ([9762670](https://ajuda.clint.digital/pt-BR/articles/9762670-permissoes-de-usuarios)) [DEM].
- Nessa captura de 2024 o menu não tem **Atividades** nem **Automações**. Duas explicações compatíveis com as fontes: o módulo de Atividades ainda não existia (o artigo dele é de 2025) e Automações era módulo contratado à parte, com permissão própria de visualização ([12044652](https://ajuda.clint.digital/pt-BR/articles/12044652-como-contratar-o-modulo-de-automacoes-na-clint); captura da permissão em [13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint)) [INF].
- **Mais** reúne o que não cabe no topo: Central de Modelos, Integrações, Conta, Dashboard de Parceiro ou Indique e Ganhe; em artigo de 2024, também a página antiga de Indicadores ([10362123](https://ajuda.clint.digital/pt-BR/articles/10362123-como-funciona-a-central-de-modelos-da-clint), [13918694](https://ajuda.clint.digital/pt-BR/articles/13918694-como-fazer-uma-nova-integracao-na-clint), seção G de `07-conta-equipe-e-planos.md`) [DOC].

### 2.2 Menu da nova versão (descrito em texto)

O artigo de comparação entre versões descreve [DOC] ([17604347](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint)):

- menu lateral recolhível, com **Personalizar menu** por usuário (reordenar, esconder, criar grupos, mudar a posição da busca e do Início);
- no item **Negócios**: origens fixadas com alfinete, origens acessadas por último e negócios recentes;
- filtros de negócio, conversas, tags e campos num painel único, salvos por visualização no menu de três pontos;
- **Personalizar visualização** dos cards do funil, com prévia;
- busca global (contatos, negócios, chats, origens, telas) por **Ctrl+K** ou **Cmd+K**;
- **Configurações > Aparência** (tema claro, escuro ou do sistema; tamanho da letra);
- telas novas ou refeitas: **Agentes**, **Agenda**, **Horários de atendimento**, **Central de Notificações** (com categoria Automação), histórico de **Novidades** dentro do produto, painel de parceiro com **Trocar de conta**.

Outros artigos recentes acrescentam: avatar no menu lateral com bolinha de status de disponibilidade ([18336465](https://ajuda.clint.digital/pt-BR/articles/18336465-defina-sua-disponibilidade-e-veja-quem-esta-online-no-atendimento)), Aura no menu lateral com barra de progresso do modo automático de configuração ([18514631](https://ajuda.clint.digital/pt-BR/articles/18514631-a-clint-e-um-crm-com-ia-que-monta-o-funil-de-vendas-sozinho-ao-comecar-a-usar)), avisos "Requer ação" na central de notificações ([18700179](https://ajuda.clint.digital/pt-BR/articles/18700179-a-clint-e-um-crm-com-ia-para-agencias-e-consultorias-gerenciarem-leads-de-varios-clientes)) [DOC]. Não há captura oficial da nova barra lateral nas fontes coletadas [NI].

### 2.3 Árvore de menus e configurações

A árvore abaixo junta caminhos citados em artigos de épocas diferentes. Ela é uma reconstrução [INF] montada a partir de fatos [DOC] dispersos; itens marcados "(nova)" só aparecem em textos da nova versão.

```mermaid
flowchart TD
    APP["Clint"] --> NEG["Negócios"]
    APP --> CON["Contatos"]
    APP --> ATV["Atividades"]
    APP --> ATD["Atendimento / Conversas"]
    APP --> AUT["Automações"]
    APP --> CAM["Campanhas"]
    APP --> IND["Indicadores"]
    APP --> AGE["Agentes (nova)"]
    APP --> AGD["Agenda (nova)"]
    APP --> AURA["Aura (painel lateral)"]
    APP --> MAIS["Mais (versão anterior)"]
    APP --> CFG["Conta / Configurações"]

    NEG --> NEG1["Origens e grupos de origens"]
    NEG --> NEG2["Visualizações (visão única)"]
    NEG --> NEG3["Recentes"]
    NEG1 --> NEG4["Pipeline da origem (Kanban)"]
    NEG4 --> NEG5["Engrenagem da origem"]
    NEG5 --> O1["Etapas e atividades"]
    NEG5 --> O2["Integrações"]
    NEG5 --> O3["Campos obrigatórios"]
    NEG5 --> O4["Geral: motivos de perda, permissão de usuários, notificações"]
    NEG5 --> O5["Distribuição de dono"]
    NEG5 --> O6["Atribuição de ganho"]
    NEG5 --> O7["Alerta de tempo na etapa"]
    NEG1 --> G1["Configurações de grupo: Integrações Checkout"]

    ATD --> A1["Engrenagem do módulo"]
    A1 --> A2["Dispositivos / Configuração de canais"]
    A1 --> A3["Canais > WhatsApp: Setores, Usuários e Permissões"]
    A1 --> A4["Respostas rápidas"]
    A1 --> A5["Mensagens agendadas"]
    A1 --> A6["Notificações"]
    A1 --> A7["Grupos"]
    ATD --> A8["Painel Atendentes (nova)"]

    AUT --> U1["Lista de automações"]
    U1 --> U2["Fluxo: Editor e Insights"]

    CAM --> C1["Mensagem de voz"]
    CAM --> C2["SMS"]
    CAM --> C3["SMS Flash"]
    CAM --> C4["WhatsApp"]

    IND --> I1["Dashboards"]
    I1 --> I2["Construtor de charts"]

    MAIS --> M1["Central de Modelos"]
    MAIS --> M2["Integrações"]
    MAIS --> M3["Dashboard de Parceiro"]

    CFG --> S1["Informações da conta: idioma, moeda, fuso"]
    CFG --> S2["Informações pessoais"]
    CFG --> S3["Login e segurança"]
    CFG --> S4["Equipe: Usuários, permissões"]
    CFG --> S5["Setores e Telefonia"]
    CFG --> S6["Dados financeiros, Extrato, Carteira Clint, Plano"]
    CFG --> S7["API: token"]
    CFG --> S8["Importações; Ações em segundo plano"]
    CFG --> S9["Configurações gerais: campos, tags, motivos de perda, regras de dono"]
    CFG --> S10["Arquivados"]
    CFG --> S11["Aparência (nova)"]
```

Fontes dos ramos principais: seção G de `07-conta-equipe-e-planos.md` (Conta e Configurações), seção G de `04-central-de-atendimento.md` (engrenagem do Atendimento), itens CRM-004, CRM-014, CRM-021, CRM-022, CRM-028, CRM-031, CRM-033, CRM-034 de `05-crm-e-indicadores.md` (engrenagem da origem), INT-001 de `06-integracoes.md` (Integrações) e AUT-002, AUT-038 de `01-automacoes.md`.

### 2.4 Onde mora cada configuração

As configurações ficam espalhadas em quatro camadas, e o usuário precisa saber em qual delas procurar [INF, a partir dos caminhos documentados]:

| Camada | Como se chega | O que fica ali | Fonte |
|---|---|---|---|
| Conta | Avatar > Conta (anterior) ou Configurações (nova) | idioma, moeda, fuso, usuários, permissões, setores, telefonia, financeiro, plano, API, importações, campos, tags, motivos de perda padrão, regras de dono, arquivados | [17152265](https://ajuda.clint.digital/pt-BR/articles/17152265-como-adicionar-um-novo-usuario-na-sua-conta-da-clint), [4895454](https://ajuda.clint.digital/pt-BR/articles/4895454-gerenciamento-de-campos), [5599489](https://ajuda.clint.digital/pt-BR/articles/5599489-como-configurar-os-seus-motivos-de-perda) [DOC] |
| Grupo de origens | Três pontos do grupo > Configurações de grupo | integrações de checkout, visualização de campos, regras de dono do grupo | INT-001, CRM-009 [DOC] |
| Origem | Três pontos da origem > Configurações, ou engrenagem no topo do Kanban | etapas e atividades, integrações, campos obrigatórios, motivos de perda da origem, permissão de usuários, notificações, distribuição de dono, atribuição de ganho, alerta de tempo, visualização de negócios | [14659449](https://ajuda.clint.digital/pt-BR/articles/14659449-campos-obrigatorios-por-origem), [15181526](https://ajuda.clint.digital/pt-BR/articles/15181526-como-configurar-alerta-visual-de-tempo-nas-etapas-de-negocios), [8114083](https://ajuda.clint.digital/pt-BR/articles/8114083-permissao-de-usuarios-por-origem) [DOC] |
| Módulo | Engrenagem dentro do Atendimento | dispositivos, setores, permissões por canal, respostas rápidas, mensagens agendadas, notificações sonoras, grupos | seção G de `04-central-de-atendimento.md` [DOC] |

Um mesmo assunto pode morar em duas camadas. Motivos de perda têm lista padrão na conta e lista própria em cada origem; a padrão só vale para origens criadas depois ([5599489](https://ajuda.clint.digital/pt-BR/articles/5599489-como-configurar-os-seus-motivos-de-perda)) [DOC]. Notificações de novo negócio ficam na origem; notificações sonoras de mensagem ficam no Atendimento ([8114108](https://ajuda.clint.digital/pt-BR/articles/8114108-como-ativar-as-notificacoes-na-clint)) [DOC].

### 2.5 Hierarquia das informações

O modelo que o usuário enxerga segue esta ordem [DOC, CRM-008, CRM-009, CRM-035; diagrama INF]:

```mermaid
flowchart LR
    MOD["Modelo de etapas e atividades (Central de Modelos)"] -. "aplicado a" .-> ORI
    GRU["Grupo de origens"] --> ORI["Origem (pipeline)"]
    ORI --> ETA["Etapas (Base ... Fechado)"]
    ETA --> NEGO["Negócio (card)"]
    NEGO --> ATI["Atividades da etapa (cadência com script)"]
    CONT["Contato"] --> NEGO
    CONT --> CHAT["Conversas por dispositivo"]
    NEGO --> HIST["Histórico"]
```

- Toda origem pertence a um grupo; toda origem tem ao menos duas etapas (Base e Fechado) ([13916097](https://ajuda.clint.digital/pt-BR/articles/13916097-como-criar-uma-nova-origem-de-negocios)) [DOC].
- Um contato pode ter vários negócios, em origens e etapas diferentes; a lista de contatos mostra "Ver x negócio(s)" ([5945703](https://ajuda.clint.digital/pt-BR/articles/5945703-modulo-de-contatos-visao-geral)) [DOC][DEM].
- As listas principais repetem o mesmo cabeçalho: sobretítulo em caixa alta, título grande e contador. Exemplos nas capturas: "NEGÓCIOS DA ORIGEM / Abandono de carrinho / 24 oportunidades de Negócio", "LISTAGEM DE CONTATOS DA SUA CONTA / Contatos / 3394 contatos", "LISTAGEM DE AUTOMAÇÕES DA SUA CONTA / Automações" [DEM] (capturas 9, 10 e 1 da seção 8).

---

## 3. Estrutura das telas principais

### 3.1 Negócios

**Kanban da origem (versão anterior, capturas de 2024 e 2025)** [DEM]
A tela tem três faixas ([11642894](https://ajuda.clint.digital/pt-BR/articles/11642894-como-funciona-o-modulo-de-atividades-da-clint), [9762670](https://ajuda.clint.digital/pt-BR/articles/9762670-permissoes-de-usuarios), [5764258](https://ajuda.clint.digital/pt-BR/articles/5764258-tour-pela-origem)):

1. **Coluna esquerda recolhível**: título ORIGENS com lupa e seta, grupos com ícone e cor (ex.: "Mentoria X") e, abaixo de cada grupo, as origens; no fim, RECENTES. Uma seta "<" recolhe a coluna.
2. **Cabeçalho da origem**: sobretítulo "NEGÓCIOS DA ORIGEM", nome da origem, botão roxo **Negócio +**; barra de filtros (busca, Data, Campos, Tags, Dono do negócio, Status com contador, Mais filtros); linha com "N oportunidades de Negócio" e ícones de atualizar, exportar, configurar a origem e ajuda.
3. **Colunas de etapas**: nome da etapa, soma de valores (R$ ou US$), bolinha com a quantidade e três pontos (ações em massa). Cada card mostra nome do contato, tag (ex.: "Lançamento"), avatar, valor, avatar do dono (ou ícone de "sem dono"), atalhos de ligação, conversa e e-mail, contador de atividades ("0/1") e tempo na etapa ("28d", "34s"). Ao pé da coluna, **+ Adicionar negócio**.

O texto acrescenta [DOC]: a ordenação põe no topo o negócio criado ou atualizado mais recentemente ([10514043](https://ajuda.clint.digital/pt-BR/articles/10514043-como-funciona-a-visao-unica-de-origens)); o card novo de 2026 mostra empresa na linha das tags, valor ao lado das ações e uma **Prévia de Atendimento** com a última mensagem, status de leitura, canal e foto do atendente, que abre o chat pop-up ao clique ([13868979](https://ajuda.clint.digital/pt-BR/articles/13868979-preview-de-atendimento-visualize-as-ultimas-mensagens-direto-no-card-do-negocio)); o alerta de tempo na etapa marca cards em "Atenção" e "Crítico" conforme limites por etapa ([15181526](https://ajuda.clint.digital/pt-BR/articles/15181526-como-configurar-alerta-visual-de-tempo-nas-etapas-de-negocios)).

**Painel do negócio** [DEM, GIF sem data em [9741298](https://ajuda.clint.digital/pt-BR/articles/9741298-como-funciona-um-negocio)]
A captura animada mostra o negócio aberto em página própria, com a coluna de origens ainda à esquerda:

- trilha "grupo > origem > nome do negócio" no topo;
- bloco do contato: "SEM ORGANIZAÇÃO", nome, ícones de ligar, conversar, e-mail, agendar e nota; tags com "+";
- no canto superior direito, ícones de status e setas para o negócio anterior e o próximo;
- abas **Atividades, Contato, Empresa, Negócio, Histórico**;
- linha de etapas numeradas (Base, Prospecção, Conexão, No-show, Reunião, Fechado) com a etapa atual destacada e o avatar de quem a moveu;
- abaixo, à esquerda, a cadência por dia ("Dias", "Próximas atividades") com caixa de conclusão; à direita, o script da atividade selecionada com barra de edição.

O texto do artigo completa [DOC]: aba **Arquivos** ([13123117](https://ajuda.clint.digital/pt-BR/articles/13123117-anexos-em-contatos)), atalhos de VOIP, chat, e-mail, agendamento, lembrete e nota; mover de etapa clicando na bolinha da etapa e confirmando "Tem certeza que deseja avançar para esta etapa?"; clicar na etapa sem confirmar só mostra as atividades dela ([4891377](https://ajuda.clint.digital/pt-BR/articles/4891377-como-alterar-negocios-de-etapa-ou-de-origem)). O status fica "do lado direito da tela" ([4891402](https://ajuda.clint.digital/pt-BR/articles/4891402-como-alterar-o-status-de-um-negocio)).

**Próximo negócio** [DOC]: botões de avançar e voltar respeitam os filtros da pipeline; ficam desativados com dica quando não há negócio na fila ([13402079](https://ajuda.clint.digital/pt-BR/articles/13402079-como-funciona-a-navegacao-de-proximo-negocio-na-clint)).

**Visão única de origens (Visualizações)** [DOC]: seção própria no menu de origens; nasce como "Rascunho", recebe nome, cor e ícone, pode ser compartilhada; etapas com mesmo nome e posição são agrupadas, mas basta um acento diferente para não agrupar; limite de 100 origens ([10508425](https://ajuda.clint.digital/pt-BR/articles/10508425-como-criar-uma-nova-visao-unica-de-origens), [10514043](https://ajuda.clint.digital/pt-BR/articles/10514043-como-funciona-a-visao-unica-de-origens)).

**Central de Modelos** [DOC]: abas Todos, Compartilhados, Importados, Criados por mim; categorias à esquerda; busca; botões **Importar modelo** e **+ Novo modelo**; "Visualizar" ao passar o mouse ([10362123](https://ajuda.clint.digital/pt-BR/articles/10362123-como-funciona-a-central-de-modelos-da-clint)). O editor de modelo tem etapas reordenáveis por arrastar, modal de atividade em duas fases (dados, depois script) e, quando aberto a partir da origem, um botão de salvar com três alcances: **Salvar na origem**, **Salvar no modelo atual**, **Salvar como novo modelo** ([10366387](https://ajuda.clint.digital/pt-BR/articles/10366387-como-editar-um-modelo-de-etapas-e-atividades-a-partir-de-uma-origem)).

**Nova versão** [DOC, sem captura]: origens fixadas, recentes no menu, filtros salvos por visualização e personalização dos cards com prévia ([17604347](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint)).

### 3.2 Contatos

[DEM, captura sem data em [5945703](https://ajuda.clint.digital/pt-BR/articles/5945703-modulo-de-contatos-visao-geral)] Cabeçalho "LISTAGEM DE CONTATOS DA SUA CONTA / Contatos"; à direita, aviso amarelo clicável de duplicidade ("Existem 149 telefones e 1 conta de Instagram em duplicidade") e botão **Novo contato +**. Barra de filtros: busca, Campos, Tags, Motivo de Perda, Mais filtros. Linha "Selecionar todos" e contador de contatos. Cada linha: avatar, nome, telefone com ícone de conversa, e-mail, tags coloridas, "Ver N negócios" e três pontos.

O texto acrescenta [DOC]: operadores de filtro (Contém, Não contém, Igual, Diferente, Está vazio, Não está vazio, Maior que, Menor que) com E/OU; "Mais filtros" com origem, etapa (só depois da origem), status, dono, telefone e campanhas de SMS e Voz; barra inferior de ações em massa (criar negócio, tag, exportar, excluir) ([13162835](https://ajuda.clint.digital/pt-BR/articles/13162835-filtros-em-contatos), [10374326](https://ajuda.clint.digital/pt-BR/articles/10374326-como-utilizar-o-filtro-de-origens-e-etapas-no-modulo-de-contatos-e-atendimento), [5949255](https://ajuda.clint.digital/pt-BR/articles/5949255-como-realizar-acoes-em-massa-nos-contatos)). A nova versão traz "nova tabela de contatos" e novo fluxo de mesclagem com histórico ([17604347](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint)) [DOC, sem captura].

### 3.3 Atividades

[DOC, [11642894](https://ajuda.clint.digital/pt-BR/articles/11642894-como-funciona-o-modulo-de-atividades-da-clint); capturas de 23/06/2025] Lista única das atividades das etapas atuais, concluídas e personalizadas, respeitando permissões. Status **Em dia, Atrasado, Concluído**. Ordem pelo tempo restante. Filtros: Data (execução, criação, ganho, perda), Campos do negócio, Atividade (tipo), Status da atividade, Origem, Etapa (depende da origem), Tags, Dono, Status do negócio. Botão **Atividade+** no canto superior direito abre modal em três etapas (contato e negócio; nome, tipo, data e hora; script). Clicar na atividade abre o negócio na lateral direita, com as últimas conversas, sem sair da lista. Seleção múltipla abre barra inferior com Concluir, Data, Incluir/Remover tag e Ignorar ([11943082](https://ajuda.clint.digital/pt-BR/articles/11943082-como-realizar-acoes-em-massa-no-modulo-de-atividades)). O acesso ao módulo é uma permissão de página liberada só por administrador (AUT-048).

### 3.4 Atendimento (Conversas)

Fonte principal: seção G de `04-central-de-atendimento.md`, montada de artigos da versão anterior [DOC].

- **Lista de conversas**: abas de status Atribuídos a mim, Não atribuídos, Em espera, Em aberto, Fechadas, Todos; filtros rápidos Atribuídas a mim, Não atribuídas, Sem resposta, Lidas, Não lidas; grupos de filtro Conversas, Negócios, Contatos, Canais; ordenação (inclui "aguardando interação há mais tempo"); lupa; **Mais > Selecionar** para ações em massa; atalho **Nova conversa**; bolinha azul de não lida ([8156771](https://ajuda.clint.digital/pt-BR/articles/8156771-como-gerenciar-sua-caixa-de-entrada-do-whatsapp), [8156784](https://ajuda.clint.digital/pt-BR/articles/8156784-como-utilizar-os-filtros-no-whatsapp)).
- **Cabeçalho do chat**: nome do contato, atendente atual clicável, ícone de setor, relógio de espera, check de fechar, relógio de mensagens agendadas, mensagem fixada, temporizador da janela do Instagram.
- **Compositor**: emoji e GIF, clipe, câmera, microfone, coração (respostas rápidas), assinatura, nota interna, relógio de agendamento. Sobre cada mensagem: reação, responder, apagar, editar (até 15 minutos), fixar.
- **Coluna direita (painel do contato)**: Ações rápidas, Negócio selecionado, Contato, Negócio, Notas, Histórico, Conversas em outros dispositivos ([8770221](https://ajuda.clint.digital/pt-BR/articles/8770221-como-transferir-a-conversa-de-atendente-ou-setor-no-atendimento-de-whatsapp), [8341921](https://ajuda.clint.digital/pt-BR/articles/8341921-conheca-o-modulo-de-atendimento-do-seu-crm-favorito)).
- **Chat Pop-Up**: balão no canto inferior direito, disponível fora do módulo (abre a partir do card do negócio); herda os filtros do módulo; setas de anterior e próximo seguem a ordem da pipeline ([12821896](https://ajuda.clint.digital/pt-BR/articles/12821896-chat-pop-up-o-que-e-e-como-funciona)).

A única imagem aberta deste módulo ([8341921](https://ajuda.clint.digital/pt-BR/articles/8341921-conheca-o-modulo-de-atendimento-do-seu-crm-favorito)) é uma **ilustração promocional**, não uma captura: mostra lista de conversas à esquerda e, à direita, painel com botões de status (Ganho, Perdido, Aberto) e seções Negócio, Notas e Histórico. Serve como indício da composição, não como prova da tela [PROMO].

Nova versão [DOC, sem captura]: menu lateral **Conversas**, painel **Atendentes** aberto por ícone de fone com contador de pessoas online ([18336465](https://ajuda.clint.digital/pt-BR/articles/18336465-defina-sua-disponibilidade-e-veja-quem-esta-online-no-atendimento)), Aura dentro do chat para sugerir resposta, reescrever, resumir e salvar o resumo como nota ([17604347](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint)).

### 3.5 Automações

**Lista** [DEM, capturas de 14/11/2025 em [12844101](https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral)]: sobretítulo "LISTAGEM DE AUTOMAÇÕES DA SUA CONTA", título "Automações", campo **Buscar** com lupa e, em cada linha, o nome do fluxo e uma chave **ON/OFF** (verde ligada, cinza desligada) na ponta direita. O texto acrescenta que a lista mostra tag e ícone de suspensão quando o saldo da Carteira fica negativo ([12884043](https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo)) e que os três pontos de cada linha oferecem **Duplicar automação** ([13826669](https://ajuda.clint.digital/pt-BR/articles/13826669-como-duplicar-uma-automacao-ja-existente)) [DOC].

**Editor** [DOC + DEM]: o fluxo nasce em rascunho; o modo **Editor** tem bloco inicial **Iniciar quando...** com **+ Novo gatilho**, menu lateral com Gatilhos, Condições, Ação, Atraso e canais (WhatsApp Oficial, SMS/SMS Flash, Mensagem de Voz, Instagram, Conversação por IA); botões **Salvar** (rascunho) e **Publicar** (nova versão); aba **Insights** com números por bloco ([13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint), [12601916](https://ajuda.clint.digital/pt-BR/articles/12601916-insights-em-automacoes)). Uma captura de 20/11/2025 em [12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo) mostra essa paleta como coluna estreita de ícones à direita do canvas: seta de recolher, bandeira (gatilhos, destacada), WhatsApp com selo de verificado e balão de SMS [DEM].

**Painel de gatilhos** [DEM, citado na seção 6 de `00-api-site-e-fontes-externas.md`; capturas de [12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo)]: pop-up "Iniciar automação quando..." com categorias WhatsApp (selo "API oficial"), Instagram, Negócios, Contatos, Atividades, Campanha. Instagram, Atividades e Campanha aparecem esmaecidos em duas capturas e ausentes em outra [INF: ainda não liberados ou dependentes de configuração]. Cada gatilho tem título e frase explicativa ("Negócio criado: em uma determinada origem e etapa").

**Nova versão** [DOC, sem captura]: Aura ao lado do editor para montar ou ajustar o fluxo conversando; gatilho de mensagem recebida com escolha entre todas as mensagens ou só a primeira; criação de tag direto na condição ([17604347](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint)).

### 3.6 Campanhas

[DEM do submenu; DOC do fluxo] O item Campanhas abre submenu por canal (voz, SMS, SMS Flash, WhatsApp). A campanha de WhatsApp Oficial é um assistente linear com botões **Próximo**: dados (nome, conta da Meta, dispositivo), tipo de envio (**Mensagem única** ou **Fluxo de automação**), modelo, momento (agora ou agendado), seleção de contatos (filtros por campos, tags, origens, ou CSV), **Configurações Opcionais** (tag, criar negócio numa origem, status de conversa, atendente), revisão e **Enviar WhatsApp** ([11155266](https://ajuda.clint.digital/pt-BR/articles/11155266-como-fazer-uma-campanha-de-whatsapp-oficial), [15961131](https://ajuda.clint.digital/pt-BR/articles/15961131-como-criar-um-fluxo-de-automacao-em-campanhas-de-whatsapp)). Na opção Fluxo de automação, o construtor de automações aparece embutido dentro do assistente. A nova versão permite pausar, retomar e cancelar campanhas em disparo ([17604347](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint)) [DOC].

### 3.7 Indicadores

[DOC; sem captura nos artigos de 2026-09] **Novo Dashboard** parte de modelos ("Visão Geral", "Atendimento de WhatsApp", "Indicadores para High Ticket") e pede filtros padrão: Grupo de Origem, Origem, Usuário, Tags ([8380801](https://ajuda.clint.digital/pt-BR/articles/8380801-como-adicionar-um-dashboard-de-indicadores-na-clint)).

O **construtor de chart** abre num painel lateral com três abas ([17152245](https://ajuda.clint.digital/pt-BR/articles/17152245-como-criar-e-editar-um-indicador-personalizado), [13762374](https://ajuda.clint.digital/pt-BR/articles/13762374-como-acompanhar-metas-e-projecoes-nos-indicadores)):

- **Filtros**: Indicador, Variável (opcional), Tempo (criação, ganho ou execução), Filtro, Filtro Quantitativo;
- **Opções**: Metas por indicador;
- **Visualização**: Valores, Legendas, Projeção normal, Projeção dias úteis.

O tipo de gráfico é escolhido num seletor acima do chart; **Executar** mostra o resultado; **Adicionar ao dashboard** salva. Quando o formato não aceita mais indicadores, o botão fica desativado com aviso. Charts antigos ganham selo **legado** e botão **Recriar agora**. Clicar em qualquer ponto do gráfico abre a lista de registros ([14979547](https://ajuda.clint.digital/pt-BR/articles/14979547-como-visualizar-detalhes-dos-indicadores)). A Aura cria gráfico a partir de uma pergunta e oferece **Salvar no dashboard**.

A página antiga (2024) tinha blocos fixos Negócios, Ligações, Atividades e Funil, com dica em cada dado ([5173348](https://ajuda.clint.digital/pt-BR/articles/5173348-como-acompanhar-meus-indicadores-pela-plataforma)) [DOC, provavelmente desatualizada].

### 3.8 Agentes (tela nova, só em texto promocional)

[PROMO] Os artigos de novembro e dezembro de 2026 descrevem uma tela **Agentes** com criador assistido pela Aura e quatro abas: **Configurar** (ativar ferramentas de CRM), **Testar** (conversa simulada com painel lateral mostrando cada ação do agente; modo manual ou bateria de testes com clientes fictícios e regras de avaliação), **Sessões** (conversas reais) e **Analisar** (indicadores, volume, custo, histórico) ([18669172](https://ajuda.clint.digital/pt-BR/articles/18669172-a-clint-e-um-crm-com-ia-que-substitui-o-chatbot-do-whatsapp-por-agente-de-ia), [18700333](https://ajuda.clint.digital/pt-BR/articles/18700333-a-clint-e-um-crm-com-ia-que-padroniza-o-atendimento-comercial-sem-contratar-mais-gente), [18630764](https://ajuda.clint.digital/pt-BR/articles/18630764-a-clint-e-um-crm-com-ia-que-qualifica-leads-automaticamente-antes-de-passar-para-o-time-comercial)). O artigo de comparação de versões confirma em tom informativo "criador de agentes com Copilot, playground de testes, sessões, resumo e análise de cada agente" ([17604347](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint)) [DOC]. Não há passo a passo nem captura dessa tela [NI]. O percurso sugerido nos textos é: descrever o agente, ativar ferramentas, colocar o agente num fluxo de automação, testar, publicar, acompanhar.

### 3.9 Conta e Configurações

[DOC; seção G de `07-conta-equipe-e-planos.md`] Na versão anterior, avatar > **Conta** abre página com coluna esquerda de seções (informações da conta e pessoais, login e segurança, usuários, setores e telefonia, dados financeiros, extrato, Carteira Clint, plano, API, importações, configurações gerais, arquivados, ações em segundo plano). Na versão de 2026-09, o caminho para usuários passou a ser **Configurações > Equipe > Usuários** ([17152265](https://ajuda.clint.digital/pt-BR/articles/17152265-como-adicionar-um-novo-usuario-na-sua-conta-da-clint)). A lista de usuários tem contador **Assentos ativos** no topo e, por usuário, aba **Permissões** com seis blocos (Páginas, Atendimento, Negócios, Origens, Contatos, Conta) e opção de salvar grupo personalizado ([9762670](https://ajuda.clint.digital/pt-BR/articles/9762670-permissoes-de-usuarios)). Uma captura de 02/03/2026 mostra o formato de cada permissão: título em negrito, descrição curta e chave ON/OFF ("Automações: Visualizar o módulo de automações") ([13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint)) [DEM].

Configuração pessoal e configuração da conta ficam na mesma área, separadas só pela permissão de quem acessa [INF, seção G de `07`].

---

## 4. Fluxos operacionais e quantidade de etapas

"Passos" conta ações do usuário até a tarefa ficar concluída. Fluxos com preenchimento de vários campos numa mesma tela contam como um passo. As contagens servem para comparar ordem de grandeza, não para medir tempo.

| Tarefa | Caminho resumido | Passos | Como contado | Geração da tela | Fonte |
|---|---|---|---|---|---|
| Criar negócio (web) | **Negócio +** (ou "+ Adicionar negócio" na etapa, ou Novo + > Novo negócio) > origem, etapa, dono, valor, nome ou e-mail, telefone > **Adicionar negócio** | 3 | contagem nossa | anterior | [4886908](https://ajuda.clint.digital/pt-BR/articles/4886908-como-adicionar-negocios-manualmente-na-clint), [9741298](https://ajuda.clint.digital/pt-BR/articles/9741298-como-funciona-um-negocio) [DOC] |
| Criar negócio (app) | "+" > tipo > dados > **Salvar** | 3 | nota | app 2026 | [15649356](https://ajuda.clint.digital/pt-BR/articles/15649356-negocios-no-app-usando-o-quadro-de-pipelines) [DOC] |
| Mover de etapa (Kanban) | arrastar o card | 1 (mais 1 se a etapa exigir campo obrigatório: **Salvar e mover**) | contagem nossa | anterior | [4891377](https://ajuda.clint.digital/pt-BR/articles/4891377-como-alterar-negocios-de-etapa-ou-de-origem), [14659449](https://ajuda.clint.digital/pt-BR/articles/14659449-campos-obrigatorios-por-origem) [DOC] |
| Mover de etapa (dentro do negócio) | clicar na etapa > ícone abaixo > confirmar | 3 | contagem nossa | anterior | [4891377](https://ajuda.clint.digital/pt-BR/articles/4891377-como-alterar-negocios-de-etapa-ou-de-origem) [DOC] |
| Mover de etapa (app) | **Mover** > etapa | 2 | nota | app 2026 | [15649356](https://ajuda.clint.digital/pt-BR/articles/15649356-negocios-no-app-usando-o-quadro-de-pipelines) [DOC] |
| Marcar perda com motivo | abrir card > status **Perdido** > escolher motivo (> preencher campos obrigatórios, se houver) | 3 a 4 | contagem nossa | anterior (artigo de 2024) | [4891402](https://ajuda.clint.digital/pt-BR/articles/4891402-como-alterar-o-status-de-um-negocio), [5599489](https://ajuda.clint.digital/pt-BR/articles/5599489-como-configurar-os-seus-motivos-de-perda), [14659449](https://ajuda.clint.digital/pt-BR/articles/14659449-campos-obrigatorios-por-origem) [DOC] |
| Marcar perda em massa | três pontos da etapa > selecionar > Status > Perdido > motivo | 5 | contagem nossa | anterior | [5705212](https://ajuda.clint.digital/pt-BR/articles/5705212-como-realizar-acao-em-massa-nos-negocios) [DOC] |
| Trocar atendente | clicar no atendente > escolher | 2 | nota | anterior | [8770221](https://ajuda.clint.digital/pt-BR/articles/8770221-como-transferir-a-conversa-de-atendente-ou-setor-no-atendimento-de-whatsapp) [DOC] |
| Transferir de setor | ícone de setor > setor e nota opcional > confirmar | 3 | nota | anterior | [8770221](https://ajuda.clint.digital/pt-BR/articles/8770221-como-transferir-a-conversa-de-atendente-ou-setor-no-atendimento-de-whatsapp) [DOC] |
| Agendar mensagem (web, QR) | relógio > blocos de mensagem > data e hora > **Criar agendamento** | 4 a 5 | nota | anterior | [8307490](https://ajuda.clint.digital/pt-BR/articles/8307490-como-fazer-um-agendamento-de-mensagem-de-whatsapp) [DOC] |
| Agendar mensagem (WhatsApp Oficial, com modelo) | **Agendar mensagem** > **+ Selecionar modelo** > **Selecionar** > texto para janela aberta > **Adicionar** > data e hora > **Confirmar** | 7 | contagem nossa | anterior | [11950700](https://ajuda.clint.digital/pt-BR/articles/11950700-como-fazer-agendamento-de-mensagem-com-modelos-do-whatsapp-oficial) [DOC] |
| Agendar mensagem (navegador do celular) | menu > Atendimento > conversa > ... > confirmar | 8 | nota | web responsiva 2025 | [12292656](https://ajuda.clint.digital/pt-BR/articles/12292656-como-fazer-um-agendamento-de-mensagem-de-whatsapp-ou-instagram-pela-versao-mobile) [DOC] |
| Criar automação simples | **Automações** > **Nova automação+** > nome > **Salvar** > **+ Novo gatilho** > escolher > **Salvar** > adicionar bloco de ação e configurá-lo > **Publicar** | 9 a 10 | contagem nossa | anterior (artigo 2026-07) | [13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint) [DOC] |
| Disparar campanha de WhatsApp Oficial | Campanhas > WhatsApp > **Enviar Whatsapp** > nome, conta, dispositivo > tipo > modelo (2 cliques) > momento > **Próximo** > contatos > **Salvar Seleção** > opcionais > **Próximo** > revisar > **Enviar WhatsApp** | 13 a 14 | contagem nossa | anterior (artigo 2026-07) | [11155266](https://ajuda.clint.digital/pt-BR/articles/11155266-como-fazer-uma-campanha-de-whatsapp-oficial) [DOC] |
| Criar indicador personalizado | **Novo chart** > Adicionar indicador > Tempo > tipo de gráfico > **Executar** > **Adicionar ao dashboard** (Variável, Filtro e Filtro Quantitativo opcionais) | 6 obrigatórios, até 9 | contagem nossa sobre os 8 passos numerados | nova (2026-09) | [17152245](https://ajuda.clint.digital/pt-BR/articles/17152245-como-criar-e-editar-um-indicador-personalizado) [DOC] |
| Convidar usuário | Configurações > Equipe > Usuários > **Adicionar usuário** > e-mail e grupo de permissões > **Continuar** > setores > **Enviar convite** | 7 | contagem nossa | nova (2026-09) | [17152265](https://ajuda.clint.digital/pt-BR/articles/17152265-como-adicionar-um-novo-usuario-na-sua-conta-da-clint) [DOC] |
| Convidar usuário (versão antiga) | avatar > Conta > Usuários > **Adicionar usuário** > e-mail > grupo > setor > **Enviar convite** > código de segurança > **Continuar** | 10 | contagem nossa | anterior | [8055242](https://ajuda.clint.digital/pt-BR/articles/8055242-como-adicionar-um-novo-usuario-na-sua-conta) [DOC] |
| Conectar WhatsApp Oficial (versão resumida) | Conversas > engrenagem > Dispositivos > **Conectar WhatsApp** > **Conectar com o Facebook** e login > conta comercial e número > código | 5 numerados (cerca de 7 ações) | contagem do artigo | nova (2026-09) | [17152264](https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial) [DOC] |
| Conectar WhatsApp Oficial (versão detalhada) | Atendimento > Configurações > Configuração de canais > Dispositivo > WhatsApp API Oficial > Novo dispositivo > cartão > 2 caixas de ciência com **Continuar** > login Meta > 4 seletores > número > permissões > **Concluir** > nome e setor > **Finalizar** > **Fechar e concluir** | cerca de 20 | contagem nossa | anterior (2026-02) | [13612949](https://ajuda.clint.digital/pt-BR/articles/13612949-como-conectar-um-novo-dispositivo-de-whatsapp-oficial-na-clint) [DOC] |
| Conectar WhatsApp por QR | engrenagem > dispositivo > nome, setor, opções > QR no celular | cerca de 8 cliques e a leitura do QR | nota | anterior | [8156772](https://ajuda.clint.digital/pt-BR/articles/8156772-como-configurar-um-novo-canal-de-comunicacao) [DOC] |
| Colocar em espera, fechar, reabrir conversa | um ícone | 1 | nota | anterior | [8308850](https://ajuda.clint.digital/pt-BR/articles/8308850-como-colocar-uma-conversa-em-espera-no-whatsapp) [DOC] |

Leitura dos números [INF]: tarefas de rotina (mover, trocar atendente, mudar estado da conversa) ficam entre 1 e 3 ações. Tarefas de configuração e de disparo (automação, campanha, conexão oficial) passam de 7 e dependem de assistentes em etapas. A diferença entre as duas versões do mesmo artigo (WhatsApp Oficial: cerca de 20 ações contra 5 passos numerados) mostra que a nova documentação descreve de forma mais enxuta, sem que se possa afirmar que a tela ficou mais curta [NV].

---

## 5. Componentes reutilizáveis observados

| Componente | Onde aparece | Comportamento documentado ou visto | Fonte e classe |
|---|---|---|---|
| Barra de filtros em menus suspensos | pipeline, contatos, atividades, atendimento | busca à esquerda; Data, Campos, Tags, Dono, Status (com contador de filtros ativos), Mais filtros, **Limpar filtros** | capturas de [6662705](https://ajuda.clint.digital/pt-BR/articles/6662705-como-filtrar-na-pipeline) e [5945703](https://ajuda.clint.digital/pt-BR/articles/5945703-modulo-de-contatos-visao-geral) [DEM] |
| Seletor de data com atalhos | pipeline, atividades, indicadores | atalhos Hoje, Ontem, Essa semana, Semana passada, Esse mês, Mês passado, Esse ano; quatro ícones para a base da data (criado, ganho, perdido, agendado); calendário de dois meses lado a lado | [6662705](https://ajuda.clint.digital/pt-BR/articles/6662705-como-filtrar-na-pipeline) [DEM] |
| Filtro composto | campos em pipeline, contatos, negócios, atividades, condições de automação | campo, operador, valor; E/OU; grupos de condição; **Aplicar** | [6662705](https://ajuda.clint.digital/pt-BR/articles/6662705-como-filtrar-na-pipeline), [13162835](https://ajuda.clint.digital/pt-BR/articles/13162835-filtros-em-contatos) [DOC] |
| Faixa mínimo/máximo com Aplicar e "?" | Mais filtros da pipeline | "Atividades concluídas 0 à 0", "Tempo na etapa 0 à 0 dias na etapa"; cada linha com seu Aplicar e ícone de ajuda | [5764258](https://ajuda.clint.digital/pt-BR/articles/5764258-tour-pela-origem) [DEM] |
| Seletor encadeado origem > etapa | filtros, criar negócio, ações em massa, campanhas, automações | a etapa só fica ativa depois de escolher a origem | [10374326](https://ajuda.clint.digital/pt-BR/articles/10374326-como-utilizar-o-filtro-de-origens-e-etapas-no-modulo-de-contatos-e-atendimento), [11642894](https://ajuda.clint.digital/pt-BR/articles/11642894-como-funciona-o-modulo-de-atividades-da-clint) [DOC] |
| Chave ON/OFF | lista de automações, permissões de usuário, configurações de canais | ligar e desligar sem abrir o item | capturas de [12844101](https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral) e [13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint) [DEM] |
| Cabeçalho de lista padronizado | negócios, contatos, automações | sobretítulo em caixa alta, título grande, contador de registros, botão primário roxo à direita | capturas 1, 9, 10 da seção 8 [DEM] |
| Botão global **Novo +** | barra superior (anterior) | atalho para criar negócio e para importação CSV | [4886908](https://ajuda.clint.digital/pt-BR/articles/4886908-como-adicionar-negocios-manualmente-na-clint), [5077074](https://ajuda.clint.digital/pt-BR/articles/5077074-como-importar-negocios-na-clint) [DOC][DEM] |
| Menu de três pontos ("Mais opções") | origens, etapas, modelos, charts, automações, contatos | ações secundárias e destrutivas por item | vários [DOC] |
| Barra inferior de ações em massa | contatos, atividades, negócios | aparece após seleção; Concluir, Data, Tag, Exportar, Excluir conforme o módulo | [5949255](https://ajuda.clint.digital/pt-BR/articles/5949255-como-realizar-acoes-em-massa-nos-contatos), [11943082](https://ajuda.clint.digital/pt-BR/articles/11943082-como-realizar-acoes-em-massa-no-modulo-de-atividades) [DOC] |
| Painel lateral direito | atividades (abre negócio), construtor de chart, gatilhos de automação | detalha ou configura sem trocar de página | [11642894](https://ajuda.clint.digital/pt-BR/articles/11642894-como-funciona-o-modulo-de-atividades-da-clint), [17152245](https://ajuda.clint.digital/pt-BR/articles/17152245-como-criar-e-editar-um-indicador-personalizado), [12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo) [DOC][DEM] |
| Assistente em etapas | conexão de WhatsApp Oficial, campanhas, convite de usuário, importação, criação de atividade | botões Continuar ou Próximo, revisão final | [13612949](https://ajuda.clint.digital/pt-BR/articles/13612949-como-conectar-um-novo-dispositivo-de-whatsapp-oficial-na-clint), [11155266](https://ajuda.clint.digital/pt-BR/articles/11155266-como-fazer-uma-campanha-de-whatsapp-oficial), [18683557](https://ajuda.clint.digital/pt-BR/articles/18683557-a-clint-e-um-crm-com-ia-que-migra-a-planilha-de-leads-sem-perder-o-historico) [DOC] |
| Variáveis | scripts de atividades, SMS, listas do WhatsApp Oficial, agendamentos | botão **Adicionar variáveis** ou ícone {}; campos de negócio, contato, organização e usuário | [5120130](https://ajuda.clint.digital/pt-BR/articles/5120130-como-criar-alterar-e-utilizar-variaveis-nas-atividades), [14980054](https://ajuda.clint.digital/pt-BR/articles/14980054-como-adicionar-variaveis-e-emojis-em-mensagens-de-lista) [DOC]; sintaxe literal [NV] |
| Confirmação por digitação | excluir visualização, arquivar e desarquivar dispositivo | digitar "excluir", "arquivar", "desarquivar" e confirmar | [10508818](https://ajuda.clint.digital/pt-BR/articles/10508818-como-editar-customizar-ou-excluir-uma-visao-unica-de-origens), [8688226](https://ajuda.clint.digital/pt-BR/articles/8688226-como-arquivar-um-dispositivo-e-manter-o-historico-na-clint) [DOC] |
| Modal de confirmação simples | mover etapa dentro do negócio, excluir etapa, ações em massa | "Tem certeza...?" com Sim | [9741298](https://ajuda.clint.digital/pt-BR/articles/9741298-como-funciona-um-negocio) [DOC] |
| Rascunho e publicação | automações, visualizações, agentes | rascunho não afeta a operação; publicar cria versão | [13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint), [10508425](https://ajuda.clint.digital/pt-BR/articles/10508425-como-criar-uma-nova-visao-unica-de-origens) [DOC]; agentes [PROMO] |
| Botão de salvar com alcance | editor de modelo aberto pela origem | Salvar na origem, no modelo atual, como novo modelo | [10366387](https://ajuda.clint.digital/pt-BR/articles/10366387-como-editar-um-modelo-de-etapas-e-atividades-a-partir-de-uma-origem) [DOC] |
| Setas anterior/próximo | negócio, chat pop-up, visão única | percorrer a fila filtrada sem voltar à lista | [13402079](https://ajuda.clint.digital/pt-BR/articles/13402079-como-funciona-a-navegacao-de-proximo-negocio-na-clint) [DOC] |
| Contadores e selos | menu (99+, 42), etapas, Assentos ativos, atendentes online, selo "legado" | número visível sem abrir a tela | capturas [DEM]; [17152245](https://ajuda.clint.digital/pt-BR/articles/17152245-como-criar-e-editar-um-indicador-personalizado) [DOC] |
| Aviso persistente | rodapé da origem com etapa excluída ligada a integração; aviso de duplicidade em contatos; avisos no topo da conversa no app | fica visível até a causa ser resolvida | [10383780](https://ajuda.clint.digital/pt-BR/articles/10383780-aviso-relacionado-a-exclusao-de-etapa-com-integracao) [DOC]; [5945703](https://ajuda.clint.digital/pt-BR/articles/5945703-modulo-de-contatos-visao-geral) [DEM] |
| Dica "?" e tooltip | filtros, indicadores, contador de distribuição | explicação curta junto ao dado | [5764258](https://ajuda.clint.digital/pt-BR/articles/5764258-tour-pela-origem) [DEM]; [8113895](https://ajuda.clint.digital/pt-BR/articles/8113895-distribuicao-de-dono-automatica) [DOC] |
| Busca global | toda a aplicação (nova) | Ctrl+K ou Cmd+K, busca contatos, negócios, chats, origens e telas | [17604347](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint) [DOC] |

---

## 6. Experiência mobile

A Clint teve três respostas ao uso no celular, em épocas diferentes [DOC]:

1. **Versão responsiva no navegador** (artigo de 2024): arrastar a pipeline para os lados, seta para grupos e origens, três barrinhas para os módulos, Conta com dados pessoais, financeiros, extrato, usuários, setores e telefonia, atalho "Adicionar à Tela de Início" ([9903567](https://ajuda.clint.digital/pt-BR/articles/9903567-como-funciona-a-versao-responsiva-da-clint)).
2. **Agendamento pelo navegador do celular** (2025): 8 passos ([12292656](https://ajuda.clint.digital/pt-BR/articles/12292656-como-fazer-um-agendamento-de-mensagem-de-whatsapp-ou-instagram-pela-versao-mobile), [12293892](https://ajuda.clint.digital/pt-BR/articles/12293892-como-fazer-um-agendamento-de-mensagem-de-modelos-do-whatsapp-oficial-pela-versao-mobile)).
3. **App nativo iOS e Android** (artigos de 06 a 08/2026), que precisa ser habilitado para a organização; sem isso aparece "App não habilitado" ([15649345](https://ajuda.clint.digital/pt-BR/articles/15649345-como-fazer-login-no-app-da-clint)).

### 6.1 O que o app cobre

| Área | O que os artigos descrevem | Fonte |
|---|---|---|
| Entrada | login por e-mail, Apple ou Google; verificação em duas etapas citada na descrição | [15649345](https://ajuda.clint.digital/pt-BR/articles/15649345-como-fazer-login-no-app-da-clint) |
| Barra inferior | Home, Negócios, Atendimentos, Indicadores, Perfil, Copiloto; abas aparecem conforme permissão; Home com saudação, negócios e atendimentos recentes; puxar para atualizar | [15649348](https://ajuda.clint.digital/pt-BR/articles/15649348-conhecendo-o-app-da-clint-navegacao-e-tela-inicial) |
| Negócios | escolher grupo e origem (o app lembra a última); deslizar entre etapas; mover por botão **Mover**; filtros com **Aplicar**; criar com "+" | [15649356](https://ajuda.clint.digital/pt-BR/articles/15649356-negocios-no-app-usando-o-quadro-de-pipelines) |
| Detalhe do negócio | abas Atividades, Contato, Empresa, Negócio, Notas, Arquivos, Histórico; botão "V" para status; criar e concluir atividade; enviar arquivo; atalhos Ligar, E-mail, Clint IA | [15649362](https://ajuda.clint.digital/pt-BR/articles/15649362-detalhes-do-negocio-e-atividades-no-app) |
| Atendimentos | filtros por status; busca; nova conversa; modelo do WhatsApp Oficial; resposta rápida; responder, reagir, editar, copiar; avisos de dispositivo desconectado, conversa arquivada e janela de 24h encerrada | [15649366](https://ajuda.clint.digital/pt-BR/articles/15649366-atendimentos-no-app-respondendo-conversas-pelo-celular) |
| Ligação | status em tempo real, mudo, alto-falante, teclado, script da atividade na tela, registro no histórico | [15649370](https://ajuda.clint.digital/pt-BR/articles/15649370-como-fazer-ligacoes-pelo-app-da-clint) |
| E-mail | assunto, corpo com variáveis, anexos com barra de progresso, rascunho automático | [15649374](https://ajuda.clint.digital/pt-BR/articles/15649374-enviando-e-mail-pelo-app-da-clint) |
| Indicadores | buscar dashboard, tocar fatia ou barra para detalhe, período personalizado, filtros por usuário, grupo e origem | [15649375](https://ajuda.clint.digital/pt-BR/articles/15649375-indicadores-no-app-acompanhe-seus-dashboards) |
| Copiloto | pergunta por texto ou voz dentro do negócio, resposta em fio contínuo | [15649379](https://ajuda.clint.digital/pt-BR/articles/15649379-copiloto-o-assistente-de-ia-no-app-da-clint) |
| Notificações | push por dispositivo ou canal, "Buscar dispositivo", marcar ou desmarcar todos, central com avisos de chat e de negócio | [15649384](https://ajuda.clint.digital/pt-BR/articles/15649384-notificacoes-no-app-push-e-central-de-notificacoes) |

Todos [DOC]. Nenhum artigo do app traz captura das telas nas fontes coletadas [NI].

### 6.2 O que falta ou não é citado

Pela ausência nos artigos do app (pode existir sem documentação) [DOC pela ausência; NV quanto à existência]: notas internas na conversa, agendamento de mensagem (só pelo navegador), colocar em espera, fixar mensagem, ações em massa, grupos de WhatsApp, assinatura, configuração de canais e dispositivos, setores, criação de respostas rápidas, gravações de ligação, saldo de VOIP, criação e edição de dashboards, automações, agentes, comentários e menções do Instagram, filtros de negócio, contato e canal na caixa de conversas, mescla de contatos (seção F.16 de `04-central-de-atendimento.md`).

Padrões de UX do app [INF]: ações por botão em vez de arrastar (mover etapa é **Mover** > etapa); avisos de bloqueio no topo da conversa em vez de falha silenciosa; a configuração continua na web.

Problemas de documentação do app [DOC]: o artigo de entrada diz "cinco áreas" e lista seis; dois artigos foram publicados com notas internas ("falta colocar o link dos ajudas nos botões depois de publicados" e "(falta colocar o link do artigo após publicarmos)"), com botões apontando para a página inicial da ajuda ([15649348](https://ajuda.clint.digital/pt-BR/articles/15649348-conhecendo-o-app-da-clint-navegacao-e-tela-inicial), [15649356](https://ajuda.clint.digital/pt-BR/articles/15649356-negocios-no-app-usando-o-quadro-de-pipelines)).

---

## 7. Facilidade de configuração, clareza e pontos de atrito

### 7.1 Facilidade de configuração

**O que ajuda** [DOC]:

- **Modelos prontos em três lugares**: Central de Modelos (pipeline e cadência), dashboards a partir de modelo, duplicar automação. O usuário parte de algo pronto e ajusta ([10362123](https://ajuda.clint.digital/pt-BR/articles/10362123-como-funciona-a-central-de-modelos-da-clint), [8380801](https://ajuda.clint.digital/pt-BR/articles/8380801-como-adicionar-um-dashboard-de-indicadores-na-clint), [13826669](https://ajuda.clint.digital/pt-BR/articles/13826669-como-duplicar-uma-automacao-ja-existente)).
- **Configuração inicial pela Aura**: o cliente descreve o negócio (texto, site, Instagram, documento, áudio ou vídeo) e a Aura cria origens, etapas, motivos de perda, atividades, campos, tags, indicadores, automações e agentes, em modo guiado (**Aceitar e continuar** ou **Sugerir mudança**) ou automático com barra de progresso ([18514631](https://ajuda.clint.digital/pt-BR/articles/18514631-a-clint-e-um-crm-com-ia-que-monta-o-funil-de-vendas-sozinho-ao-comecar-a-usar)) [DOC; artigo em tom promocional, mas com tabela de passos].
- **Origem nasce utilizável**: sem modelo, já vem com Base e Fechado ([13916097](https://ajuda.clint.digital/pt-BR/articles/13916097-como-criar-uma-nova-origem-de-negocios)).

**O que dificulta**:

- Configurações em quatro camadas (seção 2.4) e caminhos que mudaram de nome [DOC + INF].
- Recursos liberados por suporte ou por conta, sem indicação de critério: módulo de Indicadores "se não estiver disponível", app mobile por organização, grupos de WhatsApp, ligações internacionais, Agenda e Horários de atendimento "para contas com o recurso liberado" ([8380630](https://ajuda.clint.digital/pt-BR/articles/8380630-conheca-o-modulo-de-indicadores), [15649345](https://ajuda.clint.digital/pt-BR/articles/15649345-como-fazer-login-no-app-da-clint), [18317873](https://ajuda.clint.digital/pt-BR/articles/18317873-como-usar-grupos-de-whatsapp-no-atendimento), [17604347](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint)) [DOC].
- Duas ordens de implantação diferentes: o checklist manual começa pelo checkout (perfil infoprodutor); a Aura começa por conectar WhatsApp ([9786604](https://ajuda.clint.digital/pt-BR/articles/9786604-de-os-primeiros-passos-na-clint) contra [18514631](https://ajuda.clint.digital/pt-BR/articles/18514631-a-clint-e-um-crm-com-ia-que-monta-o-funil-de-vendas-sozinho-ao-comecar-a-usar)) [DOC].
- Efeitos colaterais grandes atrás de um clique: excluir etapa num modelo usado por várias origens pode excluir negócios de todas; trocar o modelo de uma origem customizada apaga etapas e atividades; "Desfazer" só volta a última alteração ([10366168](https://ajuda.clint.digital/pt-BR/articles/10366168-como-editar-um-modelo-de-etapas-e-atividades), [10369976](https://ajuda.clint.digital/pt-BR/articles/10369976-como-alterar-o-modelo-de-etapas-e-atividades-de-uma-origem)) [DOC].

### 7.2 Clareza das informações

**Pontos claros** [DEM + DOC]: contadores em todo lugar (etapas, menus, listas, assentos); tempo na etapa e atividades concluídas visíveis no card; avisos explícitos de efeito colateral (troca de moeda sem conversão, perda de conversas do Instagram, etapa excluída com integração); bloqueios com mensagem em vez de falha silenciosa (próximo negócio sem fila, arrastar para etapa inexistente na visão única, limite de indicadores por formato).

**Pontos ambíguos** [DOC]:

- O mesmo ícone de relógio significa "em espera" e "agendamento" no Atendimento (C.15 de `04`).
- "Ganho" é descrito como "finalizaram a compra e efetuaram o pagamento" num artigo e "teve um fechamento" em outro; o sistema não garante pagamento ([9741298](https://ajuda.clint.digital/pt-BR/articles/9741298-como-funciona-um-negocio), [4891402](https://ajuda.clint.digital/pt-BR/articles/4891402-como-alterar-o-status-de-um-negocio)).
- "Cada card deve ter um responsável", mas existem filtros e regras de negócio "sem dono" (C.7 de `05`).
- Agrupamento da visão única depende de nomes de etapa idênticos, acento e espaço incluídos ([10514043](https://ajuda.clint.digital/pt-BR/articles/10514043-como-funciona-a-visao-unica-de-origens)).
- No filtro de atividades da pipeline é preciso escolher primeiro o máximo e depois o mínimo ([6662705](https://ajuda.clint.digital/pt-BR/articles/6662705-como-filtrar-na-pipeline)).

### 7.3 Pontos de atrito documentados

| Atrito | Evidência | Fonte | Classe |
|---|---|---|---|
| Nome do módulo muda | "Atendimento" na barra superior contra "Conversas" no menu lateral | [8307097](https://ajuda.clint.digital/pt-BR/articles/8307097-como-adicionar-respostas-rapidas-no-atendimento), [12062792](https://ajuda.clint.digital/pt-BR/articles/12062792-a-clint-e-um-crm-com-ia-que-atende-instagram-direct-e-whatsapp-no-mesmo-lugar) | DOC |
| Nome da tela de canais muda | "Dispositivo", "Dispositivos", "Canais", "Configuração de canais"; botão "Confirmar" num artigo e "Continuar" em outro no mesmo fluxo | C.2 de `04` | DOC |
| Mesma ação com dois nomes | "Atribuir um atendente" contra "Mudar setor e atendente"; "Encerrar" no pop-up contra "Fechar conversa" no módulo; "ABERTO" contra "Em aberto" | C.2 de `01`; C.16 de `04`; C.6 de `05` | DOC |
| Sinônimos sem glossário | agrupador = grupo de origens; visão única = Visualizações; chart = indicador = gráfico; pipeline = funil = Kanban; dono = responsável; dispositivo = número conectado | C.16 de `05`; C.21 de `07` | DOC |
| Caminhos divergentes para a mesma tela | Configurações gerais com quatro caminhos; usuários em "Configurações > Equipe" ou "Conta > Usuários"; importação com três caminhos; criar negócio com três botões | C.12 de `05`; C.9 e C.10 de `07`; C.9 de `05` | DOC |
| Permissões só visíveis em imagem | criar automação (a captura mostra "Automações: Visualizar o módulo de automações"), conectar dispositivo, criar origem com modelo, metas e projeções, visão única | [13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint), [10371438](https://ajuda.clint.digital/pt-BR/articles/10371438-como-criar-uma-nova-origem-de-negocios-com-modelo-de-etapas-e-atividades-na-clint), [13762374](https://ajuda.clint.digital/pt-BR/articles/13762374-como-acompanhar-metas-e-projecoes-nos-indicadores) | DEM para a de automação; NV para as demais |
| Artigos com notas internas publicadas | "falta colocar o link dos ajudas nos botões depois de publicados"; "(falta colocar o link do artigo após publicarmos)" | [15649348](https://ajuda.clint.digital/pt-BR/articles/15649348-conhecendo-o-app-da-clint-navegacao-e-tela-inicial), [15649356](https://ajuda.clint.digital/pt-BR/articles/15649356-negocios-no-app-usando-o-quadro-de-pipelines) | DOC |
| Links e textos quebrados | botão com "htpps://ddfff.cd"; botão de cobrança de Voz aponta para SMS; recarga automática aponta para a coleção; frase solta no início do artigo de mescla; link antigo para intercom.help | [12499410](https://ajuda.clint.digital/pt-BR/articles/12499410-como-funcionam-as-faixas-e-o-sistema-de-creditos-do-programa-de-parceiros-certificados-da-clint), [12771974](https://ajuda.clint.digital/pt-BR/articles/12771974-como-incluir-envio-de-mensagem-de-voz-em-fluxos-de-automacao), [12884043](https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo), [6634184](https://ajuda.clint.digital/pt-BR/articles/6634184-como-fazer-a-mescla-de-contatos), [4891379](https://ajuda.clint.digital/pt-BR/articles/4891379-como-criar-editar-atividades-dentro-de-um-negocio) | DOC |
| Numeração de passos pulando | 2 para 4; 7 para 10; 3 para 5 | [10371438](https://ajuda.clint.digital/pt-BR/articles/10371438-como-criar-uma-nova-origem-de-negocios-com-modelo-de-etapas-e-atividades-na-clint), [12293892](https://ajuda.clint.digital/pt-BR/articles/12293892-como-fazer-um-agendamento-de-mensagem-de-modelos-do-whatsapp-oficial-pela-versao-mobile), [8047628](https://ajuda.clint.digital/pt-BR/articles/8047628-como-integrar-seu-gmail-com-a-clint) | DOC |
| Artigo copiado de outro | "Filtros em negócios" repete o texto de "Filtros em contatos", inclusive a palavra "contatos" | [12881814](https://ajuda.clint.digital/pt-BR/articles/12881814-filtros-em-negocios) | DOC |
| Lógica invertida no texto | mensagem de voz: "se necessário limitar o horário... selecione Não limitar período" | [12771974](https://ajuda.clint.digital/pt-BR/articles/12771974-como-incluir-envio-de-mensagem-de-voz-em-fluxos-de-automacao) | DOC |
| Contorno em vez de recurso | exportar uma etapa só aplicando tag provisória, filtrando e depois apagando a tag (artigo de 2024) | [8885796](https://ajuda.clint.digital/pt-BR/articles/8885796-como-extrair-somente-uma-etapa-da-minha-pipeline) | DOC, possivelmente desatualizado |
| Datas que não refletem revisão | 36 artigos de CRM com data 16/09/2026 entre 13:28 e 13:29, inclusive textos e capturas de 2023 | C.17 de `05`; C.18 de `04` | INF |
| Nova versão sem imagem | 28 dos 30 artigos atualizados depois de 20/09/2026 não têm capturas | contagem nossa (seção 1.2) | INF |
| Documentação contraditória sobre o app | "cinco áreas" listando seis; Copiloto como aba e como botão "Clint IA" dentro do negócio | [15649348](https://ajuda.clint.digital/pt-BR/articles/15649348-conhecendo-o-app-da-clint-navegacao-e-tela-inicial), [15649379](https://ajuda.clint.digital/pt-BR/articles/15649379-copiloto-o-assistente-de-ia-no-app-da-clint) | DOC |

---

## 8. Referências visuais

As URLs de imagem da central expiram; por isso a referência é o artigo. As 12 capturas abaixo foram abertas nesta etapa. A data vem do nome do arquivo quando ele traz data; senão, registramos o que for possível.

| # | Tela | O que a captura mostra | Artigo de origem | Data do arquivo | Classe |
|---|---|---|---|---|---|
| 1 | Menu principal e lista de automações | barra superior Negócios, Contatos, Atividades, Atendimento (99+), Automações (selecionado), Campanhas, Indicadores, Mais; sobretítulo "LISTAGEM DE AUTOMAÇÕES DA SUA CONTA", título e campo Buscar | [12844101](https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral) | 14/11/2025 | DEM |
| 2 | Linhas da lista de automações | dois fluxos com chave ON (verde) e OFF (cinza) na ponta direita | [12844101](https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral) | 14/11/2025 | DEM |
| 3 | Paleta do editor de automações | coluna de ícones à direita: recolher, bandeira de gatilhos destacada, WhatsApp com selo, SMS | [12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo) | 20/11/2025 | DEM |
| 4 | Pipeline com "Mais filtros" aberto | barra de filtros; "49 oportunidades de Negócio"; colunas Base e Prospecção com contagem e soma em US$; painel com faixas Atividades concluídas e Tempo na etapa, cada uma com Aplicar e "?" | [5764258](https://ajuda.clint.digital/pt-BR/articles/5764258-tour-pela-origem) | 23/01/2025 | DEM |
| 5 | Filtro de data da pipeline | quatro ícones de base de data (o de agendamento destacado), atalhos Hoje a Esse ano, calendário junho e julho de 2026, "Limpar filtros" | [6662705](https://ajuda.clint.digital/pt-BR/articles/6662705-como-filtrar-na-pipeline) | sem data no nome; calendário em 06 e 07/2026; artigo de 15/06/2026 | DEM |
| 6 | Painel do negócio (GIF) | trilha grupo > origem > negócio, atalhos, abas Atividades, Contato, Empresa, Negócio, Histórico, linha de etapas, cadência por dia e script | [9741298](https://ajuda.clint.digital/pt-BR/articles/9741298-como-funciona-um-negocio) | sem data no nome; outra gravação do mesmo artigo é de 15/08/2024 | DEM |
| 7 | Atendimento | ilustração promocional: lista de conversas, painel com Ganho, Perdido, Aberto e seções Negócio, Notas, Histórico | [8341921](https://ajuda.clint.digital/pt-BR/articles/8341921-conheca-o-modulo-de-atendimento-do-seu-crm-favorito) | sem data | PROMO |
| 8 | Permissão de automações | linha "Automações / Visualizar o módulo de automações" com chave ON | [13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint) | 02/03/2026 | DEM |
| 9 | Kanban completo com menu | menu superior com Atividades destacado, "?", Novo +, avatar; coluna ORIGENS com grupo "Mentoria X" e origens; RECENTES; "NEGÓCIOS DA ORIGEM / Abandono de carrinho"; Negócio +; filtros; "24 oportunidades"; ícones de atualizar, exportar, configurar, ajuda; cinco colunas com cards | [11642894](https://ajuda.clint.digital/pt-BR/articles/11642894-como-funciona-o-modulo-de-atividades-da-clint) | 23/06/2025 | DEM |
| 10 | Lista de contatos | sobretítulo, aviso de duplicidade, Novo contato +, filtros Campos, Tags, Motivo de Perda, Mais filtros, Selecionar todos, "3394 contatos", linhas com tags e "Ver N negócios" | [5945703](https://ajuda.clint.digital/pt-BR/articles/5945703-modulo-de-contatos-visao-geral) | sem data visível | DEM |
| 11 | Menu do avatar e Kanban antigo | menu superior sem Atividades e Automações; menu do avatar com Conta (destacado), Ajuda, Sair, "Versão 1.8.30"; card com "0/1" e "11d"; "+ Adicionar negócio" em cada coluna | [9762670](https://ajuda.clint.digital/pt-BR/articles/9762670-permissoes-de-usuarios) | 20/08/2024 | DEM |
| 12 | Submenu de Campanhas | Campanhas aberto com Mensagem de voz, SMS, SMS Flash, WhatsApp (destacado); menu com "Atividades 42" | [11155266](https://ajuda.clint.digital/pt-BR/articles/11155266-como-fazer-uma-campanha-de-whatsapp-oficial) | sem data visível | DEM |

Capturas citadas nas notas e não reabertas aqui: painel "Iniciar automação quando..." com categorias e gatilhos ([12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo), seção 6 de `00-api-site-e-fontes-externas.md`) e filtros da pipeline de 2024 ([6662705](https://ajuda.clint.digital/pt-BR/articles/6662705-como-filtrar-na-pipeline), seção 5 de `00`).

---

## 9. Lições de UX candidatas para o Studio Gestão

O código do Studio Gestão ainda não foi auditado. As linhas abaixo são hipóteses de adaptação, a validar contra o que o sistema já tem e com quem usa (recepção, maquiadoras e cabeleireiras em campo, coordenação de cursos, gestão).

| # | Candidato a adaptação | Por que a Clint sugere isso | Como validar |
|---|---|---|---|
| 1 | Cabeçalho único em toda lista: sobretítulo, título, contador e botão primário | padrão repetido em negócios, contatos e automações (seção 2.5) reduz o esforço de reconhecer a tela | teste de reconhecimento rápido com a recepção em 3 telas |
| 2 | Filtro de data com atalhos e com escolha da base da data | a Clint separa criado, ganho, perdido e agendado; no estúdio, a base relevante pode ser a data do evento da noiva, da prova ou da turma | listar com a gestão as 3 perguntas de data mais frequentes |
| 3 | Card de funil com tempo na etapa e alerta Atenção/Crítico por etapa | visível sem abrir o negócio; limites por etapa (ex.: orçamento enviado) | medir quantos orçamentos ficam parados mais de 72 h hoje |
| 4 | Painel do cliente com linha de etapas e roteiro da próxima ação | o negócio da Clint junta cadência, script e atalhos de contato numa tela | sessão com a consultora de noivas usando um protótipo de papel |
| 5 | Modo "próxima cliente" que percorre a fila filtrada | evita voltar à lista a cada retorno de orçamento | cronometrar uma rodada de follow-up com e sem fila |
| 6 | Estado de conversa e ações de rotina em 1 a 2 toques; confirmação digitada só para o que apaga dados | a Clint separa bem as duas famílias (seção 4 e 5) | revisar as ações destrutivas existentes e o tipo de confirmação de cada uma |
| 7 | Chave ON/OFF na lista de automações e de lembretes | pausar um fluxo de cursos fora de temporada sem abrir o editor | verificar se o Studio guarda contatos em andamento ao pausar (lacuna também na Clint) |
| 8 | Rascunho e publicação com versão para fluxos e funis | a Clint congela a versão no momento de entrada do contato | avaliar fluxos longos (noiva com casamento a 10 meses) |
| 9 | Ao editar um funil-modelo, mostrar o alcance do salvamento (só este funil, todos do modelo, novo modelo) | evita o efeito em cascata documentado em 7.1 | simular mudança de etapa num funil usado por mais de uma linha de serviço |
| 10 | Separar "Minha conta" de "Configurações do estúdio" e publicar um mapa de onde fica cada configuração | a Clint espalha configurações em quatro camadas e muda caminhos entre versões | card sorting com gestão e recepção |
| 11 | Glossário único de nomes de tela e de ação, aplicado ao produto e à ajuda | sinônimos e renomeações são o atrito mais citado (7.3) | inventariar rótulos atuais do Studio e conflitos |
| 12 | Tela de permissões legível: título, descrição de uma linha e chave, com nomes iguais aos dos menus | na Clint várias permissões só aparecem em imagem | testar se a gestora consegue montar o perfil "Maquiadora" sozinha |
| 13 | App de campo com Home de "próximos atendimentos de hoje", ações por botão e avisos de bloqueio no topo | o app da Clint cobre o essencial do vendedor e deixa configuração na web | observar uma profissional no local da noiva por um dia |
| 14 | Recurso liberado por conta deve ser visível ao administrador (o que está ativo, o que falta, como pedir) | na Clint vários recursos dependem do suporte sem critério exposto | listar recursos do Studio que dependem de contratação ou de ativação |
| 15 | Checklist de publicação da ajuda interna: sem notas de rascunho, links testados, passos numerados conferidos, captura da versão atual | os erros listados em 7.3 são todos evitáveis por revisão | aplicar o checklist aos manuais existentes do Studio |
| 16 | Busca global por nome ou telefone da cliente | a nova versão da Clint aposta em Ctrl+K para chegar a contato, negócio ou conversa | medir quantos cliques hoje levam da mensagem recebida à ficha da cliente |

---

### Lacunas que ficam para teste autenticado

Aparência real da nova versão (menu lateral, tela Agentes, Agenda, painel de filtros salvos), lista completa de permissões por nome, ações dos três pontos no app, comportamento de mensagens agendadas e automações ao pausar, paridade entre app e web em notas, espera e agendamento. Nenhuma dessas foi confirmada por documentação ou captura nesta etapa [NV].
