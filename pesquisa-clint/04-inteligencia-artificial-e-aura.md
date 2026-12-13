# 04. Inteligência artificial e Aura

Investigação funcional da Clint CRM, entregável 04. Coleta encerrada em 13/12/2026. Nenhum teste em conta foi feito: tudo aqui vem da central de ajuda (ajuda.clint.digital), do site comercial (useclint.com) e da referência da API (clint-api.readme.io).

Escopo: tudo o que a Clint chama de IA. A Aura (copilota), os agentes que conversam com clientes, os agentes de bastidor, a IA no chat do atendente, a transcrição de reuniões e a IA dentro das automações. Inclui custos, limites e o que falta confirmar.

---

## 1. Como ler este documento

### 1.1 A ressalva mais importante

A Clint tem duas gerações de produto, e os manuais de IA descrevem a geração que já acabou.

- A central informa que a plataforma existiu em duas versões: a anterior (app.clint.digital, menu no topo) e a nova (app.useclint.com, menu lateral). **A partir de 02/11/2026 só a nova versão funciona.** Fonte: https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint (atualizado em 14/10/2026). Classificação: Confirmada por documentação oficial.
- Todos os manuais passo a passo de agentes, base de conhecimento, contratação e transcrição usam o caminho "menu superior > Mais". Esse é o menu da versão anterior. Os passos, nomes de botões e telas desses manuais **podem não existir mais** do jeito descrito. Classificação: Inferência técnica, apoiada na data de corte.
- A tela nova de agentes (com Copilot, abas Configurar, Testar, Sessões e Analisar, ferramentas de CRM, publicação) **só aparece em textos promocionais**: o artigo de diferenças entre versões, uma série de artigos de perguntas e respostas publicados entre 18/11 e 08/12/2026 ("A Clint é um CRM com IA que...") e o site comercial. Nenhum deles traz passo a passo com capturas da tela nova.

Na prática: o **como** está documentado para a versão anterior; o **o quê** da versão nova está só descrito. Toda vez que este documento cita um passo a passo de agente, vale a ressalva de que ele pode estar desatualizado.

### 1.2 Legenda de classificação

Usamos as cinco classificações do projeto. Para separar manual de propaganda, a classificação "Confirmada por documentação oficial" foi dividida em três rótulos curtos, usados nas tabelas:

| Rótulo nas tabelas | Classificação do projeto | Quando usamos |
|---|---|---|
| **DOC-PASSO** | Confirmada por documentação oficial | Manual da central com passo a passo, nomes de menus e botões |
| **DOC-REGRA** | Confirmada por documentação oficial | Regra ou número explícito na central, sem passo a passo (ex.: artigo de diferenças entre versões, tabelas de preço) |
| **DOC-PROMO** | Confirmada por documentação oficial, em artigo de caráter promocional | Artigos de perguntas e respostas de nov/dez 2026. Valem como declaração do fabricante, não como manual |
| **SITE** | Não verificada (promessa comercial) | Páginas de useclint.com. É marketing até a central ou a API confirmarem |
| **INF** | Inferência técnica | Dedução nossa. Nunca é fato sobre a arquitetura interna |
| **NV** | Não verificada | A fonte não diz e não dá para deduzir com segurança |
| **NI** | Não identificada | Não aparece em nenhuma fonte consultada |

Nenhum item deste documento está classificado como "Confirmada por demonstração". Os manuais da versão anterior trazem capturas oficiais (10 no artigo de criação de agente, 15 no de conversação, 16 no de base de conhecimento), mas a classificação se apoia no texto. A ilustração do painel do agente no site é peça de marketing, não captura de conta real. Os vídeos do YouTube não puderam ser transcritos (bloqueio de login).

Outros cuidados de leitura:
- Datas de artigo são de atualização, não de lançamento.
- Nomes de planos mudaram: artigos de 2025 falam em Starter, Growth e Elite; o site atual (24/11/2026) e os artigos de 2026 usam BASIC, PRO e MAX.
- Estatísticas comerciais da Clint (por exemplo "42% das conversas começam fora do horário", "nota A agenda 4,5 vezes mais") são declarações do fabricante sem metodologia publicada. Não usamos nenhuma como regra do sistema.

### 1.3 Fontes citadas

Nas tabelas, citamos as fontes pelo número do artigo (ex.: "12044946") ou pelo caminho da página. A URL completa está aqui.

**Manuais e referências da central (versão anterior ou neutros)**

| Código | Título resumido | URL | Atualizado | Natureza |
|---|---|---|---|---|
| 12043205 | O que são os Agentes de IA | https://ajuda.clint.digital/pt-BR/articles/12043205-o-que-sao-os-agentes-de-ia-da-clint | 23/08/2025 | conceitual |
| 12052502 | Criar, editar ou excluir agente | https://ajuda.clint.digital/pt-BR/articles/12052502-como-criar-editar-ou-excluir-um-agente-de-ia | 22/01/2026 | passo a passo |
| 12052517 | Base de conhecimento | https://ajuda.clint.digital/pt-BR/articles/12052517-como-construir-uma-base-de-conhecimento-para-o-seu-agente-de-ia | 23/08/2025 | passo a passo |
| 12044946 | Conversação por IA no fluxo | https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao | 01/07/2026 | passo a passo |
| 12122677 | Contratar agentes de IA | https://ajuda.clint.digital/pt-BR/articles/12122677-como-contratar-agentes-de-ia-na-clint | 11/09/2025 | passo a passo |
| 12044652 | Contratar o módulo de Automações | https://ajuda.clint.digital/pt-BR/articles/12044652-como-contratar-o-modulo-de-automacoes-na-clint | 11/09/2025 | passo a passo |
| 13455783 | Modelos de IA e temperatura | https://ajuda.clint.digital/pt-BR/articles/13455783-modelos-de-ia-e-temperatura-para-suas-automacoes-na-clint | 26/01/2026 | referência com tabelas |
| 12069761 | Cobrança de interações de IA | https://ajuda.clint.digital/pt-BR/articles/12069761-como-funciona-a-cobranca-de-interacoes-de-ia | 28/01/2026 | passo a passo |
| 12601916 | Insights em automações | https://ajuda.clint.digital/pt-BR/articles/12601916-insights-em-automacoes | 21/05/2026 | passo a passo |
| 11970306 | Ações em automações | https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer | 28/07/2026 | passo a passo |
| 12884043 | Automações com saldo negativo | https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo | 24/04/2026 | regra |
| 12578508 | Carteira Clint: o que é | https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e | 08/07/2026 | regra |
| 17604347 | Diferença entre versão anterior e nova | https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint | 14/10/2026 | referência (lista de recursos) |
| 11101543 | Transcrição de Chamadas + I.A. | https://ajuda.clint.digital/pt-BR/articles/11101543-transcricao-de-chamadas-i-a | 06/06/2025 | passo a passo |
| 11524345 | Contratar a Transcrição | https://ajuda.clint.digital/pt-BR/articles/11524345-como-contratar-a-transcricao-de-chamadas-i-a | 06/06/2025 | passo a passo |
| 11524543 | Habilitar a Transcrição por usuário | https://ajuda.clint.digital/pt-BR/articles/11524543-como-habilitar-a-transcricao-de-chamadas-para-um-usuario | 10/06/2025 | passo a passo |
| 11487866 | Novidades 3/2025 (Transcrição) | https://ajuda.clint.digital/pt-BR/articles/11487866-novidades-3-2025-transcricao-de-chamadas-i-a-e-respostas-rapidas-na-versao-mobile | 06/06/2025 | changelog |
| 15649379 | Copiloto no app | https://ajuda.clint.digital/pt-BR/articles/15649379-copiloto-o-assistente-de-ia-no-app-da-clint | 03/08/2026 | passo a passo curto |
| 7924917 | Novidades junho 2023 | https://ajuda.clint.digital/pt-BR/articles/7924917-novidades-junho-2023 | 07/06/2023 | changelog |
| 8021667 | O que é a Clint | https://ajuda.clint.digital/pt-BR/articles/8021667-o-que-e-a-clint | 28/10/2026 | institucional |

**Artigos promocionais da central (perguntas e respostas, nova versão)**

| Código | Tema | URL | Atualizado |
|---|---|---|---|
| 18493316 | Cobrança em reais | https://ajuda.clint.digital/pt-BR/articles/18493316-a-clint-cobra-em-reais-crm-com-whatsapp-sem-variacao-do-dolar | 18/11/2026 |
| 18514631 | Aura monta o funil no primeiro acesso (traz passos e nomes de botões) | https://ajuda.clint.digital/pt-BR/articles/18514631-a-clint-e-um-crm-com-ia-que-monta-o-funil-de-vendas-sozinho-ao-comecar-a-usar | 19/11/2026 |
| 18548537 | Confirmação de consultas (clínicas) | https://ajuda.clint.digital/pt-BR/articles/18548537-a-clint-e-um-crm-com-ia-que-confirma-consultas-e-automatiza-agendamentos-e-atendimento-da-clinica-pelo-whatsapp | 23/11/2026 |
| 18594697 | Responde e qualifica fora do horário | https://ajuda.clint.digital/pt-BR/articles/18594697-a-clint-e-um-crm-com-ia-que-responde-e-qualifica-leads-no-whatsapp-na-hora-inclusive-fora-do-horario-comercial | 25/11/2026 |
| 18621500 | Follow-up automático | https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp | 26/11/2026 |
| 18630764 | Qualifica antes do time comercial | https://ajuda.clint.digital/pt-BR/articles/18630764-a-clint-e-um-crm-com-ia-que-qualifica-leads-automaticamente-antes-de-passar-para-o-time-comercial | 27/11/2026 |
| 18669172 | Substitui o chatbot (traz 5 passos e nomes de abas) | https://ajuda.clint.digital/pt-BR/articles/18669172-a-clint-e-um-crm-com-ia-que-substitui-o-chatbot-do-whatsapp-por-agente-de-ia | 30/11/2026 |
| 18683498 | Teste grátis | https://ajuda.clint.digital/pt-BR/articles/18683498-a-clint-e-um-crm-com-ia-que-oferece-teste-gratis-sem-pedir-cartao-de-credito | 01/12/2026 |
| 18700333 | Padroniza o atendimento | https://ajuda.clint.digital/pt-BR/articles/18700333-a-clint-e-um-crm-com-ia-que-padroniza-o-atendimento-comercial-sem-contratar-mais-gente | 02/12/2026 |
| 18732111 | Qualificação para times pequenos (tabela de planos) | https://ajuda.clint.digital/pt-BR/articles/18732111-a-clint-serve-como-plataforma-de-qualificacao-de-leads-para-times-comerciais-pequenos | 03/12/2026 |
| 18734487 | Tempo até a reunião (regra de no-show) | https://ajuda.clint.digital/pt-BR/articles/18734487-a-clint-e-um-crm-com-ia-que-reduz-o-tempo-entre-o-primeiro-contato-e-a-reuniao-comercial | 03/12/2026 |
| 12062792 | Instagram Direct e WhatsApp no mesmo lugar | https://ajuda.clint.digital/pt-BR/articles/12062792-a-clint-e-um-crm-com-ia-que-atende-instagram-direct-e-whatsapp-no-mesmo-lugar | 07/12/2026 |
| 18938513 | Recupera carrinho abandonado | https://ajuda.clint.digital/pt-BR/articles/18938513-a-clint-e-um-crm-com-ia-que-recupera-carrinho-abandonado-pelo-whatsapp | 08/12/2026 |

**Site comercial e API**

| Código | URL | Data |
|---|---|---|
| site /planos | https://www.useclint.com/planos | 24/11/2026 |
| site /clint-ia | https://www.useclint.com/clint-ia | 13/11/2026 |
| site /agentes | https://www.useclint.com/agentes-ia-whatsapp-instagram | 24/11/2026 |
| site /conversas | https://www.useclint.com/conversas | coleta 13/12/2026 |
| site /indicadores | https://www.useclint.com/indicadores | coleta 13/12/2026 |
| API nota | https://clint-api.readme.io/reference/post_v2-messages-note | coleta 13/12/2026 |
| API digitando | https://clint-api.readme.io/reference/post_v2-chats-id-typing | coleta 13/12/2026 |

---

## 2. Mapa das camadas de IA da Clint

A Clint não tem "uma IA". Tem pelo menos seis camadas, com graus muito diferentes de documentação.

| Camada | O que faz | Para quem | Melhor fonte | Grau de evidência |
|---|---|---|---|---|
| **Aura (copilota)** | Painel lateral que analisa conversas, contatos e indicadores, monta funis, origens, atividades e automações e executa ações no CRM a pedido. Também conduz a configuração inicial da conta | Gestor e equipe interna | 17604347, 18514631, site /clint-ia | DOC-REGRA e DOC-PROMO; onboarding com nomes de botões |
| **Agentes de atendimento** | Conversam com o lead no WhatsApp Oficial (e, segundo textos de 2026, no Instagram Direct): respondem, coletam dados, qualificam, agendam, passam para humano | Cliente final | 12052502, 12044946 (versão anterior); 18669172 e outros (nova) | DOC-PASSO na versão anterior; DOC-PROMO na nova |
| **Agentes de bastidor** | Tarefas sem conversa direta: nota do lead, enriquecimento por pesquisa na internet, preenchimento do CRM, envio de conversões para Meta e Google, briefing para o vendedor, análise de vendas | Equipe interna | 18630764, 18669172, site /agentes | DOC-PROMO e SITE |
| **IA no chat do atendente** | Aura no Atendimento sugere e reescreve respostas, resume (com opção de nota interna), sugere campos e follow-up após a janela de 24h. No app, o Copiloto dá ideias de abordagem | Atendente e vendedor | 17604347, 18621500, 15649379 | DOC-REGRA; Copiloto do app com passo curto |
| **Transcrição e análise de chamadas** | Extensão do Chrome transcreve reuniões do Google Meet; perguntas à IA sobre a transcrição; app Análise Comercial com relatórios de IA | Vendedor e gestor | 11101543, 11524345, 11524543, 17604347 | DOC-PASSO para Meet; DOC-REGRA para Análise Comercial |
| **IA dentro de automações** | Blocos "Iniciar atendimento" e "Conversação" no construtor; mapeamento de campos; transições por intenção; métricas no Insights | Quem monta fluxos | 12044946, 13455783, 12601916 | DOC-PASSO (versão anterior) |

Duas peças periféricas completam o quadro:
- **IAs externas ligadas à Clint.** O "MCP da Clint" deixa Claude, ChatGPT, Cursor e outras ferramentas compatíveis consultarem e operarem o CRM, inclusive criando rascunho de agente (18514631, DOC-PROMO; site /planos põe o MCP no MAX). A API tem dois pontos pensados para agentes externos: criar nota interna na conversa, com autor configurável (o exemplo da documentação é "AI Assistant"), e mostrar "digitando..." ao contato do WhatsApp Oficial enquanto a integração prepara a resposta, indicador que some em até 25 segundos (API nota, API digitando; Confirmada por documentação oficial).
- **Agente de suporte da própria Clint**, que responde dúvidas de uso dentro da plataforma e encaminha ao suporte humano com contexto (17604347). Não atende clientes da empresa usuária; fica fora do restante da análise.

```mermaid
flowchart TB
    subgraph INTERNO["Equipe da empresa usuária"]
        GES["Gestor ou administrador"]
        ATD["Atendente ou vendedor"]
    end
    LEAD["Lead ou cliente no WhatsApp Oficial<br/>Instagram Direct só em textos de 2026"]
    AURA["Aura, copilota<br/>painel, onboarding, editor de automações, indicadores<br/>DOC-REGRA e DOC-PROMO"]
    AURACHAT["IA no chat do atendente<br/>Aura no Atendimento e Copiloto do app<br/>DOC-REGRA"]
    AUTO["Automações com blocos de IA<br/>Iniciar atendimento e Conversação<br/>DOC-PASSO versão anterior"]
    AG["Agentes de atendimento<br/>DOC-PASSO versão anterior, DOC-PROMO nova"]
    BAST["Agentes de bastidor<br/>nota do lead, enriquecimento, conversões, briefing<br/>DOC-PROMO e SITE"]
    TRANS["Transcrição do Google Meet e Análise Comercial<br/>DOC-PASSO e DOC-REGRA"]
    EXT["IAs externas via MCP e API<br/>Claude, ChatGPT, Cursor"]
    CRM[("CRM<br/>negócios, campos, tags, tarefas, agenda, notas")]
    CART[("Carteira Clint e créditos de IA")]

    GES --> AURA
    ATD --> AURACHAT
    AURA --> AUTO
    AURA --> AG
    AURA --> CRM
    AUTO --> AG
    LEAD <--> AG
    AG --> CRM
    AG -- "passagem com contexto" --> ATD
    BAST --> CRM
    AURACHAT --> CRM
    ATD --> TRANS
    TRANS --> CRM
    EXT --> CRM
    AG -. "consumo" .-> CART
    AURA -. "créditos" .-> CART
```

Uma observação de leitura do mapa: a linha entre "agente de atendimento" e "agente de bastidor" é nossa. O site lista 14 agentes prontos (Atendente, Pré-vendedor, Preenchimento de CRM, Vendedor, Consultor, Lead scoring, Cobrança, Suporte, Análise de vendas, Recepção, Follow-up, Otimização de anúncios, Pós-venda, Pesquisa), sem dizer quais conversam com o cliente e quais trabalham só nos dados (site /agentes, SITE). A divisão é Inferência técnica a partir dos nomes.

---

## 3. Tabela-mestra: comprovado x promessa

Cada linha responde a uma capacidade da missão. "Passo a passo" significa manual com menus e botões; quase sempre da versão anterior (ver 1.1). "Só promessa" junta artigos promocionais da central e o site. "Não aparece" é o que nenhuma fonte cobre.

| # | Capacidade | Documentado passo a passo | Só promessa (central promocional ou site) | Não aparece | Classificação predominante | Fontes |
|---|---|---|---|---|---|---|
| 1 | **Aura** | Configuração inicial em app.useclint.com/onboarding: contar como vende (texto, site, Instagram, até 5 documentos PDF, DOCX, TXT, CSV ou PPTX de até 20 MB, áudio ou vídeo de até 10 min); escolher entre Configurar a Clint primeiro, Agente de WhatsApp, Agente de Instagram ou Criar uma automação; aprovar cada passo com **Aceitar e continuar** ou **Sugerir mudança**; modo automático desligável | Painel que analisa conversas, contatos e indicadores e executa ações "a pedido"; Aura no editor de automações e nos Indicadores; Conexões (Jira, Notion, agenda); "você aprova antes de colocar em ação"; prioriza listas, aponta objeções, cria campanhas; responde "com o número real" | Manual de uso diário da Aura; se o painel pede confirmação antes de cada ação; se respeita o perfil de permissão do usuário; modelos usados | Onboarding: DOC-PROMO com botões nomeados. Resto: DOC-REGRA e SITE | 18514631, 17604347, 18548537, site /clint-ia |
| 2 | **Agentes de atendimento** | Criar agente e colocá-lo num fluxo de automação via blocos de conversação (versão anterior) | SDR de IA 24 horas, atendimento em paralelo sem fila, secretária virtual de clínica, Instagram Direct, 14 agentes prontos | Passo a passo de agente no Instagram; limite de conversas simultâneas | DOC-PASSO (anterior) e DOC-PROMO (nova) | 12043205, 12052502, 12044946, 18594697, 18548537, 12062792, site /agentes |
| 3 | **Criação e configuração** | Nome; instruções em "Diga ao seu agente o que fazer" (até 5.000 caracteres); avatar; bases vinculadas; edição e exclusão. No fluxo: agente, conta Meta, dispositivo, mapeamento, modelo, tempo de resposta, criatividade, histórico (ver seção 4) | Na nova versão, criador com Copilot; a Aura monta papel, tom, regras, roteiro e base a partir de texto ou voz; abas Configurar, Testar, Sessões, Analisar; criação em 3 passos (objetivo, como agir, testar e publicar); rascunho feito no Claude ou ChatGPT e publicado na Clint | Campos exatos da tela nova; estados rascunho e publicado em detalhe; histórico de versões do agente | DOC-PASSO (anterior), DOC-REGRA e DOC-PROMO (nova) | 12052502, 12044946, 17604347, 18700333, 18732111, 18669172, 18514631, site /agentes |
| 4 | **Bases de conhecimento** | Criar base, nomear, **Novo documento** > **Adicionar** > **Arquivos**, baixar, excluir, renomear, vincular ao agente pelo **+**. Máximo de 50 arquivos de 4 MB cada | A Aura monta a base junto com o agente; consultas externas na internet ou em páginas indicadas | Lista de formatos aceitos; importação por URL ou texto colado; sincronização com Google Drive ou site; se o limite de 50 é por base ou por conta; como o conteúdo é consultado | DOC-PASSO (anterior) | 12052517, 12052502, 18700333, site /agentes |
| 5 | **Memória e contexto** | Opção **Histórico de mensagens**: as últimas 30 mensagens entre o contato e o dispositivo entram como contexto | Contexto mantido por modelo, de 5 a mais de 20 interações (orientação da Clint, não limite técnico); "o lead não precisa repetir nada" na passagem; "até 25 turnos" na ilustração do painel | Memória de longo prazo entre conversas diferentes do mesmo contato. Campos do CRM preenchidos pelo agente funcionam como memória estruturada (INF) | DOC-PASSO para as 30 mensagens; DOC-REGRA para a tabela; resto DOC-PROMO e SITE | 12044946, 13455783, 18594697, site /agentes |
| 6 | **Personalização** | Instruções com tópicos recomendados (língua e tom, frases curtas, uso de emojis, condução, contexto do negócio, perfil ideal e perfis a descartar, objetivo, empatia, técnicas de venda); avatar (não muda a foto do WhatsApp); modelo; criatividade; tempo de resposta | Envio de imagem, vídeo e PDF pelo agente | Escala da criatividade; valores do tempo de resposta; tom diferente por canal | DOC-PASSO | 12052502, 12044946, 13455783, site /agentes |
| 7 | **Qualificação** | Mapeamento: para cada campo do CRM, uma "Descrição para o Agente de IA" diz quando e como preencher; perfil ideal descrito nas instruções; ramificação por transição | Nota do lead A, B, C, D por critérios definidos pelo usuário (ex.: BANT), inclusive com pesquisa na internet; nota registrada no negócio; A vai ao vendedor na hora, C recebe follow-up, D recebe resposta cordial | Onde a nota é gravada (campo, tag ou propriedade própria); se a nota dispara automações | DOC-PASSO (mapeamento); DOC-PROMO (nota) | 12044946, 12052502, 18630764, 18732111 |
| 8 | **Identificação de intenções** | **Transição da Conversa**: cadastrar os caminhos possíveis conforme a resposta do lead; transição **Sem resposta** obrigatória com tempo limite | "Entende a mensagem e sabe qual é o próximo passo" | Como a IA decide a transição (classificação, palavras, descrição livre); número máximo de transições | DOC-PASSO | 12044946, 18594697, 18669172 |
| 9 | **Tratamento de objeções** | Nenhum recurso próprio. Só aparece como tópico sugerido nas instruções ("técnicas de venda e atendimento") | Aura aponta objeções; respostas rápidas para objeção comum; IA da transcrição identifica objeções em reuniões do Meet | Biblioteca de objeções para o agente; regra de quando ceder desconto | Agente: NI. Transcrição: DOC-PASSO. Aura: SITE | 12052502, 11101543, 18700333, site /clint-ia |
| 10 | **Transferência para humano** | Pedir ao agente, nas instruções, que encaminhe ao time em certos pontos; usar transições do fluxo. A ação **Mudar setor e atendente** existe no construtor (setor obrigatório, atendente opcional); combiná-la com uma transição é INF | Transfere quando o lead pede uma pessoa, quando a situação exige (ex.: dúvida de saúde) ou quando está qualificado; leva resumo e histórico; dono pela distribuição automática (percentual ou só entre quem está online); humano acompanha em tempo real e pode assumir | Se o agente para quando um humano responde; como devolver a conversa à IA; mensagem de aviso ao cliente; notificação ao atendente | DOC-PASSO (montagem manual) e DOC-PROMO (recurso pronto) | 12052502, 12044946, 11970306, 18594697, 18630764, 18669172, 18548537 |
| 11 | **Autonomia** | Onboarding: modo guiado (aprova cada passo) ou automático (monta em segundo plano, desligável). MCP: assistente externo vê e altera só o que o usuário pode; agente criado por ele fica em rascunho até publicação manual na Clint | Agente "conversa e decide dentro do que você configurou" e usa só ferramentas ativadas na aba Configurar; Aura executa ações "a pedido"; sugestões da Aura no chat são revisadas pelo atendente | Níveis de autonomia configuráveis por ação; aprovação humana antes de o agente agendar ou registrar perda | DOC-PROMO com botões (onboarding, MCP); resto DOC-REGRA e DOC-PROMO | 18514631, 17604347, 18669172, 18700333 |
| 12 | **Limites de atuação** | Fora da janela de atendimento do WhatsApp a IA não escreve livremente, só envia o modelo escolhido; dois fluxos com o mesmo contato no mesmo dispositivo: o primeiro é encerrado; agente em uso não pode ser excluído; saldo zerado na Carteira interrompe fluxos com IA | Teto de gasto diário e mensal: ao atingir, aviso por e-mail e o agente pausa até o período virar; recursos "para contas com o recurso liberado" | Lista de assuntos proibidos; filtro de conteúdo; horário em que o agente pode atuar; limite de mensagens por conversa configurável | DOC-PASSO e DOC-REGRA; teto em DOC-PROMO | 12044946, 12052502, 12884043, 18669172, 17604347 |
| 13 | **Uso de dados comerciais** | Escreve em campos personalizados via mapeamento; lê as últimas 30 mensagens e as bases de conhecimento | Escreve tags, tarefas, perda com motivo da lista da conta, etapa do funil, nota do lead, reunião na agenda; lê Google Agenda dos vendedores escolhidos; Conexões da Aura usadas também pelos agentes; "API nos agentes" no PRO e "MCP na Aura" no MAX; envia conversões para Meta e Google | Quais dados nativos do negócio o agente lê (valor, produtos, histórico de compras); se respeita permissões por origem | DOC-PASSO (campos); resto DOC-PROMO e SITE | 12044946, 12052517, 18669172, 18734487, 17604347, site /planos |
| 14 | **Criação de automações por IA** | Onboarding cria automações iniciais, com aprovação passo a passo. MCP "cria e publica automações" | Aura ao lado do editor monta ou ajusta o fluxo conversando | Passo a passo dentro do editor; se a Aura publica direto ou deixa rascunho | DOC-PROMO com botões (onboarding); DOC-REGRA (editor) | 18514631, 17604347, site /clint-ia |
| 15 | **Análise de conversas** | Transcrição de reuniões do Google Meet pela extensão do Chrome, vínculo ao negócio, botão **Perguntar** com resposta salva. Insights do bloco de IA na automação: contatos que iniciaram, média de interações até a transição, percentual por transição | App Análise Comercial com relatórios de IA sobre conversas; Aura resume atendimento e salva como nota; "análise de call" no PRO; "análise de conversa por IA" no site; preencher o CRM a partir da transcrição "da ligação ou da reunião"; briefing diário | Transcrição de ligação telefônica (só Meet é documentado); conteúdo e periodicidade dos relatórios | DOC-PASSO (Meet, Insights); DOC-REGRA (Análise Comercial); resto DOC-PROMO e SITE | 11101543, 12601916, 17604347, 18594697, 18630764, site /planos, site /conversas |
| 16 | **Recomendações comerciais** | IA da transcrição aponta objeções e oportunidades, a pedido | Aura prioriza listas e sugere follow-up com texto, data e hora; nota do lead indica prioridade; análise das conversas reprovadas no teste sugere mudanças nas instruções | Recomendação de próxima ação no card do negócio | DOC-PASSO (transcrição); resto DOC-PROMO e SITE | 11101543, 18621500, 18594697, 18700333, site /clint-ia |
| 17 | **Monitoramento de desempenho** | Insights da automação (bloco de IA); custo em **Carteira Clint** > **Histórico de uso**, filtro por data, **Exportar.csv** | Observatório com sessões, resumo e análise por agente; painel com volume, custo e histórico; aba Analisar; filtro Agendado em Sessões; registro automático de comparecimento em reunião do Meet criada pelo agente; "nota de saúde" e turnos por sessão (ilustração do site) | Métricas de qualidade (respostas erradas, satisfação); alerta antes de atingir o teto | DOC-PASSO (Insights, custo); DOC-REGRA (observatório); resto DOC-PROMO e SITE | 12601916, 12069761, 17604347, 8021667, 18630764, 18734487, site /agentes |

Leitura rápida da tabela: o que está provado com passo a passo é o **agente como bloco de automação** (versão anterior), a **base de conhecimento por upload**, a **cobrança por modelo**, a **transcrição do Meet** e as **métricas do Insights**. Agendamento, nota do lead, ferramentas de CRM, transferência com resumo, observatório, teste com clientes fictícios e a maior parte da Aura estão descritos, mas não demonstrados.

---

## 4. Configuração de agentes em detalhe

Tudo nesta seção vem dos manuais da versão anterior, salvo indicação. Ver ressalva 1.1: caminhos como "Mais > Agentes" provavelmente não existem mais na nova interface, que tem uma tela **Agentes** própria no menu lateral (17604347).

### 4.1 Pré-requisitos

- Agentes eram recurso exclusivo do Módulo de Automações; era preciso contratar o módulo antes (12043205, 12122677). DOC-PASSO.
- Ao contratar Automações, um agente era liberado; cada agente adicional custava R$ 99,00 por mês (12122677, 11/09/2025). O módulo custava R$ 299,00 por mês e só o Administrador contratava (12044652). DOC-PASSO.
- Em 2026, os textos dizem o contrário: todo plano inclui agente (1 no BASIC, 2 no PRO, 4 no MAX) e não há módulo vendido à parte (18669172, 18732111, 8021667). Ver contradições na seção 5.5.
- Canal: o bloco pede "Conta da Meta" e "Dispositivo de WhatsApp", ou seja, WhatsApp Oficial (12044946). Instagram aparece só em textos de 2026, sem passo a passo.

### 4.2 Cadastro do agente

Caminho documentado: **Mais** > **Agentes** > **Novo agente** (12052502, DOC-PASSO, versão anterior).

| Campo ou ação | Regra | Fonte |
|---|---|---|
| Nome | Editado pelo lápis ao passar o cursor; a Clint recomenda nome que descreva o papel | 12052502 |
| Diga ao seu agente o que fazer | Texto livre, **até 5.000 caracteres**. Tópicos recomendados: língua e tom; comportamento; forma de comunicar (frases curtas, emojis); condução (perguntas abertas, confirmar informações, quando encaminhar para humano); contexto do negócio; perfil ideal e perfis a descartar; objetivo (agendamento, coleta, suporte, nutrição); empatia; técnicas de venda e atendimento | 12052502 |
| Avatar | Upload até 5 MB em jpeg, ou banco de avatares. Serve só para identificar o agente internamente: **não altera a foto que o cliente vê no WhatsApp** | 12052502 |
| Bases de conhecimento | Botão **+** adiciona bases já criadas; um agente pode ter mais de uma | 12052502, 12052517 |
| Editar | Abrir o agente > três pontinhos > **Editar** > **Salvar** | 12052502 |
| Excluir | Três pontinhos > **Excluir**. Exclusão definitiva. **Bloqueada se o agente estiver em qualquer fluxo de automação**; a Clint mostra a lista das automações que o usam | 12052502 |

Papéis citados como exemplo: recepcionista, pré-vendedor, suporte, vendedor (12043205).

### 4.3 Base de conhecimento

Caminho: **Mais** > **Base de Conhecimento** > **+** na coluna esquerda > nome > **Salvar**. Para arquivos: **Novo documento** > **Adicionar** > **Arquivos** > **Salvar**. Renomear ou excluir base e baixar ou excluir arquivo pelos três pontos (12052517, DOC-PASSO).

| Regra | Valor | Classificação |
|---|---|---|
| Quantidade de arquivos | Máximo 50 | DOC-REGRA |
| Tamanho por arquivo | 4 MB | DOC-REGRA |
| Limite por base ou por conta | Não informado | NV |
| Formatos | "Documentos, PDFs e outros arquivos"; lista exata não informada | NV |
| Entrada por URL, texto colado ou sincronização | Não aparece; só upload manual | NI |
| Como o conteúdo é consultado pelo agente | Não informado. Recuperação por similaridade é hipótese comum nesse tipo de produto | INF |

Nota sobre o onboarding da Aura: ele aceita outros limites (até 5 documentos de 20 MB, áudio ou vídeo de 10 min), mas isso é para montar a conta, não para a base do agente (18514631).

### 4.4 Bloco "Iniciar atendimento"

No construtor de automações, o item **Conversação** do menu lateral abre dois blocos: **Iniciar atendimento** e **Conversação**. O segundo só funciona se o primeiro vier antes (12044946, DOC-PASSO).

| Campo | O que define | Regra ou limite |
|---|---|---|
| Agente | Qual agente atende | Precisa existir |
| Conta da Meta que será enviada | Conta do WhatsApp Oficial | WhatsApp Oficial obrigatório |
| Dispositivo de WhatsApp | Número que fala com o lead | Base da regra de conflito (4.6) |
| Mapeamento | Campos do CRM que a IA preenche, cada um com "Descrição para o Agente de IA" | Tamanho máximo da descrição e tipos de campo aceitos não informados (NV) |
| Modelo de IA | Qual modelo responde | Cada modelo mostra seu custo na lista (tabela na seção 5.1) |
| Tempo de Resposta | Quanto o agente espera antes de responder | Valores possíveis não informados (NV) |
| Criatividade do Agente | Nível de criatividade | É a "temperatura" do artigo de modelos (INF); escala não informada (NV) |
| Histórico de mensagens | Liga ou desliga o envio de contexto | **Últimas 30 mensagens** trocadas entre o contato e o dispositivo |

Sobre o mapeamento: os exemplos oficiais mostram descrições que mandam normalizar números ("somos 12", "10 mil", "1,2k", "5 a 7"), registrar se é faixa ou estimativa e fazer no máximo uma pergunta de esclarecimento quando a resposta for vaga. Esse comportamento vem do texto que o usuário escreve, não de uma regra fixa do sistema (INF).

### 4.5 Bloco "Conversação"

Caminho: **Adicionar texto** > **Prompt da conversa** > **Fora da janela** > **Selecionar Modelo** > **Transição da Conversa** > transição **Sem resposta** > **Salvar** (12044946, DOC-PASSO).

| Parte | Regra |
|---|---|
| Prompt da conversa | Objetivo daquele trecho, dados a coletar e como conduzir. **Limite de 5.000 caracteres** |
| Fora da janela | Modelo de mensagem aprovado a enviar quando a janela do WhatsApp está fechada, "já que, nesse caso, a IA não envia mensagens automaticamente" |
| Transição da Conversa | Caminhos que o fluxo segue conforme a resposta do lead. A Clint pede para cadastrar todas as possibilidades. Exemplo oficial: "Você já usa algum CRM?" com Sim, Não e um caminho de apoio para dúvida |
| Sem resposta | **Obrigatória**, com tempo limite em minutos, horas ou dias |
| Depois do bloco | O fluxo continua com ações, atrasos e condições normais da automação |

O termo "janela de 24h" não aparece neste manual; aparece no artigo de diferenças entre versões, ao descrever a Aura no Atendimento (17604347). A ligação entre "Fora da janela" e a regra de 24 horas da Meta é Inferência técnica bem apoiada.

### 4.6 Regras de comportamento documentadas

| Situação | O que acontece | Fonte | Classificação |
|---|---|---|---|
| Janela de atendimento fechada | A IA não escreve livremente; sai só o modelo escolhido em "Fora da janela" | 12044946 | DOC-PASSO |
| Lead não responde | Segue a transição "Sem resposta", que é obrigatória | 12044946 | DOC-PASSO |
| Mesmo contato em dois fluxos com o mesmo dispositivo | O primeiro fluxo iniciado é **encerrado e estacionado**; a conversa segue só pelo último fluxo iniciado | 12044946 | DOC-PASSO |
| Mesmo contato em fluxos com dispositivos diferentes | Não informado | 12044946 | NV |
| Retomar fluxo estacionado | Não informado | 12044946 | NV |
| Excluir agente em uso | Bloqueado, com lista das automações | 12052502 | DOC-PASSO |
| Saldo da Carteira zerado ou negativo | Fluxos com ações pagas, IA incluída, são interrompidos; aviso e e-mail quando o saldo chega a R$ 15,00 | 12884043, 12578508 | DOC-REGRA |
| Teto de gasto do agente atingido | Aviso por e-mail e o agente pausa até o período virar | 18669172, 18700333, 18732111, 18734487 | DOC-PROMO |
| Conversa em andamento quando o agente pausa | Não informado | nenhuma | NI |

### 4.7 O que a nova versão promete na configuração

Só descrição, sem passo a passo (ver 1.1):

- Tela **Agentes** com "criador de agentes com Copilot, playground de testes, sessões, resumo e análise de cada agente" (17604347, DOC-REGRA).
- Abas **Configurar** (ativar ferramentas de CRM), **Testar** (conversa simulada com painel lateral mostrando cada ação), **Sessões** (conversas reais) e **Analisar** (indicadores) (18669172, DOC-PROMO). O site mostra ainda **Resumo** e **Histórico** numa ilustração (site /agentes, SITE).
- Ferramentas citadas: preencher campos, aplicar tags, criar tarefas, registrar perda com motivo da lista da conta, passar para pessoa ou equipe, mover o negócio no funil (18669172, DOC-PROMO). Agenda: consultar Google Agenda dos vendedores escolhidos, oferecer horários, criar reunião com link do Meet, remarcar e cancelar (18734487, 18548537, DOC-PROMO).
- Teste: modo manual ou bateria de testes em que a Aura cria clientes fictícios, com regras de avaliação; a análise das conversas reprovadas sugere mudanças nas instruções (18700333, DOC-PROMO).
- Fluxo em cinco passos: descrever o agente, ativar ferramentas, colocar o agente num fluxo de automação, testar, publicar e acompanhar (18669172, DOC-PROMO).
- Onde se escolhe modelo e temperatura na tela nova: não informado (NV).

---

## 5. Modelos e custos

### 5.1 Modelos citados e preço por interação

Fonte: 13455783 (26/01/2026) e 12069761 (28/01/2026). Classificação: DOC-REGRA. A coluna "contexto mantido" é orientação da Clint sobre quantas interações o modelo acompanha bem, não um limite técnico declarado (INF).

| Modelo | R$ por interação | Contexto mantido (orientação) | Uso indicado pela Clint | Observação |
|---|---|---|---|---|
| GPT-4.1 Mini | 0,05 | Curto, até 5 interações | FAQs, testes A/B | |
| GPT-5 Mini | 0,05 | Moderado, 12 ou mais | Análise assíncrona | Evitar em tempo real (mais lento pelo raciocínio) |
| Claude 4.5 Haiku | 0,13 | Longo, 15 ou mais | SDR e follow-ups | |
| GPT-4.1 | 0,16 | Longo, 15 ou mais | Prospecção e vendas completas | |
| GPT-5 | 0,16 | Longo, 20 ou mais | Tarefas complexas | Evitar em tempo real |
| GPT-5.2 | 0,30 | Longo, 20 ou mais | Tarefas complexas | Evitar em tempo real |
| Claude 4.5 Sonnet | 0,38 | Longo, 20 ou mais | Negociação, contratos, análises jurídicas | O mais caro da lista |

Temperatura: baixa para atendimento, suporte e análises técnicas; média ou alta para vendas, textos e ideias (13455783). Os artigos não nomeiam os fornecedores; que sejam OpenAI e Anthropic é Inferência técnica pelos nomes dos modelos. A Aura e a transcrição não têm modelo nem preço por uso publicados (NI).

### 5.2 Créditos da Aura por plano

Fonte: site /planos (24/11/2026). Classificação: SITE. Preços em reais não aparecem na versão em Markdown da página.

| Plano | Usuários mínimos | Agentes incluídos | Créditos por usuário por mês | Créditos da conta por mês | Outros itens de IA citados |
|---|---|---|---|---|---|
| BASIC | 1 | 1 | 300 | 1.000 | |
| PRO | 3 | 2 | 500 | 2.000 | Análise de call; "API nos agentes" (agente acessa sistemas externos) |
| MAX | 5 | 4 | 1.000 | 4.000 | "MCP da Clint" (IAs do cliente acessam a Clint); "MCP na Aura" (Aura acessa sistemas do cliente) |

Regras dos créditos, segundo o site:
- Créditos pessoais servem para conversar com a Aura; créditos da conta servem para construir, ajustar e testar agentes.
- Quando os pessoais acabam, a Aura consome os da conta.
- Cada agente adicional soma 2.000 créditos à conta.
- Renovam na fatura e não acumulam.

A central confirma a existência de "créditos de IA (Aura e construção de agentes)" comprados por cartão ou Pix (18493316, DOC-PROMO) e diz que o teste grátis de 7 dias vem com créditos inclusos (18683498, DOC-PROMO). O que consome um crédito, e quanto, não está publicado (NI).

### 5.3 Onde o custo é pago: duas moedas

| O que | Como é cobrado | Onde | Fonte | Classificação |
|---|---|---|---|---|
| Conversas dos agentes | Por consumo, em reais | Carteira Clint | 18493316, 12069761 | DOC-REGRA e DOC-PROMO |
| Aura e construção ou teste de agentes | Créditos de IA | Créditos do plano e compra avulsa | site /planos, 18493316 | SITE e DOC-PROMO |
| Transcrição do Meet | Por usuário habilitado, pró-rata; preço não informado | Configurações do plano | 11524345 | DOC-PASSO |
| Agente adicional (2025) | R$ 99,00 por mês | Plano | 12122677 | DOC-PASSO, possivelmente superado |

Acompanhamento do gasto: **Conta** > **Carteira Clint** > **Histórico de uso**, filtro por data > **Salvar**, **Exportar.csv** (12069761, versão anterior). Na descrição de 2026, o caminho é **Configurações** > **Conta** > **Carteira Clint**, aba **Histórico de uso**, com data, tipo, usuário e valor (18493316).

### 5.4 Teto e pausa

- **Teto diário e mensal do agente**: gasto acompanhado em tempo real; ao atingir, aviso por e-mail e o agente pausa até o período virar (18669172, 18700333, 18732111, 18734487, 18938513). Um artigo diz só "avisa e interrompe o consumo" (18594697). DOC-PROMO. Onde se configura: não informado (NV).
- **Saldo zerado**: aviso e e-mail quando o saldo chega a R$ 15,00; com saldo zerado ou negativo, fluxos com Voz, SMS, SMS Flash e IA param na hora; as automações continuam existindo, suspensas, com sinalização no topo, na lista e no bloco que causou a suspensão (12884043, 12578508). DOC-REGRA.
- **Retomada depois do saldo**: um artigo diz que as automações voltam sozinhas quando o saldo fica positivo (12884043); outro, mais recente, diz que automações com modelos de WhatsApp precisam ser publicadas de novo (https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas, 30/09/2026). Para o bloco de IA especificamente, não há regra própria (NV).
- **Alerta antes do teto**: não aparece (NI).

### 5.5 Contradições de custo e plano

| # | Tema | Versão A | Versão B | Situação |
|---|---|---|---|---|
| 1 | Unidade de cobrança da IA | "Cada mensagem enviada pela IA dentro de um fluxo gera uma cobrança"; preço "por interação" (12069761, 13455783, jan/2026) | "Cada conversa conduzida pelo agente é uma sessão", "sessões cobradas por consumo" (18669172, 18700333); "por conversa conduzida" (18493316), nov a dez/2026 | NV qual vale hoje. Diferença grande: por mensagem, uma conversa de 12 respostas com Claude 4.5 Haiku custaria 12 × R$ 0,13 = R$ 1,56 (cálculo ilustrativo nosso); o preço por sessão não foi publicado |
| 2 | Agentes no plano | Automações é módulo à parte (R$ 299,00 por mês) com 1 agente; adicional R$ 99,00 por mês (12044652, 12122677, set/2025) | Todo plano inclui agente: 1 no BASIC, 2 no PRO, 4 no MAX; não há módulo vendido à parte (18669172, 18732111, 8021667, site /planos, 2026) | Provável mudança de política comercial com os planos novos (INF). Os manuais de 2025 não foram retirados |
| 3 | Nomes de plano | Starter, Growth, Elite (artigos antigos e blog) | BASIC, PRO, MAX | Ver seção 1.2 |
| 4 | Quem define o teto | "Que você define com o suporte" (18493316) | "Que você define", "definido pela empresa" (18669172, 18700333) | NV se o cliente altera sozinho |
| 5 | Onde se escolhe o modelo | No bloco Iniciar atendimento da automação (12044946) | Na nova versão, comportamento e ferramentas ficam no agente; modelo não é citado | NV |
| 6 | Custo do teste do agente | Site: créditos da conta servem para "testar agentes" | Central: não fala do custo da aba Testar | Coerente, mas sem número |

---

## 6. Fluxos de qualificação e de transferência para humano

Nos diagramas, cada nó traz o rótulo de evidência: DOC (manual passo a passo), PROMO (artigo promocional ou site), INF (inferência nossa), NV (não verificado).

### 6.1 Qualificação

O caminho documentado é o da versão anterior: uma automação chama o agente por blocos. A nota A a D da nova versão está só descrita.

```mermaid
flowchart TD
    A["Gatilho da automação<br/>ex.: contato envia mensagem<br/>DOC"] --> B["Iniciar atendimento<br/>agente, conta Meta, dispositivo,<br/>modelo, histórico de 30 mensagens<br/>DOC"]
    B --> C["Conversação<br/>prompt de até 5.000 caracteres<br/>DOC"]
    C --> D{"Janela do WhatsApp aberta?<br/>DOC"}
    D -- "não" --> E["Envia só o modelo aprovado<br/>escolhido em Fora da janela<br/>DOC"]
    E -. "lead responde" .-> F
    D -- "sim" --> F["IA conversa e preenche<br/>os campos mapeados<br/>DOC"]
    F --> G{"Transição da Conversa<br/>critério de decisão: NV"}
    G -- "caminho 1" --> H["Ações do fluxo<br/>etapa, tag, tarefa, setor<br/>DOC"]
    G -- "caminho 2" --> I["Outro bloco Conversação<br/>DOC"]
    G -- "Sem resposta no prazo" --> J["Follow-up com modelo<br/>ou encerramento<br/>DOC transição obrigatória"]
    F -. "nova versão" .-> K["Nota A, B, C ou D<br/>por critérios do usuário<br/>PROMO"]
    K -. "A" .-> L["Agenda ou passa<br/>ao vendedor na hora<br/>PROMO"]
    K -. "C" .-> M["Follow-up automático<br/>PROMO"]
    K -. "D" .-> N["Resposta cordial,<br/>sem ocupar vendedor<br/>PROMO"]
```

O que o diagrama não mostra, por falta de fonte: o que acontece depois que o modelo "Fora da janela" é enviado e o lead responde (a seta pontilhada é INF); onde a nota fica gravada (NV); se a nota dispara automações (NV).

### 6.2 Transferência para humano

```mermaid
flowchart TD
    S["Agente conversando com o lead"] --> T{"Motivo da passagem"}
    T -- "instrução no texto do agente" --> P1["Transição do fluxo<br/>DOC versão anterior"]
    P1 --> P2["Ação Mudar setor e atendente<br/>DOC como ação isolada<br/>uso combinado: INF"]
    T -- "lead pede uma pessoa" --> P["Passagem para pessoa ou equipe<br/>PROMO"]
    T -- "situação exige" --> P
    T -- "lead qualificado" --> P
    T -- "sem resposta após 2º lembrete" --> FILA["Fila da recepção<br/>PROMO caso clínica"]
    P --> DIST{"Quem recebe<br/>distribuição: percentual<br/>ou só quem está online<br/>PROMO"}
    DIST --> H["Atendente recebe com<br/>histórico e resumo<br/>PROMO"]
    P2 --> H2["Atendimento aberto para o atendente<br/>DOC"]
    H --> Q{"O agente para de responder<br/>quando o humano assume?<br/>NV"}
    H2 --> Q
    Q --> R["Devolução para a IA<br/>NI"]
```

Pontos firmes: a ação **Mudar setor e atendente** existe no construtor; com atendente definido, o atendimento é aberto para ele; sem atendente, só muda o setor (11970306). O manual de agentes recomenda descrever nas instruções "quando encaminhar para humano" (12052502). Os textos de 2026 dizem que as conversas do agente aparecem em tempo real e que uma pessoa pode assumir (18630764, 8021667).

Pontos abertos: se o agente silencia sozinho quando um humano escreve; como devolver a conversa; que mensagem o cliente recebe na passagem; se o atendente é notificado. A central de atendimento também não documenta isso (lacuna repetida nas notas de atendimento).

---

## 7. Riscos e limites para o contexto de beleza

Esta seção é análise. Cruza o que a Clint documenta (ou deixa de documentar) com situações típicas de uma operação de beleza com noivas, madrinhas, atendimentos sociais, cursos e mentorias. Não afirma nada sobre o Studio Gestão, cujo código ainda não foi auditado. Cada linha termina numa pergunta de projeto, candidata a adaptação.

| Risco | Onde a Clint deixa espaço | Observação de análise | Pergunta de projeto |
|---|---|---|---|
| **Preço de pacote de noiva desatualizado** | Base de conhecimento só por upload manual de arquivos, sem sincronização documentada (12052517); agente responde a partir dessas bases e das instruções | Se a tabela de pacotes muda por temporada e o arquivo antigo fica na base, o agente repete preço velho com segurança. Pacotes com variáveis (número de madrinhas, deslocamento, horário de saída) pioram o problema | Preço deve vir de fonte estruturada e única, com data de validade? O agente pode citar preço ou só faixa, passando o valor final para humano? |
| **Agendamento com a profissional errada** | Agendamento pelo agente é só descrito; consulta "vendedores escolhidos" no Google Agenda (18734487); duração, antecedência, intervalos e reunião presencial sem Meet não são documentados | Em beleza, o agendamento depende de habilidade da profissional, duração do serviço, deslocamento até o local do evento e bloqueio de agenda para o dia inteiro do casamento. Regra genérica de "horário livre" não cobre isso | Quem pode ser agendada para cada serviço? Como bloquear tempo de deslocamento? O agente confirma ou só pré-reserva para aprovação humana? |
| **Falta não registrada** | Registro automático de comparecimento só vale para sala do Meet criada pelo agente (18734487) | Atendimentos presenciais ficam fora dessa regra. A marcação manual de falta existe desde 2023 (7924917) | Falta e comparecimento serão marcados por quem, e em que momento? |
| **Dados sensíveis de clientes** | Enriquecimento "com pesquisa na internet" sem fontes nem regras (18594697, 18630764); modelos externos inferidos pelos nomes; retenção de transcrições e conversas não documentada; nenhuma menção a LGPD nos artigos de IA | Alergias, reações de pele, gestação e condições de saúde são dados sensíveis. Fotos de rosto também. Enviar isso a um modelo externo, ou pesquisar a cliente na internet, pede base legal e consentimento claros | Que campos nunca vão para o modelo? Há registro de consentimento? Por quanto tempo conversas e transcrições ficam guardadas? |
| **Cliente sumida e janela fechada** | Fora da janela a IA só envia modelo aprovado (12044946) | Noivas costumam responder dias depois. Sem modelos aprovados para retomada, o agente fica mudo | Quais modelos de retomada são necessários e quem aprova o texto? |
| **Noiva que também quer curso** | Dois fluxos com o mesmo contato e dispositivo: o primeiro é encerrado, vale o último (12044946) | "O último vence" pode cortar uma negociação de pacote de noiva porque a pessoa clicou num anúncio de curso | Prioridade entre fluxos deve ser explícita? Um mesmo contato pode ter duas conversas comerciais ativas? |
| **IA e humano respondendo ao mesmo tempo** | Pausa do agente quando um humano assume não é documentada (seção 6.2) | Mensagens duplicadas ou contraditórias na mesma conversa com a cliente | Como o sistema marca que a conversa está com uma pessoa? Como a IA volta? |
| **Agente pausado no pico da temporada** | Teto diário e mensal pausa o agente até o período virar (DOC-PROMO); saldo zerado interrompe fluxos com IA (12884043) | Na alta temporada de casamentos, o volume sobe; um teto pensado para mês comum pode desligar o atendimento justamente quando mais chega lead | Há alerta antes do teto? O que a cliente recebe quando o agente está pausado? |
| **Detalhes combinados há meses** | Contexto documentado: últimas 30 mensagens (12044946); sem memória de longo prazo documentada | Negociação de noiva pode durar meses; o que não estiver gravado em campo some do contexto | Quais dados do evento precisam virar campo estruturado (data, local, horário de saída, número de pessoas, referências)? |
| **Promessas que só humano pode fazer** | Nenhum limite de conteúdo documentado; tratamento de objeções só via texto livre nas instruções (12052502) | Desconto, exceção na política de sinal, garantia de resultado de maquiagem ou de durabilidade não devem sair da IA | Quais temas são proibidos para o agente e disparam passagem imediata? |
| **Áudio e foto da cliente** | Interpretação de áudio ou imagem recebida pelo agente não aparece (NI); o site só fala em o agente **enviar** imagem, vídeo e PDF | Noivas mandam áudios e fotos de referência com frequência | O agente transcreve áudio? Lê imagem? Se não, passa para humano? |
| **Grupos e números aproximados** | Mapeamento normaliza quantidades se a descrição mandar (12044946) | "Eu e mais umas 4 ou 5" precisa virar número confiável para orçar madrinhas | Faixas devem ser aceitas ou o agente sempre confirma o número exato? |
| **Custo imprevisível** | Unidade de cobrança ambígua (mensagem ou sessão), seção 5.5 | Conversa longa de orçamento de noiva pode custar muito mais que uma dúvida de curso, se a cobrança for por mensagem | O custo por lead atendido pela IA será medido? Comparado com o ticket de cada serviço? |

---

## 8. Linha do tempo resumida dos lançamentos de IA

Baseada na seção G das notas de IA e nas datas dos artigos. Atenção: são datas de atualização, não de lançamento. Os changelogs de 2023 a 2024 não trazem nada de IA; os itens de 2023 listados abaixo são precursores usados pelas camadas de IA.

| Data | Marco | Fonte | Classificação |
|---|---|---|---|
| Fev/2023 | Distribuição de dono com percentual por usuário (que, segundo 18630764, define quem recebe a passagem do agente) | https://ajuda.clint.digital/pt-BR/articles/7004080-novidades-fevereiro-2023 | DOC-REGRA |
| Jun/2023 | Marcação manual de no-show na atividade de agendamento | 7924917 | DOC-REGRA |
| 3/2025 (artigo de 06/06/2025) | **Transcrição de Chamadas + I.A.** no Google Meet, primeira funcionalidade de IA com artigo de Novidades | 11487866, 11101543 | DOC-PASSO |
| Jun/2025 | Manuais de contratação e habilitação da Transcrição por usuário | 11524345, 11524543 | DOC-PASSO |
| Ago/2025 | Manuais de Agentes de IA e Base de Conhecimento (versão anterior) | 12043205, 12052517 | DOC-PASSO |
| Set/2025 | Contratação de agentes adicionais (R$ 99,00 por mês) e do módulo de Automações | 12122677, 12044652 | DOC-PASSO |
| Jan/2026 | Tabela de modelos (GPT-4.1, GPT-5, GPT-5.2, Claude 4.5) e cobrança por interação | 13455783, 12069761 | DOC-REGRA |
| Mai/2026 | Insights das automações com métricas do bloco de IA | 12601916 | DOC-PASSO |
| Jul/2026 | Atualização do manual de conversação por IA no fluxo | 12044946 | DOC-PASSO |
| Ago/2026 | Copiloto no app mobile | 15649379 | DOC-PASSO curto |
| Ago/2025 a set/2026 | Nenhum artigo de Novidades na coleção; agentes, modelos e nova versão ficaram sem changelog próprio | notas de IA, seção G | Lacuna de fonte |
| Out/2026 | Nova versão: Aura copilota, Aura no Atendimento, agentes com observatório, onboarding pela Aura, Aura no editor de automações e nos Indicadores, Conexões da Aura, app Análise Comercial, Central de Ajuda com agente de IA | 17604347 | DOC-REGRA |
| 02/11/2026 | Fim da versão anterior | 17604347 | DOC-REGRA |
| 13/11/2026 | Página da Aura no site | site /clint-ia | SITE |
| 18/11 a 08/12/2026 | Série de artigos promocionais sobre agentes, Aura, MCP, teto de gasto, nota do lead, agendamento, carrinho abandonado | 18493316 a 18938513 | DOC-PROMO |
| 24/11/2026 | Planos BASIC, PRO, MAX com créditos da Aura; página de agentes com 14 agentes prontos | site /planos, site /agentes | SITE |

---

## 9. Lacunas de IA para testar em conta de demonstração

Lista para a próxima etapa, com o teste que resolveria cada ponto. Todas exigem conta autenticada na versão nova.

**Tela e configuração do agente**
1. Abrir a tela **Agentes** e registrar campos, abas e limites reais. Conferir se o limite de 5.000 caracteres ainda vale e se há campos separados para papel, tom, regras e roteiro.
2. Verificar onde se escolhe modelo e temperatura e se a tabela de preços por modelo continua a mesma.
3. Criar um agente pela Aura e outro manualmente; comparar o que cada um gera. Ver se existe rascunho, publicação e histórico de versões.
4. Listar todas as ferramentas da aba Configurar e testar cada uma (campo, tag, tarefa, perda, etapa, passagem, agenda).

**Base de conhecimento e contexto**
5. Subir PDF, DOCX, planilha, imagem e texto; anotar o que é aceito. Testar URL e texto colado.
6. Subir 51 arquivos em uma base e em duas bases para descobrir se o limite é por base ou por conta.
7. Trocar um arquivo de preços e medir quanto tempo o agente leva para usar o novo valor.
8. Fazer uma conversa com mais de 30 mensagens e verificar se o agente esquece dados do início. Abrir uma segunda conversa dias depois e ver o que ele lembra.

**Intenção, qualificação e passagem**
9. Montar uma transição com caminhos parecidos e mensagens ambíguas; observar como o agente escolhe.
10. Configurar a nota do lead e ver onde ela fica gravada e se dispara automação.
11. Pedir "quero falar com uma pessoa" e anotar: quem recebe, que mensagem o cliente vê, se o atendente é notificado.
12. Responder como humano no meio da conversa do agente e ver se ele para. Procurar um botão de devolver à IA.
13. Colocar o mesmo contato em dois fluxos com o mesmo dispositivo e confirmar qual sobrevive e se o estacionado pode ser retomado.

**Canais e mídia**
14. Mandar áudio e foto ao agente no WhatsApp e no Instagram; ver se ele entende ou passa para humano.
15. Deixar a janela de 24 horas fechar e conferir o envio do modelo "Fora da janela".

**Agenda**
16. Ligar o agendamento, pedir horário e registrar duração padrão, antecedência, escolha de profissional, fuso e comportamento com Outlook e com reunião presencial.
17. Remarcar e cancelar pela conversa; conferir o evento no Google Agenda.

**Custos e limites**
18. Rodar uma conversa de 10 respostas e ler o **Histórico de uso**: uma linha por mensagem ou por sessão? Qual valor?
19. Verificar se a aba Testar consome créditos e quantos.
20. Procurar onde se define o teto diário e mensal; atingir o teto com valor baixo e ver o que o lead recebe e o que acontece com conversas abertas.
21. Zerar o saldo da Carteira e ver se o fluxo com IA para e como volta.
22. Conversar com a Aura e medir o consumo de créditos por pergunta e por ação.

**Aura**
23. Pedir à Aura para criar uma etapa, uma automação e um gráfico; ver se ela pede confirmação, se cria rascunho ou publica direto.
24. Logar com um usuário sem perfil de administrador e testar se a Aura respeita as permissões.
25. Usar a Aura no Atendimento: sugerir resposta, reescrever, resumir e salvar como nota, sugerir campos.

**Análise e transcrição**
26. Abrir o app Análise Comercial e registrar o conteúdo e a periodicidade dos relatórios.
27. Confirmar se existe transcrição de ligação telefônica (VoIP) ou só do Google Meet; anotar preço por usuário, duração máxima e idiomas.

**Dados e privacidade**
28. Procurar configurações de retenção de conversas e transcrições, exclusão de dados do contato e registro de consentimento.
29. Testar o enriquecimento "com pesquisa na internet": que campos muda, com que fonte e se pode ser desligado.
30. Verificar o envio de conversões para Meta e Google: nomes dos eventos, momento do disparo e como desligar.
