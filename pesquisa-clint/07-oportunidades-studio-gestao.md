# 07. Oportunidades para o Studio Gestão

Coleta encerrada em 13/12/2026. Fontes públicas da Clint CRM: central de ajuda (https://ajuda.clint.digital), referência da API (https://clint-api.readme.io) e site comercial (https://www.useclint.com). Nada foi testado em conta e nada foi implementado; este é um documento de decisão, para ser lido antes da auditoria do código do Studio Gestão.

Este documento transforma o que a Clint mostra publicamente em oportunidades para um estúdio que atende noivas, madrinhas, atendimentos sociais, alunas de cursos profissionais e mentorias. Cada oportunidade diz o que inspira na Clint, com a força da evidência, o que o estúdio ganha com exemplos do dia a dia, o que pode dar errado e qual pergunta a auditoria do código precisa responder antes de qualquer decisão.

Uma regra atravessa o texto inteiro: o código do Studio Gestão ainda não foi auditado. Por isso nenhuma frase aqui afirma que o Studio Gestão tem ou não tem alguma coisa. Tudo está formulado como avaliar, considerar ou confirmar na auditoria, e a última coluna de cada oportunidade é justamente a pergunta que essa auditoria deve responder.

Arquivos irmãos: [inventário funcional](02-inventario-funcional.md) com as 453 funcionalidades, [matriz de evidências](08-matriz-de-evidencias.csv) e [lacunas de investigação](09-lacunas-de-investigacao.md), de onde vêm os códigos L01, L02 e seguintes citados abaixo. A versão tabular deste documento está em [07-oportunidades-studio-gestao.csv](07-oportunidades-studio-gestao.csv).

## 1. Como ler

A classificação da evidência segue a mesma escala dos outros entregáveis, e ela importa mais do que parece: uma oportunidade inspirada num passo a passo documentado é bem diferente de uma inspirada numa frase de site.

| Classificação | O que quer dizer aqui |
|---|---|
| Confirmada por documentação oficial | Descrita em artigo da central de ajuda ou na referência da API, com tela, regra ou comportamento |
| Confirmada por documentação oficial, texto promocional | Aparece em artigo de tom comercial ou no site, sem passo a passo; vale como intenção declarada da Clint, não como comportamento comprovado |
| Confirmada por demonstração | Vista em captura de tela oficial; nenhum vídeo pôde ser assistido |
| Inferência técnica | Dedução a partir de fontes oficiais, sem confirmação direta |
| Não verificada | Citada de passagem, sem detalhe suficiente |
| Não identificada | Procurada e não encontrada em nenhuma fonte pública |

Complexidade e prioridade são estimativas relativas, feitas sem conhecer o código. Complexidade baixa quer dizer ajuste de regra ou de tela sobre estrutura que provavelmente já existe num sistema de gestão; média, estrutura de dados nova ou integração com um provedor; alta, motor novo, várias integrações ou IA agindo no mundo real. Prioridade alta marca o que reduz falta, erro diante da cliente ou risco legal; média, ganho operacional claro; baixa, o que depende de outras peças ou tem retorno incerto. A auditoria pode mudar qualquer uma dessas notas.

Muitos manuais da Clint descrevem telas da versão anterior, que deixou de estar disponível depois de 02/11/2026 (https://ajuda.clint.digital/pt-BR/articles/17604347), e cerca de 40% dos artigos foram republicados em lote em 16/09/2026. Quando uma inspiração depende de um passo que pode ter mudado, isso está dito na linha da evidência.

## 2. Visão geral

São 43 oportunidades em 11 temas.

| Tema | Quantidade | Oportunidades |
|---|---|---|
| Automações | 7 | OP-01, OP-02, OP-03, OP-04, OP-05, OP-06, OP-07 |
| IA e assistente | 5 | OP-08, OP-09, OP-10, OP-11, OP-12 |
| Atendimento WhatsApp e Instagram | 4 | OP-13, OP-14, OP-15, OP-16 |
| Campanhas e conformidade com a Meta | 4 | OP-17, OP-18, OP-19, OP-20 |
| CRM e funil por tipo de serviço | 5 | OP-21, OP-22, OP-23, OP-24, OP-25 |
| Agenda e confirmação | 3 | OP-26, OP-27, OP-28 |
| Indicadores | 3 | OP-29, OP-30, OP-31 |
| Equipe e permissões | 3 | OP-32, OP-33, OP-34 |
| Integrações e API | 3 | OP-35, OP-36, OP-37 |
| Segurança e auditoria | 3 | OP-38, OP-39, OP-40 |
| Experiência de uso | 3 | OP-41, OP-42, OP-43 |

| ID | Oportunidade | Tema | Complexidade | Prioridade |
|---|---|---|---|---|
| OP-01 | Cadência pela data do evento que se recalcula quando a data muda | Automações | Alta | Alta |
| OP-02 | Retomada de orçamento que para sozinha quando a cliente responde | Automações | Média | Alta |
| OP-03 | Caminhos para mensagem não entregue, número inválido e silêncio | Automações | Média | Alta |
| OP-04 | Histórico de execução por cliente e por fluxo | Automações | Média | Alta |
| OP-05 | Modo de teste para fluxos e agentes antes de publicar | Automações | Alta | Média |
| OP-06 | Versão publicada e travas contra duplicidade e laço | Automações | Alta | Média |
| OP-07 | Pausa das automações quando a equipe assume a conversa | Automações | Média | Alta |
| OP-08 | Agente de primeira resposta com escopo fechado e passagem para humano com resumo | IA e assistente | Alta | Média |
| OP-09 | Base de conhecimento por linha de serviço, com responsável e data de revisão | IA e assistente | Média | Média |
| OP-10 | Extração de dados da conversa para campos, com confirmação humana | IA e assistente | Média | Média |
| OP-11 | Teto de gasto e extrato de consumo de IA | IA e assistente | Média | Alta |
| OP-12 | Assistente interno que resume, sugere e só executa com aprovação | IA e assistente | Alta | Baixa |
| OP-13 | Caixa única com histórico por cliente, e não por canal | Atendimento WhatsApp e Instagram | Alta | Média |
| OP-14 | Indicador de janela e escolha explícita entre mensagem livre e modelo | Atendimento WhatsApp e Instagram | Média | Alta |
| OP-15 | Setores, responsável, espera, notas internas e respostas rápidas | Atendimento WhatsApp e Instagram | Média | Média |
| OP-16 | Ficha da cliente ao lado da conversa | Atendimento WhatsApp e Instagram | Média | Média |
| OP-17 | Consentimento e pedido de saída com lista de bloqueio | Campanhas e conformidade com a Meta | Média | Alta |
| OP-18 | Biblioteca de modelos com categoria, variáveis e proteção de dependências | Campanhas e conformidade com a Meta | Média | Alta |
| OP-19 | Campanhas em lotes, com limite diário, saúde do número e custo previsto | Campanhas e conformidade com a Meta | Média | Média |
| OP-20 | Relatório de campanha em funil até a venda | Campanhas e conformidade com a Meta | Média | Baixa |
| OP-21 | Funis por linha de serviço com modelo de etapas e cadência de atividades | CRM e funil por tipo de serviço | Média | Alta |
| OP-22 | Regra de unicidade por funil e vínculo entre noiva e madrinhas | CRM e funil por tipo de serviço | Média | Alta |
| OP-23 | Campos obrigatórios por etapa e motivo de perda obrigatório | CRM e funil por tipo de serviço | Baixa | Média |
| OP-24 | Alerta de tempo parado e fila de próximo atendimento | CRM e funil por tipo de serviço | Baixa | Média |
| OP-25 | Deduplicação, mescla e normalização de telefone | CRM e funil por tipo de serviço | Média | Média |
| OP-26 | Lembrete com botões Confirmar, Remarcar e Cancelar, e registro de falta | Agenda e confirmação | Média | Alta |
| OP-27 | Agendamento pela IA com as regras de agenda do estúdio | Agenda e confirmação | Alta | Baixa |
| OP-28 | Sincronização com agenda externa por profissional | Agenda e confirmação | Média | Média |
| OP-29 | Indicadores com fórmula escrita e lista por trás de cada número | Indicadores | Média | Média |
| OP-30 | Metas e projeção que respeitem a sazonalidade | Indicadores | Baixa | Baixa |
| OP-31 | Origem da cliente até o fechamento e conversão devolvida aos anúncios | Indicadores | Média | Baixa |
| OP-32 | Perfis de permissão por bloco e por funil, com desligamento seguro | Equipe e permissões | Média | Alta |
| OP-33 | Disponibilidade da profissional ligada à distribuição de contatos | Equipe e permissões | Média | Média |
| OP-34 | Atribuição de venda e base para comissão | Equipe e permissões | Média | Baixa |
| OP-35 | Entrada de integrações com histórico, conteúdo visível e reprocessamento | Integrações e API | Média | Média |
| OP-36 | Saída de integrações assinada, com registro, reenvio e tokens com escopo | Integrações e API | Média | Alta |
| OP-37 | Pagamentos e checkouts tratados como sequência de estados | Integrações e API | Alta | Média |
| OP-38 | Trilha de auditoria geral | Segurança e auditoria | Média | Alta |
| OP-39 | Segundo fator de autenticação, sessões e revogação imediata | Segurança e auditoria | Média | Alta |
| OP-40 | LGPD aplicada aos dados do estúdio | Segurança e auditoria | Média | Alta |
| OP-41 | Separar “Minha conta” de “Configurações do estúdio” e avisar efeito colateral | Experiência de uso | Baixa | Baixa |
| OP-42 | Implantação guiada e importação de planilha com decisões de duplicidade | Experiência de uso | Média | Média |
| OP-43 | Visão móvel para a profissional em campo | Experiência de uso | Alta | Média |

## 3. Automações

Automação num estúdio de beleza tem um eixo claro, a data do serviço, e um risco claro, falar com a cliente na hora errada. As oportunidades abaixo tratam primeiro de acertar o momento e de enxergar o que aconteceu, depois de testar e versionar.

### OP-01. Cadência pela data do evento que se recalcula quando a data muda

Num estúdio que atende noivas, quase tudo gira em torno de uma data, a do casamento, e essa data muda mais do que parece, o casamento é adiado, a prova de maquiagem é antecipada, a madrinha entra no pacote a três semanas do evento. Um lembrete calculado uma vez e esquecido no sistema vira o pior tipo de erro, a mensagem certa no dia errado.

**O que avaliar.** Considerar uma cadência disparada pela data do evento (por exemplo D-90, D-30, D-7, D-1 e D+1), com cada agendamento identificado de forma única e recalculado sempre que a data for alterada.

**No estúdio.** A noiva que adiou o casamento de maio para setembro não recebe em abril o lembrete de prova de maquiagem; a aluna com aula remarcada recebe o aviso da nova data; o D+1 pede avaliação e indicação enquanto a lembrança está fresca.

| | |
|---|---|
| Inspiração na Clint | Gatilho baseado em data com deslocamento antes, depois ou no dia, janela de dias e horários e repetição anual; ao republicar, os agendamentos são reconciliados sem perder os pendentes, cada agendamento tem identificador único e a mudança do campo atualiza o agendamento. O atraso “Até um campo de data” lê a data quando o contato chega nele, e a reentrada substitui o agendamento sem duplicar envios. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/15436623 e https://ajuda.clint.digital/pt-BR/articles/15460229. O que acontece com datas já passadas e com registros preenchidos antes da publicação não está documentado (lacuna L14). |
| Riscos e cuidados | Data passada ou vazia precisa de regra explícita (pular ou interromper); fuso de casamentos em outra cidade ou país; fora da janela de 24 horas o WhatsApp Oficial só aceita modelo aprovado, com custo por mensagem entregue; lembrete de aniversário de casamento é mensagem de Marketing e pede consentimento. |
| Dependências | Campo de data do evento confiável e obrigatório na etapa certa (OP-23); modelos de mensagem aprovados (OP-18); histórico de execução (OP-04). |
| Complexidade | Alta |
| Prioridade sugerida | Alta |
| Pergunta para a auditoria do código | O Studio Gestão já agenda lembretes a partir da data do evento e recalcula esses agendamentos, sem duplicar envios, quando a data muda? |

### OP-02. Retomada de orçamento que para sozinha quando a cliente responde

Orçamento de noiva esfria rápido, e a retomada manual depende da memória de quem atendeu. O erro clássico do automático é o oposto, a noiva respondeu às 10h e às 14h recebe “oi, conseguiu ver nosso orçamento?”, o que passa descuido para quem está decidindo com quem vai fechar.

**O que avaliar.** Considerar retomadas automáticas em intervalos configuráveis (por exemplo 1, 3 e 7 dias) que se cancelam sozinhas quando a cliente responde, contam a partir da última mensagem enviada pelo estúdio e respeitam o horário de funcionamento. O mesmo mecanismo serve para a mensagem que a profissional agenda à mão.

**No estúdio.** Madrinhas que pediram valores e sumiram recebem uma retomada educada; a aluna que perguntou sobre parcelamento do curso não fica sem resposta no fim de semana; nada sai de madrugada.

| | |
|---|---|
| Inspiração na Clint | Gatilho de contato sem responder (de 1 minuto a 30 dias, uma vez ou repetido), escolhendo de quem conta a última mensagem (atendente, agente, automação ou campanha), com contagem que pode pausar fora do horário. Na API, mensagem agendada pode ficar sem envio com o motivo CONTACT_REPLIED, que pelo nome indica resposta do contato antes do envio (a referência não explica o valor; inferência). Condição de horário atual com dias da semana e fuso. |
| Evidência e fonte | Confirmada por documentação oficial em artigo de tom comercial, sem o nome exato da tela: https://ajuda.clint.digital/pt-BR/articles/18621500. Cancelamento por resposta confirmado na API: https://clint-api.readme.io/reference/post_v2-messages-scheduled (que a tela siga a mesma regra é inferência técnica). Horário: https://ajuda.clint.digital/pt-BR/articles/15607272. |
| Riscos e cuidados | Retomada demais gera bloqueios e o erro 131049 da Meta; fora da janela exige modelo, com custo; precisa respeitar pedido de saída (OP-17); a regra de quem enviou por último tem de ser clara para que uma mensagem automática não reinicie a contagem. |
| Dependências | Registro confiável de mensagens recebidas e enviadas por cliente; OP-17; OP-18; OP-07. |
| Complexidade | Média |
| Prioridade sugerida | Alta |
| Pergunta para a auditoria do código | O Studio Gestão já cancela um follow-up agendado quando a cliente responde, e respeita o horário de funcionamento nos envios automáticos? |

### OP-03. Caminhos para mensagem não entregue, número inválido e silêncio

Um lembrete que não chegou é pior do que lembrete nenhum, a equipe acha que avisou e a cliente não sabe de nada. Na véspera de uma prova de maquiagem, isso vira horário vazio na agenda.

**O que avaliar.** Avaliar se cada envio automático pode seguir caminhos diferentes conforme o resultado: entregue, bloqueio temporário com nova tentativa, número sem WhatsApp, e sem resposta dentro de um prazo.

**No estúdio.** Lembrete de prova não entregue gera tarefa para a recepção ligar; número inválido de madrinha é marcado para correção do cadastro; a noiva que não respondeu à confirmação em 4 horas entra na lista de contato humano.

| | |
|---|---|
| Inspiração na Clint | Nó de envio com caminhos para bloqueio temporário (reenviar em 24 horas ou seguir), contato sem WhatsApp ou número inválido (tag, mudança de etapa, lista de bloqueio) e “Se o contato não responder”, com prazo contado a partir da entrega. Os códigos 131049, 130472, 131048, 131056, 130429 e 80007 entram no reenvio. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/16107937 (atualizado em 29/07/2026). A lista de códigos vem da Meta e pode mudar. |
| Riscos e cuidados | Reenvio cego pode piorar a reputação do número; na Clint, aguardar resposta é incompatível com capturar dados no mesmo passo, conflito de desenho que vale evitar; códigos de erro da Meta pedem tabela atualizável. |
| Dependências | Recebimento dos estados de entrega do provedor de WhatsApp (enviado, entregue, lido, erro); OP-04. |
| Complexidade | Média |
| Prioridade sugerida | Alta |
| Pergunta para a auditoria do código | O Studio Gestão já recebe e guarda o status de entrega de cada mensagem automática e permite reagir quando ela falha ou fica sem resposta? |

### OP-04. Histórico de execução por cliente e por fluxo

Quando a madrinha diz que não recebeu o aviso, alguém precisa responder em um minuto o que aconteceu, se ela entrou no fluxo, em que passo parou, qual mensagem saiu e por que outra não saiu. Sem isso, cada reclamação vira investigação, e a confiança da equipe na automação cai.

**O que avaliar.** Considerar um registro de execução que mostre, por cliente e por fluxo, cada passo percorrido, data e hora, resultado e motivo de cada parada, com visão somada por bloco e exportação.

**No estúdio.** A recepção abre a ficha da noiva e lê “lembrete D-7 enviado às 10h02, entregue, lido”; a gestora vê que 40 madrinhas pararam no passo de confirmação e exporta a lista para ligar.

| | |
|---|---|
| Inspiração na Clint | Insights por gatilho e por bloco, com exportação em CSV dos contatos de cada bloco; o histórico da automação registra sucesso ou erro do envio de conversão para a Meta, com evento, valor e canal; a lista de bloqueio registra o motivo do envio ignorado. Uma tela de log por contato não aparece em nenhum artigo. |
| Evidência e fonte | Confirmada por documentação oficial para Insights e exportação: https://ajuda.clint.digital/pt-BR/articles/12601916 e https://ajuda.clint.digital/pt-BR/articles/15890522; histórico do envio de conversão: https://ajuda.clint.digital/pt-BR/articles/15263583. Log por contato: Não identificada (L07). |
| Riscos e cuidados | O volume de registros cresce rápido; é preciso definir retenção (LGPD) e quem vê o quê; não guardar conteúdo sensível sem necessidade. |
| Dependências | Motor de automações com identificador por execução; OP-38 para retenção e acesso. |
| Complexidade | Média |
| Prioridade sugerida | Alta |
| Pergunta para a auditoria do código | O Studio Gestão já registra histórico de execução por cliente em suas automações, com o motivo de cada envio não realizado? |

### OP-05. Modo de teste para fluxos e agentes antes de publicar

A própria Clint recomenda testar uma automação com um negócio real antes de aplicar em larga escala. Pensa comigo: num estúdio, o negócio real é uma noiva de verdade, e o teste que dá errado chega no WhatsApp dela.

**O que avaliar.** Avaliar um modo de simulação em que um fluxo ou um agente rode com clientes fictícias, mostrando o caminho que seria seguido e as mensagens que sairiam, sem enviar nada e sem cobrar nada.

**No estúdio.** Antes de ligar a cadência das madrinhas, a gestora simula três perfis (data próxima, sem data, número estrangeiro) e vê o que cada uma receberia; o agente é testado com uma aluna fictícia pedindo desconto.

| | |
|---|---|
| Inspiração na Clint | Para automações, nenhum modo de teste documentado, só a recomendação de testar com negócio real e de duplicar o fluxo para variações. Para agentes, artigo de tom comercial descreve a aba Testar, com bateria de clientes fictícios criados pela Aura e regras de avaliação de cada conversa. |
| Evidência e fonte | Fluxos: Não identificada (L19); recomendação em https://ajuda.clint.digital/pt-BR/articles/13892138. Agentes: Confirmada por documentação oficial em texto promocional, https://ajuda.clint.digital/pt-BR/articles/18700333 (custo do teste não documentado, L25). |
| Riscos e cuidados | Simulação que diverge do comportamento real dá falsa segurança; testes de IA consomem e pedem teto; dados fictícios não podem contaminar relatórios. |
| Dependências | Motor de automações capaz de rodar sem efeito; OP-04; OP-11 para o custo dos testes de IA. |
| Complexidade | Alta |
| Prioridade sugerida | Média |
| Pergunta para a auditoria do código | O Studio Gestão tem alguma forma de testar uma automação ou um agente sem enviar mensagem para cliente real? |

### OP-06. Versão publicada e travas contra duplicidade e laço

Uma noiva entra no fluxo em janeiro para um casamento em outubro. Se a gestora mudar o fluxo em março, é preciso saber se ela segue a regra antiga ou a nova, e garantir que mover uma etapa dentro de um fluxo não dispare outro que move de volta, um laço capaz de mandar a mesma mensagem dez vezes.

**O que avaliar.** Considerar rascunho e publicação com versões numeradas, regra explícita de qual versão vale para quem já está no meio do fluxo, e travas contra duplicidade (não criar negócio se já existe) e contra laço entre fluxos.

**No estúdio.** Ajustar o texto do lembrete de prova não quebra o percurso de quem já está em andamento; a madrinha não recebe dois convites porque dois fluxos reagiram ao mesmo evento.

| | |
|---|---|
| Inspiração na Clint | Rascunho até publicar; cada publicação gera versão com histórico; quem entrou segue a versão ativa no momento da entrada, e condições novas não valem para quem está num atraso; condição “Não possui negócio” antes de “Criar negócio”; boas práticas pedem evitar várias automações para o mesmo evento. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/13892138, https://ajuda.clint.digital/pt-BR/articles/15460229 e https://ajuda.clint.digital/pt-BR/articles/15502817. Restaurar versão: Não verificada (L08). Proteção contra laço: Não identificada (L18). Reentrada no mesmo fluxo: Não identificada (L05). |
| Riscos e cuidados | Versões antigas vivas por meses aumentam o custo de manutenção; migrar à força quem está no meio pode disparar mensagens fora de hora. |
| Dependências | OP-04; OP-05. |
| Complexidade | Alta |
| Prioridade sugerida | Média |
| Pergunta para a auditoria do código | O Studio Gestão versiona suas automações e impede que um fluxo dispare outro em laço ou crie registros duplicados? |

### OP-07. Pausa das automações quando a equipe assume a conversa

A maquiadora está negociando com a noiva um ajuste no pacote, conversa delicada, e no meio chega uma mensagem automática perguntando se ela já viu a tabela. A cliente percebe na hora que ninguém está olhando o conjunto.

**O que avaliar.** Avaliar uma pausa de automações por cliente, manual (por tempo definido ou sem prazo) e automática quando alguém da equipe responde, com retomada explícita e visível na conversa.

**No estúdio.** Durante a negociação de desconto ou uma reclamação, só a profissional fala; depois do fechamento, a cadência de pós-venda volta a valer.

| | |
|---|---|
| Inspiração na Clint | Suspender automações de um contato por segundos, minutos, horas, dias ou sem prazo, com “Reiniciar automações”; suspensão automática de 30 minutos quando o atendente responde pelo chat; quem foi suspenso não volta ao ponto em que estava, só reentra pelo gatilho; filtro Suspensas no Atendimento. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/12070107. Um artigo de 2025 diz que não havia suspensão automática (https://ajuda.clint.digital/pt-BR/articles/11672609), contradição registrada. O que o agente de IA faz quando um humano entra: Não identificada (L23). |
| Riscos e cuidados | Pausar demais esconde lembretes importantes, como a confirmação da véspera do evento; a regra de retomada precisa ser clara para não perder a cadência. |
| Dependências | Distinção técnica entre mensagem humana e automática; OP-04. |
| Complexidade | Média |
| Prioridade sugerida | Alta |
| Pergunta para a auditoria do código | O Studio Gestão já pausa as automações de uma cliente quando a equipe assume a conversa, e mostra essa pausa na tela? |

## 4. IA e assistente

IA ajuda quando tem escopo, fonte confiável e limite de custo, e atrapalha quando responde com segurança o que não sabe. Aqui a ordem importa, primeiro o que a IA pode ler e quanto pode gastar, depois o que ela pode fazer.

### OP-08. Agente de primeira resposta com escopo fechado e passagem para humano com resumo

Muita noiva escreve à noite, e a primeira resposta rápida pesa na escolha. Ao mesmo tempo, um agente que inventa preço, promete data já ocupada ou responde sobre alergia sem cuidado cria um problema maior do que a demora.

**O que avaliar.** Considerar um agente de IA para primeira resposta e qualificação (tipo de serviço, data, local, número de pessoas), com escopo fechado, lista do que ele não pode fazer e passagem para a profissional, com resumo, quando o assunto sair do escopo.

**No estúdio.** Às 23h a noiva recebe resposta, informa data e cidade, e de manhã a consultora encontra um resumo pronto; perguntas sobre alergia, desconto ou reclamação vão direto para uma pessoa.

| | |
|---|---|
| Inspiração na Clint | Agentes com instruções de até 5.000 caracteres, base de conhecimento, modelo e criatividade configuráveis, transições por resposta com caminho obrigatório para “Sem resposta”; fora da janela a IA só envia modelo. Artigos de tom comercial descrevem passagem ao humano com resumo quando o lead pede uma pessoa ou a situação exige. |
| Evidência e fonte | Configuração: Confirmada por documentação oficial, https://ajuda.clint.digital/pt-BR/articles/12052502 e https://ajuda.clint.digital/pt-BR/articles/12044946 (passos da versão anterior, desativada em 02/11/2026, as telas podem ter mudado). Passagem com resumo: texto promocional, https://ajuda.clint.digital/pt-BR/articles/18594697. Regras de transferência e de pausa: Não identificada (L22, L23, L24). |
| Riscos e cuidados | Invenção de preço ou disponibilidade; alergias e condições de pele são dados sensíveis pela LGPD; custo por conversa; a cliente precisa saber que fala com um assistente; regras da Meta sobre janela e automação. |
| Dependências | OP-09; OP-10; OP-11; OP-13; OP-16. |
| Complexidade | Alta |
| Prioridade sugerida | Média |
| Pergunta para a auditoria do código | O Studio Gestão já tem algum fluxo de IA respondendo clientes, com limite de escopo e regra escrita de passagem para humano? |

### OP-09. Base de conhecimento por linha de serviço, com responsável e data de revisão

O agente responde com o que leu. Se a tabela de pacotes de madrinhas mudou em agosto e o arquivo antigo continua na base, ele vai cotar o preço antigo com toda a segurança.

**O que avaliar.** Avaliar bases de conhecimento separadas por linha (noivas, social, cursos, mentorias, políticas de sinal e remarcação), cada documento com responsável e data de revisão, e aviso quando o prazo vencer. A mesma fonte pode alimentar o agente e o assistente interno (OP-12).

**No estúdio.** A política de remarcação de prova de maquiagem fica num lugar só, usada pelo agente e pela equipe; a tabela de cursos da turma nova substitui a anterior sem deixar resto.

| | |
|---|---|
| Inspiração na Clint | Bases criadas, nomeadas e vinculadas ao agente, com até 50 arquivos de 4 MB; formatos aceitos, URLs e sincronização não aparecem. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/12052517 (passos da versão anterior). Se o limite é por base ou por conta: Não identificada (L21). |
| Riscos e cuidados | Documento desatualizado vira resposta errada com tom confiante; preço dentro de imagem não é lido de forma confiável; misturar política interna com texto público. |
| Dependências | OP-08; cadastro de pacotes e preços como fonte única, se existir. |
| Complexidade | Média |
| Prioridade sugerida | Média |
| Pergunta para a auditoria do código | Onde o Studio Gestão guarda hoje preços, pacotes e políticas, e existe uma fonte única que um agente de IA poderia consultar? |

### OP-10. Extração de dados da conversa para campos, com confirmação humana

A data do casamento, o local, o horário da cerimônia e o número de madrinhas costumam estar espalhados em dez mensagens. Quando viram campo, o resto do sistema funciona, cadência, agenda, orçamento; quando ficam só no chat, alguém precisa reler tudo.

**O que avaliar.** Considerar que a IA proponha o preenchimento de campos a partir da conversa, com descrição de cada campo, e que a profissional confirme antes que valores críticos (data do evento, valor) disparem automações.

**No estúdio.** Depois da conversa inicial, a ficha da noiva já tem data, cidade e número de madrinhas para revisão; a data só passa a valer para a cadência depois de confirmada.

| | |
|---|---|
| Inspiração na Clint | Mapeamento de campos personalizados, com descrição, para a IA preencher durante a conversação; artigos de tom comercial citam preenchimento do CRM a partir de transcrição. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/12044946 (tipos de campo suportados não documentados). Preenchimento por transcrição: texto promocional, https://ajuda.clint.digital/pt-BR/articles/18630764. |
| Riscos e cuidados | Data lida errado (“dia 12”, de qual mês?) dispara a cadência errada; formato de data e fuso; custo de IA; registro de quem confirmou. |
| Dependências | OP-01; OP-23; OP-38. |
| Complexidade | Média |
| Prioridade sugerida | Média |
| Pergunta para a auditoria do código | O Studio Gestão já preenche campos da cliente a partir de mensagens, e existe confirmação antes que esses campos disparem automações? |

### OP-11. Teto de gasto e extrato de consumo de IA

Custo de IA cresce em silêncio, uma campanha que traz 300 respostas num fim de semana pode consumir o orçamento do mês. Sem teto e sem extrato, a primeira notícia é a fatura.

**O que avaliar.** Avaliar teto diário e mensal de gasto com IA, alerta antes de atingir, comportamento definido ao atingir (pausar e passar para uma pessoa) e extrato por agente, por dia e por cliente.

**No estúdio.** A gestora sabe quanto custou atender as noivas de março e decide se compensa manter o agente à noite; na alta temporada, o teto evita surpresa.

| | |
|---|---|
| Inspiração na Clint | Histórico de uso da Carteira com tipo, data, identificador, filtro e exportação em CSV; artigos de tom comercial descrevem teto diário e mensal, aviso por e-mail e pausa do agente até o período virar. A unidade de cobrança diverge entre artigos (por mensagem enviada pela IA em um, por conversa ou sessão em outro). |
| Evidência e fonte | Extrato: Confirmada por documentação oficial, https://ajuda.clint.digital/pt-BR/articles/12069761. Teto: texto promocional, https://ajuda.clint.digital/pt-BR/articles/18669172. Unidade de cobrança: contradição registrada (L25, L26). |
| Riscos e cuidados | Agente que pausa sem passar a conversa para alguém deixa a cliente sem resposta; preço dos modelos muda; testes também consomem. |
| Dependências | Medição de consumo por chamada e por conversa; OP-08. |
| Complexidade | Média |
| Prioridade sugerida | Alta |
| Pergunta para a auditoria do código | O Studio Gestão já mede o custo de cada chamada de IA e tem algum limite que impeça gasto acima do previsto? |

### OP-12. Assistente interno que resume, sugere e só executa com aprovação

A gestora quer perguntar “quais noivas de março ainda não fizeram prova?” e receber a lista, sem montar filtro. O risco aparece quando o assistente passa a agir, mover cinquenta noivas de etapa por engano é rápido e difícil de desfazer.

**O que avaliar.** Considerar um assistente interno que responda perguntas sobre os dados, resuma conversas e sugira respostas, e que só execute ações (mover etapa, criar tarefa, enviar mensagem) depois de mostrar o que vai fazer e receber aprovação, sempre dentro das permissões de quem pede.

**No estúdio.** Antes da prova, a maquiadora lê um resumo de três linhas da conversa com a noiva; a recepção pede uma sugestão de resposta sobre parcelamento do curso e revisa antes de enviar.

| | |
|---|---|
| Inspiração na Clint | Aura como copilota que analisa conversas, contatos e indicadores, monta funis e automações e executa ações no CRM a pedido; no Atendimento, sugere, reescreve e resume; o site diz que o usuário aprova antes de colocar em ação. |
| Evidência e fonte | Descrição sem passo a passo em documentação oficial: https://ajuda.clint.digital/pt-BR/articles/17604347. Aprovação prévia: texto promocional, https://www.useclint.com/clint-ia. Se respeita permissões e pede confirmação: Não identificada (L28). |
| Riscos e cuidados | Ação em massa por mal-entendido; dado mostrado a quem não tem permissão; custo por pergunta; resposta numérica sem fórmula conhecida. |
| Dependências | OP-32; OP-38; OP-29; OP-11. |
| Complexidade | Alta |
| Prioridade sugerida | Baixa |
| Pergunta para a auditoria do código | O Studio Gestão já tem algum assistente de IA interno, e as ações dele passam pelas mesmas permissões e pela mesma auditoria dos usuários? |

## 5. Atendimento WhatsApp e Instagram

A noiva escolhe a profissional também pelo jeito como é atendida. As oportunidades deste tema tratam de continuidade, a cliente não repete o que já contou, e de clareza para a equipe, que precisa saber o que pode mandar e quem está cuidando.

### OP-13. Caixa única com histórico por cliente, e não por canal

A noiva costuma começar comentando um post de maquiagem no Instagram, segue no Direct e fecha no WhatsApp. Se cada canal guarda um pedaço, a consultora pergunta de novo o que ela já contou.

**O que avaliar.** Avaliar uma caixa de entrada única para WhatsApp e Instagram (Direct, respostas a stories, comentários e menções), com histórico organizado por cliente.

**No estúdio.** A conversa da madrinha que respondeu a um story aparece junto com o pedido de orçamento que ela mandou no WhatsApp.

| | |
|---|---|
| Inspiração na Clint | Directs, respostas a stories, comentários e menções viram conversas, com ativação de comentários por conta de Instagram; caixa com abas por status, filtros e busca; o site afirma histórico por contato e não por canal. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/12062792, https://ajuda.clint.digital/pt-BR/articles/10371831 e https://ajuda.clint.digital/pt-BR/articles/8156771. Histórico por contato: texto promocional, https://www.useclint.com/conversas. |
| Riscos e cuidados | Unificar exige reconhecer a mesma pessoa entre o @ do Instagram e o telefone (OP-25); regras de mensagem do Instagram (janela de 7 dias, uma resposta privada por comentário); permissão por conta de Instagram. |
| Dependências | Integrações oficiais com Instagram e WhatsApp; OP-25; OP-14. |
| Complexidade | Alta |
| Prioridade sugerida | Média |
| Pergunta para a auditoria do código | O Studio Gestão recebe mensagens do Instagram e do WhatsApp no mesmo lugar, ligadas à mesma ficha de cliente? |

### OP-14. Indicador de janela e escolha explícita entre mensagem livre e modelo

A equipe tenta responder a noiva no dia seguinte e a mensagem não sai, sem explicação. A regra da Meta é simples de enunciar e difícil de lembrar no meio do dia: passadas 24 horas sem mensagem da cliente, só modelo aprovado.

**O que avaliar.** Considerar um indicador visível de janela aberta ou fechada (24 horas no WhatsApp Oficial, 7 dias no Instagram para mensagens humanas), filtro pela situação da janela e escolha explícita de modelo quando ela fechar.

**No estúdio.** A recepção vê que a janela da aluna fecha em 2 horas e responde antes; quando fechou, o sistema oferece o modelo de retomada em vez de falhar.

| | |
|---|---|
| Inspiração na Clint | Indicador no chat (fechada, mais de 5 horas, menos de 5 horas) e filtro dentro e fora da janela; no Instagram, janela de 7 dias com a marcação Human Agent; na API, mensagem livre fora da janela retorna erro WINDOW_CLOSED, sem troca automática para modelo. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/9518759, https://ajuda.clint.digital/pt-BR/articles/9917512 e https://clint-api.readme.io/reference/post_v2-messages-template. As regras da Meta podem ter mudado depois dos artigos. |
| Riscos e cuidados | Janela estendida de 72 horas para quem veio de anúncio e mudanças futuras da Meta; modelo de Marketing custa mais que Utilidade. |
| Dependências | Registro da hora da última mensagem da cliente por canal; OP-18. |
| Complexidade | Média |
| Prioridade sugerida | Alta |
| Pergunta para a auditoria do código | O Studio Gestão mostra à equipe se a janela de 24 horas do WhatsApp está aberta e oferece modelo aprovado quando ela fecha? |

### OP-15. Setores, responsável, espera, notas internas e respostas rápidas

Com noivas, alunas e financeiro no mesmo número, a pergunta “quem está cuidando disso?” aparece várias vezes por dia. Sem dono e sem nota, a cliente repete a história para cada pessoa.

**O que avaliar.** Avaliar setores de atendimento, responsável por conversa, estado em espera, transferência com nota interna, notas invisíveis para a cliente, respostas rápidas com anexo e assinatura de quem responde.

**No estúdio.** A recepção passa a noiva para a maquiadora responsável com a nota “prefere pele natural, alérgica a látex”; a tabela de pacotes em PDF sai em dois cliques; a cliente vê o nome de quem respondeu.

| | |
|---|---|
| Inspiração na Clint | Setores; troca de atendente e transferência de setor com nota; conversa em espera; notas internas com autor, sem edição; respostas rápidas com áudio de até 16 MB; assinatura por atendente. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/8306932, https://ajuda.clint.digital/pt-BR/articles/8770221, https://ajuda.clint.digital/pt-BR/articles/9072450, https://ajuda.clint.digital/pt-BR/articles/8307097 e https://ajuda.clint.digital/pt-BR/articles/8307050. Rodízio, fila, limite por atendente e SLA: Não identificada (L39). Variáveis em respostas rápidas: Não verificada (L40). |
| Riscos e cuidados | Nota interna com dado de saúde pede acesso restrito; nota sem edição protege a trilha, mas exige forma de correção. |
| Dependências | OP-32; OP-13. |
| Complexidade | Média |
| Prioridade sugerida | Média |
| Pergunta para a auditoria do código | O Studio Gestão já tem responsável por conversa, notas internas e transferência entre setores no atendimento? |

### OP-16. Ficha da cliente ao lado da conversa

Responder “que horas é a prova?” exige olhar a agenda; responder “quanto falta pagar?” exige olhar o financeiro. Se cada resposta pede trocar de tela, a conversa fica lenta e com erro.

**O que avaliar.** Considerar um painel lateral na conversa com os dados do negócio: pacote, data do evento, profissional, situação do sinal e das parcelas, próximas atividades e histórico.

**No estúdio.** Na mesma tela, a consultora vê que a noiva pagou o sinal, tem prova marcada para o dia 14 e ainda faltam duas parcelas.

| | |
|---|---|
| Inspiração na Clint | Coluna direita com ações rápidas, negócio selecionado, contato, negócio, notas, histórico e conversas de outros números; edição do negócio pelo próprio atendimento. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/8308454 e https://ajuda.clint.digital/pt-BR/articles/8341921. |
| Riscos e cuidados | Mostrar financeiro para quem não deveria ver (OP-32); dado defasado se a ligação com o financeiro não for imediata. |
| Dependências | Modelo de dados ligando cliente, negócio, agenda e financeiro; OP-32. |
| Complexidade | Média |
| Prioridade sugerida | Média |
| Pergunta para a auditoria do código | Na tela de conversa do Studio Gestão, a equipe já vê pacote, agenda e situação de pagamento da cliente? |

## 6. Campanhas e conformidade com a Meta

O mesmo número que confirma a prova da noiva é o que manda o convite da nova turma. Uma campanha mal dosada derruba a qualidade do número e atinge o atendimento inteiro, por isso consentimento e limites vêm antes de relatório.

### OP-17. Consentimento e pedido de saída com lista de bloqueio

Uma lista de ex-noivas e ex-alunas parece um ativo, mas mensagem de marketing para quem não pediu gera bloqueio, denúncia e queda de qualidade do número, e a LGPD pede base legal. O jeito mais barato de proteger o número é registrar quem aceitou e respeitar quem pediu para sair.

**O que avaliar.** Considerar registro de consentimento por cliente e por finalidade (lembretes de serviço, novidades, cursos), reconhecimento de pedido de saída com bloqueio dos envios de marketing e lista de bloqueio com motivo e data.

**No estúdio.** A ex-aluna que respondeu “sair” não recebe mais convite de turma, mas continua recebendo o lembrete da aula que já pagou; a gestora sabe de onde veio cada consentimento.

| | |
|---|---|
| Inspiração na Clint | Boas práticas recomendam enviar só para contatos com opt-in e oferecer saída (o artigo sugere a frase “é só responder sair”); a lista de bloqueio vale para a conta inteira, o contato nunca recebe disparos de automação, o motivo é registrado e a saída é manual. Reconhecimento automático da palavra de saída não aparece. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/11095990 e https://ajuda.clint.digital/pt-BR/articles/16107937. Bloqueio automático por pedido de saída: Não identificada (L35). |
| Riscos e cuidados | Bloquear demais impede mensagens de serviço legítimas; separar finalidade de serviço e de marketing; guardar data e origem do consentimento para a LGPD. |
| Dependências | OP-40; OP-18; OP-02. |
| Complexidade | Média |
| Prioridade sugerida | Alta |
| Pergunta para a auditoria do código | O Studio Gestão registra consentimento para mensagens de marketing e bloqueia envios para quem pediu para sair? |

### OP-18. Biblioteca de modelos com categoria, variáveis e proteção de dependências

Modelo de mensagem do WhatsApp Oficial segue regras da Meta: categoria, aprovação, variáveis com exemplo, nome que não pode ser reutilizado por um tempo depois de excluído. Quando alguém apaga um modelo usado por uma automação, o lembrete da semana simplesmente para de sair.

**O que avaliar.** Avaliar uma biblioteca de modelos dentro do sistema, com categoria (Utilidade para lembretes, Marketing para promoções), variáveis ligadas a campos (nome, data, horário da prova), situação de aprovação e aviso de quais automações dependem de cada modelo antes de excluir.

**No estúdio.** O modelo “lembrete de prova de maquiagem” é Utilidade, usa nome e horário da ficha e não pode ser apagado sem mostrar os três fluxos que o usam.

| | |
|---|---|
| Inspiração na Clint | Criação de modelos na própria Clint com canal, nome, idioma, categoria, mídia, rodapé e botões; variáveis com exemplo e mapeamento para campos; edição volta para análise; nome bloqueado por cerca de 30 dias após exclusão; “Excluir e suspender” suspende os fluxos que usam o modelo. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/15503467 e https://ajuda.clint.digital/pt-BR/articles/12885024. Campos aceitos nas variáveis: Não verificada (L37). As regras da Meta podem ter mudado. |
| Riscos e cuidados | Classificar promoção como Utilidade leva a reprovação ou reclassificação pela Meta; preço por categoria muda. |
| Dependências | Conta oficial do WhatsApp Business e provedor com acesso à gestão de modelos; OP-14. |
| Complexidade | Média |
| Prioridade sugerida | Alta |
| Pergunta para a auditoria do código | O Studio Gestão já gerencia modelos aprovados do WhatsApp e sabe quais automações dependem de cada um? |

### OP-19. Campanhas em lotes, com limite diário, saúde do número e custo previsto

Mandar o convite da nova turma para 1.500 ex-alunas de uma vez é o caminho mais curto para o erro 131049 e para a queda de qualidade do número que também confirma as provas das noivas. Um número serve a tudo, e uma campanha mal dosada afeta o atendimento do mês.

**O que avaliar.** Considerar campanhas com segmentação, divisão em lotes dentro do limite diário do número, prioridade para contatos engajados, custo estimado antes do disparo e bloqueio quando o saldo não cobre o envio completo.

**No estúdio.** A campanha de madrinhas da temporada sai em três dias, primeiro para quem conversou nos últimos 90 dias; a gestora vê o custo antes de confirmar.

| | |
|---|---|
| Inspiração na Clint | Limites diários de 250 a ilimitado, avaliados a cada 6 horas, com até 2 mensagens de marketing por contato por dia; o 131049 aparece ligado a base fria, com recomendação de começar com volume menor e priorizar engajados; antes do disparo a Clint confere se o saldo cobre o envio completo. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/14050475, https://ajuda.clint.digital/pt-BR/articles/13055717 e https://ajuda.clint.digital/pt-BR/articles/17234890. O que a Clint faz ao passar do limite: Não identificada (L33). Números da Meta citados em artigo de 12/03/2026. |
| Riscos e cuidados | Limites e preços da Meta mudam; coexistência com o aplicativo WhatsApp Business tem limite menor; campanha disputando o número com lembretes de serviço. |
| Dependências | OP-17; OP-18; registro da última interação por cliente. |
| Complexidade | Média |
| Prioridade sugerida | Média |
| Pergunta para a auditoria do código | O Studio Gestão já faz disparos em massa pelo WhatsApp, e como controla volume diário, qualidade do número e custo? |

### OP-20. Relatório de campanha em funil até a venda

Taxa de leitura alta não paga a conta. O que interessa ao estúdio é quantas ex-alunas responderam, quantas viraram matrícula e quanto isso custou.

**O que avaliar.** Avaliar um relatório de campanha que siga do envio ao resultado: enviadas, entregues, lidas, respondidas, oportunidades criadas e vendas, com situação por pessoa e custo.

**No estúdio.** A gestora compara a campanha de maquiagem social para formaturas com a da turma de automaquiagem pelo número de vendas, e não pelo de leituras.

| | |
|---|---|
| Inspiração na Clint | Relatório com adicionados para envio, enviados, entregues, lidas e erro, aba de detalhes por número e filtros; o site promete funil até respondeu, virou oportunidade e fechou; cliques em botões só com a Marketing Messages API. |
| Evidência e fonte | Relatório: Confirmada por documentação oficial, https://ajuda.clint.digital/pt-BR/articles/11158267. Funil até o fechamento: texto promocional, https://www.useclint.com/campanhas. Cliques: https://ajuda.clint.digital/pt-BR/articles/17152263. |
| Riscos e cuidados | Atribuir venda à campanha exige regra (prazo em dias, último contato); a Clint mostra “invalidadas” sem definir o termo, sinal de que cada métrica precisa de definição. |
| Dependências | OP-19; OP-29; OP-31. |
| Complexidade | Média |
| Prioridade sugerida | Baixa |
| Pergunta para a auditoria do código | O Studio Gestão consegue ligar uma campanha às vendas que ela gerou? |

## 7. CRM e funil por tipo de serviço

Noiva, madrinha, atendimento social, aluna e mentorada têm ritmos e valores diferentes. Separar os funis e garantir dados limpos é o que faz o resto do sistema funcionar, das automações aos indicadores.

### OP-21. Funis por linha de serviço com modelo de etapas e cadência de atividades

Noiva, madrinha, atendimento social, aluna de curso e mentorada têm ritmos diferentes. Um funil único mistura a noiva que fecha com oito meses de antecedência com a cliente de maquiagem social que decide em dois dias, e nenhum indicador faz sentido.

**O que avaliar.** Considerar funis separados por linha de serviço, agrupados (noivas e madrinhas, social, educação, mentorias), cada etapa com atividades-padrão e prazos relativos à entrada na etapa, reaproveitáveis como modelo.

**No estúdio.** Ao entrar em “Prova agendada”, a noiva gera as tarefas “enviar orientações de cuidados com a pele” (D-3) e “confirmar endereço” (D-1); o funil de cursos tem etapas de matrícula e de parcelas.

| | |
|---|---|
| Inspiração na Clint | Central de Modelos com etapas e atividades (tipo, prazo relativo, roteiro); grupos de origens obrigatórios; atividade atrasada em vermelho e prazo recalculado ao voltar de etapa; atividade criada à mão mantém data fixa. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/10362123, https://ajuda.clint.digital/pt-BR/articles/8113576, https://ajuda.clint.digital/pt-BR/articles/8986165 e https://ajuda.clint.digital/pt-BR/articles/11704970. |
| Riscos e cuidados | Funis demais confundem a equipe; trocar o modelo de um funil com negócios em andamento exige mapear etapas. |
| Dependências | Cadastro de serviços e pacotes; OP-23. |
| Complexidade | Média |
| Prioridade sugerida | Alta |
| Pergunta para a auditoria do código | Como o Studio Gestão organiza hoje os funis de noivas, madrinhas, social, cursos e mentorias, e as etapas geram tarefas com prazo? |

### OP-22. Regra de unicidade por funil e vínculo entre noiva e madrinhas

A mesma pessoa pode ser noiva em 2026, aluna em 2027 e madrinha de uma amiga em 2028, e isso é bom. O problema é haver duas oportunidades abertas da mesma noiva no mesmo funil, uma criada pelo formulário e outra pelo WhatsApp, cada uma com uma consultora.

**O que avaliar.** Avaliar uma regra explícita, a cliente pode ter vários negócios em funis diferentes, mas um só aberto por funil, e considerar um vínculo entre o negócio da noiva e os das madrinhas do mesmo evento.

**No estúdio.** A noiva não recebe dois orçamentos; as madrinhas ficam ligadas ao casamento, com a mesma data e o mesmo local, e a consultora vê o grupo inteiro.

| | |
|---|---|
| Inspiração na Clint | Na API, mover um negócio para uma origem onde o contato já tem negócio é recusado (erro 409 deal_already_in_origin), com identidade por e-mail ou telefone e negócio removido ocupando a vaga; não está confirmado que a regra valha para todos os caminhos de criação; na central de ajuda, vários negócios em andamento por contato, sem trava nativa documentada; organização ligando vários contatos. O vínculo noiva e madrinhas é adaptação proposta, sem equivalente na Clint. |
| Evidência e fonte | Confirmada por documentação oficial: https://clint-api.readme.io/reference/post_v1-deals-id e https://ajuda.clint.digital/pt-BR/articles/11334931. Que a tela aplique a mesma regra: inferência técnica (L50). Vínculo noiva e madrinhas: Não identificada na Clint, inferência de adaptação. |
| Riscos e cuidados | Madrinha que paga sozinha e madrinha incluída no pacote da noiva são casos diferentes; um negócio excluído que continua ocupando a vaga, como na API da Clint, pode impedir uma recriação legítima. |
| Dependências | OP-25; OP-21. |
| Complexidade | Média |
| Prioridade sugerida | Alta |
| Pergunta para a auditoria do código | O Studio Gestão impede negócios duplicados da mesma cliente no mesmo funil e liga as madrinhas ao evento da noiva? |

### OP-23. Campos obrigatórios por etapa e motivo de perda obrigatório

Sem data do evento não há orçamento coerente, sem motivo de perda não há aprendizado. Quando o campo é opcional, ele fica vazio justamente nos meses mais corridos.

**O que avaliar.** Considerar campos obrigatórios por funil e por etapa (data do evento antes do orçamento, forma de pagamento antes do ganho) e motivo de perda obrigatório, com lista própria de cada linha.

**No estúdio.** O relatório do semestre mostra que 30% das noivas perdidas foram por data indisponível, o que sugere abrir agenda para uma segunda profissional, e não baixar preço.

| | |
|---|---|
| Inspiração na Clint | Campos obrigatórios por origem, por etapa e no status Perdido (texto, número e data); motivos de perda com lista padrão copiada para cada origem e editável. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/14659449 e https://ajuda.clint.digital/pt-BR/articles/5599489. |
| Riscos e cuidados | Obrigar demais faz a equipe preencher qualquer coisa; criação por integração ou por IA precisa de regra para campo obrigatório ausente. |
| Dependências | OP-21; OP-29. |
| Complexidade | Baixa |
| Prioridade sugerida | Média |
| Pergunta para a auditoria do código | Quais campos o Studio Gestão exige em cada etapa, e o motivo de perda é obrigatório? |

### OP-24. Alerta de tempo parado e fila de próximo atendimento

Orçamento parado há cinco dias raramente é falta de vontade da equipe, é falta de visibilidade. Um sinal visual simples resolve boa parte.

**O que avaliar.** Avaliar alertas por tempo na etapa (atenção e crítico, com exceções por etapa) e uma fila de próximo negócio que leve a consultora de um orçamento pendente ao seguinte.

**No estúdio.** Na segunda de manhã, a consultora percorre a fila de noivas com orçamento enviado há mais de 3 dias, sem montar filtro.

| | |
|---|---|
| Inspiração na Clint | Alerta visual de tempo com regra geral (Atenção, Crítico) e exceções por etapa; botão de próximo negócio; filtro de dias parado na etapa. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/15181526, https://ajuda.clint.digital/pt-BR/articles/13402079 e https://ajuda.clint.digital/pt-BR/articles/5764258. Se os dias parados zeram com uma atividade: Não verificada (L52). |
| Riscos e cuidados | Etapas longas por natureza (noiva fechada esperando o evento) não podem ficar vermelhas o tempo todo. |
| Dependências | OP-21. |
| Complexidade | Baixa |
| Prioridade sugerida | Média |
| Pergunta para a auditoria do código | O Studio Gestão sinaliza negócios parados há tempo demais numa etapa, com limites diferentes por etapa? |

### OP-25. Deduplicação, mescla e normalização de telefone

A madrinha preenche o formulário com o telefone sem DDD, depois chama no WhatsApp com o número completo, e o sistema cria duas pessoas. Cada duplicado gera mensagem em dobro e indicador errado.

**O que avaliar.** Considerar normalização de telefone no padrão internacional (DDI, DDD, nono dígito), detecção de duplicados por telefone e e-mail, mescla assistida com escolha de campos e regra clara para trocar o telefone de quem já tem conversa.

**No estúdio.** Noivas que moram fora do Brasil ficam com o DDI correto; a mescla junta o cadastro do Instagram com o do formulário sem perder conversas.

| | |
|---|---|
| Inspiração na Clint | Mescla de contatos um a um ou em lote, com ordem de prioridade; DDI separado com padrão 55; na API, telefone validado no WhatsApp fica congelado e a troca forçada cria um contato cópia que guarda a conversa antiga. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/6634184, https://ajuda.clint.digital/pt-BR/articles/15345418 e https://clint-api.readme.io/reference/post_v1-deals-id. Destino de negócios e conversas na mescla e normalização de telefone: Não identificada (L49, L56). |
| Riscos e cuidados | Mescla errada junta duas pessoas diferentes (mãe e filha com o mesmo e-mail); a mescla precisa ser reversível ou, no mínimo, registrada. |
| Dependências | OP-38; OP-13. |
| Complexidade | Média |
| Prioridade sugerida | Média |
| Pergunta para a auditoria do código | Como o Studio Gestão normaliza telefones e trata cadastros duplicados da mesma cliente? |

## 8. Agenda e confirmação

Horário vazio por falta é o custo mais direto de um estúdio. Confirmar com um toque, registrar falta e respeitar a agenda real de cada profissional resolve a maior parte do problema antes de qualquer IA.

### OP-26. Lembrete com botões Confirmar, Remarcar e Cancelar, e registro de falta

Horário vago por falta é o custo mais direto que um estúdio tem, a profissional estava lá, o material também. Confirmar com um toque é mais fácil para a cliente do que escrever, e a resposta precisa mudar a agenda sem ninguém digitar.

**O que avaliar.** Considerar lembretes de prova, atendimento social, aula e sessão de mentoria com botões Confirmar, Remarcar e Cancelar, que atualizem a situação do agendamento, levem a remarcação para uma pessoa ou para a agenda e registrem falta quando a cliente não aparecer.

**No estúdio.** Na véspera, a madrinha toca em Confirmar e o card muda de etapa; quem toca em Remarcar cai na fila da recepção; quem não responde recebe um segundo lembrete; quem faltou fica marcada e entra no fluxo de reagendamento.

| | |
|---|---|
| Inspiração na Clint | Artigo de tom comercial para clínicas descreve campo de data que dispara a confirmação, lembrete 24 horas antes com botões Confirmar, Remarcar e Cancelar, mudança para a etapa “Confirmado” e segundo lembrete com passagem para a recepção, fluxo montado pelo próprio cliente. Modelos aceitam botões. No-show marcado no negócio, com data editável. |
| Evidência e fonte | Fluxo de confirmação: texto promocional, https://ajuda.clint.digital/pt-BR/articles/18548537. Botões em modelos: Confirmada por documentação oficial, https://ajuda.clint.digital/pt-BR/articles/15503467. No-show: Confirmada por documentação oficial, https://ajuda.clint.digital/pt-BR/articles/8645099. |
| Riscos e cuidados | Modelo com botão de resposta precisa de aprovação da Meta; remarcar sem regra de agenda cria choque de horários; cancelamento perto do evento envolve a política de sinal. |
| Dependências | Agenda com situação por agendamento; OP-01; OP-18; OP-03. |
| Complexidade | Média |
| Prioridade sugerida | Alta |
| Pergunta para a auditoria do código | O Studio Gestão já envia lembretes de agendamento com resposta por botão, e a resposta atualiza a agenda? |

### OP-27. Agendamento pela IA com as regras de agenda do estúdio

Marcar prova de maquiagem não é só achar um buraco na agenda, depende da profissional, da duração (uma prova pode levar 1h30), do deslocamento para atendimento externo e do intervalo entre clientes. Um agente que ignora isso marca horários impossíveis com toda a gentileza.

**O que avaliar.** Avaliar, numa fase posterior, que o agente ofereça horários livres e marque ou remarque, desde que leia regras explícitas de duração por serviço, profissional habilitada, deslocamento e intervalo.

**No estúdio.** A noiva que escreve às 22h sai da conversa com a prova marcada no horário certo e com a profissional certa.

| | |
|---|---|
| Inspiração na Clint | Artigos de tom comercial descrevem agente que oferece horários livres, agenda e remarca lendo a agenda do Google, recurso liberado só para algumas contas. |
| Evidência e fonte | Texto promocional: https://ajuda.clint.digital/pt-BR/articles/18734487 e https://ajuda.clint.digital/pt-BR/articles/18548537. Regras de duração, antecedência e escolha de profissional: Não identificada (L31). |
| Riscos e cuidados | Dupla marcação; atendimento externo no dia do casamento com deslocamento; cliente que marca e não paga o sinal. |
| Dependências | OP-28; OP-08; regras de serviço e de agenda por profissional. |
| Complexidade | Alta |
| Prioridade sugerida | Baixa |
| Pergunta para a auditoria do código | A agenda do Studio Gestão já guarda duração por serviço, profissional habilitada e regras de intervalo de um jeito que um agente possa consultar? |

### OP-28. Sincronização com agenda externa por profissional

Muitas profissionais vivem pelo Google Agenda do celular. Se o compromisso do estúdio não aparece lá, a prova de maquiagem disputa horário com um compromisso pessoal.

**O que avaliar.** Considerar sincronização da agenda de cada profissional com Google Agenda ou Outlook, deixando claro o sentido (só envia, ou envia e recebe) e o que acontece em conflito.

**No estúdio.** A cabeleireira freelancer vê no celular o casamento de sábado com endereço; um bloqueio pessoal dela aparece como indisponível no estúdio.

| | |
|---|---|
| Inspiração na Clint | Agenda com Google e Outlook na nova versão (contas com o recurso liberado); lembretes do negócio criam cópia na agenda externa; o site fala em sincronização nos dois sentidos com o Google Calendar. |
| Evidência e fonte | Confirmada por documentação oficial, descrição sem passo a passo: https://ajuda.clint.digital/pt-BR/articles/17604347 e https://ajuda.clint.digital/pt-BR/articles/5746309. Sincronização nos dois sentidos: texto promocional, Não verificada, https://www.useclint.com/integracoes. |
| Riscos e cuidados | Dados de cliente na agenda pessoal da profissional (LGPD); acesso que expira; edição feita no Google que não volta ao sistema. |
| Dependências | OP-39; OP-40. |
| Complexidade | Média |
| Prioridade sugerida | Média |
| Pergunta para a auditoria do código | O Studio Gestão sincroniza a agenda das profissionais com agendas externas, e em que sentido? |

## 9. Indicadores

Número sem definição vira discussão. As oportunidades deste tema pedem fórmula escrita, lista por trás de cada valor e leitura que respeite a sazonalidade de casamentos e turmas.

### OP-29. Indicadores com fórmula escrita e lista por trás de cada número

Dois relatórios que mostram taxas de conversão diferentes para o mesmo mês destroem a confiança da gestora nos números. Quase sempre a diferença é a base de data, um conta pela criação e o outro pela data do ganho.

**O que avaliar.** Considerar que cada indicador tenha fórmula escrita e visível (base de data, o que entra e o que sai) e que todo número permita abrir a lista de registros que o compõem.

**No estúdio.** A gestora clica em “noivas perdidas por preço: 12” e vê as doze; a taxa de conversão de madrinhas mostra a definição ao lado do número.

| | |
|---|---|
| Inspiração na Clint | Construtor de indicadores com escolha da base de tempo (criação, mudança de etapa, ganho, execução), variável e filtros; detalhes que listam os registros de um valor; a documentação reconhece que a base de tempo muda o resultado, mas não publica as fórmulas de conversão, ciclo médio e tempo de resposta. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/17152245 e https://ajuda.clint.digital/pt-BR/articles/14979547. Fórmulas: Não identificada (L46). |
| Riscos e cuidados | Indicador com dado sensível aberto a perfis sem permissão; lentidão com muitos registros. |
| Dependências | OP-23; OP-32. |
| Complexidade | Média |
| Prioridade sugerida | Média |
| Pergunta para a auditoria do código | Os indicadores do Studio Gestão têm fórmula documentada e permitem ver os registros que compõem cada número? |

### OP-30. Metas e projeção que respeitem a sazonalidade

Casamento tem temporada, curso tem calendário de turma. Uma projeção que só estende o ritmo atual até o fim do mês erra feio em janeiro e em setembro.

**O que avaliar.** Avaliar metas por indicador (faturamento de noivas, matrículas por turma) e projeção com base declarada, considerando comparação com o mesmo período do ano anterior, e não só extensão do ritmo atual.

**No estúdio.** Em março a gestora vê que as matrículas da turma de maio estão abaixo do ritmo da turma anterior e antecipa a divulgação.

| | |
|---|---|
| Inspiração na Clint | Metas por indicador com formato por tipo; projeção normal (dias corridos) ou por dias úteis, estimando o resultado do período pelo desempenho atual; fórmula exata não publicada. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/13762374. Fórmula: Não identificada; a leitura como extensão linear é inferência técnica (L46). |
| Riscos e cuidados | Projeção lida como promessa; poucos dados nos primeiros dias do mês. |
| Dependências | OP-29. |
| Complexidade | Baixa |
| Prioridade sugerida | Baixa |
| Pergunta para a auditoria do código | O Studio Gestão tem metas por indicador e alguma projeção, e qual é a fórmula usada? |

### OP-31. Origem da cliente até o fechamento e conversão devolvida aos anúncios

Se o estúdio investe em anúncio para noivas e não sabe quantas fecharam vindas dele, a decisão de verba vira palpite. E a plataforma de anúncios aprende melhor quando sabe quem comprou.

**O que avaliar.** Considerar gravar a origem de cada cliente (anúncio de clique para WhatsApp, formulário com UTM, indicação de cerimonialista, feira de noivas) e avaliar o envio de evento de conversão à Meta quando o negócio é ganho, com o valor do pacote.

**No estúdio.** A gestora compara o custo por noiva fechada vinda do Instagram com o das noivas indicadas por cerimonialistas.

| | |
|---|---|
| Inspiração na Clint | Ação “Enviar conversão para Meta Ads” com eventos como Purchase e QualifiedLead, valor do negócio ou de um campo, só para contatos vindos de anúncio de clique para WhatsApp e com telefone, com registro no histórico; artigo conceitual sobre UTMs sem descrever o uso nos indicadores. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/15263583. UTMs: Não verificada, https://ajuda.clint.digital/pt-BR/articles/7943873. |
| Riscos e cuidados | Enviar dados pessoais à Meta exige base legal e transparência (LGPD); valor do pacote é dado comercial; atribuição de canal mal interpretada. |
| Dependências | OP-35; OP-40; OP-29. |
| Complexidade | Média |
| Prioridade sugerida | Baixa |
| Pergunta para a auditoria do código | O Studio Gestão registra a origem de cada cliente e consegue ligar essa origem ao fechamento? |

## 10. Equipe e permissões

Estúdio tem freelancers na alta temporada, recepção, professoras e consultoras. Cada uma precisa ver o que é dela, receber o que consegue atender e ter regra clara de quem vendeu.

### OP-32. Perfis de permissão por bloco e por funil, com desligamento seguro

A maquiadora freelancer precisa ver as noivas dela, e não o faturamento do estúdio nem a lista completa de clientes para exportar. E quando uma profissional sai, os orçamentos dela não podem ficar sem dono.

**O que avaliar.** Considerar perfis de permissão por bloco (negócios, contatos, atendimento, financeiro, configurações), visibilidade por funil e por dono, exportação restrita, desativação de acesso sem perda de histórico e exclusão com repasse obrigatório da carteira.

**No estúdio.** Professoras veem só o funil de cursos; a recepção vê agenda e atendimento sem o financeiro; a profissional desligada perde o acesso na hora e as noivas dela passam para outra consultora.

| | |
|---|---|
| Inspiração na Clint | Administrador e usuário comum com lista fixa de restrições; grupos de permissão personalizados por blocos; permissão por origem; desativar e reativar assento sem perder dados; excluir usuário exige repassar as oportunidades; exportação de contatos só para administrador. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/9762670, https://ajuda.clint.digital/pt-BR/articles/8114083, https://ajuda.clint.digital/pt-BR/articles/8029650, https://ajuda.clint.digital/pt-BR/articles/13337037 e https://ajuda.clint.digital/pt-BR/articles/8085509. Lista de chaves de permissão: Não identificada (L60). Efeito da exclusão sobre automações que citam o usuário: Não identificada (L64). |
| Riscos e cuidados | Permissão granular demais vira configuração que ninguém entende; automação que aponta para usuário desligado. |
| Dependências | OP-38; OP-39. |
| Complexidade | Média |
| Prioridade sugerida | Alta |
| Pergunta para a auditoria do código | Quais perfis de permissão o Studio Gestão tem hoje, e o que acontece com negócios, agenda e automações quando uma profissional é desligada? |

### OP-33. Disponibilidade da profissional ligada à distribuição de contatos

Mandar uma noiva nova para a consultora que está num casamento desde as 5h é garantir que ela espere até a noite.

**O que avaliar.** Avaliar situação de disponibilidade por profissional (disponível, em atendimento, folga), de preferência ligada à agenda, e distribuição de novos contatos só entre quem está disponível, com percentuais configuráveis.

**No estúdio.** Em sábado de casamentos, os orçamentos novos vão para quem está no estúdio; na segunda, a divisão volta ao normal.

| | |
|---|---|
| Inspiração na Clint | Situação Online, Ausente e Offline, com painel de atendentes e a opção “Distribuir apenas para atendentes disponíveis”; distribuição de dono por origem com percentuais que somam 100% e contador por usuário; o critério de desempate não é documentado. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/18336465 (liberação gradual) e https://ajuda.clint.digital/pt-BR/articles/8113895. Algoritmo: Não identificada (L48). |
| Riscos e cuidados | Situação manual esquecida como disponível; zerar contador sem volta, como na Clint, apaga o histórico da divisão. |
| Dependências | OP-32; agenda por profissional. |
| Complexidade | Média |
| Prioridade sugerida | Média |
| Pergunta para a auditoria do código | Como o Studio Gestão decide hoje qual profissional recebe um contato novo, e isso considera agenda ou disponibilidade? |

### OP-34. Atribuição de venda e base para comissão

Quando a recepção abre o contato, a consultora faz o orçamento e a maquiadora fecha na prova, “quem vendeu” vira discussão. A regra precisa existir antes da comissão.

**O que avaliar.** Considerar regras explícitas de atribuição de venda por funil (quem conclui determinadas atividades, quem é dono no momento do ganho) e restringir a alteração da data e do responsável pelo ganho a perfis autorizados.

**No estúdio.** A comissão dos pacotes de madrinhas sai de uma regra conhecida por todas, sem planilha paralela.

| | |
|---|---|
| Inspiração na Clint | Atribuição de ganho automática com condições de tags e de atividades concluídas por tipo e quantidade, lógica E e OU, e ajuste de data e de usuário do ganho só por administrador. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/7970909. |
| Riscos e cuidados | Regra que muda no meio do mês; comissão tem efeito trabalhista e precisa de registro. |
| Dependências | OP-38; OP-32; módulo financeiro. |
| Complexidade | Média |
| Prioridade sugerida | Baixa |
| Pergunta para a auditoria do código | O Studio Gestão registra quem fechou cada venda por uma regra definida, e quem pode alterar esse registro? |

## 11. Integrações e API

Formulário do site, plataforma de cursos e sistema de pagamento conversam com o estúdio por chamadas automáticas. Quando uma falha em silêncio, a aluna pagou e ninguém soube, por isso registro, assinatura e reprocessamento vêm antes de quantidade de integrações.

### OP-35. Entrada de integrações com histórico, conteúdo visível e reprocessamento

Formulário do site, plataforma do curso e sistema de pagamento falam com o estúdio por chamadas automáticas. Quando uma falha, a aluna pagou e ninguém soube, e sem registro não há como provar nem consertar.

**O que avaliar.** Considerar entradas de integração com endereço próprio por fonte, autenticação (token ou assinatura), registro de cada chamada com o conteúdo recebido e o resultado, e botão de reprocessar depois de corrigir o mapeamento.

**No estúdio.** A matrícula que chegou da plataforma de cursos e falhou por campo mal mapeado é reprocessada, e a aluna recebe as boas-vindas no mesmo dia.

| | |
|---|---|
| Inspiração na Clint | Receber Webhook com URL própria por integração e mapeamento de chaves; histórico de 3 meses com Sucesso, Erro e Pendente, conteúdo copiável e reprocessamento. Autenticação da URL genérica não documentada. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/6495685 e https://ajuda.clint.digital/pt-BR/articles/13452350. Token ou assinatura na entrada genérica: Não identificada (L54). Duplicidade ao reprocessar: Não verificada (L58). |
| Riscos e cuidados | URL sem autenticação funciona como senha exposta; reprocessar pode duplicar negócio; conteúdo com dados pessoais guardado por tempo demais. |
| Dependências | OP-38; OP-22. |
| Complexidade | Média |
| Prioridade sugerida | Média |
| Pergunta para a auditoria do código | O Studio Gestão guarda o registro de cada chamada recebida de outros sistemas, com conteúdo, resultado e opção de reprocessar? |

### OP-36. Saída de integrações assinada, com registro, reenvio e tokens com escopo

Quando o estúdio avisa outro sistema que um contrato foi fechado, para gerar cobrança por exemplo, o destino precisa ter certeza de que a chamada veio do estúdio. E quando o destino cai, a informação não pode sumir.

**O que avaliar.** Considerar que toda chamada de saída seja assinada (HMAC com carimbo de tempo), tenha registro de tentativas, novas tentativas com intervalo e reenvio manual, e que tokens de API tenham escopos mínimos.

**No estúdio.** A integração que gera a cobrança do sinal no contrato de noiva só aceita chamadas assinadas; se o serviço de cobrança sair do ar, o envio é refeito.

| | |
|---|---|
| Inspiração na Clint | Webhooks de SMS, voz e mensagens recebidas assinados com HMAC-SHA256 sobre carimbo de tempo e corpo (os de status do WhatsApp sem assinatura), segredo exibido uma vez; tokens com escopos citados por operação. Em contraste, o webhook de saída do CRM tem só método e Content-Type documentados, sem autenticação, e é desativado após 3 falhas seguidas, sem registro de saída documentado. |
| Evidência e fonte | Confirmada por documentação oficial: https://clint-api.readme.io/llms.txt (assinatura e escopos) e https://ajuda.clint.digital/pt-BR/articles/6495685 (webhook de CRM). Autenticação e registro da saída de CRM: Não identificada (L04, L55). Onde se configuram os escopos: Não identificada (L67). |
| Riscos e cuidados | Segredo vazado; desativação silenciosa após falhas; reenvio malicioso sem checagem do carimbo de tempo. |
| Dependências | OP-38; OP-37. |
| Complexidade | Média |
| Prioridade sugerida | Alta |
| Pergunta para a auditoria do código | As chamadas que o Studio Gestão envia a outros sistemas são assinadas, registradas e reenviadas em caso de falha? |

### OP-37. Pagamentos e checkouts tratados como sequência de estados

Sinal, parcelas do pacote, matrícula de curso parcelada, boleto vencido, cartão recusado, cada evento muda o que o estúdio deve fazer. Se os eventos chegam soltos, a noiva que pagou o sinal pode continuar recebendo cobrança.

**O que avaliar.** Avaliar um modelo de estados para pagamentos (pendente, pago, recusado, expirado, reembolsado) ligado ao funil, em que cada evento externo encerre ou avance o negócio certo, e a geração de cobrança no fechamento do contrato.

**No estúdio.** Cartão recusado na matrícula do curso abre uma tarefa de recuperação; pagamento aprovado fecha a recuperação como ganha e dispara as boas-vindas; contrato de noiva assinado gera o sinal e as parcelas.

| | |
|---|---|
| Inspiração na Clint | Regras de eventos de checkout: cada evento cria negócio na origem do evento e encerra o anterior como ganho ou perdido; opção de manter o dono; geração de cobrança no Asaas por gatilho, com ferramenta intermediária; agente de recuperação de carrinho em artigo de tom comercial. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/6560777 e https://ajuda.clint.digital/pt-BR/articles/8857756. Chave que liga um evento ao anterior: Não identificada. Recuperação com IA: texto promocional, https://ajuda.clint.digital/pt-BR/articles/18938513. |
| Riscos e cuidados | Eventos fora de ordem; duplicidade; dados de pagamento sob regras de segurança próprias; conciliação com o financeiro. |
| Dependências | Módulo financeiro; OP-35; OP-36. |
| Complexidade | Alta |
| Prioridade sugerida | Média |
| Pergunta para a auditoria do código | Como o Studio Gestão representa sinal, parcelas e matrículas pagas, e eventos de pagamento externos atualizam o funil automaticamente? |

## 12. Segurança e auditoria

O sistema guarda telefone, endereço do evento, fotos de rosto, condições de pele e situação de pagamento. As três oportunidades deste tema são base para todas as outras, e a documentação pública da Clint pouco diz sobre elas.

### OP-38. Trilha de auditoria geral

Quem mudou o valor do pacote da noiva? Quem apagou a madrinha? Quem exportou a lista de clientes? Sem trilha, cada dúvida vira acusação ou suposição.

**O que avaliar.** Considerar uma trilha de auditoria com autor (pessoa, automação, IA ou integração), data, ação, valor anterior e valor novo, para alterações de dados de cliente, financeiro, permissões, exportações e exclusões.

**No estúdio.** A gestora vê que o valor do pacote foi alterado por uma automação, e não por uma pessoa; uma exportação fora do padrão aparece no relatório.

| | |
|---|---|
| Inspiração na Clint | Ações de agências parceiras registradas como “Parceiro: [nome]”, com autor e data, preservadas após o fim do acesso; histórico do negócio com mudanças de etapa, status e dono, notas e eventos de integração; extratos exportáveis. Log geral de auditoria não documentado; na API, concluir atividade não registra quem concluiu. |
| Evidência e fonte | Agências: Confirmada por documentação oficial em artigo de tom comercial, https://ajuda.clint.digital/pt-BR/articles/18700179. Histórico do negócio: https://clint-api.readme.io/llms.txt. Log geral: Não identificada (L62). Conclusão sem autor: https://clint-api.readme.io/reference/post_v2-activities-id-complete. |
| Riscos e cuidados | Volume e retenção; o próprio registro contém dados pessoais; definir quem pode ler a trilha. |
| Dependências | OP-32; OP-40. |
| Complexidade | Média |
| Prioridade sugerida | Alta |
| Pergunta para a auditoria do código | O Studio Gestão registra quem alterou, exportou ou excluiu dados, inclusive quando a autora é uma automação, uma IA ou uma integração? |

### OP-39. Segundo fator de autenticação, sessões e revogação imediata

O sistema guarda telefone, endereço do casamento, fotos de pele e situação de pagamento de centenas de clientes. Uma senha vazada de uma profissional basta para expor tudo.

**O que avaliar.** Avaliar segundo fator de autenticação, lista de sessões ativas por usuário, encerramento remoto, expiração de sessão e revogação imediata ao desativar alguém.

**No estúdio.** O celular da profissional perdido no casamento não vira acesso aberto à base do estúdio.

| | |
|---|---|
| Inspiração na Clint | O app cita 2FA no login; aprovação de acesso de agência com verificação de identidade e revogação que encerra sessões abertas; para a web, 2FA, política de senha e gestão de sessões não aparecem. |
| Evidência e fonte | App: Confirmada por documentação oficial, https://ajuda.clint.digital/pt-BR/articles/15649345. Revogação de agência: https://ajuda.clint.digital/pt-BR/articles/18700179. Web: Não identificada (L61). |
| Riscos e cuidados | Atrito no login de uma equipe com rotatividade; recuperação de conta. |
| Dependências | OP-32; OP-38. |
| Complexidade | Média |
| Prioridade sugerida | Alta |
| Pergunta para a auditoria do código | O Studio Gestão oferece segundo fator de autenticação, controle de sessões e revogação imediata de acesso? |

### OP-40. LGPD aplicada aos dados do estúdio

Estúdio de beleza lida com dado que a lei trata com cuidado: condições de pele, alergias, fotos de rosto, às vezes dados de menores (daminhas, formandas). Mandar isso para um modelo de IA ou para a agenda pessoal de uma freelancer sem regra é risco jurídico e de reputação.

**O que avaliar.** Considerar classificação dos dados (comuns, sensíveis, de menores), consentimento por finalidade, prazo de guarda para conversas, gravações e fotos, exportação restrita e registrada, e regra sobre quais dados podem ir para provedores de IA.

**No estúdio.** A ficha da noiva separa preferências de maquiagem de informações de saúde; fotos de antes e depois só vão para divulgação com autorização registrada.

| | |
|---|---|
| Inspiração na Clint | Exportação de contatos só para administrador, com registro de usuário, data e hora; dados hospedados no Brasil segundo artigo de tom comercial; retenção e consentimento das gravações de ligação não documentados. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/6863713 e https://ajuda.clint.digital/pt-BR/articles/8029650. Hospedagem: https://ajuda.clint.digital/pt-BR/articles/18493316 (artigo de tom comercial). Retenção de gravações: Não identificada (L43). |
| Riscos e cuidados | Base legal errada para marketing; dados de menores; transferência internacional por provedores de IA; pedido de exclusão que precisa alcançar registros e cópias de segurança. |
| Dependências | OP-17; OP-38; OP-32. |
| Complexidade | Média |
| Prioridade sugerida | Alta |
| Pergunta para a auditoria do código | O Studio Gestão classifica dados sensíveis, define prazo de guarda e controla quais dados saem para serviços externos, inclusive de IA? |

## 13. Experiência de uso

Boa parte dos erros de um sistema de gestão nasce de tela confusa, implantação apressada e celular esquecido. Este tema reúne o que a Clint mostra sobre organização de menus, implantação e uso em campo.

### OP-41. Separar “Minha conta” de “Configurações do estúdio” e avisar efeito colateral

Quando a troca de senha pessoal mora na mesma página que a moeda da conta e as permissões da equipe, alguém acaba mexendo no que não devia. E uma mudança com efeito escondido, como trocar a moeda sem converter valores, só aparece no relatório do mês.

**O que avaliar.** Considerar duas áreas separadas (perfil, senha, agenda conectada e disponibilidade de um lado; equipe, serviços, pacotes, funis, campos, financeiro e integrações do outro) e aviso claro antes de ações com efeito colateral ou sem volta.

**No estúdio.** A profissional nova não encontra o botão de permissões; ao mudar a moeda do funil de noivas de casamentos no exterior, a gestora lê antes que os valores não serão convertidos.

| | |
|---|---|
| Inspiração na Clint | Na Clint, configuração pessoal e da conta ficam na mesma área “Conta”, separadas só por permissão (leitura feita a partir dos caminhos citados nos artigos); aviso explícito ao mudar a moeda de uma origem sem conversão; confirmação por digitação da palavra em ações como arquivar um número. |
| Evidência e fonte | Organização dos menus: inferência técnica a partir dos artigos, nota 07, seção G. Aviso de moeda: Confirmada por documentação oficial, https://ajuda.clint.digital/pt-BR/articles/10305391. Confirmação por digitação: https://ajuda.clint.digital/pt-BR/articles/8688226. |
| Riscos e cuidados | Reorganizar menus confunde quem já usa; aviso demais vira ruído. |
| Dependências | OP-32. |
| Complexidade | Baixa |
| Prioridade sugerida | Baixa |
| Pergunta para a auditoria do código | Como estão organizadas hoje as configurações pessoais e as do estúdio, e quais ações sem volta pedem confirmação? |

### OP-42. Implantação guiada e importação de planilha com decisões de duplicidade

Quase todo estúdio chega com uma planilha de noivas, outra de alunas e um caderno. Importar sem regra cria duplicados no primeiro dia, e a equipe desconfia do sistema para sempre.

**O que avaliar.** Avaliar um roteiro de implantação em etapas (conectar canais, funis por linha, campos, importação, equipe, automações) e importação de planilha com prévia, mapeamento, modo conservador em que tudo que alteraria um dado existente vai para revisão, e escolha explícita de disparar ou não as automações.

**No estúdio.** A planilha de noivas de 2026 entra na etapa certa, com a profissional responsável e a data do casamento, os repetidos aparecem para decisão e nenhuma noiva antiga recebe mensagem de boas-vindas por engano.

| | |
|---|---|
| Inspiração na Clint | Checklist de primeiros passos em ordem (checkout, origens, modelo de etapas, importação, captura de contatos, WhatsApp, Instagram, usuários); implantação guiada pela Aura; importação com o passo Decisões e o nível Conservador; opção, desmarcada por padrão, de disparar as automações de etapa para os importados. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/9786604 e https://ajuda.clint.digital/pt-BR/articles/18514631; importação em https://ajuda.clint.digital/pt-BR/articles/18683557 (artigo de tom comercial; chave de duplicidade não documentada, L51). |
| Riscos e cuidados | Importação que dispara automações para a base inteira; formatos de data e telefone da planilha; importação parcial difícil de desfazer. |
| Dependências | OP-25; OP-21; OP-06. |
| Complexidade | Média |
| Prioridade sugerida | Média |
| Pergunta para a auditoria do código | O Studio Gestão tem importação de planilhas com prévia, tratamento de duplicados e controle sobre disparo de automações? |

### OP-43. Visão móvel para a profissional em campo

No dia do casamento, a maquiadora está num hotel ou numa casa de festas, com o celular na mão e sem tempo. Ela precisa do endereço, do horário, da lista de madrinhas e de um jeito rápido de responder a noiva, e não do sistema inteiro.

**O que avaliar.** Considerar uma visão móvel enxuta para profissionais: agenda do dia com endereço e contatos, ficha resumida da cliente, resposta rápida no atendimento, registro de atendimento feito ou de falta e notificações só do que é dela.

**No estúdio.** A maquiadora marca “atendimento realizado” na madrinha ao terminar, e a cadência de pós-evento começa no dia seguinte.

| | |
|---|---|
| Inspiração na Clint | App com início, negócios em quadro Kanban, detalhe do negócio com abas, atividades, atendimentos com modelos e respostas rápidas, indicadores, copiloto e notificações por número e canal; acesso móvel habilitado por organização; várias funções da web não aparecem nos artigos do app. |
| Evidência e fonte | Confirmada por documentação oficial: https://ajuda.clint.digital/pt-BR/articles/15649345, https://ajuda.clint.digital/pt-BR/articles/15649366 e https://ajuda.clint.digital/pt-BR/articles/15649384. Paridade com a web: Não verificada (L44). |
| Riscos e cuidados | Dados de clientes em celulares pessoais; falta de sinal no local do evento; tela pequena para ações complexas. |
| Dependências | OP-32; OP-39; OP-26. |
| Complexidade | Alta |
| Prioridade sugerida | Média |
| Pergunta para a auditoria do código | O Studio Gestão funciona bem no celular para a profissional em campo, e o que ela consegue fazer por lá? |

## 14. O que não copiar

A Clint é uma boa referência também pelo que a própria documentação deixa escapar. Nenhum item abaixo é crítica de fora: tudo foi lido em fontes oficiais, e cada linha aponta a fonte. O valor está na lição, já que um sistema pequeno, feito para um estúdio, repete esses erros com facilidade se não decidir evitá-los desde o começo.

| Lição | O que a documentação da Clint mostra | Fonte | O que considerar no Studio Gestão |
|---|---|---|---|
| Documentação que envelhece sem aviso | Cerca de 40% dos artigos aparecem atualizados em 16/09/2026 entre 13h28 e 13h29, inclusive textos com capturas de 2023; manuais com caminhos da versão anterior, como o menu superior Mais; artigo sobre contatos identificados só por LID promete suporte completo para o início de 2026, prazo vencido na data da coleta; planos Starter, Growth e Elite convivem com BASIC, PRO e MAX. | https://ajuda.clint.digital/pt-BR/articles/17604347, https://ajuda.clint.digital/pt-BR/articles/12945864, https://ajuda.clint.digital/pt-BR/articles/11200658, https://www.useclint.com/planos | Ajuda interna com data de revisão real, ligada à versão do sistema, e remoção ou marcação do que mudou. Data de publicação não é prova de revisão. |
| Uma regra, duas respostas | Quando o saldo da Carteira acaba, um artigo diz que as automações voltam sozinhas assim que o saldo fica positivo; outro, mais novo, manda republicar. O limiar aparece como R$ 0,00 ou menos, negativo e chega a zero, em artigos diferentes. | https://ajuda.clint.digital/pt-BR/articles/12884043, https://ajuda.clint.digital/pt-BR/articles/17234890 | Regras de bloqueio por saldo, limite ou plano escritas uma vez, e a mensagem da tela gerada da mesma fonte que o comportamento. |
| Unidade de cobrança da IA que muda de artigo para artigo | Um artigo cobra cada mensagem enviada pela IA; outro fala em conversa ou sessão. | https://ajuda.clint.digital/pt-BR/articles/12069761, https://ajuda.clint.digital/pt-BR/articles/18669172 | Unidade de custo de IA definida, escrita e mostrada no extrato (OP-11). |
| Comportamento que muda sem registro de mudança | A ação Criar negócio cria sempre um novo segundo um artigo de 2025 e atualiza o existente segundo outro de 2026; o mesmo artigo de 2025 diz que não há suspensão automática de automações, e outro descreve suspensão de 30 minutos quando o atendente responde. | https://ajuda.clint.digital/pt-BR/articles/11672609, https://ajuda.clint.digital/pt-BR/articles/11970306, https://ajuda.clint.digital/pt-BR/articles/12070107 | Registro de mudanças de comportamento, com data, visível para a equipe; quem montou um fluxo precisa saber que a regra mudou. |
| Canal por QR Code como base de lembrete crítico | A própria Clint avisa que o canal não oficial pode parar de funcionar a qualquer momento, sem suporte oficial; descreve risco de shadowban e banimento; o celular precisa estar ligado para a mensagem sair; número desconectado não cria negócio automático; reconexão automática e alerta de queda não aparecem. | https://ajuda.clint.digital/pt-BR/articles/8160709, https://ajuda.clint.digital/pt-BR/articles/14820334, https://ajuda.clint.digital/pt-BR/articles/8612839, https://ajuda.clint.digital/pt-BR/articles/9015029 | Não apoiar confirmação de prova ou do dia do evento num canal não oficial. Se ele existir para conversas, situação da conexão visível, alerta de queda e fila de reenvio. |
| Automação sem teste e sem rastro | Não há modo de teste documentado; a recomendação é testar com um negócio real. Uma tela de log de execução por contato também não aparece. | https://ajuda.clint.digital/pt-BR/articles/13892138; lacunas L07 e L19 | Modo de simulação e histórico de execução por cliente (OP-04, OP-05). |
| A mesma palavra com efeitos diferentes | Cancelar uma campanha agendada pela API é definitivo (CANCELED, não pode ser reagendada); na tela Campanhas, segundo a própria referência da API, cancelar devolve a campanha para Rascunho. A central de ajuda mostra o status Cancelado, mas não descreve a ação. | https://clint-api.readme.io/reference/delete_v2-campaigns-scheduled-id, https://ajuda.clint.digital/pt-BR/articles/11158267 | Cada verbo com um efeito só, igual na tela, na API e nas automações; se precisar de dois efeitos, dois nomes (por exemplo cancelar e voltar para rascunho). |
| Chamada de saída sem autenticação e sem rastro | O webhook de saída do CRM tem só método e Content-Type documentados, sem autenticação, e é desativado após 3 falhas seguidas, sem registro de saída descrito. Os webhooks de SMS, voz e mensagens recebidas da mesma empresa são assinados com HMAC (os de status do WhatsApp não são, segundo a referência). | https://ajuda.clint.digital/pt-BR/articles/6495685, https://clint-api.readme.io/llms.txt; lacunas L04 e L55 | Toda saída assinada, registrada e com reenvio (OP-36); desativação nunca silenciosa. |
| Sucesso aparente que não fez nada | Atualizar pela API o telefone de um contato já validado no WhatsApp, sem a opção de forçar, responde 200 e mantém o número antigo em silêncio. | https://clint-api.readme.io/reference/post_v1-deals-id | Nunca responder sucesso quando nada mudou; dizer o motivo e o que fazer. |
| Registro sem autor | Concluir uma atividade pela API não registra quem concluiu. | https://clint-api.readme.io/reference/post_v2-activities-id-complete | Toda ação com autor, inclusive automação, IA e integração (OP-38). |
| Exclusão que continua ocupando lugar | Um negócio removido continua ocupando a vaga do contato naquela origem, e a API recusa um novo com erro 409. | https://clint-api.readme.io/reference/post_v1-deals-id | Definir o que uma exclusão lógica bloqueia e oferecer recriação consciente, com registro. |
| Recurso que existe só para algumas contas, sem lista clara | Integração com Google Agenda e Outlook, horários de atendimento e conectores aparecem como disponíveis para contas com o recurso liberado; o status de disponibilidade da equipe está em liberação gradual, e quem não vê a bolinha no avatar fica sabendo que ainda não recebeu o recurso. | https://ajuda.clint.digital/pt-BR/articles/17604347, https://ajuda.clint.digital/pt-BR/articles/18336465 | Se houver recursos ligados por conta ou por plano, a tela deve dizer o que está ligado e o que não está, em vez de a equipe descobrir pela ausência do botão. |
| Número de resultado sem método | O site apresenta 49x mais chance de fechar, 85% dos leads filtrados, 92% das vendas depois do agente e queda de 21 vezes em 5 minutos, como médias de clientes, sem amostra, período ou método. | https://www.useclint.com/agentes-ia-whatsapp-instagram | Não usar esses números como meta. Medir os próprios, com fórmula escrita (OP-29). |

## 15. Ordem sugerida

A ordem parte de uma ideia simples: primeiro o que torna os dados confiáveis e o acesso protegido, depois o que acerta o momento e evita falta, depois o que mantém a conversa viva, depois o que mede e amplia, e por último o que entrega decisão para a IA. Inverter isso sai caro, automação em cima de cadastro duplicado manda mensagem em dobro, IA lendo base desatualizada cota preço errado com segurança, campanha sem consentimento derruba o número que também confirma as provas das noivas.

Duas ressalvas. A ordem depende da auditoria do código, o que já existir no Studio Gestão sai da lista ou vira melhoria pontual. E ela é sugestão de produto, não cronograma.

| Etapa | Oportunidades | Por que nesta posição |
|---|---|---|
| 1. Base de dados e acesso | OP-21, OP-22, OP-23, OP-25, OP-42, OP-32, OP-38, OP-39, OP-40 | Tudo o que vem depois lê funis, campos e cadastros, e grava ações em nome de alguém; sem isso, cada automação herda o erro da base |
| 2. Momento certo e menos falta | OP-01, OP-26, OP-03, OP-04, OP-07, OP-06, OP-14, OP-18, OP-17 | É onde o estúdio perde dinheiro mais diretamente, horário vazio e lembrete no dia errado; consentimento e modelos entram aqui por serem pré-requisito de qualquer envio fora da janela |
| 3. Conversa contínua | OP-02, OP-15, OP-16, OP-13, OP-24, OP-33, OP-05, OP-35, OP-36 | Com a base e os lembretes estáveis, vale reduzir orçamento esquecido e repetição de pergunta; integrações seguras entram junto, pois trazem contatos de fora |
| 4. Medir e ampliar | OP-29, OP-19, OP-20, OP-31, OP-34, OP-37, OP-28, OP-30, OP-43, OP-41 | Indicador só faz sentido com dado limpo e processo estável; campanhas em escala só depois de consentimento e limites |
| 5. IA com limite | OP-11, OP-09, OP-10, OP-08, OP-12, OP-27 | Primeiro teto de custo e fonte confiável, depois extração com confirmação, depois resposta à cliente, e por último IA que age na agenda |

As cinco de maior prioridade, pelo peso no dia a dia do estúdio e pelo risco que evitam:

| Ordem | Oportunidade | Motivo |
|---|---|---|
| 1 | OP-01, cadência pela data do evento | A data do casamento organiza a operação inteira, e data que muda sem recalcular gera o erro mais visível para a noiva |
| 2 | OP-26, confirmação com botões e registro de falta | Ataca o custo mais direto, horário vazio de prova, aula ou atendimento social |
| 3 | OP-02, retomada que para quando a cliente responde | Recupera orçamentos de noivas e madrinhas sem o constrangimento da mensagem fora de contexto |
| 4 | OP-04, histórico de execução por cliente | Sem ele, nenhuma das anteriores pode ser auditada nem defendida diante de uma reclamação |
| 5 | OP-17, consentimento e pedido de saída | Protege o número de WhatsApp que sustenta as outras quatro e atende a LGPD |

Se a auditoria mostrar lacunas em permissões, auditoria ou autenticação (OP-32, OP-38, OP-39), essas três passam à frente de todas, mesmo sem aparecer para a cliente.

## 16. Limites deste documento

Nenhuma funcionalidade da Clint foi testada em conta, então nada aqui tem a classificação de teste autorizado. Regras da Meta citadas (janela, limites diários, preços por categoria, códigos de erro) vêm de artigos da Clint com datas entre 2025 e 2026 e precisam ser conferidas na documentação da própria Meta antes de virar regra no Studio Gestão. Itens marcados como texto promocional mostram intenção declarada, não comportamento comprovado. Nenhum preço da Clint foi usado como referência de custo para o estúdio.

As perguntas para a auditoria, reunidas na última coluna do CSV, são o próximo passo natural: respondidas, elas dizem quais oportunidades já estão cobertas, quais pedem ajuste e quais seriam novas.
