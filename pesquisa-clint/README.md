# Engenharia reversa funcional e estratégica da Clint CRM

Pesquisa feita para servir de referência à evolução do Studio Gestão. Tudo aqui foi levantado a partir de fontes públicas da Clint, coletadas em 13/12/2026, sem conta, sem teste dentro do produto, sem acesso a código e sem nenhuma alteração no Studio Gestão. É um trabalho de investigação e documentação, nenhuma linha de implementação faz parte dele.

## Por onde começar

Se o tempo for curto, leia o [relatório executivo](01-relatorio-executivo.md). Ele resume o que a Clint é hoje, o que está confirmado, o que é promessa e o que vale observar para o Studio Gestão. Depois, as [oportunidades](07-oportunidades-studio-gestao.md) e as [lacunas](09-lacunas-de-investigacao.md) dizem o que fazer com isso e o que ainda precisa ser conferido.

| Documento | Conteúdo |
|---|---|
| [01-relatorio-executivo.md](01-relatorio-executivo.md) | Visão geral, principais achados por módulo, limites da pesquisa |
| [02-inventario-funcional.md](02-inventario-funcional.md) e [.csv](02-inventario-funcional.csv) | 453 funcionalidades com status da evidência, fonte, aplicação no Studio Gestão, complexidade e confiança |
| [03-engenharia-reversa-automacoes.md](03-engenharia-reversa-automacoes.md) | Gatilhos, condições, ações, atrasos, versões, saldo, limites e exemplos completos com diagramas |
| [04-inteligencia-artificial-e-aura.md](04-inteligencia-artificial-e-aura.md) | Aura, agentes, bases de conhecimento, memória, transferência, custos, separando o comprovado do promocional |
| [05-arquitetura-funcional.md](05-arquitetura-funcional.md) | Entidades, estados, eventos, API, webhooks, integrações e regras de dados |
| [06-experiencia-do-usuario.md](06-experiencia-do-usuario.md) | Menus, telas, fluxos, contagem de passos, app mobile |
| [07-oportunidades-studio-gestao.md](07-oportunidades-studio-gestao.md) e [.csv](07-oportunidades-studio-gestao.csv) | Ideias inspiradas na Clint, com benefício, risco, dependência e pergunta para a auditoria do código |
| [08-matriz-de-evidencias.md](08-matriz-de-evidencias.md) e [.csv](08-matriz-de-evidencias.csv) | 581 achados ligados à fonte e à classificação |
| [09-lacunas-de-investigacao.md](09-lacunas-de-investigacao.md) | Fontes que ficaram de fora, contradições, perguntas que só uma conta responde, informações que podem ter mudado |
| [10-plano-de-testes.md](10-plano-de-testes.md) e [.csv](10-plano-de-testes.csv) | Roteiro para uma futura conta de teste, só com dados fictícios |
| [anexos/notas-por-modulo/](anexos/notas-por-modulo/) | Notas de leitura completas de cada módulo, com as fichas de 17 campos (seção A), regras e números (B), contradições (C), lacunas (D), planilha (E) e visão consolidada (F, G) |
| [anexos/api-endpoints.csv](anexos/api-endpoints.csv) | As 90 operações da API pública com escopos, flags e restrições |
| [anexos/indice-artigos-central-de-ajuda.csv](anexos/indice-artigos-central-de-ajuda.csv) | Os 430 artigos da central de ajuda lidos, com coleção e data |

## Fontes

| Fonte | O que foi usado |
|---|---|
| Central de ajuda, https://ajuda.clint.digital/pt-BR/ | Os 430 artigos das 44 coleções, lidos na íntegra, com as capturas de tela consultadas quando o texto remetia a elas |
| Referência da API, https://clint-api.readme.io/ | As 90 operações em 21 grupos, a partir da versão Markdown oficial de cada página (especificação OpenAPI 3.0.2) |
| Site comercial, https://www.useclint.com/ | 23 páginas em português, pela versão Markdown oficial declarada em https://www.useclint.com/llms.txt |
| Canal oficial no YouTube, https://www.youtube.com/@useclint | Só os títulos de 7 vídeos, pelo oEmbed público; o conteúdo não foi acessado |

Ficaram de fora o blog (fora do ar nas tentativas), a comunidade e a área de conteúdo (exigem login), o quadro de sugestões (desativado) e o conteúdo dos vídeos (o YouTube pediu login, e a restrição não foi contornada). O detalhe está no [documento de lacunas](09-lacunas-de-investigacao.md).

Os links curtos da central de ajuda, no formato `https://ajuda.clint.digital/pt-BR/articles/<número>`, redirecionam para o artigo completo.

## Como cada afirmação foi classificada

| Classificação | Quando é usada |
|---|---|
| Confirmada por documentação oficial | Está descrita na central de ajuda ou na referência da API. Quando a fonte oficial é texto de venda, aparece o qualificador "texto promocional" |
| Confirmada por demonstração | Aparece em captura de tela ou vídeo oficial. Nesta pesquisa, só capturas de tela da central de ajuda |
| Confirmada por teste autorizado | Verificada numa conta autorizada. Nenhum item ainda, nenhum teste foi feito |
| Inferência técnica | Dedução a partir de evidências, sempre sinalizada como tal |
| Não verificada | Afirmada em algum lugar, sem como conferir |
| Não identificada | Procurada nas fontes lidas e não encontrada |

Nenhuma inferência sobre a arquitetura interna da Clint é apresentada como fato. Quando um documento fala em "provável", "sugere" ou "inferência", é exatamente isso.

## Cuidados de leitura

A Clint lançou uma versão nova da plataforma, e a anterior deixou de funcionar em 02/11/2026. Muitos manuais ainda descrevem telas da versão anterior, então tudo o que depende de tela tem prazo de validade.

Cerca de 40% dos artigos aparecem como atualizados em 16/09/2026 no mesmo minuto, inclusive textos com capturas de 2023. A data de atualização não prova revisão.

Regras de WhatsApp vêm da Meta e mudam com frequência. Preços e limites citados aqui valem como "o que a Clint publicou, na data indicada", e precisam ser conferidos na fonte da Meta antes de qualquer decisão.

O código do Studio Gestão não foi auditado. Nenhum documento afirma o que o Studio Gestão tem ou deixa de ter; as oportunidades vêm com a pergunta que a auditoria do código precisa responder.

## Restrições respeitadas

Nada foi alterado no Studio Gestão, nenhuma funcionalidade foi desenvolvida, nenhum serviço foi contratado, nenhum pagamento foi feito, nenhuma mensagem foi enviada, nenhum dado pessoal real foi usado, nenhuma autenticação ou restrição de acesso foi contornada, nenhum código privado ou proprietário foi buscado ou copiado. Esta pasta existe só na branch de pesquisa e não mexe na página de vendas do workshop.
