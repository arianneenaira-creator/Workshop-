# Notas próprias: API pública, site comercial e fontes externas

Coletado em 13/12/2026. Todas as afirmações abaixo vêm da fonte citada; inferências estão marcadas.

## 1. API pública (https://clint-api.readme.io/)

Fonte primária: referência OpenAPI 3.0.2 publicada no ReadMe, índice em https://clint-api.readme.io/llms.txt, 90 operações em 21 grupos. Inventário completo em `api/endpoints.csv`.

### 1.1 Fatos gerais (Confirmada por documentação oficial)
- Servidor de produção: `https://api.clint.digital`.
- Autenticação: cabeçalho `api-token` com o token da conta (todas as operações). Algumas operações v2 exigem escopos no token (`contacts:write`, `deals:read`, `messages:read`, `messages:write`, `chats:write`, `activities:read/write`, `transcriptions:read`, `message-templates:write`, `whatsapp-flows:read/write`); a resposta 403 cita o escopo faltante. Onde se configuram os escopos do token não está documentado.
- Versões convivem: `/v1` (contatos, negócios, grupos, origens, tags, usuários, status de perda, organizações, campos da conta) e `/v2` (mensagens, chats, campanhas, atividades, dashboards, transcrições, webhooks, SMS, voz, WhatsApp Flows).
- Paginação v1: `limit`, `offset`, `page`; envelope com `totalCount`, `page`, `totalPages`, `hasNext`, `hasPrevious`, `data`.
- Limite de uso documentado só para SMS/voz: 10.000 requisições por minuto por conta e por canal; lotes contam pelo número de itens (resposta 429). Para os demais grupos não há limite publicado.
- Feature flags citadas na própria descrição: `ACTIVITIES_API`, `TRANSCRIPTIONS_API`, `WHATSAPP_OFFICIAL_DIRECT_SEND`; "SMS & Voice" precisa ser habilitado pela equipe da Clint; WhatsApp Flows exige plano PRO/MAX (`FEATURE_NOT_IN_PLAN`).

### 1.2 Entidades e estados expostos (Confirmada por documentação oficial)
| Entidade | Estados / tipos documentados |
|---|---|
| Negócio (deal) | status `OPEN`, `WON`, `LOST` (aceita também `ABERTO`, `GANHO`, `PERDIDO`); `lost_status_id` só vale com `LOST`; campos `origin_id` (obrigatório na criação), `stage_id`, `user_id`, `contact_id`, `value`, `fields` (contato, organização e campos personalizados) |
| Contato | `name`, `ddi`, `phone`, `email`, `username` (Instagram), `organization_id`, `fields`; tags com 16 cores fixas |
| Organização | CRUD por id (sem listagem documentada) |
| Atividade | tipos `CALL`, `MAIL`, `SCHEDULE`, `TASK`, `MEETING`, `WHATSAPP`, `INSTAGRAM`; filtros por situação `due`, `created`, `won`, `lost`, `completed` |
| Chat | status `OPEN`, `CLOSED`, `WAITING`, `SNOOZED`, `REOPENED` (escrita aceita `OPEN`, `SNOOZED`, `CLOSED`); `state` `idle`/`owned` para orquestração de conversa da Meta |
| Mensagem | origem `USER`, `CUSTOMER`, `EVENT`, `NOTE`; formato `TEXT`, `IMAGE`, `AUDIO`, `VIDEO`, `DOCUMENT`; status `QUEUED`, `SENT`, `DELIVERED`, `READ` |
| Mensagem agendada | `SCHEDULED`, `NOT_SENT`, `EXPIRED`; motivo de não envio `WINDOW_CLOSED`, `TEMPLATE_UNAVAILABLE`, `CONTACT_REPLIED`; origem `API` ou `APP` |
| Campanha (WhatsApp) | `DRAFT`, `SCHEDULED`, `PROCESSING`, `PAUSED`, `COMPLETE`, `CANCELED`, `ERROR` |
| Template | categoria `MARKETING`, `UTILITY`, `AUTHENTICATION`; status `APPROVED`, `PENDING`, `REJECTED`, `PENDING_VARIABLES`, `PAUSED`, `DISABLED`; variáveis com fonte `field` ou `fixed` |
| Canal | `WHATSAPP_OFFICIAL`, `WHATSAPP`, `INSTAGRAM`; status `CONNECTED`, `DISCONNECTED`, `CANCELLED` |
| Transcrição | tipo `MEETING`, `VOIP`; status `READY`, `PENDING`, `FAILED` |
| Gráfico de dashboard | `line`, `area`, `bar`, `stackedBar`, `table`, `number`, `kpiPanel`, `pie`, `donut`, `funnel` |
| WhatsApp Flow | `DRAFT`, `PUBLISHED`, `DEPRECATED`, `BLOCKED`, `THROTTLED`; categorias incluem `APPOINTMENT_BOOKING`, `LEAD_GENERATION`, `SURVEY` |

### 1.3 Regras de negócio reveladas pela API (Confirmada por documentação oficial)
- **Um negócio por contato em cada origem, ao mover.** Mover um negócio para outra origem falha com 409 `deal_already_in_origin` quando já existe ali um negócio com a mesma "identidade de contato" (hash do e-mail ou telefone). Um negócio removido continua ocupando a vaga. Fonte: https://clint-api.readme.io/reference/post_v1-deals-id
- **Telefone congelado após validação no WhatsApp.** Contato validado no WhatsApp tem telefone imutável; sem flag, a atualização responde 200 e mantém o número antigo em silêncio. `force_phone_update` troca o número e, se houver conversa, cria um contato cópia que fica com o número antigo e a conversa. Número com menos de 11 dígitos (contando DDI) é recusado; número nacional é lido como brasileiro. Fonte: mesma URL.
- **Janela de 24 horas.** Texto, mídia e botões só dentro da janela; fora dela, 400 `WINDOW_CLOSED`, sem fallback automático para template. Template pode ser enviado a qualquer momento se `APPROVED` ou `PENDING_VARIABLES` com todos os valores informados. Fontes: post_v2-messages-buttons, post_v2-messages-template.
- **Carteira.** Envios pagos verificam saldo (`WALLET_INSUFFICIENT_BALANCE`, 402); mensagem agendada verifica o saldo na criação e de novo no envio. Fonte: post_v2-messages-scheduled.
- **Agendamento.** Mensagens e campanhas: mínimo 5 minutos e máximo 90 dias à frente, ISO 8601 com fuso. Não dá para mexer a menos de 1 minuto do envio (409 `already_sent`). Cancelar campanha pela API é final (`CANCELED`), diferente da tela Campanhas, em que cancelar devolve a campanha para Rascunho. Campanha recém-criada pode responder 409 `campaign_preparing` com `retry_after_seconds`.
- **Mensagem agendada deixa de ser enviada** se o contato responder antes (`CONTACT_REPLIED`), se a janela fechar (`WINDOW_CLOSED`) ou se o template ficar indisponível (`TEMPLATE_UNAVAILABLE`). Inferência técnica: isso indica um mecanismo nativo de "follow-up cancelado por resposta".
- **Orquestração de conversa (Meta).** Quando outro app parceiro "possui" a conversa, só templates podem ser enviados (409 `THREAD_NOT_OWNED`); a posse expira após 24 h sem atividade do dono. Fonte: get_v2-chats-contact-contactid.
- **Atribuição de chat.** Atribuir atendente força status `OPEN` (a menos que outro status venha na mesma chamada); `user_id: null` desatribui; `CLOSED` grava `closed_at`. Fonte: post_v2-chats-id.
- **Notas internas** pela API aparecem iguais às da interface, nunca vão para o contato, e menções (@) não geram notificação. Fonte: post_v2-messages-note.
- **Indicador "digitando..."** pode ser acionado por integração (útil para agentes de IA externos); marca a última mensagem como lida; dura até 25 s; no máximo uma chamada a cada 10 s por chat. Fonte: post_v2-chats-id-typing.
- **Atividades.** Concluir pela API não registra quem concluiu (`completed_by` nulo). Reabrir atividade criada automaticamente por modelo de etapa, quando o negócio já saiu daquela etapa, é recusado (400). `stage_id` da atividade tem de pertencer à origem do negócio. Fonte: post_v2-activities-id-complete.
- **Histórico do negócio** (`GET /v2/deals/{id}/history`): mesmos itens da aba Histórico (mudanças de etapa, status e dono, notas, tags, e-mails, SMS, ligações, atividades concluídas, eventos de integração), com `summary` pronto em português.
- **Anexos de contato**: upload em duas etapas com URL pré-assinada (S3), limite por arquivo e cota de armazenamento por conta; extensões aceitas listadas; SVG recusado.
- **Dashboards**: a API executa as consultas dos gráficos com 10 gráficos por página; falha de um gráfico não derruba o painel.

### 1.4 Webhooks de saída (Confirmada por documentação oficial)
- Uma URL de entrega por conta, compartilhada entre WhatsApp e SMS/voz.
- Eventos de SMS/voz: `sms.delivered`, `sms.undelivered`, `sms.error`, `voice.answered`, `voice.no_answer`, `voice.failed`.
- Eventos de WhatsApp: `sent`, `delivered`, `read`, `error`, `received` (este último pode não estar liberado para a conta: 403).
- Assinatura HMAC (eventos de SMS e voz e o evento `received` do WhatsApp; os eventos de status do WhatsApp `sent`, `delivered`, `read`, `error` não são assinados, segundo https://clint-api.readme.io/reference/put_v2-webhooks-whatsapp): cabeçalho `X-Clint-Signature = "sha256=" + HMAC-SHA256("<X-Clint-Timestamp>.<rawBody>")`; segredo exibido uma única vez.
- A lista de eventos enviada é sempre o conjunto completo (o que não for enviado é desinscrito).
- **Não há, na referência, eventos de saída de CRM** (negócio criado, mudou de etapa, ganho, perdido). Webhooks de CRM aparecem na central de ajuda como ação de automação; ver notas do grupo de integrações.

### 1.5 Contradições entre API e central de ajuda
- Artigo "Como funciona a API da Clint" (atualizado em 01/07/2026) diz que a API tem 8 grupos e **não** suporta atividades; a referência atual tem 21 grupos e CRUD de atividades (atrás da flag `ACTIVITIES_API`). O artigo está desatualizado em relação à referência.
- O mesmo artigo diz que só o plano **Elite** tem chave de API; o site atual (planos, atualizado em 24/11/2026) usa BASIC, PRO e MAX e lista "API e webhooks" já no BASIC. Nomenclatura de planos mudou; verificar com conta real.

## 2. Site comercial (https://www.useclint.com/)

Cada página tem versão Markdown oficial (`.md`), declarada em https://www.useclint.com/llms.txt. Todas as afirmações desta seção são **promessa comercial** até que a central de ajuda ou a API confirmem.

### 2.1 Planos (https://www.useclint.com/planos, atualizado em 24/11/2026)
- BASIC: a partir de 1 usuário, 1 agente de IA, 300 créditos Aura por usuário/mês e 1.000 da conta, Instagram ilimitado, 10.000 contatos e 10 automações, API e webhooks.
- PRO: a partir de 3 usuários, 2 agentes, 500 créditos/usuário e 2.000 da conta, 3 WhatsApp Oficiais, agenda do time e horário de atendimento, WhatsApp Flows e CTWA, análise de call, "API nos agentes" (agente acessa sistemas externos).
- MAX: a partir de 5 usuários, 4 agentes, 1.000 créditos/usuário e 4.000 da conta, WhatsApp Oficial ilimitado, 250.000 contatos, "MCP da Clint" (IAs do cliente acessam a Clint) e "MCP na Aura" (Aura acessa sistemas do cliente).
- Créditos: pessoais (conversar com a Aura) e da conta (construir, ajustar e testar agentes); cada agente adicional soma 2.000; quando os pessoais acabam, consome os da conta; renovam na fatura e não acumulam.
- Preços em reais não aparecem na versão Markdown da página.

### 2.2 Aura (https://www.useclint.com/clint-ia, atualizado em 13/11/2026)
- Posicionada como "copilota": o usuário conversa e ela cria funil, cadência, automação, tarefa, tag e agentes; analisa os últimos dias; aponta objeções; prioriza listas; cria campanhas. A página diz "Você aprova antes de colocar em ação".
- Promessas analíticas ("ela escuta cada ligação, lê cada mensagem, cruza com quem fechou") não têm, nesta página, descrição de método ou limite.

### 2.3 Agentes (https://www.useclint.com/agentes-ia-whatsapp-instagram, 24/11/2026)
- 14 agentes prontos citados: Atendente, Pré-vendedor, Preenchimento de CRM, Vendedor, Consultor, Lead scoring, Cobrança, Suporte, Análise de vendas, Recepção (agenda, confirma presença, remarca), Follow-up, Otimização de anúncios (envia conversões a Meta e Google), Pós-venda, Pesquisa.
- Criação em 3 passos (dizer o objetivo, contar como agir, testar e publicar). Recursos citados: consultas externas na internet ou em páginas indicadas, preenchimento de campos, conexão com aplicativos, envio de imagem, vídeo e PDF.
- Painel do agente mostrado em ilustração: abas Resumo, Configurar, Testar, Analisar, Sessões, Histórico; métricas de sessões, turnos por sessão, custo; "nota de saúde" com subnotas (ferramentas conectadas, contexto e prompt, base de conhecimento); limite "até 25 turnos"; gatilho "Nova mensagem". É ilustração de marketing, não captura de conta real.
- Estatísticas "49x mais chance de fechar", "85% dos leads filtrados", "92% das vendas depois do agente" e "Em 5 minutos, a chance já caiu 21 vezes" são apresentadas como "médias apuradas em operações de clientes" sem metodologia publicada. Não verificadas.

### 2.4 Outras páginas
- Automações (https://www.useclint.com/automacoes): gatilhos citados "Negócio criado, Lead novo entra, Card muda de etapa, 3 dias sem resposta, Reunião marcada, Campanha respondida"; ações "Enviar WhatsApp, Mover o card, Distribuir para o time, Criar tarefa, Adicionar tag, Notificar o gestor"; exemplo visual com "AGUARDAR 2 dias", "CONDIÇÃO Lead respondeu? Sim/Não"; rodízio "vendedor da vez"; aba "Insights" da automação.
- Conversas (https://www.useclint.com/conversas): Clint se declara "BSP Select" da Meta; Instagram Direct **e comentários** viram conversa; histórico por contato e não por canal; múltiplos atendentes; respostas prontas; análise de conversa por IA; agendamento de mensagem; filtros por status, atendente, canal e tempo sem resposta; assinatura por atendente.
- CRM (https://www.useclint.com/crm): Kanban, Atividades, Agenda, Atendimento, Automações, Campanhas, Indicadores; motivo de perda; distribuição de leads; playbook de atividades por etapa; campos personalizados preenchidos pela IA; times e permissões.
- Indicadores (https://www.useclint.com/indicadores): perguntas em linguagem natural para a Aura; painéis de funil, atendimento (tempo de primeira resposta, conversas sem retorno), time, receita, campanhas e origem. Fórmulas não publicadas.
- Campanhas (https://www.useclint.com/campanhas): WhatsApp (API oficial com template), SMS, SMS Flash e ligação gravada; segmentação por tag, etapa, última compra, origem, tempo sem contato; funil de resultado entregue, lido, respondeu, virou oportunidade, fechou.
- Integrações (https://www.useclint.com/integracoes): lista inclui ERPs (TOTVS, SAP Business One, Senior, Sankhya, Omie, Bling, Conta Azul) e Google Calendar com "sincronização bidirecional", Outlook e Google Meet. A página diz "Conte o que você usa na conversa com o especialista", o que sugere que parte dessas integrações é projeto sob demanda. Inferência técnica; não há artigos de ajuda para ERPs (ver notas de integrações).

## 3. Vídeos oficiais (canal https://www.youtube.com/@useclint)
Títulos obtidos pelo oEmbed público do YouTube. O YouTube exigiu login/verificação para servir as páginas e legendas a acesso automatizado, então **as transcrições não foram obtidas** e o conteúdo dos vídeos não foi verificado.
| Vídeo | Título | Página onde aparece |
|---|---|---|
| https://www.youtube.com/watch?v=CGa8EP0DWBk | AUTOMAÇÃO de VENDAS: o que dá pra deixar no AUTOMÁTICO na Clint | /automacoes |
| https://www.youtube.com/watch?v=BQY7hjlEPWE | AURA: o COPILOTO de IA do seu CRM | /clint-ia |
| https://www.youtube.com/watch?v=V-_bJ-wicDc | Agentes de IA: monte um TIME DE VENDAS sem programar | /agentes-ia-whatsapp-instagram |
| https://www.youtube.com/watch?v=PA1d483fvZo | CONVERSAS: WhatsApp e Instagram em um só lugar | /conversas |
| https://www.youtube.com/watch?v=Te-hku1RkLY | CRM com IA: do primeiro contato até a venda | /crm |
| https://www.youtube.com/watch?v=Tt96NVDnnOY | INDICADORES e RELATÓRIOS: todos os números num lugar só | /indicadores |
| https://www.youtube.com/watch?v=aZe6CnqpiZg | WhatsApp, SMS e Voz: módulo de campanha da Clint | /campanhas |
Observação: as páginas /clint-ia e /crm também embutem o vídeo https://www.youtube.com/watch?v=iKX89KCMiqs, de um canal de terceiros ("Manual de Criação") sem relação aparente com a Clint. Provável erro de publicação no site; não tirar conclusões.

## 4. Fontes que não puderam ser usadas
- Blog oficial (www.clint.digital/blog): respondeu HTTP 503 em todas as tentativas de 13/12/2026. Trechos aparecem em buscas, mas não foram lidos na íntegra. Os trechos de busca citam planos antigos (Starter, Growth, Elite) e preços divergentes entre artigos; tratar como não verificado.
- Quadro público de sugestões (feedback.clint.digital, FeedBear): "This project is deactivated".
- Comunidade (community.useclint.com) e área de conteúdo (live.clint.digital): exigem login; não acessadas.
- Avaliações independentes: Trustpilot com amostra mínima; G2, Capterra e B2B Stack sem avaliações relevantes, segundo a busca. Não há base independente para afirmar limitações percebidas por clientes.

## 5. Interface observada em capturas oficiais da central de ajuda
- Menu principal (captura no artigo https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral, arquivo datado de 14/11/2025): Negócios, Contatos, Atividades, Atendimento (com contador "99+"), Automações, Campanhas, Indicadores, Mais.
- Lista de automações: título "LISTAGEM DE AUTOMAÇÕES DA SUA CONTA", busca, e cada automação com chave ON/OFF na própria linha.
- Filtros da pipeline (captura em https://ajuda.clint.digital/pt-BR/articles/6662705-como-filtrar-na-pipeline, 2024): busca, Data (com atalhos Hoje, Ontem, Essa semana, Semana passada, Esse mês, Mês passado, Esse ano e ícones para criado, ganho, perdido, agendado), Campos, Tags, Dono do negócio, Status, Mais filtros.

## 6. Gatilhos de automação vistos nas capturas oficiais
Fonte: capturas de tela do artigo https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo (artigo atualizado em 02/03/2026). Classificação: Confirmada por demonstração (captura oficial), válida para a data da captura.
- Painel "Iniciar automação quando..." com categorias: WhatsApp (selo "API oficial"), Instagram, Negócios, Contatos, Atividades, Campanha. Instagram, Atividades e Campanha aparecem em cinza claro em duas das capturas e ausentes numa terceira (inferência: categorias ainda não liberadas ou dependentes de configuração).
- WhatsApp: "Contato envia uma mensagem" (O contato envia uma mensagem para o WhatsApp).
- Negócios: "Negócio criado" (em uma determinada origem e etapa), "Negócio atualizou o status" (em uma determinada origem), "Dono do negócio" (teve o dono alterado em uma determinada origem), "Negócio entrou na etapa" (de uma determinada origem).
- Contatos: "Tag adicionada", "Tag removida".
- Gatilhos citados em artigos mais novos e ausentes nessas capturas (ver notas do grupo 1): gatilho por campo de data, contato criado, contato entrou em uma lista. Isso indica que a lista cresceu depois de março de 2026.
