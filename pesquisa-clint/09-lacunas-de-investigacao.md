# 09. Lacunas de investigação

Este documento reúne tudo o que a investigação pública não conseguiu responder, as contradições entre fontes oficiais e as informações que podem ter mudado desde a publicação. Ele existe para uma coisa simples, evitar que uma suposição entre no Studio Gestão como se fosse fato.

Os links curtos do tipo `https://ajuda.clint.digital/pt-BR/articles/12884043` funcionam e redirecionam para o artigo completo (conferido em 13/12/2026). As listas completas, item a item, estão nas seções C (contradições) e D (lacunas) de cada nota em [`anexos/notas-por-modulo/`](anexos/notas-por-modulo/). Aqui ficam as que mais pesam e a forma de fechar cada uma.

Cada lacuna tem um código (L01, L02...) que o [plano de testes](10-plano-de-testes.md) usa para dizer qual teste a responde.

## 1. Fontes que ficaram de fora

Pensa comigo: se uma fonte não foi lida, nada do que ela diz pode aparecer como evidência neste trabalho. Estas foram as que não deu para usar, e o motivo de cada uma.

| Fonte | O que aconteceu | Consequência |
|---|---|---|
| Blog oficial, www.clint.digital/blog | Respondeu HTTP 503 em todas as tentativas de 13/12/2026 | Trechos que aparecem em buscas citam planos antigos (Starter, Growth, Elite) e preços divergentes; nada do blog foi usado como evidência |
| Vídeos do canal oficial no YouTube | O YouTube exigiu login ou verificação para servir páginas e legendas a acesso automatizado; a restrição não foi contornada | Só os títulos foram obtidos, pelo oEmbed público. Nenhuma demonstração em vídeo foi assistida, por isso a classificação "Confirmada por demonstração" aparece só para capturas de tela oficiais da central de ajuda |
| Comunidade (community.useclint.com) e área de conteúdo (live.clint.digital) | Exigem login | Não acessadas |
| Quadro público de sugestões (feedback.clint.digital) | A página diz "This project is deactivated" | Sem acesso a pedidos de clientes e ao que está planejado |
| Avaliações independentes (Trustpilot, G2, Capterra, B2B Stack) | Amostras mínimas ou inexistentes, segundo a busca | Não há base independente para falar de limitações percebidas por clientes |
| Telas da conta (aplicação web e app) | Exigem conta; nenhum teste foi feito nesta etapa | Tudo que só aparece dentro da conta está nas lacunas abaixo |

Também vale registrar dois cuidados com as fontes que foram lidas. A Clint lançou uma versão nova da plataforma e a versão anterior deixou de funcionar em 02/11/2026 (https://ajuda.clint.digital/pt-BR/articles/17604347), então vários manuais descrevem telas que podem não existir mais. E cerca de 40% dos artigos aparecem como atualizados em 16/09/2026 entre 13h28 e 13h29, inclusive textos com capturas de 2023, o que indica republicação em lote sem revisão. A data de atualização de um artigo, sozinha, não prova que ele está atual.

## 2. Lacunas que a API ajudou a fechar

A referência da API (https://clint-api.readme.io/llms.txt) respondeu algumas perguntas que a central de ajuda deixava abertas. Ela descreve o comportamento do servidor, então vale como documentação oficial, com a ressalva de que a tela pode ter regras a mais.

| Pergunta que estava aberta | O que a API mostra | Classificação |
|---|---|---|
| O que acontece com a mensagem agendada se o contato responder antes, se a janela fechar ou se o modelo for excluído | Ela fica `NOT_SENT` com o motivo `CONTACT_REPLIED`, `WINDOW_CLOSED` ou `TEMPLATE_UNAVAILABLE`; o recurso tem origem `API` ou `APP`, o que indica que a regra vale também para o que é agendado na tela (https://clint-api.readme.io/reference/post_v2-messages-scheduled) | Os valores do motivo são documentação oficial; a referência não explica cada um, então o significado vem do nome (inferência técnica), assim como a extensão para a tela |
| Um contato pode ter vários negócios abertos? | Pode. A regra de unicidade aparece num caso só: ao mover um negócio para outra origem, a API recusa se ali já houver negócio com a mesma "identidade de contato" (hash de e-mail ou telefone), e um negócio removido continua ocupando a vaga (409 `deal_already_in_origin`, https://clint-api.readme.io/reference/post_v1-deals-id). Os webhooks em modo atualizar deduplicam dentro da origem, mas o modo Criar sempre cria, então "um negócio por contato em cada origem" não é regra geral confirmada | Confirmada por documentação oficial para a movimentação pela API; a abrangência na tela e nos demais caminhos é lacuna (L50) |
| Quais estados de entrega a mensagem tem | `QUEUED`, `SENT`, `DELIVERED`, `READ` | Confirmada por documentação oficial |
| Quais estados de conversa existem | `OPEN`, `CLOSED`, `WAITING`, `SNOOZED`, `REOPENED`; atribuir atendente força `OPEN` | Confirmada por documentação oficial |
| Existem menções em notas internas? | A API diz que menções feitas por ela não geram notificação, o que sugere que na tela elas notificam | Inferência técnica |
| Telefone pode ser trocado depois que há conversa? | Fica congelado; a troca forçada cria um contato cópia com o número antigo e a conversa | Confirmada por documentação oficial |
| Webhooks de saída têm assinatura? | Os de SMS e voz sim, e o evento `received` do WhatsApp também, com HMAC-SHA256 sobre timestamp e corpo; os eventos de status do WhatsApp (`sent`, `delivered`, `read`, `error`) não são assinados, segundo a própria referência (https://clint-api.readme.io/reference/put_v2-webhooks-whatsapp) | Confirmada por documentação oficial; os webhooks de CRM das automações continuam sem resposta (L04, L55) |

## 3. Contradições entre fontes oficiais

Foram registradas 141 contradições ou desatualizações nas oito notas. A tabela abaixo traz as que mudam uma decisão de produto. Em cada linha, "leitura provável" é inferência técnica e precisa do teste indicado para virar fato.

| Tema | Uma fonte diz | Outra fonte diz | Leitura provável | Fecha com |
|---|---|---|---|---|
| Nome e escopo dos planos | Só o plano Elite tem API (https://ajuda.clint.digital/pt-BR/articles/11200658, 01/07/2026) | Site lista BASIC, PRO e MAX, com API e webhooks já no BASIC (https://www.useclint.com/planos, 24/11/2026) | Planos foram renomeados e reempacotados; o artigo ficou para trás | Conta de teste, tela de plano |
| Abrangência da API | Artigo de ajuda: 8 grupos, sem atividades | Referência: 21 grupos, 90 operações, atividades atrás da flag `ACTIVITIES_API` | A referência é a fonte atual | Leitura da referência (feito) |
| Automações como add-on | R$ 299,00/mês com 1 agente (https://ajuda.clint.digital/pt-BR/articles/12044652, 2025) | Automações e agentes incluídos no plano (https://ajuda.clint.digital/pt-BR/articles/18621500, 2026-11) | Mudança comercial na nova versão | Tela de plano |
| Agentes por plano | R$ 99,00/mês por agente adicional (https://ajuda.clint.digital/pt-BR/articles/12122677, 2025) | 1, 2 ou 4 agentes incluídos conforme o plano (site, 2026) | Idem | Tela de plano |
| Unidade de cobrança da IA | Cada mensagem enviada pela IA gera cobrança (https://ajuda.clint.digital/pt-BR/articles/12069761) | Cada conversa ou sessão (https://ajuda.clint.digital/pt-BR/articles/18669172) | Versões diferentes do modelo de cobrança | L25 |
| Reativação depois de saldo zerado | Automações voltam sozinhas (https://ajuda.clint.digital/pt-BR/articles/12884043) | Artigo mais novo descreve outro comportamento (https://ajuda.clint.digital/pt-BR/articles/17234890) | Comportamento mudou; o mais novo deve valer | L10 |
| Limiar da pausa por saldo | "R$ 0,00 ou menos", "negativo", "chega a zero" em três artigos | | Mesma regra com redações diferentes | L10 |
| Suspensão quando o atendente responde | Não existe suspensão automática (https://ajuda.clint.digital/pt-BR/articles/11672609, 2025-06) | Suspensão de 30 minutos ao responder pelo chat (https://ajuda.clint.digital/pt-BR/articles/12070107) | Recurso novo, artigo antigo não revisado | T-AUT-09 |
| Ação "Criar negócio" | Cria sempre um novo, não atualiza (https://ajuda.clint.digital/pt-BR/articles/11672609) | Se já existir negócio vinculado, atualiza (https://ajuda.clint.digital/pt-BR/articles/11970306, 2026-07) | Comportamento mudou | T-AUT-06 |
| Tag pertence a quem | Negócio que contém a tag | Contato que possui a tag | Tag no contato, visível pelo negócio | T-CRM-05 |
| Gatilhos disponíveis | Só WhatsApp e Negócios (https://ajuda.clint.digital/pt-BR/articles/11146305) | Capturas de 02/03/2026 mostram também Contatos, e artigos mais novos citam data, contato criado e lista | A lista cresceu; nenhum artigo tem a lista completa | L01 |
| Quem cobra o WhatsApp Oficial | A Clint ainda não cobra (https://ajuda.clint.digital/pt-BR/articles/13122286, 2025-12) | Cobrança por mensagem entregue na Carteira Clint, via linha de crédito da Clint (https://ajuda.clint.digital/pt-BR/articles/13942104) | Migração em curso para a linha de crédito | L36 |
| Onde se criam modelos de mensagem | Na Meta (2025) | Na própria Clint (https://ajuda.clint.digital/pt-BR/articles/15503467, 2026-07) | Recurso novo | T-WOC-03 |
| Canal QR Code | "Os dois canais rodam pela API oficial" (https://ajuda.clint.digital/pt-BR/articles/12062792) | Documentação ativa do WhatsApp por QR Code, inclusive grupos, em 2026-11 | Os dois convivem | T-ATD-01 |
| Teste gratuito | 7 dias | 14 dias para indicados de parceiro, 30 para alunos de embaixador | Regras por canal de entrada | Não testar; registrar |
| 2FA | Nenhum artigo de conta cita 2FA para a web | O app mobile cita 2FA no login (nota 04, F.16) | Pode existir só no app ou em parte do login | L64 |
| Permissões | Lista binária administrador x comum (2024) | Blocos e grupos personalizados (convite atual usa "Grupo de permissões") | Lista binária desatualizada | L63 |
| Assento desativado | Continua ocupando assento | O assento pode ser usado por outra pessoa (mesmo artigo, https://ajuda.clint.digital/pt-BR/articles/13337037) | Ambíguo | T-EQP-04 |
| Status em integração entre origens | Sempre chega como Aberto (https://ajuda.clint.digital/pt-BR/articles/6495685) | Mostra mudança para Ganho por webhook Clint para Clint (https://ajuda.clint.digital/pt-BR/articles/7884105) | O status vem da configuração do recebimento | T-INT-03 |
| Lojas na recuperação de carrinho | Artigo promocional cita Shopify, Nuvemshop, Tray, VTEX, Loja Integrada, Bling | Nenhum artigo de integração para essas lojas | Promessa comercial ou integração nova sem manual | L62 |
| Integrações com ERPs | Site lista TOTVS, SAP Business One, Senior, Sankhya, Omie, Bling, Conta Azul | Nenhum artigo de ajuda | Projeto sob demanda | L62 |

Outras contradições menores, como nomes de menus que mudaram (Atendimento x Conversas, Conta x Configurações), passos numerados com saltos, trechos em espanhol no artigo da XGrow, notas internas publicadas por engano nos artigos do app e links para slugs antigos, estão listadas nas notas e não mudam decisões.

## 4. Lacunas que só uma conta resolve

A prioridade abaixo é para o Studio Gestão, não para a Clint. Alta quer dizer que a resposta muda o desenho de uma funcionalidade candidata. Média, que muda um detalhe. Baixa, que é curiosidade útil.

### Motor de automações

| Código | Pergunta | Prioridade | Fonte de partida |
|---|---|---|---|
| L01 | Qual é a lista completa e atual de gatilhos (WhatsApp, Instagram, Negócios, Contatos, Atividades, Campanha, data, lista) e quais ficam desabilitados por plano ou canal | Alta | https://ajuda.clint.digital/pt-BR/articles/12893406 |
| L02 | Como funcionam o Randomizador e o "Iniciar outra automação" (percentuais, passagem de contexto) | Média | https://ajuda.clint.digital/pt-BR/articles/13892138 |
| L03 | Existem ações de criar atividade, enviar e-mail, notificar usuário interno, remover tag e trocar dono do negócio | Alta | https://ajuda.clint.digital/pt-BR/articles/11970306 |
| L04 | Webhook disparado pela automação: formato, cabeçalhos, autenticação, tempo limite, novas tentativas, registro de falha | Alta | https://ajuda.clint.digital/pt-BR/articles/11970306 |
| L05 | Reentrada: um contato pode estar duas vezes no mesmo fluxo; o gatilho dispara de novo se o evento se repetir enquanto ele espera num atraso | Alta | Sem artigo |
| L06 | A regra "o último fluxo prevalece" vale só para IA no mesmo número ou para qualquer envio | Alta | https://ajuda.clint.digital/pt-BR/articles/12044946 |
| L07 | Onde está o histórico de execução por contato e por fluxo | Alta | https://ajuda.clint.digital/pt-BR/articles/15263583 |
| L08 | Dá para comparar ou restaurar versões publicadas | Média | https://ajuda.clint.digital/pt-BR/articles/13892138 |
| L09 | Ao desligar uma automação, o que acontece com quem está esperando num atraso | Alta | https://ajuda.clint.digital/pt-BR/articles/12844101 |
| L10 | Na pausa por saldo, quem estava no meio do fluxo retoma ou se perde; a reativação é automática | Alta | https://ajuda.clint.digital/pt-BR/articles/17234890 |
| L11 | Prazo de expiração do bloco Salvar dados e como ele captura respostas | Média | https://ajuda.clint.digital/pt-BR/articles/16107937 |
| L12 | Operadores completos do gatilho de campo e das condições de negócio | Média | https://ajuda.clint.digital/pt-BR/articles/14978921 |
| L13 | Entre grupos de condições a lógica é E ou OU | Alta | https://ajuda.clint.digital/pt-BR/articles/15182869 |
| L14 | O gatilho por data agenda registros que já tinham a data preenchida antes da publicação; o que faz com datas passadas | Alta | https://ajuda.clint.digital/pt-BR/articles/15436623 |
| L15 | Mensagem de voz fora do período de envio espera ou é descartada | Baixa | https://ajuda.clint.digital/pt-BR/articles/12771974 |
| L16 | Limites de fluxos por conta, blocos por fluxo e execuções por minuto | Média | Sem artigo |
| L17 | O relógio de "tempo na etapa" reinicia quando o negócio sai e volta | Média | Sem artigo |
| L18 | Mover etapa dentro de uma automação dispara outro fluxo com gatilho de etapa; há proteção contra laço | Alta | Sem artigo |
| L19 | Existe modo de teste ou simulação de fluxo | Alta | Nenhuma menção encontrada |

### Inteligência artificial e Aura

| Código | Pergunta | Prioridade | Fonte de partida |
|---|---|---|---|
| L20 | Campos da aba Configurar do agente na versão nova, lista de ferramentas, escolha de modelo, rascunho, publicação e versões | Alta | https://ajuda.clint.digital/pt-BR/articles/18700333 |
| L21 | Formatos aceitos na base de conhecimento, se aceita URL ou texto colado, se o limite de 50 arquivos é por base ou por conta | Média | https://ajuda.clint.digital/pt-BR/articles/12052517 |
| L22 | Como a IA decide a "Transição da Conversa" | Alta | https://ajuda.clint.digital/pt-BR/articles/12044946 |
| L23 | Quando um humano responde no meio da conversa do agente, o agente para, pausa ou continua; existe botão de devolver para a IA | Alta | https://ajuda.clint.digital/pt-BR/articles/12070107 |
| L24 | Gatilhos de transferência para humano, mensagem de passagem e aviso ao atendente | Alta | https://ajuda.clint.digital/pt-BR/articles/12052502 |
| L25 | Unidade real de cobrança (mensagem, interação, sessão), se a aba Testar é cobrada, o que acontece com saldo zerado | Média | https://ajuda.clint.digital/pt-BR/articles/18669172 |
| L26 | Onde se define o teto diário e mensal do agente e se há alerta antes | Média | https://ajuda.clint.digital/pt-BR/articles/18594697 |
| L27 | Onde fica gravada a nota de lead scoring e se ela dispara automações | Média | Site, página de agentes |
| L28 | A Aura pede confirmação antes de executar, respeita o perfil de permissão do usuário, consome créditos de quê | Alta | https://www.useclint.com/clint-ia |
| L29 | O agente lembra de conversas anteriores do mesmo contato além das últimas 30 mensagens e dos campos do CRM | Média | https://ajuda.clint.digital/pt-BR/articles/12044946 |
| L30 | Transcrição: idiomas, duração máxima, retenção, preço por usuário | Baixa | https://ajuda.clint.digital/pt-BR/articles/11101543 |
| L31 | Regras do agendamento feito pelo agente (duração, antecedência, intervalos, escolha de vendedor, reunião presencial) | Alta | https://ajuda.clint.digital/pt-BR/articles/18734487 |

### WhatsApp Oficial e campanhas

| Código | Pergunta | Prioridade | Fonte de partida |
|---|---|---|---|
| L32 | Como se cancela, pausa ou edita uma campanha agendada pela tela (na API o cancelamento é definitivo; na tela, segundo a própria referência da API, volta para Rascunho; a central de ajuda não descreve a ação) | Média | https://ajuda.clint.digital/pt-BR/articles/11158267 |
| L33 | O que a Clint faz quando a campanha passa do limite diário da Meta | Alta | https://ajuda.clint.digital/pt-BR/articles/14050475 |
| L34 | Limite de contatos por campanha e velocidade de envio | Média | https://ajuda.clint.digital/pt-BR/articles/11155266 |
| L35 | A Clint reconhece pedido de saída ("sair", "parar") e bloqueia envios futuros | Alta | Sem artigo |
| L36 | Taxa da Clint sobre o preço da Meta, tabela da linha de crédito e prazo da migração obrigatória | Média | https://ajuda.clint.digital/pt-BR/articles/13942104 |
| L37 | Quais campos podem preencher as variáveis de um modelo de mensagem | Média | https://ajuda.clint.digital/pt-BR/articles/15503467 |
| L38 | Onde a interface mostra qualidade do número, nível de limite e os erros 131042 e 131049 | Média | https://ajuda.clint.digital/pt-BR/articles/13055717 |

### Central de atendimento

| Código | Pergunta | Prioridade | Fonte de partida |
|---|---|---|---|
| L39 | Existe distribuição automática de conversas (rodízio, por carga, por setor), fila, limite de conversas por atendente, SLA, encerramento por inatividade | Alta | https://ajuda.clint.digital/pt-BR/articles/9015029 |
| L40 | Respostas rápidas aceitam variáveis; quais | Média | https://ajuda.clint.digital/pt-BR/articles/8307097 |
| L41 | Como a tela mostra os estados de entrega e se existe reenvio | Média | https://ajuda.clint.digital/pt-BR/articles/14820334 |
| L42 | Menções a colegas em notas internas notificam na tela | Média | https://ajuda.clint.digital/pt-BR/articles/9072450 |
| L43 | Retenção e consentimento das gravações de ligação | Média | https://ajuda.clint.digital/pt-BR/articles/4895400 |
| L44 | Paridade do app com a web (notas, agendamento, espera, grupos) | Média | https://ajuda.clint.digital/pt-BR/articles/15649366 |
| L45 | Situação atual do suporte a contatos que chegam só com LID | Baixa | Nota 04, F.1 |

### CRM e indicadores

| Código | Pergunta | Prioridade | Fonte de partida |
|---|---|---|---|
| L46 | Fórmulas de taxa de conversão, ciclo médio, tempo de resposta, ticket médio e da projeção (linear? dias úteis? feriados?) | Alta | https://ajuda.clint.digital/pt-BR/articles/17152245 |
| L47 | Conteúdo dos painéis modelo e dos modelos prontos da Central de Modelos | Média | https://ajuda.clint.digital/pt-BR/articles/8380801 |
| L48 | Algoritmo da distribuição automática de dono (ordem, desempate, usuário ausente, horário) | Alta | Nota 05 |
| L49 | Na mescla de contatos, para onde vão negócios, conversas, tags e anexos; a mescla é reversível; qual o critério exato de duplicidade | Alta | https://ajuda.clint.digital/pt-BR/articles/6634184 |
| L50 | A tela impede um segundo negócio aberto para o mesmo contato na mesma origem, como a API faz | Média | Seção 2 deste documento |
| L51 | Limites de importação e exportação, formatos de data e telefone, comportamento com contato existente | Média | https://ajuda.clint.digital/pt-BR/articles/18683557 |
| L52 | "Dias parado" zera com atividade ou só com mudança de etapa | Média | Nota 05 |
| L53 | Lista completa de tipos de campo personalizado | Média | Nota 05 |

### Integrações

| Código | Pergunta | Prioridade | Fonte de partida |
|---|---|---|---|
| L54 | A URL de entrada dos webhooks genéricos tem token, pode ser regenerada, aceita alguma assinatura | Alta | https://ajuda.clint.digital/pt-BR/articles/13918694 |
| L55 | Os webhooks de saída de CRM são assinados, qual o corpo completo, quantas tentativas antes das 3 falhas que desativam, se existe histórico de envios | Alta | Nota 06 |
| L56 | Deduplicação de contato entre origens e normalização de telefone (DDI, nono dígito) | Alta | Nota 06 |
| L57 | O que acontece quando o webhook manda etapa inexistente, status inválido ou dono que não é usuário | Média | Nota 06 |
| L58 | Reprocessar um webhook que já deu certo gera duplicidade | Média | Nota 06 |
| L59 | Lista atual de integrações nativas (hoje só em imagem) e situação real das integrações com ERPs e lojas | Média | https://ajuda.clint.digital/pt-BR/articles/8265286 |

### Equipe, conta e planos

| Código | Pergunta | Prioridade | Fonte de partida |
|---|---|---|---|
| L60 | Chaves de permissão de cada bloco e grupos padrão | Alta | https://ajuda.clint.digital/pt-BR/articles/9762670 |
| L61 | 2FA na web, política de senha, expiração de sessão, logout remoto, SSO, restrição por IP | Alta | Nenhuma menção para a web |
| L62 | Existe log de auditoria geral da conta | Alta | https://ajuda.clint.digital/pt-BR/articles/18700179 |
| L63 | Diferença entre "master", "usuário principal" e administrador | Média | https://ajuda.clint.digital/pt-BR/articles/8505119 |
| L64 | Efeito de excluir um usuário sobre conversas, atividades, gravações e automações que o citam | Alta | Nota 07 |
| L65 | Metas por usuário, ranking, tempo de primeira resposta por atendente | Alta | Nota 07 |
| L66 | Preços atuais dos planos e limites de cada um | Média | https://www.useclint.com/planos |

### API pública

| Código | Pergunta | Prioridade | Fonte de partida |
|---|---|---|---|
| L67 | Onde se configuram os escopos do token | Média | https://clint-api.readme.io/llms.txt |
| L68 | Limite de uso para os grupos além de SMS e voz | Média | Idem |
| L69 | Como funciona o MCP da Clint (autenticação, escopo, o que expõe) | Média | https://www.useclint.com/planos |

## 5. Informações que podem ter mudado

Boa parte das regras de WhatsApp vem da Meta, que muda preços, limites e políticas com frequência. Os artigos da Clint repetem essas regras com a data em que foram escritos, então antes de usar qualquer uma delas no Studio Gestão vale conferir na documentação da própria Meta. A tabela completa, com a data de cada artigo, está na nota [03, seção F.14](anexos/notas-por-modulo/03-whatsapp-oficial-e-campanhas.md). As que mais pesam:

| Regra | Data do artigo da Clint |
|---|---|
| Cobrança por mensagem, categorias Marketing, Utilidade e Autenticação, janela estendida de 72 horas para anúncios | 02/07/2025 |
| Limites diários de 250 a ilimitado, avaliação a cada 6 horas | 12/03/2026 |
| No máximo 2 mensagens de marketing por contato por dia | 12/03/2026 |
| Coexistência: 250 a 1.000 por dia, lista até 256, abrir o app a cada 13 dias | 12/03/2026 |
| Bloqueio do nome de um modelo excluído por cerca de 30 dias | 01/07/2026 |
| Pausa de mensagens de marketing para números dos EUA | 02/09/2026 |

Também podem ter mudado, por estarem em artigos antigos: as tarifas de VOIP (citam planos Starter, Growth e Elite), os preços de SMS e voz por crédito, os preços por interação dos modelos de IA e a lista de modelos disponíveis (GPT-5 Mini, GPT-4.1 Mini, GPT-5, GPT-4.1, GPT-5.2, Claude 4.5 Haiku e Claude 4.5 Sonnet, segundo os artigos 13455783 e 12069761). Meu conhecimento próprio tem data de corte anterior a parte desses artigos, então não tenho como confirmar nenhum desses valores por fora, eles valem como "o que a Clint publicou", na data indicada.

## 6. Números sem metodologia

O site traz quatro estatísticas de resultado: "49x mais chance de fechar", "85% dos leads filtrados", "92% das vendas depois do agente" e "Em 5 minutos, a chance já caiu 21 vezes" (https://www.useclint.com/agentes-ia-whatsapp-instagram). Elas aparecem como médias de operações de clientes, sem amostra, período ou método publicados. Ficam classificadas como Não verificada e não devem ser usadas como referência de meta para o Studio Gestão.
