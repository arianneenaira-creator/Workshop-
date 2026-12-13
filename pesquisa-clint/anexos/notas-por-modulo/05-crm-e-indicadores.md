# Grupo 5: CRM (contatos, negócios, origens, Central de Modelos) e Indicadores

Leitura da central de ajuda oficial da Clint CRM (ajuda.clint.digital), 76 artigos do grupo, todos lidos por inteiro (capturas de tela não abertas, conforme o brief). Prefixo dos ids: CRM-.

Convenções usadas em todo o documento:
- [DOC] = Confirmada por documentação oficial (o artigo diz explicitamente).
- [INF] = Inferência técnica (dedução minha; não é fato sobre a Clint).
- [NV] = Não verificada (o artigo sugere, mas não deixa claro, ou depende de imagem/vídeo não lido).
- Datas no formato AAAA-MM-DD, tiradas do campo "Atualizado em" do artigo.

Observação sobre datas: 36 dos 76 artigos têm "Atualizado em" 2026-09-16 entre 13:28 e 13:29 (minutos seguidos). Isso indica uma republicação em lote, não necessariamente revisão de conteúdo [INF]. Ver seção C.

---

## A. Inventário de funcionalidades

### Bloco 1. Central de Modelos (modelos de etapas e atividades)

#### CRM-001 Central de Modelos (biblioteca de modelos de pipeline e cadência)
1. Nome: Central de Modelos de etapas e atividades.
2. Módulo: Central de Modelos (acesso por "Mais" na barra superior).
3. Objetivo: oferecer templates prontos de pipeline (etapas) com cadência de atividades estruturadas, reutilizáveis em várias origens [DOC].
4. Problema que resolve: montar funil e cadência do zero em cada origem; padronizar processo entre origens e entre contas.
5. Funcionamento: página com abas "Todos", "Compartilhados", "Importados", "Criados por mim"; categorias na lateral esquerda; busca por nome; botões "Importar modelo" e "+ Novo modelo"; ao passar o mouse sobre um modelo, "Visualizar"; menu "Mais opções" (três pontos) com "Visualizar", "Duplicar", "Excluir" [DOC]. Modelos são "personalizados para diferentes operações, como infoprodutores, prestadores de serviço e outros segmentos" [DOC]. Página do modelo mostra nome do criador e número de origens que usam o modelo [DOC].
6. Fluxo operacional: "Mais" > "Central de Modelos" > escolher aba/categoria ou buscar > passar o mouse > "Visualizar" ou "Mais opções" > "Duplicar"/"Excluir" [DOC].
7. Dados necessários: nome do modelo, descrição, etapas, atividades (título, tipo, dia, script).
8. Regras de negócio: ao excluir um modelo vinculado a uma origem, a origem não fica vazia; vira origem "customizada", sem vínculo a modelo, mantendo etapas e atividades [DOC]. "Duplicar" cria cópia para editar sem alterar o original [DOC].
9. Dependências: origens (o modelo só tem efeito operacional quando aplicado a uma origem).
10. Integrações: compartilhamento entre contas Clint por link/código (CRM-006).
11. Exceções: modelo excluído não apaga etapas das origens que o usavam [DOC].
12. Limitações: nomes dos modelos prontos e categorias não listados em texto (só em imagens/vídeo) [NV]. Plano exigido não documentado.
13. Evidências: texto, capturas, vídeo YouTube 7txroDWDGWg.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/10362123-como-funciona-a-central-de-modelos-da-clint (2025-01-29).
15. Aplicação no Studio Gestão: biblioteca de funis prontos por linha de serviço: "Noiva (pacote dia da noiva)", "Madrinhas e convidadas", "Atendimento social avulso", "Curso profissional de maquiagem", "Mentoria". Cada modelo com etapas e cadência de mensagens de WhatsApp (ex.: D+0 boas-vindas, D+2 envio de portfólio, D+5 proposta de pacote).
16. Complexidade: média (versionamento modelo x origem e a regra de "origem customizada" exigem cuidado de modelagem).
17. Confiança: alta.

#### CRM-002 Criar modelo de etapas e atividades
1. Nome: Novo modelo de etapas e atividades.
2. Módulo: Central de Modelos.
3. Objetivo: criar do zero uma estrutura de pipeline com cadência de atividades e script por atividade [DOC].
4. Problema que resolve: padronizar abordagem comercial (high ticket, low ticket etc.) [DOC].
5. Funcionamento: página de criação com nome editável ("NOVO MODELO" com lápis), descrição, botão "+ Nova Etapa", botão "+ Nova Atividade" por etapa. Modal de atividade: título, dia de execução, tipo (WhatsApp, Instagram, ligação, e-mail, agendamento, tarefa, reunião) e data; depois "Continuar" abre modal de script com lista lateral de etapas para alternar sem fechar; "Atualizar" grava a atividade [DOC]. Etapas reordenáveis por arrastar, inclusive "Base" e "Fechado" [DOC]. Excluir etapa pela lixeira com confirmação "Sim" [DOC]. Ocultar/exibir atividades por "X atividades nessa etapa" [DOC]. "Salvar" adiciona à Central [DOC].
6. Fluxo operacional: "Mais" > "Central de modelos" > "+ Novo modelo" > lápis no nome > descrição > "+ Nova Etapa" > lápis na etapa (nome e descrição) > "+ Nova Atividade" > preencher > "Continuar" > script > "Atualizar" > "Salvar" [DOC].
7. Dados necessários: nome, descrição, etapas (nome, descrição, ordem), atividades (título, tipo, dia relativo, script).
8. Regras de negócio: todo modelo nasce com duas etapas obrigatórias (início e fim); "é obrigatório que um pipeline tenha pelo menos duas etapas" [DOC]. A data da atividade é relativa à entrada do negócio na etapa [DOC]. Ao mudar o dia, a atividade é reordenada automaticamente na cadência [DOC]. Não é possível reordenar nem mover entre dias, exceto alterando o dia na edição [DOC] (ver contradição em C). Sem limite de quantidade de modelos [DOC].
9. Dependências: tipos de atividade dependem de canais (WhatsApp, Instagram, telefonia, e-mail, agenda) configurados em outros módulos [INF].
10. Integrações: nenhuma direta.
11. Exceções: não documentadas.
12. Limitações: "Não há limites para a criação" de modelos [DOC]. Limite de etapas/atividades por modelo não documentado.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/10365143-como-criar-um-novo-modelo-de-etapas-e-atividades-na-central-de-modelos (2025-10-08).
15. Aplicação no Studio Gestão: cadência relativa à entrada na etapa é ideal para noivas: etapa "Prova agendada" com atividade D+0 "confirmar prova por WhatsApp", D-1 lembrete (exigiria também dia negativo relativo à data do evento, que a Clint não documenta).
16. Complexidade: média (editor de etapas e atividades com scripts, ordenação por dia relativo).
17. Confiança: alta.

#### CRM-003 Editar modelo na Central de Modelos
1. Nome: Editar modelo de etapas e atividades.
2. Módulo: Central de Modelos.
3. Objetivo: ajustar um modelo existente, com propagação para todas as origens que o usam [DOC].
4. Problema que resolve: manter processos atualizados em várias origens de uma vez.
5. Funcionamento: três pontos de atenção [DOC]: (1) excluir etapa de modelo em uso obriga escolher "Mover para outra etapa" ou "Excluir todos os negócios"; (2) salvar impacta todas as origens que usam o modelo; alternativa "Salvar como novo modelo"; (3) "Desfazer" reverte só a última edição.
6. Fluxo operacional: Central de Modelos > selecionar modelo > editar > ao excluir etapa, escolher destino ou exclusão > "Salvar" ou "Salvar como novo modelo" [DOC].
7. Dados necessários: modelo, etapa destino para negócios órfãos.
8. Regras de negócio: exclusão de negócios por essa via é irreversível após salvar [DOC]; mover negócios aplica a todas as origens que usam o modelo [DOC]; "Desfazer" só desfaz a alteração mais recente; mudanças salvas antes não são revertidas [DOC].
9. Dependências: origens vinculadas.
10. Integrações: integrações que apontam para etapa excluída (CRM-012).
11. Exceções: ver CRM-012 (etapa com integração).
12. Limitações: sem histórico de versões além de um nível de desfazer [DOC].
13. Evidências: texto, vídeo KrW_VhPV6Zo.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/10366168-como-editar-um-modelo-de-etapas-e-atividades (2025-08-05).
15. Aplicação no Studio Gestão: ao alterar o funil "Noivas", pedir destino dos negócios de etapas removidas; registrar versão anterior (melhorar o "Desfazer" de um nível).
16. Complexidade: alta (propagação em massa, migração de negócios entre etapas, irreversibilidade).
17. Confiança: alta.

#### CRM-004 Editar modelo a partir da origem (três opções de salvamento)
1. Nome: Edição de etapas e atividades dentro da origem.
2. Módulo: Origens > Configurações > aba "Etapas e atividades".
3. Objetivo: editar o pipeline e a cadência de uma origem e decidir o alcance da mudança [DOC].
4. Problema que resolve: ajuste local sem afetar outras origens, ou ajuste global.
5. Funcionamento: canto superior direito mostra o modelo usado; três pontos > "Escolher um modelo". "+ Nova etapa", lápis, lixeira. Excluir etapa sempre abre modal pedindo etapa destino, mesmo sem negócios; ou excluir todos os negócios [DOC]. Atividades: "+ Nova Atividade", "Continuar", "Atualizar". Reordenação de atividades só dentro do mesmo dia, por setas (não arrastando) [DOC]. Salvamento: botão verde "Salvar na origem" (origem vira "customizada" e se desacopla do modelo); seta ao lado > "Salvar no modelo atual" (propaga a todas as origens do modelo); "Salvar como novo modelo" (modal com nome > "Salvar modelo") [DOC].
6. Fluxo operacional: três pontos ao lado da origem > "Configurações" > aba "Etapas e atividades" > editar > escolher forma de salvar [DOC].
7. Dados necessários: etapas, atividades, nome do novo modelo (se for o caso).
8. Regras de negócio: se escolher excluir negócios na origem onde excluiu a etapa, não é possível redirecionar os negócios das outras origens; todos os negócios das demais origens também serão excluídos [DOC]. "Salvar na origem" faz as mudanças não ficarem disponíveis na Central [DOC].
9. Dependências: CRM-001, CRM-005.
10. Integrações: CRM-012.
11. Exceções: ver regra de exclusão em cascata.
12. Limitações: não documentadas.
13. Evidências: texto, vídeo KyR2JZ1_GmU.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/10366387-como-editar-um-modelo-de-etapas-e-atividades-a-partir-de-uma-origem (2025-08-06); https://ajuda.clint.digital/pt-BR/articles/10485773-como-salvar-um-novo-modelo-sem-modificar-a-origem (2025-08-06).
15. Aplicação no Studio Gestão: permitir que a unidade/profissional ajuste o funil "Madrinhas" localmente sem mexer no padrão da empresa; deixar explícito o alcance (só este funil, todos os funis do modelo, novo modelo).
16. Complexidade: alta (modelo e cópia local, desacoplamento, propagação).
17. Confiança: alta.

#### CRM-005 Trocar o modelo de uma origem
1. Nome: Alterar modelo de etapas e atividades da origem.
2. Módulo: Origens > Configurações > "Etapas e atividades".
3. Objetivo: substituir o modelo de uma origem mapeando etapas antigas para novas [DOC].
4. Problema que resolve: migrar um funil em uso para outro processo sem perder negócios.
5. Funcionamento: três pontos ao lado do nome do modelo > "Escolher um modelo" > Central abre > "Usar modelo" > modal de mapeamento etapa antiga para etapa nova (ex.: "Base" para "Prospecção") > "Atualizar modelo" > "Sim" [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: correspondência de etapas.
8. Regras de negócio: se a origem estiver customizada, a troca faz perder todas as etapas e atividades da origem; é preciso salvar a origem como novo modelo antes [DOC].
9. Dependências: CRM-001.
10. Integrações: não documentado.
11. Exceções: origem customizada (perda de estrutura).
12. Limitações: não documentadas.
13. Evidências: texto, vídeo WetzlIlfw3U.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/10369976-como-alterar-o-modelo-de-etapas-e-atividades-de-uma-origem (2025-08-05).
15. Aplicação no Studio Gestão: migrar o funil de cursos de 2025 para o modelo 2026 mapeando etapas.
16. Complexidade: média.
17. Confiança: alta.

#### CRM-006 Compartilhar e importar modelo entre contas
1. Nome: Compartilhamento/importação de modelos.
2. Módulo: Central de Modelos.
3. Objetivo: trocar modelos entre contas Clint (parceiros) [DOC].
4. Problema que resolve: replicar boas práticas testadas por outras operações.
5. Funcionamento: "Visualizar" > "Editar modelo" > ativar compartilhamento > copiar link/código. Importar: "Importar modelo" > colar link > "Adicionar"; modelo vai para aba "Importados", com ícone amarelo. Abrir o link na barra de URL também abre o modal de importação [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: link do modelo.
8. Regras de negócio: o compartilhamento só é habilitado em modo de edição [DOC]. Se o modelo importado fica sincronizado com o original: não documentado.
9. Dependências: duas contas Clint.
10. Integrações: nenhuma externa.
11. Exceções: não documentadas.
12. Limitações: revogação do link e efeito sobre quem já importou não documentados.
13. Evidências: texto, vídeo y3O2Z-dbj_A.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/10374984-como-compartilhar-e-importar-um-modelo-de-etapas-e-atividades-da-clint (2025-01-29); https://ajuda.clint.digital/pt-BR/articles/10362123-como-funciona-a-central-de-modelos-da-clint (2025-01-29).
15. Aplicação no Studio Gestão: baixa prioridade (conta única). Útil se o Studio vender mentoria de gestão e quiser entregar "funil pronto" às alunas.
16. Complexidade: média.
17. Confiança: alta.

#### CRM-007 Atividades dentro do negócio (cadência, atividades customizadas)
1. Nome: Atividades do negócio (vinculadas ao modelo e personalizadas/customizadas).
2. Módulo: Negócios (aba Atividades do card).
3. Objetivo: executar a cadência da etapa e permitir exceções por negócio [DOC].
4. Problema que resolve: seguir roteiro padrão mas adaptar um caso específico.
5. Funcionamento: editar atividade vinculada ao modelo dentro de um negócio mostra um símbolo indicando alteração só naquele negócio; botão "Reverter conteúdo da atividade ao do modelo" [DOC]. Atividade criada só no negócio é "customizada", existe só ali; editar pelo ícone de edição na barra inferior; excluir pela lixeira [DOC]. "Mais opções" > "Editar data e hora" define data/hora específica [DOC]. Cada atividade traz script ou mensagem pronta [DOC: 9741298].
6. Fluxo operacional: abrir negócio > aba Atividades > clicar atividade > editar/concluir; três pontos > "Editar data e hora" [DOC].
7. Dados necessários: atividade, data/hora, script.
8. Regras de negócio: excluir atividade vinculada à origem/modelo só pelo modal "Etapas e atividades" [DOC]. Atividades não podem ser reordenadas no negócio [DOC]. Mudar data/hora transforma a atividade em customizada, só para aquele negócio [DOC]. Concluir uma atividade de outra etapa move o negócio para ela [DOC: 4891377]. Concluir atividade adiciona o dono automaticamente [DOC: 4891374]. Quem concluiu, data e hora aparecem ao passar o mouse no check [DOC: 5173348].
9. Dependências: CRM-002, CRM-004.
10. Integrações: canais de execução (WhatsApp, VOIP, e-mail, agenda) [INF].
11. Exceções: salvar como novo modelo a partir do modal faz uma origem sem modelo passar a ter modelo vinculado [DOC].
12. Limitações: sem reordenação no negócio [DOC].
13. Evidências: texto, vídeo lWibSgIwS5k.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/10370330-como-funcionam-as-atividades-dentro-de-um-um-negocio (2025-08-05); https://ajuda.clint.digital/pt-BR/articles/4891377-como-alterar-negocios-de-etapa-ou-de-origem (2025-05-09); https://ajuda.clint.digital/pt-BR/articles/4891374-como-adicionar-um-dono-ao-negocio (2024-09-12).
15. Aplicação no Studio Gestão: noiva com casamento antecipado: ajustar data de uma atividade só naquele negócio; manter a cadência padrão para as demais.
16. Complexidade: média (herança de template com sobrescrita por instância).
17. Confiança: alta.

### Bloco 2. Origens, grupos e visões

#### CRM-008 Criar origem de negócios (simples ou com modelo)
1. Nome: Nova origem de negócios.
2. Módulo: Negócios (menu lateral de origens).
3. Objetivo: criar um canal de entrada de leads/pipeline [DOC].
4. Problema que resolve: separar funis por canal/produto para relatórios e automações.
5. Funcionamento: no grupo, passar o mouse e "+", ou "+" ao lado de Origens > "Adicionar origem"; modal com nome e grupo; opcional "Selecione um modelo" > Central > "Usar modelo"; "Adicionar origem" [DOC]. Sem modelo, a origem nasce com duas etapas: "Base" e "Fechado" [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: nome, grupo, modelo (opcional).
8. Regras de negócio: toda origem precisa estar em um grupo ("nenhuma origem pode estar desvinculada de um agrupador") [DOC: 8112938]. Criar com modelo exige uma permissão de usuário específica, mostrada só em imagem [NV quanto ao nome].
9. Dependências: grupo de origens (CRM-009).
10. Integrações: origens podem ser alimentadas por integrações; integrações de checkout criam origens automaticamente conforme eventos selecionados [DOC: 8112938].
11. Exceções: não documentadas.
12. Limitações: permissão exigida (nome não legível no texto).
13. Evidências: texto, capturas, vídeo gzcJ2FH_BGg.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/13916097-como-criar-uma-nova-origem-de-negocios (2026-03-04); https://ajuda.clint.digital/pt-BR/articles/10371438-como-criar-uma-nova-origem-de-negocios-com-modelo-de-etapas-e-atividades-na-clint (2026-03-04); https://ajuda.clint.digital/pt-BR/articles/8098371-entenda-o-que-sao-origens (2026-09-16).
15. Aplicação no Studio Gestão: origens como "Instagram orgânico", "Indicação de cerimonialista", "Feira de noivas", "Formulário do site", "Lista de espera do curso".
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-009 Grupos (agrupadores) de origens
1. Nome: Agrupadores / grupos de origens.
2. Módulo: Negócios (menu lateral).
3. Objetivo: organizar origens de um mesmo produto (ex.: Cartão Recusado, Compras Aprovadas, Compras Expiradas, Super Interessados, Prospecção Ativa) [DOC].
4. Problema que resolve: muitas origens soltas.
5. Funcionamento: "+" > "Adicionar grupo" > nome, cor, ícone > "Salvar" [DOC]. Ordenar arrastando; "Customizar" (nome, cor, ícone); "Ocultar da minha barra lateral" (só para o próprio usuário); desocultar por "expandir" e três pontos; busca de grupos e origens (grupos ocultos não aparecem na busca); menu de origens recolhível, botão ">" para reabrir [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: nome, cor, ícone.
8. Regras de negócio: origem sempre pertence a um grupo [DOC]. Ocultar é por usuário [DOC]. Configurações por grupo: visualização de campos (CRM-051), regras de dono (CRM-030) [DOC].
9. Dependências: nenhuma.
10. Integrações: checkout cria grupo e origens automaticamente conforme eventos [DOC].
11. Exceções: não documentadas.
12. Limitações: não documentadas.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8112938-entenda-o-que-sao-agrupadores-de-origens (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/8113159-como-criar-um-grupo-de-origens (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/8113576-como-organizar-suas-origens (2026-09-16).
15. Aplicação no Studio Gestão: grupos por linha de negócio: "Noivas", "Social", "Cursos", "Mentorias"; dentro de "Cursos", origens "Lista de espera", "Inscrição iniciada", "Pagamento pendente", "Alunas matriculadas".
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-010 Arquivar e desarquivar origens e grupos
1. Nome: Arquivamento de origens/grupos.
2. Módulo: Negócios; desarquivar em Conta > "Arquivados".
3. Objetivo: tirar de circulação origens/grupos sem excluir [DOC].
4. Problema que resolve: menu poluído com funis antigos (ex.: turma encerrada).
5. Funcionamento: três pontos > "Arquivar". Arquivar grupo arquiva todas as origens e negócios do grupo [DOC]. Lista em Conta > "Arquivados" mostra origem, grupo, data de arquivamento, usuário; para grupo, quantidade de origens arquivadas; desarquivar ao lado da lixeira [DOC].
6. Fluxo operacional: avatar > conta > "Arquivados" > desarquivar [DOC].
7. Dados necessários: nenhum.
8. Regras de negócio: origem arquivada junto com o grupo não pode ser desarquivada sozinha (botão desativado); desarquiva-se o grupo [DOC]. Grupo desarquivado volta com todos os negócios antigos [DOC].
9. Dependências: CRM-009.
10. Integrações: efeito sobre integrações ativas não documentado.
11. Exceções: ver regra do grupo.
12. Limitações: não documentadas.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8985468-como-arquivar-e-desarquivar-origens (2025-04-29).
15. Aplicação no Studio Gestão: arquivar a origem "Turma março 2026" após o curso, preservando histórico para relatórios.
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-011 Visão Única de Origens (Visualizações)
1. Nome: Visão única de origens / Visualizações.
2. Módulo: Negócios (menu lateral, seção "Visualizações").
3. Objetivo: ver negócios de várias origens em um único funil [DOC].
4. Problema que resolve: alternar entre origens para acompanhar entradas.
5. Funcionamento: criar por "Visualizações" > "+" (gera "Rascunho"), ou por três pontos de uma origem > "Selecionar origem", ou de um agrupador > "Selecionar origens". Marcar agrupadores inteiros ou origens. No rascunho, remover pelo "X", "Customizar" ou "Configurar". "Salvar visualização" > nome, cor, ícone > opcional "Compartilhar visualização com outros usuários" > "Salvar" > "Sim". Pontos azuis indicam origens incluídas; seta para baixo lista as origens [DOC]. Editar: três pontos > "Configurar origens" > "Editar Visualização" > marcar/desmarcar, "Selecionar tudo", "Limpar" > "Salvar" ou "Cancelar Edição". Excluir: três pontos > "Excluir" > digitar "excluir" > "Confirmar" [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: origens/agrupadores, nome, cor, ícone, flag de compartilhamento.
8. Regras de negócio [DOC]: primeira e última etapas aparecem sempre como "Base" e "Fechado", mesmo com outros nomes nas origens. Etapas com mesmo nome E mesma posição são agrupadas, com contagem de origens entre parênteses; qualquer diferença de caractere (acento, maiúscula, espaço) impede o agrupamento. Ordenação igual à da origem (mais recente criado/atualizado no topo); não é possível reordenar negócios na visão. Arrastar só para etapa existente na origem do negócio; senão, bloqueio com aviso. Clique no card leva à origem; botão direito > "Abrir em uma nova guia" ou Ctrl+clique. Soma de valores por etapa só na moeda da conta; "+N" indica outras moedas; hover mostra soma por moeda. Permissões de origem e de "ver negócios de que não é dono" são respeitadas. Excluir é irreversível e remove para todos os usuários com quem foi compartilhada; não afeta negócios.
9. Dependências: origens, permissões (CRM-033).
10. Integrações: nenhuma.
11. Exceções: etapa com nome divergente não agrupa.
12. Limitações: máximo de 100 origens por Visualização; acima disso, banner impede salvar [DOC].
13. Evidências: texto, vídeos H2Swjquc15U, b17AUGTo5Vo, AZ-rgSXvSao, mQBwCx4ogyM.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/10508425-como-criar-uma-nova-visao-unica-de-origens (2025-02-28); https://ajuda.clint.digital/pt-BR/articles/10508818-como-editar-customizar-ou-excluir-uma-visao-unica-de-origens (2025-02-18); https://ajuda.clint.digital/pt-BR/articles/10514043-como-funciona-a-visao-unica-de-origens (2025-02-28).
15. Aplicação no Studio Gestão: visão "Todas as noivas 2026" juntando origens Instagram, indicação e feira; visão "Agenda da semana" para a recepção. Padronizar nomes de etapas para agrupar.
16. Complexidade: alta (agrupamento de colunas heterogêneas, regras de arraste por origem, múltiplas moedas, permissões).
17. Confiança: alta.

#### CRM-012 Aviso de exclusão de etapa vinculada a integração
1. Nome: Aviso de etapa excluída com integração.
2. Módulo: Origens > Configurações > "Integrações".
3. Objetivo: alertar que uma integração aponta para etapa inexistente [DOC].
4. Problema que resolve: leads de integração caindo em lugar errado.
5. Funcionamento: aviso na parte inferior da tela; persiste a cada alteração na origem até a integração ser corrigida. Correção: engrenagem da origem > aba "Integrações" > três pontos > "Editar" > passo 4 "etapa para criação" > "Atualizar" [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: nova etapa de criação.
8. Regras de negócio: enquanto não corrigido, negócios que iriam para a etapa excluída caem na etapa "Base" (primeira) [DOC].
9. Dependências: integrações da origem.
10. Integrações: qualquer integração com "etapa para criação" (passo 4 do assistente) [DOC].
11. Exceções: não documentadas.
12. Limitações: não documentadas.
13. Evidências: texto, vídeo IO3vzkrNJ7w.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/10383780-aviso-relacionado-a-exclusao-de-etapa-com-integracao (2025-01-27).
15. Aplicação no Studio Gestão: fallback para a primeira etapa quando o formulário do site aponta para etapa removida, com alerta ao gestor.
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-013 Pipeline da origem (Kanban) e card do negócio
1. Nome: Tour pela origem (pipeline, contadores, ações rápidas).
2. Módulo: Negócios > origem.
3. Objetivo: acompanhar negócios por etapa e agir direto do card [DOC].
4. Problema que resolve: visão de gargalos e execução rápida.
5. Funcionamento [DOC]: filtros (campo de busca por nome, telefone ou e-mail; data de criação; campos; tag com/sem; dono; status aberto/perdido/ganho; mais filtros: quantidade de atividades executadas na etapa atual e quantidade de dias parado na etapa atual). Quantidade de negócios e valor negociado por etapa conforme filtros. Ícones à direita: atualização instantânea, exportação de dados, configuração da origem, Help Center. Ações rápidas no card: ligação (widget à esquerda), WhatsApp (abre Chat Pop Up), e-mail (assunto e conteúdo), alteração de dono. Abaixo do avatar: número de atividades na etapa, última atualização (campos, etapa, atividades), tempo na etapa, tempo na origem. Card novo (2026) mostra empresa na linha das tags, valor ao lado das ações, coluna e card mais largos e Preview de Atendimento [DOC: 13868979].
6. Fluxo operacional: Negócios > escolher origem > filtrar > agir no card [DOC].
7. Dados necessários: negócios, valores, atividades.
8. Regras de negócio: ordenação: mais acima = mais recente criação ou atualização [DOC: 10514043].
9. Dependências: telefonia VOIP com saldo, WhatsApp conectado, e-mail conectado [INF; artigo 9741298 cita "adicionar saldo para ligar"].
10. Integrações: VOIP, WhatsApp, e-mail.
11. Exceções: não documentadas.
12. Limitações: permissão de exportação pela origem não documentada (ver C).
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/5764258-tour-pela-origem (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/13868979-preview-de-atendimento-visualize-as-ultimas-mensagens-direto-no-card-do-negocio (2026-02-26).
15. Aplicação no Studio Gestão: Kanban de noivas com "tempo na etapa" e "dias parada" para cobrar retorno de orçamento; valor total por etapa = previsão de faturamento de pacotes.
16. Complexidade: média.
17. Confiança: alta.

#### CRM-014 Alerta visual de tempo na etapa
1. Nome: Alerta de tempo na etapa.
2. Módulo: Negócios > origem > engrenagem.
3. Objetivo: destacar no Kanban negócios parados além de limites [DOC].
4. Problema que resolve: leads esfriando sem ninguém perceber.
5. Funcionamento: "Alerta de tempo na etapa" > "+ Definir regra geral" (campos "Atenção" e "Crítico") > opcional "+ Adicionar etapa" em "Exceções por etapa" > "Salvar". Unidades: minutos, horas ou dias por limite [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: limites por etapa.
8. Regras de negócio: Crítico precisa ser maior que Atenção [DOC]; pode usar só regra geral, só exceções, ou ambos [DOC]; etapa sem regra não recebe marcação [DOC]. Base de cálculo: tempo parado na etapa [DOC]; se "parado" zera com atividade ou só com mudança de etapa: não documentado.
9. Dependências: pipeline.
10. Integrações: nenhuma.
11. Exceções: não documentadas.
12. Limitações: só visual; não dispara automação [INF pelo texto].
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15181526-como-configurar-alerta-visual-de-tempo-nas-etapas-de-negocios (2026-05-25).
15. Aplicação no Studio Gestão: "Orçamento enviado" atenção 24 h, crítico 72 h; "Novo lead Instagram" atenção 15 min, crítico 1 h.
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-015 Preview de Atendimento no card
1. Nome: Preview de Atendimento.
2. Módulo: Negócios (card no pipeline).
3. Objetivo: ver última mensagem sem abrir o chat [DOC].
4. Problema que resolve: priorizar leads com mensagem não respondida.
5. Funcionamento: mostra última mensagem enviada/recebida, status entregue/lida/não lida, pendência de resposta, canal (WhatsApp, WhatsApp Official, Instagram), horário, foto do atendente. Hover no ícone do dispositivo mostra qual dispositivo recebeu; hover no texto mostra a mensagem completa. Clique abre chat pop-up [DOC].
6. Fluxo operacional: automático no card [DOC].
7. Dados necessários: chats do contato.
8. Regras de negócio: usa o chat mais recente ao qual o usuário tem acesso; sem acesso a nenhum chat, mostra mensagem específica (texto só em imagem) [DOC]. Sem chat: componente não aparece, ícone de chat continua [DOC].
9. Dependências: módulo de atendimento e permissões de chat.
10. Integrações: WhatsApp, WhatsApp Official, Instagram.
11. Exceções: ver regras.
12. Limitações: não documentadas.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/13868979-preview-de-atendimento-visualize-as-ultimas-mensagens-direto-no-card-do-negocio (2026-02-26).
15. Aplicação no Studio Gestão: no Kanban de noivas, destacar quem mandou mensagem e espera resposta da maquiadora.
16. Complexidade: média (agregação por permissão de chat).
17. Confiança: alta.

#### CRM-016 Próximo negócio (avanço sequencial entre negócios)
1. Nome: Próximo negócio.
2. Módulo: Negócios, Atendimento, Chat pop-up, Visão Única.
3. Objetivo: avançar/retornar entre negócios respeitando origem, etapa e filtros [DOC].
4. Problema que resolve: voltar à lista a cada lead.
5. Funcionamento [DOC]: botões avançar/retornar; retornar desabilitado no primeiro, avançar no último; prévia do próximo negócio; ambos desabilitados com tooltip se não houver negócios. Em Negócios: segue filtros da pipeline (dono, status, tags), não os filtros globais da origem; etapa exibida é a atual do negócio; mudar origem/etapa reinicia no primeiro da fila. No Atendimento: sem chat selecionado, Origem e Etapa vazios e ação bloqueada com aviso; origem/etapa definidas pelo primeiro chat com negócio e não mudam ao trocar de chat; via negócio, preenche com o negócio; via contato, com o negócio mais recente; filtros padrão Dono = usuário logado e Status = Aberto; contador de filtros ativos; Tags com E/OU; posição definida na primeira abertura de chat com negócio; chat pode ficar "pinado em verde" se o próximo estiver em outra origem. Chat pop-up: origem/etapa do último negócio do chat. Visão Única: mesmas regras da pipeline.
6. Fluxo operacional: setas no canto superior direito do negócio [DOC: 9741298].
7. Dados necessários: fila filtrada.
8. Regras de negócio: ver acima.
9. Dependências: filtros.
10. Integrações: nenhuma.
11. Exceções: ver acima.
12. Limitações: não documentadas.
13. Evidências: texto, vídeo f8Gf4aWGKog.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/13402079-como-funciona-a-navegacao-de-proximo-negocio-na-clint (2026-01-27); https://ajuda.clint.digital/pt-BR/articles/9741298-como-funciona-um-negocio (2026-07-01).
15. Aplicação no Studio Gestão: modo "fila de follow-up" para a recepcionista percorrer todas as noivas com orçamento pendente.
16. Complexidade: média.
17. Confiança: alta.

### Bloco 3. Negócios

#### CRM-017 Criar negócio manualmente
1. Nome: Adicionar negócio.
2. Módulo: Negócios.
3. Objetivo: criar card de oportunidade [DOC].
4. Problema que resolve: lead que chegou fora das integrações.
5. Funcionamento: "Adicionar negócio" na página inicial; ou "Novo+" ao lado do avatar > "Novo negócio"; ou direto em uma etapa; ou "+ Negócio" no canto superior direito. Campos: origem, etapa, dono, valor, nome/e-mail, telefone, organização [DOC].
6. Fluxo operacional: como acima > "Adicionar negócio" [DOC].
7. Dados necessários: origem, etapa, nome ou e-mail; opcionais dono, valor, telefone, organização.
8. Regras de negócio: card aparece na etapa escolhida [DOC].
9. Dependências: origem com etapas.
10. Integrações: nenhuma.
11. Exceções: não documentadas.
12. Limitações: não documentadas.
13. Evidências: texto, vídeo 1aAblen-Q58.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/4886908-como-adicionar-negocios-manualmente-na-clint (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/9741298-como-funciona-um-negocio (2026-07-01).
15. Aplicação no Studio Gestão: cadastro rápido de noiva que ligou ou veio ao estúdio.
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-018 Estrutura do negócio (abas e atalhos)
1. Nome: Card do negócio por dentro.
2. Módulo: Negócios.
3. Objetivo: centralizar dados e ações do lead [DOC].
4. Problema que resolve: dados dispersos.
5. Funcionamento: abas Atividades (cadência com script), Contato, Empresa (B2B: nome, CNPJ, nº de funcionários), Negócio (valor e dados de integração; valor preenchido automaticamente por checkout), Histórico; aba Arquivos (CRM-050). Atalhos: VOIP, chat do Atendimento, e-mail, agendamento, lembrete, nota. Agendamentos Google Calendar e Microsoft aceitam durações acima de 60 minutos (ex.: 1h15, 1h30). Mover etapa clicando na "bolinha" da etapa > imagem do perfil > confirmar "Tem certeza que deseja avançar para esta etapa?" [DOC].
6. Fluxo operacional: abrir card > abas/atalhos [DOC].
7. Dados necessários: contato, empresa, valor.
8. Regras de negócio: histórico registra etapas, status, atualizações, ligações VOIP, notas, mudanças de campos, tags e Instagram, com data, hora e origem; edições em sequência são agrupadas [DOC].
9. Dependências: VOIP com saldo, agenda Google/Microsoft.
10. Integrações: Google Calendar, Microsoft, VOIP, checkout.
11. Exceções: não documentadas.
12. Limitações: não documentadas.
13. Evidências: texto, vídeo PKF_lnHaBAY.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/9741298-como-funciona-um-negocio (2026-07-01).
15. Aplicação no Studio Gestão: aba "Evento" (data do casamento, local, horário, número de madrinhas) no lugar de "Empresa"; agendamento de prova com duração 1h30.
16. Complexidade: média.
17. Confiança: alta.

#### CRM-019 Mover negócio de etapa ou de origem
1. Nome: Movimentação de negócio.
2. Módulo: Negócios.
3. Objetivo: avançar/retroceder etapa e trocar origem [DOC].
4. Problema que resolve: refletir o andamento.
5. Funcionamento: arrastar no pipeline (qualquer etapa); abrir negócio > clicar etapa > ícone abaixo > confirmar; concluir atividade de outra etapa move o negócio; trocar origem pelo campo "origem" do card; em massa (CRM-024) [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: etapa/origem destino.
8. Regras de negócio: clicar na etapa só mostra as atividades; sem confirmação não move [DOC]. Campos obrigatórios por etapa podem bloquear o movimento (CRM-022) [DOC].
9. Dependências: CRM-022.
10. Integrações: não documentado.
11. Exceções: Visão Única só permite etapas da origem do negócio [DOC].
12. Limitações: não documentadas.
13. Evidências: texto, vídeo LOlEBiZ8gTY.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/4891377-como-alterar-negocios-de-etapa-ou-de-origem (2025-05-09).
15. Aplicação no Studio Gestão: mover noiva de "Prova agendada" para "Contrato assinado" ao concluir a atividade de prova.
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-020 Status do negócio
1. Nome: Status Aberto / Ganho / Perdido.
2. Módulo: Negócios.
3. Objetivo: marcar resultado [DOC].
4. Problema que resolve: separar em andamento de encerrados.
5. Funcionamento: no card, lado direito, escolher status. ABERTO (em andamento), GANHO (fechamento; "finalizaram a compra e efetuaram o pagamento"), PERDIDO (encerrado; escolher motivo de perda) [DOC].
6. Fluxo operacional: abrir card > status [DOC].
7. Dados necessários: motivo de perda quando Perdido.
8. Regras de negócio: atribuição de ganho pode restringir "Ganho" a administradores e definir a quem o ganho é creditado (CRM-028) [DOC]. Campos obrigatórios podem ser exigidos ao marcar Perdido (CRM-022) [DOC]. Notificação de mudança de status por origem (CRM-034) [DOC].
9. Dependências: CRM-021.
10. Integrações: checkout define status/valor automaticamente [INF parcial; o artigo só confirma valor].
11. Exceções: não documentadas.
12. Limitações: não documentadas.
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/4891402-como-alterar-o-status-de-um-negocio (2024-09-11); https://ajuda.clint.digital/pt-BR/articles/9741298-como-funciona-um-negocio (2026-07-01).
15. Aplicação no Studio Gestão: Ganho = contrato assinado e sinal pago; Perdido com motivo obrigatório.
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-021 Motivos de perda
1. Nome: Motivos de perda (padrão da conta e por origem).
2. Módulo: Conta > Configurações gerais; Origem > Configurações > Geral.
3. Objetivo: registrar por que negócios foram perdidos [DOC].
4. Problema que resolve: entender falhas e melhorar taxa de conversão [DOC].
5. Funcionamento: padrão em "Mais > Conta > Configurações gerais > Motivos de Perda" define motivos criados por padrão em novas origens > "Salvar". Por origem: engrenagem > aba "Geral" > "Motivo de perda" > excluir ou "Adicionar motivo de perda" > "Salvar". No negócio, motivo só aparece com status Perdido; vai ao histórico [DOC]. Em massa: ao mudar para Perdido, escolhe motivo [DOC: 5705212].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: lista de motivos.
8. Regras de negócio: lista padrão vale para origens criadas depois [DOC]; cada origem tem lista própria [DOC]. A Clint "disponibiliza alguns motivos" prontos, não listados em texto [NV].
9. Dependências: status Perdido.
10. Integrações: não documentado.
11. Exceções: não documentadas.
12. Limitações: se o motivo é obrigatório ao perder: só via campos obrigatórios [INF].
13. Evidências: texto, vídeo HjWs8qBK7mg.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/5599489-como-configurar-os-seus-motivos-de-perda (2025-05-09).
15. Aplicação no Studio Gestão: motivos "Data indisponível", "Preço", "Fechou com outra maquiadora", "Desistiu do casamento", "Sem retorno", "Fora da área de atendimento".
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-022 Campos obrigatórios por origem
1. Nome: Campos obrigatórios por origem.
2. Módulo: Origem > Configurações > "Campos Obrigatórios".
3. Objetivo: garantir preenchimento ao mover para etapas ou marcar status [DOC].
4. Problema que resolve: pipeline com dados incompletos.
5. Funcionamento: "Adicionar Campo Obrigatório" > campo > quando: etapas específicas, status específico, ou ambos > "Salvar". Ao arrastar para etapa, modal pede o campo; "Salvar e mover" ou "Cancelar" (fica na etapa). Pendentes aparecem com ícone vermelho nos detalhes. Ao marcar "Perdido", modal de preenchimento [DOC].
6. Fluxo operacional: três pontos da origem > "Configurações" > "Campos Obrigatórios" [DOC].
7. Dados necessários: campo, etapas, status.
8. Regras de negócio: vale para campos texto, número, data e status "Perdido" nesta versão [DOC]; campos de integrações de checkout (ex.: Hotmart) podem ser obrigatórios, listados por integração [DOC]; configuração individual por origem [DOC]; campo obrigatório não pode ser excluído (bloqueio com aviso) [DOC].
9. Dependências: campos personalizados.
10. Integrações: checkout.
11. Exceções: Ganho não citado como status configurável [DOC por omissão].
12. Limitações: tipos aceitos limitados a texto, número, data [DOC].
13. Evidências: texto, vídeo vpK0BPEt-wg.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/14659449-campos-obrigatorios-por-origem (2026-04-17).
15. Aplicação no Studio Gestão: exigir "Data do casamento" e "Local" antes de "Orçamento enviado"; exigir "Valor do pacote" antes de "Contrato"; exigir motivo ao perder.
16. Complexidade: média.
17. Confiança: alta.

#### CRM-023 Excluir negócio ou contato
1. Nome: Exclusão de negócio/contato.
2. Módulo: Negócios; Contatos.
3. Objetivo: remover registros [DOC].
4. Problema que resolve: base suja.
5. Funcionamento: negócio: lixeira no pipeline ou três pontos no card > "Excluir" > confirmar. Contato: caixa de seleção ou três pontos > "Excluir" [DOC]. Contato também pode ser excluído na troca de telefone (CRM-039) [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: nenhum.
8. Regras de negócio: se contato excluído for adicionado de novo, o histórico anterior, inclusive o registro da exclusão, permanece [DOC]. Logo, exclusão de contato não é física [INF].
9. Dependências: nenhuma.
10. Integrações: não documentado.
11. Exceções: não documentadas.
12. Limitações: permissão exigida para excluir não documentada aqui.
13. Evidências: texto, vídeo AymMdg87DXA.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/4891422-como-excluir-um-negocio-ou-contato (2025-05-09).
15. Aplicação no Studio Gestão: exclusão lógica com histórico preservado (LGPD exige também opção de anonimização real).
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-024 Ações em massa em negócios
1. Nome: Ação em massa nos negócios.
2. Módulo: Negócios > origem.
3. Objetivo: alterar muitos negócios de uma vez [DOC].
4. Problema que resolve: trabalho repetitivo.
5. Funcionamento: três pontos da etapa > "Selecionar todos" ou escolher quantidade; ações: Alterar Etapa ("Mover"), Dono, Status (com motivo se Perdido), Origem e etapa, Tags incluir/remover, Excluir (último ícone); "X" cancela [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: seleção e destino.
8. Regras de negócio: disponível para quem tem "permissão ações em massa em negócio" ou administradores [DOC].
9. Dependências: permissões.
10. Integrações: nenhuma.
11. Exceções: não documentadas.
12. Limitações: quantidade máxima por ação não documentada.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/5705212-como-realizar-acao-em-massa-nos-negocios (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/4891377-como-alterar-negocios-de-etapa-ou-de-origem (2025-05-09).
15. Aplicação no Studio Gestão: marcar como perdidas todas as noivas de 2025 sem resposta; mover inscritas para "Turma confirmada".
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-025 Notas no negócio
1. Nome: Notas.
2. Módulo: Negócios (ícones de ação rápida) e Histórico.
3. Objetivo: registrar informações de ligações e negociação [DOC].
4. Problema que resolve: perda de contexto entre pessoas da equipe.
5. Funcionamento: "Nova nota" > texto com barra de formatação > "Salvar". Ver em Histórico > "Ver nota"; filtro de notas. Campo do tipo Texto Rico pode virar nota: abrir edição > "nova nota" [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: texto.
8. Regras de negócio: conteúdo da nota só pode ser editado ou excluído por administradores [DOC].
9. Dependências: histórico.
10. Integrações: nenhuma.
11. Exceções: não documentadas.
12. Limitações: anexos em nota não documentados.
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/7967746-como-adicionar-notas-nos-negocios (2024-09-12).
15. Aplicação no Studio Gestão: notas de preferência de maquiagem (pele, alergias, referências), protegidas contra edição por profissionais.
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-026 Lembretes (Google/Microsoft)
1. Nome: Lembretes.
2. Módulo: Negócios (card).
3. Objetivo: lembrar follow-ups na agenda do usuário [DOC].
4. Problema que resolve: esquecer retorno ao cliente.
5. Funcionamento: "Lembretes" no card > escolher agenda > data, hora; título e descrição pré-preenchidos editáveis. O evento na agenda traz link do negócio e WhatsApp do contato; também fica no negócio [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: agenda conectada, data, hora.
8. Regras de negócio: requer conexão com Google ou Microsoft e permissão de agenda e e-mail [DOC]. Notificação no computador depende de configuração do navegador/agenda [DOC].
9. Dependências: conexão Google/Microsoft.
10. Integrações: Google Calendar, Outlook Calendar.
11. Exceções: não documentadas.
12. Limitações: sem lembrete interno sem agenda externa [INF].
13. Evidências: texto, vídeo QYP6exsQwas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/5746309-como-criar-um-lembrete (2026-06-09).
15. Aplicação no Studio Gestão: lembrete "ligar para noiva 60 dias antes do casamento" na agenda da maquiadora com link do WhatsApp.
16. Complexidade: média (OAuth de agenda).
17. Confiança: alta.

#### CRM-027 Agendar reunião em outra agenda
1. Nome: Agendamento em agenda de terceiros.
2. Módulo: Negócios > Atividades > etapa "Reunião" > "Agendamento de reunião".
3. Objetivo: marcar reunião na agenda de outra pessoa [DOC].
4. Problema que resolve: SDR marcando para closer.
5. Funcionamento: no Google Agenda da conta vinculada, "Outras agendas" > "+" > "Inscreve-se na agenda" > e-mail; depois, na Clint, atividade "Agendamento de reunião" [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: acesso à agenda alheia.
8. Regras de negócio: depende de permissão no Google [DOC].
9. Dependências: Google conectado.
10. Integrações: Google Calendar.
11. Exceções: Microsoft não citado neste artigo.
12. Limitações: não documentadas.
13. Evidências: texto, vídeos E5sm_w_8HKc e xduIzu5zqJU.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8194863-como-agendar-reuniao-em-outra-agenda (2024-09-12).
15. Aplicação no Studio Gestão: recepção agenda prova direto na agenda de cada maquiadora; no Studio Gestão deve ser agenda interna por profissional, não dependente do Google.
16. Complexidade: média.
17. Confiança: média (passo na Clint só em vídeo).

#### CRM-028 Atribuição de ganho automática
1. Nome: Atribuição de ganho.
2. Módulo: Origem > Configurações > "Atribuição de ganho".
3. Objetivo: definir quando o crédito da venda vai para o dono [DOC].
4. Problema que resolve: medir desempenho individual com critério justo [DOC].
5. Funcionamento: opção de limitar a alteração para status Ganho a administradores (demais veem mensagem); "Nova condição": adição de tags e/ou atividades concluídas (ex.: mínimo 2 atividades WhatsApp e 1 ligação); escolher se condições valem juntas ou basta uma > "Salvar". Ao mudar status, o dono recebe o ganho se cumpriu [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: condições.
8. Regras de negócio: se o dono não cumpre, o ganho não é atribuído a nenhum usuário [DOC]. Data, hora e usuário do ganho só podem ser alterados por administradores [DOC]. Afeta indicadores de desempenho por vendedor [DOC].
9. Dependências: atividades, tags, status.
10. Integrações: checkout muda status [INF].
11. Exceções: ver acima.
12. Limitações: configuração por origem [DOC].
13. Evidências: texto, captura da mensagem.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/7970909-como-funciona-a-atribuicao-de-ganho-automatica-para-um-dono-de-negocio (2026-09-16).
15. Aplicação no Studio Gestão: comissão de vendedora só se ela fez ao menos 1 contato de WhatsApp e agendou prova; base para cálculo de comissão.
16. Complexidade: média.
17. Confiança: alta.

### Bloco 4. Responsáveis, distribuição, permissões e notificações

#### CRM-029 Dono do negócio (manual)
1. Nome: Adicionar/alterar dono.
2. Módulo: Negócios.
3. Objetivo: definir responsável [DOC].
4. Problema que resolve: falta de responsável pelo lead.
5. Funcionamento: no card, canto superior direito, "Adicionar dono"; ou direto no funil (ícone de dono); concluir atividade atribui dono automaticamente [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: usuário.
8. Regras de negócio: "Cada card de negócio deve ter um responsável" [DOC: 9741298], porém filtros "sem dono" existem (ver C).
9. Dependências: usuários.
10. Integrações: nenhuma.
11. Exceções: ver CRM-030.
12. Limitações: um único dono por negócio [INF].
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/4891374-como-adicionar-um-dono-ao-negocio (2024-09-12); https://ajuda.clint.digital/pt-BR/articles/5764258-tour-pela-origem (2026-09-16).
15. Aplicação no Studio Gestão: dono = vendedora/consultora; profissional executora fica em outro campo (agenda).
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-030 Regras de dono do negócio (macro)
1. Nome: Regras de dono do negócio.
2. Módulo: Conta > Configurações gerais > "Regras de dono do negócio".
3. Objetivo: manter o mesmo dono para negócios do mesmo contato em grupos diferentes [DOC].
4. Problema que resolve: cliente atendido por várias pessoas.
5. Funcionamento: opções "Todos os grupos", "Selecionar grupos", "Nenhuma configuração". Com as duas primeiras, contato que já tem dono em outro negócio recebe esse dono automaticamente no novo negócio vindo de integrações. "Nenhuma configuração": prevalece a configuração de donos do grupo [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: grupos.
8. Regras de negócio: configurações macro sobrepõem as específicas [DOC]. Não se aplicam a origens de compras aprovadas e assinaturas ativas (negócio entra sem dono) [DOC]. Em agrupadores com checkout, a regra "Contatos que já possuem um dono em outro negócio nas origens do grupo, receberão o dono automaticamente" prevalece sobre a distribuição da origem [DOC: 8113895].
9. Dependências: CRM-031.
10. Integrações: aplica-se a negócios vindos de integrações [DOC].
11. Exceções: compras aprovadas e assinaturas ativas.
12. Limitações: não documentadas.
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/7897396-regras-de-dono-do-negocio (2024-09-12); https://ajuda.clint.digital/pt-BR/articles/8113895-distribuicao-de-dono-automatica (2026-09-16).
15. Aplicação no Studio Gestão: noiva que volta para comprar pacote de madrinhas fica com a mesma consultora.
16. Complexidade: média.
17. Confiança: alta.

#### CRM-031 Distribuição de dono automática (rodízio por percentual)
1. Nome: Distribuição de dono.
2. Módulo: Origem > Configurações > "Distribuição de dono".
3. Objetivo: dividir leads de forma equilibrada entre a equipe [DOC].
4. Problema que resolve: sobrecarga e desequilíbrio; ajuda a ver quem tem menor tempo de resposta [DOC].
5. Funcionamento: selecionar usuários; percentuais distribuídos automaticamente em partes iguais ou personalizados somando 100% > salvar. Contador de negócios por usuário ("Esse é o contador atual de negócios recebidos pela distribuição automática para cada usuário nesta origem."). "Resetar distribuição" > salvar zera. Ao adicionar usuário, opção "Zerar a contagem de negócios" [DOC].
6. Fluxo operacional: três pontos da origem > "Configurações" > "Distribuição de dono" [DOC].
7. Dados necessários: usuários e percentuais.
8. Regras de negócio [DOC]: só administradores veem/configuram; por origem; não se aplica a importações manuais (definir dono em coluna da planilha); contador só conta negócios que chegam de forma automática (não manuais nem importados); excluir ou mover negócio não altera o contador; adicionar usuário não reseta sozinho; reset é irreversível; regra de dono do grupo com checkout prevalece. Algoritmo exato (round-robin ponderado ou sorteio): não documentado; o contador sugere compensação por déficit em relação ao percentual [INF].
9. Dependências: CRM-030.
10. Integrações: aplica-se a negócios de integrações [INF pelo "chegam de forma automática"].
11. Exceções: ver regras.
12. Limitações: perfil administrador [DOC].
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8113895-distribuicao-de-dono-automatica (2026-09-16).
15. Aplicação no Studio Gestão: leads de noivas do Instagram divididos 50/30/20 entre consultoras; considerar disponibilidade de agenda da profissional como critério extra.
16. Complexidade: média.
17. Confiança: alta.

#### CRM-032 Distribuição manual em massa de dono
1. Nome: Ação em massa de dono para leads já cadastrados.
2. Módulo: Origem.
3. Objetivo: distribuir negócios existentes manualmente [DOC].
4. Problema que resolve: base antiga sem dono.
5. Funcionamento: selecionar quantidade para o primeiro usuário > escolher dono > filtrar "sem dono" > repetir [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: quantidades.
8. Regras de negócio: depende de permissão de ação em massa [INF via CRM-024].
9. Dependências: CRM-024.
10. Integrações: nenhuma.
11. Exceções: não documentadas.
12. Limitações: processo manual.
13. Evidências: texto curto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/9548970-acao-em-massa-de-dono-para-leads-ja-cadastrados-na-origem (2024-09-12).
15. Aplicação no Studio Gestão: redistribuir carteira quando uma consultora sai.
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-033 Permissão de usuários por origem
1. Nome: Permissão de usuários na origem.
2. Módulo: Origem > Configurações > Geral > "Permissão de usuários".
3. Objetivo: restringir quem vê a origem [DOC].
4. Problema que resolve: segurança e privacidade [DOC].
5. Funcionamento: escolher usuários > "Salvar" [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: usuários.
8. Regras de negócio: só administrador define [DOC]; só os selecionados veem; nenhum selecionado = sem restrição [DOC]. Visão Única respeita estas permissões e a permissão de ver negócios dos quais não é dono [DOC: 10514043].
9. Dependências: perfis de usuário (admin x comum).
10. Integrações: nenhuma.
11. Exceções: ver regra de lista vazia.
12. Limitações: permissão por grupo de usuários citada na Visão Única [DOC] mas não detalhada.
13. Evidências: texto, vídeo l_KE6n6PNeI.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8114083-permissao-de-usuarios-por-origem (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/10514043-como-funciona-a-visao-unica-de-origens (2025-02-28).
15. Aplicação no Studio Gestão: professoras veem só funis de cursos; maquiadoras veem só suas noivas.
16. Complexidade: média.
17. Confiança: alta.

#### CRM-034 Notificações de novo negócio, mudança de status e mensagens
1. Nome: Notificações.
2. Módulo: Origem > Configurações > Geral > "Notificações"; Atendimento > Configurações > "Notificações".
3. Objetivo: avisar por e-mail entrada de leads e mudança de status; alerta sonoro de mensagens [DOC].
4. Problema que resolve: tempo de resposta alto [DOC].
5. Funcionamento: "Notificação de novo negócio": usuários; "Notificação de mudança de status": status e usuários > "Salvar". Mensagens: Atendimento > engrenagem > "Notificações" > ativar [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: usuários, status.
8. Regras de negócio: por origem [DOC]; e-mail para novo negócio [DOC]; canal da notificação de status não explicitado [NV].
9. Dependências: e-mail dos usuários.
10. Integrações: nenhuma.
11. Exceções: não documentadas.
12. Limitações: não documentadas.
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8114108-como-ativar-as-notificacoes-na-clint (2026-09-16).
15. Aplicação no Studio Gestão: avisar a dona do estúdio quando um negócio de mentoria vira Ganho; avisar a consultora de nova noiva.
16. Complexidade: baixa.
17. Confiança: alta.

### Bloco 5. Contatos

#### CRM-035 Contato x Negócio e múltiplos negócios por contato
1. Nome: Modelo contato/negócio.
2. Módulo: Contatos e Negócios.
3. Objetivo: separar dados da pessoa dos processos comerciais [DOC].
4. Problema que resolve: uma pessoa em vários processos de compra.
5. Funcionamento: Contato = cadastro de pessoa, ativo ou não, em origem ou não; Negócio = contato cadastrado em uma origem, como cartão, vinculado a produto/ação; um contato pode ter vários negócios, inclusive em andamento simultâneo em etapas diferentes [DOC].
6. Fluxo operacional: investigar duplicados: contato no módulo "Contatos" ou aba "Histórico" do negócio > filtro "Negócio criado" [DOC].
7. Dados necessários: não se aplica.
8. Regras de negócio: múltiplos negócios surgem de integrações (Webhook, Hotmart), criação manual via WhatsApp, importações em massa, automações [DOC]. Registros de histórico: "Novo negócio criado via Webhook"; "Novo negócio criado: entrou na etapa [Nome da etapa] por importação"; "Novo negócio criado: entrou na etapa [Nome da etapa] via atendimento WhatsApp [Nome do dispositivo]"; sem nome de responsável = criação automática por integração [DOC]. Para ter um negócio ativo por contato, revisar condições de automação, fluxos manuais e integrações; não há trava nativa documentada [DOC/INF].
9. Dependências: automações, integrações.
10. Integrações: Webhook, Hotmart.
11. Exceções: ver acima.
12. Limitações: não há configuração "um negócio aberto por contato" documentada [INF].
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8092285-entenda-a-diferenca-de-contato-e-negocio (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/11334931-por-que-um-contato-pode-ter-mais-de-um-negocio-em-andamento-na-clint (2025-05-09).
15. Aplicação no Studio Gestão: mesma cliente pode ser noiva (negócio "Casamento"), depois aluna (negócio "Curso") e depois mentorada. Útil ter opção de bloquear segundo negócio aberto no mesmo funil.
16. Complexidade: média.
17. Confiança: alta.

#### CRM-036 Módulo de Contatos (listagem)
1. Nome: Módulo de Contatos.
2. Módulo: Contatos.
3. Objetivo: gerir toda a base, filtrar e segmentar [DOC].
4. Problema que resolve: base sem visão.
5. Funcionamento: listagem com negócios vinculados; "Ver x negócio(s)" mostra cada negócio com origem, status, valor, tempo do negócio, atalho para o negócio e exclusão; acesso ao histórico do contato [DOC]. Aviso de duplicados com contagem (CRM-043) [DOC].
6. Fluxo operacional: barra superior "Contatos" [DOC].
7. Dados necessários: contatos.
8. Regras de negócio: contato pode ter 0, 1 ou mais negócios [DOC].
9. Dependências: nenhuma.
10. Integrações: nenhuma.
11. Exceções: não documentadas.
12. Limitações: paginação e limites não documentados.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/5945703-modulo-de-contatos-visao-geral (2026-09-16).
15. Aplicação no Studio Gestão: ficha única da cliente com todos os serviços já contratados.
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-037 Adicionar e editar contato; adicionar negócio a contato existente
1. Nome: Cadastro/edição de contato.
2. Módulo: Contatos.
3. Objetivo: criar e manter dados de contato [DOC].
4. Problema que resolve: base desatualizada.
5. Funcionamento: "+ Novo Contato" > dados > opcional criar oportunidade (origem, etapa) > "Adicionar Contato". Editar: clicar no nome ou três pontos > "Editar"; adicionar grupos e campos e novo negócio. Contato sem negócio: "Adicionar negócio" > origem, etapa, dono, valor, organização > "Adicionar negócio" [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: nome/telefone/e-mail.
8. Regras de negócio: não documentadas além do fluxo.
9. Dependências: origens.
10. Integrações: nenhuma.
11. Exceções: não documentadas.
12. Limitações: não documentadas.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/5949249-como-adicionar-um-contato-manualmente-na-clint (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/5949245-como-editar-um-contato (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/5949251-como-adicionar-negocio-a-um-contato-existente (2024-09-12).
15. Aplicação no Studio Gestão: cadastro da madrinha com criação opcional do negócio "Madrinha" vinculado ao casamento.
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-038 Alterar e-mail e organização do contato
1. Nome: Substituição de e-mail/organização.
2. Módulo: Contatos/Negócios.
3. Objetivo: trocar e-mail ou organização com busca em registros existentes [DOC].
4. Problema que resolve: duplicidade ao corrigir dados.
5. Funcionamento: ao alterar e-mail, o sistema busca contatos existentes e permite selecionar esse e-mail; substituindo, todos os dados de contato e organização são trocados pelos do contato existente. Organização: busca organizações; "Substituir" ou "Salvar" se não existir [DOC].
6. Fluxo operacional: editar campo e-mail/organização [DOC].
7. Dados necessários: e-mail/organização.
8. Regras de negócio: e-mail é "um dos validadores" (chave de identidade) da Clint [DOC]; substituir e-mail sobrescreve todos os dados da aba contato; se não for o desejado, adicionar outro e-mail [DOC] (implica suporte a mais de um e-mail [INF]).
9. Dependências: deduplicação.
10. Integrações: nenhuma.
11. Exceções: não documentadas.
12. Limitações: não documentadas.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/5679776-como-alterar-o-e-mail-do-contato (2024-09-12); https://ajuda.clint.digital/pt-BR/articles/5682902-como-alterar-os-dados-da-organizacao (2024-09-12).
15. Aplicação no Studio Gestão: organização = assessoria/cerimonial parceiro; vincular noivas indicadas por cerimonialista.
16. Complexidade: média.
17. Confiança: média (texto curto, comportamento ambíguo).

#### CRM-039 Alterar telefone do contato (com conversas existentes)
1. Nome: Troca de telefone.
2. Módulo: Contatos.
3. Objetivo: atualizar telefone preservando ou descartando histórico de WhatsApp [DOC].
4. Problema que resolve: telefone é chave do chat; troca afeta atendimento.
5. Funcionamento: editar o campo e salvar. Se já houve conversa no WhatsApp, aviso > "continuar" > opções: 1 "Criar negócio" (cria card em uma origem para arquivar informações do contato excluído, com histórico de atendimento e status); 2 "Inserir tag" (cria novo contato com tag de identificação); 3 "Excluir contato/atendimento" (exclui contato e todo histórico daquele número). Ignorar: novo contato separado com o número antigo, sem identificação [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: novo telefone.
8. Regras de negócio: ver opções [DOC]. Texto ambíguo sobre qual registro fica com o número antigo [NV].
9. Dependências: módulo Atendimento.
10. Integrações: WhatsApp.
11. Exceções: contato sem conversa: troca simples [DOC].
12. Limitações: não documentadas.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/9612709-como-alterar-o-telefone-do-contato (2024-07-15).
15. Aplicação no Studio Gestão: noiva que troca de número; manter histórico de conversas no novo cadastro.
16. Complexidade: média.
17. Confiança: média.

#### CRM-040 Filtros em contatos e em negócios
1. Nome: Filtros (campos, E/OU, tags, mais filtros).
2. Módulo: Contatos; Negócios.
3. Objetivo: segmentar base e pipeline [DOC].
4. Problema que resolve: encontrar grupos específicos.
5. Funcionamento [DOC]: Filtro de Campos por Contato, Negócio ou Empresa com operadores Contém, Não contém, Igual, Diferente, Está vazio, Não está vazio; para numéricos (em Negócios) ou campo Valor do negócio (em Contatos), Maior que e Menor que. E/OU entre valores. Tags com/sem e E/OU. Mais filtros: Motivo de perda, Data de criação (negócio criado no período), Negócio em origens, Com negócio em status, Com negócio em etapa, Com/Sem Dono do negócio, Com/Sem negócio, Com/Sem telefone (válido, internacional, com/sem), campanhas de SMS, campanhas de Voz.
6. Fluxo operacional: barra de filtros > "Mais filtros" [DOC].
7. Dados necessários: critérios.
8. Regras de negócio: ver acima.
9. Dependências: campos personalizados, tags.
10. Integrações: SMS e Mensagem de Voz (campanhas).
11. Exceções: não documentadas.
12. Limitações: filtros salvos/segmentos nomeados não documentados [INF: não existem nesses artigos].
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/13162835-filtros-em-contatos (2026-04-24); https://ajuda.clint.digital/pt-BR/articles/12881814-filtros-em-negocios (2026-04-24).
15. Aplicação no Studio Gestão: "noivas com casamento em junho, sem dono, com tag Indicação"; "alunas do curso básico sem negócio no avançado".
16. Complexidade: média.
17. Confiança: alta.

#### CRM-041 Filtro por origem e etapa em Contatos e Atendimento
1. Nome: Filtro de origens e etapas.
2. Módulo: Contatos; Atendimento.
3. Objetivo: filtrar contatos e chats por origem e etapa do negócio [DOC].
4. Problema que resolve: agir sobre uma etapa inteira fora do pipeline.
5. Funcionamento: Contatos > "Mais filtros" > "Com negócio em origens" e "Com negócio em etapa"; barra inferior com ações: criar negócio, adicionar tag, exportar, excluir. Atendimento: ícone de filtro > aba de negócios > origem e etapa; três pontos > selecionar todos os chats > alterar status, atendente, setor ou tag [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: origem, etapa.
8. Regras de negócio: etapa só depois de escolher a origem [DOC].
9. Dependências: CRM-040.
10. Integrações: nenhuma.
11. Exceções: não documentadas.
12. Limitações: não documentadas.
13. Evidências: texto, vídeo r-ilbQ-9IWQ.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/10374326-como-utilizar-o-filtro-de-origens-e-etapas-no-modulo-de-contatos-e-atendimento (2025-01-29).
15. Aplicação no Studio Gestão: selecionar todas as noivas em "Contrato assinado" e mudar setor do chat para "Produção".
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-042 Ações em massa em contatos
1. Nome: Ações em massa nos contatos.
2. Módulo: Contatos.
3. Objetivo: criar negócios, tags, exportar ou excluir em lote [DOC].
4. Problema que resolve: trabalho repetitivo.
5. Funcionamento: selecionar contatos > "Criar negócio" (origem e etapa > "Adicionar negócio"), "Tag" (incluir/remover; criar nova: nome > "Criar" > cor > "Salvar"), "Exportar", lixeira > "Sim" [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: seleção.
8. Regras de negócio: exportação só admin [DOC: 6863713].
9. Dependências: permissões.
10. Integrações: nenhuma.
11. Exceções: não documentadas.
12. Limitações: não documentadas.
13. Evidências: texto, vídeo eGULJymyMFk.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/5949255-como-realizar-acoes-em-massa-nos-contatos (2026-09-16).
15. Aplicação no Studio Gestão: criar negócio "Curso avançado" para todas as alunas do básico.
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-043 Mescla de contatos (deduplicação)
1. Nome: Mescla de contatos.
2. Módulo: Contatos (também nas atividades).
3. Objetivo: unir registros duplicados [DOC].
4. Problema que resolve: duplicidade após importações e integrações.
5. Funcionamento: na listagem aparece a quantidade de duplicados; clicar abre modal; mesclar um a um escolhendo quais dados manter, ou selecionar vários e escolher ordem de priorização: "Adicionados por último", "Adicionados primeiro", "Atualizados por último", "Atualizados primeiro" > "Mesclar contatos" [DOC]. Também é possível mesclar direto nas atividades [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: grupo de duplicados.
8. Regras de negócio: identificação de duplicado por e-mail ou telefone em comum (exemplos de importação A/B) [DOC]; na importação o sistema combina dados e prioriza o e-mail mais recente [DOC]. "Para que um novo campo chegue à Clint, ele precisa já existir previamente no sistema" [DOC]. Destino dos negócios dos contatos mesclados: não documentado.
9. Dependências: importação.
10. Integrações: nenhuma.
11. Exceções: não documentadas.
12. Limitações: reversão não documentada.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/6634184-como-fazer-a-mescla-de-contatos (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/9086391-como-limpar-dados-duplicados-na-origem (2024-06-03).
15. Aplicação no Studio Gestão: noiva cadastrada pelo Instagram (só nome) e depois pelo formulário (e-mail e telefone): mesclar mantendo dados mais recentes.
16. Complexidade: alta (regras de chave, priorização campo a campo, transferência de negócios e chats).
17. Confiança: alta.

#### CRM-044 Exportação de contatos e de negócios
1. Nome: Exportação.
2. Módulo: Contatos; Origem (ícone de exportação); Conta > Ações em segundo plano.
3. Objetivo: levar dados para outras ferramentas [DOC].
4. Problema que resolve: análises externas, backup.
5. Funcionamento: filtrar > selecionar > "Exportar" na barra inferior > arquivo .CSV. Se o pop-up for bloqueado: "Conta" > "Ações em segundo plano" > "Importação/Exportação" > aba "Contatos" > baixar. Tooltip mostra usuário, data, horário [DOC]. Origem tem ícone "Exportação de Dados" de todos os negócios [DOC: 5764258]. Charts exportam dados em CSV [DOC: 17152245].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: seleção.
8. Regras de negócio: só administradores exportam contatos [DOC]; processo assíncrono em segundo plano [INF pelo nome do menu].
9. Dependências: filtros.
10. Integrações: nenhuma.
11. Exceções: não documentadas.
12. Limitações: perfil admin; limite de linhas não documentado.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/6863713-como-fazer-exportacao-de-contatos (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/5764258-tour-pela-origem (2026-09-16).
15. Aplicação no Studio Gestão: exportar lista de alunas para certificado; registro de quem exportou (LGPD).
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-045 Importação de contatos (CSV)
1. Nome: Importar contatos.
2. Módulo: Contatos > "Novo Contato +" > "Importar Contatos".
3. Objetivo: subir base de leads/clientes [DOC].
4. Problema que resolve: migrar dados de outras ferramentas.
5. Funcionamento: "Importar agora" > arrastar CSV ou procurar (também Google Drive e link da web) > mapear colunas aos campos (criar campo com "+ Adicionar campo") > prévia > "Confirmar e Importar". Acompanhar em avatar > conta > "Importação/Exportação" e baixar de novo [DOC]. Arquivo modelo: base_exemplo.csv [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: CSV com pelo menos Nome, Telefone ou Email.
8. Regras de negócio [DOC]: sem nenhum desses três, contato não é importado. Mapear qualquer campo de organização torna "Nome da Empresa" obrigatório: mapeado e vazio = erro; não mapeado = não avança. Sem campos de organização, importa normalmente. Organização existente: atualizada com campos preenchidos e contato vinculado; organização anterior do contato não é alterada nem removida (só perde o vínculo). Organização inexistente: criada. Vários contatos com mesmo Nome da Empresa: uma única organização, priorizando campos não nulos. Dono e tags podem ir em colunas da planilha [DOC: 8113895 e 9548970 citam "Dono do negócio e Tags na importação"]. Distribuição automática não se aplica a importações [DOC].
9. Dependências: campos personalizados.
10. Integrações: Google Drive, link da web.
11. Exceções: linhas com erro listadas [DOC].
12. Limitações: formato CSV; tamanho máximo não documentado.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8456934-como-importar-contatos-na-clint (2026-03-03).
15. Aplicação no Studio Gestão: importar planilha histórica de noivas e alunas com tag "importação 2026-01".
16. Complexidade: média.
17. Confiança: alta.

#### CRM-046 Importar contatos para atualizar/criar negócios (procedimento)
1. Nome: Importação para atualizar negócios.
2. Módulo: Contatos.
3. Objetivo: incorporar base mista (novos e existentes) sem duplicar [DOC].
4. Problema que resolve: duplicidade em importações.
5. Funcionamento: formatar no Google Sheets, baixar CSV, importar com tag identificadora, filtrar pela tag + "Mais filtros" "Sem Negócio", selecionar todos e criar negócios na origem [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: CSV, tag.
8. Regras de negócio: implícito que a importação de contatos casa com existentes (por e-mail/telefone) [INF a partir de CRM-043].
9. Dependências: CRM-045, CRM-040, CRM-042.
10. Integrações: Google Sheets (manual).
11. Exceções: não documentadas.
12. Limitações: procedimento manual, não recurso.
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8601206-como-importar-contatos-para-atualizar-negocios (2025-04-17).
15. Aplicação no Studio Gestão: no Studio, oferecer importação com opção "criar negócio só para quem não tem negócio aberto nesta origem".
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-047 Limpar dados duplicados na origem (procedimento)
1. Nome: Limpeza de duplicados.
2. Módulo: Origem.
3. Objetivo: reimportar base sem duplicidade [DOC].
4. Problema que resolve: negócios duplicados na origem.
5. Funcionamento: mesclar contatos; exportar a pipeline; no Google Sheets "Dados" > "Limpeza de dados" > "Remover cópias" marcando só e-mail; salvar CSV; na Clint selecionar tudo e excluir; importar na etapa base [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: planilha.
8. Regras de negócio: deduplicação por e-mail [DOC].
9. Dependências: CRM-043, CRM-044.
10. Integrações: Google Sheets.
11. Exceções: perde-se histórico dos negócios excluídos [INF].
12. Limitações: processo manual e destrutivo [INF].
13. Evidências: texto, vídeo BQO1QV1D38Y.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/9086391-como-limpar-dados-duplicados-na-origem (2024-06-03).
15. Aplicação no Studio Gestão: evitar esse caminho; implementar dedup nativo de negócios por contato+origem.
16. Complexidade: baixa (como procedimento).
17. Confiança: alta.

#### CRM-048 Tags (etiquetas)
1. Nome: Gerenciar tags.
2. Módulo: Configurações gerais > "Tags"; card do negócio; Contatos.
3. Objetivo: classificar e buscar bases [DOC].
4. Problema que resolve: segmentação.
5. Funcionamento: avatar > "Configurações gerais" > "Tags" > "Adicionar tag" > nome > "Criar" > cor > "Salvar". Editar: clicar > lápis > "Atualizar". Excluir: lixeira. Adicionar no card: "+ Adicionar tag" > "Salvar"; no contato: campo "Tags" > "+Adicionar tag" > "Salvar". Criar tag também na ação em massa [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: nome, cor.
8. Regras de negócio: excluir tag da conta remove de todos os contatos [DOC]. Tags pertencem ao contato (adicionadas pelo card do negócio, mas descritas como "tag a um contato") [DOC]; a ação em massa de negócios também tem "Adicionar ou Remover Tags" "aos negócios" [DOC: 5705212] (ver C).
9. Dependências: nenhuma.
10. Integrações: mapeamento de campo de formulário para Tags (CRM-049).
11. Exceções: não documentadas.
12. Limitações: hierarquia de tags inexistente [INF].
13. Evidências: texto, vídeo 63bx8JYvZGo.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/6879867-como-gerenciar-tags (2026-09-16).
15. Aplicação no Studio Gestão: tags "Noiva 2026", "Madrinha", "Pele oleosa", "Aluna turma 03", "VIP".
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-049 Tag automática via formulário
1. Nome: Inserir tag pelo preenchimento de formulário.
2. Módulo: Integrações (mapeamento de campos).
3. Objetivo: marcar tag conforme resposta do formulário [DOC].
4. Problema que resolve: segmentação manual de interesse.
5. Funcionamento: no formulário (ex.: Typeform, campo "Múltipla escolha" com 3 opções), mapear o campo para "Tags" na integração > "Continuar" > finalizar. Negócio criado já com a tag [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: campo do formulário.
8. Regras de negócio: valor da resposta vira tag [DOC]; se a tag é criada quando não existe: "acionará a criação de uma tag específica" [DOC, texto sugere criação automática].
9. Dependências: integração Webhook/formulário.
10. Integrações: Typeform (exemplo), webhooks.
11. Exceções: não documentadas.
12. Limitações: não documentadas.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8047618-como-inserir-tag-em-contatos-de-acordo-com-o-preenchimento-do-seu-formulario (2026-09-16).
15. Aplicação no Studio Gestão: formulário do site "Qual serviço?" (Noiva, Madrinha, Curso, Mentoria) gera tag e decide a origem.
16. Complexidade: baixa.
17. Confiança: alta.

#### CRM-050 Anexos em contatos (aba Arquivos)
1. Nome: Anexos em contatos.
2. Módulo: Contatos e Negócios (aba "Arquivos").
3. Objetivo: centralizar documentos por pessoa [DOC].
4. Problema que resolve: arquivos espalhados.
5. Funcionamento: aba "Arquivos" > "Novo arquivo" > "+Adicionar" > selecionar (vários com Shift) > "Abrir" > "Salvar" > notificação. Lista mostra nome, tamanho, data e hora do upload, avatar de quem anexou (tooltip com nome). Filtros: Pesquisar (nome), Data de upload, Tipo de arquivo (lista dinâmica conforme formatos existentes). Três pontos > "Excluir" > "Sim"; três pontos > "Baixar arquivo" [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: arquivos.
8. Regras de negócio [DOC]: permissões "Incluir arquivos", "Visualizar arquivos", "Excluir arquivos", "Baixar arquivos"; exclusão permanente; ordenação padrão pelo mais recente; anexar pelo negócio grava no contato.
9. Dependências: permissões.
10. Integrações: nenhuma.
11. Exceções: não documentadas.
12. Limitações: 25MB por arquivo [DOC]; limite de armazenamento da conta citado como algo a "verificar periodicamente", sem número [DOC].
13. Evidências: texto, vídeo hLjapgOQT3Q.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/13123117-anexos-em-contatos (2025-12-17).
15. Aplicação no Studio Gestão: contrato assinado, fotos de referência da noiva, teste de pele, comprovante de sinal, certificado da aluna.
16. Complexidade: média (armazenamento, permissões).
17. Confiança: alta.

#### CRM-051 Campos: organização, tipos e grupos ocultos
1. Nome: Gerenciar campos e visualização de grupos de campos.
2. Módulo: Negócios ("Gerenciar campos"); configurações de agrupador/origem ("Visualização de Campos").
3. Objetivo: ordenar campos e mostrar grupos de campos só onde fazem sentido [DOC].
4. Problema que resolve: ficha poluída.
5. Funcionamento: "Gerenciar campos" > arrastar para reordenar. Tipos citados: campos que aceitam só números; "Texto Rico" (quebra de linha, formatação, vira nota). Visualização de campos pelo agrupador (todas as origens do grupo) ou por origem (desmarcar "utilizar mesma configuração de grupo") > "Atualizar"; com checkout, nas configurações do checkout. Campos ocultados aparecem via "exibir" [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: campos, grupos de campos.
8. Regras de negócio: campos de "informações gerais" são obrigatórios (não ocultáveis) [DOC].
9. Dependências: grupos de campos (artigo de gerenciamento de grupos não está neste grupo).
10. Integrações: checkout.
11. Exceções: não documentadas.
12. Limitações: lista completa de tipos não documentada aqui.
13. Evidências: texto, vídeo 9R2evSWCA7E.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/4895554-como-oganizar-e-preencher-campos (2024-09-12); https://ajuda.clint.digital/pt-BR/articles/9086188-como-ocultar-grupos-de-campos (2024-09-12).
15. Aplicação no Studio Gestão: grupo "Dados do evento" só nos funis de noivas; grupo "Dados da turma" só nos funis de cursos.
16. Complexidade: média.
17. Confiança: alta.

#### CRM-052 Histórico e filtro do histórico
1. Nome: Histórico do contato/negócio.
2. Módulo: Negócios e Contatos.
3. Objetivo: registrar todas as ações [DOC].
4. Problema que resolve: auditoria e contexto.
5. Funcionamento: filtros por tipo; e-mail, ligação e alterações de negócio têm subcategorias; filtro "Negócio criado"; "Ver nota" [DOC].
6. Fluxo operacional: aba "Histórico" > filtros [DOC].
7. Dados necessários: não se aplica.
8. Regras de negócio: registra etapas, status, campos, tags, Instagram, notas, ligações VOIP; agrupa edições em sequência; mostra data e responsável, ou sem nome quando automático [DOC].
9. Dependências: nenhuma.
10. Integrações: nenhuma.
11. Exceções: não documentadas.
12. Limitações: lista completa de subcategorias não documentada.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/5998273-como-filtrar-no-historico (2026-04-24); https://ajuda.clint.digital/pt-BR/articles/9741298-como-funciona-um-negocio (2026-07-01); https://ajuda.clint.digital/pt-BR/articles/11334931-por-que-um-contato-pode-ter-mais-de-um-negocio-em-andamento-na-clint (2025-05-09).
15. Aplicação no Studio Gestão: linha do tempo da cliente com provas, mensagens, pagamentos e mudanças de etapa.
16. Complexidade: média.
17. Confiança: alta.

#### CRM-053 Negócios arquivados (por regra de checkout)
1. Nome: Negócios arquivados.
2. Módulo: Contatos > aba Negócios.
3. Objetivo: tirar de vista negócios substituídos por eventos de checkout [DOC].
4. Problema que resolve: duplicidade entre "lista geral" e evento de compra.
5. Funcionamento: ex.: contato em lista geral gera boleto/pix; negócio da lista geral é arquivado. Desarquivar: três pontos > "visualizar contato" > aba "Negócios" > "mostrar arquivados" > ícone de desarquivar [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: não se aplica.
8. Regras de negócio: só administrador desarquiva [DOC]; arquivamento automático por "regras de checkout" [DOC] (regras não detalhadas aqui).
9. Dependências: integração de checkout.
10. Integrações: plataformas de checkout.
11. Exceções: não documentadas.
12. Limitações: artigo de 2023-03-20 [DOC].
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/7142808-negocios-arquivados (2023-03-20).
15. Aplicação no Studio Gestão: quando a aluna paga o curso, arquivar o negócio de "Lista de espera" e manter o de "Matriculada".
16. Complexidade: média.
17. Confiança: média (artigo antigo).

#### CRM-054 Pontuação de contato (ActiveCampaign)
1. Nome: Lead scoring via ActiveCampaign.
2. Módulo: Integrações (externo).
3. Objetivo: trazer para a Clint contatos conforme pontuação no ActiveCampaign [DOC].
4. Problema que resolve: priorizar leads aquecidos.
5. Funcionamento: no ActiveCampaign criar "Pontuação de contato" com regras (ex.: +10 pontos por clique); automação com gatilho "Alterações de pontuação"; integrar a automação à Clint [DOC].
6. Fluxo operacional: no ActiveCampaign: "Contatos" > "Pontuação" > "Adicionar nova pontuação" > "Pontuação de contato" > "Adicionar nova regra" > "Salvar"; automação "Nova Automação" > "Começar do zero" > "Alterações de pontuação" [DOC].
7. Dados necessários: plano do ActiveCampaign com lead scoring.
8. Regras de negócio: pontuação retroativa [DOC]; precisa estar ativa [DOC].
9. Dependências: integração ActiveCampaign.
10. Integrações: ActiveCampaign.
11. Exceções: não documentadas.
12. Limitações: a Clint não tem scoring nativo descrito nestes artigos [INF].
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8036951-como-trabalhar-com-pontuacao-de-contato-no-activecampaing-integrado-com-a-clint (2026-09-16).
15. Aplicação no Studio Gestão: pontuação nativa simples (abriu e-mail, respondeu WhatsApp, visitou página do curso) para priorizar alunas.
16. Complexidade: média.
17. Confiança: alta.

#### CRM-055 UTMs e rastreamento de leads
1. Nome: UTMs.
2. Módulo: Indicadores (coleção).
3. Objetivo: explicar parâmetros UTM para atribuição [DOC].
4. Problema que resolve: saber qual campanha gera leads.
5. Funcionamento: conceitos utm_source, utm_medium, utm_campaign, utm_term, utm_content; gerar em ferramentas online [DOC]. Como a Clint armazena/exibe UTMs: não documentado neste artigo.
6. Fluxo operacional: não se aplica na Clint.
7. Dados necessários: URL com UTMs.
8. Regras de negócio: não documentadas.
9. Dependências: integrações que enviem UTMs [INF].
10. Integrações: não documentadas.
11. Exceções: não documentadas.
12. Limitações: artigo conceitual de 2023-07-25.
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/7943873-a-importancia-das-utms-e-do-rastreamento-de-leads (2023-07-25).
15. Aplicação no Studio Gestão: gravar utm_* em campos do negócio para relatório "noivas por campanha de anúncio".
16. Complexidade: baixa.
17. Confiança: baixa (quanto ao uso na Clint).

### Bloco 6. Indicadores

#### CRM-056 Indicadores (página legada: Negócios, Ligações, Atividades, Funil)
1. Nome: Acompanhar indicadores pela plataforma.
2. Módulo: Indicadores ("Mais" > "Indicadores", na versão do artigo).
3. Objetivo: painel de gestão comercial [DOC].
4. Problema que resolve: falta de métricas.
5. Funcionamento: filtros por data, tags, usuários, origens; blocos Negócios, Ligações, Atividades, Funil; tooltip explica cada dado. Negócios: Novos (criados no período), Perdidos (quantidade e valor total), Ganhos (quantidade e valor total), Ciclo médio de vendas [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: negócios, atividades, ligações.
8. Regras de negócio: dados contabilizados pelo usuário que realizou a ação, não pelo dono [DOC]; atividades precisam ser marcadas como concluídas [DOC].
9. Dependências: atividades concluídas.
10. Integrações: VOIP (ligações).
11. Exceções: não documentadas.
12. Limitações: artigo de 2024-04-11; provavelmente substituído pelos dashboards [INF].
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/5173348-como-acompanhar-meus-indicadores-pela-plataforma (2024-04-11).
15. Aplicação no Studio Gestão: painel inicial com novos, ganhos, perdidos e ciclo médio por linha de serviço.
16. Complexidade: média.
17. Confiança: média (provável desatualização).

#### CRM-057 Dashboards de indicadores (a partir de modelos)
1. Nome: Novo Dashboard.
2. Módulo: Indicadores.
3. Objetivo: criar painéis a partir de modelos prontos [DOC].
4. Problema que resolve: montar painéis do zero.
5. Funcionamento: "Novo Dashboard" > escolher modelo > "Usar modelo" > configurar filtros padrão: Grupo de Origem, Origem, Usuário, Tags; filtro de data ajustável a qualquer momento [DOC]. Modelos mais usados: "Visão Geral", "Atendimento de WhatsApp", "Indicadores para High Ticket" [DOC]. Módulo pode não estar disponível; acionar suporte [DOC: 8380630].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: filtros.
8. Regras de negócio: filtros pré-definidos ficam como padrão do dashboard [DOC]; data do chart vem do dashboard [DOC: 12355881].
9. Dependências: dados de negócios e atendimento.
10. Integrações: WhatsApp (modelo de atendimento).
11. Exceções: não documentadas.
12. Limitações: disponibilidade do módulo condicionada (motivo não dito; plano? [NV]).
13. Evidências: texto, vídeo BwZtfdUA-4w.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8380801-como-adicionar-um-dashboard-de-indicadores-na-clint (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/8380630-conheca-o-modulo-de-indicadores (2026-09-16).
15. Aplicação no Studio Gestão: modelos "Visão geral do estúdio", "Atendimento WhatsApp", "Noivas (alto valor)", "Cursos".
16. Complexidade: média.
17. Confiança: alta.

#### CRM-058 Indicador personalizado (construtor de charts)
1. Nome: Novo chart / indicador personalizado.
2. Módulo: Indicadores.
3. Objetivo: montar gráficos sob medida [DOC].
4. Problema que resolve: métricas específicas da operação.
5. Funcionamento: "Novo chart" (na lista de dashboards ou dentro de um) > painel lateral aba "Filtros" > "Indicador" ("+Adicionar indicador": ex. negócios ganhos, atividades concluídas, ligações realizadas) > "Variável" (opcional: usuário, origem, tipo de objeção) > "Tempo" (criação, ganho, execução; mudança de etapa citada) > "Filtro" (usuário, origem, tag, outras segmentações; mais de um filtro/grupo) > "Filtro Quantitativo" (soma ou média de campos monetários e numéricos; ex. média do preço de produtos, soma de créditos SMS utilizados) > tipo de gráfico > "Executar" > "Adicionar ao dashboard" (escolher dashboard) [DOC]. Aba "Opções" (metas) e aba "Visualização" (CRM-060).
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: indicador, tempo.
8. Regras de negócio [DOC]: variável não obrigatória; a base de tempo muda o resultado (criação, mudança de etapa e ganho são análises diferentes); data de análise definida no construtor não fica salva: vale a data do dashboard; Pizza, Donut, Funil e Painel de KPI aceitam 1 indicador; Número até 2; no limite, "Adicionar indicador" fica desabilitado com aviso. Permissão de usuário necessária.
9. Dependências: dashboards.
10. Integrações: SMS (créditos), VOIP.
11. Exceções: ver limites por tipo.
12. Limitações: permissão; lista completa de indicadores e variáveis não documentada [NV].
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12355881-como-criar-um-indicador-personalizado (2026-07-02); https://ajuda.clint.digital/pt-BR/articles/17152245-como-criar-e-editar-um-indicador-personalizado (2026-09-24).
15. Aplicação no Studio Gestão: "Pacotes de noiva ganhos por consultora, por mês de ganho"; "Soma de valor de pacotes por origem"; "Média de ticket de curso".
16. Complexidade: alta (motor de consulta genérico com dimensões de tempo).
17. Confiança: alta.

#### CRM-059 Editar chart, ações do chart, legado e Aura
1. Nome: Edição e gestão de charts.
2. Módulo: Indicadores.
3. Objetivo: ajustar charts e migrar legados [DOC].
4. Problema que resolve: métricas mudam com o tempo.
5. Funcionamento: três pontos do chart > "Editar" > construtor preenchido > "Atualizar". Menu: "Duplicar", "Recarregar", "Exportar dados em CSV", "Excluir". Charts antigos com selo "legado" ("Indicador no esquema legado") funcionam até ação; "Recriar agora" > "Recriar na nova versão". Aura (IA) cria gráfico a partir de pergunta na conversa; "Salvar no dashboard" > "Escolha um dashboard" [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: chart.
8. Regras de negócio: salvar gráfico da Aura exige a mesma permissão de criar charts [DOC].
9. Dependências: CRM-058; Aura.
10. Integrações: Aura (IA da Clint).
11. Exceções: não documentadas.
12. Limitações: não documentadas.
13. Evidências: texto, vídeo whfkARzimGk.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12361575-como-editar-personalizar-um-indicador (2025-11-20); https://ajuda.clint.digital/pt-BR/articles/17152245-como-criar-e-editar-um-indicador-personalizado (2026-09-24).
15. Aplicação no Studio Gestão: a dona pergunta à IA "quantas noivas fechei por mês este ano?" e salva o gráfico.
16. Complexidade: alta (geração de consulta por IA com validação).
17. Confiança: alta.

#### CRM-060 Metas e projeções nos charts
1. Nome: Metas e Projeções.
2. Módulo: Indicadores (aba "Opções" e "Visualização" do chart).
3. Objetivo: comparar resultado com meta e estimar fechamento do período [DOC].
4. Problema que resolve: gestão só retrospectiva.
5. Funcionamento: "Novo Chart" ou editar > aba "Opções" > ativar "Metas" > valor por indicador do chart. Aba "Visualização": Valores, Legendas, Projeção normal, Projeção dias úteis [DOC].
6. Fluxo operacional: como acima [DOC].
7. Dados necessários: metas.
8. Regras de negócio [DOC]: só indicadores presentes no chart recebem meta; formato da meta acompanha o tipo (monetário na moeda da conta, quantidade, percentual, tempo); sem valor, linha da meta fica em zero; olho oculta a meta sem apagar o valor. Projeção normal usa tempo corrido total incluindo sábados e domingos; Projeção dias úteis ignora sábados e domingos; usa desempenho atual para estimar até o fim do período. Permissões exigidas listadas só em imagem [NV].
9. Dependências: CRM-058.
10. Integrações: nenhuma.
11. Exceções: feriados não citados [DOC por omissão].
12. Limitações: fórmula exata não documentada.
13. Evidências: texto, vídeo kYjIVzfJWl4.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/13762374-como-acompanhar-metas-e-projecoes-nos-indicadores (2026-03-17).
15. Aplicação no Studio Gestão: meta mensal de faturamento de noivas e de matrículas; projeção por dias úteis para cursos, por dias corridos para atendimentos de fim de semana (casamentos em sábado tornam "dias úteis" inadequado).
16. Complexidade: média.
17. Confiança: alta.

#### CRM-061 Detalhes dos indicadores (drill-down)
1. Nome: Visualizar detalhes dos indicadores.
2. Módulo: Indicadores.
3. Objetivo: ver registros que compõem um valor [DOC].
4. Problema que resolve: número agregado sem explicação.
5. Funcionamento: clicar no ponto de dados (barra, linha, área, pizza, funil, tabela, KPI) > tela com registros individuais [DOC].
6. Fluxo operacional: "Indicadores" > indicador > clicar na métrica [DOC].
7. Dados necessários: não se aplica.
8. Regras de negócio: funciona em qualquer tipo de gráfico [DOC].
9. Dependências: CRM-058.
10. Integrações: nenhuma.
11. Exceções: não documentadas.
12. Limitações: colunas da tela de detalhes não documentadas.
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/14979547-como-visualizar-detalhes-dos-indicadores (2026-07-02).
15. Aplicação no Studio Gestão: clicar em "12 noivas perdidas por preço" e ver a lista.
16. Complexidade: média.
17. Confiança: alta.

---

## B. Regras, números e detalhes finos

Base de URL: todas começam com https://ajuda.clint.digital/pt-BR/articles/

Limites numéricos e prazos
- Visão Única: máximo de 100 origens por Visualização; acima disso, banner impede salvar. [DOC] .../10508818-como-editar-customizar-ou-excluir-uma-visao-unica-de-origens
- Anexos: 25MB por arquivo; upload múltiplo com Shift. [DOC] .../13123117-anexos-em-contatos
- Pipeline/modelo: mínimo 2 etapas (início e fim), criadas por padrão em modelo novo; origem sem modelo nasce com "Base" e "Fechado". [DOC] .../10365143-como-criar-um-novo-modelo-de-etapas-e-atividades-na-central-de-modelos ; .../13916097-como-criar-uma-nova-origem-de-negocios
- Modelos: "Não há limites para a criação". [DOC] .../10365143-...
- Distribuição de dono: percentuais personalizados devem somar 100%. [DOC] .../8113895-distribuicao-de-dono-automatica
- Charts: Pizza, Donut, Funil e Painel de KPI aceitam 1 indicador; Número aceita até 2. [DOC] .../13762374-como-acompanhar-metas-e-projecoes-nos-indicadores ; .../17152245-como-criar-e-editar-um-indicador-personalizado
- Agendamentos Google Calendar e Microsoft aceitam durações acima de 60 minutos (1h15, 1h30). [DOC] .../9741298-como-funciona-um-negocio
- Alerta de tempo na etapa: unidades minutos, horas ou dias; Crítico > Atenção. [DOC] .../15181526-como-configurar-alerta-visual-de-tempo-nas-etapas-de-negocios
- Exemplo de atribuição de ganho: mínimo 2 atividades WhatsApp + 1 ligação (exemplo, configurável). [DOC] .../7970909-como-funciona-a-atribuicao-de-ganho-automatica-para-um-dono-de-negocio
- "Desfazer" no editor de modelo: apenas 1 nível (última alteração). [DOC] .../10366168-como-editar-um-modelo-de-etapas-e-atividades
- Exemplo ActiveCampaign: +10 pontos por clique em link (configurável no ActiveCampaign). [DOC] .../8036951-como-trabalhar-com-pontuacao-de-contato-no-activecampaing-integrado-com-a-clint
- Importação passo 4 da integração: "etapa para criação" está no passo 4 do assistente de integração. [DOC] .../10383780-aviso-relacionado-a-exclusao-de-etapa-com-integracao

Nomes exatos de menus, botões e opções
- Central de Modelos: abas "Todos", "Compartilhados", "Importados", "Criados por mim"; botões "Importar modelo", "+ Novo modelo", "Visualizar", "Mais opções" (Visualizar, Duplicar, Excluir), "Editar modelo", "+ Nova Etapa", "+ Nova Atividade", "Continuar", "Atualizar", "Salvar", "X atividades nessa etapa", "Usar modelo", "Adicionar". [DOC] .../10362123-como-funciona-a-central-de-modelos-da-clint ; .../10365143-... ; .../10374984-como-compartilhar-e-importar-um-modelo-de-etapas-e-atividades-da-clint
- Tipos de atividade: WhatsApp, Instagram, ligação, e-mail, agendamento, tarefa, reunião. [DOC] .../10365143-...
- Exclusão de etapa em modelo: "Mover para outra etapa", "Excluir todos os negócios". [DOC] .../10366168-...
- Salvamento na origem: "Salvar na origem", "Salvar no modelo atual", "Salvar como novo modelo", "Salvar modelo". [DOC] .../10366387-como-editar-um-modelo-de-etapas-e-atividades-a-partir-de-uma-origem ; .../10485773-como-salvar-um-novo-modelo-sem-modificar-a-origem
- Troca de modelo: "Escolher um modelo", "Usar modelo", "Atualizar modelo", "Sim". [DOC] .../10369976-como-alterar-o-modelo-de-etapas-e-atividades-de-uma-origem
- Atividade no negócio: "Reverter conteúdo da atividade ao do modelo", "Editar data e hora". [DOC] .../10370330-como-funcionam-as-atividades-dentro-de-um-um-negocio
- Origem > Configurações: abas/menus "Etapas e atividades", "Integrações", "Campos Obrigatórios" ("Adicionar Campo Obrigatório", "Salvar e mover", "Cancelar"), "Geral" > "Motivo de perda", "Permissão de usuários", "Notificações" ("Notificação de novo negócio", "Notificação de mudança de status"), "Distribuição de dono" ("Resetar distribuição", "Zerar a contagem de negócios"), "Atribuição de ganho" ("Nova condição"), "Alerta de tempo na etapa" ("+ Definir regra geral", "Atenção", "Crítico", "Exceções por etapa", "+ Adicionar etapa"). [DOC] artigos 14659449, 5599489, 8114083, 8114108, 8113895, 7970909, 15181526
- Visão Única: "Visualizações", "Rascunho", "Selecionar origem", "Selecionar origens", "Salvar visualização", "Compartilhar visualização com outros usuários", "Configurar origens", "Editar Visualização", "Selecionar tudo", "Limpar", "Cancelar Edição", "Customizar", "Excluir" (digitar "excluir" > "Confirmar"), "Abrir em uma nova guia". [DOC] .../10508425-como-criar-uma-nova-visao-unica-de-origens ; .../10508818-... ; .../10514043-como-funciona-a-visao-unica-de-origens
- Grupos: "Adicionar grupo", "Customizar", "Ocultar da minha barra lateral", "Arquivar"; Conta > "Arquivados". [DOC] .../8113159-como-criar-um-grupo-de-origens ; .../8113576-como-organizar-suas-origens ; .../8985468-como-arquivar-e-desarquivar-origens
- Contatos: "+ Novo Contato", "Importar Contatos", "Importar agora", "+ Adicionar campo", "Confirmar e Importar", "Ver x negócio(s)", "Mais filtros", "Mesclar contatos", "Exportar"; Conta > "Ações em segundo plano" > "Importação/Exportação". [DOC] .../8456934-como-importar-contatos-na-clint ; .../6863713-como-fazer-exportacao-de-contatos ; .../6634184-como-fazer-a-mescla-de-contatos
- Ordem de priorização na mescla: "Adicionados por último", "Adicionados primeiro", "Atualizados por último", "Atualizados primeiro". [DOC] .../6634184-...
- Operadores de filtro: Contém, Não contém, Igual, Diferente, Está vazio, Não está vazio, Maior que, Menor que; E / OU. [DOC] .../13162835-filtros-em-contatos ; .../12881814-filtros-em-negocios
- "Mais filtros": Motivo de perda, Data de criação, Negócio em origens ("Com negócio em origens"), Com negócio em status, Com negócio em etapa, Com/Sem Dono do negócio, Com/Sem negócio, Com/Sem telefone (válido, internacionais), campanhas de SMS, campanhas de Voz. [DOC] mesmos artigos e .../10374326-como-utilizar-o-filtro-de-origens-e-etapas-no-modulo-de-contatos-e-atendimento
- Filtros da origem (tour): busca por nome, telefone ou e-mail; data de criação; campos; tag; dono; status; quantidade de atividades executadas na etapa; dias parado na etapa. [DOC] .../5764258-tour-pela-origem
- Charts: "Novo chart", "Adicionar indicador", "Indicador", "Variável", "Tempo", "Filtro", "Filtro Quantitativo", "Executar", "Adicionar ao dashboard", "Editar", "Atualizar", "Duplicar", "Recarregar", "Exportar dados em CSV", "Excluir", abas "Filtros", "Opções" ("Metas"), "Visualização" (Valores, Legendas, Projeção normal, Projeção dias úteis); selo "legado", "Indicador no esquema legado", "Recriar agora", "Recriar na nova versão"; Aura: "Salvar no dashboard", "Escolha um dashboard". [DOC] .../17152245-... ; .../13762374-... ; .../12355881-como-criar-um-indicador-personalizado ; .../12361575-como-editar-personalizar-um-indicador
- Formatos de gráfico: Linha, Área, Barra, Barra empilhada, Pizza, Donut, Tabela, Número, Funil, Painel KPI. [DOC] .../13762374-... ; .../17152245-...
- Dashboards: "Novo Dashboard", "Usar modelo"; filtros padrão Grupo de Origem, Origem, Usuário, Tags; modelos "Visão Geral", "Atendimento de WhatsApp", "Indicadores para High Ticket". [DOC] .../8380801-como-adicionar-um-dashboard-de-indicadores-na-clint
- Status do negócio: ABERTO (ou "Em aberto"), GANHO, PERDIDO. [DOC] .../4891402-como-alterar-o-status-de-um-negocio ; .../9741298-...
- Abas do negócio: Atividades, Contato, Empresa, Negócio, Histórico, Arquivos. [DOC] .../9741298-... ; .../13123117-...
- Mensagens de histórico de criação: "Novo negócio criado via Webhook"; "Novo negócio criado: entrou na etapa [Nome da etapa] por importação"; "Novo negócio criado: entrou na etapa [Nome da etapa] via atendimento WhatsApp [Nome do dispositivo]"; filtro "Negócio criado". [DOC] .../11334931-por-que-um-contato-pode-ter-mais-de-um-negocio-em-andamento-na-clint
- Tooltip do contador de distribuição: "Esse é o contador atual de negócios recebidos pela distribuição automática para cada usuário nesta origem." [DOC] .../8113895-...
- Regra de grupo com checkout: "Contatos que já possuem um dono em outro negócio nas origens do grupo, receberão o dono automaticamente". [DOC] .../8113895-...
- Regras de dono macro: "Todos os grupos", "Selecionar grupos", "Nenhuma configuração"; caminho Conta > Configurações gerais > Regras de dono do negócio. [DOC] .../7897396-regras-de-dono-do-negocio
- Canais do Preview de Atendimento: WhatsApp, WhatsApp Official, Instagram. [DOC] .../13868979-...
- Parâmetros UTM: utm_source, utm_medium, utm_campaign, utm_term, utm_content. [DOC] .../7943873-a-importancia-das-utms-e-do-rastreamento-de-leads
- Gatilho ActiveCampaign: "Alterações de pontuação"; ação "Ajustar uma pontuação". [DOC] .../8036951-...
- Arquivo modelo de importação: https://clint-hub.s3-sa-east-1.amazonaws.com/base_exemplo.csv [DOC] .../8456934-...

Permissões por perfil
- Exportar contatos: só administradores. [DOC] .../6863713-...
- Distribuição de dono: só perfil administrador vê/configura. [DOC] .../8113895-...
- Permissão de usuários por origem: só administrador define. [DOC] .../8114083-permissao-de-usuarios-por-origem
- Ações em massa em negócios: "permissão ações em massa em negócio" ou administradores. [DOC] .../5705212-como-realizar-acao-em-massa-nos-negocios
- Notas: editar/excluir conteúdo só administradores. [DOC] .../7967746-como-adicionar-notas-nos-negocios
- Atribuição de ganho: opção de limitar status Ganho a administradores; data, hora e usuário do ganho só alteráveis por administradores. [DOC] .../7970909-...
- Desarquivar negócio arquivado por checkout: administrador. [DOC] .../7142808-negocios-arquivados
- Anexos: permissões "Incluir arquivos", "Visualizar arquivos", "Excluir arquivos", "Baixar arquivos". [DOC] .../13123117-...
- Criar origem com modelo: permissão específica (nome só em imagem). [NV] .../10371438-como-criar-uma-nova-origem-de-negocios-com-modelo-de-etapas-e-atividades-na-clint
- Metas e projeções: "ao menos uma das seguintes permissões" (lista só em imagem). [NV] .../13762374-...
- Criar/editar charts e salvar gráfico da Aura: permissão de usuário (nome não dito). [DOC] .../17152245-...
- Visão Única: Administrador ou gestor ativa/desativa permissões por usuário ou grupo de usuários nas "Configurações da Conta" (lista só em imagem); visão respeita "ver negócios dos quais não é dono". [DOC/NV] .../10514043-...
- Ocultar grupo de origens: vale só para o próprio usuário. [DOC] .../8113576-...

Comportamentos em caso de falha ou exceção
- Etapa excluída com integração ativa: negócios vão para "Base" até corrigir; aviso persistente no rodapé. [DOC] .../10383780-...
- Excluir etapa escolhendo "excluir negócios" em uma origem com modelo compartilhado: negócios das outras origens também são excluídos; irreversível após salvar. [DOC] .../10366387-... ; .../10366168-...
- Trocar modelo de origem customizada: perde todas as etapas e atividades da origem. [DOC] .../10369976-...
- Excluir modelo em uso: origem vira "customizada" mantendo estrutura. [DOC] .../10362123-...
- Mover negócio sem campo obrigatório: modal bloqueia; "Cancelar" mantém na etapa. [DOC] .../14659449-campos-obrigatorios-por-origem
- Campo obrigatório: exclusão bloqueada com aviso de proteção. [DOC] .../14659449-...
- Importação: contato sem Nome, Telefone nem Email não é importado; Nome da Empresa mapeado e vazio gera erro; não mapeado com outros campos de organização impede avançar. [DOC] .../8456934-...
- Exportação com pop-up bloqueado: baixar em Importação/Exportação. [DOC] .../6863713-...
- Atribuição de ganho sem condições cumpridas: ganho não atribuído a ninguém. [DOC] .../7970909-...
- Próximo negócio sem negócios no filtro: botões desabilitados com tooltip; no Atendimento sem chat selecionado, ação bloqueada com aviso. [DOC] .../13402079-como-funciona-a-navegacao-de-proximo-negocio-na-clint
- Visão Única: arrastar para etapa inexistente na origem do negócio é bloqueado com aviso "apenas etapas da origem desse negócio estão habilitadas". [DOC] .../10514043-...
- Charts: no limite de indicadores por formato, "Adicionar indicador" desabilitado com aviso; mensagem de validação. [DOC] .../17152245-... ; .../13762374-...
- Preview sem permissão em nenhum chat: mensagem no card (texto só em imagem). [DOC/NV] .../13868979-...
- Contato excluído e recriado: histórico anterior, inclusive a exclusão, permanece. [DOC] .../4891422-como-excluir-um-negocio-ou-contato
- Reset do contador de distribuição: irreversível. [DOC] .../8113895-...
- Excluir Visualização: irreversível e removida para todos com quem foi compartilhada; não afeta negócios. [DOC] .../10508818-...
- Excluir tag: removida de todos os contatos. [DOC] .../6879867-como-gerenciar-tags
- Excluir anexo: permanente. [DOC] .../13123117-...

Regras de cálculo e contagem citadas
- Indicadores legados contabilizam pelo usuário que realizou a ação, não pelo dono. [DOC] .../5173348-como-acompanhar-meus-indicadores-pela-plataforma
- Contador de distribuição ignora negócios manuais e importados; exclusão ou mudança de origem não altera contador. [DOC] .../8113895-...
- Visão Única: soma do topo de etapa só na moeda da conta; "+N" moedas extras; hover mostra soma por moeda. [DOC] .../10514043-...
- Projeção normal: tempo corrido total, incluindo sábados e domingos; Projeção dias úteis: ignora sábados e domingos. [DOC] .../13762374-...
- Linha de meta: zero enquanto não preenchida; ocultar pelo olho mantém valor salvo. [DOC] .../13762374-...
- Data de análise do construtor não persiste; vale a do dashboard. [DOC] .../12355881-...
- Ordenação de negócios na etapa: mais recente criado ou atualizado no topo. [DOC] .../10514043-...
- Última atualização no card considera alterações de campos, mudanças de etapa e registro de atividades. [DOC] .../5764258-...

Planos e custos
- Nenhum artigo do grupo cita plano exigido ou preço. O módulo de Indicadores "se não estiver disponível", acionar suporte. [DOC] .../8380630-conheca-o-modulo-de-indicadores
- Ligações via VOIP exigem saldo ("Como adicionar saldo para ligar", só como link relacionado). [DOC] .../9741298-...
- Pontuação no ActiveCampaign depende do plano do ActiveCampaign. [DOC] .../8036951-...
- Campanhas de SMS e Voz e "créditos SMS" existem como filtros/indicadores (custos não descritos). [DOC] .../13162835-... ; .../12355881-...

---

## C. Contradições e desatualizações

1. Reordenação de atividades no modelo. .../10365143 (2025-10-08) diz "Não é possível reordenar as atividades ou mover uma atividade de um dia para outro" (exceto mudando o dia). .../10366387 (2025-08-06) diz que é possível reordenar atividades do mesmo dia com setas (não arrastando). .../10370330 diz que a reordenação é feita no modal "Etapas e atividades" com setas. Conclusão provável: reordenação dentro do mesmo dia existe por setas [INF].
2. Exclusão de etapa com negócios em modelo usado por várias origens. .../10366168 oferece escolher mover ou excluir; .../10366387 diz que excluir em uma origem força excluir também nas demais, sem poder redirecionar. Não é contradição total, mas o comportamento cruzado só aparece em um artigo.
3. Construtor de charts em duas versões. .../12355881 (2026-07-02) descreve "Sete uma data de análise" e botão no canto superior direito; .../17152245 (2026-09-24) descreve aba "Filtros", seletor de tipo acima do chart, botão "Executar" e escolha do dashboard ao adicionar, além do selo "legado". O primeiro provavelmente descreve a geração anterior [INF]. Dimensões de tempo citadas variam: "data de execução das atividades ou data de ganho" (12355881), "criação, ganho ou execução" (17152245), e os alertas citam "data de mudança de etapa".
4. Página de indicadores legada. .../5173348 (2024-04-11) descreve "Mais" > "Indicadores" com blocos fixos Negócios/Ligações/Atividades/Funil; .../8380801 (2026-09-16) descreve "módulo de indicadores na barra superior" com dashboards por modelo. O artigo de 2024 tende a estar desatualizado [INF].
5. Filtros em Negócios x Filtros em Contatos. .../12881814 (Negócios) é praticamente cópia de .../13162835 (Contatos): fala em "contatos" e "Clicando em Mais filtros na aba de Contatos". Diferença: em Negócios, Maior/Menor que vale para campos numéricos; em Contatos, para o campo Valor do negócio. Filtros reais da pipeline (tour .../5764258) incluem itens diferentes (quantidade de atividades na etapa, dias parado).
6. Status: "ABERTO" (.../4891402) x "Em aberto" (.../9741298).
7. Dono obrigatório? .../9741298 diz "Cada card de negócio deve ter um responsável"; porém existem filtro "sem dono", regras que fazem negócio "entrar sem dono" (.../7897396) e distribuição manual de "sem dono" (.../9548970). Na prática dono é opcional [INF].
8. Ganho: .../9741298 define Ganho como "finalizaram a compra e efetuaram o pagamento"; .../4891402 define como "negócio que teve um fechamento". Semântica de pagamento não é garantida pelo sistema [INF].
9. Criar negócio: "Adicionar negócio" na página inicial, "Novo+" > "Novo negócio" (.../4886908) e "+ Negócio" no canto superior direito (.../9741298). Pode ser só variação de interface ao longo do tempo.
10. Próximo negócio: .../9741298 diz "dentro da mesma etapa"; .../13402079 detalha que segue filtros da pipeline e reinicia ao mudar origem/etapa. Mais recente e detalhado: 13402079.
11. Tags pertencem a contato ou a negócio? .../6879867 fala em "adicionar tag a um contato" (inclusive pelo card do negócio) e exclusão remove "de todos os contatos"; .../5705212 fala em "Atribua/Remova tags em lote aos negócios". Modelo provável: tag no contato [INF].
12. Caminho de configurações gerais: "Mais > Conta > Configurações gerais" (.../5599489), "Conta > Configurações gerais" (.../7897396), "ícone da sua conta > Configurações gerais" (.../6879867), "Configurações da Conta" (.../10514043).
13. Exportação: .../6863713 restringe exportação de contatos a administradores; .../5764258 cita ícone "Exportação de Dados" na origem sem mencionar restrição.
14. Ação em massa: texto inicial libera para quem tem a permissão específica; o fechamento diz "experiência mais eficiente para os usuários Admins" (.../5705212).
15. Lembretes: .../5746309 (2026-06-09) cita Google ou Microsoft; o botão final remete a integração de Gmail. .../8194863 (2024) só Google.
16. Nomes diferentes para a mesma coisa: agrupador = grupo de origens = "Grupo de Origem"; Visão única de origens = Visualizações = funil de visualização única; chart = indicador = gráfico; pipeline = funil = Kanban; dono = responsável; atividade "personalizada" = "customizada"; modelo de etapas e atividades = template; Painel KPI = Painel de KPI; "Base"/"Fechado" = primeira/última etapa.
17. Datas: 36 artigos com "Atualizado em" 2026-09-16 13:28 a 13:29, inclusive textos claramente antigos (ex.: .../5949245 "Como editar um contato", .../8098371), o que sugere republicação em lote sem revisão [INF]. Artigos antigos de fato: .../7142808 (2023-03-20, negócios arquivados), .../7943873 (2023-07-25, UTMs), .../5173348 (2024-04-11), .../9086391 (2024-06-03), .../9612709 (2024-07-15), vários de 2024-09-12.
18. .../10371438 pula o passo 3 na numeração (vai de 2 para 4); detalhe de redação.
19. Links internos usam slugs antigos (ex.: "10365143-como-criar-um-modelo..." x atual "10365143-como-criar-um-novo-modelo..."; "5945703-aba-de-contatos-e-filtros" x "5945703-modulo-de-contatos-visao-geral"; "8380801-crie-e-configure-seus-indicadores"). Os ids numéricos coincidem.
20. .../6634184 (mescla) começa com frase solta: "para que um novo campo chegue à Clint, ele precisa já existir previamente no sistema", sem contexto; provável trecho de outro artigo [INF].
21. Concluir atividade "adiciona o dono automaticamente" (.../4891374, 2024) sem dizer se substitui dono existente; pode conflitar com distribuição e regras de dono [INF].

---

## D. Lacunas (só confirmáveis com conta autenticada)

- Lista e conteúdo dos modelos prontos da Central de Modelos (nomes, categorias, etapas e atividades de cada um). Os artigos só dizem "infoprodutores, prestadores de serviço e outros segmentos".
- Conteúdo (charts) dos dashboards modelo "Visão Geral", "Atendimento de WhatsApp", "Indicadores para High Ticket" e demais modelos.
- Lista completa de indicadores, variáveis e dimensões de tempo do construtor de charts; fórmulas de taxa de conversão, ciclo médio de vendas, tempo de resposta, ticket médio, MRR, taxa de fechamento.
- Fórmula exata da projeção (linear? considera feriados?) e comportamento quando o período ainda não começou.
- Algoritmo da distribuição automática (ordem do rodízio, desempate, usuário inativo/ausente, horário de trabalho).
- Se concluir atividade sobrescreve dono existente.
- Nomes das permissões exibidas só em imagens (criar origem com modelo, metas e projeções, Visão Única).
- Lista completa de tipos de campo personalizado (o grupo só cita texto, número, data, texto rico, monetário, e "campos de integração de checkout").
- Destino dos negócios, chats, tags e anexos na mescla de contatos; se a mescla é reversível; critério exato de duplicidade (e-mail, telefone, normalização de telefone).
- Se há bloqueio nativo de "um negócio aberto por contato por origem".
- Limites de importação/exportação (linhas, tamanho), formato de datas/telefones aceitos, comportamento com contato existente (atualiza campos ou ignora?).
- Se o modelo importado de outra conta continua vinculado ao original.
- Comportamento de origens/integrações quando a origem ou o grupo é arquivado (leads continuam entrando?).
- Se "dias parado na etapa" e "tempo na etapa" zeram com atividade ou só com mudança de etapa; se o alerta de tempo usa a mesma base.
- Canal da "Notificação de mudança de status" (e-mail? in-app?).
- Planos que incluem Indicadores, Visão Única, Distribuição, Anexos e armazenamento total.
- Regras de checkout que arquivam negócios (artigo de 2023 apenas exemplifica).
- Uso efetivo de UTMs na Clint (onde ficam gravadas, se viram filtros/variáveis de indicador).
- Se motivos de perda têm motivo "obrigatório" nativo ou só via campos obrigatórios.

---

## F. Modelo de dados e indicadores

Base de URL: https://ajuda.clint.digital/pt-BR/articles/ seguida do slug indicado.

### F.1 Entidades observáveis e relações

| Entidade | O que é / atributos citados | Relações | Status | Fonte |
|---|---|---|---|---|
| Conta | Configurações gerais (motivos de perda padrão, tags, regras de dono), moeda da conta, Arquivados, Importação/Exportação | tem usuários, grupos, tags, modelos, dashboards | [DOC] | 5599489-como-configurar-os-seus-motivos-de-perda ; 10514043-como-funciona-a-visao-unica-de-origens ; 8985468-como-arquivar-e-desarquivar-origens |
| Usuário | perfil administrador ou comum; permissões granulares; avatar | dono de negócios; executa atividades; recebe notificações; participa de distribuição; pode ter grupo de usuários | [DOC] | 8114083-permissao-de-usuarios-por-origem ; 8113895-distribuicao-de-dono-automatica ; 10514043-... |
| Grupo de usuários | citado nas permissões da Visão Única | agrupa usuários | [DOC] menção; estrutura [NV] | 10514043-... |
| Contato | pessoa; nome, telefone, e-mail (mais de um e-mail sugerido), Instagram, campos personalizados, tags, arquivos, histórico | 0..N negócios; 0..1 organização; N tags; N arquivos; N chats | [DOC] | 8092285-entenda-a-diferenca-de-contato-e-negocio ; 5945703-modulo-de-contatos-visao-geral ; 5679776-como-alterar-o-e-mail-do-contato ; 13123117-anexos-em-contatos |
| Organização (Empresa) | nome da empresa (chave na importação), cargo, endereço, cidade, telefone da empresa, CNPJ, nº de funcionários | 1 organização : N contatos | [DOC] | 8456934-como-importar-contatos-na-clint ; 5682902-como-alterar-os-dados-da-organizacao ; 9741298-como-funciona-um-negocio |
| Negócio | card em uma origem; valor, moeda (da origem), status, motivo de perda, dono, etapa atual, tempo na etapa, tempo na origem, última atualização, campos de negócio, dados de integração, flag arquivado | N:1 contato; N:1 origem; N:1 etapa; N:0..1 dono; 1:N atividades; 1:N notas; 1:N lembretes; 1:N eventos de histórico | [DOC] | 9741298-... ; 5764258-tour-pela-origem ; 7142808-negocios-arquivados |
| Grupo de origens (agrupador) | nome, cor, ícone, ordem, oculto por usuário, arquivado; configurações de visualização de campos e de checkout | 1:N origens (obrigatório) | [DOC] | 8112938-entenda-o-que-sao-agrupadores-de-origens ; 8113576-como-organizar-suas-origens |
| Origem (pipeline/funil) | nome, grupo, modelo vinculado ou "customizada", moeda, motivos de perda, campos obrigatórios, permissões, notificações, distribuição, atribuição de ganho, alerta de tempo, integrações, arquivada | N:1 grupo; 1:N etapas; 0..1 modelo; N:N usuários (permissão); 1:N integrações | [DOC] | 13916097-como-criar-uma-nova-origem-de-negocios ; 5764258-... ; 10514043-... |
| Etapa | nome, descrição, posição; primeira ("Base") e última ("Fechado") fixas | N:1 origem (ou modelo); 1:N atividades-modelo; 1:N negócios | [DOC] | 10365143-como-criar-um-novo-modelo-de-etapas-e-atividades-na-central-de-modelos ; 10514043-... |
| Modelo de etapas e atividades | nome, descrição, criador, nº de origens que usam, compartilhável (link), categoria, origem (criado/importado) | 1:N etapas; 1:N origens que o usam | [DOC] | 10362123-como-funciona-a-central-de-modelos-da-clint ; 10374984-... |
| Atividade (modelo) | título, tipo (WhatsApp, Instagram, ligação, e-mail, agendamento, tarefa, reunião), dia relativo à entrada na etapa, script, ordem no dia | N:1 etapa | [DOC] | 10365143-... ; 10366387-... |
| Atividade (no negócio) | instância com status concluída, quem concluiu, data/hora; pode ser sobrescrita ("customizada") ou criada só no negócio | N:1 negócio; 0..1 atividade-modelo de origem | [DOC]; vínculo explícito instância-modelo [INF] | 10370330-como-funcionam-as-atividades-dentro-de-um-um-negocio ; 5173348-... |
| Tag | nome, cor | N:N contatos (provável); usada em negócios via contato | [DOC] nome/cor; cardinalidade [INF] | 6879867-como-gerenciar-tags |
| Motivo de perda | texto; lista padrão da conta e lista por origem | N:1 origem; negócio perdido referencia 1 motivo | [DOC] | 5599489-... |
| Campo personalizado | entidade-alvo (Contato, Negócio, Empresa), tipo (texto, número, data, texto rico, monetário), grupo de campos, ordem; obrigatório por origem/etapa/status | N:1 grupo de campos; valores por contato/negócio/empresa | [DOC] parcial | 4895554-como-oganizar-e-preencher-campos ; 14659449-campos-obrigatorios-por-origem ; 13162835-filtros-em-contatos ; 12355881-... |
| Grupo de campos | conjunto de campos; visível por agrupador ou origem; "informações gerais" obrigatório | 1:N campos | [DOC] | 9086188-como-ocultar-grupos-de-campos |
| Regra de campo obrigatório | campo, etapas, status (Perdido) | N:1 origem | [DOC] | 14659449-... |
| Nota | texto rico; editável/excluível só por admin | N:1 negócio/contato (aparece no histórico do contato) | [DOC] | 7967746-como-adicionar-notas-nos-negocios |
| Lembrete | agenda, data, hora, título, descrição; evento externo | N:1 negócio; cópia sincronizada no Google/Outlook | [DOC] | 5746309-como-criar-um-lembrete |
| Arquivo (anexo) | nome, tamanho, tipo, data/hora de upload, usuário | N:1 contato | [DOC] | 13123117-anexos-em-contatos |
| Evento de histórico | tipo (criação de negócio, etapa, status, campo, tag, Instagram, nota, ligação, e-mail), data, responsável ou automático | N:1 contato/negócio | [DOC] | 9741298-... ; 11334931-... ; 5998273-como-filtrar-no-historico |
| Chat | canal (WhatsApp, WhatsApp Official, Instagram), dispositivo, atendente, setor, status, tag | N:1 contato; permissões por usuário | [DOC] | 13868979-... ; 10374326-... |
| Visualização (Visão Única) | nome, cor, ícone, compartilhada ou não, até 100 origens | N:N origens; N:1 usuário criador | [DOC] | 10508425-... ; 10508818-... |
| Configuração de distribuição | usuários, percentuais (soma 100%), contador por usuário | N:1 origem | [DOC] | 8113895-... |
| Regra de atribuição de ganho | restringir Ganho a admin; condições (tags, atividades concluídas por tipo e quantidade), E/OU | N:1 origem | [DOC] | 7970909-... |
| Regra de alerta de tempo | regra geral (Atenção, Crítico) e exceções por etapa | N:1 origem | [DOC] | 15181526-... |
| Integração | passo 4 define "etapa para criação"; mapeamento de campos (incl. Tags) | N:1 origem | [DOC] | 10383780-... ; 8047618-... |
| Dashboard | modelo de origem, filtros padrão (grupo, origem, usuário, tags), data | 1:N charts | [DOC] | 8380801-... |
| Chart (indicador) | indicadores (1..N), variável, tempo, filtros, filtro quantitativo, formato, metas, opções de visualização, selo legado | N:1 dashboard | [DOC] | 17152245-... ; 13762374-... |
| Meta | valor por indicador do chart, formato por tipo | N:1 chart | [DOC] | 13762374-... |
| Importação/Exportação | registro com usuário, data, hora, arquivo | N:1 conta | [DOC] | 6863713-... ; 8456934-... |

### F.2 Diagrama ER (Mermaid)

Legenda: relações marcadas "DOC" estão confirmadas por documentação; "INF" são inferidas (cardinalidade, existência de tabela de junção ou atributo). O diagrama descreve o comportamento observável, não a arquitetura interna da Clint.

```mermaid
erDiagram
    CONTA ||--o{ USUARIO : "DOC possui"
    CONTA ||--o{ GRUPO_ORIGENS : "DOC possui"
    CONTA ||--o{ TAG : "DOC possui"
    CONTA ||--o{ MODELO_ETAPAS : "DOC possui"
    CONTA ||--o{ DASHBOARD : "DOC possui"
    CONTA ||--o{ MOTIVO_PERDA_PADRAO : "DOC define"
    GRUPO_ORIGENS ||--|{ ORIGEM : "DOC agrupa (obrigatorio)"
    ORIGEM ||--|{ ETAPA : "DOC tem (min 2: Base e Fechado)"
    MODELO_ETAPAS ||--|{ ETAPA_MODELO : "DOC tem"
    ETAPA_MODELO ||--o{ ATIVIDADE_MODELO : "DOC tem cadencia"
    MODELO_ETAPAS |o--o{ ORIGEM : "DOC aplicado a (ou customizada)"
    ETAPA ||--o{ ATIVIDADE_MODELO : "INF copia local na origem customizada"
    ORIGEM ||--o{ MOTIVO_PERDA : "DOC lista propria"
    ORIGEM ||--o{ REGRA_CAMPO_OBRIGATORIO : "DOC"
    ORIGEM ||--o| CONFIG_DISTRIBUICAO : "DOC"
    ORIGEM ||--o| REGRA_ATRIBUICAO_GANHO : "DOC"
    ORIGEM ||--o| REGRA_ALERTA_TEMPO : "DOC"
    ORIGEM ||--o{ INTEGRACAO : "DOC etapa para criacao"
    ORIGEM }o--o{ USUARIO : "DOC permissao de acesso"
    VISUALIZACAO }o--o{ ORIGEM : "DOC ate 100 origens"
    USUARIO ||--o{ VISUALIZACAO : "INF cria"
    CONTATO ||--o{ NEGOCIO : "DOC 0..N negocios simultaneos"
    ORGANIZACAO |o--o{ CONTATO : "DOC vinculo"
    ORIGEM ||--o{ NEGOCIO : "DOC contem"
    ETAPA ||--o{ NEGOCIO : "DOC etapa atual"
    USUARIO |o--o{ NEGOCIO : "DOC dono (opcional na pratica)"
    MOTIVO_PERDA |o--o{ NEGOCIO : "DOC quando Perdido"
    NEGOCIO ||--o{ ATIVIDADE_NEGOCIO : "DOC instancias e customizadas"
    ATIVIDADE_MODELO |o--o{ ATIVIDADE_NEGOCIO : "INF origem da instancia"
    USUARIO |o--o{ ATIVIDADE_NEGOCIO : "DOC concluiu"
    NEGOCIO ||--o{ NOTA : "DOC"
    NEGOCIO ||--o{ LEMBRETE : "DOC"
    CONTATO ||--o{ EVENTO_HISTORICO : "DOC"
    NEGOCIO ||--o{ EVENTO_HISTORICO : "DOC"
    CONTATO }o--o{ TAG : "DOC aplica (cardinalidade INF)"
    CONTATO ||--o{ ARQUIVO : "DOC 25MB por arquivo"
    CONTATO ||--o{ CHAT : "DOC WhatsApp, Official, Instagram"
    GRUPO_CAMPOS ||--|{ CAMPO_PERSONALIZADO : "DOC"
    CAMPO_PERSONALIZADO ||--o{ VALOR_CAMPO : "INF armazenamento de valores"
    CONTATO ||--o{ VALOR_CAMPO : "INF"
    NEGOCIO ||--o{ VALOR_CAMPO : "INF"
    ORGANIZACAO ||--o{ VALOR_CAMPO : "INF"
    REGRA_CAMPO_OBRIGATORIO }o--|| CAMPO_PERSONALIZADO : "DOC"
    DASHBOARD ||--o{ CHART : "DOC"
    CHART ||--o{ META : "DOC por indicador"

    NEGOCIO {
        string status "DOC Aberto Ganho Perdido"
        decimal valor "DOC"
        string moeda "DOC herdada da origem"
        datetime criado_em "DOC"
        datetime entrou_na_etapa_em "DOC tempo na etapa"
        datetime entrou_na_origem_em "DOC tempo na origem"
        datetime ultima_atualizacao "DOC"
        datetime ganho_em "DOC editavel so admin"
        bool arquivado "DOC"
    }
    CONTATO {
        string nome "DOC"
        string telefone "DOC chave de chat"
        string email "DOC validador"
        string instagram "DOC no historico"
    }
    ATIVIDADE_MODELO {
        string titulo "DOC"
        string tipo "DOC WhatsApp Instagram ligacao email agendamento tarefa reuniao"
        int dia_relativo "DOC desde entrada na etapa"
        text script "DOC"
    }
    CONFIG_DISTRIBUICAO {
        string usuarios "DOC"
        int percentual "DOC soma 100"
        int contador "DOC so automaticos"
    }
```

### F.3 Regras do modelo de dados

- Múltiplos negócios por contato: permitido e comum; um contato pode ter vários negócios em andamento em etapas/origens diferentes. Causas: integrações (Webhook, Hotmart), criação manual via WhatsApp, importações, automações. Nenhuma trava nativa documentada; recomendação é revisar automações, fluxos manuais e integrações. [DOC] 11334931-por-que-um-contato-pode-ter-mais-de-um-negocio-em-andamento-na-clint ; 8092285-entenda-a-diferenca-de-contato-e-negocio
- Contato x negócio: contato = dados pessoais; negócio = contato em uma origem vinculado a produto/ação. [DOC] 8092285-...
- Identidade/duplicidade: e-mail é "um dos validadores" [DOC] 5679776-como-alterar-o-e-mail-do-contato; duplicados reconhecidos por e-mail igual ou telefone igual nos exemplos de importação [DOC] 6634184-como-fazer-a-mescla-de-contatos; telefone é chave do chat (trocar telefone com conversa gera escolha entre criar negócio, tag ou excluir) [DOC] 9612709-como-alterar-o-telefone-do-contato. Normalização de telefone: não documentada.
- Mesclagem: listagem mostra quantidade de duplicados; mescla um a um (escolhendo campos) ou em lote com ordem de priorização (Adicionados por último/primeiro, Atualizados por último/primeiro); importação combina dados de arquivos diferentes do mesmo contato, priorizando o e-mail mais recente. [DOC] 6634184-... Destino de negócios/chats: não documentado.
- Organizações na importação: chave = Nome da Empresa; mesmo nome no CSV gera uma organização; campos não nulos prevalecem; contato que muda de empresa é revinculado sem alterar a organização anterior. [DOC] 8456934-como-importar-contatos-na-clint
- Tipos de campos personalizados citados: texto, número (com Maior que/Menor que), data, texto rico (formatação, quebra de linha, vira nota), monetário (filtro quantitativo e metas em moeda), campos de integração de checkout (ex.: Hotmart). Campos pertencem a Contato, Negócio ou Empresa. Grupos de campos com visibilidade por agrupador/origem; grupo "informações gerais" obrigatório. Campos podem ser criados durante a importação ("+ Adicionar campo"). [DOC] 4895554-como-oganizar-e-preencher-campos ; 14659449-campos-obrigatorios-por-origem ; 13162835-filtros-em-contatos ; 12355881-como-criar-um-indicador-personalizado ; 9086188-como-ocultar-grupos-de-campos ; 8456934-... Lista completa de tipos (seleção, múltipla escolha, booleano etc.): não documentada neste grupo.
- Etiquetas (tags): nome e cor; criadas em Configurações gerais > Tags ou na ação em massa; aplicadas pelo card, pelo contato, em massa ou por mapeamento de formulário; excluir na conta remove de todos. Filtro com/sem e lógica E/OU. [DOC] 6879867-como-gerenciar-tags ; 5949255-como-realizar-acoes-em-massa-nos-contatos ; 8047618-como-inserir-tag-em-contatos-de-acordo-com-o-preenchimento-do-seu-formulario ; 13162835-...
- Motivos de perda: lista padrão da conta copiada para novas origens; cada origem edita a sua; selecionado só quando status = Perdido; registrado no histórico; disponível como filtro ("Motivo de perda") e como base para análise. [DOC] 5599489-como-configurar-os-seus-motivos-de-perda ; 13162835-...
- Filtros e segmentações: campos (Contato/Negócio/Empresa) com 6 operadores + Maior/Menor que para numéricos; E/OU; tags E/OU; mais filtros (motivo de perda, data de criação, origens, status, etapa, dono, com/sem negócio, telefone, campanhas SMS/Voz); na pipeline, quantidade de atividades na etapa e dias parado; Atendimento filtra chats por origem/etapa, dono (padrão: usuário logado) e status (padrão: Aberto). Segmentos salvos: não documentados. [DOC] 13162835-... ; 12881814-filtros-em-negocios ; 5764258-tour-pela-origem ; 10374326-... ; 13402079-...
- Busca: campo de busca na origem por nome, telefone ou e-mail; busca de grupos/origens no menu (ocultos não aparecem); busca de modelos por nome; busca de arquivos por nome. [DOC] 5764258-... ; 8113576-... ; 10362123-... ; 13123117-...
- Importação: CSV (arrastar, arquivo, Google Drive, link da web), mapeamento, prévia, registro em Importação/Exportação; mínimo Nome ou Telefone ou Email; dono e tags podem vir em colunas; distribuição automática não se aplica. [DOC] 8456934-... ; 8113895-...
- Exportação: contatos selecionados para CSV (só admin), registro com usuário/data/hora; negócios pela origem; dados de chart em CSV. [DOC] 6863713-... ; 5764258-... ; 17152245-...
- Distribuição de oportunidades (rodízio): por origem, entre usuários selecionados, percentual igual automático ou personalizado (soma 100%); contador por usuário (só negócios automáticos), reset manual irreversível; não vale para importação e criação manual; regra de grupo com checkout ("mesmo dono") prevalece. Algoritmo: não documentado. [DOC] 8113895-... Distribuição manual: seleção de quantidade + filtro "sem dono". [DOC] 9548970-acao-em-massa-de-dono-para-leads-ja-cadastrados-na-origem
- Gestão de responsáveis: dono manual no card ou no funil; dono automático ao concluir atividade; troca em massa; regras macro "mesmo dono do contato" para negócios de integrações (exceto compras aprovadas e assinaturas ativas, que entram sem dono); atribuição de ganho condicional ao dono; visibilidade "só negócios dos quais é dono" é uma permissão. [DOC] 4891374-como-adicionar-um-dono-ao-negocio ; 7897396-regras-de-dono-do-negocio ; 7970909-... ; 10514043-...
- Arquivamento: origens/grupos arquivados com usuário e data; negócios arquivados por regras de checkout, desarquiváveis por admin. [DOC] 8985468-... ; 7142808-...
- Exclusão: contato excluído e recriado mantém histórico anterior. [DOC] 4891422-como-excluir-um-negocio-ou-contato

### F.4 Indicadores, dashboards, relatórios e métricas (com cálculo)

| Indicador / relatório | Onde aparece | Como é calculado | Fonte |
|---|---|---|---|
| Novos negócios | Indicadores (página legada), bloco Negócios | "novos negócios criados no período selecionado" (contagem por data de criação) [DOC] | 5173348-como-acompanhar-meus-indicadores-pela-plataforma |
| Negócios perdidos (qtd e valor total) | idem | contagem e soma de valor dos perdidos no período; base de data não dita [DOC parcial]; cálculo da data: não documentado | 5173348-... |
| Negócios ganhos (qtd e valor total) | idem | contagem e soma de valor dos ganhos; atribuição ao usuário que realizou a ação [DOC] | 5173348-... |
| Ciclo médio de vendas | idem | cálculo não documentado | 5173348-... |
| Indicadores de Ligações, Atividades e Funil | idem | "indicadores de performance da sua equipe"; contabilizados pelo usuário que realizou a ação, não pelo dono; dependem de marcar atividades como concluídas. Métricas específicas: cálculo não documentado | 5173348-... |
| Dashboard "Visão Geral" | Indicadores > Novo Dashboard | conteúdo e cálculos não documentados | 8380801-como-adicionar-um-dashboard-de-indicadores-na-clint |
| Dashboard "Atendimento de WhatsApp" | idem | conteúdo e cálculos não documentados | 8380801-... |
| Dashboard "Indicadores para High Ticket" | idem | conteúdo e cálculos não documentados | 8380801-... |
| Indicadores do construtor: negócios ganhos, atividades concluídas, ligações realizadas, "entre muitos outros" | Novo chart | contagem por dimensão de tempo escolhida (criação, mudança de etapa, ganho, execução); recorte por variável (usuário, origem, tipo de objeção); filtros (usuário, origem, tag...). A base de tempo altera o resultado [DOC]. Fórmulas de cada indicador: cálculo não documentado | 12355881-como-criar-um-indicador-personalizado ; 17152245-como-criar-e-editar-um-indicador-personalizado |
| Filtro quantitativo (soma/média de campos monetários e numéricos) | Novo chart | soma ou média do campo escolhido sobre os registros filtrados; ex.: média do preço de produtos, soma de créditos SMS utilizados [DOC] | 12355881-... ; 12361575-como-editar-personalizar-um-indicador |
| Desempenho por vendedor | Indicadores | via variável "usuário"; ganho creditado ao dono só se cumprir condições de atribuição de ganho; no legado, crédito ao usuário que executou a ação. Cálculo específico não documentado | 7970909-como-funciona-a-atribuicao-de-ganho-automatica-para-um-dono-de-negocio ; 5173348-... ; 17152245-... |
| Desempenho por funil/origem | Indicadores; pipeline | variável/filtro origem e grupo de origem; na pipeline, quantidade de negócios e valor negociado por etapa conforme filtros [DOC]. Taxa entre etapas: cálculo não documentado | 8380801-... ; 5764258-tour-pela-origem |
| Formato Funil | chart | aceita só 1 indicador; método de cálculo das etapas do funil não documentado | 13762374-como-acompanhar-metas-e-projecoes-nos-indicadores |
| Motivos de perda (análise) | filtro "Motivo de perda"; variável "tipo de objeção" no chart | contagem por motivo inferida da variável [INF]; cálculo não documentado | 5599489-... ; 12355881-... |
| Taxa de conversão | citada como objetivo dos motivos de perda e como exemplo de Painel KPI | cálculo não documentado | 5599489-... ; 13762374-... |
| Taxa de fechamento, Ticket médio, Receita total, MRR, Leads gerados | exemplos de Painel KPI | cálculo não documentado | 13762374-... |
| Tempo de resposta | citado na distribuição ("identificar quem possui o menor tempo de resposta") e nas notificações | cálculo não documentado | 8113895-distribuicao-de-dono-automatica ; 8114108-como-ativar-as-notificacoes-na-clint |
| Tempo de negociação: tempo na etapa, tempo na origem, tempo do negócio | card na pipeline; listagem de contatos | tempo decorrido desde entrada na etapa atual / desde associação à origem [DOC]; "tempo do negócio" na listagem: cálculo não documentado | 5764258-... ; 5945703-modulo-de-contatos-visao-geral |
| Dias parado na etapa / quantidade de atividades na etapa | filtros da pipeline; card | quantidade de dias na etapa atual; total de atividades registradas na etapa atual [DOC]. Se atividade zera "parado": não documentado | 5764258-... |
| Última atualização | card | tempo desde última alteração em campos, etapa ou atividade [DOC] | 5764258-... |
| Alerta de tempo (Atenção/Crítico) | Kanban | tempo parado na etapa comparado aos limites da regra geral ou exceção da etapa [DOC] | 15181526-como-configurar-alerta-visual-de-tempo-nas-etapas-de-negocios |
| Soma de valor por etapa (Visão Única) | topo de cada etapa | soma dos valores dos negócios na moeda da conta; "+N" = nº de outras moedas; hover mostra soma por moeda [DOC] | 10514043-como-funciona-a-visao-unica-de-origens |
| Contador da distribuição | Configurações > Distribuição de dono | nº de negócios recebidos automaticamente por usuário desde o último reset; ignora manuais/importados; não diminui com exclusão/movimentação [DOC] | 8113895-... |
| Metas | aba Opções do chart | valor fixo por indicador; linha no gráfico; formato por tipo (monetário, quantidade, percentual, tempo) [DOC] | 13762374-... |
| Previsão (Projeção normal / dias úteis) | aba Visualização do chart | "utiliza o desempenho atual do indicador para estimar o resultado até o final do período"; normal usa dias corridos incluindo sábado e domingo; dias úteis ignora sábado e domingo [DOC]. Fórmula exata: não documentada; provável extrapolação linear valor_atual / dias_decorridos x dias_do_período [INF] | 13762374-... |
| Detalhes (drill-down) | qualquer chart | lista os registros individuais que compõem o valor agregado clicado [DOC] | 14979547-como-visualizar-detalhes-dos-indicadores |
| Exportar dados do chart | menu do chart | CSV dos dados do chart [DOC]; colunas não documentadas | 17152245-... |
| Gráficos da Aura | conversa com a Aura | gerados a partir de pergunta; cálculo não documentado | 17152245-... |
| Indicadores personalizados (legado) | charts antigos com selo "legado" | continuam funcionando; "Recriar na nova versão" migra [DOC] | 17152245-... |
| UTMs (origem de campanha) | artigo conceitual na coleção Indicadores | uso nos indicadores da Clint não documentado | 7943873-a-importancia-das-utms-e-do-rastreamento-de-leads |

### F.5 Central de Modelos: modelos prontos citados

| Modelo citado | Tipo | O que contém segundo o artigo | Fonte |
|---|---|---|---|
| Modelos de etapas e atividades "para infoprodutores, prestadores de serviço e outros segmentos" | funil + cadência | etapas da pipeline e atividades estruturadas com script; nomes e conteúdo individuais não citados em texto | 10362123-como-funciona-a-central-de-modelos-da-clint |
| Exemplos de uso "high ticket, low ticket" | funil + cadência (criados pelo usuário) | citados só como exemplos de modelos que o usuário pode criar | 10365143-como-criar-um-novo-modelo-de-etapas-e-atividades-na-central-de-modelos |
| Modelo padrão implícito ("NOVO MODELO") | funil mínimo | duas etapas: início ("Base") e fim ("Fechado") | 10365143-... ; 13916097-como-criar-uma-nova-origem-de-negocios |
| Exemplo de mapeamento "Base" para "Prospecção" | troca de modelo | ilustra etapa "Prospecção" em modelo de destino | 10369976-como-alterar-o-modelo-de-etapas-e-atividades-de-uma-origem |
| Exemplo de grupo de origens de produto | estrutura de origens (não é modelo da Central) | Cartão Recusado, Compras Aprovadas, Compras Expiradas, Super Interessados, Prospecção Ativa | 8112938-entenda-o-que-sao-agrupadores-de-origens |
| Dashboard "Visão Geral" | modelo de dashboard (Indicadores, não Central de Modelos) | conteúdo não descrito em texto | 8380801-... |
| Dashboard "Atendimento de WhatsApp" | modelo de dashboard | conteúdo não descrito em texto | 8380801-... |
| Dashboard "Indicadores para High Ticket" | modelo de dashboard | conteúdo não descrito em texto | 8380801-... |

Modelos de automação: nenhum artigo deste grupo cita modelos prontos de automação na Central de Modelos. A Central, nestes artigos, só contém modelos de etapas e atividades. [DOC por omissão]

---

## E. Linhas CSV

```csv
id,modulo,funcionalidade,objetivo,status_evidencia,plano_ou_restricao,fonte_url,atualizado_em,aplicacao_studio_gestao,complexidade,confianca
CRM-001,Central de Modelos,Central de Modelos de etapas e atividades,"Biblioteca de modelos de pipeline e cadência com abas, categorias, busca, duplicar e excluir",Confirmada por documentação oficial,Plano não documentado,https://ajuda.clint.digital/pt-BR/articles/10362123-como-funciona-a-central-de-modelos-da-clint,2025-01-29,"Funis prontos por serviço: noiva, madrinhas, social, curso, mentoria",media,alta
CRM-002,Central de Modelos,Criar modelo de etapas e atividades,"Montar etapas e atividades (WhatsApp, Instagram, ligação, e-mail, agendamento, tarefa, reunião) com dia relativo e script",Confirmada por documentação oficial,"Mínimo 2 etapas; modelos ilimitados",https://ajuda.clint.digital/pt-BR/articles/10365143-como-criar-um-novo-modelo-de-etapas-e-atividades-na-central-de-modelos,2025-10-08,Cadência de follow-up de noivas relativa à entrada na etapa,media,alta
CRM-003,Central de Modelos,Editar modelo na Central,"Alterar modelo com propagação a todas as origens, mover ou excluir negócios de etapas removidas, desfazer 1 nível",Confirmada por documentação oficial,"Exclusão de negócios irreversível; desfazer só última alteração",https://ajuda.clint.digital/pt-BR/articles/10366168-como-editar-um-modelo-de-etapas-e-atividades,2025-08-05,Atualizar funil padrão de noivas com migração de negócios,alta,alta
CRM-004,Origens,Editar modelo a partir da origem,"Salvar na origem (customizada), no modelo atual ou como novo modelo",Confirmada por documentação oficial,Excluir negócios em uma origem exclui nas demais do mesmo modelo,https://ajuda.clint.digital/pt-BR/articles/10366387-como-editar-um-modelo-de-etapas-e-atividades-a-partir-de-uma-origem,2025-08-06,Ajuste local de funil sem afetar o padrão,alta,alta
CRM-005,Origens,Trocar modelo da origem,Substituir modelo mapeando etapas antigas para novas,Confirmada por documentação oficial,Origem customizada perde estrutura se não salvar como modelo antes,https://ajuda.clint.digital/pt-BR/articles/10369976-como-alterar-o-modelo-de-etapas-e-atividades-de-uma-origem,2025-08-05,Migrar funil de cursos para novo processo,media,alta
CRM-006,Central de Modelos,Compartilhar e importar modelo entre contas,Trocar modelos entre contas Clint por link,Confirmada por documentação oficial,Sincronização após importação não documentada,https://ajuda.clint.digital/pt-BR/articles/10374984-como-compartilhar-e-importar-um-modelo-de-etapas-e-atividades-da-clint,2025-01-29,Entregar funil pronto a mentoradas,media,alta
CRM-007,Negócios,Atividades no negócio (modelo e customizadas),"Executar cadência, sobrescrever atividade por negócio, reverter ao modelo, editar data e hora",Confirmada por documentação oficial,Sem reordenação dentro do negócio,https://ajuda.clint.digital/pt-BR/articles/10370330-como-funcionam-as-atividades-dentro-de-um-um-negocio,2025-08-05,Ajustar datas de uma noiva específica sem mudar o padrão,media,alta
CRM-008,Origens,Criar origem (simples ou com modelo),Criar canal/pipeline dentro de um grupo,Confirmada por documentação oficial,Permissão específica para criar com modelo (nome só em imagem),https://ajuda.clint.digital/pt-BR/articles/13916097-como-criar-uma-nova-origem-de-negocios,2026-03-04,"Origens Instagram, indicação, feira de noivas, site",baixa,alta
CRM-009,Origens,Grupos (agrupadores) de origens,"Organizar origens com nome, cor, ícone, ordem, ocultar e busca",Confirmada por documentação oficial,Toda origem precisa de grupo,https://ajuda.clint.digital/pt-BR/articles/8113576-como-organizar-suas-origens,2026-09-16,"Grupos Noivas, Social, Cursos, Mentorias",baixa,alta
CRM-010,Origens,Arquivar e desarquivar origens e grupos,Tirar funis antigos de circulação sem excluir,Confirmada por documentação oficial,Origem arquivada com grupo só volta desarquivando o grupo,https://ajuda.clint.digital/pt-BR/articles/8985468-como-arquivar-e-desarquivar-origens,2025-04-29,Arquivar turmas encerradas,baixa,alta
CRM-011,Origens,Visão Única de Origens,"Funil consolidado de várias origens com agrupamento de etapas por nome e posição",Confirmada por documentação oficial,Máximo 100 origens por Visualização,https://ajuda.clint.digital/pt-BR/articles/10514043-como-funciona-a-visao-unica-de-origens,2025-02-28,Visão única de todas as noivas do ano,alta,alta
CRM-012,Origens,Aviso de etapa excluída com integração,Alertar e cair na etapa Base até corrigir a integração,Confirmada por documentação oficial,Não documentado,https://ajuda.clint.digital/pt-BR/articles/10383780-aviso-relacionado-a-exclusao-de-etapa-com-integracao,2025-01-27,Fallback de leads do site para primeira etapa,baixa,alta
CRM-013,Negócios,Pipeline da origem e card do negócio,"Kanban com filtros, contagem e valor por etapa, ações rápidas e tempos do negócio",Confirmada por documentação oficial,VOIP depende de saldo,https://ajuda.clint.digital/pt-BR/articles/5764258-tour-pela-origem,2026-09-16,Kanban de noivas com tempo parado e valor por etapa,media,alta
CRM-014,Negócios,Alerta visual de tempo na etapa,"Limites Atenção e Crítico por funil e exceções por etapa",Confirmada por documentação oficial,Crítico maior que Atenção; só visual,https://ajuda.clint.digital/pt-BR/articles/15181526-como-configurar-alerta-visual-de-tempo-nas-etapas-de-negocios,2026-05-25,Destacar orçamentos sem retorno,baixa,alta
CRM-015,Negócios,Preview de Atendimento no card,"Última mensagem, status de leitura, canal, horário e atendente no card",Confirmada por documentação oficial,Respeita permissão de chat,https://ajuda.clint.digital/pt-BR/articles/13868979-preview-de-atendimento-visualize-as-ultimas-mensagens-direto-no-card-do-negocio,2026-02-26,Ver no Kanban quem espera resposta,media,alta
CRM-016,Negócios,Próximo negócio,"Avançar e retornar entre negócios respeitando origem, etapa e filtros",Confirmada por documentação oficial,Não documentado,https://ajuda.clint.digital/pt-BR/articles/13402079-como-funciona-a-navegacao-de-proximo-negocio-na-clint,2026-01-27,Fila de follow-up para a recepção,media,alta
CRM-017,Negócios,Criar negócio manualmente,Criar card com origem e etapa e dados do contato,Confirmada por documentação oficial,Não documentado,https://ajuda.clint.digital/pt-BR/articles/4886908-como-adicionar-negocios-manualmente-na-clint,2026-09-16,Cadastro rápido de noiva por telefone,baixa,alta
CRM-018,Negócios,Abas e atalhos do negócio,"Atividades, Contato, Empresa, Negócio, Histórico, Arquivos e atalhos de ligação, chat, e-mail, agenda, lembrete e nota",Confirmada por documentação oficial,Agenda Google/Microsoft; VOIP com saldo,https://ajuda.clint.digital/pt-BR/articles/9741298-como-funciona-um-negocio,2026-07-01,Aba de dados do evento e prova de 1h30,media,alta
CRM-019,Negócios,Mover negócio de etapa ou origem,"Arrastar, confirmar etapa no card, concluir atividade ou trocar origem",Confirmada por documentação oficial,Campos obrigatórios podem bloquear,https://ajuda.clint.digital/pt-BR/articles/4891377-como-alterar-negocios-de-etapa-ou-de-origem,2025-05-09,Avançar noiva ao concluir prova,baixa,alta
CRM-020,Negócios,Status do negócio,"Aberto, Ganho e Perdido com motivo",Confirmada por documentação oficial,Ganho pode ser restrito a admin,https://ajuda.clint.digital/pt-BR/articles/4891402-como-alterar-o-status-de-um-negocio,2024-09-11,Ganho = contrato e sinal pago,baixa,alta
CRM-021,Origens,Motivos de perda,Lista padrão da conta e lista por origem; seleção ao perder,Confirmada por documentação oficial,Não documentado,https://ajuda.clint.digital/pt-BR/articles/5599489-como-configurar-os-seus-motivos-de-perda,2025-05-09,"Data indisponível, preço, outra maquiadora",baixa,alta
CRM-022,Origens,Campos obrigatórios por origem,"Exigir campos por etapa e ao marcar Perdido, com modal Salvar e mover",Confirmada por documentação oficial,"Só texto, número e data; por origem",https://ajuda.clint.digital/pt-BR/articles/14659449-campos-obrigatorios-por-origem,2026-04-17,Exigir data do casamento antes do orçamento,media,alta
CRM-023,Negócios,Excluir negócio ou contato,Remover registros pela pipeline ou listagem,Confirmada por documentação oficial,Histórico preservado se contato voltar,https://ajuda.clint.digital/pt-BR/articles/4891422-como-excluir-um-negocio-ou-contato,2025-05-09,Exclusão lógica com trilha de auditoria,baixa,alta
CRM-024,Negócios,Ações em massa em negócios,"Etapa, dono, status com motivo, origem, tags e exclusão em lote",Confirmada por documentação oficial,Permissão de ações em massa ou admin,https://ajuda.clint.digital/pt-BR/articles/5705212-como-realizar-acao-em-massa-nos-negocios,2026-09-16,Encerrar em lote noivas sem resposta,baixa,alta
CRM-025,Negócios,Notas,Registrar notas formatadas no histórico; texto rico vira nota,Confirmada por documentação oficial,Editar/excluir só admin,https://ajuda.clint.digital/pt-BR/articles/7967746-como-adicionar-notas-nos-negocios,2024-09-12,Preferências e alergias da cliente,baixa,alta
CRM-026,Negócios,Lembretes,Criar lembrete na agenda externa com link do negócio e WhatsApp,Confirmada por documentação oficial,Exige conexão Google ou Microsoft,https://ajuda.clint.digital/pt-BR/articles/5746309-como-criar-um-lembrete,2026-06-09,Lembrete de contato 60 dias antes do casamento,media,alta
CRM-027,Negócios,Agendar reunião em outra agenda,Marcar reunião na agenda de outra pessoa via Google,Confirmada por documentação oficial,Depende de acesso no Google,https://ajuda.clint.digital/pt-BR/articles/8194863-como-agendar-reuniao-em-outra-agenda,2024-09-12,Recepção agenda prova na agenda da maquiadora,media,media
CRM-028,Negócios,Atribuição de ganho automática,Creditar ganho ao dono só se cumprir condições de tags/atividades,Confirmada por documentação oficial,Ajustes de data/usuário do ganho só admin,https://ajuda.clint.digital/pt-BR/articles/7970909-como-funciona-a-atribuicao-de-ganho-automatica-para-um-dono-de-negocio,2026-09-16,Base para comissão de consultoras,media,alta
CRM-029,Negócios,Dono do negócio manual,Definir responsável no card ou no funil; automático ao concluir atividade,Confirmada por documentação oficial,Não documentado,https://ajuda.clint.digital/pt-BR/articles/4891374-como-adicionar-um-dono-ao-negocio,2024-09-12,Consultora responsável pela noiva,baixa,alta
CRM-030,Negócios,Regras de dono do negócio (macro),Manter mesmo dono para o contato em negócios de integrações,Confirmada por documentação oficial,Não vale para compras aprovadas e assinaturas ativas,https://ajuda.clint.digital/pt-BR/articles/7897396-regras-de-dono-do-negocio,2024-09-12,Mesma consultora para noiva e madrinhas,media,alta
CRM-031,Origens,Distribuição de dono automática,"Rodízio por percentual entre usuários com contador e reset",Confirmada por documentação oficial,"Só admin; soma 100%; não vale para importação/manual",https://ajuda.clint.digital/pt-BR/articles/8113895-distribuicao-de-dono-automatica,2026-09-16,Dividir leads de noivas entre consultoras,media,alta
CRM-032,Origens,Distribuição manual em massa de dono,Distribuir negócios existentes por quantidade e filtro sem dono,Confirmada por documentação oficial,Depende de ação em massa,https://ajuda.clint.digital/pt-BR/articles/9548970-acao-em-massa-de-dono-para-leads-ja-cadastrados-na-origem,2024-09-12,Redistribuir carteira de consultora que saiu,baixa,alta
CRM-033,Origens,Permissão de usuários por origem,Restringir quem vê cada origem,Confirmada por documentação oficial,Só admin define; lista vazia = sem restrição,https://ajuda.clint.digital/pt-BR/articles/8114083-permissao-de-usuarios-por-origem,2026-09-16,Professoras veem só funis de cursos,media,alta
CRM-034,Negócios,Notificações de negócio e mensagens,"E-mail de novo negócio e de mudança de status por origem; alerta sonoro de mensagens",Confirmada por documentação oficial,Por origem,https://ajuda.clint.digital/pt-BR/articles/8114108-como-ativar-as-notificacoes-na-clint,2026-09-16,Avisar consultora de nova noiva,baixa,alta
CRM-035,Contatos,Contato x negócio e múltiplos negócios,Um contato com vários negócios simultâneos; rastrear causa no histórico,Confirmada por documentação oficial,Sem trava nativa documentada,https://ajuda.clint.digital/pt-BR/articles/11334931-por-que-um-contato-pode-ter-mais-de-um-negocio-em-andamento-na-clint,2025-05-09,Mesma cliente como noiva e depois aluna,media,alta
CRM-036,Contatos,Módulo de Contatos,Listagem com negócios vinculados e histórico,Confirmada por documentação oficial,Não documentado,https://ajuda.clint.digital/pt-BR/articles/5945703-modulo-de-contatos-visao-geral,2026-09-16,Ficha única da cliente,baixa,alta
CRM-037,Contatos,Criar e editar contato; negócio para contato existente,Cadastro manual com criação opcional de negócio,Confirmada por documentação oficial,Não documentado,https://ajuda.clint.digital/pt-BR/articles/5949249-como-adicionar-um-contato-manualmente-na-clint,2026-09-16,Cadastrar madrinha com negócio vinculado,baixa,alta
CRM-038,Contatos,Alterar e-mail e organização,Trocar e-mail/organização com busca em registros existentes,Confirmada por documentação oficial,Substituição sobrescreve dados do contato,https://ajuda.clint.digital/pt-BR/articles/5679776-como-alterar-o-e-mail-do-contato,2024-09-12,Vincular noivas a cerimonialista parceira,media,media
CRM-039,Contatos,Alterar telefone com conversas existentes,"Escolher entre criar negócio, inserir tag ou excluir contato/atendimento",Confirmada por documentação oficial,Não documentado,https://ajuda.clint.digital/pt-BR/articles/9612709-como-alterar-o-telefone-do-contato,2024-07-15,Noiva que troca de número,media,media
CRM-040,Contatos,Filtros em contatos e negócios,"Campos com operadores, E/OU, tags e mais filtros",Confirmada por documentação oficial,Segmentos salvos não documentados,https://ajuda.clint.digital/pt-BR/articles/13162835-filtros-em-contatos,2026-04-24,Segmentar noivas por mês do casamento,media,alta
CRM-041,Contatos,Filtro por origem e etapa em Contatos e Atendimento,Filtrar contatos e chats por origem/etapa e agir em massa,Confirmada por documentação oficial,Etapa exige origem selecionada,https://ajuda.clint.digital/pt-BR/articles/10374326-como-utilizar-o-filtro-de-origens-e-etapas-no-modulo-de-contatos-e-atendimento,2025-01-29,Mover chats de contratadas para setor Produção,baixa,alta
CRM-042,Contatos,Ações em massa em contatos,"Criar negócio, tag, exportar e excluir em lote",Confirmada por documentação oficial,Exportar só admin,https://ajuda.clint.digital/pt-BR/articles/5949255-como-realizar-acoes-em-massa-nos-contatos,2026-09-16,Criar negócio de curso avançado para alunas do básico,baixa,alta
CRM-043,Contatos,Mescla de contatos,Unir duplicados um a um ou em lote com ordem de priorização,Confirmada por documentação oficial,Destino de negócios não documentado,https://ajuda.clint.digital/pt-BR/articles/6634184-como-fazer-a-mescla-de-contatos,2026-09-16,Unir cadastro do Instagram e do formulário,alta,alta
CRM-044,Contatos,Exportação de contatos e negócios,Exportar CSV com registro de quem exportou,Confirmada por documentação oficial,Contatos só admin,https://ajuda.clint.digital/pt-BR/articles/6863713-como-fazer-exportacao-de-contatos,2026-09-16,Lista de alunas para certificados com auditoria,baixa,alta
CRM-045,Contatos,Importação de contatos CSV,"Importar com mapeamento, criação de campos e regras de organização",Confirmada por documentação oficial,"Precisa Nome, Telefone ou Email",https://ajuda.clint.digital/pt-BR/articles/8456934-como-importar-contatos-na-clint,2026-03-03,Importar planilha histórica de clientes,media,alta
CRM-046,Contatos,Importar para atualizar negócios (procedimento),Criar negócios só para importados sem negócio via tag e filtro,Confirmada por documentação oficial,Procedimento manual,https://ajuda.clint.digital/pt-BR/articles/8601206-como-importar-contatos-para-atualizar-negocios,2025-04-17,Importação com opção de não duplicar negócio,baixa,alta
CRM-047,Origens,Limpar duplicados na origem (procedimento),Mesclar exportar remover cópias por e-mail excluir e reimportar,Confirmada por documentação oficial,Processo manual e destrutivo,https://ajuda.clint.digital/pt-BR/articles/9086391-como-limpar-dados-duplicados-na-origem,2024-06-03,Substituir por dedup nativo,baixa,alta
CRM-048,Contatos,Tags,"Criar, editar, excluir e aplicar etiquetas com cor",Confirmada por documentação oficial,Excluir remove de todos os contatos,https://ajuda.clint.digital/pt-BR/articles/6879867-como-gerenciar-tags,2026-09-16,"Tags Noiva 2026, Madrinha, VIP, Turma 03",baixa,alta
CRM-049,Contatos,Tag automática via formulário,Mapear resposta de formulário para Tags na integração,Confirmada por documentação oficial,Depende de integração,https://ajuda.clint.digital/pt-BR/articles/8047618-como-inserir-tag-em-contatos-de-acordo-com-o-preenchimento-do-seu-formulario,2026-09-16,Formulário do site define serviço de interesse,baixa,alta
CRM-050,Contatos,Anexos em contatos,"Upload, filtro, download e exclusão de arquivos por contato",Confirmada por documentação oficial,"25MB por arquivo; 4 permissões",https://ajuda.clint.digital/pt-BR/articles/13123117-anexos-em-contatos,2025-12-17,"Contrato, referências e comprovante de sinal",media,alta
CRM-051,Negócios,Campos e grupos de campos,Ordenar campos e ocultar grupos por agrupador ou origem,Confirmada por documentação oficial,Informações gerais obrigatórias,https://ajuda.clint.digital/pt-BR/articles/9086188-como-ocultar-grupos-de-campos,2024-09-12,Grupo Dados do evento só em funis de noivas,media,alta
CRM-052,Negócios,Histórico e filtros do histórico,Linha do tempo de ações com filtros e subcategorias,Confirmada por documentação oficial,Não documentado,https://ajuda.clint.digital/pt-BR/articles/5998273-como-filtrar-no-historico,2026-04-24,Linha do tempo da cliente,media,alta
CRM-053,Negócios,Negócios arquivados por checkout,Arquivar negócio substituído por evento de checkout,Confirmada por documentação oficial,Desarquivar só admin; artigo de 2023,https://ajuda.clint.digital/pt-BR/articles/7142808-negocios-arquivados,2023-03-20,Arquivar lista de espera quando aluna paga,media,media
CRM-054,Integrações,Pontuação de contato via ActiveCampaign,Trazer contatos conforme score do ActiveCampaign,Confirmada por documentação oficial,Depende do plano do ActiveCampaign,https://ajuda.clint.digital/pt-BR/articles/8036951-como-trabalhar-com-pontuacao-de-contato-no-activecampaing-integrado-com-a-clint,2026-09-16,Score nativo de interesse em cursos,media,alta
CRM-055,Indicadores,UTMs e rastreamento,Explicar parâmetros UTM para atribuição de campanhas,Não verificada,Uso na Clint não documentado,https://ajuda.clint.digital/pt-BR/articles/7943873-a-importancia-das-utms-e-do-rastreamento-de-leads,2023-07-25,Gravar UTM nos negócios de noivas,baixa,baixa
CRM-056,Indicadores,Indicadores legados (Negócios Ligações Atividades Funil),"Novos, ganhos, perdidos, ciclo médio e performance da equipe",Confirmada por documentação oficial,Contabiliza por quem executou a ação; artigo de 2024,https://ajuda.clint.digital/pt-BR/articles/5173348-como-acompanhar-meus-indicadores-pela-plataforma,2024-04-11,Painel inicial por linha de serviço,media,media
CRM-057,Indicadores,Dashboards a partir de modelos,"Criar dashboard por modelo com filtros padrão de grupo, origem, usuário e tags",Confirmada por documentação oficial,Módulo pode não estar disponível (acionar suporte),https://ajuda.clint.digital/pt-BR/articles/8380801-como-adicionar-um-dashboard-de-indicadores-na-clint,2026-09-16,"Dashboards Visão geral, Atendimento, Noivas, Cursos",media,alta
CRM-058,Indicadores,Indicador personalizado (construtor de charts),"Indicador, variável, tempo, filtros, filtro quantitativo e 10 formatos",Confirmada por documentação oficial,"Permissão; Pizza/Donut/Funil/KPI 1 indicador, Número 2",https://ajuda.clint.digital/pt-BR/articles/17152245-como-criar-e-editar-um-indicador-personalizado,2026-09-24,Pacotes ganhos por consultora e por mês,alta,alta
CRM-059,Indicadores,"Editar chart, ações, legado e Aura","Editar, duplicar, recarregar, exportar CSV, excluir, recriar legado e salvar gráfico da Aura",Confirmada por documentação oficial,Permissão de criar charts,https://ajuda.clint.digital/pt-BR/articles/12361575-como-editar-personalizar-um-indicador,2025-11-20,Perguntar à IA e salvar gráfico,alta,alta
CRM-060,Indicadores,Metas e projeções,"Meta por indicador e projeção normal ou por dias úteis",Confirmada por documentação oficial,Permissões listadas só em imagem; fórmula não documentada,https://ajuda.clint.digital/pt-BR/articles/13762374-como-acompanhar-metas-e-projecoes-nos-indicadores,2026-03-17,Meta mensal de faturamento e matrículas,media,alta
CRM-061,Indicadores,Detalhes dos indicadores (drill-down),Ver registros que compõem um valor clicado,Confirmada por documentação oficial,Não documentado,https://ajuda.clint.digital/pt-BR/articles/14979547-como-visualizar-detalhes-dos-indicadores,2026-07-02,Abrir lista de noivas perdidas por preço,media,alta
```
