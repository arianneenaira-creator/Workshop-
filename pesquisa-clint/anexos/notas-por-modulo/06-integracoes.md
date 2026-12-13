# Grupo 6: Integrações (webhooks, checkouts, formulários, planilhas, agendamento, mensageria, automação)

Escopo: 103 artigos da central de ajuda da Clint (ajuda.clint.digital), lidos por inteiro (texto; capturas de tela não abertas). Coleções cobertas: "Integrações" (Integre sua ferramenta via Webhook, Configurações de Webhooks, Integre sua ferramenta de captura de leads, Integre seu formulário, Integre sua planilha, Integre sua ferramenta de agendamento, Integre sua ferramenta de automação de mensagens, Investigar e reenviar Webhooks, Importe seus dados de outra plataforma) e "Integre seu Checkout" (incluindo Configurações de Checkout).

Legenda de evidência usada em todo o documento:
- **[C]** Confirmada por documentação oficial (o artigo diz explicitamente).
- **[I]** Inferência técnica (dedução minha; não é fato sobre a arquitetura interna da Clint).
- **[NV]** Não verificada (aparece de forma ambígua, só em imagem, ou depende de conta autenticada).

Base de URL: todas as fontes são `https://ajuda.clint.digital/pt-BR/articles/<id>-<slug>`; a URL completa aparece em cada item.

Observação geral de datas: 40 dos 103 artigos têm "Atualizado em: 2026-09-16T13:28" ou 13:29 (diferença de segundos entre eles). Isso indica uma atualização em lote (provavelmente republicação), não revisão de conteúdo artigo por artigo [I]. A data não deve ser lida como garantia de que o passo a passo está atual.

---

## A. Inventário de funcionalidades

### A.1 Mecanismos gerais (blocos completos)

#### INT-001 Central de integrações e caminho "Nova integração"
1. **Nome:** Central de integrações (menu Mais > Integrações) e assistente "Nova integração".
2. **Módulo:** Integrações (configuração geral e configuração da origem).
3. **Objetivo:** ponto único para criar, listar e acompanhar integrações nativas e via webhook.
4. **Problema que resolve:** dados de leads e vendas espalhados em ferramentas externas; falta de visão de quais integrações existem e se estão com erro.
5. **Funcionamento:** dois modelos [C]: (a) integrações nativas, "conexões diretas com plataformas já homologadas pela Clint", em que se escolhe a integração e segue o passo de autenticação; (b) integração via Webhook, para sistemas sem integração nativa. A Clint "pode ser integrada com qualquer ferramenta que envie informações via Webhook" [C]. O artigo de 2023 divide as nativas em "de checkout nativas" e "não checkout nativas"; integrações de checkout nativas "criam obrigatoriamente um novo agrupador, a menos que sejam integradas simultaneamente com um checkout que já esteja integrado" [C]. A tela Mais > Integrações mostra todas as integrações de todas as origens, com natureza, status (se há erros), se é webhook de saída e finalidade (criar / atualizar / criar e atualizar negócios) [C, artigo de 2023].
6. **Fluxo operacional:** Mais > Integrações > Nova integração > escolher nativa ou Webhook [C]. Alternativa: na origem, passar o mouse, três pontinhos (⋮) > Configurações > aba Integrações > Nova integração [C]. Integrações de checkout ficam no agrupador: "Configurações de grupo" > "Integrações Checkout"; se a opção não aparece, não há checkout integrado naquele agrupador [C].
7. **Dados necessários:** escolha da origem (ou criação de origem/agrupador no próprio assistente pelo botão "+", citado em Cademí, Nutror, Wix, SellFlux, Brevo) [C].
8. **Regras de negócio:** "Você pode fazer quantas integrações desejar na mesma origem, e elas ficarão listadas na aba Integrações" [C, RD Station e Lead Lovers].
9. **Dependências:** origens e agrupadores já configurados; pipeline (etapas) definida.
10. **Integrações:** todas as deste grupo.
11. **Exceções:** a lista visual de integrações nativas disponíveis está apenas em imagem nos artigos 13918694 e 8265286 [NV].
12. **Limitações:** plano exigido não documentado.
13. **Evidências:** texto, capturas, vídeo YouTube waxMFlOw-OM e fS5-zj2j16s.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/13918694-como-fazer-uma-nova-integracao-na-clint (2026-03-04); https://ajuda.clint.digital/pt-BR/articles/8265286-diferenca-de-integracoes-nativas-e-nao-nativas (2023-11-30).
15. **Aplicação no Studio Gestão:** uma tela "Integrações" que lista cada entrada (formulário de orçamento de noiva, Instagram, checkout do curso de automaquiagem, agenda online) com status de erro, direção (entrada ou saída) e finalidade.
16. **Complexidade:** média (registro de integrações, status e atalhos por origem é simples; a variedade de conectores é o custo).
17. **Confiança:** alta.

#### INT-002 Webhook de entrada ("Receber Webhook")
1. **Nome:** Receber Webhook (integração não nativa de entrada).
2. **Módulo:** Integrações > Webhook.
3. **Objetivo:** receber dados de qualquer ferramenta que faça POST e criar ou atualizar contato ou negócio.
4. **Problema que resolve:** ferramentas sem conector nativo (formulários, chatbots, checkouts menores, plataformas de cursos).
5. **Funcionamento:** ao escolher "Receber webhook" define-se o objeto (Contato ou Negócio) e a ação; após criar a integração a Clint gera uma URL própria daquela integração [C]. Ações de negócio [C]:
   - **Criar negócio:** a cada webhook "independente se existe ou não um negócio com o mesmo contato (Email e/ou Telefone) já criado na origem, será criado um novo negócio".
   - **Atualizar negócio:** só atualiza se "exista um negócio com o mesmo contato (Email e/ou Telefone) já criado na origem".
   - **Criar ou atualizar negócio:** cria se não existir negócio com o contato na origem; se existir, atualiza.
   Para Contato as opções aparecem como "criar, atualizar ou criar/atualizar" (Manychat, Active Campaign) [C]; regras detalhadas para Contato não são descritas [NV].
6. **Fluxo operacional:** Mais > Integrações (ou origem > engrenagem/Configurações) > aba "Integrações" > "+Nova Integração" > "Webhook" > "Receber Webhook" > "Começar" > escolher "Negócio" ou "Contato" > "Criar" / "Atualizar" / "Criar ou atualizar" > nome da integração > "Adicionar" (libera o link) > copiar link > "Continuar" > mapeamento (coluna esquerda = nome do campo na ferramenta que envia; coluna direita = campo da Clint) > "Continuar" > configurações adicionais (tag, etapa de criação, etapa de atualização, status) > "Salvar" / "Atualizar" [C]. Em alguns fluxos escolhe-se a origem dentro do assistente quando se parte de Mais > Integrações (Stripe, PrincipiaPay, Devzapp) [C].
7. **Dados necessários:** pelo menos e-mail ou telefone: "todas as integrações precisam ter ou o email ou o telefone para criarem negócio" [C, 8680064]. Na atualização é obrigatório mapear um campo de identificação, e-mail e/ou telefone [C].
8. **Regras de negócio:** identificação do negócio existente por e-mail e/ou telefone, no escopo da origem [C]. Mapeamento precisa coincidir exatamente com o nome enviado, inclusive maiúsculas (Elementor, Manychat, Asaas) [C]. Campos inexistentes podem ser criados durante o mapeamento com "+Adicionar campo", escolhendo aba (contato, organização ou negócio), grupo e tipo; o campo criado fica disponível em todas as origens da conta [C, 8174683]. Se a ferramenta já envia etapa/status/dono, "elas prevalecerão" sobre o configurado [C, 7884105; interpretação de prioridade é I].
9. **Dependências:** origem e pipeline; campos personalizados; usuários com e-mail ou identificador (para dono).
10. **Integrações:** usada por quase todos os conectores "não nativos" listados em A.2.
11. **Exceções:** cada novo disparo com "Criar ou atualizar" leva o negócio de volta à etapa e ao status configurados (alerta explícito no SellFlux) [C]. Em ferramentas que disparam várias vezes o mesmo evento, usar só "Atualizar" depois do primeiro webhook para não duplicar (Cademí) [C].
12. **Limitações:** apenas POST é citado para entrada; artigo de 2023: "é possível realizar integrações com todas as plataformas que enviam webhooks do tipo POST" [C]. Limites de volume e tamanho de payload não documentados.
13. **Evidências:** texto, capturas, vídeo RtxG18TDZPk.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/9336410-como-integrar-a-hubla-por-webhook-com-a-clint (2024-09-05); https://ajuda.clint.digital/pt-BR/articles/8680064-como-mapear-dono-do-negocio-nas-integracoes-via-webhook (2024-09-11); https://ajuda.clint.digital/pt-BR/articles/8174683-asaas-como-integrar-seu-checkout-via-pluga (2025-02-21); https://ajuda.clint.digital/pt-BR/articles/8809351-como-integrar-o-sellflux-com-a-clint (2025-02-26).
15. **Aplicação no Studio Gestão:** URL por origem ("Noivas 2027", "Madrinhas", "Curso profissional", "Mentoria") que recebe formulário de orçamento ou de pré-inscrição, cria o negócio na etapa "Novo contato" e atualiza o mesmo card quando a noiva reenvia o formulário com a data do casamento.
16. **Complexidade:** média (endpoint por integração, parser de JSON aninhado, mapeamento configurável, regra de deduplicação por e-mail/telefone).
17. **Confiança:** alta.

#### INT-003 Mapeamento de campos e descoberta de payload
1. **Nome:** Mapeamento de campos do webhook e identificação das chaves enviadas.
2. **Módulo:** Integrações > Configurações de Webhooks.
3. **Objetivo:** ligar cada chave do payload externo a um campo da Clint.
4. **Problema que resolve:** cada ferramenta usa nomes e estruturas próprias.
5. **Funcionamento:** o usuário digita o "Identificador do campo" (chave do payload), clica em "Adicionar novo campo" e associa ao campo da Clint [C]. Chaves aninhadas usam notação de ponto e índices de lista, por exemplo `resource.customer.data.phone.full_number`, `contacts.add[0].custom_fields[0].values[0].value`, `respondent.answers.Qual seu nome?`, `response.answers.<id da pergunta>.content`, `data.learner.xxxx`, `event.usuario.xxxx` [C]. Em integrações nativas com API (Active Campaign, RD Station, Manychat, Typeform) os campos "já estarão disponíveis para serem mapeados"; no Active existe o botão "Buscar campos da integração" para atualizar a lista [C]. Campos personalizados vindos do Manychat aparecem com a marca "campo customizado" [C]. No RD Station campo personalizado chega como `custom_fields.nome_escola` [C].
6. **Fluxo operacional:** para descobrir as chaves: abrir https://webhook.site, copiar o link, colar na ferramenta de origem, enviar um teste e ler os valores em "Form values"; criar os campos na Clint "exatamente como estão" [C]. Desde 2026 há também "Copiar payload" no histórico (INT-007) [C].
7. **Dados necessários:** exemplo real do payload.
8. **Regras de negócio:** correspondência exata e sensível a maiúsculas (Elementor) [C]. Respondi: a pergunta não pode conter ponto final, "pois será reconhecido como um novo comando" [C], o que confirma que o ponto é separador de caminho [I]. Padrão de nomes no envio Clint para Clint: "Contact_nomedocampo" [C].
9. **Dependências:** campos personalizados da conta.
10. **Integrações:** todas via webhook.
11. **Exceções:** Make, Tally e Mailchimp: "Não deixe espaço entre as aspas duplas e não coloque vírgula após o último campo" no JSON [C].
12. **Limitações:** não há validação de esquema documentada; erro de nome faz a informação "não chegar" silenciosamente [C para o efeito, I para "silenciosamente"].
13. **Evidências:** texto, vídeo MYYc74Vwkv8.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/6864368-como-identificar-os-campos-que-sao-enviados-via-webhook-por-outras-ferramentas (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/7308711-como-integrar-o-respondi-app-com-a-clint (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/9511855-como-integrar-a-komo-com-a-clint (2024-09-05); https://ajuda.clint.digital/pt-BR/articles/6503038-como-integrar-a-rd-station-com-a-clint (2026-09-16).
15. **Aplicação no Studio Gestão:** tela de mapeamento com pré-visualização do último payload recebido e seleção por clique da chave (evita o erro de digitação que a Clint transfere ao usuário).
16. **Complexidade:** média (resolver caminhos com ponto e índice; guardar amostra de payload).
17. **Confiança:** alta.

#### INT-004 Atualização de etapa, status, dono e origem via webhook
1. **Nome:** Mudança de etapa, status, dono do negócio, qualquer campo e origem por webhook de entrada.
2. **Módulo:** Integrações > Webhook (Atualizar ou Criar ou atualizar).
3. **Objetivo:** permitir que ferramentas externas movam o negócio no funil.
4. **Problema que resolve:** atualização manual de cards após eventos externos (resposta de bot, agendamento, pagamento).
5. **Funcionamento [C]:**
   - Etapa: o webhook envia o nome ou a posição da etapa ("Prospecção" ou "2").
   - Dono: o webhook envia o e-mail do usuário; alternativa: "identificador do usuário" configurado em Configurações de usuário (https://app.clint.digital/settings/users), aceitando texto, números ou caracteres especiais.
   - Status: o webhook envia o nome do status (aberto, ganho, perdido).
   - Qualquer campo de contato ou negócio.
   - Origem: na última etapa da integração, opção para selecionar nova origem, etapa e status; negócios atualizados por essa integração são movidos para a origem selecionada.
   - Etapa de criação e etapa de atualização são configuradas separadamente no último passo (GreatPages, Lastlink, Quill Forms, PlugLead, ClickSend, Calendly via Active) [C].
6. **Fluxo operacional:** mapear na coluna direita "Etapa do Funil", "Dono do Negócio", "Status do Negócio" [C, Active Campaign]. No Active Campaign, criar campos de contato 'Dono do negócio', 'etapa_funil' e 'status' e preenchê-los com ação "Contato > Atualize um contato" antes do webhook [C].
7. **Dados necessários:** e-mail/telefone de identificação; nome exato da etapa ("incluindo letras maiúsculas, acentuação e pontuação") [C, 7036703].
8. **Regras de negócio:** nome da etapa deve ser idêntico ao da Clint [C]. No Hotwebinar a etapa é enviada como número na ordem da pipeline ("1" para a primeira etapa) [C].
9. **Dependências:** pipeline nomeada; usuários com e-mail; identificador do usuário.
10. **Integrações:** Active Campaign, Manychat, Calendly via Active, Typeform (variável personalizada com nome da etapa), Hotwebinar, BlitzPay, GoKursos (tags).
11. **Exceções:** valores enviados pela integração prevalecem sobre a configuração [C, 7884105].
12. **Limitações:** não documentado o comportamento quando a etapa enviada não existe ou o e-mail do dono não é de usuário [NV].
13. **Evidências:** texto e capturas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/7884105-como-configurar-um-webhook-da-clint-para-a-clint-para-atualizar-negocios (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/8680064-como-mapear-dono-do-negocio-nas-integracoes-via-webhook (2024-09-11); https://ajuda.clint.digital/pt-BR/articles/6640061-como-integrar-o-active-campaign-com-a-clint (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/7036703-como-integrar-o-calendly-com-a-clint-atraves-do-active-campaign (2025-04-14).
15. **Aplicação no Studio Gestão:** a agenda online move o card da noiva para "Prova de maquiagem agendada" e define a maquiadora responsável pelo identificador; preferir IDs estáveis de etapa em vez de nome digitado.
16. **Complexidade:** média.
17. **Confiança:** alta.

#### INT-005 Webhook de saída ("Enviar Webhook")
1. **Nome:** Enviar Webhook.
2. **Módulo:** Integrações > Webhook (configuração da origem).
3. **Objetivo:** avisar sistemas externos quando algo acontece com um negócio.
4. **Problema que resolve:** disparar bots, planilhas, cobranças e fluxos em outras ferramentas a partir do funil.
5. **Funcionamento [C]:** gatilhos: "O negócio for criado", "Entrar em uma etapa", "Mudar de etapa", "Mudar de status" (nomes na interface em outro artigo: "Negócio criado", "Negócio entrou na etapa", "Qualquer mudança de etapa", "Negócio mudou de status"). Definições: Negócio criado dispara para criação em qualquer etapa, sem escolher etapa; Negócio entrou na etapa exige etapa específica; Qualquer mudança de etapa dispara em todo movimento que não seja criação, para frente ou para trás; Negócio mudou de status exige escolher o status. Método GET (parâmetros na URL) ou POST (corpo); a Clint recomenda POST para dados sensíveis. Mapeamento: campos já vêm preenchidos; é possível editar o identificador, excluir (lixeira) e "Adicionar campo da Clint"; campos ficam no grupo "Configurações de negócio".
6. **Fluxo operacional:** origem > Configurações > Integrações > "+Nova Integração" > "Webhook" > "Enviar Webhook" > "Começar" > gatilho (e etapa ou status) > nome > link de integração > método ("Post") > "Continuar" > mapeamento > "Salvar" [C].
7. **Dados necessários:** URL de destino.
8. **Regras de negócio:** "Caso o webhook de saída falhe 3 vezes consecutivas, o webhook é desativado" [C]. "No Header da sua requisição tem que ter o Content-Type = application/json, pois nosso content-type é nesse padrão (observação para plataformas próprias)" [C]. Nomes de campos de saída observados: `contact_name`, `contact_email`, `contact_phone` (Google Sheets via Make) [C]; exemplo de corpo com `deal_stage`, `deal_value`, `contact_doc`, `deal_status` ("OPEN"), `contact_duevalue`, `contact_data_de_vencimento` (Asaas via Pluga) [C].
9. **Dependências:** etapas e status da origem.
10. **Integrações:** BotConversa, Make (Google Sheets), n8n, Pluga (Asaas cobrança), Clint para Clint.
11. **Exceções:** "Caso essa opção não apareça para você, peça ajuda a nossa equipe de suporte através do chat" [C, 8129107], o que sugere liberação por conta ou plano [I].
12. **Limitações:** não há gatilho documentado para criação de contato, atividade, tag ou campo; o artigo 13918694 cita "atualização de dados" como evento, sem aparecer nas listas de gatilhos [C para a frase; NV para existência]. Sem autenticação documentada no envio.
13. **Evidências:** texto e capturas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/8106259-como-integrar-a-clint-com-o-botconversa-para-o-envio-de-mensagens (2025-02-26); https://ajuda.clint.digital/pt-BR/articles/8129107-como-atualizar-uma-planilha-do-google-sheets-enviando-dados-atraves-da-clint (2024-09-11); https://ajuda.clint.digital/pt-BR/articles/8857756-asaas-enviando-gatilho-para-criar-uma-nova-cobranca (2026-07-31); https://ajuda.clint.digital/pt-BR/articles/13918694-como-fazer-uma-nova-integracao-na-clint (2026-03-04).
15. **Aplicação no Studio Gestão:** quando o card da noiva entra em "Contrato fechado", enviar evento para gerar a cobrança do sinal e para criar o atendimento na agenda; quando a aluna do curso muda para "Ganho", liberar acesso na plataforma de aulas.
16. **Complexidade:** média (fila de envio, contagem de falhas, desativação automática, assinatura HMAC recomendada).
17. **Confiança:** alta.

#### INT-006 Webhook Clint para Clint (automação entre origens)
1. **Nome:** Webhook da Clint para a Clint.
2. **Módulo:** Integrações > Configurações de Webhooks.
3. **Objetivo:** usar um webhook de saída de uma origem como entrada em outra (ou na mesma) para criar, mover ou atualizar negócios.
4. **Problema que resolve:** passagem de venda para pós-venda/onboarding e movimentações automáticas sem automação nativa.
5. **Funcionamento [C]:** primeiro configura-se o "Receber Webhook" na origem destino; depois o "Enviar Webhook" na origem gatilho, colando o link. Cenário 1: "Negócio entrou na etapa" Fechado em "Compras em aberto" cria negócio em "Compras aprovadas". Cenário 2: na mesma origem, "Negócio mudou de status" para Ganho atualiza (ação Atualizar) e move para a última etapa ("Sucesso"). Também é possível mudar a origem do negócio.
6. **Fluxo operacional:** destino: Integrações > "+ Nova Integração" > "Webhook" > "Começar" > "Receber Webhook" > "Negócio" > "Criar ou atualizar" (ou "Atualizar") > nome > copiar link > mapeamento ("Contact_nomedocampo") > etapa, status, tag > "Salvar". Origem: "Enviar Webhook" > "Começar" > gatilho > nome > link > "Post" > mapeamento igual ao do recebimento > "Salvar" [C].
7. **Dados necessários:** campos de identificação; nomes iguais nas duas pontas ("Os nomes precisam estar iguais à coluna lateral direita") [C].
8. **Regras de negócio:** "Para integrações entre origens na Clint, o status do negócio sempre chegará como Aberto" [C, 6495685]; desativação após 3 falhas consecutivas [C].
9. **Dependências:** INT-002 e INT-005.
10. **Integrações:** interna.
11. **Exceções:** contradição entre "status sempre chegará como Aberto" e o cenário 2, que muda status/etapa via recebimento (ver C).
12. **Limitações:** sem automação nativa documentada neste grupo; o artigo usa webhook como substituto [I].
13. **Evidências:** texto, vídeo 9qLDAU9q0pY.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/7884105-como-configurar-um-webhook-da-clint-para-a-clint-para-atualizar-negocios (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/7967281-como-criar-webhook-da-clint-para-a-clint-a-partir-de-um-gatilho (2025-05-15).
15. **Aplicação no Studio Gestão:** ao ganhar a venda do pacote de noiva, criar automaticamente o card na origem "Produção do casamento" (prova, teste de penteado, dia da noiva). No Studio isso deve ser automação interna, não webhook.
16. **Complexidade:** baixa (se feito como automação interna).
17. **Confiança:** alta.

#### INT-007 Histórico de webhooks recebidos e reprocessamento
1. **Nome:** Aba "Históricos" nas Integrações da Origem.
2. **Módulo:** Integrações (configuração da origem).
3. **Objetivo:** ver, filtrar e analisar todos os webhooks recebidos e reprocessá-los.
4. **Problema que resolve:** diagnóstico de falhas de mapeamento e perda de eventos sem depender da ferramenta de origem.
5. **Funcionamento [C]:** tabela com colunas Data (data e hora de recebimento), Aplicativo (ícone do tipo: Webhook, ActiveCampaign, Elementor etc.), Nome da Integração, Status (Sucesso, Erro ou Pendente), Ativo (Sim/Não: se a integração estava ativa no momento do recebimento) e Ver detalhes (dados completos, reprocessar, copiar payload em JSON). Menu (⋯): Editar integração, Reprocessar webhook, Copiar payload. Contador de webhooks que muda com filtros. Filtros: Data, Status, Aplicativos; botão "Limpar filtros".
6. **Fluxo operacional:** Negócios > origem > três pontinhos > Configurações > aba Integrações > aba Históricos; atalho: Mais > Configurações > integração > três pontinhos > Históricos [C].
7. **Dados necessários:** nenhum.
8. **Regras de negócio:** histórico disponível "por até 3 meses após o recebimento" [C]. Reprocessar "executa novamente o processamento do webhook recebido", sem reenvio externo [C].
9. **Dependências:** integrações de entrada.
10. **Integrações:** todas de entrada.
11. **Exceções:** webhooks recebidos com integração inativa aparecem com Ativo = Não [C]; o que acontece com eles no processamento não é dito [NV].
12. **Limitações:** só cobre webhooks recebidos; histórico de webhooks enviados não é documentado [NV].
13. **Evidências:** texto e capturas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/13452350-historico-de-webhooks-nas-integracoes-da-origem (2026-01-21).
15. **Aplicação no Studio Gestão:** log de eventos recebidos (formulário, pagamento, agenda) com status e botão reprocessar após corrigir mapeamento; retenção de 90 dias é um bom padrão.
16. **Complexidade:** média (armazenar payload bruto, status por etapa de processamento, reexecução idempotente).
17. **Confiança:** alta.

#### INT-008 Investigação e reenvio de webhooks na plataforma de origem
1. **Nome:** Investigar e reenviar webhooks no checkout (Hotmart, Eduzz, Kiwify, DMG, Monetizze, Braip, PayT, Evermart).
2. **Módulo:** Integrações > Investigar e reenviar Webhooks.
3. **Objetivo:** confirmar se o checkout entregou o evento à Clint e reenviar.
4. **Problema que resolve:** negócio de compra que não apareceu no funil.
5. **Funcionamento [C]:** cada artigo aponta a tela de log da plataforma externa: Hotmart Ferramentas > Webhooks > aba histórico > reprocessar; Eduzz Webhook (orbita.eduzz.com/producer/webhook) > filtrar pela URL da Clint > Retorno HTTP 200 = sucesso; 400 ou 500 > "Tentar novamente" ou três pontos > "reenviar Webhook"; persistindo, suporte Eduzz; Kiwify Apps e Webhooks > três pontinhos > "Ver logs" > "Reenviar"; DMG Vendas > "Reenviar" > Webhook > "Enviar", conferir em "Auditoria"; Monetizze Vendas > Relatório > ID da transação > "Reenviar arquivos"; Braip Relatórios > Vendas > "Ver detalhes" > aba Postback > "Reenviar o postback"; PayT Ofertas e Produtos > Postbacks > lupa > código de resposta "200", senão reenviar. Evermart: "No caso de erro no envio do webhook, é necessário entrar em contato com o suporte da Evermart e solicitar o reenvio" [C].
6. **Fluxo operacional:** descrito acima.
7. **Dados necessários:** URL da integração Clint (para filtrar), ID da transação.
8. **Regras de negócio:** HTTP 200 indica sucesso; 400/500 indicam falha [C, Eduzz].
9. **Dependências:** acesso administrativo ao checkout.
10. **Integrações:** checkouts citados.
11. **Exceções:** Evermart sem autoatendimento.
12. **Limitações:** artigos de 2024-08, anteriores ao histórico interno da Clint (2026-01).
13. **Evidências:** texto e capturas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/9749576-como-investigar-e-reprocessar-o-webhook-na-hotmart (2024-08-16); https://ajuda.clint.digital/pt-BR/articles/9749496-como-investigar-e-reprocessar-o-webhook-na-eduzz (2024-08-16); https://ajuda.clint.digital/pt-BR/articles/9750263-como-investigar-e-reprocessar-o-webhook-na-kiwify (2024-08-16); https://ajuda.clint.digital/pt-BR/articles/9749606-como-investigar-e-reprocessar-o-webhook-na-dmg (2024-08-16); https://ajuda.clint.digital/pt-BR/articles/9749655-como-investigar-e-reprocessar-o-webhook-na-monetizze (2024-08-16); https://ajuda.clint.digital/pt-BR/articles/9749685-como-investigar-e-reprocessar-webhook-na-braip (2024-08-16); https://ajuda.clint.digital/pt-BR/articles/8627418-como-investigar-e-reprocessar-o-webhook-na-payt (2024-08-16); https://ajuda.clint.digital/pt-BR/articles/6708165-evermart-como-integrar-seu-checkout (2026-09-16).
15. **Aplicação no Studio Gestão:** manual interno de suporte para conferir Hotmart/Kiwify quando uma aluna do curso diz que pagou e não recebeu contato; o endpoint do Studio deve responder 200 rápido e processar em fila.
16. **Complexidade:** baixa (documentação; do lado do Studio, só responder códigos HTTP corretos).
17. **Confiança:** alta.

#### INT-009 Ferramentas de Checkout (integração nativa de checkout)
1. **Nome:** Mais > Ferramentas de Checkout.
2. **Módulo:** Integre seu Checkout.
3. **Objetivo:** ligar produto de plataforma de pagamento a um agrupador de origens, uma origem por evento de compra.
4. **Problema que resolve:** recuperação de vendas (carrinho, boleto/Pix, cartão recusado) e pós-venda sem montar webhooks um a um.
5. **Funcionamento [C]:** assistente em 4 passos: (1) selecionar eventos a receber; (2) informar código/ID do produto (vários, confirmando cada um com Enter na DMG); (3) configurações: manter dono, tag, permissões de usuários; (4) copiar URL da Clint e configurar webhook/postback na plataforma; voltar e clicar "Fiz o passo a passo. Finalizar". "O grupo com as origens serão criados conforme os eventos selecionados no primeiro passo" (Greenn), "O agrupador do produto será criado com as origens conforme os eventos selecionados" (GoExplosion), "as origens já estarão automaticamente criadas" (PayT) [C].
6. **Fluxo operacional:** Mais > Ferramentas de Checkout > ícone da plataforma > eventos > "Continuar" > produto > "Continuar" > configurações > "Continuar" > copiar URL > configurar na plataforma > "Fiz o passo a passo. Finalizar" [C]. Atualizar produtos: agrupador > três pontinhos > "Integração <Plataforma>" (ou "Integrações Checkout") > código do produto e/ou tag > "Atualizar" [C].
7. **Dados necessários:** código ou ID do produto (Hotmart também Hottok; XGrow "ID DO PLANO"; Eduzz V2 Access Token).
8. **Regras de negócio:** ver INT-010 e INT-011. Integrações de checkout nativas criam novo agrupador [C, 8265286].
9. **Dependências:** acesso de produtor/administrador no checkout ("Para que você consiga ter acesso a API do seu checkout, é necessário ter um acesso de administrador na conta") [C, 9992820].
10. **Integrações:** Hotmart, Eduzz, Kiwify, Monetizze, Braip, Evermart, Herospark, Greenn, TMB Educação, GoExplosion, Doppus, Hubla, Ticto, PayT, XGrow, Voomp, Digital Manager Guru (tabela A.2).
11. **Exceções:** XGrow: origens de Compras expiradas, Assinaturas em atraso e Assinaturas canceladas são criadas, "mas esses eventos não são enviados pelo XGrow" [C]. Herospark exige montar o corpo JSON manualmente por evento [C].
12. **Limitações:** plano exigido não documentado; artigo de recuperação de carrinho diz que "todo plano inclui agente de IA" [C, ver INT-016].
13. **Evidências:** texto, capturas, vídeos por plataforma.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/6359355-hotmart-como-integrar-seu-checkout (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/6928030-greenn-como-integrar-seu-checkout (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/7861254-goexplosion-como-integrar-seu-checkout (2024-09-12); https://ajuda.clint.digital/pt-BR/articles/9297870-payt-como-integrar-seu-checkout (2024-09-12); https://ajuda.clint.digital/pt-BR/articles/9558316-xgrow-como-integrar-seu-checkout (2025-02-06).
15. **Aplicação no Studio Gestão:** para cursos profissionais de maquiagem e mentorias vendidos em Hotmart/Kiwify/Eduzz, um "agrupador por produto" com origens Carrinho abandonado, Pix/boleto em aberto, Cartão recusado, Compra aprovada, Reembolso; para pacotes de noiva vendidos por link de pagamento próprio (Asaas, Stripe), a mesma estrutura.
16. **Complexidade:** alta (um adaptador por plataforma, normalização de eventos, criação automática de origens).
17. **Confiança:** alta.

#### INT-010 Regras de negócio dos eventos de checkout
1. **Nome:** Regras de negócios: integrações com plataformas de checkout.
2. **Módulo:** Integre seu Checkout > Configurações de Checkout.
3. **Objetivo:** definir o que acontece com o negócio anterior quando chega um novo evento do mesmo comprador.
4. **Problema que resolve:** duplicidade e cards "presos" em recuperação depois que o cliente pagou.
5. **Funcionamento [C]:** cada evento cria um negócio novo na origem do evento e o negócio anterior é arquivado, fechado/ganho ou fechado:
   - Abandono de carrinho → Compras aprovadas: anterior "Fechado e Ganho", novo em Compras aprovadas. → Compras em aberto: anterior arquivado, novo em Compras em aberto. → Cartão recusado: anterior arquivado, novo em Cartão recusado.
   - Compras em aberto (boleto ou Pix não pago) → Compras aprovadas: anterior Fechado e Ganho; → Compras expiradas: anterior arquivado.
   - Cartão recusado → Compras aprovadas: Fechado e Ganho; → Compras em aberto: arquivado.
   - Compras aprovadas → Pedido de reembolso: anterior "Fechado" (sem citar status), novo em Pedidos de reembolso.
   - Compras expiradas → Compras aprovadas: Fechado e Ganho; → Compras em aberto ou Cartão recusado: arquivado.
   - Pedidos de reembolso: reembolso concluído muda status para Perdido; → Compras aprovadas: Fechado e Ganho e novo em Compras aprovadas.
   - Assinaturas ativas (já pagou ao menos 1 parcela): cancelamento arquiva e cria em Assinaturas canceladas.
   - Assinaturas canceladas: pagamento → etapa Fechado, status Ganho; reembolso → Fechado e Perdido.
   - Assinaturas em atraso: pagamento → Fechado e Ganho.
   - Origem de pré-checkout criada manualmente dentro do agrupador (por exemplo origem de lançamento com formulário de captura) "também será impactada": o card é arquivado ou ganho conforme o evento e um novo card é criado na origem do evento.
6. **Fluxo operacional:** automático.
7. **Dados necessários:** identificação do comprador (e-mail/telefone) [I quanto à chave].
8. **Regras de negócio:** as listadas. Com a opção "considerar todos os produtos como um único produto", as regras valem entre produtos (cartão recusado no A + compra do B fecha o A como Ganho) [C].
9. **Dependências:** INT-009.
10. **Integrações:** checkouts nativos.
11. **Exceções:** reembolso não concluído mantém "compras aprovadas" como último evento [C].
12. **Limitações:** não diz qual chave liga os eventos ao mesmo comprador nem a janela de tempo [NV].
13. **Evidências:** tabelas no artigo.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/6560777-regras-de-negocios-integracoes-com-plataformas-de-checkout (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/18938513-a-clint-e-um-crm-com-ia-que-recupera-carrinho-abandonado-pelo-whatsapp (2026-12-08).
15. **Aplicação no Studio Gestão:** máquina de estados de pagamento do curso e do sinal do pacote de noiva: Pix gerado → "Aguardando pagamento"; pago → ganho e criação do card de onboarding/agendamento; expirado → recuperação por WhatsApp.
16. **Complexidade:** média (tabela de transições clara; cuidado com idempotência e ordem de chegada dos eventos).
17. **Confiança:** alta.

#### INT-011 Configurações adicionais do agrupador de checkout
1. **Nome:** Configurações adicionais e permissão de usuários do agrupador de checkout.
2. **Módulo:** Integre seu Checkout > Configurações de Checkout.
3. **Objetivo:** controlar dono, tags, unificação de produtos e visibilidade.
4. **Problema que resolve:** leads que voltam por outro evento caindo com outro vendedor; dificuldade de saber o produto de interesse; sigilo de carteira.
5. **Funcionamento [C]:** três caixas: (1) "Manter o dono do negócio nas origens desse agrupador" (variações do texto: "negócios que já possuem um dono recebam o mesmo dono automaticamente"; DMG e GoExplosion: "contatos que já possuem um dono em outro negócio [no mesmo agrupador] recebam o mesmo dono"); (2) "Inserir uma tag com o nome do produto em cada contato que chegar dessa integração"; (3) "considerar todos os produtos adicionados como um único produto". Também tag livre da integração. "Permissão de usuários": só os usuários selecionados veem o agrupador e suas origens; "se nenhum usuário for selecionado, não haverão restrições" [C].
6. **Fluxo operacional:** passo 3 do assistente ou agrupador > três pontinhos > "Integração <Plataforma>" / "Configurações do grupo" > "Integrações Checkout" [C].
7. **Dados necessários:** usuários.
8. **Regras de negócio:** recomendação: marcar caixas 1 e 2; marcar a 3 somente se os produtos forem variações de um produto "mãe" e a diferenciação não importar [C, 9992820].
9. **Dependências:** INT-009.
10. **Integrações:** checkouts nativos.
11. **Exceções:** não documentado.
12. **Limitações:** não documentado.
13. **Evidências:** texto.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/8052975-unificando-oportunidades-produtos-de-diferentes-plataformas-de-checkout-agrupados-com-eficiencia (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/9992820-como-integrar-mais-de-um-checkout-no-mesmo-agrupador (2024-10-14); https://ajuda.clint.digital/pt-BR/articles/6545166-digital-manager-guru-como-integrar-seu-checkout (2026-09-16).
15. **Aplicação no Studio Gestão:** manter a mesma consultora para a noiva que volta para comprar o pacote de madrinhas; tag automática com o nome do produto (curso de automaquiagem, curso profissional, mentoria); restringir carteira de mentoria a quem atende mentoria.
16. **Complexidade:** baixa.
17. **Confiança:** alta.

#### INT-012 Vários checkouts no mesmo agrupador e origens de eventos
1. **Nome:** Integrar mais de um checkout no mesmo agrupador; Origens de eventos de checkout.
2. **Módulo:** Integre seu Checkout > Configurações de Checkout.
3. **Objetivo:** centralizar a recuperação de vendas de produtos vendidos em várias plataformas numa origem por evento; recriar origens de evento excluídas.
4. **Problema que resolve:** mesmo curso vendido em Hotmart e Kiwify gerando funis separados.
5. **Funcionamento [C]:** agrupador > três pontinhos > "Integrações Checkout" > "+ Adicionar Checkout" > ícone do segundo checkout > API do checkout e código do produto > caixas de configuração > copiar código da integração > colar no checkout > "Fiz o passo a passo. Finalizar". Produtos diferenciados por tags. Origens de eventos: agrupador > integrações do checkout > "Ferramentas de checkout" > "Origens de eventos de checkout" > escolher eventos > "atualizar"; "Caso exclua alguma dessas origens, você pode voltar nessas configurações e as selecionar novamente".
6. **Fluxo operacional:** acima.
7. **Dados necessários:** API e código do produto.
8. **Regras de negócio:** integrar junto com checkout existente evita criar novo agrupador [C, 8265286].
9. **Dependências:** INT-009, INT-011.
10. **Integrações:** checkouts nativos.
11. **Exceções:** não documentado.
12. **Limitações:** acesso de administrador no checkout [C].
13. **Evidências:** texto.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/9992820-como-integrar-mais-de-um-checkout-no-mesmo-agrupador (2024-10-14); https://ajuda.clint.digital/pt-BR/articles/9585733-configure-suas-origens-de-eventos-de-checkout (2024-09-05); https://ajuda.clint.digital/pt-BR/articles/8052975-unificando-oportunidades-produtos-de-diferentes-plataformas-de-checkout-agrupados-com-eficiencia (2026-09-16).
15. **Aplicação no Studio Gestão:** um único funil "Recuperação de pagamento" para cursos vendidos por plataformas diferentes e para sinais de pacotes pagos por link.
16. **Complexidade:** média.
17. **Confiança:** alta.

#### INT-013 Importação retroativa de oportunidades do checkout
1. **Nome:** Importar contatos/oportunidades retroativos do checkout.
2. **Módulo:** Integre seu Checkout (Hotmart).
3. **Objetivo:** trazer eventos passados ao concluir a integração.
4. **Problema que resolve:** funil nasce vazio após integrar.
5. **Funcionamento [C]:** ao finalizar a integração, "Importar contatos retroativos do seu checkout"; escolher eventos e data; "Configure suas credenciais"; adicionar produto e tag opcional. Deduplicação: "a plataforma manterá apenas o contato na origem que foi feito o último evento".
6. **Fluxo operacional:** tela seguinte à finalização > botão acima > eventos e data > credenciais > produto/tag [C].
7. **Dados necessários:** credenciais da plataforma, produto, período.
8. **Regras de negócio:** apenas o último evento define a origem [C].
9. **Dependências:** INT-009.
10. **Integrações:** documentado para Hotmart; outras plataformas não documentadas [NV].
11. **Exceções:** não documentado.
12. **Limitações:** limite de período e volume não documentados.
13. **Evidências:** texto e vídeo QCTOorVoJ2g.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/6359355-hotmart-como-integrar-seu-checkout (2026-09-16).
15. **Aplicação no Studio Gestão:** ao ligar a plataforma de cursos, puxar alunas e compras dos últimos meses para iniciar campanhas de turma nova.
16. **Complexidade:** média (exige API de consulta da plataforma, não só webhook).
17. **Confiança:** média.

#### INT-014 Importação de dados antigos de checkout por planilha
1. **Nome:** Como importar dados antigos do checkout.
2. **Módulo:** Integre seu Checkout > Configurações de Checkout (usa importação de contatos).
3. **Objetivo:** distribuir histórico de vendas nas origens de evento quando não há importação retroativa.
4. **Problema que resolve:** migração de base de compradores.
5. **Funcionamento [C]:** planilhas separadas por evento; importar cada uma como CONTATO com uma TAG do evento; depois na aba Contatos, "mais filtros" pela tag (e "não possui" para excluir outras tags) e criar negócios em massa na origem correspondente, começando por compras aprovadas. Tag "Clientes" opcional por coluna ou no mapeamento.
6. **Fluxo operacional:** acima.
7. **Dados necessários:** planilhas por evento.
8. **Regras de negócio:** "Se o campo Tag não for mapeado e uma tag específica for adicionada a todos os contatos da planilha, todos eles receberão exclusivamente essa nova tag" [C]. "Clientes que já estavam no sistema podem ter apenas a tag adicionada" [C].
9. **Dependências:** INT-015, filtros de contatos, criação de negócios em massa (outro grupo).
10. **Integrações:** nenhuma.
11. **Exceções:** não documentado.
12. **Limitações:** não documentado.
13. **Evidências:** texto e vídeo X3_uRVqHFZQ.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/8792513-como-importar-dados-antigos-do-checkout (2025-02-04).
15. **Aplicação no Studio Gestão:** importar a lista histórica de noivas atendidas com tag "Cliente noiva 2025" para campanhas de madrinhas, aniversário de casamento e cursos.
16. **Complexidade:** baixa.
17. **Confiança:** alta.

#### INT-015 Importação de negócios por CSV (inclui migração de CRM)
1. **Nome:** Importação negócios CSV; Dono do negócio e Tags na importação; transferência de leads da Kommo e do Active.
2. **Módulo:** Integrações > Integre sua planilha / Importe seus dados de outra plataforma.
3. **Objetivo:** trazer bases e funis de outras ferramentas.
4. **Problema que resolve:** migração de CRM e importação de listas.
5. **Funcionamento [C]:** "Novo +" (ao lado do avatar) > "Importação negócios CSV" > "Importar agora" > arquivo no padrão do modelo `https://clint-hub.s3-sa-east-1.amazonaws.com/base_exemplo.csv` > mapeamento (com "+ Adicionar campo") > origem, tags, etapa e status > "Continuar" > prévia dos primeiros contatos > "Confirmar e Importar". Etapa pode vir no arquivo por nome ou posição, mapeada para "Etapa do funil". Dono: coluna com e-mail do usuário mapeada para "dono do negócio" (e-mails em Conta > Usuários). Tags: coluna com tags separadas por vírgula; tags inexistentes são criadas; tags existentes em Conta > Tags. Kommo: "Usuário responsável" vira "Dono do negócio" (preencher com e-mail antes), "Etapa do lead" vira "Etapa do funil".
6. **Fluxo operacional:** acima; acompanhamento em Avatar > Conta > "Importações" (artigos de 2024) ou Conta > "Ações em 2º plano" > "Importação/Exportação" (artigo de 2026-05) [C], com download do arquivo importado.
7. **Dados necessários:** CSV limpo.
8. **Regras de negócio [C]:** negócios sem dono na planilha ficam sem dono; regras de organização: se mais de um negócio tem a mesma organização, o nome da organização não muda mas os demais campos podem ser afetados; se a organização importada já existe, os demais campos são sobrescritos (exceto o nome); se o negócio não tiver organização vinculada, recebe a da importação.
9. **Dependências:** usuários, tags, campos, pipeline.
10. **Integrações:** exportações de Active Campaign, Green(n), Typeform, Kommo, CRM Active.
11. **Exceções:** Typeform: "Você não pode exportar respostas do construtor móvel" (regra do Typeform) [C].
12. **Limitações:** limites de linhas e tamanho não documentados neste grupo [NV].
13. **Evidências:** texto, vídeos Q6xF8aWKXvI e hjyHo6cCGcY.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/6581123-dono-do-negocio-e-tags-na-importacao (2022-09-22); https://ajuda.clint.digital/pt-BR/articles/9749416-como-exportar-meus-contatos-do-active-campaign (2024-09-26); https://ajuda.clint.digital/pt-BR/articles/9749538-como-exportar-meus-contatos-da-green (2024-08-16); https://ajuda.clint.digital/pt-BR/articles/9749556-como-exportar-meus-contatos-do-typeform (2026-05-05); https://ajuda.clint.digital/pt-BR/articles/9917138-como-transferir-seus-leads-da-kommo-para-a-clint (2024-09-26); https://ajuda.clint.digital/pt-BR/articles/9925550-como-transferir-seus-leads-do-active-para-a-clint (2024-09-26).
15. **Aplicação no Studio Gestão:** importar a planilha atual de noivas com data do casamento, maquiadora responsável (dono) e tags de serviço; fila de importações com status e arquivo baixável.
16. **Complexidade:** média.
17. **Confiança:** alta.

#### INT-016 Recuperação de carrinho abandonado com agente de IA no WhatsApp
1. **Nome:** Recuperação de carrinho abandonado pelo WhatsApp e Instagram com agente de IA.
2. **Módulo:** Integre seu Checkout + Agentes de IA + WhatsApp Oficial.
3. **Objetivo:** transformar cada carrinho/Pix/boleto/cartão recusado em negócio e conduzir conversa até o pagamento.
4. **Problema que resolve:** lembrete genérico de loja que não responde dúvidas; atendimento fora do horário.
5. **Funcionamento [C]:** quatro etapas: (1) a loja ou checkout integrado avisa a Clint e o carrinho entra na "origem de abandono de carrinho"; (2) uma automação manda a mensagem "na primeira hora" com produto, link do carrinho e espaço para dúvidas; (3) o agente de IA responde frete, prazo e pagamento a qualquer hora e chama uma pessoa quando necessário; (4) pago, o negócio é marcado como ganho e entra nos indicadores de carrinhos recuperados. Retomada "no intervalo que a loja define" (exemplo 1h, 24h, 72h), "a contagem pode pausar fora do horário de atendimento", última tentativa pode trazer condição (frete grátis até uma data). Primeira mensagem pela API oficial, "como modelo aprovado pela Meta, para quem deu opt-in no checkout".
6. **Fluxo operacional:** não detalhado (artigo de posicionamento).
7. **Dados necessários:** opt-in do cliente no checkout; modelo aprovado.
8. **Regras de negócio [C]:** agente de IA "cobrado por consumo, com teto de gasto diário e mensal"; ao atingir o teto, aviso por e-mail e o agente pausa até o período virar. "O Pro vem com 2 agentes e o Max com 4"; teste grátis de 7 dias sem cartão. Clint "BSP Select da Meta". Instagram Direct "incluso e ilimitado em todos os planos". Afirmação comercial: "42% das conversas respondidas por atendentes começam fora do horário de atendimento".
9. **Dependências:** WhatsApp Oficial, agentes de IA, automações, indicadores, Aura (IA de consulta).
10. **Integrações:** lojas Shopify, Nuvemshop, Tray, WooCommerce, VTEX, Loja Integrada, Yampi, Bling; checkouts Hotmart, Kiwify, Eduzz, Monetizze, Braip, Hubla, Greenn, Ticto, PayT, Digital Manager Guru [C]. Eventos de conversão enviados para Meta e Google [C].
11. **Exceções:** não documentado.
12. **Limitações:** a maior parte das lojas citadas não tem artigo neste grupo; WooCommerce e Yampi aparecem só como webhook genérico (ver C).
13. **Evidências:** texto comercial com cases (Tucuju, Faculdade Mar Atlântico), links para blog useclint.com.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/18938513-a-clint-e-um-crm-com-ia-que-recupera-carrinho-abandonado-pelo-whatsapp (2026-12-08).
15. **Aplicação no Studio Gestão:** recuperação de Pix do curso e do sinal do pacote de noiva: mensagem por modelo aprovado na primeira hora, IA responde dúvidas sobre datas de turma, deslocamento para o local do casamento e parcelamento, retomadas em 24h e 72h, pausa fora do horário do estúdio, teto de gasto do agente.
16. **Complexidade:** alta (WhatsApp oficial com modelos, cadência com pausa por horário, agente de IA, métrica de recuperação).
17. **Confiança:** média (texto de marketing, sem passo a passo).

#### INT-017 Planilhas Google Sheets (distribuição, envio e recebimento via Make)
1. **Nome:** Distribuição de negócios com Google Sheets; atualizar planilha com dados da Clint; receber dados de planilha.
2. **Módulo:** Integrações > Integre sua planilha.
3. **Objetivo:** usar planilha como origem, destino ou ferramenta de rodízio.
4. **Problema que resolve:** bases recebidas com frequência; compartilhamento com colaboradores; distribuição equilibrada entre vendedores.
5. **Funcionamento [C]:** Distribuição: na planilha de dados criar colunas "Index" (numeração) e "Dono"; em aba "vendedores" colunas "inicio", "fim", "dono"; range = total de oportunidades / número de vendedores; inicio 1, fim = início + range (travar o range); PROCV para trazer o e-mail do vendedor; exportar CSV e mapear "Dono" para "dono do negócio". Envio: Make "Create a new scenario" > "Webhooks" > "Custom webhook" > "Create a webhook" > copiar URL; na Clint Mais > Integrações > Webhook > "Enviar Webhook" > gatilho > POST > URL do Make > mapeamento > "Salvar"; no Make módulo Google Sheets "Adicionar uma linha", conexão, "Select by path", "My Drive", planilha e aba, arrastar `contact_name`, `contact_email`, `contact_phone`. Recebimento: Clint Receber Webhook "Criar e atualizar"; Make Google Sheets "Watch new rows" com títulos A1:Z1; HTTP "Make a request" POST, Raw, JSON `[{"nome":"3.nome","email":"3.email","telefone":"3.telefone"}]`; na Clint identificadores "nome", "telefone", "email"; etapa "Reunião", status "Aberto"; teste inserindo linha.
6. **Fluxo operacional:** acima.
7. **Dados necessários:** planilha com cabeçalhos; conta Make.
8. **Regras de negócio:** nomes dos campos no mapeamento devem ser iguais aos títulos da planilha [C].
9. **Dependências:** Make; INT-002/INT-005.
10. **Integrações:** Google Sheets, Make.
11. **Exceções:** "Enviar Webhook" pode não aparecer; pedir ao suporte [C].
12. **Limitações:** não há integração nativa com Google Sheets documentada [I].
13. **Evidências:** texto e vídeo.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/7065421-como-fazer-distribuicao-de-negocios-com-o-google-sheets (2024-09-12); https://ajuda.clint.digital/pt-BR/articles/8129107-como-atualizar-uma-planilha-do-google-sheets-enviando-dados-atraves-da-clint (2024-09-11); https://ajuda.clint.digital/pt-BR/articles/8129645-como-receber-dados-de-uma-planilha-do-google-sheets-por-integracao-com-a-clint (2025-05-28).
15. **Aplicação no Studio Gestão:** rodízio de leads de noiva entre maquiadoras deve ser nativo (roleta), não por PROCV; exportação para planilha útil para a assessora de casamento acompanhar a lista de madrinhas.
16. **Complexidade:** baixa.
17. **Confiança:** alta.

#### INT-018 Formulários e captura de leads (padrão geral)
1. **Nome:** Integração de formulários e páginas de captura (Elementor, Typeform, RD Station, GreatPages, Lead Lovers, Respondi, Yay Forms, Quill Forms, Forms.app, Google Forms, Tally, Builderall, Wix, Facebook Lead Ads).
2. **Módulo:** Integrações > Integre seu formulário / Integre sua ferramenta de captura de leads.
3. **Objetivo:** cada envio de formulário criar ou atualizar negócio com respostas e UTMs.
4. **Problema que resolve:** lead que preenche formulário e fica fora do funil.
5. **Funcionamento [C]:** maioria por "Receber Webhook" com Negócio > Criar ou atualizar, mapeamento das chaves do formulário, tag, etapa e status. Alguns aparecem como opção própria no assistente (Elementor, GreatPages, Lead Lovers, Typeform, Facebook Lead Ads, Active Campaign, Manychat). Facebook Lead Ads é conexão por login: conectar Facebook > página > formulário > mapear (com "Adicionar campo") > "Salvar"; formulários integrados aparecem na aba Integrações; finalizar no Facebook em Integrações > Leads Access > CRMs > adicionar Clint. Typeform usa token pessoal e seleção do formulário. Elementor permite UTMs por campo oculto (Type hidden, Label utm_source, Default Value "Request parameter", type Get, parâmetro utm_source). Qualificação por resposta: Make com "Router" e filtros ("igual a" / "Não é igual a") enviando para URLs de origens diferentes.
6. **Fluxo operacional:** ver tabela A.3.
7. **Dados necessários:** nome, e-mail e/ou telefone; IDs dos campos.
8. **Regras de negócio:** correspondência exata de nomes; RD Station: telefone `personal_phone`, celular `mobile_phone`, nome `name`; gatilhos Conversão ou Oportunidade [C].
9. **Dependências:** INT-002, INT-003.
10. **Integrações:** listadas.
11. **Exceções:** Google Forms via Make: teste aguardando 1 minuto [C]; Typeform: token expirado exige novo token (link para artigo 9655500) [C].
12. **Limitações:** Facebook Lead Ads com passos apenas em capturas; requisitos de permissão na página não documentados [NV].
13. **Evidências:** textos, capturas, vídeos.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/6424907-como-integrar-o-facebook-leads-com-a-clint (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/6495688-como-integrar-o-elementor-com-a-clint (2025-06-02); https://ajuda.clint.digital/pt-BR/articles/6864251-como-integrar-o-typeform-com-a-clint (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/9497160-como-integrar-formulario-elementor-qualificando-as-respostas-com-make (2024-06-19); demais na tabela A.3.
15. **Aplicação no Studio Gestão:** formulário de orçamento de noiva (data, local, número de madrinhas, tipo de pele, referência de maquiagem) com UTM do anúncio; roteamento por resposta: "noiva" para origem Noivas, "curso" para origem Cursos; Facebook Lead Ads para campanhas de temporada de casamentos.
16. **Complexidade:** média.
17. **Confiança:** alta.

#### INT-019 Agendamento (Calendly, YouCanBookMe)
1. **Nome:** Integração de ferramentas de agendamento.
2. **Módulo:** Integrações > Integre sua ferramenta de agendamento.
3. **Objetivo:** levar o negócio para a etapa de reunião e definir dono quando o lead agenda.
4. **Problema que resolve:** agendamento externo sem reflexo no funil.
5. **Funcionamento [C]:** não há conector direto documentado: (a) Calendly via Active Campaign (Active conectado ao Calendly; mapear "Assigned to" do Calendly para campo "Dono do negocio" do Active; condições Se/Então por dono; ação "Atualizar um Contato" com e-mail do vendedor e "etapa do funil"; ação Webhook para a Clint; na Clint integração Active Campaign com Negócio > Criar ou atualizar, URL e chave da API, mapear Etapa do Funil e Dono do Negócio, escolher etapa de criação e de atualização); (b) Calendly via Make (Watch events; JSON `name`, `email`, `text_reminder_number`; etapa "Reunião", status "aberto"; distribuição aleatória com evento do tipo RODIZIO no Calendly com participantes); (c) YouCanBookMe: Edit settings > Notifications > "After new booking made" > + Webhook > POST; campos `startsAt`, `endsAt`, `timeZone`, `firstName`, `email`; tag e etapa específica.
6. **Fluxo operacional:** acima.
7. **Dados necessários:** e-mail, telefone (Calendly `text_reminder_number`), datas.
8. **Regras de negócio:** Calendly via Active exige Calendly Professional, Teams ou Enterprise e Active em qualquer plano [C]. Nome da etapa exato [C].
9. **Dependências:** Active Campaign ou Make.
10. **Integrações:** Calendly, YouCanBookMe, Active Campaign, Make, Zapier (exemplo com Calendly).
11. **Exceções:** para mais de um dono, encadear condições no ramo "não" [C].
12. **Limitações:** data do agendamento não vira atividade/compromisso na Clint pelo que está documentado [NV].
13. **Evidências:** texto e capturas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/7036703-como-integrar-o-calendly-com-a-clint-atraves-do-active-campaign (2025-04-14); https://ajuda.clint.digital/pt-BR/articles/7908691-como-integrar-o-calendly-via-make-com-a-clint (2024-09-09); https://ajuda.clint.digital/pt-BR/articles/8180022-como-integrar-o-youcanbookme-na-clint (2024-09-09).
15. **Aplicação no Studio Gestão:** agenda própria do Studio é central (prova de maquiagem, dia da noiva, aulas); usar o modelo YouCanBookMe (startsAt, endsAt, timeZone) como contrato mínimo de evento de agendamento e criar compromisso real, não só mover etapa.
16. **Complexidade:** média.
17. **Confiança:** alta.

#### INT-020 Ferramentas de automação de mensagens (bots e WhatsApp de terceiros)
1. **Nome:** BotConversa, Manychat, Digisac, Typebot, Devzapp, Wati, NicoChat, SellFlux, Dispara Aí, PlugLead, Sendflow, Tintim.
2. **Módulo:** Integrações > Integre sua ferramenta de automação de mensagens / via Webhook.
3. **Objetivo:** criar negócio a partir de conversas e disparar fluxos de mensagem a partir do funil.
4. **Problema que resolve:** leads de chatbot fora do CRM; disparo automático ao mudar etapa.
5. **Funcionamento [C]:** entrada: o bot faz requisição externa POST para a URL de "Receber Webhook". Ida e volta (BotConversa): Enviar Webhook "Entrou na etapa" Base > BotConversa envia mensagem; quando o contato responde, o BotConversa chama Receber Webhook com ação Atualizar que move para "Prospecção". Manychat: ação "Fazer uma consulta externa", Post, "Corpo" > "+ Adicionar Full Contact Data"; Instagram envia automaticamente apenas nome e @, demais dados precisam ser coletados com "Coleta de Dados"; recomendado tipo de resposta "Texto". NicoChat usa corpo `x-www-form-urlencoded`. Devzapp direto não permite "tageamento automático"; via Active Campaign permite. Tintim: quatro gatilhos de envio; usar URLs diferentes por gatilho.
6. **Fluxo operacional:** ver tabela A.4.
7. **Dados necessários:** telefone (chave principal em bots de WhatsApp).
8. **Regras de negócio:** BotConversa requer "Modo Teste" ativado para capturar a primeira amostra e depois desativado [C]. SellFlux: cada gatilho reposiciona o lead na etapa/status configurados [C].
9. **Dependências:** INT-002, INT-005.
10. **Integrações:** listadas.
11. **Exceções:** Devzapp: campo "Name" vem com nome escolhido pelo usuário no WhatsApp [C].
12. **Limitações:** não documentado.
13. **Evidências:** texto, vídeos F3s1749L_x8, U6WFkUfTaNA.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/10226433-como-integrar-a-clint-com-o-botconversa-para-atualizar-negocios (2025-02-26); https://ajuda.clint.digital/pt-BR/articles/8106259-como-integrar-a-clint-com-o-botconversa-para-o-envio-de-mensagens (2025-02-26); https://ajuda.clint.digital/pt-BR/articles/6622986-como-integrar-o-manychat-com-a-clint (2026-09-16); demais na tabela A.4.
15. **Aplicação no Studio Gestão:** palavra-chave "NOIVA" no Instagram abre fluxo que pergunta data e local e cria o card; para o Studio, a mensageria deve ser nativa (WhatsApp oficial e Instagram), com o padrão "etapa dispara mensagem, resposta move etapa".
16. **Complexidade:** média.
17. **Confiança:** alta.

#### INT-021 Plataformas de automação (Zapier, Make, n8n, Pluga)
1. **Nome:** Integração via Zapier, Make, n8n e Pluga.
2. **Módulo:** Integrações > Integre sua ferramenta via Webhook.
3. **Objetivo:** conectar ferramentas sem webhook próprio ou aplicar lógica intermediária.
4. **Problema que resolve:** ferramentas sem integração; filtros e roteamento.
5. **Funcionamento [C]:** Zapier: ação "Webhooks by Zapier", evento POST, URL da Clint, "Payload Type Json", campos em "Data". Make: módulo HTTP "Make a request", POST, Body type Raw, Content type "JSON (application/json)", corpo JSON com variáveis arrastadas; cenário salvo e ativado; com o Make aberto só processa em "RUN ONCE"; agendar "On demand" (ClickSend). n8n envio: Enviar Webhook com URL do nó Webhook; testar com "Listen For Test Event" (dados em "body"); depois trocar para "Production URL" em Integrações > Editar. n8n recebimento: nó HTTP, POST, "Add Parameter". Pluga: automação com "Pluga Webhooks" > "Enviar uma mensagem via Pluga Webhooks", "Nome da Ferramenta" Clint, POST, chaves/valores; Pluga tem "Histórico (LOG)".
6. **Fluxo operacional:** acima.
7. **Dados necessários:** URL da Clint; conta na plataforma.
8. **Regras de negócio:** JSON sem vírgula final; nomes iguais aos mapeados [C].
9. **Dependências:** INT-002, INT-005.
10. **Integrações:** Zapier, Make, n8n, Pluga; via eles Google Forms, Tally, Mailchimp, ClickSend, Typebot, Calendly, Google Sheets, Asaas.
11. **Exceções:** URL de teste do n8n deve ser trocada pela de produção [C].
12. **Limitações:** não há app oficial da Clint no Zapier/Make documentado; sempre via HTTP genérico [I].
13. **Evidências:** texto e vídeos -6Ed8V-lZd4, XdVPfqROiV4.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/8653427-como-integrar-a-zapier-com-a-clint (2025-05-23); https://ajuda.clint.digital/pt-BR/articles/8637936-como-integrar-a-n8n-com-a-clint (2024-09-05); https://ajuda.clint.digital/pt-BR/articles/9527602-como-integrar-a-clicksend-via-make-com-a-clint (2024-09-05); https://ajuda.clint.digital/pt-BR/articles/8174683-asaas-como-integrar-seu-checkout-via-pluga (2025-02-21).
15. **Aplicação no Studio Gestão:** oferecer webhook de entrada e saída compatível com Make/n8n desde o início, para a equipe ligar ferramentas pontuais sem desenvolvimento.
16. **Complexidade:** baixa (no Studio, basta ter webhooks genéricos bem documentados).
17. **Confiança:** alta.

#### INT-022 Plataformas de cursos e webinar (progresso de aluno)
1. **Nome:** Cademí, GoKursos, Nutror, Hotwebinar.
2. **Módulo:** Integrações > Integre sua ferramenta via Webhook.
3. **Objetivo:** acompanhar no funil o progresso de alunos e o comportamento em webinário.
4. **Problema que resolve:** follow-up de aluno que parou o curso; qualificação por tempo de webinar.
5. **Funcionamento [C]:** Cademí: evento `usuario.progresso` com porcentagem escolhida e produto; mapeamento `event.usuario.xxxx` e `event.produto.xxxx` (ex.: `event.produto.nome`); uma etapa por faixa de conclusão. GoKursos: `student_email`, `student_phone`, `course_name`, `progress`, `last_view`, possível mapear para tags. Nutror: configuração em integrations.eduzz.com/webhook/configs, "Secret" não precisa mexer, webhook vem inativo e é ativado com teste; `data.learner.*`, `data.course.*`, `data.lesson.*`. Hotwebinar: gatilhos Acessou, Permaneceu pelo menos, Abandonou antes de, Estava no pitch, Estava na oferta, Clicou no botão da oferta, Não assistiu a oferta; etapa enviada como número; etapas sugeridas Inscritos, Acessou, > 5 minutos, Não assistiu oferta, Estava na oferta, Clicou na oferta, Negociação, Venda realizada.
6. **Fluxo operacional:** Receber Webhook por evento.
7. **Dados necessários:** e-mail/telefone do aluno.
8. **Regras de negócio:** Cademí: "Após o primeiro webhook criado, todos os outros ... devem ser criados como atualizar negocio, somente, pois se não, ele irá duplicar os negócios" [C]. Nutror: um webhook por gatilho que deve mudar etapa; cuidado com eventos repetidos como "Aluno iniciou uma Aula" [C].
9. **Dependências:** INT-002, INT-004.
10. **Integrações:** listadas.
11. **Exceções:** ver regras.
12. **Limitações:** não documentado.
13. **Evidências:** texto, vídeos zBjXUNFwRfc, X545Md-d9A4.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/8557796-como-integrar-a-cademi-com-a-clint (2024-09-05); https://ajuda.clint.digital/pt-BR/articles/8568653-como-utilizar-a-integracao-da-gokursos-para-acompanhar-a-jornada-do-seu-aluno (2023-11-08); https://ajuda.clint.digital/pt-BR/articles/8570588-como-integrar-a-nutror-com-a-clint (2026-07-31); https://ajuda.clint.digital/pt-BR/articles/10012104-como-integrar-o-hotwebinar-com-a-clint (2024-10-18).
15. **Aplicação no Studio Gestão:** pipeline de alunas do curso profissional por progresso (0, 25, 50, 75, 100%) para oferecer mentoria ou kit de pincéis; aula aberta online com etapas por comportamento.
16. **Complexidade:** média.
17. **Confiança:** alta.

#### INT-023 Geração de cobrança no Asaas a partir de gatilho
1. **Nome:** Asaas: enviando gatilho para criar uma nova cobrança.
2. **Módulo:** Integrações > Integre sua ferramenta via Webhook (saída).
3. **Objetivo:** criar cobrança no Asaas quando o negócio atinge uma etapa.
4. **Problema que resolve:** emissão manual de boleto/Pix após fechamento.
5. **Funcionamento [C]:** Pluga "Criar automação" > Asaas > filtro "Pluga webhooks" > "Quando o Pluga Webhooks receber uma notificação da sua ferramenta, gerar uma cobrança no Asaas" > "Fazer essa automação" > chave de API do Asaas (Asaas > Integrações) > copiar URL do Pluga. Na Clint: webhook de saída com gatilho (exemplo: entrar na etapa "fechado"), URL do Pluga. Campos obrigatórios além dos padrão: Data de vencimento, Documento, Valor (criar se não existirem). No Pluga, "Modelo de envio dos dados para notificação" recebe JSON de exemplo e depois mapeia com "Inserir infos do webhook". Teste em "Minhas automações" > "Histórico (LOG)".
6. **Fluxo operacional:** acima.
7. **Dados necessários:** documento (CPF/CNPJ), valor, data de vencimento.
8. **Regras de negócio:** exemplo de payload de saída: `{"deal_stage":"Conexão","deal_value":50,"contact_doc":"12515178626","deal_status":"OPEN","contact_name":"...","contact_email":"...","contact_phone":"+5537991686772","contact_duevalue":"25/01/2024","contact_data_de_vencimento":"25/01/2024"}` [C]. Telefone em E.164 com +55; datas dd/mm/aaaa; status em inglês maiúsculo [C no exemplo; I como regra geral].
9. **Dependências:** INT-005, campos personalizados.
10. **Integrações:** Pluga, Asaas.
11. **Exceções:** não documentado.
12. **Limitações:** depende de terceiro (Pluga).
13. **Evidências:** texto e vídeo 7dyGEzAXkVI.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/8857756-asaas-enviando-gatilho-para-criar-uma-nova-cobranca (2026-07-31).
15. **Aplicação no Studio Gestão:** ao mover a noiva para "Contrato assinado", gerar cobrança do sinal (por exemplo 30%) e das parcelas do pacote; no Studio, nativo no módulo financeiro.
16. **Complexidade:** média.
17. **Confiança:** alta.

### A.2 Tabela compacta: checkouts e meios de pagamento

Tipo: **Nativa** = aparece em Mais > Ferramentas de Checkout com assistente de produto e criação de agrupador; **Webhook** = usa Receber Webhook genérico; **Via terceiro** = Pluga/Make.

| ID | Integração | Tipo | Como conecta | Eventos recebidos (documentados) | O que cria ou atualiza na Clint | URL (atualizado em) |
|---|---|---|---|---|---|---|
| INT-T01 | Hotmart | Nativa | Hottok (Ferramentas > Ver todas > Webhook > aba Autenticação) + ID do produto (Produtos > Meus Produtos > Sou Produtor); webhook na Hotmart "Cadastrar Webhook", campo "URL para envio de dados", **versão 2.0**, eventos "Todos" | Eventos escolhidos no passo 1 (lista em imagem) | Agrupador e origens por evento; negócios por evento; importação retroativa | https://ajuda.clint.digital/pt-BR/articles/6359355-hotmart-como-integrar-seu-checkout (2026-09-16) |
| INT-T02 | Eduzz V2 | Nativa | Access Token de aplicativo criado em console.eduzz.com com escopos myeduzz_products_read, myeduzz_subscriptions_read, myeduzz_sales_read, webhook_read, webhook_write; produtor principal (não co-produtor); Clint configura webhook "automaticamente" | Carrinho abandonado, cobranças em atraso, protestos e chargebacks, reembolsos, assinaturas criadas e canceladas, além das compras | Agrupador; produtos e variações (order bump, upsell, filhos) puxados automaticamente; assinatura digital verificada | https://ajuda.clint.digital/pt-BR/articles/14785197-eduzz-como-integrar-seu-checkout (2026-06-23) |
| INT-T03 | Eduzz V1 (legado) | Nativa (versão antiga) | Public Key + API Key + link de webhook no painel Eduzz (orbita.eduzz.com/producer/webhook), produtos específicos, forma de envio JSON, "Validar URL" | Eventos Eduzz; "abandono de carrinho / fatura" alterar uma vez | Negócios por evento | https://ajuda.clint.digital/pt-BR/articles/9190227-como-adicionar-um-produto-no-webhook-da-eduzz (2024-04-16) |
| INT-T04 | Kiwify | Nativa | Código do produto; Kiwify Apps > Webhooks > Criar webhook (produto e eventos) | Escolhidos no passo 1 | Agrupador e origens por evento | https://ajuda.clint.digital/pt-BR/articles/6695097-kiwify-como-integrar-seu-checkout (2026-09-16) |
| INT-T05 | Monetizze | Nativa | Código do produto; Ferramentas > Postback, Tipo "Postback (server to server)" | Escolhidos | Agrupador e origens | https://ajuda.clint.digital/pt-BR/articles/6695158-monetizze-como-integrar-seu-checkout (2026-09-16) |
| INT-T06 | Braip | Nativa | Código (Produtos > Meus produtos); Ferramentas > Postback > + Nova configuração, método POST | Escolhidos | Agrupador e origens | https://ajuda.clint.digital/pt-BR/articles/6708076-braip-como-integrar-seu-checkout (2026-09-16) |
| INT-T07 | Evermart | Nativa | ID do produto (Meus Produtos); Integrações > Webhooks > Adicionar | Escolhidos | Agrupador e origens; reenvio só via suporte Evermart | https://ajuda.clint.digital/pt-BR/articles/6708165-evermart-como-integrar-seu-checkout (2026-09-16) |
| INT-T08 | Herospark | Nativa (com corpo manual) | Código do produto na URL; Piloto automático > Usar modelo de automação > "Gerar um Webhook"; POST; header Content-type: application/json; corpo JSON fixo com campo `event` | PURCHASE_CANCELED, PURCHASE_BILLET_PRINTED, PURCHASE_APPROVED, PURCHASE_PROTEST, PURCHASE_REFUNDED, PURCHASE_CHARGEBACK, PURCHASE_EXPIRED, PURCHASE_DELAYED, PURCHASE_OUT_OF_SHOPPING_CART, SUBSCRIPTION_CANCELED | Agrupador e origens; um webhook por evento | https://ajuda.clint.digital/pt-BR/articles/6752091-herospark-como-integrar-seu-checkout (2026-09-16) |
| INT-T09 | Greenn | Nativa | ID do produto (últimos números da URL de edição); no produto "Conteúdo e Sistema Externo" > Webhook > "Criar Liberação"; listados em "Listagem de Entregas" | Escolhidos | Grupo com origens conforme eventos | https://ajuda.clint.digital/pt-BR/articles/6928030-greenn-como-integrar-seu-checkout (2026-09-16) |
| INT-T10 | TMB Educação | Nativa | ID do produto; Configurações > Integrações: três webhooks com a mesma URL: "Webhook Financeiro", "webhook de recorrência", "webhook etapas do checkout", ativar status | Financeiro, recorrência, etapas do checkout | Agrupador e origens | https://ajuda.clint.digital/pt-BR/articles/7845726-tmb-educacao-como-integrar-seu-checkout (2026-09-16) |
| INT-T11 | GoExplosion | Nativa | ID do produto; na GoExplosion Ferramentas > opção "Clint" > Integrar > "+ Configurar novo webhook" | Escolhidos | Agrupador com origens conforme eventos | https://ajuda.clint.digital/pt-BR/articles/7861254-goexplosion-como-integrar-seu-checkout (2024-09-12) |
| INT-T12 | Doppus | Nativa | ID sem "#" (Produtos > Meus Produtos); Doppus Aplicativos > Clint > nova integração | Escolhidos | Agrupador e origens | https://ajuda.clint.digital/pt-BR/articles/7947744-doppus-como-integrar-seu-checkout (2024-09-12) |
| INT-T13 | Hubla | Nativa | Código do produto; Integrações > Webhooks > Configurar > "Adicionar Regra" (Nome, URL, Produtos, Eventos) | Todos os eventos com sufixo "(V2)", exceto abandono de carrinho | Agrupador e origens | https://ajuda.clint.digital/pt-BR/articles/9511972-hubla-como-integrar-seu-checkout (2024-09-12) |
| INT-T14 | Hubla (webhook) | Webhook | Receber Webhook; Hubla Integrações > Webhooks > Ativar integração > Adicionar regra > Criar regra | Cenários escolhidos na regra | Contato ou negócio conforme ação | https://ajuda.clint.digital/pt-BR/articles/9336410-como-integrar-a-hubla-por-webhook-com-a-clint (2024-09-05) |
| INT-T15 | Ticto | Nativa | Código/ID do produto; Ticto "Tictools" > "Webhook" | Escolhidos | Agrupador e origens | https://ajuda.clint.digital/pt-BR/articles/8685534-ticto-como-integrar-seu-checkout (2024-09-25) |
| INT-T16 | PayT | Nativa | Código do produto (Ofertas & Produtos > Produtos); Postback para vendas e outro para recorrência; "teste a URL" | Escolhidos | Origens criadas automaticamente | https://ajuda.clint.digital/pt-BR/articles/9297870-payt-como-integrar-seu-checkout (2024-09-12) |
| INT-T17 | PayT (webhook) | Webhook | Postbacks > Cadastrar; Produto "Todos os Produtos"; Tipo "PayT V1"; uma integração por evento | Aguardando pagamento; Cancelada; Abandono de Checkout; Finalizada/Aprovada; Cancelada - Chargeback; Status de Entrega Atualizado; Faturada; Cancelada - Reembolsada | Negócios por origem criada manualmente; integração extra "Atualizar" em Recuperação de vendas para Fechado/Ganho | https://ajuda.clint.digital/pt-BR/articles/8618630-como-integrar-a-payt-via-webhook-com-a-clint (2024-09-05) |
| INT-T18 | XGrow | Nativa | "ID DO PLANO"; Recursos > Integrações > Webhook > Conectar; "Visualizar ações" > "+ Nova ação" por evento | Escolhidos; Compras expiradas, Assinaturas em atraso e Assinaturas canceladas não são enviados | Agrupador e origens | https://ajuda.clint.digital/pt-BR/articles/9558316-xgrow-como-integrar-seu-checkout (2025-02-06) |
| INT-T19 | Voomp | Nativa | Registro do produto; Voomp Produtos > Editar produto > Entregas > adicionar entregas > Sistemas externos > Webhook > "criar liberação" | Eventos e tipos de venda escolhidos | Agrupador e origens | https://ajuda.clint.digital/pt-BR/articles/8196010-voomp-como-integrar-seu-checkout (2024-09-12) |
| INT-T20 | Digital Manager Guru (DMG) | Nativa | Códigos de produto (Enter para cada); Configurações > card Webhook > tipo Venda ou Assinatura > "+" > status e filtro por produto > ativo > "Enviar" | Status escolhidos | Agrupador e origens | https://ajuda.clint.digital/pt-BR/articles/6545166-digital-manager-guru-como-integrar-seu-checkout (2026-09-16) |
| INT-T21 | Stripe | Webhook | Receber Webhook (Negócio > Criar ou atualizar, escolha de origem); Stripe Workbench > Webhooks > "+ Adicionar destino" > "Sua versão atual" > eventos > "Endpoint webhook" > "Criar destino" | Eventos escolhidos; cada evento envia informação específica | Negócio na etapa/status configurados; Stripe mostra datas de entrega e tempo de resposta | https://ajuda.clint.digital/pt-BR/articles/10508765-stripe-como-integrar-seu-checkout (2025-02-04) |
| INT-T22 | PrincipiaPay | Webhook | Receber Webhook; PrincipiaPay Configurações > Integrações > Webhooks > "+ Criar webhook" (exige admin); teste "Teste de configuração" > "Enviar teste" cria negócio "John Doe" | Um tipo por webhook (ex.: Compras expiradas, Cartão recusado, Abandono de carrinho) | Negócio; recomendada uma origem por evento | https://ajuda.clint.digital/pt-BR/articles/10873185-principiapay-como-integrar-seu-checkout-via-webhook (2025-03-26) |
| INT-T23 | Asaas (recebimento) | Via terceiro (Pluga) | Pluga: gatilho Asaas com chave de API > "Pluga Webhooks" > "Enviar uma mensagem via Pluga Webhooks" > POST para URL da Clint | Parcela/cobrança conforme gatilho do Pluga | Negócio na etapa/status configurados | https://ajuda.clint.digital/pt-BR/articles/8174683-asaas-como-integrar-seu-checkout-via-pluga (2025-02-21) |
| INT-T24 | Asaas (criar cobrança) | Saída via terceiro | Enviar Webhook > Pluga > cobrança no Asaas | Gatilho de etapa na Clint | Cobrança no Asaas (fora da Clint) | https://ajuda.clint.digital/pt-BR/articles/8857756-asaas-enviando-gatilho-para-criar-uma-nova-cobranca (2026-07-31) |
| INT-T25 | Yampi | Webhook | Receber Webhook; Yampi Configurações > Webhook > novo webhook; mapeamento `resource.customer.data.name/email/phone.full_number`, `resource.cart.data.items.data[0].sku.data.title` como tag | Recuperação (carrinho, cartão recusado, pendente, expirado) e pedido aprovado | Agrupador com origens Recuperação de vendas e Compras aprovadas criadas manualmente; integração extra "Atualizar" para Fechado/Ganho | https://ajuda.clint.digital/pt-BR/articles/8646605-yampi-como-integrar-seu-checkout (2024-09-12) |
| INT-T26 | Edunext | Webhook | Receber Webhook; Edunext configurações gerais > integrações > adicionar novo webhook | Não envia eventos separados; status em `compra.status_contrato` | Negócio com campos `compra.*` (valor, CPF, endereço, parcelas, juros, multa, vencimento, mensalidade) | https://ajuda.clint.digital/pt-BR/articles/9043960-edunext-como-integrar-seu-checkout (2024-09-12) |
| INT-T27 | BlitzPay | Webhook | Mais > Integrações > Webhook > Negócios > Criar e atualizar; Blitz Produtos > Webhook > Nova configuração, formato JSON | Eventos escolhidos | Negócio; etapa e dono podem vir no payload | https://ajuda.clint.digital/pt-BR/articles/7920643-blitzpay-como-integrar-seu-checkout (2024-09-12) |
| INT-T28 | Lastlink | Webhook | Receber Webhook; Meus Produtos > Integrações > Webhook > Ativar > Testar > Salvar | Eventos escolhidos (exemplo cartão recusado) | Negócio com valor; etapa de criação e de atualização | https://ajuda.clint.digital/pt-BR/articles/9584670-como-integrar-a-lastlink-com-a-clint (2024-09-05) |
| INT-T29 | WooCommerce | Webhook | Configurações > WooCommerce > Avançado > Webhooks; Status Ativo/Pausado/Desativado; Tópico (Pedido criado etc., Ação, Personalizado); "Segredo: Não preencher"; mapeamento `billing.first_name`, `billing.email`, `billing.phone` | Tópico escolhido | Contato ou negócio | https://ajuda.clint.digital/pt-BR/articles/9279648-como-integrar-o-woocommerce-com-a-clint (2024-05-08) |

### A.3 Tabela compacta: formulários, captura de leads e marketing

| ID | Integração | Tipo | Como conecta | Eventos/dados | O que cria ou atualiza | URL (atualizado em) |
|---|---|---|---|---|---|---|
| INT-T30 | Facebook Lead Ads | Nativa (login) | Origem > engrenagem > Integrações > Facebook Lead Ads; conectar, página, formulário, mapeamento; no Facebook Integrações > Leads Access > CRMs > Clint | Envio do formulário | Negócio na origem (campos mapeados) | https://ajuda.clint.digital/pt-BR/articles/6424907-como-integrar-o-facebook-leads-com-a-clint (2026-09-16) |
| INT-T31 | Elementor | Nativa (webhook pré-configurado) | Actions After Submit > Webhook, "Advanced Data"; ID do campo em Advanced; UTMs por campo oculto | Envio de formulário | Negócio Criar ou atualizar, com utm_source | https://ajuda.clint.digital/pt-BR/articles/6495688-como-integrar-o-elementor-com-a-clint (2025-06-02) |
| INT-T32 | Elementor + Make (qualificação) | Via terceiro | Make "Elementor Watch Forms" > Router > filtros > HTTP para URLs de origens diferentes | Envio de pop-up | Negócio em origem conforme resposta | https://ajuda.clint.digital/pt-BR/articles/9497160-como-integrar-formulario-elementor-qualificando-as-respostas-com-make (2024-06-19) |
| INT-T33 | RD Station Marketing | Webhook | Menu > Integrações > Configurar webhook > Criar webhook; campos `name`, `personal_phone`, `mobile_phone`, `custom_fields.*` | Gatilhos "Conversão" (todas ou selecionadas) e "Oportunidade" | Negócio Criar ou atualizar | https://ajuda.clint.digital/pt-BR/articles/6503038-como-integrar-a-rd-station-com-a-clint (2026-09-16) |
| INT-T34 | GreatPages | Nativa (webhook) | Editar design > formulário > Configurar Integração > Webhook POST; "Variável de integração" | Envio | Negócio com etapa de criação e de atualização | https://ajuda.clint.digital/pt-BR/articles/6503449-como-integrar-o-greatpages-com-a-clint (2026-09-16) |
| INT-T35 | Lead Lovers | Nativa (webhook) | Ferramentas > Gestão de contatos > Ações automatizadas > Novo gatilho inteligente > filtro (ex. tag) > ação "HttpPost Simples" POST | Gatilho inteligente | Negócio | https://ajuda.clint.digital/pt-BR/articles/6503488-como-integrar-o-lead-lovers-com-a-clint (2026-09-16) |
| INT-T36 | Active Campaign | Nativa (URL + chave API) | Configurações > Desenvolvedor > Acesso à API; ação Webhook em "Condições e fluxo de trabalho"; "Buscar campos da integração" | Automação do Active | Contato ou negócio; etapa, status e dono por campos | https://ajuda.clint.digital/pt-BR/articles/6640061-como-integrar-o-active-campaign-com-a-clint (2026-09-16) |
| INT-T37 | Typeform | Nativa (token pessoal) | Account > Your Settings > Personal Tokens > Generate; seleção do formulário; atualizar etapa por "Add custom variable" com nome da etapa | Resposta | Negócio Criar ou atualizar / Atualizar | https://ajuda.clint.digital/pt-BR/articles/6864251-como-integrar-o-typeform-com-a-clint (2026-09-16) |
| INT-T38 | Respondi App | Webhook | Opções > Integrações > Configurar Integrações > Webhook; chave `respondent.answers.[pergunta]` | Resposta | Negócio ou contato | https://ajuda.clint.digital/pt-BR/articles/7308711-como-integrar-o-respondi-app-com-a-clint (2026-09-16) |
| INT-T39 | Yay Forms | Webhook | Integrar > Webhooks > Adicionar Webhook; chave `response.answers.<id>.content` | Resposta | Negócio | https://ajuda.clint.digital/pt-BR/articles/8175246-como-integrar-a-yay-forms-com-a-clint (2025-02-27) |
| INT-T40 | Quill Forms | Webhook | INTEGRATIONS > Webhooks > Request URL, POST, Request Body Format JSON | Resposta | Negócio com etapa de criação/atualização | https://ajuda.clint.digital/pt-BR/articles/9592348-como-integrar-o-quill-forms-com-a-clint (2024-09-05) |
| INT-T41 | Forms.app | Webhook | Connect > Webhook > Connect | Resposta | Negócio ou contato | https://ajuda.clint.digital/pt-BR/articles/9691571-como-integrar-o-forms-app-com-a-clint (2024-09-05) |
| INT-T42 | Google Forms | Via Make | Google Forms "Watch Responses", Limit 100, HTTP JSON `"nome":"Answers[]Value"` | Resposta | Negócio Criar ou atualizar | https://ajuda.clint.digital/pt-BR/articles/10450911-como-integrar-o-google-forms-com-a-clint-via-make (2025-03-19) |
| INT-T43 | Tally | Via Make | Tally "Watch New Responses" > HTTP JSON `"Nome":"1.fields..."` | Resposta | Negócio | https://ajuda.clint.digital/pt-BR/articles/9320221-como-integrar-a-tally-via-make-com-a-clint (2024-09-05) |
| INT-T44 | Mailchimp | Via Make | Módulo Mailchimp (ex. e-mail de boas-vindas) > HTTP | Ação do Mailchimp | Negócio | https://ajuda.clint.digital/pt-BR/articles/9331522-como-integrar-o-mailchimp-via-make-com-a-clint (2024-09-05) |
| INT-T45 | ClickSend | Via Make | "Get a Contact" com API Key e Username > HTTP; "On demand" | Novos contatos | Negócio ou só contato | https://ajuda.clint.digital/pt-BR/articles/9527602-como-integrar-a-clicksend-via-make-com-a-clint (2024-09-05) |
| INT-T46 | Builderall | Webhook | Central de negócios > CRM > workflow > gatilho "Inscrito em" > webhook | Inscrição em lista | Negócio | https://ajuda.clint.digital/pt-BR/articles/8500491-como-integrar-o-builderall-com-a-clint (2024-09-05) |
| INT-T47 | Wix | Webhook | Automações > + Nova automação > Criar do zero > gatilho (ex. Links de pagamento), Frequência, Atraso, Condição > "Enviar via Webhook", "Todas as chaves e valores" > Ativar; `data.nome`, `data.email`, `data.telefone` | Gatilho da automação | Negócio | https://ajuda.clint.digital/pt-BR/articles/9441167-como-integrar-a-wix-com-a-clint (2024-06-15) |
| INT-T48 | Brevo | Webhook | Campaigns > Settings > Webhooks > Adicionar um novo Webhook > evento; teste "Enviar um teste" | Ex.: spam; payload `{id, date, email, event, ts}` | Negócio com `event` mapeado como TAG | https://ajuda.clint.digital/pt-BR/articles/8933778-como-integrar-a-brevo-com-a-clint (2024-02-10) |
| INT-T49 | Kommo (webhook) | Webhook | Configurações > Webhooks; usar área de integração (o funil não envia contato) ; `contacts.add[0].name`, `contacts.add[0].custom_fields[0].values[0].value` (telefone), `[1]` (e-mail) | Lead/contato/empresa/tarefa/usuário adicionados, editados, excluídos, restaurados; responsável alterado; observação; mensagem recebida; elementos de listas | Negócio quando contato é criado | https://ajuda.clint.digital/pt-BR/articles/9511855-como-integrar-a-komo-com-a-clint (2024-09-05) |
| INT-T50 | Tintim | Webhook | "Informações do cliente" > Editar > até 4 gatilhos de webhook; uma URL por gatilho; `lead.name`, `lead.phone`, `lead.source`, `lead.status.name` | Gatilho escolhido | Negócio Criar ou atualizar com origem rastreada | https://ajuda.clint.digital/pt-BR/articles/9405773-como-integrar-a-tintim-com-a-clint (2024-09-05) |

### A.4 Tabela compacta: mensageria, bots, agendamento, cursos e automação

| ID | Integração | Tipo | Como conecta | Eventos/dados | O que cria ou atualiza | URL (atualizado em) |
|---|---|---|---|---|---|---|
| INT-T51 | Manychat | Nativa (chave API) | Configurações > Interface de Programação de Aplicativos > chave; ação "Fazer uma consulta externa", Post, "+ Adicionar Full Contact Data" | Gatilho do fluxo (ex. mensagem contém "QUERO" no Instagram) | Contato ou negócio; etapa, dono, status | https://ajuda.clint.digital/pt-BR/articles/6622986-como-integrar-o-manychat-com-a-clint (2026-09-16) |
| INT-T52 | BotConversa (atualizar) | Webhook | Bloco de integração > "+ Adicionar Integração de Webhook" > Body com nome, e-mail, telefone; mapear `phone` | Resposta do contato | Atualiza negócio para "prospecção" | https://ajuda.clint.digital/pt-BR/articles/10226433-como-integrar-a-clint-com-o-botconversa-para-atualizar-negocios (2025-02-26) |
| INT-T53 | BotConversa (envio) | Saída | Enviar Webhook "Entrou na etapa"; BotConversa Automação > Webhooks > Adicionar Novo Webhook; "Modo Teste"; ação "Enviar um fluxo" | Negócio entra na etapa Base | Dispara fluxo no BotConversa | https://ajuda.clint.digital/pt-BR/articles/8106259-como-integrar-a-clint-com-o-botconversa-para-o-envio-de-mensagens (2025-02-26) |
| INT-T54 | Digisac | Webhook | Conta > API > Webhook > Criar webhook; `data.name`, `data.data.number` | Eventos escolhidos | Negócio | https://ajuda.clint.digital/pt-BR/articles/6554568-como-integrar-o-digisac-com-a-clint (2026-09-16) |
| INT-T55 | Typebot (direto) | Webhook | Bloco webhook > "Test the request"; variáveis "Set variable" | Ponto do fluxo | Contato ou negócio | https://ajuda.clint.digital/pt-BR/articles/6963112-como-integrar-o-typebot-com-a-clint (2026-09-16) |
| INT-T56 | Typebot via Make | Via terceiro | Make "Watch Webhook Block Events", API Key do Typebot (Settings & Members) | Bloco do fluxo | Negócio | https://ajuda.clint.digital/pt-BR/articles/8269334-como-integrar-o-typebot-via-make-com-a-clint (2024-09-05) |
| INT-T57 | Devzapp (direto) | Webhook | Funil > campanha > Ver detalhes > + Automação > Outros > Envio de dados | Gatilho da automação | Negócio; sem tag automática | https://ajuda.clint.digital/pt-BR/articles/7869112-como-integrar-o-devzapp-com-a-clint-para-criar-atualizar-negocios (2024-06-13) |
| INT-T58 | Devzapp via Active | Via terceiro | Active acionador "Tag é adicionada" > webhook; Devzapp campanhas de funil; mapear `ChatName` para "Nome do grupo" | Entrada em grupo | Negócio com tag | https://ajuda.clint.digital/pt-BR/articles/7884917-como-integrar-a-devzapp-com-a-clint-atraves-do-active-campaign (2023-08-30) |
| INT-T59 | WATI | Webhook | Webhooks > Adicionar Webhook > Ativado; `senderName`, `waId` | Eventos escolhidos | Contato ou negócio | https://ajuda.clint.digital/pt-BR/articles/9319821-como-integrar-o-wati-com-a-clint (2024-05-13) |
| INT-T60 | NicoChat | Webhook | Ação > Ações Avançadas > solicitação externa, corpo `x-www-form-urlencoded` | Ponto do fluxo | Negócio com etapa/status de criação e atualização | https://ajuda.clint.digital/pt-BR/articles/9497120-como-integrar-o-nicochat-com-a-clint (2024-09-05) |
| INT-T61 | SellFlux | Webhook | Fluxos > + Criar nova campanha > sequência > Webhook; `name`, `email`, `phone`, `tags` | Cada gatilho | Negócio; reposiciona etapa/status a cada envio | https://ajuda.clint.digital/pt-BR/articles/8809351-como-integrar-o-sellflux-com-a-clint (2025-02-26) |
| INT-T62 | Dispara Aí | Webhook | Fluxo "Chamada externa" POST, Body JSON `nome`, `telefone`, `email` | Ponto do fluxo | Negócio | https://ajuda.clint.digital/pt-BR/articles/8500999-como-integrar-a-dispara-ai-com-a-clint (2024-09-05) |
| INT-T63 | PlugLead | Webhook | Automações > requisição externa | Gatilho da automação | Negócio com etapa de criação e de atualização | https://ajuda.clint.digital/pt-BR/articles/9566554-como-integrar-a-pluglead-com-a-clint (2024-09-05) |
| INT-T64 | Sendflow | Webhook | Sendhooks > Adicionar; `data.name`, `data.number` | Campanha | Negócio | https://ajuda.clint.digital/pt-BR/articles/9518212-como-integrar-o-sendflow-com-a-clint (2024-09-05) |
| INT-T65 | Calendly via Active | Via terceiro | Ver INT-019 | Agendamento | Etapa e dono | https://ajuda.clint.digital/pt-BR/articles/7036703-como-integrar-o-calendly-com-a-clint-atraves-do-active-campaign (2025-04-14) |
| INT-T66 | Calendly via Make | Via terceiro | Ver INT-019 | Agendamento | Negócio em "Reunião" | https://ajuda.clint.digital/pt-BR/articles/7908691-como-integrar-o-calendly-via-make-com-a-clint (2024-09-09) |
| INT-T67 | YouCanBookMe | Webhook | Ver INT-019 | "After new booking made" | Negócio com datas | https://ajuda.clint.digital/pt-BR/articles/8180022-como-integrar-o-youcanbookme-na-clint (2024-09-09) |
| INT-T68 | Cademí | Webhook | Ver INT-022 | `usuario.progresso` | Negócio por faixa de progresso | https://ajuda.clint.digital/pt-BR/articles/8557796-como-integrar-a-cademi-com-a-clint (2024-09-05) |
| INT-T69 | GoKursos | Webhook | Ver INT-022 | Gatilho escolhido | Negócio com progresso e última visualização | https://ajuda.clint.digital/pt-BR/articles/8568653-como-utilizar-a-integracao-da-gokursos-para-acompanhar-a-jornada-do-seu-aluno (2023-11-08) |
| INT-T70 | Nutror | Webhook | Ver INT-022 | Eventos de aluno, curso e aula | Negócio | https://ajuda.clint.digital/pt-BR/articles/8570588-como-integrar-a-nutror-com-a-clint (2026-07-31) |
| INT-T71 | Hotwebinar | Webhook | Ver INT-022 | 7 gatilhos de webinar | Negócio por etapa numerada | https://ajuda.clint.digital/pt-BR/articles/10012104-como-integrar-o-hotwebinar-com-a-clint (2024-10-18) |
| INT-T72 | Zapier | Via terceiro | Ver INT-021 | Qualquer zap | Negócio | https://ajuda.clint.digital/pt-BR/articles/8653427-como-integrar-a-zapier-com-a-clint (2025-05-23) |
| INT-T73 | n8n | Entrada e saída | Ver INT-021 | Qualquer fluxo | Negócio; recebe eventos da Clint | https://ajuda.clint.digital/pt-BR/articles/8637936-como-integrar-a-n8n-com-a-clint (2024-09-05) |

---

## B. Regras, números e detalhes finos

- Histórico de webhooks recebidos guardado por até 3 meses; status Sucesso, Erro ou Pendente; coluna Ativo Sim/Não. https://ajuda.clint.digital/pt-BR/articles/13452350-historico-de-webhooks-nas-integracoes-da-origem
- Webhook de saída desativado após 3 falhas consecutivas. https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook ; https://ajuda.clint.digital/pt-BR/articles/7884105-como-configurar-um-webhook-da-clint-para-a-clint-para-atualizar-negocios ; https://ajuda.clint.digital/pt-BR/articles/7967281-como-criar-webhook-da-clint-para-a-clint-a-partir-de-um-gatilho
- Header exigido para plataformas próprias: `Content-Type = application/json`. https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook
- Métodos de saída: GET (dados na URL) ou POST (corpo); recomendado "Post". Mesmas URLs.
- Entrada: "todas as plataformas que enviam webhooks do tipo POST". https://ajuda.clint.digital/pt-BR/articles/8265286-diferenca-de-integracoes-nativas-e-nao-nativas
- Gatilhos de saída: "O negócio for criado", "Entrar em uma etapa", "Mudar de etapa", "Mudar de status" (rótulos alternativos "Negócio criado", "Negócio entrou na etapa", "Qualquer mudança de etapa", "Negócio mudou de status"). https://ajuda.clint.digital/pt-BR/articles/8106259-como-integrar-a-clint-com-o-botconversa-para-o-envio-de-mensagens
- Ações de entrada: Criar, Atualizar, Criar ou atualizar, para Negócio ou Contato; chave de correspondência: e-mail e/ou telefone, dentro da origem. https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook
- Integrações precisam de e-mail ou telefone para criar negócio. https://ajuda.clint.digital/pt-BR/articles/8680064-como-mapear-dono-do-negocio-nas-integracoes-via-webhook
- Etapa por nome ou posição ("Prospecção" ou "2"); status por nome; dono por e-mail do usuário ou "identificador do usuário" (texto, números, caracteres especiais) em https://app.clint.digital/settings/users. https://ajuda.clint.digital/pt-BR/articles/8680064-como-mapear-dono-do-negocio-nas-integracoes-via-webhook
- Integrações entre origens Clint: status chega sempre "Aberto". https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook
- Padrão de nome no envio Clint para Clint: "Contact_nomedocampo". https://ajuda.clint.digital/pt-BR/articles/7884105-como-configurar-um-webhook-da-clint-para-a-clint-para-atualizar-negocios
- Nomes de campos de saída observados: `contact_name`, `contact_email`, `contact_phone`, `contact_doc`, `deal_stage`, `deal_value`, `deal_status` ("OPEN"), `contact_duevalue`, `contact_data_de_vencimento`. https://ajuda.clint.digital/pt-BR/articles/8129107-como-atualizar-uma-planilha-do-google-sheets-enviando-dados-atraves-da-clint ; https://ajuda.clint.digital/pt-BR/articles/8857756-asaas-enviando-gatilho-para-criar-uma-nova-cobranca
- Campo criado no mapeamento: aba contato, organização ou negócio; grupo; tipo; disponível em todas as origens. https://ajuda.clint.digital/pt-BR/articles/8174683-asaas-como-integrar-seu-checkout-via-pluga
- Valores enviados pela integração prevalecem sobre a configuração. https://ajuda.clint.digital/pt-BR/articles/7884105-como-configurar-um-webhook-da-clint-para-a-clint-para-atualizar-negocios
- Herospark: lista de 10 códigos de evento (PURCHASE_CANCELED "Compra Cancelada/Cartão recusado"; PURCHASE_BILLET_PRINTED "Boleto Impresso/ Pix criado"; PURCHASE_APPROVED; PURCHASE_PROTEST; PURCHASE_REFUNDED "Compra Reembolsada"; PURCHASE_CHARGEBACK "Pedido Reembolso"; PURCHASE_EXPIRED; PURCHASE_DELAYED "Atrasada"; PURCHASE_OUT_OF_SHOPPING_CART "Abandono de carrinho"; SUBSCRIPTION_CANCELED) e corpo JSON de referência com `event`, `id`, `buyer{doc,name,email,phone}`, `product{id,name}`, `purchase{price{gross,value}, status, payment{type, refusal_reason}, created_at, transaction, subscription{id,status}, expiration_at}`. https://ajuda.clint.digital/pt-BR/articles/6752091-herospark-como-integrar-seu-checkout
- Hotmart: webhook versão 2.0 obrigatória; recomendação "Todos" os eventos; Hottok. https://ajuda.clint.digital/pt-BR/articles/6359355-hotmart-como-integrar-seu-checkout
- Hubla nativa: só eventos "(V2)", todos eles, exceto abandono de carrinho. https://ajuda.clint.digital/pt-BR/articles/9511972-hubla-como-integrar-seu-checkout
- Eduzz V2: escopos myeduzz_products_read, myeduzz_subscriptions_read, myeduzz_sales_read, webhook_read, webhook_write; novo Access Token quebra a integração anterior; atualizar em agrupador > três pontinhos > Integrações e Checkout > "Atualizar Access Token da Eduzz" > "Atualizar chave" > produtos > "Atualizar"; apenas produtor principal. https://ajuda.clint.digital/pt-BR/articles/14785197-eduzz-como-integrar-seu-checkout
- Eduzz: HTTP 200 sucesso; 400 ou 500 reenviar. https://ajuda.clint.digital/pt-BR/articles/9749496-como-investigar-e-reprocessar-o-webhook-na-eduzz
- PayT: código de resposta "200" esperado. https://ajuda.clint.digital/pt-BR/articles/8627418-como-investigar-e-reprocessar-o-webhook-na-payt
- PayT webhook: 8 eventos (Aguardando pagamento; Cancelada; Abandono de Checkout; Finalizada/Aprovada; Cancelada - Chargeback; Status de Entrega Atualizado; Faturada; Cancelada - Reembolsada); Tipo "PayT V1"; uma integração por evento. https://ajuda.clint.digital/pt-BR/articles/8618630-como-integrar-a-payt-via-webhook-com-a-clint
- TMB: três webhooks (Financeiro, recorrência, etapas do checkout). https://ajuda.clint.digital/pt-BR/articles/7845726-tmb-educacao-como-integrar-seu-checkout
- XGrow não envia Compras expiradas, Assinaturas em atraso, Assinaturas canceladas. https://ajuda.clint.digital/pt-BR/articles/9558316-xgrow-como-integrar-seu-checkout
- PrincipiaPay: `buyer.phone` "com DDD e sem DDI"; teste cria negócio "John Doe"; admin no PrincipiaPay; uma integração por evento. https://ajuda.clint.digital/pt-BR/articles/10873185-principiapay-como-integrar-seu-checkout-via-webhook
- Origens de evento de checkout (nomes): Abandono de carrinho, Compras em aberto, Cartão recusado, Compras aprovadas, Compras expiradas, Pedidos de reembolso, Assinaturas ativas, Assinaturas canceladas, Assinaturas em atraso. https://ajuda.clint.digital/pt-BR/articles/6560777-regras-de-negocios-integracoes-com-plataformas-de-checkout
- Checkout nativo cria novo agrupador obrigatoriamente, salvo integração simultânea com checkout já integrado. https://ajuda.clint.digital/pt-BR/articles/8265286-diferenca-de-integracoes-nativas-e-nao-nativas
- Permissão de usuários do agrupador: nenhum selecionado = sem restrição. https://ajuda.clint.digital/pt-BR/articles/6545166-digital-manager-guru-como-integrar-seu-checkout ; https://ajuda.clint.digital/pt-BR/articles/9297870-payt-como-integrar-seu-checkout
- Importação retroativa: mantém o contato apenas na origem do último evento. https://ajuda.clint.digital/pt-BR/articles/6359355-hotmart-como-integrar-seu-checkout
- Recuperação com IA: mensagem na primeira hora; retomadas exemplo 1h, 24h, 72h; pausa fora do horário; teto diário e mensal de gasto do agente com aviso por e-mail e pausa; Pro 2 agentes, Max 4; teste de 7 dias sem cartão; Clint "BSP Select da Meta"; dado comercial "42%"; estudo MIT/InsideSales 2007 "21 vezes" em 5 minutos versus 30 minutos. https://ajuda.clint.digital/pt-BR/articles/18938513-a-clint-e-um-crm-com-ia-que-recupera-carrinho-abandonado-pelo-whatsapp
- Make: Google Forms "Limit" 100; teste aguardar 1 minuto. https://ajuda.clint.digital/pt-BR/articles/10450911-como-integrar-o-google-forms-com-a-clint-via-make
- Make aberto processa só em "RUN ONCE"; usar "On demand". https://ajuda.clint.digital/pt-BR/articles/9527602-como-integrar-a-clicksend-via-make-com-a-clint
- Calendly via Active: Calendly Professional, Teams ou Enterprise; Active qualquer plano. https://ajuda.clint.digital/pt-BR/articles/7036703-como-integrar-o-calendly-com-a-clint-atraves-do-active-campaign
- Calendly via Make: distribuição aleatória exige evento tipo "RODIZIO" com participantes. https://ajuda.clint.digital/pt-BR/articles/7908691-como-integrar-o-calendly-via-make-com-a-clint
- Typeform: exportação não funciona pelo construtor móvel. https://ajuda.clint.digital/pt-BR/articles/9749556-como-exportar-meus-contatos-do-typeform
- Respondi: pergunta sem ponto final. https://ajuda.clint.digital/pt-BR/articles/7308711-como-integrar-o-respondi-app-com-a-clint
- Kommo: índice de custom_fields [0] telefone, [1] e-mail; webhook do funil não envia contato e não cria negócio. https://ajuda.clint.digital/pt-BR/articles/9511855-como-integrar-a-komo-com-a-clint
- Instagram via Manychat envia só nome e @. https://ajuda.clint.digital/pt-BR/articles/6622986-como-integrar-o-manychat-com-a-clint
- Manychat cita origem "Lista Geral" "criada automaticamente pelo sistema nas ferramentas de checkout". https://ajuda.clint.digital/pt-BR/articles/6622986-como-integrar-o-manychat-com-a-clint
- Importação CSV: tags separadas por vírgula, tags novas criadas; sem dono na planilha = sem dono; modelo base_exemplo.csv; regras de organização (3 casos). https://ajuda.clint.digital/pt-BR/articles/6581123-dono-do-negocio-e-tags-na-importacao ; https://ajuda.clint.digital/pt-BR/articles/9749416-como-exportar-meus-contatos-do-active-campaign
- Active Campaign exporta: mais de 20 contatos pode exigir "selecionar todos". https://ajuda.clint.digital/pt-BR/articles/9749416-como-exportar-meus-contatos-do-active-campaign
- WooCommerce: webhooks desde a versão 2.2; status Desativado "por causa de falhas na entrega"; ação woocommerce_add_to_cart; filtro woocommerce_webhook_topic_hooks. https://ajuda.clint.digital/pt-BR/articles/9279648-como-integrar-o-woocommerce-com-a-clint
- Permissão exigida: administrador do checkout para acessar API; administrador no PrincipiaPay; produtor principal na Eduzz. https://ajuda.clint.digital/pt-BR/articles/9992820-como-integrar-mais-de-um-checkout-no-mesmo-agrupador

## C. Contradições e desatualizações

1. **Status em integrações entre origens.** 6495685 diz que o status "sempre chegará como Aberto" em integrações entre origens; 7884105 mostra o cenário de mudança de status (Ganho) por webhook Clint para Clint e a frase "se a sua integração já enviar essas informações, elas prevalecerão". Provável leitura: o campo de status do negócio de origem não é transmitido, e o status vem da configuração da integração de recebimento [I]. https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook ; https://ajuda.clint.digital/pt-BR/articles/7884105-como-configurar-um-webhook-da-clint-para-a-clint-para-atualizar-negocios
2. **Erro de cópia no dono.** Em 7884105, o exemplo de "Adicionar um dono do negócio" mostra "Valor = Prospecção ou 2" (copiado da etapa); 6495685 mostra um e-mail. https://ajuda.clint.digital/pt-BR/articles/7884105-como-configurar-um-webhook-da-clint-para-a-clint-para-atualizar-negocios
3. **Gatilhos de saída.** 13918694 cita "atualização de dados" como evento de envio; nenhuma lista de gatilhos traz esse item. https://ajuda.clint.digital/pt-BR/articles/13918694-como-fazer-uma-nova-integracao-na-clint
4. **Nomes de gatilho divergentes** entre artigos ("Entrar em uma etapa" x "Negócio entrou na etapa"; "Mudar de etapa" x "Qualquer mudança de etapa"). Mesma coisa com rótulos diferentes [I].
5. **Eduzz V1 x V2.** 9190227 (2024-04) ensina a adicionar produto manualmente no webhook da Eduzz; 14785197 (2026-06) diz que a V2 dispensa o link de webhook e puxa variações automaticamente. O artigo antigo descreve a versão legada. https://ajuda.clint.digital/pt-BR/articles/9190227-como-adicionar-um-produto-no-webhook-da-eduzz
6. **Hubla, PayT e Asaas aparecem em duas formas** (nativa e webhook genérico) com regras diferentes; o artigo de webhook da PayT (V1) exige origens manuais, o nativo cria origens. https://ajuda.clint.digital/pt-BR/articles/8618630-como-integrar-a-payt-via-webhook-com-a-clint ; https://ajuda.clint.digital/pt-BR/articles/9297870-payt-como-integrar-seu-checkout
7. **Stripe, Yampi, Edunext, BlitzPay, PrincipiaPay** estão na coleção "Integre seu Checkout", mas não são nativos: usam Receber Webhook genérico, sem regras de transição automáticas de 6560777 [I].
8. **Lojas citadas no artigo de IA** (Shopify, Nuvemshop, Tray, VTEX, Loja Integrada, Bling) não têm artigo de integração neste grupo; WooCommerce e Yampi só têm artigo de webhook genérico. Pode haver integrações novas ainda sem artigo, ou afirmação comercial [NV]. https://ajuda.clint.digital/pt-BR/articles/18938513-a-clint-e-um-crm-com-ia-que-recupera-carrinho-abandonado-pelo-whatsapp
9. **Local de acompanhamento da importação:** "Conta > Importações" (2024) x "Conta > Ações em 2º plano > Importação/Exportação" (2026-05). https://ajuda.clint.digital/pt-BR/articles/9749556-como-exportar-meus-contatos-do-typeform
10. **Yampi:** pede "Crie 2 origens", mas diz "repita quatro vezes para criar essas duas origens" e "em vez de criar quatro origens separadas". https://ajuda.clint.digital/pt-BR/articles/8646605-yampi-como-integrar-seu-checkout
11. **XGrow:** trecho em espanhol misturado ao português ("En esta pantalla se enumerarán", "¡Pronto...!"), sinal de tradução automática e revisão incompleta. https://ajuda.clint.digital/pt-BR/articles/9558316-xgrow-como-integrar-seu-checkout
12. **Coleção errada:** artigos de exportação de contatos (Active, Green, Typeform) estão em "Investigar e reenviar Webhooks". https://ajuda.clint.digital/pt-BR/articles/9749538-como-exportar-meus-contatos-da-green
13. **Rótulos do assistente variam:** "Criar ou atualizar", "Criar e atualizar", "Criar/Atualizar negócio", "Criar e/ou atualizar negócio" para a mesma opção [I].
14. **Links internos antigos:** 6495685 linka "etapa-e-status" para o id 7884105, que hoje é o artigo Clint para Clint; também cita artigos 6977637 e 6968073 (criar/atualizar contatos e negócios) que não estão neste grupo.
15. **Datas em lote:** 40 artigos atualizados em 2026-09-16 entre 13:28 e 13:29, inclusive artigos com capturas e passos antigos (Herospark, Kiwify, Greenn); a data não comprova revisão.
16. **Manychat** chama "Lista Geral" de origem criada automaticamente nas ferramentas de checkout; nenhum artigo de checkout cita "Lista Geral". https://ajuda.clint.digital/pt-BR/articles/6622986-como-integrar-o-manychat-com-a-clint
17. **Tipos de typo relevantes:** "telefne" no Devzapp via Active (risco de mapeamento errado se copiado), "Playload Type" no Zapier.
18. **Typeform:** os passos 12 e 13 do fluxo de atualização são idênticos (duplicação). https://ajuda.clint.digital/pt-BR/articles/6864251-como-integrar-o-typeform-com-a-clint

## D. Lacunas (só confirmáveis com conta autenticada)

- Lista atual de integrações nativas (está em imagem em 13918694 e 8265286).
- Se a URL de entrada tem token embutido, se pode ser regenerada, e se há qualquer autenticação ou assinatura para webhooks genéricos (só Eduzz V2 cita assinatura).
- Se a Clint assina os webhooks de saída (HMAC, segredo, cabeçalho) e qual é o payload completo de saída (todos os campos de "Configurações de negócio").
- Política de novas tentativas do webhook de saída antes das 3 falhas; o que conta como falha (timeout, 4xx, 5xx); como reativar; se há aviso ao usuário.
- Se existe histórico de webhooks enviados.
- Limites de taxa, tamanho de payload, timeout de resposta e volume por plano.
- Regras de deduplicação de **contato** (não negócio) entre origens: se e-mail e telefone diferentes geram contatos distintos, se o telefone é normalizado (DDI, nono dígito).
- O que acontece quando a etapa enviada não existe, o status é inválido ou o dono não é usuário.
- Chave usada pelos checkouts nativos para ligar eventos do mesmo comprador e janela de tempo.
- Quais plataformas, além da Hotmart, oferecem importação retroativa.
- Planos que liberam "Enviar Webhook" (artigo manda pedir ao suporte se não aparecer).
- Detalhes dos conectores nativos para lojas (Shopify, Nuvemshop etc.) e envio de eventos de conversão para Meta e Google.
- Se agendamentos recebidos (YouCanBookMe, Calendly) podem virar atividade/compromisso na Clint.
- Se "Contato > Criar/Atualizar" segue as mesmas regras de e-mail/telefone do negócio.
- Se reprocessar um webhook já processado com sucesso gera duplicidade.

## F. Integrações e arquitetura funcional

### F.1 Formato dos webhooks de entrada
- **URL gerada:** cada integração "Receber Webhook" gera um link próprio após dar nome e clicar "Adicionar"/"Salvar"; o link é copiado e colado na ferramenta externa [C]. https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook . Uma integração por URL; a Tintim recomenda não reutilizar a mesma URL para gatilhos diferentes para facilitar manutenção e leitura do histórico [C]. https://ajuda.clint.digital/pt-BR/articles/9405773-como-integrar-a-tintim-com-a-clint
- **Método:** POST [C]. https://ajuda.clint.digital/pt-BR/articles/8265286-diferenca-de-integracoes-nativas-e-nao-nativas
- **Formatos de corpo aceitos (por evidência de uso):** JSON (Make, Zapier "Payload Type Json", Quill "JSON", BlitzPay "JSON", Eduzz V1 "JSON") [C]; `x-www-form-urlencoded` (NicoChat) [C]; dados de formulário do Elementor com "Advanced Data" [C]. A Clint aceitar ambos é dedução a partir dos tutoriais [I]. Make também envia lista JSON com um objeto (`[{...}]`) nos tutoriais de Calendly e Sheets [C], o que sugere tolerância a array de um item [I]. https://ajuda.clint.digital/pt-BR/articles/9497120-como-integrar-o-nicochat-com-a-clint ; https://ajuda.clint.digital/pt-BR/articles/8129645-como-receber-dados-de-uma-planilha-do-google-sheets-por-integracao-com-a-clint
- **Campos aceitos:** quaisquer chaves, desde que mapeadas; caminhos com ponto e índice (`resource.cart.data.items.data[0].sku.data.title`); campos padrão (nome, e-mail, telefone), campos personalizados de contato, organização e negócio, tags, etapa, status, dono, valor [C]. https://ajuda.clint.digital/pt-BR/articles/8646605-yampi-como-integrar-seu-checkout ; https://ajuda.clint.digital/pt-BR/articles/8174683-asaas-como-integrar-seu-checkout-via-pluga
- **Mapeamento:** coluna esquerda = chave no payload (digitada, sensível a maiúsculas), coluna direita = campo Clint; "+ Adicionar campo" cria campo novo; tags podem ser alimentadas por um campo (Brevo `event` = TAG; Yampi título do produto como tag; GoKursos) [C]. https://ajuda.clint.digital/pt-BR/articles/8933778-como-integrar-a-brevo-com-a-clint
- **Payloads de exemplo documentados:** Herospark (esquema de compra completo, B); Brevo `{"id":981500,"date":"2024-02-10 18:16:46","email":"example@example.com","event":"spam","ts":1707585406}`; YouCanBookMe `{"startsAt","endsAt","timeZone","firstName","email"}`; Dispara Aí `{"nome":"{contact_name}","telefone":"{contact_phone}","email":"{contact_email}"}`; Make Calendly `[{"name","email","text_reminder_number"}]` [C]. https://ajuda.clint.digital/pt-BR/articles/6752091-herospark-como-integrar-seu-checkout ; https://ajuda.clint.digital/pt-BR/articles/8180022-como-integrar-o-youcanbookme-na-clint ; https://ajuda.clint.digital/pt-BR/articles/8500999-como-integrar-a-dispara-ai-com-a-clint
- **Configurações finais:** tag fixa, etapa de criação, etapa de atualização, status, e opcionalmente mover para outra origem [C]. https://ajuda.clint.digital/pt-BR/articles/7884105-como-configurar-um-webhook-da-clint-para-a-clint-para-atualizar-negocios

### F.2 Eventos de saída
- Gatilhos: negócio criado; entrou na etapa X; qualquer mudança de etapa (exclui criação); mudou para status X [C]. https://ajuda.clint.digital/pt-BR/articles/8106259-como-integrar-a-clint-com-o-botconversa-para-o-envio-de-mensagens
- Escopo: configurado por origem [C]. Métodos GET ou POST; Content-Type JSON [C]. https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook
- Corpo: campos selecionáveis e renomeáveis; nomes padrão em snake_case com prefixo `contact_` e `deal_` [C nos exemplos; I como convenção]. https://ajuda.clint.digital/pt-BR/articles/8857756-asaas-enviando-gatilho-para-criar-uma-nova-cobranca
- No n8n, os dados do contato chegam em "body" [C]. https://ajuda.clint.digital/pt-BR/articles/8637936-como-integrar-a-n8n-com-a-clint

### F.3 Autenticação
- Entrada genérica: nenhuma autenticação documentada; a posse da URL funciona como credencial [I]. WooCommerce "Segredo: Não preencher" e Nutror "em Secret não precisa mexer" indicam que a Clint não valida assinatura dessas ferramentas [I]. https://ajuda.clint.digital/pt-BR/articles/9279648-como-integrar-o-woocommerce-com-a-clint ; https://ajuda.clint.digital/pt-BR/articles/8570588-como-integrar-a-nutror-com-a-clint
- Nativas: Hottok (Hotmart), Access Token com escopos e "assinatura digital ... verificada automaticamente" (Eduzz V2), chave de API (Manychat, Active Campaign com URL da conta), token pessoal (Typeform), login OAuth (Facebook Lead Ads) [C]. O uso dessas credenciais para a Clint ler campos/formulários e validar origem é inferência [I]. https://ajuda.clint.digital/pt-BR/articles/14785197-eduzz-como-integrar-seu-checkout
- Saída: nenhuma autenticação documentada; apenas Content-Type [C para o que é dito; NV para ausência].

### F.4 Criação versus atualização; deduplicação; contato já existente
- Criar: sempre novo negócio, mesmo com contato existente na origem [C]. Atualizar: só se houver negócio com o mesmo e-mail e/ou telefone na origem; caso contrário nada é dito [NV]. Criar ou atualizar: upsert por e-mail/telefone na origem [C]. https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook
- Deduplicação é por origem, não global: o mesmo contato pode ter negócios em várias origens [C para "na origem"; I para a consequência].
- Checkout nativo: cada evento gera negócio novo na origem do evento; o anterior é arquivado ou fechado como ganho/perdido (máquina de estados de 6560777) [C]. Importação retroativa mantém só a origem do último evento [C].
- Opção "manter dono": negócio novo herda o dono que o contato já tem em outro negócio do agrupador [C]. https://ajuda.clint.digital/pt-BR/articles/6545166-digital-manager-guru-como-integrar-seu-checkout
- Contato já existente na importação: pode receber só a tag [C]. https://ajuda.clint.digital/pt-BR/articles/8792513-como-importar-dados-antigos-do-checkout
- Riscos documentados: duplicação quando vários webhooks "Criar" disparam para o mesmo aluno (Cademí); retorno do lead à etapa configurada a cada disparo (SellFlux) [C].

### F.5 Status de entrega, logs, reenvio e erros
- Entrada: aba Históricos (3 meses) com Sucesso/Erro/Pendente, payload JSON copiável e reprocessamento [C]. https://ajuda.clint.digital/pt-BR/articles/13452350-historico-de-webhooks-nas-integracoes-da-origem
- Visão geral em Mais > Integrações com status de erro por integração [C, 2023]. https://ajuda.clint.digital/pt-BR/articles/8265286-diferenca-de-integracoes-nativas-e-nao-nativas
- Saída: desativação após 3 falhas consecutivas [C]; log de saída não documentado [NV].
- Reenvio externo: logs e botões de reenvio nas plataformas (B, INT-008); códigos 200 = ok, 400/500 = reenviar [C]. https://ajuda.clint.digital/pt-BR/articles/9749496-como-investigar-e-reprocessar-o-webhook-na-eduzz
- Make e Pluga têm logs próprios ("Histórico (LOG)") [C].

### F.6 Limites de uso
- Documentados: 3 meses de histórico; 3 falhas para desativar; teto diário/mensal de gasto do agente de IA [C]. Não documentados: taxa, tamanho, timeout, quantidade de integrações por plano [NV].

### F.7 Sincronização
- Unidirecional por integração; bidirecionalidade se monta com duas integrações (BotConversa: Enviar + Receber) [C]. https://ajuda.clint.digital/pt-BR/articles/8106259-como-integrar-a-clint-com-o-botconversa-para-o-envio-de-mensagens
- Atualização de metadados: "Buscar campos da integração" (Active); atualizar produtos/variações no agrupador; Eduzz V2 puxa variações automaticamente; tokens expirados ou regenerados quebram a integração (Typeform, Eduzz) [C]. https://ajuda.clint.digital/pt-BR/articles/6640061-como-integrar-o-active-campaign-com-a-clint
- Não há sincronização contínua documentada com Google Sheets; é por evento via Make [C/I].

### F.8 Zapier, Make, n8n, Pluga
- Todos usam o webhook genérico da Clint (HTTP POST JSON na entrada; Enviar Webhook na saída). Não há app oficial da Clint nessas plataformas documentado [I]. https://ajuda.clint.digital/pt-BR/articles/8653427-como-integrar-a-zapier-com-a-clint ; https://ajuda.clint.digital/pt-BR/articles/8637936-como-integrar-a-n8n-com-a-clint ; https://ajuda.clint.digital/pt-BR/articles/9320221-como-integrar-a-tally-via-make-com-a-clint ; https://ajuda.clint.digital/pt-BR/articles/8857756-asaas-enviando-gatilho-para-criar-uma-nova-cobranca

### F.9 Diagrama: compra aprovada num checkout até negócio e automação

```mermaid
flowchart TD
    A["Compra aprovada no checkout (Hotmart, Kiwify...) [C]"] --> B["Checkout faz POST para a URL da Clint configurada no webhook/postback [C]"]
    B --> C{"Autenticação: Hottok / Access Token com assinatura (Eduzz V2) [C]; webhook genérico sem autenticação documentada [I]"}
    C --> D["Registro no Histórico de webhooks: Pendente, depois Sucesso ou Erro; guardado 3 meses [C]"]
    D --> E["Identifica produto pelo código cadastrado no agrupador [C]; e comprador por e-mail/telefone [I]"]
    E --> F{"Já existe negócio desse comprador em origem do agrupador? [I quanto à chave]"}
    F -- "Sim, em Abandono/Em aberto/Cartão recusado/Expiradas" --> G["Negócio anterior: Fechado e Ganho [C]"]
    F -- "Não" --> H["Sem negócio anterior a encerrar [I]"]
    G --> I["Cria novo negócio na origem Compras aprovadas [C]"]
    H --> I
    I --> J["Aplica configurações: manter dono, tag com nome do produto, tag da integração [C]"]
    J --> K["Negócio visível só para usuários permitidos no agrupador [C]"]
    I --> L{"Webhook de saída da origem com gatilho Negócio criado / Entrou na etapa / Mudou de status? [C]"}
    L -- "Sim" --> M["POST (ou GET) JSON para destino: n8n, Make, BotConversa, Pluga [C]"]
    M --> N{"Destino respondeu com sucesso? [I sobre critério]"}
    N -- "Falhou 3 vezes seguidas" --> O["Webhook de saída desativado [C]"]
    N -- "Sim" --> P["Ação externa: mensagem de boas-vindas, linha na planilha, cobrança Asaas [C nos exemplos]"]
    I --> Q["Automação interna e agente de IA no WhatsApp para pós-venda ou onboarding [I: fora deste grupo; recuperação de carrinho descrita em 18938513 C]"]
    D -- "Erro de mapeamento" --> R["Usuário corrige mapeamento e clica Reprocessar webhook [C]"]
    R --> E
```

---

## E. Linhas CSV

```csv
id,modulo,funcionalidade,objetivo,status_evidencia,plano_ou_restricao,fonte_url,atualizado_em,aplicacao_studio_gestao,complexidade,confianca
INT-001,Integrações,Central de integrações e Nova integração,"Criar, listar e acompanhar integrações nativas e via webhook",Confirmada por documentação oficial,Lista de nativas só em imagem,https://ajuda.clint.digital/pt-BR/articles/13918694-como-fazer-uma-nova-integracao-na-clint,2026-03-04,"Tela única de integrações com status, direção e finalidade",média,alta
INT-002,Integrações,Webhook de entrada (Receber Webhook),"Criar ou atualizar contato/negócio a partir de POST externo",Confirmada por documentação oficial,Exige e-mail ou telefone; apenas POST documentado,https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook,2026-09-16,"URL por origem para formulário de orçamento de noiva e pré-inscrição de curso",média,alta
INT-003,Integrações,Mapeamento de campos e descoberta de payload,"Ligar chaves do payload a campos da Clint",Confirmada por documentação oficial,Nomes exatos e sensíveis a maiúsculas,https://ajuda.clint.digital/pt-BR/articles/6864368-como-identificar-os-campos-que-sao-enviados-via-webhook-por-outras-ferramentas,2026-09-16,"Mapeamento com pré-visualização do último payload",média,alta
INT-004,Integrações,"Atualização de etapa, status, dono e origem via webhook","Mover negócio no funil a partir de eventos externos",Confirmada por documentação oficial,Nome de etapa exato; dono por e-mail ou identificador,https://ajuda.clint.digital/pt-BR/articles/7884105-como-configurar-um-webhook-da-clint-para-a-clint-para-atualizar-negocios,2026-09-16,"Agenda online move noiva para Prova agendada e define maquiadora",média,alta
INT-005,Integrações,Webhook de saída (Enviar Webhook),"Notificar sistemas externos em criação, etapa ou status",Confirmada por documentação oficial,Desativa após 3 falhas; pode exigir liberação pelo suporte,https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook,2026-09-16,"Disparar cobrança de sinal e criação de atendimento ao fechar contrato",média,alta
INT-006,Integrações,Webhook Clint para Clint,"Criar ou mover negócios entre origens por gatilho",Confirmada por documentação oficial,Status chega como Aberto entre origens,https://ajuda.clint.digital/pt-BR/articles/7967281-como-criar-webhook-da-clint-para-a-clint-a-partir-de-um-gatilho,2025-05-15,"Venda ganha cria card em Produção do casamento",baixa,alta
INT-007,Integrações,Histórico de webhooks e reprocessamento,"Ver, filtrar e reprocessar webhooks recebidos",Confirmada por documentação oficial,Retenção de 3 meses; só entrada,https://ajuda.clint.digital/pt-BR/articles/13452350-historico-de-webhooks-nas-integracoes-da-origem,2026-01-21,"Log de eventos com reprocessar após corrigir mapeamento",média,alta
INT-008,Integrações,Investigar e reenviar webhooks no checkout,"Conferir entrega e reenviar na plataforma de origem",Confirmada por documentação oficial,Evermart só via suporte,https://ajuda.clint.digital/pt-BR/articles/9749496-como-investigar-e-reprocessar-o-webhook-na-eduzz,2024-08-16,"Procedimento de suporte para aluna que pagou e não foi contatada",baixa,alta
INT-009,Checkout,Ferramentas de Checkout (nativa),"Ligar produto a agrupador com uma origem por evento",Confirmada por documentação oficial,Admin ou produtor no checkout; cria agrupador,https://ajuda.clint.digital/pt-BR/articles/6359355-hotmart-como-integrar-seu-checkout,2026-09-16,"Funil por curso e mentoria com origens de pagamento",alta,alta
INT-010,Checkout,Regras de negócio dos eventos de checkout,"Arquivar, ganhar ou fechar negócio anterior e criar novo por evento",Confirmada por documentação oficial,Chave de ligação não documentada,https://ajuda.clint.digital/pt-BR/articles/6560777-regras-de-negocios-integracoes-com-plataformas-de-checkout,2026-09-16,"Máquina de estados de pagamento do curso e do sinal do pacote",média,alta
INT-011,Checkout,Configurações adicionais do agrupador,"Manter dono, tag do produto, produto único e permissões",Confirmada por documentação oficial,Sem usuários selecionados = sem restrição,https://ajuda.clint.digital/pt-BR/articles/8052975-unificando-oportunidades-produtos-de-diferentes-plataformas-de-checkout-agrupados-com-eficiencia,2026-09-16,"Mesma consultora para noiva que volta para pacote de madrinhas",baixa,alta
INT-012,Checkout,Vários checkouts no mesmo agrupador e origens de eventos,"Centralizar recuperação de várias plataformas e recriar origens",Confirmada por documentação oficial,Acesso de administrador à API do checkout,https://ajuda.clint.digital/pt-BR/articles/9992820-como-integrar-mais-de-um-checkout-no-mesmo-agrupador,2024-10-14,"Funil único de recuperação para cursos em plataformas diferentes",média,alta
INT-013,Checkout,Importação retroativa de oportunidades,"Trazer eventos passados ao integrar",Confirmada por documentação oficial,Documentada só para Hotmart,https://ajuda.clint.digital/pt-BR/articles/6359355-hotmart-como-integrar-seu-checkout,2026-09-16,"Puxar alunas e compras antigas para nova turma",média,média
INT-014,Checkout,Importação de dados antigos do checkout por planilha,"Distribuir histórico de vendas por origem de evento",Confirmada por documentação oficial,Tag sem mapeamento substitui tags,https://ajuda.clint.digital/pt-BR/articles/8792513-como-importar-dados-antigos-do-checkout,2025-02-04,"Importar noivas atendidas com tag para campanhas",baixa,alta
INT-015,Integrações,Importação de negócios por CSV e migração de CRM,"Trazer bases com dono, tags, etapa e status",Confirmada por documentação oficial,Regras de sobrescrita de organização,https://ajuda.clint.digital/pt-BR/articles/9917138-como-transferir-seus-leads-da-kommo-para-a-clint,2024-09-26,"Importar planilha de noivas com maquiadora responsável e data do casamento",média,alta
INT-016,Checkout,Recuperação de carrinho com agente de IA no WhatsApp,"Converter carrinho, Pix e cartão recusado em conversa e venda",Confirmada por documentação oficial,"Agente cobrado por consumo, teto diário e mensal; Pro 2 agentes, Max 4",https://ajuda.clint.digital/pt-BR/articles/18938513-a-clint-e-um-crm-com-ia-que-recupera-carrinho-abandonado-pelo-whatsapp,2026-12-08,"Recuperar Pix do curso e sinal do pacote com IA e retomadas",alta,média
INT-017,Integrações,"Google Sheets: distribuição, envio e recebimento via Make","Usar planilha como origem, destino ou rodízio",Confirmada por documentação oficial,Depende do Make; sem conector nativo,https://ajuda.clint.digital/pt-BR/articles/8129645-como-receber-dados-de-uma-planilha-do-google-sheets-por-integracao-com-a-clint,2025-05-28,"Planilha de madrinhas para assessoria; rodízio nativo de leads",baixa,alta
INT-018,Integrações,Formulários e captura de leads,"Criar negócio a cada envio de formulário com UTMs",Confirmada por documentação oficial,Nomes exatos; token Typeform expira,https://ajuda.clint.digital/pt-BR/articles/6495688-como-integrar-o-elementor-com-a-clint,2025-06-02,"Formulário de orçamento de noiva com UTM e roteamento por resposta",média,alta
INT-019,Integrações,Agendamento (Calendly e YouCanBookMe),"Mover negócio para reunião e definir dono ao agendar",Confirmada por documentação oficial,Calendly Professional/Teams/Enterprise via Active,https://ajuda.clint.digital/pt-BR/articles/8180022-como-integrar-o-youcanbookme-na-clint,2024-09-09,"Agendamento de prova de maquiagem cria compromisso e move etapa",média,alta
INT-020,Integrações,Ferramentas de automação de mensagens,"Criar negócio por conversa e disparar fluxo por etapa",Confirmada por documentação oficial,Instagram via Manychat envia só nome e @,https://ajuda.clint.digital/pt-BR/articles/6622986-como-integrar-o-manychat-com-a-clint,2026-09-16,"Palavra-chave NOIVA no Instagram cria card com data e local",média,alta
INT-021,Integrações,"Zapier, Make, n8n e Pluga","Conectar ferramentas via HTTP genérico",Confirmada por documentação oficial,Sem app oficial documentado,https://ajuda.clint.digital/pt-BR/articles/8637936-como-integrar-a-n8n-com-a-clint,2024-09-05,"Webhooks genéricos documentados para a equipe ligar ferramentas",baixa,alta
INT-022,Integrações,Plataformas de cursos e webinar,"Acompanhar progresso de alunos e comportamento em webinar",Confirmada por documentação oficial,Usar só Atualizar após o primeiro webhook,https://ajuda.clint.digital/pt-BR/articles/8557796-como-integrar-a-cademi-com-a-clint,2024-09-05,"Pipeline de alunas por progresso para ofertar mentoria",média,alta
INT-023,Integrações,Gerar cobrança no Asaas por gatilho,"Criar cobrança ao entrar em etapa",Confirmada por documentação oficial,Exige Pluga e campos documento/valor/vencimento,https://ajuda.clint.digital/pt-BR/articles/8857756-asaas-enviando-gatilho-para-criar-uma-nova-cobranca,2026-07-31,"Gerar sinal e parcelas do pacote de noiva ao assinar contrato",média,alta
INT-T01,Checkout,Hotmart,"Receber eventos de compra por produto",Confirmada por documentação oficial,Webhook versão 2.0; Hottok,https://ajuda.clint.digital/pt-BR/articles/6359355-hotmart-como-integrar-seu-checkout,2026-09-16,"Cursos de automaquiagem vendidos na Hotmart",média,alta
INT-T02,Checkout,Eduzz V2,"Integração por Access Token com assinatura digital",Confirmada por documentação oficial,Produtor principal; novo token quebra integração,https://ajuda.clint.digital/pt-BR/articles/14785197-eduzz-como-integrar-seu-checkout,2026-06-23,"Modelo de integração segura por token e assinatura",média,alta
INT-T03,Checkout,Eduzz V1 (legado),"Adicionar produto no webhook da Eduzz",Confirmada por documentação oficial,Versão antiga,https://ajuda.clint.digital/pt-BR/articles/9190227-como-adicionar-um-produto-no-webhook-da-eduzz,2024-04-16,Não se aplica diretamente,baixa,média
INT-T04,Checkout,Kiwify,"Receber eventos por produto",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/6695097-kiwify-como-integrar-seu-checkout,2026-09-16,"Cursos e mentorias na Kiwify",média,alta
INT-T05,Checkout,Monetizze,"Receber postback server to server",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/6695158-monetizze-como-integrar-seu-checkout,2026-09-16,Cursos digitais,média,alta
INT-T06,Checkout,Braip,"Receber postback POST",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/6708076-braip-como-integrar-seu-checkout,2026-09-16,Cursos digitais,média,alta
INT-T07,Checkout,Evermart,"Receber eventos por produto",Confirmada por documentação oficial,Reenvio só pelo suporte Evermart,https://ajuda.clint.digital/pt-BR/articles/6708165-evermart-como-integrar-seu-checkout,2026-09-16,Cursos digitais,média,alta
INT-T08,Checkout,Herospark,"Receber eventos com corpo JSON montado manualmente",Confirmada por documentação oficial,Um webhook por evento,https://ajuda.clint.digital/pt-BR/articles/6752091-herospark-como-integrar-seu-checkout,2026-09-16,"Referência de esquema canônico de evento de compra",média,alta
INT-T09,Checkout,Greenn,"Receber eventos via Criar Liberação",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/6928030-greenn-como-integrar-seu-checkout,2026-09-16,Cursos digitais,média,alta
INT-T10,Checkout,TMB Educação,"Receber webhooks financeiro, recorrência e etapas",Confirmada por documentação oficial,Três webhooks,https://ajuda.clint.digital/pt-BR/articles/7845726-tmb-educacao-como-integrar-seu-checkout,2026-09-16,Cursos parcelados,média,alta
INT-T11,Checkout,GoExplosion,"Receber eventos via conector Clint na GoExplosion",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/7861254-goexplosion-como-integrar-seu-checkout,2024-09-12,Cursos digitais,média,alta
INT-T12,Checkout,Doppus,"Receber eventos via aplicativo Clint na Doppus",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/7947744-doppus-como-integrar-seu-checkout,2024-09-12,Cursos digitais,média,alta
INT-T13,Checkout,Hubla (nativa),"Receber eventos V2",Confirmada por documentação oficial,Selecionar todos os V2 exceto abandono,https://ajuda.clint.digital/pt-BR/articles/9511972-hubla-como-integrar-seu-checkout,2024-09-12,Comunidades pagas e mentorias,média,alta
INT-T14,Checkout,Hubla (webhook),"Receber eventos por webhook genérico",Confirmada por documentação oficial,Sem regras automáticas de checkout,https://ajuda.clint.digital/pt-BR/articles/9336410-como-integrar-a-hubla-por-webhook-com-a-clint,2024-09-05,Mentorias,média,alta
INT-T15,Checkout,Ticto,"Receber eventos via Tictools Webhook",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/8685534-ticto-como-integrar-seu-checkout,2024-09-25,Cursos digitais,média,alta
INT-T16,Checkout,PayT (nativa),"Receber postbacks de vendas e recorrência",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/9297870-payt-como-integrar-seu-checkout,2024-09-12,Cursos digitais,média,alta
INT-T17,Checkout,PayT (webhook V1),"Receber 8 eventos por integrações separadas",Confirmada por documentação oficial,Uma integração por evento,https://ajuda.clint.digital/pt-BR/articles/8618630-como-integrar-a-payt-via-webhook-com-a-clint,2024-09-05,"Padrão Atualizar para fechar recuperação como ganho",média,alta
INT-T18,Checkout,XGrow,"Receber ações por plano",Confirmada por documentação oficial,Não envia expiradas e assinaturas em atraso/canceladas,https://ajuda.clint.digital/pt-BR/articles/9558316-xgrow-como-integrar-seu-checkout,2025-02-06,Cursos digitais,média,alta
INT-T19,Checkout,Voomp,"Receber eventos via Entregas > Sistemas externos",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/8196010-voomp-como-integrar-seu-checkout,2024-09-12,Cursos digitais,média,média
INT-T20,Checkout,Digital Manager Guru,"Receber webhooks de venda ou assinatura",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/6545166-digital-manager-guru-como-integrar-seu-checkout,2026-09-16,Assinaturas de mentoria,média,alta
INT-T21,Checkout,Stripe,"Receber eventos Stripe por webhook genérico",Confirmada por documentação oficial,Mapeamento depende do evento,https://ajuda.clint.digital/pt-BR/articles/10508765-stripe-como-integrar-seu-checkout,2025-02-04,"Pagamento de sinal por link Stripe",média,alta
INT-T22,Checkout,PrincipiaPay,"Receber eventos de boleto parcelado",Confirmada por documentação oficial,Admin; uma integração por evento,https://ajuda.clint.digital/pt-BR/articles/10873185-principiapay-como-integrar-seu-checkout-via-webhook,2025-03-26,"Curso profissional em boleto parcelado",média,alta
INT-T23,Checkout,Asaas via Pluga (recebimento),"Receber cobranças do Asaas",Confirmada por documentação oficial,Depende do Pluga,https://ajuda.clint.digital/pt-BR/articles/8174683-asaas-como-integrar-seu-checkout-via-pluga,2025-02-21,"Acompanhar pagamento de parcelas do pacote",média,alta
INT-T24,Integrações,Asaas via Pluga (criar cobrança),"Gerar cobrança a partir de etapa",Confirmada por documentação oficial,Depende do Pluga,https://ajuda.clint.digital/pt-BR/articles/8857756-asaas-enviando-gatilho-para-criar-uma-nova-cobranca,2026-07-31,"Cobrança do sinal ao assinar contrato",média,alta
INT-T25,Checkout,Yampi,"Receber recuperação e aprovados por webhook",Confirmada por documentação oficial,Origens criadas manualmente,https://ajuda.clint.digital/pt-BR/articles/8646605-yampi-como-integrar-seu-checkout,2024-09-12,"Loja de produtos de maquiagem do estúdio",média,média
INT-T26,Checkout,Edunext,"Receber compras com status no campo",Confirmada por documentação oficial,Não envia eventos separados,https://ajuda.clint.digital/pt-BR/articles/9043960-edunext-como-integrar-seu-checkout,2024-09-12,"Cursos com mensalidade",média,alta
INT-T27,Checkout,BlitzPay,"Receber eventos por webhook JSON",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/7920643-blitzpay-como-integrar-seu-checkout,2024-09-12,Pagamentos online,baixa,média
INT-T28,Checkout,Lastlink,"Receber eventos de checkout e membros",Confirmada por documentação oficial,Origens criadas manualmente,https://ajuda.clint.digital/pt-BR/articles/9584670-como-integrar-a-lastlink-com-a-clint,2024-09-05,Comunidade de alunas,baixa,média
INT-T29,Integrações,WooCommerce,"Receber pedidos por webhook",Confirmada por documentação oficial,Segredo não preenchido,https://ajuda.clint.digital/pt-BR/articles/9279648-como-integrar-o-woocommerce-com-a-clint,2024-05-08,"Loja de kits e pincéis",baixa,alta
INT-T30,Captura de leads,Facebook Lead Ads,"Receber leads de formulários do Facebook",Confirmada por documentação oficial,Passos detalhados só em imagem,https://ajuda.clint.digital/pt-BR/articles/6424907-como-integrar-o-facebook-leads-com-a-clint,2026-09-16,"Campanhas de temporada de casamentos",média,alta
INT-T31,Captura de leads,Elementor,"Receber formulário com UTMs",Confirmada por documentação oficial,Nomes sensíveis a maiúsculas,https://ajuda.clint.digital/pt-BR/articles/6495688-como-integrar-o-elementor-com-a-clint,2025-06-02,"Site do estúdio com formulário de orçamento",baixa,alta
INT-T32,Captura de leads,Elementor com Make (qualificação),"Rotear negócio por resposta",Confirmada por documentação oficial,Depende do Make,https://ajuda.clint.digital/pt-BR/articles/9497160-como-integrar-formulario-elementor-qualificando-as-respostas-com-make,2024-06-19,"Separar noiva, madrinha e aluna por resposta",baixa,alta
INT-T33,Captura de leads,RD Station Marketing,"Receber conversões e oportunidades",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/6503038-como-integrar-a-rd-station-com-a-clint,2026-09-16,Leads de e-mail marketing,baixa,alta
INT-T34,Captura de leads,GreatPages,"Receber formulários de landing page",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/6503449-como-integrar-o-greatpages-com-a-clint,2026-09-16,Landing page de curso,baixa,alta
INT-T35,Captura de leads,Lead Lovers,"Receber leads por gatilho inteligente",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/6503488-como-integrar-o-lead-lovers-com-a-clint,2026-09-16,Leads de e-mail marketing,baixa,alta
INT-T36,Captura de leads,Active Campaign,"Receber leads e mover etapa, status e dono",Confirmada por documentação oficial,URL e chave de API,https://ajuda.clint.digital/pt-BR/articles/6640061-como-integrar-o-active-campaign-com-a-clint,2026-09-16,Nutrição de alunas,média,alta
INT-T37,Formulário,Typeform,"Receber respostas e atualizar etapa",Confirmada por documentação oficial,Token pessoal expira,https://ajuda.clint.digital/pt-BR/articles/6864251-como-integrar-o-typeform-com-a-clint,2026-09-16,"Questionário de briefing da noiva",baixa,alta
INT-T38,Formulário,Respondi App,"Receber respostas",Confirmada por documentação oficial,Pergunta sem ponto final,https://ajuda.clint.digital/pt-BR/articles/7308711-como-integrar-o-respondi-app-com-a-clint,2026-09-16,Formulário de orçamento,baixa,alta
INT-T39,Formulário,Yay Forms,"Receber respostas por id da pergunta",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/8175246-como-integrar-a-yay-forms-com-a-clint,2025-02-27,Formulário de orçamento,baixa,alta
INT-T40,Formulário,Quill Forms,"Receber respostas JSON",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/9592348-como-integrar-o-quill-forms-com-a-clint,2024-09-05,Formulário de orçamento,baixa,alta
INT-T41,Formulário,Forms.app,"Receber respostas",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/9691571-como-integrar-o-forms-app-com-a-clint,2024-09-05,Formulário de orçamento,baixa,alta
INT-T42,Formulário,Google Forms via Make,"Receber respostas do Google Forms",Confirmada por documentação oficial,Depende do Make,https://ajuda.clint.digital/pt-BR/articles/10450911-como-integrar-o-google-forms-com-a-clint-via-make,2025-03-19,"Inscrição gratuita em aula aberta",baixa,alta
INT-T43,Formulário,Tally via Make,"Receber respostas do Tally",Confirmada por documentação oficial,Depende do Make,https://ajuda.clint.digital/pt-BR/articles/9320221-como-integrar-a-tally-via-make-com-a-clint,2024-09-05,Formulário de orçamento,baixa,alta
INT-T44,Integrações,Mailchimp via Make,"Receber contatos do Mailchimp",Confirmada por documentação oficial,Depende do Make,https://ajuda.clint.digital/pt-BR/articles/9331522-como-integrar-o-mailchimp-via-make-com-a-clint,2024-09-05,Lista de newsletter,baixa,média
INT-T45,Integrações,ClickSend via Make,"Receber contatos do ClickSend",Confirmada por documentação oficial,Make aberto só em RUN ONCE,https://ajuda.clint.digital/pt-BR/articles/9527602-como-integrar-a-clicksend-via-make-com-a-clint,2024-09-05,Não se aplica diretamente,baixa,média
INT-T46,Captura de leads,Builderall,"Receber inscritos de lista",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/8500491-como-integrar-o-builderall-com-a-clint,2024-09-05,Landing page,baixa,média
INT-T47,Integrações,Wix,"Receber dados de automações Wix",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/9441167-como-integrar-a-wix-com-a-clint,2024-06-15,"Site do estúdio em Wix",baixa,média
INT-T48,Integrações,Brevo,"Receber eventos de e-mail como negócio e tag",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/8933778-como-integrar-a-brevo-com-a-clint,2024-02-10,Eventos de e-mail marketing,baixa,média
INT-T49,Integrações,Kommo (webhook),"Receber leads da Kommo",Confirmada por documentação oficial,Funil da Kommo não envia contato,https://ajuda.clint.digital/pt-BR/articles/9511855-como-integrar-a-komo-com-a-clint,2024-09-05,Migração gradual de CRM,baixa,média
INT-T50,Integrações,Tintim,"Receber leads de WhatsApp rastreados por origem",Confirmada por documentação oficial,Uma URL por gatilho,https://ajuda.clint.digital/pt-BR/articles/9405773-como-integrar-a-tintim-com-a-clint,2024-09-05,"Atribuição de anúncio ao lead de noiva",baixa,média
INT-T51,Mensagens,Manychat,"Criar ou atualizar negócio a partir de fluxo",Confirmada por documentação oficial,Chave de API,https://ajuda.clint.digital/pt-BR/articles/6622986-como-integrar-o-manychat-com-a-clint,2026-09-16,"Palavra-chave no Instagram para noivas",média,alta
INT-T52,Mensagens,BotConversa (atualizar),"Mover negócio quando contato responde",Confirmada por documentação oficial,Modo Teste para amostra,https://ajuda.clint.digital/pt-BR/articles/10226433-como-integrar-a-clint-com-o-botconversa-para-atualizar-negocios,2025-02-26,"Resposta da noiva move para Prospecção",baixa,alta
INT-T53,Mensagens,BotConversa (envio),"Disparar fluxo quando negócio entra na etapa",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/8106259-como-integrar-a-clint-com-o-botconversa-para-o-envio-de-mensagens,2025-02-26,"Mensagem automática ao entrar em Novo contato",baixa,alta
INT-T54,Mensagens,Digisac,"Receber contatos de atendimento",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/6554568-como-integrar-o-digisac-com-a-clint,2026-09-16,Não se aplica diretamente,baixa,alta
INT-T55,Mensagens,Typebot direto,"Receber dados de chatbot",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/6963112-como-integrar-o-typebot-com-a-clint,2026-09-16,"Bot de qualificação de noiva no site",baixa,alta
INT-T56,Mensagens,Typebot via Make,"Receber dados de chatbot com lógica no Make",Confirmada por documentação oficial,Depende do Make,https://ajuda.clint.digital/pt-BR/articles/8269334-como-integrar-o-typebot-via-make-com-a-clint,2024-09-05,Bot de qualificação,baixa,alta
INT-T57,Mensagens,Devzapp direto,"Criar negócio por automação de grupo",Confirmada por documentação oficial,Sem tag automática,https://ajuda.clint.digital/pt-BR/articles/7869112-como-integrar-o-devzapp-com-a-clint-para-criar-atualizar-negocios,2024-06-13,"Grupo de WhatsApp de aula aberta",baixa,média
INT-T58,Mensagens,Devzapp via Active,"Criar negócio com tag via Active",Confirmada por documentação oficial,Requer Active Campaign,https://ajuda.clint.digital/pt-BR/articles/7884917-como-integrar-a-devzapp-com-a-clint-atraves-do-active-campaign,2023-08-30,Grupo de lançamento de curso,baixa,média
INT-T59,Mensagens,WATI,"Receber contatos do WhatsApp WATI",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/9319821-como-integrar-o-wati-com-a-clint,2024-05-13,Não se aplica diretamente,baixa,média
INT-T60,Mensagens,NicoChat,"Receber dados por requisição urlencoded",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/9497120-como-integrar-o-nicochat-com-a-clint,2024-09-05,Bot de atendimento,baixa,média
INT-T61,Mensagens,SellFlux,"Receber leads de campanhas multicanal",Confirmada por documentação oficial,Cada gatilho reposiciona etapa,https://ajuda.clint.digital/pt-BR/articles/8809351-como-integrar-o-sellflux-com-a-clint,2025-02-26,Campanhas de lançamento,baixa,alta
INT-T62,Mensagens,Dispara Aí,"Receber dados por chamada externa",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/8500999-como-integrar-a-dispara-ai-com-a-clint,2024-09-05,Disparos de WhatsApp,baixa,média
INT-T63,Mensagens,PlugLead,"Receber leads por requisição externa",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/9566554-como-integrar-a-pluglead-com-a-clint,2024-09-05,Não se aplica diretamente,baixa,média
INT-T64,Mensagens,Sendflow,"Receber leads de campanhas de grupo",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/9518212-como-integrar-o-sendflow-com-a-clint,2024-09-05,Grupo de lançamento de curso,baixa,média
INT-T65,Agendamento,Calendly via Active Campaign,"Atualizar etapa e dono ao agendar",Confirmada por documentação oficial,Calendly Professional/Teams/Enterprise,https://ajuda.clint.digital/pt-BR/articles/7036703-como-integrar-o-calendly-com-a-clint-atraves-do-active-campaign,2025-04-14,Agendamento de consultoria de mentoria,média,alta
INT-T66,Agendamento,Calendly via Make,"Criar negócio em Reunião com rodízio",Confirmada por documentação oficial,Evento tipo RODIZIO para distribuição,https://ajuda.clint.digital/pt-BR/articles/7908691-como-integrar-o-calendly-via-make-com-a-clint,2024-09-09,"Rodízio de maquiadoras na prova",média,alta
INT-T67,Agendamento,YouCanBookMe,"Receber novos agendamentos",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/8180022-como-integrar-o-youcanbookme-na-clint,2024-09-09,"Contrato mínimo de evento de agendamento",baixa,alta
INT-T68,Cursos,Cademí,"Receber progresso percentual de alunos",Confirmada por documentação oficial,Atualizar após o primeiro webhook,https://ajuda.clint.digital/pt-BR/articles/8557796-como-integrar-a-cademi-com-a-clint,2024-09-05,Progresso de alunas,média,alta
INT-T69,Cursos,GoKursos,"Receber progresso e última visualização",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/8568653-como-utilizar-a-integracao-da-gokursos-para-acompanhar-a-jornada-do-seu-aluno,2023-11-08,Progresso de alunas,média,média
INT-T70,Cursos,Nutror,"Receber eventos de aluno, curso e aula",Confirmada por documentação oficial,Um webhook por gatilho de etapa,https://ajuda.clint.digital/pt-BR/articles/8570588-como-integrar-a-nutror-com-a-clint,2026-07-31,Progresso de alunas,média,alta
INT-T71,Cursos,Hotwebinar,"Receber comportamento em webinar por etapa numerada",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/10012104-como-integrar-o-hotwebinar-com-a-clint,2024-10-18,"Aula aberta online com etapas por comportamento",média,alta
INT-T72,Integrações,Zapier,"Enviar dados à Clint via Webhooks by Zapier",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/8653427-como-integrar-a-zapier-com-a-clint,2025-05-23,Integrações pontuais,baixa,alta
INT-T73,Integrações,n8n,"Enviar e receber webhooks com a Clint",Confirmada por documentação oficial,Trocar URL de teste pela de produção,https://ajuda.clint.digital/pt-BR/articles/8637936-como-integrar-a-n8n-com-a-clint,2024-09-05,Automação própria do estúdio,baixa,alta
```
