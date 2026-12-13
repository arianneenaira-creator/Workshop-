# 08. Matriz de evidências

A matriz liga cada achado da pesquisa à fonte que o sustenta e diz, sem enfeite, que tipo de prova existe por trás dele. Ela está completa em [`08-matriz-de-evidencias.csv`](08-matriz-de-evidencias.csv), com 581 linhas e as colunas id, achado, grupo, classificação, tipo de fonte, link da fonte, data da fonte, confiança e observação.

Pensa comigo sobre o porquê disso. Num estudo de concorrente é muito fácil uma promessa de site virar, três conversas depois, "a Clint faz tal coisa". A matriz existe para que qualquer pessoa consiga voltar da frase até a fonte, e saber se aquilo foi lido num manual com passo a passo, visto numa captura de tela, deduzido por nós ou apenas prometido numa página de venda.

## Como as linhas foram montadas

| Prefixo do id | O que é | Linhas |
|---|---|---|
| AUT, IA, WOC, ATD, CRM, INT, EQP, API, SITE | Funcionalidades do [inventário](02-inventario-funcional.md), uma por linha | 453 |
| EP | Operações da referência da API, uma por linha (método, caminho, escopos, flags e restrições) | 90 |
| DEM | Elementos de interface confirmados por capturas de tela oficiais | 7 |
| INF | Inferências técnicas que aparecem nos documentos, registradas para não virarem fato | 11 |
| NV | Afirmações não verificadas (estatísticas e promessas sem método, fontes que não abriram) | 10 |
| NI | Coisas procuradas em todas as fontes e não encontradas | 10 |

## Distribuição por classificação

| Classificação | Linhas | O que significa aqui |
|---|---|---|
| Confirmada por documentação oficial | 511 | Descrita em artigo da central de ajuda ou na referência da API |
| Confirmada por documentação oficial (texto promocional) | 18 | A fonte é oficial, mas o texto é de venda; vale como intenção declarada da Clint, não como comportamento comprovado |
| Confirmada por documentação oficial (descrição sem passo a passo) | 9 | O artigo cita a funcionalidade sem mostrar como ela funciona |
| Confirmada por demonstração (captura oficial) | 7 | Aparece em captura de tela publicada pela Clint, válida para a data da captura |
| Confirmada por teste autorizado | 0 | Nenhum teste com conta foi feito; o [plano de testes](10-plano-de-testes.md) existe para preencher esta linha |
| Inferência técnica | 11 | Dedução nossa a partir de evidências; precisa de teste |
| Não verificada | 15 | Afirmada em algum lugar, sem como conferir (inclui as linhas do inventário marcadas assim) |
| Não identificada | 10 | Procurada e não encontrada nas fontes lidas, o que não prova que não exista |

A última linha merece cuidado. "Não identificada" quer dizer que nenhuma fonte pública lida descreve aquilo, e só isso. A funcionalidade pode existir dentro da conta sem documentação, e só um teste responde.

## Distribuição por tipo de fonte

| Tipo de fonte | Linhas |
|---|---|
| Central de ajuda oficial (ajuda.clint.digital) | 448 |
| Referência oficial da API (clint-api.readme.io) | 103 |
| Site comercial oficial (useclint.com) | 11 |
| Capturas de tela da central de ajuda | 7 |
| Busca em todas as fontes lidas, sem resultado | 10 |
| Outras (blog e canal de vídeo, que não abriram) | 2 |

As linhas da central de ajuda citam 368 artigos diferentes, de um total de 430 lidos (o índice completo está em [`anexos/indice-artigos-central-de-ajuda.csv`](anexos/indice-artigos-central-de-ajuda.csv)). Pela data de atualização, 245 dessas linhas vêm de artigos de 2026, 103 de 2025, 77 de 2024 e 21 de 2023. Lembrando que a data de 2026 nem sempre é sinal de revisão, já que cerca de 40% dos artigos foram republicados em lote em 16/09/2026, como explicado no [documento de lacunas](09-lacunas-de-investigacao.md).

## Confiança

A confiança é independente da classificação. Uma funcionalidade pode estar confirmada por documentação oficial e ter confiança média, quando o artigo é antigo, foi republicado sem revisão, descreve a versão anterior da plataforma (que deixou de funcionar em 02/11/2026) ou contradiz outro artigo. Das 439 linhas que vêm das notas por módulo, 335 têm confiança alta, 93 média e 11 baixa, e as linhas de API têm confiança alta, já que a referência é gerada a partir da especificação OpenAPI publicada.

## Os achados que dependem de uma só fonte

Algumas regras importantes aparecem em uma única fonte e merecem ser tratadas como frágeis até um teste confirmar. As principais são a suspensão de 30 minutos das automações quando o atendente responde (https://ajuda.clint.digital/pt-BR/articles/12070107, contradita por um artigo mais antigo), a regra de que excluir uma etapa num modelo usado por várias origens exclui a etapa em todas elas (https://ajuda.clint.digital/pt-BR/articles/10366387), a recusa de mover um negócio para uma origem onde o contato já tem negócio (só na referência da API, https://clint-api.readme.io/reference/post_v1-deals-id) e a desativação do webhook de saída depois de 3 falhas (nota de integrações). Todas têm teste previsto no plano.

## Como atualizar a matriz depois dos testes

Quando um teste do [plano](10-plano-de-testes.md) for executado, a linha correspondente ganha a classificação "Confirmada por teste autorizado", a data do teste na coluna de data e, na observação, o código do teste e o nome do arquivo da evidência (captura com data e hora). Se o teste contradisser a documentação, a linha antiga fica, com observação apontando para a nova, assim o histórico da investigação não se perde.
