# 10. Plano de testes para uma conta de demonstração da Clint

Este plano é o roteiro para fechar, numa conta de teste autorizada pela usuária, as perguntas que a pesquisa pública deixou abertas no [documento 09](09-lacunas-de-investigacao.md). Nada aqui foi executado ainda. Cada teste traz o que a documentação da Clint diz, para que a tela possa ser comparada com ela, e o que registrar, para que a evidência continue valendo depois.

O plano completo, linha a linha, está também em [`10-plano-de-testes.csv`](10-plano-de-testes.csv). A fase de cada teste aparece no começo da coluna `custo_estimado`, e as linhas estão ordenadas por fase e, dentro da fase, por prioridade.

Como ler as referências: "artigo 12070107" abre em `https://ajuda.clint.digital/pt-BR/articles/12070107`, e "referência da API, post_v1-deals-id" abre em `https://clint-api.readme.io/reference/post_v1-deals-id`. As páginas do site comercial são citadas pelo caminho (por exemplo /planos, em `https://www.useclint.com/planos`) e valem como promessa comercial, não como regra documentada.

Um cuidado de partida, a Clint trocou de versão em 02/11/2026 (artigo 17604347), e muitos manuais ainda descrevem telas da versão anterior. Quando um caminho de menu citado aqui não existir, registre o caminho real e siga o teste, essa diferença também é resultado.

## 1. Regras de segurança do teste

Estas regras valem para todos os testes, sem exceção. Se algum passo pedir para quebrar uma delas, o teste para e a decisão volta para a usuária.

1. **Só dados fictícios.** Nomes inventados (Aurora Teste, Beatriz Teste, Carla Teste, Diana Teste), e-mails no domínio exemplo.com, valores, documentos e datas inventados. Telefones, só de pessoas da própria equipe de teste que deram consentimento por escrito para receber mensagens e ligações de teste. Nunca clientes reais, nunca a base do estúdio, nunca fotos de clientes.
2. **Nenhuma mensagem para cliente real.** Nenhuma campanha para lista real. Campanhas e fluxos com envio vão só para 1 a 3 números da equipe, e a lista é conferida antes de cada envio.
3. **Nenhum pagamento sem decisão explícita da usuária.** Isso inclui recarga da Carteira Clint, compra de créditos de SMS ou voz, saldo VOIP, assento, agente, transcrição e troca de plano. A recarga automática da Carteira fica desligada do começo ao fim (artigo 12860999). Todo teste que consome Carteira, créditos de SMS ou voz, VOIP ou créditos de IA traz o custo estimado e só roda com aprovação.
4. **Nada invasivo.** Não contornar autenticação, não adivinhar tokens nem URLs de outras contas, não procurar vulnerabilidades, não fazer força bruta, carga ou estresse. Chamadas de API em ritmo humano, com alguns segundos entre elas. Respeitar os termos de uso da Clint e as políticas da Meta para WhatsApp Business e Instagram.
5. **Evidência de cada teste.** Captura de tela com data e hora visíveis, texto exato das mensagens de interface copiado, horário de cada ação e de cada efeito. O resultado entra como **"Confirmada por teste autorizado"**, com a data do teste, o plano e a versão da conta. O que a tela não mostrar fica como "Não verificada", sem palpite.

Mais alguns combinados que protegem o estúdio:

- O número de WhatsApp de produção, o Instagram e a agenda Google do estúdio ficam fora da conta de teste. Conectar ao WhatsApp Oficial um número que já está em outro provedor pode tirá-lo de lá (nota 03, WOC-006), por isso o teste usa um número exclusivo. No canal por QR Code, a sincronização de mensagens antigas fica desmarcada (artigo 8712577) e o chip não pode ter conversas reais.
- Token da API e URLs de webhook são credenciais. Ficam num cofre, aparecem mascarados nas capturas e no relatório e são revogados ao fim.
- Toda automação nasce desligada e é desligada ao fim do teste. Antes de publicar, confira que ela só reage a tags ou palavras-chave de teste, como `TESTE-S`.
- Critério de parada imediata: envio para número fora da lista da equipe, débito não previsto, laço que não para ou aviso da Meta sobre o número. Desligue os fluxos, registre o que aconteceu e avise a usuária antes de continuar.

## 2. Preparação, antes do primeiro teste

A preparação não é teste, mas sem ela nenhuma evidência fica de pé. Vale reservar meio dia para isso.

**Autorização e orçamento.** A usuária autoriza por escrito o uso da conta de teste e define um teto em reais para a Fase 2. A Fase 3 é aprovada teste a teste.

**Conta.** O teste grátis documentado é de 7 dias, sem cartão (artigo 18683498). Os testes longos, como o T-AUT-10 (4 dias) e o T-CRM-06 (3 dias), começam no primeiro dia. Se a conta de teste não liberar automações, API ou agentes, registre a tela de bloqueio e combine com a usuária se vale pedir uma demonstração estendida à Clint.

**Registro inicial.** Antes de qualquer teste, capture a tela de plano, o saldo da Carteira, o extrato e a lista de usuários. Isso é a linha de base para medir custo e mudanças.

**Massa de dados fictícia.**

| Item | Conteúdo sugerido |
|---|---|
| Origens | Teste Noivas, Teste Pós-venda, Teste Cursos, Teste Etapas, Teste Laço, Teste Distribuição, Teste Indicadores, Teste Integração, Teste Vendas |
| Contatos | Aurora Teste, Beatriz Teste, Carla Teste, Carla T., Diana Teste e mais 25 contatos numerados (Contato Teste 01 a 25), todos com e-mail @exemplo.com |
| Campos | Data do evento (teste), Valor orçamento (teste), Cidade (teste), Nome do pacote (teste), Preferência (teste) |
| Tags | Uma tag por teste, com o código do teste no nome quando couber |
| Telefones | Número Equipe A, B e C, de pessoas da equipe que consentiram, e um chip exclusivo para o canal por QR Code |
| Usuários | Dois ou três usuários fictícios em assentos já incluídos no plano |

**Receptor de webhook da equipe.** Vários testes usam a ação Enviar webhook como contador, sem mandar mensagem a ninguém. Para isso a equipe precisa de um endereço próprio que registre horário, cabeçalhos e corpo de cada requisição e que possa ser configurado para responder 200, 500 ou demorar. Pode ser um serviço de inspeção de requisições escolhido pela equipe ou um pequeno servidor próprio. Como só trafegam dados fictícios, o risco é baixo, mas a URL continua sendo tratada como credencial.

**Padrão de evidência.** Uma pasta por teste, arquivos nomeados como `T-AUT-05_20261215_1432_insights.png`, e uma planilha de execução com: id do teste, data e hora, quem executou, plano e versão da conta, resultado observado, classificação, arquivos de evidência, se diverge da documentação e custo real.

## 3. Fases

| Fase | O que entra | Custo | Aprovação | Para seguir adiante |
|---|---|---|---|---|
| Fase 1 | Telas, CRM, automações sem bloco de envio, integrações com o receptor próprio, API só de leitura (com uma escrita controlada em dado fictício, T-API-04) | Zero previsto | Autorização geral da usuária | Resultados registrados e todos os fluxos desligados |
| Fase 2 | Mensagens trocadas só com 1 a 3 números da equipe, de preferência no canal por QR Code e em conversas iniciadas pela equipe | Baixo. No WhatsApp Oficial, o artigo 17234890 publica R$ 0,05 por mensagem de serviço entregue desde 01/10/2026 | Teto em reais da Fase 2, definido antes | Gasto real conferido no histórico da Carteira |
| Fase 3 | IA e Aura, SMS, voz, VOIP, campanha enviada, modelos de mensagem pagos e o teste de pausa por saldo | Variável, estimado em cada teste | Uma aprovação por teste | Fim do plano |

Os preços citados são os que a Clint publicou, na data de cada artigo. Preço da Meta muda com frequência, então o valor que vale é o que a tela mostrar no dia, e é ele que vai para a planilha.

## 4. Motor de automações, onde olhar com mais cuidado

O motor de automações é a parte com mais perguntas abertas e a que mais pesa no desenho do Studio Gestão. Quase tudo pode ser testado na Fase 1, sem mandar mensagem a ninguém, usando um truque simples: o último bloco do fluxo é um Enviar webhook para o receptor da equipe. Cada requisição recebida é uma execução, com horário exato, e isso responde reentrada, concorrência, laço e atraso sem custo.

| Tema | Teste | O que se quer saber |
|---|---|---|
| Reentrada | T-AUT-05 | Se o contato entra duas vezes ou se o atraso reinicia |
| Deduplicação | T-AUT-06, T-AUT-10 | Se Criar negócio duplica ou atualiza; se a republicação do gatilho por data dispara em dobro |
| Concorrência entre fluxos | T-AUT-07, T-AUT-17, T-IA-05 | Se os dois fluxos rodam ou se o último prevalece, sem e com envio |
| Laço por mudança de etapa | T-AUT-08 | Se um fluxo que move etapa dispara outro e se existe freio |
| Gatilho por data | T-AUT-10 | Registros antigos, datas passadas, mudança de data, republicação |
| Desligar com contatos em atraso | T-AUT-11 | Se quem espera é descartado, congelado ou disparado em lote |
| Pausa por saldo | T-AUT-19 | Limiar, destino de quem estava no meio, volta automática ou republicação |
| Suspensão pelo atendente | T-AUT-09, T-IA-06 | Se a pausa de 30 minutos existe e se o fluxo volta depois |
| Histórico de execução | T-AUT-12, T-API-07 | Onde ver cada passo por contato |
| Versionamento | T-AUT-13 | Comparar, restaurar e qual versão vale para quem já entrou |
| Modo de teste | T-AUT-14 | Se existe; a documentação não cita nenhum |

O laço do T-AUT-08 é o único teste da Fase 1 que pode sair do controle. Ele tem um atraso de 2 minutos de propósito e só roda com alguém olhando, com os dois fluxos abertos para desligar.

## 5. Roteiro por fase

Dentro de cada fase, a ordem é por prioridade. Alta quer dizer que a resposta muda o desenho de uma funcionalidade candidata no Studio Gestão, Média muda um detalhe, Baixa é curiosidade útil, a mesma escala do documento 09.

### Fase 1, sem custo e sem mensagens (53 testes)

| Teste | Módulo | Objetivo | Lacunas | Prioridade | Custo estimado |
|---|---|---|---|---|---|
| T-ATD-01 | Central de atendimento | Conectar na mesma conta um canal WhatsApp por QR Code e um WhatsApp Oficial e comparar o que cada um permite. | Contradição "canal QR Code" (09, seção 3); L38 (parcial) | Alta | Sem custo previsto. |
| T-AUT-01 | Automações | Levantar a lista completa e atual de gatilhos da tela "Iniciar quando..." e quais aparecem desabilitados, por categoria e por canal. | L01 | Alta | Sem custo previsto. |
| T-AUT-02 | Automações | Listar todas as ações do bloco de ação e confirmar se existem criar atividade, enviar e-mail, notificar usuário interno, remover tag e trocar dono do negócio. | L03 | Alta | Sem custo previsto. |
| T-AUT-04 | Automações | Confirmar os operadores do gatilho de campo e das condições de negócio e a lógica entre grupos de condições (E ou OU). | L12; L13 | Alta | Sem custo previsto. |
| T-AUT-05 | Automações | Testar reentrada: o mesmo contato pode estar duas vezes no mesmo fluxo, e o gatilho dispara de novo se o evento se repete enquanto ele espera num atraso. | L05 | Alta | Sem custo previsto. |
| T-AUT-06 | Automações | Verificar o que a ação "Criar negócio" faz quando o contato já tem negócio vinculado: cria um novo ou atualiza o existente, e qual negócio e qual origem. | Contradição "Criar negócio" (09, seção 3); L50 | Alta | Sem custo previsto. |
| T-AUT-07 | Automações | Concorrência sem envio: dois fluxos publicados com o mesmo gatilho rodam os dois, em que ordem, e a regra "o último fluxo prevalece" vale para ações de CRM. | L06 | Alta | Sem custo previsto. |
| T-AUT-08 | Automações | Laço por mudança de etapa: Mover para etapa feito por automação dispara outro fluxo com gatilho de etapa, e existe proteção contra laço. | L18 | Alta | Sem custo previsto. |
| T-AUT-10 | Automações | Gatilho por data com registros antigos e datas passadas: registros preenchidos antes da publicação são agendados, o que acontece com data no passado, com mudança de data e com republicação. | L14 | Alta | Sem custo previsto. |
| T-AUT-11 | Automações | Desligar uma automação com contatos esperando num atraso: eles são descartados, ficam congelados ou seguem ao religar. | L09 | Alta | Sem custo previsto. |
| T-AUT-12 | Automações | Encontrar o histórico de execução por contato e por fluxo: onde a tela mostra cada passo, os erros e o motivo de não execução. | L07 | Alta | Sem custo previsto. |
| T-AUT-14 | Automações | Confirmar se existe modo de teste ou simulação de fluxo e registrar o que a tela oferece para validar antes de publicar. | L19 | Alta | Sem custo previsto. |
| T-AUT-16 | Automações | Webhook disparado pela automação: formato, cabeçalhos, autenticação, tempo limite, novas tentativas e registro de falha. | L04; L55 (parcial) | Alta | Sem custo previsto. |
| T-CRM-02 | CRM e indicadores | Mescla de contatos: para onde vão negócios, conversas, tags e anexos, se dá para desfazer e qual é o critério de duplicidade. | L49 | Alta | Sem custo. |
| T-CRM-04 | CRM e indicadores | Algoritmo da distribuição automática de dono: ordem, desempate, usuário ausente ou desativado e horário. | L48 | Alta | Sem custo. |
| T-CRM-05 | CRM e indicadores | Descobrir se a tag pertence ao contato ou ao negócio: adicionar por um, ver no outro, remover. | Contradição "tag pertence a quem" (09, seção 3) | Alta | Sem custo. |
| T-CRM-08 | CRM e indicadores | Fórmulas de taxa de conversão, ciclo médio, tempo de resposta, ticket médio e projeção, com base controlada. | L46 | Alta | Sem custo. |
| T-EQP-02 | Equipe, conta e planos | Permissões: chaves de cada bloco, grupos padrão e diferença entre master, usuário principal e administrador. | L60; L63 | Alta | Sem custo, desde que nenhum assento seja contratado. |
| T-EQP-03 | Equipe, conta e planos | Segurança de acesso na web: 2FA, política de senha, expiração de sessão, lista de sessões, logout remoto, SSO e restrição por IP. | L61 | Alta | Sem custo. |
| T-EQP-06 | Equipe, conta e planos | Log de auditoria geral da conta. | L62 | Alta | Sem custo. |
| T-IA-01 | Inteligência artificial | Mapear a aba Configurar do agente na versão nova: campos, ferramentas, escolha de modelo, rascunho, publicação e versões. | L20 | Alta | Sem custo previsto, desde que Testar e Aura não sejam usados. |
| T-INT-01 | Integrações | URL de entrada dos webhooks genéricos: tem token, pode ser regenerada, aceita assinatura. | L54 | Alta | Sem custo. |
| T-INT-02 | Integrações | Webhook de saída de CRM: corpo completo, cabeçalhos, assinatura, tentativas antes das 3 falhas que desativam e histórico de envios. | L55 | Alta | Sem custo. |
| T-INT-04 | Integrações | Deduplicação de contato entre origens e normalização de telefone (DDI, nono dígito). | L56 | Alta | Sem custo. |
| T-WOC-03 | WhatsApp Oficial e campanhas | Criar um modelo de mensagem dentro da Clint, mapear as variáveis para campos e acompanhar a aprovação. | Contradição "onde se criam modelos de mensagem" (09, seção 3); L37 | Alta | Sem custo previsto. |
| T-WOC-07 | WhatsApp Oficial e campanhas | Limite diário da Meta: o que a tela mostra antes do disparo e se avisa quando a lista passa do limite. | L33 (parcial) | Alta | Sem custo. |
| T-API-01 | API pública | Onde se gera o token da API e onde se configuram os escopos. | L67 | Média | Sem custo. |
| T-API-03 | API pública | Respostas 403 por escopo ausente e por recurso não liberado. | L67 | Média | Sem custo. |
| T-API-04 | API pública | Confirmar a regra 409 deal_already_in_origin e a vaga ocupada por negócio removido. | L50 | Média | Sem custo. |
| T-API-05 | API pública | Limites de uso nos grupos além de SMS e voz, observando só respostas normais. | L68 (parcial) | Média | Sem custo. |
| T-API-06 | API pública | MCP da Clint: onde se liga, como autentica, qual escopo e o que expõe. | L69 | Média | Sem custo previsto. |
| T-API-07 | API pública | Ler pela API as provas de outros testes: histórico do negócio e tags. | L07 (apoio); contradição "tag pertence a quem" (apoio) | Média | Sem custo. |
| T-AUT-03 | Automações | Entender o Randomizador e o "Iniciar outra automação": percentuais, distribuição real e passagem de contexto (negócio de referência, campos) para o fluxo filho. | L02 | Média | Sem custo previsto. |
| T-AUT-13 | Automações | Versionamento: ver a lista de versões, comparar e restaurar uma versão anterior, e confirmar qual versão vale para quem está em atraso. | L08 | Média | Sem custo previsto. |
| T-AUT-15 | Automações | Tempo na etapa: o relógio reinicia quando o negócio sai e volta para a etapa. | L17 | Média | Sem custo previsto. |
| T-AUT-20 | Automações | Limites de fluxos por conta, de blocos por fluxo e de execuções, e como a tela informa. | L16 (parcial) | Média | Sem custo previsto. |
| T-CRM-01 | CRM e indicadores | Tentar criar pela tela um segundo negócio aberto para o mesmo contato na mesma origem e comparar com a regra da API. | L50 | Média | Sem custo. |
| T-CRM-03 | CRM e indicadores | Importação CSV: limites, formatos de data e telefone e comportamento com contato existente nos níveis Conservador, Padrão e Agressivo. | L51; L56 (parcial) | Média | Sem custo. |
| T-CRM-06 | CRM e indicadores | Dias parado na etapa: zera com atividade ou só com mudança de etapa, e o alerta de tempo usa a mesma base. | L52 | Média | Sem custo. |
| T-CRM-07 | CRM e indicadores | Lista completa de tipos de campo personalizado e onde cada tipo pode ser usado (gatilho, condição, variável, filtro). | L53; L12 (parcial) | Média | Sem custo. |
| T-CRM-09 | CRM e indicadores | Conteúdo dos painéis modelo e dos modelos prontos da Central de Modelos. | L47 | Média | Sem custo. |
| T-EQP-01 | Equipe, conta e planos | Tela de plano: nomes, preços, limites e o que está incluído, para resolver as contradições de planos. | L66 | Média | Sem custo. |
| T-EQP-04 | Equipe, conta e planos | Desativar o assento de um usuário e verificar se o assento fica livre para outro convite. | Contradição "assento desativado" (09, seção 3) | Média | Sem custo, se nenhum assento for contratado. |
| T-IA-02 | Inteligência artificial | Base de conhecimento: formatos aceitos, URL ou texto colado, e se o limite de 50 arquivos é por base ou por conta. | L21 | Média | Custo de indexação não documentado; parar e registrar se houver débito. |
| T-IA-03 | Inteligência artificial | Teto diário e mensal de gasto do agente: onde se define, se há alerta antes e o que acontece ao atingir. | L26 | Média | Sem custo previsto. |
| T-INT-03 | Integrações | Integração Clint para Clint: webhook de uma origem para outra e o que acontece com o status do negócio. | Contradição "status em integração entre origens" (09, seção 3); L57 (parcial) | Média | Sem custo. |
| T-INT-05 | Integrações | Webhook de entrada com etapa inexistente, status inválido ou dono que não é usuário. | L57 | Média | Sem custo. |
| T-INT-06 | Integrações | Reprocessar um webhook que já deu certo gera duplicidade. | L58 | Média | Sem custo. |
| T-INT-07 | Integrações | Lista atual de integrações nativas na tela e situação de ERPs e lojas. | L59 | Média | Sem custo. |
| T-WOC-01 | WhatsApp Oficial e campanhas | Conectar um número de teste ao WhatsApp Oficial e localizar onde a tela mostra a qualidade do número, o nível de limite e os erros 131042 e 131049. | L38 | Média | Sem custo previsto na conexão; a Meta pode pedir forma de pagamento (nota 03, WOC-012). |
| T-WOC-02 | WhatsApp Oficial e campanhas | Ler a taxa da Clint sobre o preço da Meta, a tabela da linha de crédito e o prazo da migração obrigatória. | L36 | Média | Sem custo, só leitura de tela. |
| T-API-02 | API pública | Paginação da v1: envelope e combinação de limit, offset e page. | Nenhuma lacuna do 09 (confirma regra da referência) | Baixa | Sem custo. |
| T-IA-12 | Inteligência artificial | Transcrição de chamadas: preço por usuário e opções visíveis na tela de contratação, sem contratar. | L30 (parcial) | Baixa | Sem custo, se nada for contratado. |

### Fase 2, mensagens só para a equipe (12 testes)

| Teste | Módulo | Objetivo | Lacunas | Prioridade | Custo estimado |
|---|---|---|---|---|---|
| T-ATD-02 | Central de atendimento | Distribuição de conversas: rodízio, por carga, por setor, fila, limite por atendente, SLA e encerramento por inatividade. | L39 | Alta | Sem custo no QR Code; no Oficial, o artigo 17234890 publica R$ 0,05 por mensagem de serviço entregue a partir de 01/10/2026 e nada para mensagem não entregue (conferir na tela, preço da Meta muda). |
| T-AUT-09 | Automações | Verificar a suspensão automática de 30 minutos das automações quando o atendente responde pelo chat: se acontece, se aparece no filtro Suspensas e se o fluxo retoma depois ou fica encerrado. | Contradição "suspensão quando o atendente responde" (09, seção 3); L23 (parcial) | Alta | Baixo: até 6 mensagens dentro da janela no WhatsApp Oficial; o artigo 17234890 publica R$ 0,05 por mensagem de serviço entregue a partir de 01/10/2026 e nada para mensagem não entregue (conferir na tela, preço da Meta muda). |
| T-AUT-17 | Automações | Concorrência com envio: dois fluxos que enviam WhatsApp ao mesmo contato pelo mesmo número; os dois enviam ou só o último vale. | L06 | Alta | Baixo: até 4 mensagens; o artigo 17234890 publica R$ 0,05 por mensagem de serviço entregue a partir de 01/10/2026 e nada para mensagem não entregue (conferir na tela, preço da Meta muda). |
| T-EQP-05 | Equipe, conta e planos | Efeito de excluir um usuário sobre conversas, atividades, gravações e automações que o citam. | L64 | Alta | Sem custo (a conversa já existe da Fase 2). |
| T-EQP-07 | Equipe, conta e planos | Metas por usuário, ranking e tempo de primeira resposta por atendente. | L65 | Alta | Sem custo no QR Code. |
| T-API-08 | API pública | Ler estados de mensagem e de chat dos testes da Fase 2. | L41 (apoio) | Média | Sem custo. |
| T-ATD-03 | Central de atendimento | Respostas rápidas: aceitam variáveis e quais. | L40 | Média | Sem custo no QR Code. |
| T-ATD-04 | Central de atendimento | Estados de entrega na tela e opção de reenvio. | L41 | Média | Baixo no Oficial (o artigo 17234890 publica R$ 0,05 por mensagem de serviço entregue a partir de 01/10/2026 e nada para mensagem não entregue (conferir na tela, preço da Meta muda)); sem custo no QR Code. |
| T-ATD-05 | Central de atendimento | Menção a colegas em notas internas: notifica na tela. | L42 | Média | Sem custo. |
| T-ATD-07 | Central de atendimento | Paridade do app com a web: notas, agendamento, espera, fixar, grupos e suspensão. | L44 | Média | Sem custo se nada for enviado. |
| T-AUT-18 | Automações | Bloco Salvar dados do nó de WhatsApp: prazo de expiração e como captura a resposta (texto livre, botão, lista). | L11 | Média | Baixo: até 4 mensagens; o artigo 17234890 publica R$ 0,05 por mensagem de serviço entregue a partir de 01/10/2026 e nada para mensagem não entregue (conferir na tela, preço da Meta muda). |
| T-WOC-04 | WhatsApp Oficial e campanhas | Cancelar, pausar e editar pela tela uma campanha de WhatsApp agendada, sem deixar que ela seja enviada. | L32 | Média | Sem custo se cancelada antes do envio. |

### Fase 3, consumo de créditos, só com aprovação (13 testes)

| Teste | Módulo | Objetivo | Lacunas | Prioridade | Custo estimado |
|---|---|---|---|---|---|
| T-AUT-19 | Automações | Pausa por saldo da Carteira: em que saldo pausa, o que acontece com quem estava no meio do fluxo e se a volta é automática ou exige republicar. | L10 | Alta | Recarga decidida pela usuária (o valor mínimo da Carteira não está documentado). SMS em automação debita a Carteira por envio (artigo 12770254); modelo de utilidade a R$ 0,05 por entregue (artigo 17234890). |
| T-IA-05 | Inteligência artificial | Como o agente decide a Transição da Conversa (descrição em texto, palavra-chave ou classificação) e quantas transições cabem. | L22; L06 (variante com IA) | Alta | Cerca de 15 a 30 respostas de IA pelos preços do artigo 12069761, mais as mensagens do WhatsApp Oficial. |
| T-IA-06 | Inteligência artificial | Humano responde no meio da conversa do agente: o agente para, pausa ou continua, e existe forma de devolver a conversa para a IA. | L23 | Alta | Poucas respostas de IA (artigo 12069761), mais as mensagens do WhatsApp Oficial. |
| T-IA-07 | Inteligência artificial | Transferência para humano: gatilhos configuráveis, mensagem de passagem ao cliente e aviso ao atendente. | L24 | Alta | Poucas respostas de IA (artigo 12069761), mais as mensagens do WhatsApp Oficial. |
| T-IA-10 | Inteligência artificial | Regras do agendamento feito pelo agente: duração, antecedência mínima, intervalos, escolha de vendedor, fuso e reunião presencial. | L31 | Alta | Poucas respostas de IA (artigo 12069761). |
| T-IA-11 | Inteligência artificial | Aura: pede confirmação antes de executar, respeita o perfil de permissão do usuário e consome créditos de quê. | L28 | Alta | Consome créditos Aura do plano; preço em reais não publicado. |
| T-WOC-06 | WhatsApp Oficial e campanhas | Pedido de saída: a Clint reconhece "SAIR" ou "PARAR" e bloqueia envios futuros. | L35 | Alta | 2 a 4 mensagens de modelo (artigo 17234890). |
| T-ATD-06 | Central de atendimento | Gravação de ligação VOIP: aviso de consentimento, onde fica, quem acessa e por quanto tempo. | L43 | Média | Tarifa VOIP publicada em artigo antigo, com planos Starter, Growth e Elite; conferir na tela antes. |
| T-IA-04 | Inteligência artificial | Unidade real de cobrança do agente e se a aba Testar é cobrada. | L25 | Média | Estimativa pelos preços publicados: 10 respostas de IA entre R$ 0,05 e R$ 0,38 cada (artigo 12069761), mais as mensagens do WhatsApp Oficial. |
| T-IA-08 | Inteligência artificial | Memória do agente: lembra conversas anteriores do mesmo contato além das últimas 30 mensagens e dos campos do CRM. | L29 | Média | Poucas respostas de IA (artigo 12069761). |
| T-IA-09 | Inteligência artificial | Lead scoring: onde a nota é gravada e se ela dispara automação. | L27 | Média | Poucas respostas de IA (artigo 12069761). |
| T-WOC-05 | WhatsApp Oficial e campanhas | Enviar uma campanha só para 1 a 3 números da equipe e registrar velocidade, relatório e limite de contatos exibido. | L34 | Média | Até 3 mensagens de Utilidade a R$ 0,05 cada pelo artigo 17234890 (Marketing seria R$ 0,54). |
| T-AUT-21 | Automações | Mensagem de voz fora do Período de Envio: espera a abertura do período ou é descartada. | L15 | Baixa | Voz em automação: R$ 0,15 a cada 30 segundos de áudio (artigo 12745121). |

## 6. Testes em detalhe

Os blocos abaixo trazem o mesmo conteúdo do CSV, agrupados por módulo. Em "O que a documentação diz", o texto resume a fonte, e "não documentado" quer dizer que nenhuma fonte lida responde.

### 6.1 Automações

#### T-AUT-01. Levantar a lista completa e atual de gatilhos da tela "Iniciar quando..." e quais aparecem desabilitados, por categoria e por canal.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L01.
- **Pré-condições:** Conta com o módulo de automações liberado. Primeira rodada sem canal conectado; segunda rodada depois do T-ATD-01 e do T-WOC-01 (canais de teste conectados).
- **Passos:**
  1. Automações > nova automação > + Novo gatilho.
  2. Abrir cada categoria (WhatsApp, Instagram, Negócios, Contatos, Atividades, Campanha e qualquer outra que aparecer) e capturar a lista inteira.
  3. Passar o mouse sobre itens em cinza e copiar o texto do aviso, se houver.
  4. Repetir depois de conectar os canais de teste e comparar as duas listas.
  5. Descartar o rascunho sem publicar.
- **O que a documentação diz:** Capturas oficiais de 02/03/2026 no artigo 12893406 mostram WhatsApp, Instagram, Negócios, Contatos, Atividades e Campanha, com Instagram, Atividades e Campanha em cinza em parte delas. Artigos mais novos citam gatilho por data (15436623), tempo na etapa (15345388), campo alterado (14978921), contato criado e contato entrou em lista (15502817), clique em anúncio (14998038) e contato sem responder (18621500). A lista completa não está documentada.
- **O que registrar:** Captura de cada categoria com data e hora; nome literal de cada gatilho; texto de cada aviso de item desabilitado; diferença antes e depois de conectar canais; plano e versão da conta (app.useclint.com).
- **Risco e cuidado:** Nenhum envio. A tela da versão nova pode divergir das capturas antigas, registrar a diferença em vez de forçar a correspondência.
- **Custo estimado:** Sem custo previsto.

#### T-AUT-02. Listar todas as ações do bloco de ação e confirmar se existem criar atividade, enviar e-mail, notificar usuário interno, remover tag e trocar dono do negócio.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L03.
- **Pré-condições:** Rascunho de automação com gatilho "Tag adicionada" (tag fictícia teste-acoes).
- **Passos:**
  1. No rascunho, clicar em + Adicionar ação.
  2. Abrir cada grupo (Dados do contato, Atendimento, Integrações, CRM e outros que existirem) e capturar a lista.
  3. Buscar cada ação procurada pelo nome e anotar se existe e com qual rótulo.
  4. Para as que existirem, abrir a configuração e capturar os campos, sem publicar.
  5. Verificar se Salvar campos aceita valor dinâmico (variável) ou só valor fixo.
- **O que a documentação diz:** O artigo 11970306 lista Adicionar tag, Mudar setor e atendente, Mudar status do atendimento, Enviar webhook, Enviar conversão para Meta Ads, Salvar campos (só valor fixo), Mover para etapa, Criar negócio e Definir status do negócio; o artigo 14978681 acrescenta Mover para origem. Remover tag, criar atividade, enviar e-mail, notificar usuário e trocar dono não são descritos; o artigo 13892138 cita "criar atividades" e "alterar responsáveis" só como exemplo. A página comercial /automacoes promete "Criar tarefa" e "Notificar o gestor" (promessa comercial, não documentação).
- **O que registrar:** Lista literal das ações por grupo; capturas dos campos de cada ação não documentada; resposta sobre valor dinâmico em Salvar campos.
- **Risco e cuidado:** Nenhum: rascunho não executa (artigo 13892138).
- **Custo estimado:** Sem custo previsto.

#### T-AUT-03. Entender o Randomizador e o "Iniciar outra automação": percentuais, distribuição real e passagem de contexto (negócio de referência, campos) para o fluxo filho.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L02.
- **Pré-condições:** Receptor de webhook da equipe (seção 2). Fluxo Pai (gatilho Tag adicionada teste-random) e Fluxo Filho, os dois só com ações de CRM e Enviar webhook. Dez contatos fictícios com e-mail exemplo.com.
- **Passos:**
  1. No Fluxo Pai, inserir Randomizador com dois ramos (por exemplo 50% e 50%); cada ramo adiciona uma tag diferente (ramo-a, ramo-b) e chama Enviar webhook com o nome do ramo.
  2. No ramo A, colocar Iniciar outra automação apontando para o Fluxo Filho, que move o "Negócio referente à automação" para uma etapa específica e chama Enviar webhook (filho).
  3. Publicar os dois fluxos.
  4. Aplicar a tag teste-random aos dez contatos, um a um, anotando a hora.
  5. Contar quantos caíram em cada ramo e conferir se o Filho agiu sobre o negócio certo.
- **O que a documentação diz:** O artigo 13892138 só cita os dois componentes, sem detalhe. Percentuais, aleatoriedade e passagem de contexto: não documentado.
- **O que registrar:** Opções do Randomizador (percentuais, número de ramos); distribuição obtida nos dez contatos; se o Filho exige gatilho próprio; qual negócio o Filho alterou; Insights dos dois fluxos; corpo das requisições recebidas.
- **Risco e cuidado:** Com dez contatos o percentual é só indicativo; não aumentar o volume para buscar estatística.
- **Custo estimado:** Sem custo previsto.

#### T-AUT-04. Confirmar os operadores do gatilho de campo e das condições de negócio e a lógica entre grupos de condições (E ou OU).

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L12; L13.
- **Pré-condições:** Campos fictícios: número "Valor orçamento (teste)", data "Data do evento (teste)", texto "Cidade (teste)". Dois contatos fictícios com valores conhecidos.
- **Passos:**
  1. Em rascunho, abrir o gatilho Campo > Valor do campo foi alterado para cada tipo de campo e capturar os operadores.
  2. Abrir a condição Negócio e capturar os operadores de Data de criação e de Tempo na etapa.
  3. Montar uma condição com Grupo 1 (Cidade igual a "Cidade A") e Grupo 2 (Valor maior que 1000); anotar se a tela mostra E ou OU entre os grupos e se deixa trocar.
  4. Publicar com ramos Sim e Não que só adicionam tags (sim-cond, nao-cond).
  5. Disparar com um contato que atende só o Grupo 1 e com outro que atende os dois.
- **O que a documentação diz:** O artigo 14978921 cita "é maior que", "é igual a" e outros. O artigo 14047895 lista Contém, Não contém, Igual, Diferente, Está vazio, Não está vazio e as opções "Corresponder a todas as condições" e "Corresponder a qualquer condição". O artigo 15182869 permite mais de um grupo e o 15502817 cita E e OU. A lógica entre grupos não está documentada.
- **O que registrar:** Operadores por tipo de campo; rótulo exibido entre grupos; tag recebida por cada contato.
- **Risco e cuidado:** Só ações de tag.
- **Custo estimado:** Sem custo previsto.

#### T-AUT-05. Testar reentrada: o mesmo contato pode estar duas vezes no mesmo fluxo, e o gatilho dispara de novo se o evento se repete enquanto ele espera num atraso.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L05.
- **Pré-condições:** Receptor de webhook da equipe. Fluxo R: gatilho Tag adicionada (reentrada), Atraso "Esperar um tempo" de 15 minutos, Enviar webhook com o id do contato. Contatos fictícios Aurora Teste e Beatriz Teste.
- **Passos:**
  1. Publicar R e anotar o horário.
  2. Aplicar a tag reentrada na Aurora (T0).
  3. Em T0 + 3 min, remover a tag e aplicar de novo (T1).
  4. Aguardar até T1 + 20 min e contar as requisições da Aurora no receptor.
  5. Conferir no Insights o número de execuções do gatilho e quantos contatos esperam no atraso.
  6. Ver o histórico do negócio e, com API liberada, GET /v2/deals/{id}/history (T-API-07).
  7. Repetir com a Beatriz, reaplicando a tag só depois que ela saiu do fluxo.
- **O que a documentação diz:** Reentrada durante a execução: não documentado (nota 01, F.14). O que existe: no atraso por campo de data, a reentrada substitui o agendamento anterior sem duplicar envios (artigo 15460229); contato suspenso só volta pelo gatilho, reiniciando o fluxo (artigo 12070107).
- **O que registrar:** Quantidade e horário das requisições por contato (uma, duas, ou uma com atraso reiniciado); contagem no Insights; histórico.
- **Risco e cuidado:** O webhook funciona como contador sem enviar mensagem a ninguém. Desligar R ao fim.
- **Custo estimado:** Sem custo previsto.

#### T-AUT-06. Verificar o que a ação "Criar negócio" faz quando o contato já tem negócio vinculado: cria um novo ou atualiza o existente, e qual negócio e qual origem.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** Contradição "Criar negócio" (09, seção 3); L50.
- **Pré-condições:** Origens fictícias Teste Noivas (etapas Novo e Orçamento) e Teste Pós-venda. Contato Beatriz Teste com um negócio aberto em Teste Noivas, etapa Novo, valor 100. Fluxo C: gatilho Tag adicionada (criar-negocio), ação Criar negócio.
- **Passos:**
  1. Variante A: Criar negócio na mesma origem Teste Noivas, etapa Orçamento. Publicar, aplicar a tag na Beatriz e contar os negócios dela em Teste Noivas; anotar etapa, valor, dono e histórico.
  2. Variante B: duplicar o fluxo (artigo 13826669) com Criar negócio em Teste Pós-venda e aplicar a tag em outro contato que só tem negócio em Teste Noivas.
  3. Variante C: contato sem nenhum negócio.
  4. Variante D: contato cujo único negócio em Teste Noivas está Perdido.
  5. Em cada variante, abrir o histórico do negócio e copiar o texto do evento.
- **O que a documentação diz:** O artigo 11672609 (28/06/2025) diz que a ação cria sempre um negócio novo e não atualiza. O artigo 11970306 (28/07/2026) diz que, se já existir negócio vinculado ao contato, ele será apenas atualizado. A referência da API aceita um negócio por identidade de contato em cada origem (post_v1-deals-id, 409 deal_already_in_origin). Qual negócio é atualizado e o que muda nele: não documentado.
- **O que registrar:** Negócios do contato antes e depois, por origem; campos alterados (etapa, status, dono, valor); texto exato do histórico; se a variante B criou negócio em outra origem; se a D reabriu o perdido ou criou outro.
- **Risco e cuidado:** Desligar o fluxo ao fim de cada variante para ele não reagir a tags de outros testes.
- **Custo estimado:** Sem custo previsto.

#### T-AUT-07. Concorrência sem envio: dois fluxos publicados com o mesmo gatilho rodam os dois, em que ordem, e a regra "o último fluxo prevalece" vale para ações de CRM.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L06.
- **Pré-condições:** Receptor de webhook da equipe. Fluxos K1 e K2 com o mesmo gatilho (Tag adicionada concorrencia); cada um chama Enviar webhook com um campo fixo que identifica o fluxo e Mover para etapa para etapas diferentes.
- **Passos:**
  1. Publicar K1 e depois K2, anotando os horários.
  2. Aplicar a tag a um contato fictício.
  3. Ver no receptor quantas requisições chegaram e em que ordem.
  4. Ver em que etapa o negócio terminou e o histórico.
  5. Repetir invertendo a ordem de publicação.
- **O que a documentação diz:** A regra "o primeiro fluxo é encerrado e estacionado, vale só o último iniciado" está documentada para fluxos com conversação por IA no mesmo dispositivo (artigo 12044946). Para outros fluxos: não documentado. O artigo 13892138 recomenda evitar várias automações para o mesmo evento.
- **O que registrar:** Requisições recebidas com corpo e horário; etapa final; histórico; se algum fluxo aparece como interrompido no Insights.
- **Risco e cuidado:** Só ações de CRM e webhook para receptor próprio.
- **Custo estimado:** Sem custo previsto.

#### T-AUT-08. Laço por mudança de etapa: Mover para etapa feito por automação dispara outro fluxo com gatilho de etapa, e existe proteção contra laço.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L18.
- **Pré-condições:** Receptor de webhook da equipe. Origem Teste Laço com etapas E1 e E2. Fluxo L1: gatilho "Negócio entrou na etapa" E1, Mover para etapa E2, Enviar webhook (L1). Fluxo L2: gatilho entrou na etapa E2, Atraso de 2 minutos, Mover para etapa E1, Enviar webhook (L2).
- **Passos:**
  1. Abrir L1 e L2 em abas separadas, prontos para desligar.
  2. Publicar L1 e L2.
  3. Criar um negócio fictício em E1.
  4. Acompanhar o receptor por no máximo 15 minutos.
  5. Ao fim, ou assim que passar de 6 requisições, desligar L2 e depois L1.
  6. Ver o histórico do negócio e o Insights dos dois fluxos.
- **O que a documentação diz:** Não documentado. A documentação só diz que, ao mover o negócio, passam a valer as atividades e prazos da nova etapa (artigo 11704970).
- **O que registrar:** Número de idas e voltas; horário de cada requisição; se o encadeamento acontece; se a Clint interrompeu sozinha e com qual mensagem.
- **Risco e cuidado:** O atraso de 2 minutos limita a velocidade do laço. Nunca deixar rodando sem alguém olhando. Sem blocos de envio.
- **Custo estimado:** Sem custo previsto.

#### T-AUT-09. Verificar a suspensão automática de 30 minutos das automações quando o atendente responde pelo chat: se acontece, se aparece no filtro Suspensas e se o fluxo retoma depois ou fica encerrado.

- **Fase e prioridade:** Fase 2, prioridade Alta.
- **Lacunas:** Contradição "suspensão quando o atendente responde" (09, seção 3); L23 (parcial).
- **Pré-condições:** Canal WhatsApp Oficial de teste conectado (T-WOC-01). Número Equipe A com consentimento. Janela de 24 horas aberta por mensagem enviada do Número Equipe A. Fluxo S: gatilho "Contato envia uma mensagem" contendo TESTE-S, envio de texto curto "Mensagem 1", Atraso de 10 minutos, "Mensagem 2", Atraso de 40 minutos, "Mensagem 3".
- **Passos:**
  1. Do Número Equipe A, enviar TESTE-S.
  2. Quando chegar a Mensagem 1, um atendente responde pelo chat da Clint (T0).
  3. Conferir o filtro Suspensas e o painel lateral do contato.
  4. Observar se a Mensagem 2 chega (prevista para antes de T0 + 30 min) e se a Mensagem 3 chega (depois de T0 + 30 min).
  5. Rodada de controle: repetir sem resposta do atendente.
  6. Se o app móvel estiver disponível, repetir respondendo pelo app.
- **O que a documentação diz:** Artigo 12070107 (15/01/2026): ao responder pelo chat, todas as automações do contato são suspensas automaticamente por 30 minutos; fluxos suspensos ficam interrompidos definitivamente e o contato só volta pelo gatilho; só fluxos com bloco de WhatsApp podem ser suspensos; existe o filtro Suspensas e o botão Reiniciar automações. Artigo 11672609 (28/06/2025) dizia que não havia suspensão automática.
- **O que registrar:** Horário de cada mensagem recebida no Número Equipe A; captura do filtro Suspensas e de qualquer contador; se a Mensagem 3 chegou (retomada) ou não (encerramento); diferença entre web e app; Insights dos atrasos.
- **Risco e cuidado:** Só o Número Equipe A recebe; a palavra-chave impede disparo por mensagem comum. Desligar o fluxo ao fim.
- **Custo estimado:** Baixo: até 6 mensagens dentro da janela no WhatsApp Oficial; o artigo 17234890 publica R$ 0,05 por mensagem de serviço entregue a partir de 01/10/2026 e nada para mensagem não entregue (conferir na tela, preço da Meta muda).

#### T-AUT-10. Gatilho por data com registros antigos e datas passadas: registros preenchidos antes da publicação são agendados, o que acontece com data no passado, com mudança de data e com republicação.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L14.
- **Pré-condições:** Receptor de webhook da equipe. Campo de data fictício "Data do evento (teste)" no negócio. Criados ANTES da publicação: D1 com data daqui a 2 dias, D2 com data de ontem, D3 sem data. Fluxo D: Gatilho baseado em data, 1 dia antes, janela todos os dias das 08:00 às 20:00, Enviar webhook com o id do negócio e Adicionar tag data-ok.
- **Passos:**
  1. Publicar D (T0).
  2. Criar depois de T0: D4 com data daqui a 2 dias e D5 com data de anteontem.
  3. Alterar a data de D1 para daqui a 3 dias.
  4. Editar D (por exemplo trocar o nome da tag) e republicar.
  5. Acompanhar o receptor e as tags por 4 dias.
  6. Em uma cópia, usar "no dia" e repetição anual, e ver se a tela mostra agendamentos pendentes.
- **O que a documentação diz:** Artigo 15436623 (09/06/2026): ao publicar, a Clint agenda a execução para todos os novos contatos e negócios preenchidos com a data; mudar o campo atualiza o agendamento; editar e republicar reconcilia os agendamentos sem perder pendentes; cada agendamento tem identificador único, sem disparo em duplicidade; campo vazio não agenda. Registros anteriores à publicação e datas passadas: não documentado.
- **O que registrar:** Para D1 a D5: se disparou, quando (horário do webhook) e quantas vezes; efeito da republicação; existência de tela de agendamentos; textos de aviso.
- **Risco e cuidado:** Teste de 4 dias, começar no primeiro dia da conta de teste. Só webhook e tag.
- **Custo estimado:** Sem custo previsto.

#### T-AUT-11. Desligar uma automação com contatos esperando num atraso: eles são descartados, ficam congelados ou seguem ao religar.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L09.
- **Pré-condições:** Receptor de webhook da equipe. Fluxo O: gatilho Tag adicionada (desligar), Atraso de 20 minutos, Enviar webhook (O-fim). Três contatos fictícios.
- **Passos:**
  1. Publicar O e aplicar a tag aos três contatos (T0).
  2. Em T0 + 5 min, conferir no Insights que três esperam no atraso.
  3. Desligar O pela chave da lista de automações.
  4. Rodada A: religar em T0 + 40 min e ver se os três seguem, somem ou disparam juntos.
  5. Rodada B, com outros três contatos: religar em T0 + 10 min, antes de vencer o atraso.
  6. Comparar o contador de "esperando" do Insights com o receptor.
- **O que a documentação diz:** O artigo 12844101 diz que dá para desativar com um clique, sem dizer o que acontece com quem está em atraso: não documentado. Para republicação, quem já estava no fluxo segue a versão em que entrou (artigo 13892138).
- **O que registrar:** Insights antes e depois; requisições O-fim com horário; se o religar dispara atrasos vencidos em lote.
- **Risco e cuidado:** Só webhook.
- **Custo estimado:** Sem custo previsto.

#### T-AUT-12. Encontrar o histórico de execução por contato e por fluxo: onde a tela mostra cada passo, os erros e o motivo de não execução.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L07.
- **Pré-condições:** Fluxos dos testes T-AUT-05, T-AUT-07 e T-AUT-11 já executados.
- **Passos:**
  1. Procurar na automação (aba Insights, menus, três pontos) algo como histórico, logs ou execuções.
  2. Procurar no negócio (aba Histórico) e no contato registros de entrada e saída de fluxo.
  3. Procurar no Atendimento eventos de sistema gerados por automação.
  4. Exportar o CSV de um bloco pelo Insights (artigo 15890522) e anotar as colunas.
  5. Comparar com GET /v2/deals/{id}/history (T-API-07).
- **O que a documentação diz:** O artigo 15263583 diz que todo envio de conversão fica registrado no histórico da automação, sem mostrar onde. O artigo 12601916 descreve o Insights com execuções por gatilho e números por bloco; o 15890522 permite exportar contatos por bloco; o 16110916 diz que a mudança de status do atendimento aparece no histórico do atendimento. Log por contato e por execução: não documentado.
- **O que registrar:** Caminho de cada tela encontrada; colunas do CSV; se há registro por contato com horário e versão do fluxo; se erros aparecem com mensagem.
- **Risco e cuidado:** Nenhum.
- **Custo estimado:** Sem custo previsto.

#### T-AUT-13. Versionamento: ver a lista de versões, comparar e restaurar uma versão anterior, e confirmar qual versão vale para quem está em atraso.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L08.
- **Pré-condições:** Receptor de webhook da equipe. Fluxo V: gatilho Tag adicionada (versao), Atraso de 15 minutos, Enviar webhook com campo fixo "v1".
- **Passos:**
  1. Publicar V e aplicar a tag ao contato A.
  2. Trocar o campo do webhook para "v2" e republicar.
  3. Aplicar a tag ao contato B.
  4. Ver o valor recebido para A e para B.
  5. Procurar a lista de versões e as opções de comparar e de restaurar; se restaurar existir, voltar para v1 e repetir com o contato C.
- **O que a documentação diz:** Artigo 13892138: cada publicação gera nova versão com histórico; a execução usa a versão ativa no momento em que o contato entra; condições novas não valem para quem já entrou ou está em atraso. Comparar e restaurar: não documentado.
- **O que registrar:** Captura da lista de versões; existência de comparação e de restauração; valor recebido para A, B e C.
- **Risco e cuidado:** Nenhum.
- **Custo estimado:** Sem custo previsto.

#### T-AUT-14. Confirmar se existe modo de teste ou simulação de fluxo e registrar o que a tela oferece para validar antes de publicar.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L19.
- **Pré-condições:** Rascunho com blocos de envio (WhatsApp, SMS) e de CRM, sem publicar.
- **Passos:**
  1. Procurar no rascunho e num fluxo publicado botões como Testar, Simular, Executar para um contato ou Pré-visualizar.
  2. Tentar publicar com um bloco incompleto e copiar as mensagens de validação.
  3. Duplicar o fluxo (artigo 13826669) e ver se a cópia pode ser executada sem publicar.
- **O que a documentação diz:** Artigo 13892138: nenhum modo de teste descrito; a orientação é testar com um negócio real antes de aplicar em larga escala. A duplicação gera "(Cópia)" em rascunho, que não executa (artigo 13826669).
- **O que registrar:** Lista de botões e validações existentes; texto literal das mensagens de validação.
- **Risco e cuidado:** Não publicar o rascunho com blocos de envio.
- **Custo estimado:** Sem custo previsto.

#### T-AUT-15. Tempo na etapa: o relógio reinicia quando o negócio sai e volta para a etapa.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L17.
- **Pré-condições:** Receptor de webhook da equipe. Origem Teste Etapas (E1, E2). Fluxo T: gatilho Tempo na etapa, origem Teste Etapas, etapa E1, 10 minutos, Enviar webhook.
- **Passos:**
  1. Publicar T.
  2. Criar o negócio N1 em E1 (T0).
  3. Em T0 + 6 min mover N1 para E2; em T0 + 7 min devolver para E1.
  4. Ver se o webhook de N1 chega em T0 + 10 min, em T0 + 17 min ou nunca.
  5. Controle: N2 criado em E1 e deixado parado.
- **O que a documentação diz:** Artigo 15345388: o gatilho só monitora negócios que entram na etapa depois da criação do gatilho; unidades minutos, horas ou dias. Reinício ao sair e voltar: não documentado.
- **O que registrar:** Horário das requisições de N1 e N2.
- **Risco e cuidado:** Nenhum.
- **Custo estimado:** Sem custo previsto.

#### T-AUT-16. Webhook disparado pela automação: formato, cabeçalhos, autenticação, tempo limite, novas tentativas e registro de falha.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L04; L55 (parcial).
- **Pré-condições:** Receptor de webhook da equipe que registra cabeçalhos e corpo e pode responder 200, 500 ou demorar. Fluxo W: gatilho Tag adicionada (webhook), Enviar webhook (Criar integração, POST) com campos de contato e de negócio mapeados, seguido de Adicionar tag pos-webhook.
- **Passos:**
  1. Receptor respondendo 200: aplicar a tag e capturar cabeçalhos e corpo completos.
  2. Receptor respondendo 500: aplicar a tag em outro contato e contar tentativas e intervalos durante 1 hora.
  3. Receptor demorando 30 segundos: observar se há tempo limite.
  4. Procurar na Clint qualquer registro de falha ou aviso.
  5. Ver se a tela oferece cabeçalhos personalizados ou segredo.
  6. Conferir se a tag pos-webhook foi aplicada mesmo com falha.
- **O que a documentação diz:** Artigo 11970306: Enviar webhook com Criar integração, método POST e mapeamento. Cabeçalhos, assinatura, tempo limite, novas tentativas e registro de falha: não documentado (nota 01, F.16). A assinatura HMAC da referência da API vale para os webhooks de mensageria, não para esta ação.
- **O que registrar:** Corpo e cabeçalhos literais; número de tentativas e intervalos; comportamento com demora; avisos na Clint; se o fluxo segue depois da falha.
- **Risco e cuidado:** Receptor próprio e dados fictícios; desligar o receptor ao fim.
- **Custo estimado:** Sem custo previsto.

#### T-AUT-17. Concorrência com envio: dois fluxos que enviam WhatsApp ao mesmo contato pelo mesmo número; os dois enviam ou só o último vale.

- **Fase e prioridade:** Fase 2, prioridade Alta.
- **Lacunas:** L06.
- **Pré-condições:** Canal WhatsApp Oficial de teste. Número Equipe A com janela aberta. Fluxos M1 e M2 com o mesmo gatilho (mensagem contendo TESTE-M), cada um enviando um texto curto identificado ("M1", "M2"); em M2, Atraso de 5 minutos e um segundo texto.
- **Passos:**
  1. Publicar M1 e M2.
  2. Do Número Equipe A, enviar TESTE-M.
  3. Registrar quais mensagens chegam e quando.
  4. Nenhuma resposta de atendente durante o teste (isso acionaria a suspensão do T-AUT-09).
  5. A variante com conversação por IA fica para o T-IA-05, na Fase 3.
- **O que a documentação diz:** Artigo 12044946: com conversação por IA no mesmo dispositivo, o primeiro fluxo é encerrado e estacionado e vale o último iniciado. Para envios sem IA: não documentado.
- **O que registrar:** Mensagens recebidas com horário; Insights dos dois fluxos; se algum aparece como interrompido.
- **Risco e cuidado:** Só o Número Equipe A. Desligar os fluxos ao fim.
- **Custo estimado:** Baixo: até 4 mensagens; o artigo 17234890 publica R$ 0,05 por mensagem de serviço entregue a partir de 01/10/2026 e nada para mensagem não entregue (conferir na tela, preço da Meta muda).

#### T-AUT-18. Bloco Salvar dados do nó de WhatsApp: prazo de expiração e como captura a resposta (texto livre, botão, lista).

- **Fase e prioridade:** Fase 2, prioridade Média.
- **Lacunas:** L11.
- **Pré-condições:** Canal WhatsApp Oficial de teste. Número Equipe A com janela aberta. Campo de texto fictício "Preferência (teste)". Fluxo SD: gatilho TESTE-SD, envio de pergunta com Salvar dados no campo.
- **Passos:**
  1. Abrir a configuração do Salvar dados e capturar o prazo e as opções.
  2. Responder com texto livre e ver o campo.
  3. Repetir sem responder e ver o que acontece depois do prazo.
  4. Se houver Lista de mensagem (artigo 14980054), repetir escolhendo um item.
- **O que a documentação diz:** Artigo 16107937: o Salvar dados tem prazo de expiração próprio, de valor não documentado, e não combina com "Se o contato não responder" no mesmo passo.
- **O que registrar:** Prazo exibido; valor gravado no campo; comportamento depois de expirar.
- **Risco e cuidado:** Só o Número Equipe A.
- **Custo estimado:** Baixo: até 4 mensagens; o artigo 17234890 publica R$ 0,05 por mensagem de serviço entregue a partir de 01/10/2026 e nada para mensagem não entregue (conferir na tela, preço da Meta muda).

#### T-AUT-19. Pausa por saldo da Carteira: em que saldo pausa, o que acontece com quem estava no meio do fluxo e se a volta é automática ou exige republicar.

- **Fase e prioridade:** Fase 3, prioridade Alta.
- **Lacunas:** L10.
- **Pré-condições:** Decisão da usuária sobre uma recarga pequena. Recarga automática desligada (artigo 12860999). Fluxo P: gatilho TESTE-P, Atraso de 30 minutos, envio de SMS ao Número Equipe A. Fluxo P2 só com ações de CRM e Enviar webhook. Fluxo P3 com modelo de WhatsApp de utilidade.
- **Passos:**
  1. Com saldo positivo e conhecido, disparar P e P3 para o Número Equipe A e deixar os dois no atraso.
  2. Deixar o saldo chegar a zero sem nova recarga (o próprio envio do teste pode zerar se o saldo for mínimo).
  3. Registrar avisos: pop-up, e-mail, ícone no bloco, tag na lista.
  4. Ver se o contato que estava no atraso recebe, fica parado ou sai do fluxo.
  5. Ver se P2 continua rodando.
  6. Só com nova aprovação: recarregar e ver se P e P3 voltam sozinhos ou pedem nova publicação.
- **O que a documentação diz:** Artigo 12578508: pausa ao chegar a R$ 0,00 ou menos e alerta em R$ 15,00. Artigo 12884043: fluxos com Voz, SMS, SMS Flash e IA são suspensos, com ícone no bloco, e voltam automaticamente quando o saldo fica positivo. Artigo 17234890: automações com modelos de WhatsApp precisam ser publicadas de novo depois da recarga, e mensagens agendadas sem saldo são canceladas. Destino de quem estava no meio do fluxo: não documentado.
- **O que registrar:** Saldo exato no momento da pausa; textos literais dos avisos; e-mail recebido; estado do contato no atraso; efeito em P2; se a reativação foi automática para P e para P3.
- **Risco e cuidado:** Se a conta já começar com saldo zero, a pausa pode ser observada sem pagar, mas a retomada exige recarga aprovada.
- **Custo estimado:** Recarga decidida pela usuária (o valor mínimo da Carteira não está documentado). SMS em automação debita a Carteira por envio (artigo 12770254); modelo de utilidade a R$ 0,05 por entregue (artigo 17234890).

#### T-AUT-20. Limites de fluxos por conta, de blocos por fluxo e de execuções, e como a tela informa.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L16 (parcial).
- **Pré-condições:** Tela de plano visível (T-EQP-01); contagem das automações existentes.
- **Passos:**
  1. Ver na lista de automações e na tela de plano se aparece um limite.
  2. Se o limite do plano for 10 ou menos, criar rascunhos vazios até o limite mais um, à mão, e copiar a mensagem.
  3. Apagar os rascunhos ao fim.
  4. Não testar execuções por minuto.
- **O que a documentação diz:** Site /planos (24/11/2026): BASIC com 10 automações (promessa comercial). Limites de blocos por fluxo e de execuções: não documentado.
- **O que registrar:** Limite exibido; texto de bloqueio; se rascunho conta para o limite.
- **Risco e cuidado:** Nada de carga nem criação em laço automatizado.
- **Custo estimado:** Sem custo previsto.

#### T-AUT-21. Mensagem de voz fora do Período de Envio: espera a abertura do período ou é descartada.

- **Fase e prioridade:** Fase 3, prioridade Baixa.
- **Lacunas:** L15.
- **Pré-condições:** Saldo para voz aprovado; áudio mp3 fictício de 5 segundos gravado pela equipe; Número Equipe A. Fluxo VZ com Período de Envio que exclui o horário do teste.
- **Passos:**
  1. Disparar VZ fora do período.
  2. Ver se a ligação acontece na abertura do período ou nunca.
  3. Ver o Insights do bloco.
- **O que a documentação diz:** Artigo 12771974: Período de Envio configurável, com texto de lógica invertida (nota 01, seção C, item 15). Comportamento fora do período: não documentado.
- **O que registrar:** Horário da ligação recebida; Insights.
- **Risco e cuidado:** Ligação só para número da equipe que consentiu.
- **Custo estimado:** Voz em automação: R$ 0,15 a cada 30 segundos de áudio (artigo 12745121).

### 6.2 Inteligência artificial

#### T-IA-01. Mapear a aba Configurar do agente na versão nova: campos, ferramentas, escolha de modelo, rascunho, publicação e versões.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L20.
- **Pré-condições:** Agente incluído no plano; conta na versão nova (app.useclint.com).
- **Passos:**
  1. Abrir Agentes e criar um agente sem usar a Aura.
  2. Capturar cada aba (Configurar, Testar, Sessões, Analisar e outras).
  3. Listar as ferramentas disponíveis e os campos de cada uma.
  4. Ver se há escolha de modelo e de temperatura, estados rascunho e publicado e histórico de versões.
  5. Não usar a aba Testar nesta fase.
- **O que a documentação diz:** Artigos 18669172 e 18734487: abas Configurar, Testar, Sessões e Analisar e ferramentas de preencher campos, aplicar tags, criar tarefas, registrar perda com motivo, passar para pessoa ou equipe e mover negócio. O site mostra em ilustração abas Resumo e Histórico e uma nota de saúde (promessa comercial). Campos exatos, modelos e versões na versão nova: não documentado.
- **O que registrar:** Capturas de cada aba; lista literal das ferramentas; opções de modelo; existência de versões.
- **Risco e cuidado:** Testar e Aura consomem créditos da conta segundo /planos; ficam para a Fase 3.
- **Custo estimado:** Sem custo previsto, desde que Testar e Aura não sejam usados.

#### T-IA-02. Base de conhecimento: formatos aceitos, URL ou texto colado, e se o limite de 50 arquivos é por base ou por conta.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L21.
- **Pré-condições:** Documentos fictícios curtos em PDF, DOCX, TXT e CSV e uma imagem com uma tabela de preços inventada.
- **Passos:**
  1. Abrir a base de conhecimento do agente.
  2. Subir cada formato e copiar as mensagens.
  3. Ver se aceita URL ou texto colado.
  4. Criar uma segunda base, se existir, e ver se o contador de arquivos é por base ou da conta.
- **O que a documentação diz:** Artigo 12052517 (versão anterior): no máximo 50 arquivos de 4 MB cada. Formatos, URL, texto colado e escopo do limite: não documentado.
- **O que registrar:** Formatos aceitos e recusados com a mensagem; contador exibido.
- **Risco e cuidado:** Nenhum documento real do estúdio (preços, contratos, fichas). Parar se aparecer débito na indexação.
- **Custo estimado:** Custo de indexação não documentado; parar e registrar se houver débito.

#### T-IA-03. Teto diário e mensal de gasto do agente: onde se define, se há alerta antes e o que acontece ao atingir.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L26.
- **Pré-condições:** Agente criado no T-IA-01.
- **Passos:**
  1. Procurar a configuração de teto.
  2. Capturar as opções (diário, mensal, valor mínimo, aviso antes).
  3. Não provocar o atingimento nesta fase.
- **O que a documentação diz:** Artigos 18669172, 18700333 e 18594697: teto diário e mensal; ao atingir, aviso por e-mail e o agente pausa até o período virar. Local da configuração e alerta prévio: não documentado.
- **O que registrar:** Caminho da tela; opções; textos de ajuda.
- **Risco e cuidado:** Nenhum.
- **Custo estimado:** Sem custo previsto.

#### T-IA-04. Unidade real de cobrança do agente e se a aba Testar é cobrada.

- **Fase e prioridade:** Fase 3, prioridade Média.
- **Lacunas:** L25.
- **Pré-condições:** Fase 3 aprovada; saldo da Carteira e créditos da conta anotados antes; agente com instrução fictícia curta; fluxo com Iniciar atendimento e Conversação no canal oficial de teste.
- **Passos:**
  1. Anotar saldo e créditos.
  2. Fazer uma conversa de 5 turnos na aba Testar.
  3. Anotar saldo e créditos de novo.
  4. Conversar 5 turnos pelo Número Equipe A com o agente em produção.
  5. Abrir Carteira > Histórico de uso e exportar o CSV.
- **O que a documentação diz:** Artigo 12069761: cada mensagem enviada pela IA gera cobrança, com valor por modelo (de R$ 0,05 no GPT-5 Mini a R$ 0,38 no Claude 4.5 Sonnet, artigo 13455783). Artigo 18669172: cada conversa conduzida pelo agente é uma sessão. Site /planos: créditos da conta servem para construir, ajustar e testar agentes. Cobrança da aba Testar e comportamento com saldo zerado: não documentado.
- **O que registrar:** Débitos linha a linha com tipo e valor; diferença entre Testar e produção; unidade mostrada no extrato.
- **Risco e cuidado:** Só o Número Equipe A conversa com o agente.
- **Custo estimado:** Estimativa pelos preços publicados: 10 respostas de IA entre R$ 0,05 e R$ 0,38 cada (artigo 12069761), mais as mensagens do WhatsApp Oficial.

#### T-IA-05. Como o agente decide a Transição da Conversa (descrição em texto, palavra-chave ou classificação) e quantas transições cabem.

- **Fase e prioridade:** Fase 3, prioridade Alta.
- **Lacunas:** L22; L06 (variante com IA).
- **Pré-condições:** Fase 3 aprovada. Fluxo com Iniciar atendimento, Conversação e três transições: "pediu preço", "quer falar com uma pessoa" e "Sem resposta" (5 minutos).
- **Passos:**
  1. Capturar a tela de configuração da transição.
  2. Do Número Equipe A, conduzir três conversas, cada uma levando a uma transição, com frases diretas e indiretas.
  3. Testar uma frase ambígua.
  4. Ver no Insights do bloco de IA o percentual por transição (artigo 12601916).
  5. Variante de concorrência: com a conversa em andamento, disparar um segundo fluxo com IA no mesmo número e ver qual continua.
- **O que a documentação diz:** Artigo 12044946: transição por resposta do lead, com "Sem resposta" obrigatória; com IA no mesmo dispositivo, vale o último fluxo iniciado. Critério de decisão e número máximo de transições: não documentado.
- **O que registrar:** Campos da transição; frase usada e transição escolhida; Insights; qual fluxo seguiu na variante.
- **Risco e cuidado:** Conversas só da equipe.
- **Custo estimado:** Cerca de 15 a 30 respostas de IA pelos preços do artigo 12069761, mais as mensagens do WhatsApp Oficial.

#### T-IA-06. Humano responde no meio da conversa do agente: o agente para, pausa ou continua, e existe forma de devolver a conversa para a IA.

- **Fase e prioridade:** Fase 3, prioridade Alta.
- **Lacunas:** L23.
- **Pré-condições:** Fase 3 aprovada; agente ativo em fluxo no canal oficial de teste.
- **Passos:**
  1. Iniciar conversa do Número Equipe A com o agente.
  2. Depois de duas respostas da IA, um atendente responde pelo chat.
  3. O Número Equipe A manda nova pergunta 5 minutos depois e outra 35 minutos depois.
  4. Procurar botão de devolver para a IA ou de pausar o agente.
- **O que a documentação diz:** Artigo 12070107: responder pelo chat suspende todas as automações do contato por 30 minutos (ver T-AUT-09). Comportamento específico do agente e botão de devolução: não documentado.
- **O que registrar:** Se a IA respondeu cada pergunta e quando; avisos na tela; botões disponíveis.
- **Risco e cuidado:** Rodar depois do T-AUT-09 para não repetir envios.
- **Custo estimado:** Poucas respostas de IA (artigo 12069761), mais as mensagens do WhatsApp Oficial.

#### T-IA-07. Transferência para humano: gatilhos configuráveis, mensagem de passagem ao cliente e aviso ao atendente.

- **Fase e prioridade:** Fase 3, prioridade Alta.
- **Lacunas:** L24.
- **Pré-condições:** Fase 3 aprovada; agente com a ferramenta de passar para pessoa ou equipe; dois usuários fictícios no setor Teste.
- **Passos:**
  1. Configurar a passagem e capturar as opções.
  2. Do Número Equipe A, pedir para falar com uma pessoa.
  3. Ver a mensagem recebida pelo cliente, a quem a conversa foi atribuída e se o atendente recebeu notificação (web, e-mail, app).
- **O que a documentação diz:** Artigo 18669172: ferramenta de passar para pessoa ou equipe. Artigo 18630764: distribuição na passagem por percentual ou só entre quem está online. O artigo 12052502 (versão anterior) não descreve gatilhos de transferência. Gatilhos, mensagem de passagem e aviso ao atendente: não documentado.
- **O que registrar:** Opções de configuração; texto recebido pelo cliente; atendente atribuído; notificações.
- **Risco e cuidado:** Usuários fictícios em assentos já disponíveis.
- **Custo estimado:** Poucas respostas de IA (artigo 12069761), mais as mensagens do WhatsApp Oficial.

#### T-IA-08. Memória do agente: lembra conversas anteriores do mesmo contato além das últimas 30 mensagens e dos campos do CRM.

- **Fase e prioridade:** Fase 3, prioridade Média.
- **Lacunas:** L29.
- **Pré-condições:** Fase 3 aprovada; conversa anterior do Número Equipe A, já encerrada, com um dado inventado ("meu evento é em 12/09/2027").
- **Passos:**
  1. Encerrar a conversa.
  2. Dias depois, abrir nova conversa e perguntar "qual a data que eu passei?".
  3. Repetir quando o histórico já tiver mais de 30 mensagens.
- **O que a documentação diz:** Artigo 12044946: o agente lê as últimas 30 mensagens entre o usuário e o dispositivo; campos mapeados são preenchidos pela IA. Memória além disso: não documentado.
- **O que registrar:** Resposta da IA; se o dado veio de campo do CRM ou do histórico.
- **Risco e cuidado:** Dado inventado, nunca dado pessoal real.
- **Custo estimado:** Poucas respostas de IA (artigo 12069761).

#### T-IA-09. Lead scoring: onde a nota é gravada e se ela dispara automação.

- **Fase e prioridade:** Fase 3, prioridade Média.
- **Lacunas:** L27.
- **Pré-condições:** Fase 3 aprovada; agente de qualificação com nota A a D; fluxo com gatilho Campo alterado (se a nota for campo) ou Tag adicionada (se for tag), terminando em Enviar webhook.
- **Passos:**
  1. Configurar a nota e capturar onde ela é salva.
  2. Conversar pelo Número Equipe A até a IA atribuir a nota.
  3. Ver card do negócio, campo, tag e se o fluxo disparou.
- **O que a documentação diz:** Artigo 18630764: escala de exemplo A, B, C e D. O site /agentes cita um agente de Lead scoring (promessa comercial). Local de gravação e disparo de automação: não documentado.
- **O que registrar:** Local da nota; disparo ou não do fluxo; histórico.
- **Risco e cuidado:** Nenhum.
- **Custo estimado:** Poucas respostas de IA (artigo 12069761).

#### T-IA-10. Regras do agendamento feito pelo agente: duração, antecedência mínima, intervalos, escolha de vendedor, fuso e reunião presencial.

- **Fase e prioridade:** Fase 3, prioridade Alta.
- **Lacunas:** L31.
- **Pré-condições:** Fase 3 aprovada; agenda Google de uma conta de teste da equipe conectada (nunca a agenda do estúdio); agenda do time e horário de atendimento, se liberados (artigo 17604347).
- **Passos:**
  1. Capturar as opções de agendamento do agente.
  2. Do Número Equipe A, pedir horário para daqui a 30 minutos, para amanhã e para um sábado.
  3. Pedir uma reunião presencial.
  4. Ver o evento criado, o link de Meet, o vendedor escolhido e o filtro Agendado em Sessões.
- **O que a documentação diz:** Artigo 18734487: o agente agenda com link de Meet; a reunião conta como realizada se alguém de fora da equipe entrar e como falta se ninguém entrar; filtro Agendado em Sessões. Duração, antecedência, intervalos, escolha de vendedor e reunião presencial: não documentado.
- **O que registrar:** Opções exibidas; respostas da IA; eventos criados; vendedor atribuído.
- **Risco e cuidado:** Agenda de teste, sem compromissos reais; apagar os eventos ao fim.
- **Custo estimado:** Poucas respostas de IA (artigo 12069761).

#### T-IA-11. Aura: pede confirmação antes de executar, respeita o perfil de permissão do usuário e consome créditos de quê.

- **Fase e prioridade:** Fase 3, prioridade Alta.
- **Lacunas:** L28.
- **Pré-condições:** Fase 3 aprovada; dois usuários fictícios, um administrador e um com grupo de permissão restrito (T-EQP-02).
- **Passos:**
  1. Como administrador, pedir à Aura para criar uma tag e uma automação simples; registrar se ela pede aprovação e se cria em rascunho.
  2. Como usuário restrito, pedir algo fora da permissão (por exemplo exportar contatos, que é só de administrador segundo o artigo 6863713).
  3. Anotar créditos pessoais e da conta antes e depois.
- **O que a documentação diz:** Site /clint-ia (13/11/2026): "Você aprova antes de colocar em ação" (promessa comercial). Site /planos: créditos pessoais e da conta, renovados na fatura. Artigo 18514631: o MCP respeita as permissões do usuário. Para a Aura em si: não documentado.
- **O que registrar:** Textos de confirmação; resposta ao pedido sem permissão; consumo de créditos.
- **Risco e cuidado:** Pedidos só sobre dados fictícios; nada de ação em massa.
- **Custo estimado:** Consome créditos Aura do plano; preço em reais não publicado.

#### T-IA-12. Transcrição de chamadas: preço por usuário e opções visíveis na tela de contratação, sem contratar.

- **Fase e prioridade:** Fase 1, prioridade Baixa.
- **Lacunas:** L30 (parcial).
- **Pré-condições:** Administrador.
- **Passos:**
  1. Abrir o caminho de contratação da transcrição (artigo 11524345) até a tela de preço.
  2. Capturar preço, unidade e textos, sem confirmar.
  3. Abrir a página de Transcrições (aparece como Videoconferências) e capturar as opções.
- **O que a documentação diz:** Artigo 11524345: contratação só por administrador, por quantidade de usuários, cobrança pró-rata. Artigo 11101543: só Google Meet, pela extensão do Chrome. Preço, idiomas, duração máxima e retenção: não documentado.
- **O que registrar:** Preço e unidade exibidos; opções da página.
- **Risco e cuidado:** Não confirmar a contratação. Idiomas, duração e retenção só com uso real, fora deste plano.
- **Custo estimado:** Sem custo, se nada for contratado.

### 6.3 WhatsApp Oficial e campanhas

#### T-WOC-01. Conectar um número de teste ao WhatsApp Oficial e localizar onde a tela mostra a qualidade do número, o nível de limite e os erros 131042 e 131049.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L38.
- **Pré-condições:** Número exclusivo de teste da equipe, nunca o número oficial do estúdio. Business Manager de teste ou da equipe, com permissão de administrador.
- **Passos:**
  1. Seguir a conexão padrão (Cadastro Incorporado da Meta) e capturar cada passo.
  2. Na configuração do canal, procurar qualidade, nível de limite e status.
  3. Procurar onde aparecem erros de envio (chat, relatório, notificação).
  4. Não aceitar migração nem linha de crédito sem passar pelo T-WOC-02.
- **O que a documentação diz:** Artigo 17152264 (24/09/2026) descreve a conexão. O artigo 11095990 orienta acompanhar verde, amarelo, vermelho e Tier, sem mostrar onde na Clint. O artigo 13055717 trata do erro 131049 e a nota 03 (WOC-012) do 131042. Exibição na interface: não documentado.
- **O que registrar:** Capturas do status; textos de erro; tempo de validação.
- **Risco e cuidado:** Conectar um número que já está em outro provedor pode movê-lo de lá (nota 03, WOC-006). Só número de teste.
- **Custo estimado:** Sem custo previsto na conexão; a Meta pode pedir forma de pagamento (nota 03, WOC-012).

#### T-WOC-02. Ler a taxa da Clint sobre o preço da Meta, a tabela da linha de crédito e o prazo da migração obrigatória.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L36.
- **Pré-condições:** Canal oficial do T-WOC-01.
- **Passos:**
  1. Abrir as telas de linha de crédito e de migração (artigo 13942104) e capturar valores e textos.
  2. Parar antes de qualquer botão de aceite.
- **O que a documentação diz:** Artigo 13942104: cobrança por mensagem entregue na Carteira, via linha de crédito da Clint. O artigo 13122286 (12/2025) dizia que a Clint ainda não cobrava. O artigo 17234890 publica Marketing R$ 0,54, Utilidade R$ 0,05 e Serviço R$ 0,05. Taxa da Clint e prazo da migração: não documentado.
- **O que registrar:** Tabela exibida; prazo; textos dos botões.
- **Risco e cuidado:** Não aceitar migração nem cobrança sem decisão explícita da usuária.
- **Custo estimado:** Sem custo, só leitura de tela.

#### T-WOC-03. Criar um modelo de mensagem dentro da Clint, mapear as variáveis para campos e acompanhar a aprovação.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** Contradição "onde se criam modelos de mensagem" (09, seção 3); L37.
- **Pré-condições:** Canal oficial do T-WOC-01. Campos fictícios "Data do evento (teste)" e "Nome do pacote (teste)".
- **Passos:**
  1. Modelos de mensagem > Criar modelo > Canal WhatsApp > Nome teste_lembrete_prova > Idioma > Categoria Utilidade > Mensagem com {{1}} e {{2}} e exemplos > Rodapé > Enviar para análise.
  2. Abrir o status Variáveis pendentes > + Mapear variável e listar todos os campos oferecidos (contato, negócio, organização, usuário, personalizados, valor fixo).
  3. Acompanhar o status até aprovado ou reprovado, anotando os horários.
  4. Editar o modelo aprovado e ver se volta para Em análise.
  5. Criar um segundo modelo só para excluir: lixeira, digitar APAGAR, copiar o aviso de fluxos impactados.
- **O que a documentação diz:** Artigo 15503467 (01/07/2026): criação, edição e exclusão dentro da Clint; nome convertido para minúsculas e sublinhados; variáveis {{1}}, {{2}} com exemplo; status Variáveis pendentes até mapear; edição volta para Em análise; exclusão pede APAGAR e a Meta bloqueia o nome por cerca de 30 dias. O artigo 9462866 (2025) mandava criar o modelo na Meta. A referência da API mostra variáveis com fonte field ou fixed (put_v2-message-templates-id-variables). Lista de campos mapeáveis: não documentado.
- **O que registrar:** Capturas de cada passo; lista literal dos campos mapeáveis; horários de envio e de aprovação; motivo de reprovação, se houver.
- **Risco e cuidado:** Texto neutro, sem dado real. Criar modelo não envia mensagem.
- **Custo estimado:** Sem custo previsto.

#### T-WOC-04. Cancelar, pausar e editar pela tela uma campanha de WhatsApp agendada, sem deixar que ela seja enviada.

- **Fase e prioridade:** Fase 2, prioridade Média.
- **Lacunas:** L32.
- **Pré-condições:** Canal oficial; modelo aprovado no T-WOC-03; lista com 1 a 3 contatos fictícios cujos telefones são números da equipe.
- **Passos:**
  1. Campanhas > WhatsApp > Enviar Whatsapp > Mensagem única > modelo > agendar para daqui a 7 dias > selecionar a lista > revisar.
  2. Antes de confirmar, capturar o resumo (quantidade, custo estimado se aparecer).
  3. Confirmar o agendamento.
  4. Procurar as ações de editar, pausar e cancelar; cancelar e ver o novo status.
  5. Conferir pela API (GET /v2/campaigns/scheduled), se liberada.
  6. No dia seguinte, confirmar com a equipe que nada chegou.
- **O que a documentação diz:** O artigo 11158267 lista os status Agendado, Cancelado, Completo, Em progresso e Erro de processamento, sem descrever a ação de cancelar. A referência da API (delete_v2-campaigns-scheduled-id) diz que cancelar pela API é definitivo e que, na tela Campanhas, cancelar devolve a campanha para Rascunho. Pausar e editar pela tela: não documentado.
- **O que registrar:** Ações disponíveis; status depois de cada ação; se voltou para Rascunho; textos dos avisos.
- **Risco e cuidado:** Agendar longe e cancelar no mesmo dia. A campanha pode ser recusada por falta de saldo (artigo 12884043), registrar a mensagem.
- **Custo estimado:** Sem custo se cancelada antes do envio.

#### T-WOC-05. Enviar uma campanha só para 1 a 3 números da equipe e registrar velocidade, relatório e limite de contatos exibido.

- **Fase e prioridade:** Fase 3, prioridade Média.
- **Lacunas:** L34.
- **Pré-condições:** Fase 3 aprovada; modelo de Utilidade aprovado; lista conferida com até 3 números da equipe.
- **Passos:**
  1. Criar a campanha com envio imediato.
  2. Registrar o horário de envio e o de chegada em cada número.
  3. Abrir o relatório (artigo 11158267) e capturar métricas e exportação.
  4. Procurar, na criação, qualquer limite de contatos por campanha.
- **O que a documentação diz:** Artigo 11155266: fluxo de criação; o volume depende das limitações do dispositivo; limite de contatos por campanha não documentado. Artigo 11158267: relatórios.
- **O que registrar:** Horários; relatório; textos de limite.
- **Risco e cuidado:** Conferir a lista duas vezes antes de enviar; nenhum contato fora da equipe.
- **Custo estimado:** Até 3 mensagens de Utilidade a R$ 0,05 cada pelo artigo 17234890 (Marketing seria R$ 0,54).

#### T-WOC-06. Pedido de saída: a Clint reconhece "SAIR" ou "PARAR" e bloqueia envios futuros.

- **Fase e prioridade:** Fase 3, prioridade Alta.
- **Lacunas:** L35.
- **Pré-condições:** Fase 3 aprovada; Número Equipe B recebeu uma mensagem de modelo (campanha do T-WOC-05 ou fluxo).
- **Passos:**
  1. Do Número Equipe B, responder "PARAR".
  2. Ver se o contato ganha tag, vai para a lista de bloqueio ou muda algum campo.
  3. Tentar novo envio de modelo ao mesmo contato por fluxo.
  4. Repetir com "SAIR" e com o botão de parar mensagens de marketing da Meta, se aparecer.
- **O que a documentação diz:** Não documentado. Existe lista de bloqueio, que impede disparos de automação, com entrada pelo caminho de número inválido e saída manual (artigo 16107937).
- **O que registrar:** Tags, campos e lista de bloqueio; se o novo envio foi bloqueado e com qual motivo.
- **Risco e cuidado:** Só números da equipe.
- **Custo estimado:** 2 a 4 mensagens de modelo (artigo 17234890).

#### T-WOC-07. Limite diário da Meta: o que a tela mostra antes do disparo e se avisa quando a lista passa do limite.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L33 (parcial).
- **Pré-condições:** Canal oficial; campanha em rascunho com a lista de teste.
- **Passos:**
  1. No rascunho, ver se a tela mostra o limite atual do número.
  2. Registrar textos de ajuda.
  3. Não montar lista maior que o limite nem disparar.
  4. Mandar ao suporte, por escrito, a pergunta sobre o comportamento acima do limite (seção 8).
- **O que a documentação diz:** Artigo 14050475: limites de 250 a ilimitado, avaliados a cada 6 horas. O que a Clint faz com contatos acima do limite: não documentado.
- **O que registrar:** Textos e números exibidos; resposta escrita do suporte, se vier.
- **Risco e cuidado:** Testar acima do limite exigiria lista grande e real, o que as regras proíbem.
- **Custo estimado:** Sem custo.

### 6.4 Central de atendimento

#### T-ATD-01. Conectar na mesma conta um canal WhatsApp por QR Code e um WhatsApp Oficial e comparar o que cada um permite.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** Contradição "canal QR Code" (09, seção 3); L38 (parcial).
- **Pré-condições:** Dois números de teste da equipe: um chip para QR Code, sem conversas de clientes, e o número do T-WOC-01. Setor fictício "Teste".
- **Passos:**
  1. Atendimento > configurações > Canais > WhatsApp > novo dispositivo; DESMARCAR a sincronização de mensagens antigas; ler o QR Code.
  2. Para cada canal, verificar se aparece em gatilhos e ações de automação (T-AUT-01), em Campanhas, em modelos de mensagem, em agendamento de mensagem, em grupos e em agentes de IA.
  3. Montar uma tabela canal x recurso.
  4. Copiar os avisos de risco exibidos.
- **O que a documentação diz:** O artigo 12062792 diz que os dois canais rodam pela API oficial. Os artigos 8156772 e 8712577 documentam a conexão por QR Code, e o 12945864 a classifica como "API não-oficial". O artigo 8156772 avisa que excluir o dispositivo apaga as conversas dele.
- **O que registrar:** Tabela canal x recurso; capturas; avisos.
- **Risco e cuidado:** Chip de teste; nunca sincronizar aparelho com conversas reais; não excluir o dispositivo antes de guardar as evidências; conexão não oficial tem risco de bloqueio do número (nota 04, ATD-009 e ATD-010).
- **Custo estimado:** Sem custo previsto.

#### T-ATD-02. Distribuição de conversas: rodízio, por carga, por setor, fila, limite por atendente, SLA e encerramento por inatividade.

- **Fase e prioridade:** Fase 2, prioridade Alta.
- **Lacunas:** L39.
- **Pré-condições:** Dois ou três usuários fictícios no setor Teste, com status Online e Ausente (artigo 18336465); canal QR Code de teste; Números Equipe A, B e C.
- **Passos:**
  1. Procurar nas configurações do Atendimento opções de distribuição, fila, limite, SLA e encerramento automático.
  2. Os três números da equipe mandam mensagem em sequência; anotar a quem cada conversa foi atribuída.
  3. Deixar um atendente Ausente e repetir.
  4. Deixar uma conversa sem resposta por 24 horas e ver se encerra sozinha.
- **O que a documentação diz:** Artigo 18336465: status Online, Ausente e Offline e opção de automação "Distribuir apenas para atendentes disponíveis", em liberação gradual. Artigo 11155266: "Manter atendente de acordo com a distribuição de dono do negócio" em campanhas. Artigo 9015029: criação automática de negócio pela primeira mensagem. Rodízio próprio do atendimento, fila, limite, SLA e encerramento por inatividade: não documentado.
- **O que registrar:** Opções existentes; atribuição de cada conversa; efeito do Ausente; encerramento.
- **Risco e cuidado:** Mensagens só entre números da equipe; usar o canal QR Code para não gerar custo.
- **Custo estimado:** Sem custo no QR Code; no Oficial, o artigo 17234890 publica R$ 0,05 por mensagem de serviço entregue a partir de 01/10/2026 e nada para mensagem não entregue (conferir na tela, preço da Meta muda).

#### T-ATD-03. Respostas rápidas: aceitam variáveis e quais.

- **Fase e prioridade:** Fase 2, prioridade Média.
- **Lacunas:** L40.
- **Pré-condições:** Conversa aberta com o Número Equipe A no canal QR Code.
- **Passos:**
  1. Criar uma resposta rápida e procurar o ícone {} de variáveis.
  2. Testar escrever uma variável à mão, como {{nome}}.
  3. Inserir no compositor e ver se resolve antes de enviar.
  4. Enviar só para o Número Equipe A.
- **O que a documentação diz:** Artigo 8307097: texto, atalho, canal, compartilhamento e áudio de até 16 MB; variáveis não citadas.
- **O que registrar:** Existência de variáveis; lista; texto final recebido.
- **Risco e cuidado:** Só número da equipe.
- **Custo estimado:** Sem custo no QR Code.

#### T-ATD-04. Estados de entrega na tela e opção de reenvio.

- **Fase e prioridade:** Fase 2, prioridade Média.
- **Lacunas:** L41.
- **Pré-condições:** Conversas com o Número Equipe A no canal oficial e no QR Code.
- **Passos:**
  1. Com o celular do Número Equipe A desligado, enviar uma mensagem e capturar o ícone.
  2. Ligar o celular e capturar entregue e lido.
  3. No canal oficial, com a janela de 24 horas fechada, tentar texto livre e copiar o erro.
  4. Procurar opção de reenviar.
  5. Comparar com GET /v2/messages/{id} (T-API-08).
- **O que a documentação diz:** Referência da API: status QUEUED, SENT, DELIVERED e READ; fora da janela, 400 WINDOW_CLOSED (post_v2-messages-text). Artigo 14820334: aviso de não entrega (shadowban). Ícones na tela e reenvio: não documentado.
- **O que registrar:** Ícone por estado; mensagens de erro; existência de reenviar.
- **Risco e cuidado:** Nunca enviar para número desconhecido para provocar erro.
- **Custo estimado:** Baixo no Oficial (o artigo 17234890 publica R$ 0,05 por mensagem de serviço entregue a partir de 01/10/2026 e nada para mensagem não entregue (conferir na tela, preço da Meta muda)); sem custo no QR Code.

#### T-ATD-05. Menção a colegas em notas internas: notifica na tela.

- **Fase e prioridade:** Fase 2, prioridade Média.
- **Lacunas:** L42.
- **Pré-condições:** Conversa com o Número Equipe A; dois usuários fictícios logados em computadores diferentes.
- **Passos:**
  1. Na nota interna, digitar @ e ver se aparece a lista de usuários.
  2. Salvar uma nota mencionando o segundo usuário.
  3. Ver se ele recebe notificação (sino, e-mail, app).
  4. Conferir no Número Equipe A que a nota não chegou ao contato.
- **O que a documentação diz:** Artigo 9072450: nota visível a quem tem acesso à conversa, sem edição, invisível ao cliente; menção não documentada. Referência da API (post_v2-messages-note): menções feitas pela API não geram notificação.
- **O que registrar:** Lista de @; notificação recebida e onde.
- **Risco e cuidado:** Nenhum.
- **Custo estimado:** Sem custo.

#### T-ATD-06. Gravação de ligação VOIP: aviso de consentimento, onde fica, quem acessa e por quanto tempo.

- **Fase e prioridade:** Fase 3, prioridade Média.
- **Lacunas:** L43.
- **Pré-condições:** Fase 3 aprovada; saldo VOIP aprovado; pessoa do Número Equipe A avisada de que será gravada.
- **Passos:**
  1. Ligar pelo discador para o Número Equipe A, por uns 40 segundos.
  2. Perguntar a quem atendeu se ouviu aviso de gravação.
  3. Abrir a gravação no histórico do lead (artigo 4895400) e ver permissões e qualquer prazo de retenção.
- **O que a documentação diz:** Artigo 4895400 (2024): gravação ouvida pelo histórico do lead, com download. Artigo 4886652: ligações de até 3 segundos não descontam créditos. Retenção e consentimento: não documentado.
- **O que registrar:** Aviso ouvido; local e permissões; prazo exibido.
- **Risco e cuidado:** Ligação só para pessoa da equipe que consentiu.
- **Custo estimado:** Tarifa VOIP publicada em artigo antigo, com planos Starter, Growth e Elite; conferir na tela antes.

#### T-ATD-07. Paridade do app com a web: notas, agendamento, espera, fixar, grupos e suspensão.

- **Fase e prioridade:** Fase 2, prioridade Média.
- **Lacunas:** L44.
- **Pré-condições:** App instalado no celular de uma pessoa da equipe, com login de usuário fictício.
- **Passos:**
  1. No app, abrir a conversa do Número Equipe A e tentar: nota interna, agendar mensagem, colocar em espera, fixar, ver grupos, suspender automações.
  2. Capturar cada tela.
- **O que a documentação diz:** Artigo 15649366: atendimentos pelo app. A nota 04 registra que as ações dos três pontinhos não estão listadas. Paridade: não documentado.
- **O que registrar:** Tabela ação x web x app.
- **Risco e cuidado:** Cancelar qualquer agendamento antes do horário.
- **Custo estimado:** Sem custo se nada for enviado.

### 6.5 CRM e indicadores

#### T-CRM-01. Tentar criar pela tela um segundo negócio aberto para o mesmo contato na mesma origem e comparar com a regra da API.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L50.
- **Pré-condições:** Origem Teste Noivas; contato Aurora Teste com negócio aberto ali.
- **Passos:**
  1. Pelo botão de novo negócio, criar outro negócio para a Aurora em Teste Noivas.
  2. Repetir pelo painel do CRM no Atendimento e por importação de CSV com o mesmo e-mail.
  3. Repetir com o primeiro negócio Perdido e depois excluído.
- **O que a documentação diz:** Referência da API (post_v1-deals-id): mover negócio para uma origem onde já existe outro com a mesma identidade de contato falha com 409 deal_already_in_origin, e negócio removido continua ocupando a vaga. O artigo 11334931 explica por que um contato pode ter mais de um negócio em andamento. Regra da tela: não documentado.
- **O que registrar:** Se a tela permitiu, avisou ou bloqueou; mensagem literal; contagem de negócios; comportamento depois da exclusão.
- **Risco e cuidado:** Nenhum.
- **Custo estimado:** Sem custo.

#### T-CRM-02. Mescla de contatos: para onde vão negócios, conversas, tags e anexos, se dá para desfazer e qual é o critério de duplicidade.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L49.
- **Pré-condições:** Par duplicado de propósito: Carla Teste (carla.teste@exemplo.com, telefone do Número Equipe C, tag t1, negócio em Teste Noivas, anexo TXT fictício) e Carla T. (mesmo telefone em outro formato, e-mail diferente, tag t2, negócio em Teste Pós-venda, uma nota). Segundo par com o mesmo e-mail e telefones diferentes da equipe.
- **Passos:**
  1. Ver se a lista de contatos acusa duplicados e por qual campo.
  2. Mesclar com a priorização "Atualizados por último".
  3. Conferir no contato resultante: negócios, tags, anexos, notas, histórico e conversa.
  4. Procurar opção de desfazer.
  5. Repetir com o segundo par.
- **O que a documentação diz:** Artigo 6634184: a lista mostra a quantidade de duplicados; mescla um a um ou em lote com quatro ordens de priorização; exemplos de duplicidade por e-mail e por telefone em comum. Destino de negócios, conversas, tags e anexos e reversibilidade: não documentado. Referência da API: telefone validado no WhatsApp fica congelado (post_v1-contacts-id).
- **O que registrar:** Critério detectado; itens preservados ou perdidos; existência de desfazer; texto do modal.
- **Risco e cuidado:** Sem conversa real. Se houver conversa do Número Equipe C, registrar o que acontece com ela.
- **Custo estimado:** Sem custo.

#### T-CRM-03. Importação CSV: limites, formatos de data e telefone e comportamento com contato existente nos níveis Conservador, Padrão e Agressivo.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L51; L56 (parcial).
- **Pré-condições:** CSV fictício com 20 linhas: contatos novos, um contato já existente com campo diferente, telefones da equipe em formatos variados (+55 DDD 9..., DDD 9..., sem o nono dígito, sem DDI), datas em DD/MM/AAAA e AAAA-MM-DD, DDI vazio.
- **Passos:**
  1. Contatos > Importar Contatos; capturar limite de linhas ou de tamanho, se aparecer.
  2. Importar no nível Conservador e capturar o passo Decisões.
  3. Repetir com Padrão e Agressivo em cópias do arquivo.
  4. Conferir telefones gravados, datas e o contato existente.
  5. Exportar e comparar.
- **O que a documentação diz:** Artigo 18683557: passo Decisões com os níveis Conservador, Padrão e Agressivo e opção de disparar automações de etapa. Artigo 15345418: DDI vazio assume 55, DDI sem "+". Artigo 8456934: contato sem Nome, Telefone nem Email não é importado. Artigo 5077074: valores não nulos prevalecem. Limites de linhas e tamanho e formatos de data aceitos: não documentado.
- **O que registrar:** Limites exibidos; decisões propostas por nível; telefones e datas como ficaram; erros.
- **Risco e cuidado:** Arquivo só com dados fictícios e números da equipe; deixar desmarcada a opção de disparar automações.
- **Custo estimado:** Sem custo.

#### T-CRM-04. Algoritmo da distribuição automática de dono: ordem, desempate, usuário ausente ou desativado e horário.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L48.
- **Pré-condições:** Três usuários fictícios em assentos já disponíveis; origem Teste Distribuição com distribuição 50/30/20 (artigo 8113895); URL de entrada de webhook da origem (T-INT-01).
- **Passos:**
  1. Configurar e capturar a distribuição.
  2. Criar 10 negócios por webhook de entrada, um a um, anotando o dono de cada.
  3. Desativar o assento de um usuário (T-EQP-04) e criar mais 5.
  4. Colocar um usuário Ausente e criar mais 5.
  5. Ver o contador e o botão Resetar distribuição, sem resetar.
- **O que a documentação diz:** Artigo 8113895: percentuais somam 100%; contador por usuário; reset irreversível; o contador ignora negócios manuais e importados. Ordem, desempate, ausência e horário: não documentado.
- **O que registrar:** Dono de cada negócio, na ordem; contador; efeito do assento desativado e do Ausente.
- **Risco e cuidado:** Negócios criados à mão não entram no contador, por isso o webhook.
- **Custo estimado:** Sem custo.

#### T-CRM-05. Descobrir se a tag pertence ao contato ou ao negócio: adicionar por um, ver no outro, remover.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** Contradição "tag pertence a quem" (09, seção 3).
- **Pré-condições:** Contato Diana Teste com dois negócios em origens diferentes (Teste Noivas e Teste Cursos); tags fictícias tag-pelo-negocio e tag-pelo-contato.
- **Passos:**
  1. No card do negócio de Teste Noivas, adicionar tag-pelo-negocio.
  2. Abrir o contato e o negócio de Teste Cursos e ver se a tag aparece.
  3. Pela página do contato, adicionar tag-pelo-contato e ver nos dois negócios.
  4. Remover tag-pelo-negocio pelo negócio de Teste Cursos, se ela aparecer ali, e ver no outro.
  5. Filtrar a pipeline de cada origem por tag.
  6. Fazer ação em massa de tag em negócios (artigo 5705212) e ver no contato.
  7. Conferir por GET /v1/contacts?tag_names= e GET /v1/deals?tag_names= (T-API-07).
- **O que a documentação diz:** Artigo 6879867: a tag é adicionada a um contato, inclusive pelo card do negócio, e excluir a tag remove de todos os contatos. Artigo 5705212: atribuir e remover tags em lote aos negócios. Artigo 14047895: condição sobre o contato que possui a tag; artigo 11146305: negócio que contém a tag. A referência da API tem tags em contatos (post_v1-contacts-id-tags) e filtro por tag em negócios (get_v1-deals).
- **O que registrar:** Onde a tag aparece depois de cada passo; resultado dos filtros; respostas da API.
- **Risco e cuidado:** Nenhum.
- **Custo estimado:** Sem custo.

#### T-CRM-06. Dias parado na etapa: zera com atividade ou só com mudança de etapa, e o alerta de tempo usa a mesma base.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L52.
- **Pré-condições:** Origem Teste Etapas com alerta de tempo (Atenção 1 dia, Crítico 2 dias, artigo 15181526); três negócios fictícios.
- **Passos:**
  1. Criar os três no mesmo dia.
  2. No dia seguinte: no negócio 1 concluir uma atividade; no 2 editar um campo; no 3 nada.
  3. Capturar dias parado, cor do alerta e o filtro de dias parado nos dias 1, 2 e 3.
- **O que a documentação diz:** Artigo 5764258: filtro por dias parado na etapa e "última atualização" que considera campos, etapa e atividades. Artigo 15181526: alerta em minutos, horas ou dias. Base do contador: não documentado.
- **O que registrar:** Contador e alerta por negócio em cada dia.
- **Risco e cuidado:** Teste de 3 dias; começar cedo.
- **Custo estimado:** Sem custo.

#### T-CRM-07. Lista completa de tipos de campo personalizado e onde cada tipo pode ser usado (gatilho, condição, variável, filtro).

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L53; L12 (parcial).
- **Pré-condições:** Acesso a Gerenciamento de campos.
- **Passos:**
  1. Criar um campo de cada tipo disponível, com "(teste)" no nome.
  2. Ver quais aparecem no gatilho de campo, na condição, no gatilho por data, nas variáveis e nos filtros.
  3. Apagar os campos ao fim.
- **O que a documentação diz:** Artigo 4895454: Texto, Número, Monetário, Texto Rico, Telefone, Data e Data e Hora, nas abas Contato, Organização e Negócio. Lista atual completa: não documentado.
- **O que registrar:** Tipos existentes; disponibilidade de cada tipo por recurso.
- **Risco e cuidado:** Campo obrigatório não pode ser excluído (artigo 14659449); não marcar como obrigatório.
- **Custo estimado:** Sem custo.

#### T-CRM-08. Fórmulas de taxa de conversão, ciclo médio, tempo de resposta, ticket médio e projeção, com base controlada.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L46.
- **Pré-condições:** Origem Teste Indicadores com 10 negócios fictícios: 4 ganhos com valores conhecidos (1.000, 2.000, 3.000, 4.000), 3 perdidos e 3 abertos; meta do mês preenchida.
- **Passos:**
  1. Calcular à mão os valores esperados de cada indicador.
  2. Criar um chart para cada indicador (artigo 17152245) e anotar o valor da Clint.
  3. Comparar projeção normal e projeção em dias úteis (artigo 13762374).
  4. Mudar a data de análise e repetir.
- **O que a documentação diz:** Artigo 13762374: projeção normal em tempo corrido, incluindo sábados e domingos; projeção em dias úteis ignora sábados e domingos; meta zero enquanto não preenchida. Fórmulas de conversão, ciclo, tempo de resposta e ticket e tratamento de feriados: não documentado (o site /indicadores também não publica fórmulas).
- **O que registrar:** Valor da Clint x valor calculado; texto de ajuda de cada indicador; data de referência usada.
- **Risco e cuidado:** Se a data de criação não puder ser editada, espalhar ganhos e perdas em dias diferentes e registrar a limitação.
- **Custo estimado:** Sem custo.

#### T-CRM-09. Conteúdo dos painéis modelo e dos modelos prontos da Central de Modelos.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L47.
- **Pré-condições:** Acesso a Indicadores e à Central de Modelos.
- **Passos:**
  1. Novo Dashboard > Usar modelo; capturar a lista e os charts de "Visão Geral", "Atendimento de WhatsApp", "Indicadores para High Ticket" e dos demais.
  2. Central de Modelos > aba Todos; capturar nome, categoria, etapas e atividades de cada modelo pronto.
- **O que a documentação diz:** Artigo 8380801: modelos de dashboard citados por nome. Artigo 10362123: Central de Modelos com abas Todos, Compartilhados, Importados e Criados por mim. Conteúdo: não documentado.
- **O que registrar:** Charts por painel; etapas e atividades por modelo.
- **Risco e cuidado:** Aplicar modelo só em origem de teste.
- **Custo estimado:** Sem custo.

### 6.6 Integrações

#### T-INT-01. URL de entrada dos webhooks genéricos: tem token, pode ser regenerada, aceita assinatura.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L54.
- **Pré-condições:** Origem Teste Integração; cliente HTTP da equipe.
- **Passos:**
  1. Origem > Integrações > + Nova Integração > receber webhook; capturar a URL com a parte variável mascarada.
  2. Procurar opções de regenerar, segredo ou cabeçalho de autenticação.
  3. Enviar um POST com JSON fictício (nome, e-mail exemplo.com, telefone da equipe).
  4. Abrir o Histórico de webhooks (artigo 13452350).
- **O que a documentação diz:** Artigo 13918694: criação da integração. Artigo 8265286: a entrada aceita plataformas que enviam POST. Artigo 13452350: histórico por até 3 meses com Sucesso, Erro e Pendente. Token, regeneração e assinatura: não documentado (só a Eduzz V2 cita assinatura).
- **O que registrar:** Formato da URL, sem publicar o valor; opções; resposta HTTP; registro no histórico.
- **Risco e cuidado:** Observar só a própria URL; não tentar URLs de outras contas nem adivinhar tokens. Não publicar a URL no relatório.
- **Custo estimado:** Sem custo.

#### T-INT-02. Webhook de saída de CRM: corpo completo, cabeçalhos, assinatura, tentativas antes das 3 falhas que desativam e histórico de envios.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L55.
- **Pré-condições:** Receptor de webhook da equipe; integração de saída na origem com gatilho "Negócio mudou de etapa".
- **Passos:**
  1. Receptor respondendo 200: mover um negócio fictício e capturar corpo e cabeçalhos.
  2. Receptor respondendo 500: mover três vezes, contar tentativas por movimento e ver quando a integração é desativada e se há aviso.
  3. Reativar e registrar como.
  4. Procurar histórico de envios.
- **O que a documentação diz:** Artigos 6495685, 7884105 e 7967281: desativação depois de 3 falhas consecutivas; GET ou POST; Content-Type application/json. Campos observados como contact_name, deal_stage e deal_status (artigo 8129107). Assinatura, tentativas e histórico de envios: não documentado.
- **O que registrar:** Corpo e cabeçalhos literais; tentativas e intervalos; aviso de desativação; caminho para reativar.
- **Risco e cuidado:** Receptor próprio.
- **Custo estimado:** Sem custo.

#### T-INT-03. Integração Clint para Clint: webhook de uma origem para outra e o que acontece com o status do negócio.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** Contradição "status em integração entre origens" (09, seção 3); L57 (parcial).
- **Pré-condições:** Origens Teste Vendas e Teste Pós-venda; contato fictício.
- **Passos:**
  1. Na origem de destino, criar o recebimento com Criar ou atualizar negócio, com etapa e status definidos na configuração.
  2. Na origem de saída, criar o envio com gatilho "Negócio mudou de status" = Ganho para a URL do destino (artigo 7884105).
  3. Marcar o negócio como Ganho.
  4. Ver o status do negócio que chegou no destino.
  5. Variante: mapear o campo de status enviado para o status do destino e repetir.
  6. Variante: recebimento sem status na configuração.
- **O que a documentação diz:** Artigo 6495685: em integrações entre origens, o status chega sempre como Aberto. Artigo 7884105: mostra mudança para Ganho por webhook Clint para Clint e diz que valores enviados pela integração prevalecem sobre a configuração.
- **O que registrar:** Status final em cada variante; histórico ("Novo negócio criado via Webhook"); corpo enviado, se capturado.
- **Risco e cuidado:** Nenhum.
- **Custo estimado:** Sem custo.

#### T-INT-04. Deduplicação de contato entre origens e normalização de telefone (DDI, nono dígito).

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L56.
- **Pré-condições:** URLs de entrada de duas origens; Número Equipe B escrito em quatro formatos.
- **Passos:**
  1. Enviar para a origem 1 com +55, DDD e nono dígito.
  2. Enviar para a origem 2 com DDD sem o nono dígito.
  3. Enviar com 55 sem "+" e com só DDD e número.
  4. Enviar com o mesmo e-mail e outro número da equipe.
  5. Contar contatos e negócios resultantes.
- **O que a documentação diz:** Artigo 6495685: chave por e-mail e/ou telefone dentro da origem. Referência da API (post_v1-deals-id): identidade de contato pelo hash de e-mail ou telefone, número com menos de 11 dígitos recusado e número nacional lido como brasileiro. Normalização na entrada por webhook e deduplicação entre origens: não documentado.
- **O que registrar:** Contatos criados; telefone gravado em cada um; mensagens de erro.
- **Risco e cuidado:** Só números da equipe.
- **Custo estimado:** Sem custo.

#### T-INT-05. Webhook de entrada com etapa inexistente, status inválido ou dono que não é usuário.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L57.
- **Pré-condições:** URL de entrada de Teste Integração.
- **Passos:**
  1. Enviar etapa "Etapa Fantasma".
  2. Enviar status "Talvez".
  3. Enviar dono com e-mail ficticio@exemplo.com, que não é usuário.
  4. Ver resposta HTTP, Histórico de webhooks e onde o negócio caiu.
- **O que a documentação diz:** Artigo 8680064: etapa por nome ou posição, status por nome, dono por e-mail ou identificador do usuário. Artigo 10383780: etapa excluída com integração ativa leva os negócios para Base. Valores inválidos: não documentado.
- **O que registrar:** Resposta HTTP; status no histórico; etapa, status e dono do negócio.
- **Risco e cuidado:** Nenhum.
- **Custo estimado:** Sem custo.

#### T-INT-06. Reprocessar um webhook que já deu certo gera duplicidade.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L58.
- **Pré-condições:** Um webhook com Sucesso no histórico (T-INT-01).
- **Passos:**
  1. No Histórico de webhooks, procurar opção de reprocessar.
  2. Reprocessar o que deu certo.
  3. Reenviar o mesmo POST pelo cliente HTTP.
  4. Contar negócios.
- **O que a documentação diz:** Artigo 13452350: histórico por até 3 meses com status. Reprocessamento de sucesso: não documentado.
- **O que registrar:** Existência do botão; negócios resultantes; histórico.
- **Risco e cuidado:** Nenhum.
- **Custo estimado:** Sem custo.

#### T-INT-07. Lista atual de integrações nativas na tela e situação de ERPs e lojas.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L59.
- **Pré-condições:** Acesso a Integrações.
- **Passos:**
  1. Capturar a lista completa de integrações nativas.
  2. Procurar Shopify, Nuvemshop, Tray, VTEX, Loja Integrada, Bling, TOTVS, SAP Business One, Senior, Sankhya, Omie e Conta Azul.
  3. Abrir cada uma que existir até a tela de conexão, sem conectar.
- **O que a documentação diz:** Artigos 8265286 e 13918694: lista só em imagem. O site /integracoes lista ERPs e diz "Conte o que você usa na conversa com o especialista" (promessa comercial). O artigo 18938513 cita lojas sem artigo de integração.
- **O que registrar:** Lista literal; o que leva a formulário comercial e o que conecta direto.
- **Risco e cuidado:** Não conectar contas reais.
- **Custo estimado:** Sem custo.

### 6.7 Equipe, conta e planos

#### T-EQP-01. Tela de plano: nomes, preços, limites e o que está incluído, para resolver as contradições de planos.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L66.
- **Pré-condições:** Usuário principal ou administrador.
- **Passos:**
  1. Abrir a tela de plano (o artigo 8505119 cita app.clint.digital/plan; na versão nova o caminho pode ser outro).
  2. Capturar plano atual, preços e limites (usuários, agentes, contatos, automações, WhatsApp Oficial) e o que está incluído (API, automações, agentes).
  3. Abrir Alterar plano só até a comparação, sem confirmar.
  4. Capturar o extrato (artigo 8698484).
- **O que a documentação diz:** Site /planos (24/11/2026): BASIC, PRO e MAX com os limites citados (promessa comercial); preços em reais não aparecem na versão Markdown. Artigo 11200658: API só no Elite. Artigo 12044652: automações como adicional de R$ 299,00 por mês.
- **O que registrar:** Capturas com data; nomes de planos; preços; limites.
- **Risco e cuidado:** Não clicar em Atualizar plano nem em Continuar contratação.
- **Custo estimado:** Sem custo.

#### T-EQP-02. Permissões: chaves de cada bloco, grupos padrão e diferença entre master, usuário principal e administrador.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L60; L63.
- **Pré-condições:** Administrador; um usuário fictício convidado em assento disponível.
- **Passos:**
  1. Abrir Permissões e capturar cada bloco (Páginas, Atendimento, Negócios, Origens, Contatos, Conta) com todas as chaves.
  2. Listar os grupos padrão e criar um grupo personalizado restrito.
  3. Procurar menções a master e a usuário principal (contratação, Central de Clientes) e quem pode o quê.
  4. Entrar como o usuário restrito e tentar 5 ações proibidas (exportar contatos, ver dados financeiros, criar origem, configurar integração, adicionar usuário).
- **O que a documentação diz:** Artigo 9762670: blocos Páginas, Atendimento, Negócios, Origens, Contatos e Conta e grupo personalizado. Artigo 8029650 (2024): lista binária administrador x comum. Artigo 8505119: contratação só pelo usuário principal. Artigo 18700179: aprovação por administrador ou master. Chaves completas e papéis: não documentado.
- **O que registrar:** Lista literal de chaves; grupos padrão; resposta da tela a cada ação proibida.
- **Risco e cuidado:** Não contratar assento adicional.
- **Custo estimado:** Sem custo, desde que nenhum assento seja contratado.

#### T-EQP-03. Segurança de acesso na web: 2FA, política de senha, expiração de sessão, lista de sessões, logout remoto, SSO e restrição por IP.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L61.
- **Pré-condições:** Usuário fictício.
- **Passos:**
  1. Em Login e segurança, capturar todas as opções.
  2. Trocar a senha por uma fraca, de teste, e copiar a mensagem.
  3. Deixar uma sessão aberta 24 horas e ver se expira.
  4. Procurar lista de dispositivos e logout remoto.
- **O que a documentação diz:** Nenhum artigo da web cita 2FA, SSO ou restrição por IP (nota 07, seção D). O app móvel cita 2FA no login (nota 04, F.16). Artigo 18700179: revogar acesso de agência encerra as sessões na hora.
- **O que registrar:** Opções presentes e ausentes; mensagens.
- **Risco e cuidado:** Só observação. Nada de contornar login, força bruta ou busca de vulnerabilidade.
- **Custo estimado:** Sem custo.

#### T-EQP-04. Desativar o assento de um usuário e verificar se o assento fica livre para outro convite.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** Contradição "assento desativado" (09, seção 3).
- **Pré-condições:** Todos os assentos do plano ocupados por usuários fictícios; contador Assentos ativos visível (artigo 17152265).
- **Passos:**
  1. Capturar o contador.
  2. Tentar convidar mais um usuário e copiar a mensagem de limite.
  3. Desativar o assento de um usuário fictício.
  4. Capturar o contador e tentar convidar de novo.
  5. Reativar o usuário desativado e ver o que acontece se o novo já ocupou a vaga.
  6. Conferir extrato e plano.
- **O que a documentação diz:** Artigo 13337037 (07/01/2026): usuário desativado continua ocupando um assento e, se o assento for adicional, a cobrança continua; o mesmo artigo diz que o assento pode ser usado por outra pessoa e fica disponível para uso futuro, deste ou de outro usuário.
- **O que registrar:** Contador antes e depois; mensagens; se o convite passou; situação ao reativar.
- **Risco e cuidado:** Se a tela oferecer compra de assento, parar.
- **Custo estimado:** Sem custo, se nenhum assento for contratado.

#### T-EQP-05. Efeito de excluir um usuário sobre conversas, atividades, gravações e automações que o citam.

- **Fase e prioridade:** Fase 2, prioridade Alta.
- **Lacunas:** L64.
- **Pré-condições:** Usuário fictício U-Excluir dono de 2 negócios, responsável por 2 atividades, atendente de uma conversa do Número Equipe A, citado numa automação (Mudar setor e atendente) e numa distribuição de dono.
- **Passos:**
  1. Capturar tudo que referencia U-Excluir.
  2. Excluir usuário e escolher o usuário de destino (artigo 8085509).
  3. Conferir negócios, atividades, conversa, automação, distribuição e histórico.
- **O que a documentação diz:** Artigo 8085509: a exclusão exige escolher quem recebe as oportunidades. Conversas, atividades, gravações e automações: não documentado.
- **O que registrar:** Estado de cada item depois; avisos.
- **Risco e cuidado:** A exclusão é definitiva; só usuário fictício.
- **Custo estimado:** Sem custo (a conversa já existe da Fase 2).

#### T-EQP-06. Log de auditoria geral da conta.

- **Fase e prioridade:** Fase 1, prioridade Alta.
- **Lacunas:** L62.
- **Pré-condições:** Administrador; ações já feitas nos testes anteriores.
- **Passos:**
  1. Procurar nas configurações algo como auditoria, atividades da conta ou logs.
  2. Ver se mudança de permissão, exclusão de usuário e alteração de automação aparecem com autor e hora.
  3. Ver se exporta.
- **O que a documentação diz:** Artigo 18700179: ações de agência registradas como "Parceiro: [nome da agência]". Histórico do negócio existe (referência da API, get_v2-deals-id-history). Log geral da conta: não documentado.
- **O que registrar:** Telas encontradas; eventos registrados.
- **Risco e cuidado:** Nenhum.
- **Custo estimado:** Sem custo.

#### T-EQP-07. Metas por usuário, ranking e tempo de primeira resposta por atendente.

- **Fase e prioridade:** Fase 2, prioridade Alta.
- **Lacunas:** L65.
- **Pré-condições:** Conversas da Fase 2 respondidas por dois usuários fictícios em tempos medidos (por exemplo 2 e 20 minutos).
- **Passos:**
  1. Procurar em Indicadores metas por usuário (artigo 13762374) e ranking.
  2. Criar chart de tempo de resposta por usuário e comparar com os tempos medidos.
  3. Abrir o painel Atendentes (artigo 18336465).
- **O que a documentação diz:** Artigo 13762374: metas e projeções nos charts. Site /indicadores: tempo de primeira resposta e conversas sem retorno (promessa comercial). Metas por usuário, ranking e fórmula: não documentado.
- **O que registrar:** Existência de cada recurso; valores da Clint x medidos.
- **Risco e cuidado:** Nenhum.
- **Custo estimado:** Sem custo no QR Code.

### 6.8 API pública

#### T-API-01. Onde se gera o token da API e onde se configuram os escopos.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L67.
- **Pré-condições:** Administrador; plano com API.
- **Passos:**
  1. Procurar a tela de API (o artigo 11200658 cita Conta > API > Copiar; pode ter mudado).
  2. Capturar opções de escopo, nome do token, expiração, revogação e mais de um token.
  3. Guardar o token em cofre.
- **O que a documentação diz:** Referência da API (llms.txt): cabeçalho api-token; operações v2 exigem escopos e a resposta 403 cita o escopo faltante; o local de configuração não está documentado. Artigo 11200658 (01/07/2026): API só no Elite, caminho Conta > API > Copiar.
- **O que registrar:** Caminho; opções; capturas sem o valor do token.
- **Risco e cuidado:** Token é credencial: nunca em relatório, chat ou planilha; revogar ao fim.
- **Custo estimado:** Sem custo.

#### T-API-02. Paginação da v1: envelope e combinação de limit, offset e page.

- **Fase e prioridade:** Fase 1, prioridade Baixa.
- **Lacunas:** Nenhuma lacuna do 09 (confirma regra da referência).
- **Pré-condições:** Token do T-API-01; pelo menos 25 contatos fictícios.
- **Passos:**
  1. GET /v1/contacts?limit=10.
  2. Mesmo GET com page=2.
  3. Mesmo GET com offset=10.
  4. Mesmo GET com limit, page e offset juntos.
  5. Anotar totalCount, page, totalPages, hasNext e hasPrevious.
  6. GET /v1/deals com filtros de data.
- **O que a documentação diz:** Referência da API (get_v1-contacts, get_v1-deals): parâmetros limit, offset e page e envelope com totalCount, page, totalPages, hasNext, hasPrevious e data. Precedência entre page e offset e valor máximo de limit: não documentado.
- **O que registrar:** Respostas; maior limit aceito; precedência observada.
- **Risco e cuidado:** Só GET, com alguns segundos entre as chamadas.
- **Custo estimado:** Sem custo.

#### T-API-03. Respostas 403 por escopo ausente e por recurso não liberado.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L67.
- **Pré-condições:** Token sem o escopo activities:read, se a tela deixar escolher escopos.
- **Passos:**
  1. GET /v2/activities.
  2. GET /v2/transcriptions.
  3. GET /v2/whatsapp-flows.
  4. Copiar o corpo de cada resposta.
- **O que a documentação diz:** Referência da API: o 403 cita o escopo faltante; ACTIVITIES_API e TRANSCRIPTIONS_API são feature flags; WhatsApp Flows exige PRO ou MAX (FEATURE_NOT_IN_PLAN).
- **O que registrar:** Código e corpo de cada resposta.
- **Risco e cuidado:** Só GET.
- **Custo estimado:** Sem custo.

#### T-API-04. Confirmar a regra 409 deal_already_in_origin e a vaga ocupada por negócio removido.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L50.
- **Pré-condições:** Token com escrita em negócios; contato fictício com negócio N1 em Teste Noivas e N2 em Teste Pós-venda; autorização expressa da usuária para esta escrita.
- **Passos:**
  1. POST /v1/deals/{N2} com o origin_id de Teste Noivas; copiar a resposta.
  2. Repetir a mesma chamada e ver se a resposta é igual.
  3. DELETE /v1/deals/{N1} (negócio fictício) e repetir o primeiro passo.
- **O que a documentação diz:** Referência da API (post_v1-deals-id): 409 deal_already_in_origin quando a origem já tem negócio com a mesma identidade de contato; o negócio não muda e a mesma chamada dá a mesma resposta; um negócio removido continua ocupando a vaga.
- **O que registrar:** Código e corpo; estado dos negócios na tela.
- **Risco e cuidado:** É a única escrita do grupo API: só negócios fictícios, nenhuma mensagem. Se a resposta fugir do esperado, parar e registrar.
- **Custo estimado:** Sem custo.

#### T-API-05. Limites de uso nos grupos além de SMS e voz, observando só respostas normais.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L68 (parcial).
- **Pré-condições:** Token do T-API-01.
- **Passos:**
  1. Nas chamadas GET dos outros testes, registrar todos os cabeçalhos de resposta (procurar algo como X-RateLimit ou Retry-After).
  2. Não provocar 429.
- **O que a documentação diz:** Referência da API: limite publicado só para SMS e voz, 10.000 requisições por minuto por conta e por canal (429). Demais grupos: não documentado.
- **O que registrar:** Cabeçalhos observados.
- **Risco e cuidado:** Proibido teste de carga.
- **Custo estimado:** Sem custo.

#### T-API-06. MCP da Clint: onde se liga, como autentica, qual escopo e o que expõe.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L69.
- **Pré-condições:** Plano ou teste que libere o MCP (o artigo 18514631 diz que faz parte do MAX e é liberado no teste).
- **Passos:**
  1. Procurar a tela de MCP.
  2. Capturar instruções de conexão, autenticação e lista de ferramentas expostas.
  3. Se a usuária autorizar conectar a um cliente de IA da equipe, usar só ferramentas de leitura e um usuário fictício com permissão restrita.
- **O que a documentação diz:** Site /planos: MCP da Clint no MAX. Artigo 18514631: respeita as permissões do usuário. Autenticação e ferramentas: não documentado.
- **O que registrar:** Capturas; lista de ferramentas; respeito às permissões.
- **Risco e cuidado:** Não conectar serviços de terceiros com dados reais.
- **Custo estimado:** Sem custo previsto.

#### T-API-07. Ler pela API as provas de outros testes: histórico do negócio e tags.

- **Fase e prioridade:** Fase 1, prioridade Média.
- **Lacunas:** L07 (apoio); contradição "tag pertence a quem" (apoio).
- **Pré-condições:** Token; negócios dos testes T-AUT-05, T-AUT-06 e T-CRM-05.
- **Passos:**
  1. GET /v2/deals/{id}/history.
  2. GET /v1/contacts?tag_names=... e GET /v1/deals?tag_names=...
  3. Guardar as respostas com horário.
- **O que a documentação diz:** Referência da API (get_v2-deals-id-history): mesmos itens da aba Histórico, com resumo em português; get_v1-deals tem filtro por tag.
- **O que registrar:** Respostas.
- **Risco e cuidado:** Só GET.
- **Custo estimado:** Sem custo.

#### T-API-08. Ler estados de mensagem e de chat dos testes da Fase 2.

- **Fase e prioridade:** Fase 2, prioridade Média.
- **Lacunas:** L41 (apoio).
- **Pré-condições:** Token com messages:read; conversas do Número Equipe A.
- **Passos:**
  1. GET /v2/chats/contact/{contactId}.
  2. GET /v2/messages/chat/{chatId}.
  3. GET /v2/messages/{id} das mensagens do T-ATD-04.
  4. GET /v2/messages/scheduled.
- **O que a documentação diz:** Referência da API: chat OPEN, CLOSED, WAITING, SNOOZED e REOPENED; mensagem QUEUED, SENT, DELIVERED e READ; mensagem agendada SCHEDULED, NOT_SENT e EXPIRED, com motivo.
- **O que registrar:** Respostas e comparação com a tela.
- **Risco e cuidado:** Só GET. Nenhuma chamada de envio (POST /v2/messages/*, /v2/sms, /v2/voice) faz parte deste plano.
- **Custo estimado:** Sem custo.

## 7. Cobertura das lacunas do documento 09

A tabela mostra que teste responde cada lacuna. "Parcial" quer dizer que o teste responde só uma parte, com o motivo na seção 8 ou no próprio teste.

| Lacuna | Prioridade no 09 | Testes |
|---|---|---|
| L01 | Alta | T-AUT-01 |
| L02 | Média | T-AUT-03 |
| L03 | Alta | T-AUT-02 |
| L04 | Alta | T-AUT-16 |
| L05 | Alta | T-AUT-05 |
| L06 | Alta | T-AUT-07, T-AUT-17, T-IA-05 |
| L07 | Alta | T-AUT-12, T-API-07 (parcial) |
| L08 | Média | T-AUT-13 |
| L09 | Alta | T-AUT-11 |
| L10 | Alta | T-AUT-19 |
| L11 | Média | T-AUT-18 |
| L12 | Média | T-AUT-04, T-CRM-07 (parcial) |
| L13 | Alta | T-AUT-04 |
| L14 | Alta | T-AUT-10 |
| L15 | Baixa | T-AUT-21 |
| L16 | Média | T-AUT-20 (parcial) |
| L17 | Média | T-AUT-15 |
| L18 | Alta | T-AUT-08 |
| L19 | Alta | T-AUT-14 |
| L20 | Alta | T-IA-01 |
| L21 | Média | T-IA-02 |
| L22 | Alta | T-IA-05 |
| L23 | Alta | T-AUT-09 (parcial), T-IA-06 |
| L24 | Alta | T-IA-07 |
| L25 | Média | T-IA-04 |
| L26 | Média | T-IA-03 |
| L27 | Média | T-IA-09 |
| L28 | Alta | T-IA-11 |
| L29 | Média | T-IA-08 |
| L30 | Baixa | T-IA-12 (parcial) |
| L31 | Alta | T-IA-10 |
| L32 | Média | T-WOC-04 |
| L33 | Alta | T-WOC-07 (parcial) |
| L34 | Média | T-WOC-05 |
| L35 | Alta | T-WOC-06 |
| L36 | Média | T-WOC-02 |
| L37 | Média | T-WOC-03 |
| L38 | Média | T-WOC-01, T-ATD-01 (parcial) |
| L39 | Alta | T-ATD-02 |
| L40 | Média | T-ATD-03 |
| L41 | Média | T-ATD-04, T-API-08 (parcial) |
| L42 | Média | T-ATD-05 |
| L43 | Média | T-ATD-06 |
| L44 | Média | T-ATD-07 |
| L45 | Baixa | Sem teste (ver abaixo) |
| L46 | Alta | T-CRM-08 |
| L47 | Média | T-CRM-09 |
| L48 | Alta | T-CRM-04 |
| L49 | Alta | T-CRM-02 |
| L50 | Média | T-AUT-06, T-CRM-01, T-API-04 |
| L51 | Média | T-CRM-03 |
| L52 | Média | T-CRM-06 |
| L53 | Média | T-CRM-07 |
| L54 | Alta | T-INT-01 |
| L55 | Alta | T-AUT-16 (parcial), T-INT-02 |
| L56 | Alta | T-CRM-03 (parcial), T-INT-04 |
| L57 | Média | T-INT-03 (parcial), T-INT-05 |
| L58 | Média | T-INT-06 |
| L59 | Média | T-INT-07 |
| L60 | Alta | T-EQP-02 |
| L61 | Alta | T-EQP-03 |
| L62 | Alta | T-EQP-06 |
| L63 | Média | T-EQP-02 |
| L64 | Alta | T-EQP-05 |
| L65 | Alta | T-EQP-07 |
| L66 | Média | T-EQP-01 |
| L67 | Média | T-API-01, T-API-03 |
| L68 | Média | T-API-05 (parcial) |
| L69 | Média | T-API-06 |

Contradições da seção 3 do 09 com teste próprio: suspensão quando o atendente responde (T-AUT-09), ação Criar negócio (T-AUT-06), tag do contato ou do negócio (T-CRM-05), onde se criam modelos de mensagem (T-WOC-03), canal QR Code (T-ATD-01), assento desativado (T-EQP-04), status em integração entre origens (T-INT-03), nome e escopo dos planos e automações como adicional (T-EQP-01), unidade de cobrança da IA (T-IA-04), reativação e limiar da pausa por saldo (T-AUT-19), quem cobra o WhatsApp Oficial (T-WOC-02), gatilhos disponíveis (T-AUT-01), 2FA (T-EQP-03), permissões (T-EQP-02), lojas e ERPs (T-INT-07). A contradição do teste gratuito (7, 14 ou 30 dias) fica sem teste, como o próprio 09 indica.

**Lacunas sem teste neste plano:**

- **L45, suporte a contatos que chegam só com LID (Baixa).** Não dá para produzir de propósito, com números da equipe, um contato que chegue só com LID. Se acontecer durante a Fase 2, registre como achado.
- **L30, transcrição (Baixa), só em parte.** O T-IA-12 lê o preço na tela de contratação. Idiomas, duração máxima e retenção exigem contratar o recurso e gravar reuniões reais, o que fica fora deste plano.

Ficam cobertas só em parte, por segurança: L33 (comportamento acima do limite diário da Meta exige lista grande e real), L68 (limite de uso da API só por observação de cabeçalhos, sem provocar 429) e L16 (execuções por minuto não são testadas, para não fazer carga). Essas três vão também como pergunta ao suporte.

## 8. O que vai como pergunta escrita ao suporte

Algumas respostas só sairiam de teste em volume ou de dado interno, e isso as regras não permitem. Para essas, a saída honesta é perguntar por escrito ao suporte da Clint, guardar a resposta com data e anexar à planilha. A resposta do suporte entra na matriz de evidências como fonte nova, com data e texto, e a classificação fica a cargo da coordenação da pesquisa, ela não vira "Confirmada por teste autorizado".

| Pergunta | Lacuna |
|---|---|
| O que acontece com os contatos de uma campanha que passa do limite diário do número na Meta: fila para o dia seguinte, falha ou aviso antes? | L33 |
| Existem limites de fluxos por conta, blocos por fluxo e execuções por minuto? | L16 |
| Qual o limite de requisições da API para os grupos além de SMS e voz? | L68 |
| Por quanto tempo as gravações de ligação ficam guardadas e existe aviso de gravação para quem atende? | L43 |
| Qual a taxa da Clint sobre o preço da Meta na linha de crédito e qual o prazo da migração obrigatória? | L36 |
| Existe SSO, restrição por IP ou 2FA na versão web? | L61 |

## 9. Como registrar e devolver os resultados para a pesquisa

Teste sem registro não volta para a pesquisa, então o fechamento de cada teste segue sempre o mesmo caminho.

1. **Planilha de execução.** Uma linha por execução, com os campos da seção 2. Resultado diferente do esperado é resultado também, e resultado negativo ("a tela não tem essa opção") vale tanto quanto o positivo.
2. **Matriz de evidências (documento 08).** Para cada afirmação sobre a Clint que o teste tocou, acrescente uma linha ou atualize a existente com a classificação "Confirmada por teste autorizado", a data, o id do teste, o plano e a versão da conta e o nome do arquivo de evidência. A fonte documental anterior continua na linha, lado a lado. Quando a tela contradisser a documentação, registre como contradição nova, documentação x teste, sem apagar a anterior.
3. **Documento 09.** Para cada lacuna, marque "fechada pelo T-XXX-NN em DD/MM/AAAA" ou "parcialmente fechada", com uma frase sobre o que ficou aberto. Contradições da seção 3 respondidas recebem a leitura confirmada no lugar da "leitura provável".
4. **Inventário (documento 02).** Onde o teste confirmar ou negar uma funcionalidade, atualize a coluna de status de evidência da linha correspondente.
5. **Validade.** Todo resultado vale para a data, o plano e a versão da conta em que foi obtido. Se a Clint mudar de versão de novo, os testes de Alta prioridade são os primeiros a repetir.
6. **Limpeza.** Ao fim, desligue todas as automações, revogue o token da API, remova as URLs de webhook, desconecte os canais de teste e anote na planilha a data da limpeza.
