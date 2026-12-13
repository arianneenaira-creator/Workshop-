# 01. Relatório executivo

Coleta encerrada em 13/12/2026. Fontes: 430 artigos da central de ajuda, as 90 operações da referência da API, 23 páginas do site comercial e os títulos de 7 vídeos oficiais. Nenhum teste foi feito dentro do produto, então nada aqui está "Confirmado por teste autorizado".

## O retrato em poucas linhas

A Clint é um CRM brasileiro de vendas por WhatsApp e Instagram, com funil em Kanban, central de atendimento multiatendente, construtor visual de automações, campanhas por WhatsApp Oficial, SMS e voz, agentes de IA que atendem o cliente e uma assistente chamada Aura, que trabalha ao lado de quem usa o sistema. A empresa se declara parceira BSP da Meta e cobra o que é por uso (IA, SMS, voz e, na versão atual, as mensagens do WhatsApp Oficial) numa carteira pré-paga dentro do produto.

O momento da Clint importa para ler tudo o que vem depois. Ela está no meio de uma virada: uma versão nova da plataforma entrou no ar e a anterior parou de funcionar em 02/11/2026 (https://ajuda.clint.digital/pt-BR/articles/17604347). Os planos mudaram de nome (de Starter, Growth e Elite para BASIC, PRO e MAX), a cobrança do WhatsApp Oficial está migrando da Meta para a linha de crédito da Clint, os modelos de mensagem passaram a ser criados dentro da Clint e a Aura virou o centro da proposta. A documentação não acompanhou tudo, e 141 contradições ou desatualizações foram registradas entre artigos.

Pensa comigo no que isso significa para o Studio Gestão. A Clint é uma ótima referência de regras de negócio, muitas delas aprendidas na prática com a Meta, e uma referência mais fraca de experiência de uso atual, já que boa parte das telas documentadas pode ter mudado.

## O que está confirmado, módulo a módulo

### Motor de automações

É o módulo mais documentado e o que mais ensina. O construtor é visual, com gatilho, condições, ações, atrasos e caminhos. Os fluxos rodam sobre a versão publicada, e cada publicação gera uma versão nova, então editar um rascunho não mexe em quem já está no meio do fluxo (https://ajuda.clint.digital/pt-BR/articles/13892138).

As capturas oficiais de 02/03/2026 mostram gatilhos de WhatsApp ("Contato envia uma mensagem"), de Negócios (criado, atualizou o status, troca de dono, entrou na etapa) e de Contatos (tag adicionada, tag removida), com Instagram, Atividades e Campanha aparecendo em cinza (https://ajuda.clint.digital/pt-BR/articles/12893406). Artigos mais novos acrescentam gatilho por campo de data, com antecedência, janela e repetição anual, além de contato criado e entrada em lista.

Algumas regras mostram maturidade. O atraso pode esperar até uma data gravada num campo, o envio de WhatsApp tem caminho de falha com códigos de erro da Meta e um reenvio único em 24 horas, existe caminho para "se o contato não responder", suspender um contato encerra os fluxos dele e, segundo um artigo, a resposta do atendente no chat suspende as automações daquela conversa por 30 minutos (https://ajuda.clint.digital/pt-BR/articles/12070107). Quando o saldo da carteira zera, as automações com ações pagas pausam, com aviso em R$ 15.

O que não aparece em nenhuma fonte também ensina: não há modo de teste documentado, nem log de execução por contato descrito, nem regra clara de reentrada, deduplicação, concorrência entre fluxos ou proteção contra laço. O [documento 03](03-engenharia-reversa-automacoes.md) traz a engenharia reversa completa, com exemplos e diagramas.

### Inteligência artificial e Aura

Aqui a separação entre fato e promessa é mais necessária. Confirmado por documentação: agentes configurados por instruções em texto (até 5.000 caracteres na versão anterior), bases de conhecimento com até 50 arquivos de 4 MB, contexto das últimas 30 mensagens, mapeamento de campos do CRM que a IA preenche, transições de conversa com caminho obrigatório de "Sem resposta", restrição a modelos aprovados fora da janela de 24 horas, e escolha de modelo com preço por interação, de R$ 0,05 (GPT-5 Mini, GPT-4.1 Mini) a R$ 0,38 (Claude 4.5 Sonnet), segundo os artigos 13455783 e 12069761. Também está documentado que dois fluxos de IA no mesmo número não convivem, o mais novo encerra o anterior.

Promessa de site, sem método publicado: a Aura que "escuta cada ligação, lê cada mensagem, cruza com quem fechou", os 14 agentes prontos e as estatísticas de resultado (49x, 85%, 92%, 21 vezes). A própria página da Aura diz "Você aprova antes de colocar em ação", o que é um bom princípio, mas não há artigo mostrando como essa aprovação acontece.

O ponto frágil é o tempo: os manuais passo a passo de agentes descrevem a versão anterior, e não há artigo de Novidades entre agosto de 2025 e outubro de 2026. O [documento 04](04-inteligencia-artificial-e-aura.md) detalha tudo.

### Central de atendimento

WhatsApp (oficial e por QR Code) e Instagram Direct, inclusive comentários e menções, numa caixa única, com conversas organizadas em Atribuídos a mim, Não atribuídos, Em espera, Em aberto e Fechadas, setores, notas internas, respostas rápidas, assinatura por atendente, mensagens agendadas, mensagem fixada, chat flutuante acessível de qualquer tela e app mobile lançado entre junho e agosto de 2026.

O canal por QR Code continua existindo e a própria Clint avisa dos riscos: entrega bloqueada pelo WhatsApp, banimento, contatos que chegam só com identificador LID. Grupos e edição de mensagem só funcionam por QR Code. No Instagram, a janela é de 7 dias com a tag Human Agent. Não há documentação de distribuição automática de conversas, fila com limite por atendente, SLA ou encerramento por inatividade.

### WhatsApp Oficial e campanhas

É a parte que mais carrega regras da Meta, e a Clint documenta bem: categorias de modelo (Marketing, Utilidade, Autenticação), janela de 24 horas, janela de 72 horas para quem chega por anúncio, níveis de limite diário de 250 a ilimitado com avaliação a cada 6 horas, no máximo duas mensagens de marketing por contato por dia, coexistência com o app do WhatsApp Business (com limites próprios), e os erros 131042 (cobrança) e 131049 (engajamento). Todas essas regras vêm de artigos datados e precisam ser conferidas na Meta, como explica o [documento de lacunas](09-lacunas-de-investigacao.md).

As campanhas cobrem WhatsApp com modelo aprovado, SMS, SMS Flash e mensagem de voz, com segmentação por filtros ou planilha, ações depois do disparo (tag, criar ou atualizar negócio, atribuir atendente) e relatório de adicionados, enviados, entregues, lidos e erro. A ação de cancelar campanha não está descrita na central de ajuda, e a API avisa que lá o cancelamento é definitivo, diferente da tela.

### CRM e indicadores

Funil por origem com etapas, status Aberto, Ganho e Perdido, motivo de perda, dono, tags, campos personalizados, agrupadores de origens, Visão Única (até 100 origens), Central de Modelos de etapas e cadências de atividade, distribuição automática de dono por percentual, detecção de duplicados por e-mail e telefone com quatro prioridades de mescla e histórico completo do negócio.

Duas regras pesam para o desenho de dados. Ao mover um negócio de origem pela API, ela recusa se já houver ali um negócio do mesmo contato, e um negócio excluído continua ocupando a vaga (https://clint-api.readme.io/reference/post_v1-deals-id). E excluir uma etapa de um modelo usado por várias origens apaga a etapa em todas elas.

Os indicadores têm um construtor com 10 tipos de gráfico, metas e projeção por dias corridos ou úteis, mas nenhuma fórmula é publicada, nem de conversão, nem de ciclo de venda, nem de tempo de resposta.

### Integrações e API

Webhooks de entrada com modos Criar, Atualizar e Criar ou atualizar, deduplicando por e-mail ou telefone dentro da origem, histórico de recebimento por 3 meses com reprocessamento, dezenas de checkouts de infoproduto com regras de transição de etapa por evento de compra (https://ajuda.clint.digital/pt-BR/articles/6560777), e webhook de saída disparado por automação, com GET ou POST e desativação depois de 3 falhas, sem autenticação documentada.

A API pública é mais nova e mais completa que o artigo que a apresenta: 90 operações, token por conta com escopos, webhooks de SMS, voz e de mensagens recebidas no WhatsApp assinados com HMAC (os de status do WhatsApp, como enviado, entregue e lido, não são assinados, segundo a própria referência), estados bem definidos para conversa, mensagem, campanha e modelo, e regras finas como o telefone que congela depois da validação no WhatsApp. Ela não traz eventos de CRM nos webhooks. A lista de ERPs do site não tem nenhum artigo de ajuda e foi tratada como promessa. O [documento 05](05-arquitetura-funcional.md) organiza entidades, estados e eventos.

### Equipe, conta e planos

Permissões em blocos com grupos personalizados, status Online, Ausente e Offline com opção de distribuir só para quem está disponível, acesso de agência parceira com aprovação, registro e revogação, importação com três níveis de deduplicação. Não há documentação de 2FA na web, gestão de sessões, SSO, restrição por IP, log de auditoria geral, metas por usuário ou ranking de produtividade.

### Experiência de uso

Menu superior com Negócios, Contatos, Atividades, Atendimento, Automações, Campanhas, Indicadores e Mais na versão documentada, com indícios de migração para menu lateral na versão nova. Ações de estado em um clique (espera, fechar), ações destrutivas com confirmação digitada, chat flutuante que evita troca de tela. O [documento 06](06-experiencia-do-usuario.md) traz a contagem de passos por tarefa.

## O que vale levar para o Studio Gestão

O [documento 07](07-oportunidades-studio-gestao.md) detalha as oportunidades. Em resumo, o que a Clint ensina de mais valioso não são as telas, são as regras: versão publicada separada do rascunho, gatilho por data com antecedência e repetição anual (pensa numa noiva com evento marcado, ou num aniversário de casamento), follow-up agendado que deixa de sair quando a cliente responde (a API lista o motivo `CONTACT_REPLIED`, sem explicar, então o comportamento exato precisa de teste), caminho de falha explícito em todo envio, pausa da automação quando um humano entra na conversa, unicidade de negócio por contato e serviço, carteira com aviso antes de zerar, e o princípio de que a IA propõe e a pessoa aprova.

Também ensina pelo que deu errado: documentação que envelhece sem aviso, regras de saldo que se contradizem, um canal QR que a própria empresa admite ser instável, webhook de saída sem autenticação documentada e a falta de modo de teste e de histórico de execução, que costuma virar o maior pedido de quem usa automações no dia a dia.

Nenhuma dessas observações diz o que o Studio Gestão tem ou não tem. Cada oportunidade vem com a pergunta que a auditoria do código precisa responder antes de qualquer decisão.

## Limites desta pesquisa

Nada foi testado dentro do produto. O conteúdo dos vídeos não foi acessado, o blog estava fora do ar, a comunidade exige login e o quadro de sugestões está desativado. A versão nova da plataforma tem pouca documentação passo a passo, e as regras da Meta citadas podem ter mudado depois da data de cada artigo. As 69 perguntas que só uma conta responde estão no [documento 09](09-lacunas-de-investigacao.md), e o roteiro para respondê-las com dados fictícios está no [documento 10](10-plano-de-testes.md).

Números como preços, créditos e limites foram transcritos das fontes oficiais com a data de cada uma. Não tenho como confirmá-los por fora, e eles devem ser conferidos na fonte primária antes de virar decisão.

## Revisão final

Antes de fechar, todos os documentos passaram por uma revisão cruzada, olhando omissões, contradições internas, inferências apresentadas como fato e links quebrados. Três correções saíram dela e já estão aplicadas em todos os arquivos.

A primeira foi sobre assinatura de webhooks. A referência da API assina os eventos de SMS, voz e de mensagem recebida no WhatsApp, mas não assina os eventos de status do WhatsApp (enviado, entregue, lido, erro), e uma leitura anterior generalizava a assinatura para todos. A segunda foi sobre a unicidade de negócio: o "um negócio por contato em cada origem" está confirmado só quando um negócio é movido de origem pela API, já que o webhook em modo Criar sempre cria, então ele deixou de aparecer como regra geral. A terceira foi sobre o motivo `CONTACT_REPLIED` das mensagens agendadas, que a referência lista sem explicar, então o significado ficou marcado como inferência pelo nome.

O que continua fraco, e vale ter em mente ao usar este material: a versão nova da plataforma tem pouquíssimas capturas de tela (das 30 páginas atualizadas depois de 20/09/2026, só 2 têm imagem, segundo a contagem feita no documento 06), a tela de agentes da versão nova só aparece em texto promocional, nenhum vídeo foi assistido e nada foi testado dentro do produto. O documento 04 traz uma lista própria de testes de IA, que se sobrepõe ao plano do documento 10; para executar, vale seguir o plano do documento 10, que reúne tudo com fases e regras de segurança.

Uma nota de vocabulário: "Make", quando aparece, é o nome da plataforma de integração citada nos artigos da Clint (como em "Calendly via Make"), não tem relação com maquiagem.
