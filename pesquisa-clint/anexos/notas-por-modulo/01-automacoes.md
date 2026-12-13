# Grupo 1: Automações, Atividades (cadência), Pipeline e Carteira Clint

Investigação funcional da central de ajuda da Clint CRM para referência do Studio Gestão.
Artigos lidos por inteiro: 54 de 54 listados em `groups/1_automacoes.txt`. Nenhum arquivo deixou de ser lido.
Para completar o motor de automações (seção F), consultei também dois artigos de outros grupos, sinalizados como "fora do grupo": https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao (2026-07-01) e https://ajuda.clint.digital/pt-BR/articles/15961131-como-criar-um-fluxo-de-automacao-em-campanhas-de-whatsapp (2026-07-17).

Legenda de evidência usada em todo o documento:
- **[D]** Confirmada por documentação oficial (o artigo diz explicitamente).
- **[I]** Inferência técnica (dedução minha; não é fato sobre a arquitetura interna da Clint).
- **[NV]** Não verificada (mencionada de passagem, sem detalhe, ou só visível em captura de tela que não foi aberta).

Ordem das seções: A (inventário), F (motor de automações, seção extra), B (regras e números), C (contradições), D (lacunas), E (CSV no fim).

---

## A. Inventário de funcionalidades

### Bloco 1: Módulo e construtor de automações

#### AUT-001 Contratação do módulo de Automações
1. Nome: Módulo de Automações (add-on contratável).
2. Módulo: Automações / Conta > Plano.
3. Objetivo: liberar o construtor de fluxos automáticos na conta.
4. Problema que resolve: processos comerciais manuais, lentidão no contato com leads.
5. Funcionamento: o módulo é ativado nas Configurações do plano; ao contratar, a conta recebe um Agente de IA incluso [D].
6. Fluxo operacional: menu superior **Automações** > modal > **Contratar agora** > Configurações do Plano; ou **Conta** > **Alterar plano** > **Editar Plano** > ativar o botão em **Automações** > **Atualizar Plano** > **Continuar Contratação** > **Atualizar plano** [D].
7. Dados necessários: dados de pagamento da conta.
8. Regras de negócio: só o perfil Administrador contrata [D]. Custo R$ 299,00/mês [D]. 1 Agente de IA liberado; agentes adicionais exigem contratação à parte [D].
9. Dependências: plano principal ativo.
10. Integrações: agentes de IA (contratação em artigo 12122677, fora do grupo).
11. Exceções: não documentado.
12. Limitações: R$ 299,00/mês; 1 agente incluso [D]. O artigo de marketing 18621500 diz que "todo plano tem pelo menos 1 agente de IA incluso" e que automações "já vêm no plano", o que conflita com o add-on pago (ver seção C).
13. Evidências: texto, vídeo (YouTube CUm5zjTbspc), 9 capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12044652-como-contratar-o-modulo-de-automacoes-na-clint (2025-09-11); https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp (2026-11-26).
15. Aplicação no Studio Gestão: tratar automações como recurso de plano (feature flag por conta/unidade), com 1 agente de IA de atendimento incluso para responder noivas e alunas de cursos.
16. Complexidade: baixa; é controle de plano e permissão.
17. Confiança: alta (preço pode ter mudado; artigo de 2025-09).

#### AUT-002 Criação de fluxo, rascunho, publicação e versões
1. Nome: Novo fluxo de automação (modo Editor).
2. Módulo: Automações.
3. Objetivo: montar um fluxo visual com gatilhos e blocos.
4. Problema que resolve: padronizar e executar sem intervenção humana passos do processo comercial.
5. Funcionamento: o fluxo nasce como rascunho; edições não afetam a operação até a publicação; cada publicação gera uma nova versão registrada em histórico; a execução usa a versão ativa publicada no momento em que o contato entra no fluxo [D].
6. Fluxo operacional: menu superior **Automações** > **Nova automação+** > nome > **Salvar** > modo **Editor** > **+ Novo gatilho** > **Salvar** > adicionar componentes > **Salvar** (rascunho) ou **Publicar** [D].
7. Dados necessários: nome do fluxo, pelo menos um gatilho.
8. Regras de negócio: contato que já entrou (ou está em atraso) não reavalia condições adicionadas depois; a nova versão vale só para quem entra após a publicação [D]. O fluxo só inicia quando o evento acontece "exatamente conforme definido" [D]. É preciso ter uma permissão de usuário ativa para criar automação (o nome aparece só em captura) [NV].
9. Dependências: módulo contratado (AUT-001).
10. Integrações: WhatsApp Oficial, SMS, Voz, Instagram, IA, Meta Ads, webhook.
11. Exceções: não documentado o que acontece com contatos em versões antigas quando um bloco é removido [NV].
12. Limitações: não documentado limite de fluxos ou de blocos.
13. Evidências: texto, vídeo (5C4uDU0okbY), capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint (2026-07-02).
15. Aplicação no Studio Gestão: versionar fluxos (ex.: "Noiva: pós-orçamento v3"), congelando a versão no momento de entrada de cada cliente, para não quebrar fluxos de noivas com casamento daqui a 10 meses quando o fluxo for editado.
16. Complexidade: alta; exige versionamento de grafo e execução por instância presa a uma versão.
17. Confiança: alta.

#### AUT-003 Gatilhos: configuração e lógica de múltiplos gatilhos
1. Nome: Gatilhos ("Iniciar quando...").
2. Módulo: Automações.
3. Objetivo: definir o evento que inicia o fluxo.
4. Problema que resolve: disparo automático a partir de eventos de CRM, WhatsApp, Instagram, campos e datas.
5. Funcionamento: um fluxo pode ter vários gatilhos, combinados por **OU (OR)**: qualquer um inicia o fluxo [D]. Famílias atuais: WhatsApp, Negócios e Contatos [D]; além de Instagram, Campo, Tempo na etapa e Gatilho baseado em data em artigos específicos [D].
6. Fluxo operacional: **Automações** > **Criar automação** (ou abrir existente) > menu lateral esquerdo **Gatilhos** > pop-up à direita > **+ Novo gatilho** > escolher > **Salvar** [D].
7. Dados necessários: tipo de gatilho e parâmetros (origem, etapa, palavra, campo etc.).
8. Regras de negócio: OU entre gatilhos [D]. Não existe E entre gatilhos documentado [I].
9. Dependências: canais conectados para gatilhos de WhatsApp/Instagram/CTWA.
10. Integrações: WhatsApp Oficial, Instagram, Facebook (CTWA).
11. Exceções: não documentado.
12. Limitações: a lista completa de gatilhos de WhatsApp e de Contatos só aparece em capturas não transcritas [NV].
13. Evidências: texto, capturas das listas de gatilhos.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo (2026-03-02); https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint (2026-03-17).
15. Aplicação no Studio Gestão: um fluxo "Pós-contato de noiva" iniciado por mensagem no WhatsApp OU comentário no Instagram OU negócio criado na origem "Noivas".
16. Complexidade: média.
17. Confiança: alta para a lógica OU; média para a lista completa.

#### AUT-004 Gatilhos de Negócio: criado, mudou de etapa, atualizou status
1. Nome: Negócio criado / Negócio mudou de etapa / Negócio atualizou o status.
2. Módulo: Automações (família Negócios).
3. Objetivo: iniciar fluxos a partir de eventos do pipeline.
4. Problema que resolve: ações automáticas quando o lead avança ou fecha.
5. Funcionamento: "Negócio criado" exige origem e etapa específicas; "Negócio mudou de etapa" dispara quando o negócio é movido de etapa em uma origem; "Negócio atualizou o status" dispara quando o status muda para aberto, ganho ou perdido em uma origem [D].
6. Fluxo operacional: Gatilhos > Negócios > escolher o gatilho > definir origem/etapa/status > Salvar [D].
7. Dados necessários: origem, etapa, status.
8. Regras de negócio: filtro por origem obrigatório nos três [D] (pela descrição; não está explícito se é obrigatório) [I].
9. Dependências: pipeline (origens e etapas).
10. Integrações: não se aplica.
11. Exceções: não documentado se mover manualmente para a mesma etapa ou mover em massa dispara [NV].
12. Limitações: não documentado.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint (2026-03-17); https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo (2026-03-02).
15. Aplicação no Studio Gestão: negócio de noiva muda para "Contrato assinado" > enviar boas-vindas e criar atividades de prova; status "ganho" > enviar conversão para Meta.
16. Complexidade: média.
17. Confiança: alta.

#### AUT-005 Gatilho de mensagem de WhatsApp
1. Nome: Gatilho de mensagem recebida no WhatsApp.
2. Módulo: Automações (família WhatsApp).
3. Objetivo: iniciar o fluxo quando o contato envia uma mensagem definida.
4. Problema que resolve: resposta imediata a palavras-chave.
5. Funcionamento: comparadores **É**, **Contém**, **Contém palavra inteira**, **Começa com**, **Não contém** + palavra [D].
6. Fluxo operacional: Gatilhos > WhatsApp > escolher o gatilho da mensagem > comparador > palavra > Salvar [D].
7. Dados necessários: palavra/frase; dispositivo WhatsApp (inferido) [I].
8. Regras de negócio: boa prática: evitar palavras genéricas, pois "ainda não" havia suspensão automática de automações (artigo de 2025-06) [D].
9. Dependências: WhatsApp Oficial conectado [I] (o artigo de boas práticas fala em fluxos "integrados ao WhatsApp oficial").
10. Integrações: API Oficial do WhatsApp.
11. Exceções: não documentado se diferencia maiúsculas (no Instagram há a opção) [NV].
12. Limitações: não documentado.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint (2026-03-17); https://ajuda.clint.digital/pt-BR/articles/11672609-boas-praticas-em-automacoes (2025-06-28).
15. Aplicação no Studio Gestão: palavra "orçamento noiva" inicia qualificação; "curso" inicia fluxo de turmas.
16. Complexidade: baixa.
17. Confiança: alta.

#### AUT-006 Gatilho Click to WhatsApp (CTWA)
1. Nome: Clique em anúncio para WhatsApp.
2. Módulo: Automações (família WhatsApp).
3. Objetivo: iniciar fluxos quando alguém clica em anúncio do Facebook que abre conversa no WhatsApp.
4. Problema que resolve: atendimento imediato de lead pago.
5. Funcionamento: dispara quando o lead clica no anúncio e inicia a conversa [D]. Janela de 72h: a empresa tem até 24h para responder e abrir a janela de 72h; com a janela aberta, se o contato não responder em 24h, podem ser enviados templates gratuitamente, mas não texto livre; após 72h, só templates aprovados ou aguardar nova resposta [D].
6. Fluxo operacional: **Gatilho** > **WhatsApp** > **Clique em anúncio para WhatsApp** > preencher > **Salvar** [D].
7. Dados necessários: conta do Facebook conectada; campos do formulário (só em captura) [NV].
8. Regras de negócio: exige conta do Facebook conectada à Clint [D].
9. Dependências: Facebook conectado, WhatsApp Oficial.
10. Integrações: Meta Ads.
11. Exceções: não documentado.
12. Limitações: janela 24h/72h [D].
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/14998038-como-usar-gatilho-de-click-to-whatsapp (2026-05-19).
15. Aplicação no Studio Gestão: anúncios de "Dia da Noiva" ou de cursos de automaquiagem levando ao WhatsApp, com boas-vindas e qualificação automáticas.
16. Complexidade: alta; depende de integração com Meta e captura do identificador do clique.
17. Confiança: alta.

#### AUT-007 Gatilhos de Instagram
1. Nome: Contato envia uma mensagem / Alguém comenta em um post / Alguém marca a conta em um story / Alguém responde a um story.
2. Módulo: Automações (família Instagram).
3. Objetivo: iniciar fluxos a partir de interações no Instagram.
4. Problema que resolve: atendimento automático de DMs e comentários.
5. Funcionamento: na aba **Mensagem**, comparadores É, Contém, Contém palavra inteira, Começa com, Não contém + palavra; opção de não diferenciar maiúsculas de minúsculas; na aba **Dispositivo de envio** escolhe-se a conta monitorada [D]. "Alguém marca a conta em um story" não tem filtro de mensagem e dispara em toda menção [D].
6. Fluxo operacional: Automações > bloco **Iniciar quando...** > **+ Novo gatilho** > **Instagram** > gatilho > aba Mensagem > aba Dispositivo de envio > **Salvar** [D].
7. Dados necessários: conta de Instagram conectada; palavra-chave.
8. Regras de negócio: ver acima [D].
9. Dependências: Instagram conectado (artigo 8619614, fora do grupo).
10. Integrações: Instagram (Meta).
11. Exceções: não documentado se comentário em post específico pode ser filtrado [NV].
12. Limitações: não documentado.
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint (2026-07-27).
15. Aplicação no Studio Gestão: comentário "quero" em post de antes/depois de noiva > DM automática com link de agenda; menção em story de cliente > agradecimento.
16. Complexidade: alta (webhooks da Meta para comentários, stories).
17. Confiança: alta.

#### AUT-008 Gatilho de campo
1. Nome: Campo > Valor do campo foi alterado.
2. Módulo: Automações.
3. Objetivo: iniciar fluxo quando um campo de negócio ou contato é preenchido ou alterado e atende a uma comparação.
4. Problema que resolve: reagir a mudanças de dados sem depender de etapa.
5. Funcionamento: ao alterar qualquer valor do negócio ou contato, ele é comparado com os gatilhos; se a comparação for verdadeira, a automação inicia [D]. Comparadores citados: "é maior que", "é igual a", "entre outros" [D].
6. Fluxo operacional: **Gatilho** (aba lateral) > **Campo** > **Valor do campo foi alterado** > preencher > **Salvar** [D].
7. Dados necessários: campo, comparador, valor.
8. Regras de negócio: só dispara quando o valor é alterado e atende à condição [D].
9. Dependências: campos personalizados.
10. Integrações: não se aplica.
11. Exceções: não documentado se alteração feita pela própria automação (Salvar campos) dispara outro fluxo [NV].
12. Limitações: lista completa de comparadores não documentada [NV].
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/14978921-como-usar-o-gatilho-de-campos-em-automacoes (2026-05-05).
15. Aplicação no Studio Gestão: campo "Data do casamento" preenchido > agenda a cadência de pré-evento; campo "Sinal pago" = sim > move para "Reservado".
16. Complexidade: média.
17. Confiança: alta.

#### AUT-009 Gatilho Tempo na etapa
1. Nome: Tempo na etapa.
2. Módulo: Automações.
3. Objetivo: disparar quando um negócio completa um tempo numa etapa.
4. Problema que resolve: negócios parados.
5. Funcionamento: origem obrigatória (uma ou mais); etapas opcionais (uma ou mais; vazio = todas as etapas da origem); tempo em minutos, horas ou dias [D].
6. Fluxo operacional: abrir automação > **Adicionar gatilho** > **Tempo na etapa** > origem > etapas > tempo > salvar [D].
7. Dados necessários: origem, etapa, duração.
8. Regras de negócio: vale só para negócios que entrarem na etapa **após** a adição do gatilho; os que já estavam não são contemplados [D].
9. Dependências: pipeline.
10. Integrações: não se aplica.
11. Exceções: não documentado o que ocorre se o negócio sai e volta à etapa [NV].
12. Limitações: sem retroatividade [D].
13. Evidências: texto, 1 captura.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15345388-como-usar-gatilho-de-tempo-na-etapa (2026-06-09); https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp (2026-11-26).
15. Aplicação no Studio Gestão: orçamento de noiva parado 3 dias em "Proposta enviada" > follow-up; aluna 2 dias em "Inscrição pendente" > lembrete de pagamento.
16. Complexidade: média (agendador por entrada na etapa).
17. Confiança: alta.

#### AUT-010 Gatilho baseado em data
1. Nome: Gatilho baseado em data.
2. Módulo: Automações.
3. Objetivo: agendar execuções a partir de um campo de data do contato ou do negócio.
4. Problema que resolve: lembretes de vencimento, renovação, aniversários, follow-ups pós-evento.
5. Funcionamento: escolhe-se o campo de data; offset em minutos, horas ou dias antes ou depois, ou **no dia**; janela de execução (dias da semana e horário); **repetição anual** opcional [D]. Ao publicar, a Clint agenda a execução para todos os novos contatos e negócios preenchidos; ao editar e republicar, os agendamentos existentes são reconciliados e nenhum disparo pendente é perdido; cada agendamento é identificado de forma única para não disparar em duplicidade para o mesmo registro [D]. Se o campo muda, o agendamento é atualizado [D].
6. Fluxo operacional: abrir automação > **Adicionar gatilho** > **Gatilho baseado em data** > campo > offset > janela > repetição anual > salvar e publicar [D].
7. Dados necessários: campo do tipo data preenchido.
8. Regras de negócio: campo vazio = nenhum agendamento [D]. O texto diz "todos os novos contatos e negócios"; não é claro se registros antigos já preenchidos são agendados [NV].
9. Dependências: campos personalizados de data.
10. Integrações: não se aplica.
11. Exceções: data já passada não documentada para este gatilho [NV].
12. Limitações: não documentado.
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data (2026-06-09).
15. Aplicação no Studio Gestão: "Data do casamento" com offsets (D-90 prova de maquiagem, D-7 confirmação de horário e local, D+1 pesquisa de satisfação, repetição anual para aniversário de casamento); "Data de início da turma" para cursos.
16. Complexidade: alta (agendamentos persistentes, reconciliação, idempotência).
17. Confiança: alta.

#### AUT-011 Gatilhos de Contatos
1. Nome: Gatilhos da família Contatos (ex.: contato criado, contato entrou em uma lista, tag adicionada).
2. Módulo: Automações.
3. Objetivo: iniciar fluxos a partir de eventos do contato.
4. Problema que resolve: automações que não dependem de negócio.
5. Funcionamento: a família existe [D]; exemplos citados em outros artigos: "contato criado", "contato entrou em uma lista" [D, de passagem], "Tag 'Lead quente' foi adicionada" [D, de passagem]. Lista completa só em captura [NV].
6. Fluxo operacional: Gatilhos > Contatos > escolher [NV].
7. Dados necessários: não documentado.
8. Regras de negócio: não documentado.
9. Dependências: listas e tags de contato.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: captura em 12893406; menções textuais em 15502817 e 12893406.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo (2026-03-02); https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio (2026-06-15).
15. Aplicação no Studio Gestão: tag "madrinha" adicionada > fluxo de pacote de madrinhas; contato criado sem negócio > criar negócio.
16. Complexidade: média.
17. Confiança: baixa (detalhes não documentados em texto).

#### AUT-012 Condição de tag
1. Nome: Condição de tag.
2. Módulo: Automações (Condições).
3. Objetivo: ramificar pelo fato de o contato ter ou não tags.
4. Problema que resolve: segmentação.
5. Funcionamento: opções **Contém**, **Não contém**, **Sem tag no contato** [D]. Artigo antigo: o fluxo continua só se o negócio contiver ou não a tag, "caso contrário, irá ser cessado" [D, 11146305].
6. Fluxo operacional: Condições > tag > operador > tag(s) [D].
7. Dados necessários: tags.
8. Regras de negócio: ver C (tag "do negócio" x "do contato").
9. Dependências: cadastro de tags.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos (2026-03-12); https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint (2026-03-17).
15. Aplicação no Studio Gestão: tag "noiva VIP" > caminho com atendente sênior.
16. Complexidade: baixa.
17. Confiança: alta.

#### AUT-013 Condição de campo
1. Nome: Condição de campo.
2. Módulo: Automações (Condições).
3. Objetivo: ramificar pelo valor de campo padrão ou personalizado.
4. Problema que resolve: decisões baseadas em dados do CRM.
5. Funcionamento: origem do campo **Contatos**, **Empresas**, **Negócios**; operadores **Contém**, **Não contém**, **Igual**, **Diferente**, **Está vazio**, **Não está vazio** [D].
6. Fluxo operacional: Condições > campo > origem > campo > operador > valor [D].
7. Dados necessários: campos.
8. Regras de negócio: não há operadores numéricos (maior/menor) documentados na condição [D por omissão] [I].
9. Dependências: campos personalizados.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: sem comparação numérica ou de datas documentada.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos (2026-03-12).
15. Aplicação no Studio Gestão: campo "Tipo de serviço" igual "Noiva" / "Madrinha" / "Social" / "Curso" para separar caminhos.
16. Complexidade: baixa.
17. Confiança: alta.

#### AUT-014 Lógica entre múltiplas condições e grupos
1. Nome: Corresponder a todas as condições / Corresponder a qualquer condição; grupos de condições.
2. Módulo: Automações (Condições).
3. Objetivo: combinar critérios.
4. Problema que resolve: regras compostas.
5. Funcionamento: dentro de um bloco, "todas" = E, "qualquer" = OU [D]. A condição de negócio permite "criar mais um grupo de condições" [D]. Operadores E/OU combinam a condição Possui negócio com as demais [D].
6. Fluxo operacional: no bloco de condição, escolher a correspondência; após **Confirmar**, criar novo grupo ou **Salvar** [D].
7. Dados necessários: condições.
8. Regras de negócio: semântica entre grupos (E ou OU) não documentada [NV]. Ramos de saída **Sim** e **Não** citados para a condição Horário atual [D]; o Insights mostra percentual por condição [D].
9. Dependências: AUT-012 a AUT-017.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos (2026-03-12); https://ajuda.clint.digital/pt-BR/articles/15182869-como-usar-a-condicao-de-negocio-em-automacoes (2026-05-19); https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio (2026-06-15); https://ajuda.clint.digital/pt-BR/articles/15607272-condicao-por-horario-atual-nas-automacoes (2026-06-23).
15. Aplicação no Studio Gestão: "Noiva E data do casamento não está vazia" > fluxo de pré-evento.
16. Complexidade: média.
17. Confiança: média.

#### AUT-015 Condição de negócio
1. Nome: Condição de negócio.
2. Módulo: Automações (Condições > Negócio).
3. Objetivo: ramificar por atributos do negócio.
4. Problema que resolve: caminhos por responsável, funil, fase.
5. Funcionamento: condições **Dono do negócio**, **Origem**, **Etapa**, **Status**, **Data de criação**, **Tempo na etapa** [D].
6. Fluxo operacional: **Condições** (aba lateral) > **Negócio** > condição > preencher > **Confirmar** > novo grupo ou **Salvar** [D].
7. Dados necessários: negócio associado.
8. Regras de negócio: qual negócio é avaliado quando o contato tem vários não é documentado [NV].
9. Dependências: pipeline.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: operadores de cada condição não documentados [NV].
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15182869-como-usar-a-condicao-de-negocio-em-automacoes (2026-05-19).
15. Aplicação no Studio Gestão: se Dono = maquiadora X, notificar X; se Etapa = "Prova agendada", não reenviar convite.
16. Complexidade: média.
17. Confiança: média.

#### AUT-016 Condição Possui / Não possui negócio
1. Nome: Possui negócio / Não possui negócio.
2. Módulo: Automações (Condições > Negócio).
3. Objetivo: saber se o contato tem pelo menos 1 negócio em qualquer pipeline e status.
4. Problema que resolve: evitar negócios duplicados; tratar contatos sem negócio.
5. Funcionamento: Possui = pelo menos 1 negócio (aberto, ganho ou perdido); Não possui = nenhum [D]. Sem seletor de pipeline ou status [D].
6. Fluxo operacional: **Automação** > condição > categoria **Negócio** > **Possui negócio** (ícone de aperto de mãos, abaixo de "Tempo na etapa") > escolher operador > **Confirmar** [D].
7. Dados necessários: contato.
8. Regras de negócio: o negócio que disparou a automação entra na contagem; em automações de negócio a condição tende a ser sempre verdadeira; uso natural em gatilhos de contato [D].
9. Dependências: AUT-011.
10. Integrações: não se aplica.
11. Exceções: ver regra acima.
12. Limitações: sem filtro por pipeline (usar Etapa/Origem) [D].
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio (2026-06-15).
15. Aplicação no Studio Gestão: contato novo pelo Instagram sem negócio > criar negócio em "Leads Noivas"; com negócio > avisar a responsável.
16. Complexidade: baixa.
17. Confiança: alta.

#### AUT-017 Condição Horário atual
1. Nome: Horário atual.
2. Módulo: Automações (Condições).
3. Objetivo: ramificar pelo momento em que o contato chega ao nó.
4. Problema que resolve: horário comercial, campanhas com prazo.
5. Funcionamento: modos **Horário do dia** (HH:mm, repete diariamente, com filtro de **Dias** da semana) e **Data específica** (DD/MM/AAAA HH:mm, sem filtro de dias); operadores **Após**, **Anterior**, **Entre** ("de" e "para"); fuso próprio por condição, padrão = fuso da conta, exibido como "(UTC−03:00)"; recomenda formato IANA (America/Sao_Paulo) para horário de verão [D]. Dia não marcado = falso [D]. Todos os dias marcados = qualquer dia [D].
6. Fluxo operacional: abrir fluxo > nó **Condição** > **+ Adicionar condição** > **Horário atual** > Tipo > operador > horário/dias/data > fuso > salvar > conectar ramos **Sim** e **Não** [D].
7. Dados necessários: nenhum dado do contato [D].
8. Regras de negócio: avaliação instantânea, funciona em qualquer automação [D].
9. Dependências: fuso da conta.
10. Integrações: não se aplica.
11. Exceções: não documentado feriados [NV].
12. Limitações: sem calendário de feriados documentado.
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15607272-condicao-por-horario-atual-nas-automacoes (2026-06-23).
15. Aplicação no Studio Gestão: fora do horário do estúdio > mensagem "retornamos às 9h" e tarefa para a recepção; promoção de Black Friday de cursos até data X.
16. Complexidade: baixa.
17. Confiança: alta.

#### AUT-018 Atrasos (delay)
1. Nome: Atraso.
2. Módulo: Automações.
3. Objetivo: pausar o fluxo antes do próximo passo.
4. Problema que resolve: cadências e lembretes relativos.
5. Funcionamento: três modos [D]: **Esperar um tempo** (período fixo, ex.: 30 minutos); **Até uma data fixa** (mesma data/hora para todos); **Até um campo de data** (campo de data e hora do contato, negócio ou organização; **Momento do disparo**: **Na data exata**, **Antes da data**, **Depois da data** em minutos/horas/dias; **Janela de disparo** opcional por horários e dias da semana; **Comportamento em casos especiais** para campo sem data ou data passada: pular o atraso e continuar, ou interromper o fluxo).
6. Fluxo operacional: adicionar componente **Atraso** > tipo > configurar > **Salvar** > publicar [D].
7. Dados necessários: duração, data ou campo de data e hora.
8. Regras de negócio: a data de retomada é lida no momento em que o contato chega ao atraso [D]; se a data mudar depois, "basta o contato entrar novamente no atraso" para substituir o agendamento anterior sem duplicar envios [D]; só campos do tipo data e hora aparecem [D]; a janela é aplicada depois do cálculo antes/depois [D]; contatos aguardando seguem a versão publicada quando entraram [D].
9. Dependências: campos de data.
10. Integrações: não se aplica.
11. Exceções: campo vazio ou data passada (configurável) [D].
12. Limitações: não documentado limite de duração.
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo (2026-06-11); https://ajuda.clint.digital/pt-BR/articles/12601916-insights-em-automacoes (2026-05-21).
15. Aplicação no Studio Gestão: lembrete 1 dia antes do atendimento da madrinha, 2 horas antes da prova, pesquisa no dia seguinte ao casamento.
16. Complexidade: alta (agendador, substituição idempotente, janelas).
17. Confiança: alta.

#### AUT-019 Envio de mensagem de WhatsApp Oficial (incluindo lista de mensagem)
1. Nome: WhatsApp Oficial (nó de envio); Lista de mensagem.
2. Módulo: Automações (Canais).
3. Objetivo: enviar mensagens pelo WhatsApp API Oficial dentro do fluxo.
4. Problema que resolve: comunicação automática.
5. Funcionamento: na aba lateral, **WhatsApp Oficial** > selecionar dispositivo > tipo **Lista de mensagem** permite variáveis (ícone **{}**) e emojis no cabeçalho e rodapé; variáveis substituídas pelos dados de cada contato [D]. Ação "Salvar campos no negócio conforme a resposta selecionada pelo contato" citada no artigo antigo [D]. O nó tem caminhos de falha e de falta de resposta (AUT-020) [D]. Opção **Salvar dados** com prazo próprio de expiração [D].
6. Fluxo operacional: aba lateral > **WhatsApp Oficial** > dispositivo > **Lista de mensagem** > texto, variáveis, emojis [D].
7. Dados necessários: dispositivo WhatsApp Oficial, modelo aprovado fora da janela de 24h [I a partir do artigo de cobrança e CTWA].
8. Regras de negócio: variáveis no cabeçalho/rodapé só em listas do WhatsApp Oficial [D]. Cobrança por mensagem entregue (AUT-046) [D].
9. Dependências: WhatsApp Oficial conectado; saldo na Carteira para modelos [D].
10. Integrações: Meta (API Oficial).
11. Exceções: AUT-020.
12. Limitações: outros tipos de mensagem (texto, botões, mídia) não detalhados neste grupo [NV].
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/14980054-como-adicionar-variaveis-e-emojis-em-mensagens-de-lista (2026-05-05); https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint (2026-03-17); https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp (2026-07-29).
15. Aplicação no Studio Gestão: lista "Qual serviço você procura? Noiva / Madrinha / Social / Curso / Mentoria" com o nome da cliente no cabeçalho.
16. Complexidade: alta (templates, janelas da Meta).
17. Confiança: média.

#### AUT-020 Tratamento de mensagens não entregues e de contatos sem resposta
1. Nome: Caminho 1 (não entregue pela Meta) e Caminho 2 (Se o contato não responder).
2. Módulo: Automações (nó de envio de WhatsApp).
3. Objetivo: o fluxo nunca ficar parado.
4. Problema que resolve: fluxos presos aguardando resposta ou após falha.
5. Funcionamento [D]: entregue > segue; não entregue > motivo em linguagem simples e tratamento. **Bloqueio temporário**: **Reenviar em 24h** (padrão; mostra data e hora da próxima tentativa; se falhar de novo, segue para o próximo passo; respeita regras e janelas de envio da conta) ou **Seguir no fluxo sem reenviar**. **Contato sem WhatsApp ou número inválido**: aplicar tag, mover de etapa, adicionar à lista de bloqueio ou caminho de limpeza; sem reenvio. Códigos de bloqueio temporário: 131049, 130472, 131048, 131056, 130429, 80007. **Se o contato não responder**: prazo numérico em Minutos ou Horas, contado a partir da entrega; resposta antes do prazo segue o fluxo de resposta.
6. Fluxo operacional: abrir fluxo > nó **Envio de mensagem de WhatsApp** > tratamento de não entregues > ativar **Se o contato não responder** > prazo > conectar caminhos [D].
7. Dados necessários: prazo; ação para inválidos.
8. Regras de negócio: o prazo vale por passo; o mesmo contato em várias automações tem contagens próprias [D]; **Se o contato não responder** não pode ser usado junto com **Salvar dados** no mesmo passo (a Clint impede) [D]; não entregue = prazo de resposta não inicia [D]; lista de bloqueio vale para toda a conta, o contato nunca recebe disparos de automação (envio ignorado e motivo registrado), saída sempre manual [D]; contato inválido que volte a ter WhatsApp sai do estado no próximo disparo entregue [D].
9. Dependências: AUT-019.
10. Integrações: Meta.
11. Exceções: ver acima.
12. Limitações: só 1 reenvio automático documentado [D].
13. Evidências: texto, tabela de códigos, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp (2026-07-29).
15. Aplicação no Studio Gestão: noiva que não respondeu em 4h ao orçamento > tarefa para a vendedora; número inválido > tag "telefone inválido".
16. Complexidade: alta (webhooks de status, códigos de erro, timers).
17. Confiança: alta.

#### AUT-021 Envio de SMS e SMS Flash
1. Nome: SMS/SMS Flash.
2. Módulo: Automações (Canais).
3. Objetivo: enviar SMS no fluxo.
4. Problema que resolve: alcançar quem não responde no WhatsApp.
5. Funcionamento: menu lateral > Canais > **SMS/SMS Flash** > tipo **SMS** ou **SMS Flash** > texto com variáveis ({ }) > **Salvar** [D].
6. Fluxo operacional: idem [D].
7. Dados necessários: telefone, texto.
8. Regras de negócio: limite de 1060 caracteres para SMS e 160 para SMS Flash [D] (1060 é incomum; ver C). Cada envio gera cobrança [D].
9. Dependências: saldo na Carteira Clint.
10. Integrações: provedor de SMS não identificado [NV].
11. Exceções: saldo zero ou negativo pausa o fluxo (AUT-044) [D].
12. Limitações: preço por SMS não está nos artigos do grupo (artigo 12578688 referenciado) [NV].
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12770254-como-incluir-envio-de-sms-sms-flash-em-fluxos-de-automacao (2025-11-06).
15. Aplicação no Studio Gestão: SMS de confirmação no dia anterior do casamento para noivas com WhatsApp instável.
16. Complexidade: média (integração com gateway SMS e cobrança).
17. Confiança: alta.

#### AUT-022 Envio de mensagem de voz (ligação gravada)
1. Nome: Mensagem de Voz.
2. Módulo: Automações (Canais).
3. Objetivo: disparar áudio gravado como ligação.
4. Problema que resolve: lembretes com toque humano.
5. Funcionamento: anexar áudio mp3 com no mínimo 3 segundos; **Configurações de Envio** > **Período de Envio** (horário limite) ou **Não limitar período** [D].
6. Fluxo operacional: Canais > **Mensagem de Voz** > **Anexe um áudio** > Período de Envio > **Salvar** [D].
7. Dados necessários: arquivo mp3, telefone.
8. Regras de negócio: R$ 0,15 a cada 30 segundos de áudio [D]; cada envio gera cobrança [D].
9. Dependências: saldo na Carteira.
10. Integrações: provedor de telefonia não identificado [NV].
11. Exceções: o que acontece fora do período de envio (espera ou descarte) não documentado [NV].
12. Limitações: formato mp3, mínimo 3 s [D].
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12771974-como-incluir-envio-de-mensagem-de-voz-em-fluxos-de-automacao (2025-11-10); https://ajuda.clint.digital/pt-BR/articles/12745121-como-funciona-a-cobranca-do-disparo-de-mensagens-de-voz-em-automacoes (2025-11-12).
15. Aplicação no Studio Gestão: áudio da maquiadora principal lembrando a noiva da prova; respeitar período (ex.: 9h às 19h).
16. Complexidade: média.
17. Confiança: alta.

#### AUT-023 Envio de mensagem no Instagram
1. Nome: Instagram (envio no fluxo).
2. Módulo: Automações (Canais).
3. Objetivo: responder por DM dentro do fluxo.
4. Problema que resolve: atendimento no Instagram sem sair da Clint.
5. Funcionamento: menu lateral **Instagram** > **Conta de Instagram** > conteúdo > **Salvar** [D].
6. Fluxo operacional: idem [D].
7. Dados necessários: conta conectada.
8. Regras de negócio: não documentado (janela de 24h do Instagram não mencionada) [NV].
9. Dependências: Instagram conectado.
10. Integrações: Instagram.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint (2026-07-27).
15. Aplicação no Studio Gestão: DM automática com tabela de pacotes de madrinhas.
16. Complexidade: média.
17. Confiança: alta.

#### AUT-024 Ação Adicionar tag
1. Nome: Adicionar tag (grupo Dados do contato).
2. Módulo: Automações (Ações).
3. Objetivo: marcar contatos que passam pelo fluxo.
4. Problema que resolve: organização e segmentação.
5. Funcionamento: **Adicionar tag** > modal à esquerda > tag > **Salvar** [D].
6. Fluxo operacional: idem [D].
7. Dados necessários: tag existente.
8. Regras de negócio: o texto diz aplicar "aos contatos" e também "aos negócios" (ver C) [D].
9. Dependências: tags.
10. Integrações: não se aplica.
11. Exceções: não documentado remover tag por automação [NV] (não aparece na lista de ações).
12. Limitações: não há ação "Remover tag" documentada [D por omissão].
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer (2026-07-28).
15. Aplicação no Studio Gestão: tag "interessada em curso" quando escolhe "Curso" na lista.
16. Complexidade: baixa.
17. Confiança: alta.

#### AUT-025 Ação Mudar setor e atendente
1. Nome: Mudar setor e atendente (antes "Atribuir atendente").
2. Módulo: Automações (Ações > Atendimento).
3. Objetivo: direcionar o atendimento a setor e pessoa.
4. Problema que resolve: conversas perdidas em filas.
5. Funcionamento: setor obrigatório; atendente opcional e do setor; definir atendente abre o atendimento automaticamente; sem atendente só muda o setor [D].
6. Fluxo operacional: **+ Adicionar ação** > **Mudar setor e atendente** > setor > atendente > **Salvar** [D].
7. Dados necessários: setores e usuários.
8. Regras de negócio: ver acima [D].
9. Dependências: módulo de Atendimento.
10. Integrações: não se aplica.
11. Exceções: não documentado distribuição automática (rodízio) [NV].
12. Limitações: atendente fixo; não há round-robin documentado.
13. Evidências: texto (imagens "serão adicionadas").
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer (2026-07-28); https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint (2026-03-17).
15. Aplicação no Studio Gestão: setor "Noivas" > maquiadora responsável; setor "Cursos" > coordenação pedagógica.
16. Complexidade: baixa.
17. Confiança: alta.

#### AUT-026 Ação Mudar status do atendimento
1. Nome: Mudar status do atendimento.
2. Módulo: Automações (Ações > Atendimento).
3. Objetivo: definir Aberto, Em espera ou Encerrado automaticamente.
4. Problema que resolve: limpeza da fila de atendimento.
5. Funcionamento: aplica ao atendimento mais recente do contato, em qualquer canal; Encerrado registra a data de encerramento; a alteração aparece no histórico do atendimento como evento do sistema [D].
6. Fluxo operacional: **+ Adicionar ação** > Atendimento > **Mudar status do atendimento** > status > **Salvar** [D].
7. Dados necessários: atendimento existente.
8. Regras de negócio: sem atendimento, a ação não tem efeito e o fluxo continua [D].
9. Dependências: Atendimento.
10. Integrações: não se aplica.
11. Exceções: ver regra [D].
12. Limitações: não documentado.
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/16110916-como-mudar-o-status-do-atendimento-em-fluxos-de-automacao (2026-07-29).
15. Aplicação no Studio Gestão: encerrar atendimento após confirmação automática do horário da madrinha.
16. Complexidade: baixa.
17. Confiança: alta.

#### AUT-027 Ação Enviar webhook
1. Nome: Enviar webhook (grupo Integrações).
2. Módulo: Automações (Ações).
3. Objetivo: transmitir dados para ferramenta externa.
4. Problema que resolve: integrar sistemas sem código.
5. Funcionamento: **Enviar webhook** > **Criar integração** > nome > método **POST** > mapeamento de campos > **Salvar** [D].
6. Fluxo operacional: idem [D].
7. Dados necessários: URL e campos mapeados [I].
8. Regras de negócio: só POST documentado [D].
9. Dependências: sistema externo.
10. Integrações: qualquer endpoint HTTP.
11. Exceções: falha, retentativa e timeout não documentados [NV].
12. Limitações: sem autenticação/cabeçalhos documentados [NV].
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer (2026-07-28).
15. Aplicação no Studio Gestão: enviar dados para emissor de nota fiscal ou planilha financeira quando o pacote é fechado.
16. Complexidade: média.
17. Confiança: média.

#### AUT-028 Ação Enviar conversão para Meta Ads (CAPI)
1. Nome: Enviar conversão para Meta Ads.
2. Módulo: Automações (Ações > Integrações).
3. Objetivo: devolver eventos de conversão à Meta.
4. Problema que resolve: otimização de campanhas por resultado real.
5. Funcionamento: escolher **Evento** (grupos Conversão: Purchase, LeadSubmitted, QualifiedLead, InitiateCheckout, AddToCart, ViewContent; Pedidos: OrderCreated, OrderShipped, OrderDelivered, OrderCanceled, OrderReturned; Engajamento: CartAbandoned, RatingProvided, ReviewProvided); **Selecione o negócio** (referente à automação, mais recente, primeiro, última atualização); **Origem do valor** (Valor do negócio, Campo personalizado numérico, Valor fixo) [D].
6. Fluxo operacional: **Ação** > **Adicionar ação** > **Integrações** > **Enviar conversão para Meta Ads** > evento > negócio > origem do valor > **Salvar** > salvar e publicar a automação [D].
7. Dados necessários: contato vindo de CTWA, telefone, conta Facebook conectada.
8. Regras de negócio [D]: só funciona para contatos que vieram de anúncio CTWA (precisa do identificador do clique); não envia para importação, formulário, integração externa, atendimento manual, API; pode estar em qualquer automação; sem telefone não envia; eventos com valor: Purchase, InitiateCheckout, AddToCart, OrderCreated, OrderShipped; moeda vem de Configurações > Moeda; sem negócio associado e origem = valor do negócio/campo, envia sem valor; todo envio (sucesso ou erro) fica no histórico da automação com evento, valor e canal; conta Facebook reaproveitada se houver gatilho CTWA, senão selecionada no nó.
9. Dependências: AUT-006.
10. Integrações: Meta CAPI.
11. Exceções: ver regras.
12. Limitações: só CTWA [D].
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint (2026-06-25).
15. Aplicação no Studio Gestão: negócio de noiva ganho > Purchase com valor do pacote; agendamento de prova > QualifiedLead.
16. Complexidade: alta.
17. Confiança: alta.

#### AUT-029 Ação Salvar campos
1. Nome: Salvar campos (CRM).
2. Módulo: Automações (Ações > CRM).
3. Objetivo: gravar valor em campo do negócio.
4. Problema que resolve: registro automático de informações.
5. Funcionamento: **Salvar campos** > **Definir campo** > campo > valor [D].
6. Fluxo operacional: idem [D].
7. Dados necessários: campo e valor.
8. Regras de negócio: o valor é fixo; todo contato que passar recebe o mesmo valor [D]. O artigo antigo fala em salvar campos "conforme a resposta selecionada pelo contato" [D] (provável opção do nó de WhatsApp, ver AUT-019).
9. Dependências: campos.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: sem fórmulas ou valores dinâmicos documentados [D por omissão].
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer (2026-07-28); https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint (2026-03-17).
15. Aplicação no Studio Gestão: gravar "Origem do lead = Instagram" ou "Fluxo de boas-vindas enviado = sim".
16. Complexidade: baixa.
17. Confiança: alta.

#### AUT-030 Ação Mover para etapa
1. Nome: Mover para etapa.
2. Módulo: Automações (Ações > CRM).
3. Objetivo: mover negócio no funil.
4. Problema que resolve: pipeline atualizado sem trabalho manual.
5. Funcionamento: escolher etapa e qual negócio: **Negócio referente à automação**, **Negócio mais recente**, **Primeiro negócio**, **Negócio com última atualização** [D].
6. Fluxo operacional: **Mover para etapa** > etapa > negócio > salvar [D].
7. Dados necessários: etapa.
8. Regras de negócio: seletor de negócio serve para contatos com mais de um negócio [D].
9. Dependências: pipeline.
10. Integrações: não se aplica.
11. Exceções: contato sem negócio não documentado [NV].
12. Limitações: não documentado.
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer (2026-07-28).
15. Aplicação no Studio Gestão: após resposta "quero agendar prova" > mover para "Prova a agendar".
16. Complexidade: baixa.
17. Confiança: alta.

#### AUT-031 Ação Mover para origem
1. Nome: Mover para origem.
2. Módulo: Automações (Ações > CRM).
3. Objetivo: transferir contato/negócio entre origens (funis).
4. Problema que resolve: passar lead de pré-venda para venda, ou de um produto para outro.
5. Funcionamento: escolher origem destino e etapa (opcional) [D].
6. Fluxo operacional: card de **Ação** > **CRM** > **Mover para origem** > origem > etapa (opcional) > **Salvar** [D].
7. Dados necessários: origem.
8. Regras de negócio: move da origem atual para a selecionada [D]. Qual negócio é movido (quando há vários) não documentado [NV].
9. Dependências: origens.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/14978681-como-mover-contatos-de-origem-em-automacoes (2026-05-05).
15. Aplicação no Studio Gestão: noiva que concluiu o casamento passa da origem "Noivas" para "Pós-venda / Indicações".
16. Complexidade: baixa.
17. Confiança: média.

#### AUT-032 Ação Criar negócio
1. Nome: Criar negócio.
2. Módulo: Automações (Ações > CRM).
3. Objetivo: criar negócio numa origem e etapa.
4. Problema que resolve: lead sem negócio.
5. Funcionamento: **Criar negócio** > **Selecionar origem e etapa** [D].
6. Fluxo operacional: idem [D].
7. Dados necessários: origem, etapa.
8. Regras de negócio: contradição: um artigo diz que cria novo e não atualiza existente; outro diz que, se já existir negócio vinculado, ele é apenas atualizado (ver C) [D].
9. Dependências: pipeline.
10. Integrações: não se aplica.
11. Exceções: ver C.
12. Limitações: ver C.
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer (2026-07-28); https://ajuda.clint.digital/pt-BR/articles/11672609-boas-praticas-em-automacoes (2025-06-28).
15. Aplicação no Studio Gestão: contato novo do CTWA de cursos > criar negócio em "Cursos > Interessada".
16. Complexidade: baixa (regra de deduplicação é a parte delicada).
17. Confiança: média.

#### AUT-033 Ação Definir status do negócio
1. Nome: Definir status do negócio.
2. Módulo: Automações (Ações > CRM).
3. Objetivo: marcar aberto, ganho ou perdido.
4. Problema que resolve: fechar ou reabrir negócios automaticamente.
5. Funcionamento: **Selecionar status** (aberto, ganho, perdido) + seletor de negócio (4 opções) [D].
6. Fluxo operacional: **Definir status do negócio** > **Selecionar status** > negócio [D].
7. Dados necessários: status.
8. Regras de negócio: motivo de perda via automação não documentado [NV].
9. Dependências: pipeline.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer (2026-07-28).
15. Aplicação no Studio Gestão: sem resposta após 3 follow-ups > perdido; pagamento confirmado por webhook > ganho.
16. Complexidade: baixa.
17. Confiança: alta.

#### AUT-034 Iniciar outra automação e Randomizador
1. Nome: Iniciar outra automação; Randomizador.
2. Módulo: Automações (componentes).
3. Objetivo: encadear fluxos; dividir contatos aleatoriamente (teste A/B) [I].
4. Problema que resolve: reuso de subfluxos; testes de variação [I].
5. Funcionamento: apenas listados como componentes possíveis [D]; comportamento não documentado [NV].
6. Fluxo operacional: não documentado.
7. Dados necessários: não documentado.
8. Regras de negócio: não documentado.
9. Dependências: não documentado.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: só texto de lista.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint (2026-07-02).
15. Aplicação no Studio Gestão: subfluxo "Confirmação de horário" reutilizado por noivas, madrinhas e sociais; randomizar duas mensagens de oferta de curso.
16. Complexidade: média.
17. Confiança: baixa.

#### AUT-035 Interações de conversa por IA (bloco Conversação)
1. Nome: Conversação por IA (Iniciar atendimento + Conversação).
2. Módulo: Automações / Agentes de IA.
3. Objetivo: IA conduz a conversa e coleta campos.
4. Problema que resolve: qualificação 24h.
5. Funcionamento: listado como componente [D, 13892138]. Detalhe (fora do grupo): **Iniciar atendimento** (agente, conta da Meta, dispositivo, mapeamento de campos com descrição, modelo, tempo de resposta, criatividade, histórico das últimas 30 mensagens) e **Conversação** (prompt até 5000 caracteres, modelo fora da janela, **Transição da Conversa** com "Sem resposta" obrigatória em minutos/horas/dias) [D, 12044946].
6. Fluxo operacional: ver artigo fora do grupo.
7. Dados necessários: agente, base de conhecimento.
8. Regras de negócio: cobrança por interação conforme modelo (AUT-045) [D]; se o mesmo contato estiver em mais de um fluxo com o mesmo dispositivo, o primeiro fluxo iniciado é encerrado e "estacionado" e a conversa segue só pelo último [D, 12044946].
9. Dependências: módulo de Automações; saldo.
10. Integrações: provedores de LLM (OpenAI, Anthropic, conforme tabela).
11. Exceções: saldo zero pausa o fluxo [D].
12. Limitações: prompt 5000 caracteres [D].
13. Evidências: texto, vídeo.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint (2026-07-02); https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao (2026-07-01, fora do grupo); https://ajuda.clint.digital/pt-BR/articles/12601916-insights-em-automacoes (2026-05-21).
15. Aplicação no Studio Gestão: IA pergunta data do casamento, local, número de madrinhas e cidade, salva nos campos e transfere para a vendedora.
16. Complexidade: alta.
17. Confiança: média (detalhes no grupo 2_ia).

#### AUT-036 Duplicar automação
1. Nome: Duplicar automação.
2. Módulo: Automações.
3. Objetivo: copiar estrutura de um fluxo.
4. Problema que resolve: retrabalho e erros de configuração.
5. Funcionamento: cria nova automação com toda a estrutura (gatilhos, condições, ações), em rascunho, nome original + "(Cópia)"; a original não muda [D].
6. Fluxo operacional: **Automações** > três pontinhos (⋮) > **Duplicar automação** > editar > **Publicar** [D].
7. Dados necessários: automação existente.
8. Regras de negócio: cópia não fica ativa até publicar [D]; checar conflito de gatilhos com fluxo ativo [D, boa prática].
9. Dependências: AUT-002.
10. Integrações: não se aplica.
11. Exceções: não documentado se copia insights ou versões [NV].
12. Limitações: não documentado.
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/13826669-como-duplicar-uma-automacao-ja-existente (2026-03-17).
15. Aplicação no Studio Gestão: duplicar o fluxo de noivas para madrinhas e ajustar textos.
16. Complexidade: baixa.
17. Confiança: alta.

#### AUT-037 Lista de automações: filtro por nome e ativar/desativar com 1 clique
1. Nome: Filtro de automação; ativação na página inicial.
2. Módulo: Automações.
3. Objetivo: gerenciar muitos fluxos.
4. Problema que resolve: localizar e pausar fluxos rapidamente.
5. Funcionamento: filtro por nome na página inicial; ativar e desativar sem entrar no fluxo [D]. Tag e ícone de suspensão aparecem na lista quando o saldo fica negativo [D].
6. Fluxo operacional: página inicial do módulo [D].
7. Dados necessários: nenhum.
8. Regras de negócio: o que acontece com contatos em andamento ao desativar não é documentado [NV].
9. Dependências: nenhuma.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral (2026-04-20); https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo (2026-04-24).
15. Aplicação no Studio Gestão: pausar fluxos de cursos fora de temporada.
16. Complexidade: baixa.
17. Confiança: alta.

#### AUT-038 Insights em automações
1. Nome: Insights (aba do fluxo).
2. Módulo: Automações.
3. Objetivo: medir desempenho por bloco.
4. Problema que resolve: identificar gargalos.
5. Funcionamento [D]: selecionar um ou mais gatilhos > total de execuções desde a ativação; por bloco: Ações (taxa de execução e conclusão); SMS e Voz (disparos realizados e entregues, taxa de sucesso, falhas); WhatsApp (enviadas, entregues, respondidas); Condições (percentual por condição); Atrasos (quantos seguiram e quantos aguardam); IA (contatos que iniciaram, média de interações até a transição, percentual por transição). A visão geral cita "quem iniciou, concluiu ou abandonou o fluxo".
6. Fluxo operacional: Automações > abrir fluxo > aba **Insights** > selecionar gatilho(s) [D].
7. Dados necessários: execuções.
8. Regras de negócio: não documentado se os números separam versões [NV].
9. Dependências: fluxo publicado.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: não documentado período/retentiva.
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12601916-insights-em-automacoes (2026-05-21); https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral (2026-04-20).
15. Aplicação no Studio Gestão: ver quantas noivas responderam ao lembrete de prova e quantas estão aguardando o atraso D-7.
16. Complexidade: média (agregação de eventos por nó).
17. Confiança: alta.

#### AUT-039 Exportar contatos dos Insights em CSV
1. Nome: Exportar CSV (Insights).
2. Módulo: Automações.
3. Objetivo: baixar a lista de contatos que passaram por um bloco.
4. Problema que resolve: reuso em campanhas e análises externas.
5. Funcionamento: Insights > clicar no bloco > modal com lista de contatos > **Exportar CSV** [D].
6. Fluxo operacional: idem [D].
7. Dados necessários: nenhum.
8. Regras de negócio: exporta apenas os contatos visíveis no bloco no momento da consulta [D].
9. Dependências: AUT-038.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: colunas do CSV não documentadas [NV].
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15890522-como-exportar-contatos-dos-insights-de-automacoes-em-csv (2026-07-13).
15. Aplicação no Studio Gestão: exportar madrinhas que não responderam para ligação manual.
16. Complexidade: baixa.
17. Confiança: alta.

#### AUT-040 Suspender automações para um contato
1. Nome: Suspender (automações do contato).
2. Módulo: Atendimento / Automações.
3. Objetivo: impedir automações enquanto um humano atende.
4. Problema que resolve: robô falando por cima do atendente.
5. Funcionamento [D]: no chat, lateral direita > **Suspender** > tempo em segundos, minutos, horas ou dias, ou **Suspender indefinidamente**; reativar por **Reiniciar automações**; filtro **Suspensas** no Atendimento. Ao responder pelo chat, todas as automações do contato são suspensas automaticamente por 30 minutos.
6. Fluxo operacional: **Atendimento** > chat > **Suspender** > tempo [D].
7. Dados necessários: contato com chat.
8. Regras de negócio [D]: só fluxos com ao menos um bloco de envio de WhatsApp podem ser suspensos; suspender afeta todas as automações do contato; o contato não volta ao ponto em que estava: os fluxos ficam interrompidos definitivamente, a menos que ele reentre pelo gatilho, reiniciando o fluxo.
9. Dependências: Atendimento.
10. Integrações: WhatsApp.
11. Exceções: ver regras.
12. Limitações: suspensão é por contato, não por fluxo [D].
13. Evidências: texto, vídeo (UXMAK6DrHKY), capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico (2026-01-15).
15. Aplicação no Studio Gestão: quando a maquiadora conversa com a noiva sobre detalhes, pausar lembretes automáticos.
16. Complexidade: média.
17. Confiança: alta.

#### AUT-041 Boas práticas e health check de spam
1. Nome: Boas práticas em Automações.
2. Módulo: Automações.
3. Objetivo: evitar falhas.
4. Problema que resolve: comportamentos inesperados.
5. Funcionamento [D]: evitar palavras genéricas em gatilhos; conectar todos os nós antes de salvar ou iniciar; envio excessivo (spam) gera aviso em vermelho na conversa (health check); Criar Negócio não atualiza existente (na época). Em 13892138: começar simples, evitar várias automações para o mesmo evento, usar condições para evitar conflitos, nomear claramente, testar com um negócio real.
6. Fluxo operacional: não se aplica.
7. Dados necessários: não se aplica.
8. Regras de negócio: ver acima.
9. Dependências: nenhuma.
10. Integrações: WhatsApp Oficial.
11. Exceções: não se aplica.
12. Limitações: não há modo de teste documentado; o teste recomendado é com negócio real [D].
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11672609-boas-praticas-em-automacoes (2025-06-28); https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint (2026-07-02).
15. Aplicação no Studio Gestão: validação no editor que impede publicar com nós soltos; aviso de excesso de envios por contato.
16. Complexidade: baixa a média.
17. Confiança: alta.

#### AUT-042 Follow-up automático por silêncio do lead
1. Nome: Follow-up automático (retomada).
2. Módulo: Automações / Atendimento / IA.
3. Objetivo: retomar leads que pararam de responder.
4. Problema que resolve: lead esfriando.
5. Funcionamento [D, artigo de perfil comercial]: automação dispara quando o contato fica sem responder por 1 minuto a 30 dias; marca-se de quem conta a última mensagem (atendente, agente de IA, automação, campanha); texto livre na janela de 24h ou modelo aprovado depois; repetição uma vez ou a cada intervalo; contagem pausável fora do horário de atendimento; só sai para quem continua sem responder. Aura (IA da Clint) sugere follow-up com texto, data e hora e modelo aprovado.
6. Fluxo operacional: 5 passos (tempo, origem da última mensagem, texto, repetição, agente de IA) [D]; nomes de menus não informados.
7. Dados necessários: tempo de espera, mensagem.
8. Regras de negócio: ver acima; cadência comum 1, 3 e 7 dias [D].
9. Dependências: WhatsApp, Instagram, IA.
10. Integrações: Meta.
11. Exceções: não documentado.
12. Limitações: artigo de marketing (perguntas e respostas); nome do gatilho na interface não informado [NV].
13. Evidências: texto, cases de clientes.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp (2026-11-26).
15. Aplicação no Studio Gestão: noiva que pediu orçamento e sumiu > retomada em 1, 3 e 7 dias, pausando fora do horário do estúdio.
16. Complexidade: alta (temporizador por conversa, reset a cada mensagem).
17. Confiança: média.

### Bloco 2: Carteira Clint e cobrança por uso

#### AUT-043 Carteira Clint: saldo, recarga manual e cartões
1. Nome: Carteira Clint.
2. Módulo: Conta > Carteira Clint (app.clint.digital/settings/wallet).
3. Objetivo: saldo pré-pago para recursos cobrados por uso.
4. Problema que resolve: custos variáveis sem surpresa na fatura.
5. Funcionamento [D]: carteira vinculada ao plano principal; débitos automáticos e em tempo real; mostra saldo, histórico de consumo, tipo de ação, data e identificador; filtro por data e **Exportar.csv**. Adicionar saldo via PIX (valor > **Gerar PIX** > QR Code ou **Copiar chave Pix**; QR gerado e não pago fica em "Aguardando pagamento" e pode ser pago a qualquer momento) ou cartão de crédito (**Métodos de pagamento** > lápis > **Adicionar cartão de crédito** > **Adicionar cartão** > **Confirmar**; três pontos > **Editar cartão** / **Remover**).
6. Fluxo operacional: **Conta** > **Carteira Clint** > **Adicionar saldo** [D].
7. Dados necessários: valor, cartão.
8. Regras de negócio: recargas só por administrador [D, 12884043]. Débitos: mensagens da Meta, IA, SMS, Voz, transcrições "e outros" [D].
9. Dependências: plano principal.
10. Integrações: PIX, cartão.
11. Exceções: ver AUT-044.
12. Limitações: valor mínimo de recarga não documentado [NV].
13. Evidências: texto, vídeos (oCgTt07Lql4, 2nWI9WGprns), capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e (2026-07-08); https://ajuda.clint.digital/pt-BR/articles/12067690-como-adicionar-saldo-na-sua-carteira-clint (2026-04-24); https://ajuda.clint.digital/pt-BR/articles/12067850-como-adicionar-editar-ou-remover-cartao-de-credito-na-carteira-clint (2025-08-25).
15. Aplicação no Studio Gestão: carteira interna de créditos para SMS e IA por unidade do estúdio; também modelo para "saldo de pacote" da cliente (sessões pré-pagas).
16. Complexidade: média (razão contábil de débitos e créditos).
17. Confiança: alta.

#### AUT-044 Saldo zerado ou negativo: pausa e reativação de automações
1. Nome: Suspensão por saldo.
2. Módulo: Carteira Clint / Automações.
3. Objetivo: impedir ações pagas sem saldo.
4. Problema que resolve: inadimplência de uso.
5. Funcionamento [D]: aviso e e-mail quando o saldo atinge R$ 15,00; ao chegar a R$ 0,00 ou menos (12578508) ou ao ficar negativo (12884043), os fluxos com ações pagas (Voz, SMS, SMS Flash, IA) são interrompidos imediatamente; automações que enviam modelos de WhatsApp são suspensas quando o saldo chega a zero (17234890); as automações continuam existindo, só suspensas; sinais: pop-up no topo, tag e ícone na lista de automações, ícone no bloco que causou a suspensão; reativação automática ao voltar ao positivo, sem ajuste manual (12884043), ou "é só publicá-las novamente" (17234890); campanhas não são enviadas se o saldo não cobrir o envio completo; mensagens agendadas sem saldo são canceladas.
6. Fluxo operacional: **Recarregar saldo** no pop-up ou recarga na Carteira [D].
7. Dados necessários: saldo.
8. Regras de negócio: ver acima; contradições em C.
9. Dependências: AUT-043.
10. Integrações: não se aplica.
11. Exceções: fluxos sem ações pagas não são afetados [D].
12. Limitações: o que acontece com contatos que estavam no meio do fluxo durante a suspensão não é documentado [NV].
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo (2026-04-24); https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e (2026-07-08); https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas (2026-09-30).
15. Aplicação no Studio Gestão: bloquear envios pagos sem saldo e avisar a gestora com antecedência (limite configurável).
16. Complexidade: média.
17. Confiança: média (regras conflitantes entre artigos).

#### AUT-045 Recarga automática
1. Nome: Recarga Automática.
2. Módulo: Carteira Clint.
3. Objetivo: manter saldo sem recarga manual.
4. Problema que resolve: pausas por falta de saldo.
5. Funcionamento [D]: **Adicionar saldo de** (valor), **Quando meu saldo for inferior a** (gatilho), **Com o limite máximo de recarga de** (limite diário) ou **Sem limite máximo de recarga diário**; usa o cartão marcado como "padrão para carteira".
6. Fluxo operacional: Configurações da Conta > **Carteira Clint** > em **Saldo**, seta > **Configurações da Carteira** > habilitar **Recarga Automática** > pop-up > **Confirmar** [D].
7. Dados necessários: cartão padrão.
8. Regras de negócio [D]: sem cartão padrão não recarrega; nunca ultrapassa o limite diário; cobrança recusada é tentada de novo após 24 horas; só uma recarga por vez em processamento.
9. Dependências: AUT-043.
10. Integrações: gateway de cartão.
11. Exceções: ver regras.
12. Limitações: ver regras.
13. Evidências: texto, vídeo (3RA6vk9TbFM), capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12860999-como-habilitar-a-recarga-automatica-na-sua-carteira-clint (2026-04-24).
15. Aplicação no Studio Gestão: recarga automática de créditos de mensagens; mesma lógica para renovar pacote de mentoria.
16. Complexidade: média.
17. Confiança: alta.

#### AUT-046 Tabelas de cobrança: IA, Voz, WhatsApp Oficial (e SMS)
1. Nome: Cobrança por uso.
2. Módulo: Carteira Clint.
3. Objetivo: precificar ações pagas.
4. Problema que resolve: transparência de custos.
5. Funcionamento [D]: IA por interação conforme modelo: GPT-5 Mini R$ 0,05; GPT-4.1 Mini R$ 0,05; GPT-5 R$ 0,16; GPT-4.1 R$ 0,16; GPT-5.2 R$ 0,30; Claude 4.5 Haiku R$ 0,13; Claude 4.5 Sonnet R$ 0,38; cada mensagem enviada pela IA gera cobrança. Voz: R$ 0,15 a cada 30 s de áudio. WhatsApp Oficial (números do Brasil, por mensagem entregue): Marketing R$ 0,54; Utilidade R$ 0,05; Serviço R$ 0,05 a partir de 01/10/2026 (gratuito até 30/09/2026); vale para Atendimento, Automações e Campanhas; não entregue não é cobrada; outros países seguem a tabela da Meta. SMS: cobrado, valor em artigo fora do grupo [NV].
6. Fluxo operacional: Carteira > **Histórico de uso**, filtro por data > **Salvar**, **Exportar.csv** [D].
7. Dados necessários: não se aplica.
8. Regras de negócio: Meta pode reclassificar Utilidade como Marketing se houver conteúdo promocional [D].
9. Dependências: AUT-043.
10. Integrações: Meta, OpenAI, Anthropic, telefonia.
11. Exceções: ver acima.
12. Limitações: valores sujeitos a mudança (datas dos artigos).
13. Evidências: texto, exemplos numéricos (1.000 × R$ 0,54 = R$ 540,00).
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12069761-como-funciona-a-cobranca-de-interacoes-de-ia (2026-01-28); https://ajuda.clint.digital/pt-BR/articles/12745121-como-funciona-a-cobranca-do-disparo-de-mensagens-de-voz-em-automacoes (2025-11-12); https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas (2026-09-30).
15. Aplicação no Studio Gestão: preferir modelos de Utilidade para lembretes de horário de noivas e madrinhas; estimar custo de campanha de cursos antes do disparo.
16. Complexidade: média.
17. Confiança: alta.

### Bloco 3: Atividades e cadência

#### AUT-047 Módulo de Atividades (Visão de atividades)
1. Nome: Visão de Atividades.
2. Módulo: Atividades (menu superior **Atividades**).
3. Objetivo: centralizar tarefas de todos os negócios.
4. Problema que resolve: abrir negócio por negócio.
5. Funcionamento [D]: lista atividades das etapas atuais, concluídas e personalizadas, respeitando permissões de origem e negócio; status **Em dia**, **Atrasado**, **Concluído**; filtros Data (execução, criação, ganho, perda do negócio), Campos do negócio, Atividade (tipo), Status da atividade, Origem, Etapa (após origem), Tags, Dono do negócio, Status (Aberto, Ganho, Perdido); ordenação pelo tempo restante; criação pelo botão **Atividade+** em 3 etapas (contato por nome/e-mail/Instagram e negócio; nome, tipo, data e hora > **Continuar**; script > continuar); clicar abre o negócio na lateral direita e mostra últimas conversas; detalhes: nome, tipo, status, data e hora, contato, atendimento, origem, etapa, dono, tags, valor.
6. Fluxo operacional: ver acima [D].
7. Dados necessários: negócio.
8. Regras de negócio [D]: atividades criadas pelo módulo aparecem no negócio, mas não no modelo da origem (ícone amarelo); no modelo, reordenação só entre atividades da mesma data, feita na Central de Modelos ou nas configurações da origem; atividade concluída numa etapa preserva a data de conclusão e fica esmaecida ao avançar; atividade personalizada mantém a data exata mesmo se o negócio mudar de etapa.
9. Dependências: permissão (AUT-048).
10. Integrações: WhatsApp, Instagram, e-mail, VOIP.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: texto, vídeo (ZRuGqXNz_C0), capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11642894-como-funciona-o-modulo-de-atividades-da-clint (2026-07-01).
15. Aplicação no Studio Gestão: painel diário da recepção com "confirmar horário da madrinha", "enviar contrato da noiva", "cobrar sinal do curso".
16. Complexidade: média.
17. Confiança: alta.

#### AUT-048 Permissões ligadas a atividades
1. Nome: Visão de atividades; Configuração de Atividades; Editar data da conclusão de atividades; Editar data de no-show.
2. Módulo: Conta > Usuários > Permissões.
3. Objetivo: controlar quem vê e edita.
4. Problema que resolve: governança.
5. Funcionamento [D]: **Conta** > **Usuários** > usuário > aba **Permissões** > **Páginas** > **Visão de atividades**; só administradores liberam. Outras permissões nomeadas: "Configuração de Atividades" (editar data de atividade específica), "Editar data da conclusão de atividades", "Editar data de no-show". Não administradores precisam de permissão para editar atividades.
6. Fluxo operacional: ver acima [D].
7. Dados necessários: usuário.
8. Regras de negócio: ver acima.
9. Dependências: perfis.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11705177-como-ativar-a-permissao-de-acesso-ao-modulo-de-atividades (2025-07-04); https://ajuda.clint.digital/pt-BR/articles/12500901-como-alterar-a-data-de-uma-atividade-especifica-dentro-de-um-negocio (2025-11-18); https://ajuda.clint.digital/pt-BR/articles/12548833-como-editar-a-data-de-execucao-de-atividades-ja-concluidas-ou-ignoradas (2025-10-14); https://ajuda.clint.digital/pt-BR/articles/12597455-como-editar-a-data-de-no-show (2025-10-16); https://ajuda.clint.digital/pt-BR/articles/4891379-como-criar-editar-atividades-dentro-de-um-negocio (2026-09-16).
15. Aplicação no Studio Gestão: só a gestora corrige datas retroativas de atendimentos realizados.
16. Complexidade: baixa.
17. Confiança: alta.

#### AUT-049 Ações em massa no módulo de Atividades
1. Nome: Ações em massa.
2. Módulo: Atividades.
3. Objetivo: operar várias atividades de uma vez.
4. Problema que resolve: produtividade.
5. Funcionamento [D]: selecionar todas ou algumas > barra inferior: **Concluir** (com confirmação), **Data** (nova data e horário > **Salvar**), tags **Incluir** / **Remover**, **Ignorar** (com confirmação).
6. Fluxo operacional: ver acima [D].
7. Dados necessários: seleção.
8. Regras de negócio: "Ignorar" é um status próprio [D].
9. Dependências: AUT-047.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: não documentado limite de seleção.
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11943082-como-realizar-acoes-em-massa-no-modulo-de-atividades (2025-10-02).
15. Aplicação no Studio Gestão: remarcar em massa as confirmações de uma data em que o estúdio fechou.
16. Complexidade: baixa.
17. Confiança: alta.

#### AUT-050 Prazo de execução relativo e alteração de data e hora
1. Nome: Período de execução da atividade; Editar data e hora.
2. Módulo: Atividades / Central de Modelos.
3. Objetivo: definir prazos relativos à entrada na etapa.
4. Problema que resolve: cadência com prazos automáticos.
5. Funcionamento [D]: no modelo, prazo como "em 1 dia", "em 1 semana" (horas, dias, semanas, meses, anos); ao entrar na etapa, o sistema mostra a data limite; antes de entrar, mostra ícone de prazo; atrasada = vermelho com tempo de atraso no hover; editar pelos três pontos > **Editar data e hora** > **Salvar**. Três caminhos de edição: negócio na origem, ícone no módulo, detalhes do negócio.
6. Fluxo operacional: ver acima [D].
7. Dados necessários: prazo.
8. Regras de negócio [D]: atividade não realizada não conta como atrasada se o negócio muda de etapa; em etapa diferente da atual não se define horário, só prazo relativo; ao avançar com pendências da etapa anterior, o sistema volta a mostrar o tempo; ao retornar à etapa anterior, o tempo é recalculado pela nova data de entrada considerando o prazo restante.
9. Dependências: modelos de etapas.
10. Integrações: não se aplica.
11. Exceções: ver regras.
12. Limitações: não documentado.
13. Evidências: texto, vídeo (qcjCdrRMVtM), capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11704970-como-alterar-data-e-hora-das-atividades (2025-07-04).
15. Aplicação no Studio Gestão: etapa "Contrato enviado" com atividade "Cobrar assinatura em 2 dias".
16. Complexidade: média.
17. Confiança: alta.

#### AUT-051 Editar data de atividade específica dentro de um negócio
1. Nome: Editar data e hora (atividade individual da cadência).
2. Módulo: Cadência de atividades.
3. Objetivo: ajustar uma atividade sem mudar o modelo.
4. Problema que resolve: exceções por cliente.
5. Funcionamento: três pontinhos > **Editar data e hora** > **Salvar**; hover mostra aviso de que a data foi modificada e não está no modelo, só no negócio [D].
6. Fluxo operacional: idem [D].
7. Dados necessários: nova data.
8. Regras de negócio: exige permissão "Configuração de Atividades" [D].
9. Dependências: AUT-048.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12500901-como-alterar-a-data-de-uma-atividade-especifica-dentro-de-um-negocio (2025-11-18).
15. Aplicação no Studio Gestão: noiva pediu para adiar a prova; muda só a atividade dela.
16. Complexidade: baixa.
17. Confiança: alta.

#### AUT-052 Editar data de execução de atividades concluídas ou ignoradas
1. Nome: Editar data de execução.
2. Módulo: Cadência de atividades.
3. Objetivo: corrigir histórico.
4. Problema que resolve: relatórios fiéis.
5. Funcionamento [D]: três pontinhos > **Editar data de execução** > data e hora > **Salvar**; aviso inferior; só concluídas ou ignoradas; permite retroativas; hover no check mostra o usuário que editou; várias edições mostram só a última.
6. Fluxo operacional: idem [D].
7. Dados necessários: data.
8. Regras de negócio: permissão "Editar data da conclusão de atividades" [D].
9. Dependências: AUT-048.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: histórico mostra só a última edição [D].
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12548833-como-editar-a-data-de-execucao-de-atividades-ja-concluidas-ou-ignoradas (2025-10-14).
15. Aplicação no Studio Gestão: corrigir a data real de um atendimento social lançado depois.
16. Complexidade: baixa.
17. Confiança: alta.

#### AUT-053 Tipos de atividade e modelos de cadência (Central de Modelos)
1. Nome: Tipos de atividade em um modelo.
2. Módulo: Central de Modelos / Cadência de atividades.
3. Objetivo: pré-definir a cadência por etapa.
4. Problema que resolve: padronização do processo comercial.
5. Funcionamento [D]: tipos **Ligação** (script, botão abre VOIP à esquerda), **WhatsApp** (mensagens separadas, botão **Enviar mensagem**), **Instagram** (idem), **E-mail** (exige Gmail conectado), **Tarefa** (lembrete interno), **Agendamento** (marca reunião; contato recebe convite), **Reunião** (sinaliza que ocorreu; concluir ou **No-Show** para indicadores). Fluxo: Central de Modelos > visualizar > **Editar modelo** > **+Nova atividade** > título, dia, tipo > **Atualizar** > **Salvar no modelo atual**, **Salvar como novo modelo** ou **Salvar na origem**.
6. Fluxo operacional: ver acima [D].
7. Dados necessários: etapas do modelo.
8. Regras de negócio: o envio de WhatsApp/Instagram da atividade depende de clique humano em **Enviar mensagem** [D] (é semiautomático) [I].
9. Dependências: modelos, integrações.
10. Integrações: WhatsApp, Instagram, Gmail, VOIP, Google/Microsoft.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8986165-como-definir-os-tipos-de-atividades-em-um-modelo (2025-03-10).
15. Aplicação no Studio Gestão: modelo "Noiva" com etapas e atividades (WhatsApp de boas-vindas D0, ligação D2, agendamento de prova, reunião de prova, tarefa "separar kit").
16. Complexidade: média.
17. Confiança: alta.

#### AUT-054 Criar e editar atividades dentro do negócio (personalizadas)
1. Nome: +Nova atividade no negócio; editar script.
2. Módulo: Cadência de atividades.
3. Objetivo: atividades exclusivas de um negócio.
4. Problema que resolve: exceções do processo.
5. Funcionamento [D]: card do negócio > **+Nova atividade** > tipo, dia, título > **Adicionar**; editar script pelo lápis na barra inferior: variável, delay de tempo entre mensagens, áudio, imagem, arquivo, emoji. Atividades criadas no negócio são personalizadas.
6. Fluxo operacional: ver acima [D].
7. Dados necessários: tipo, dia.
8. Regras de negócio: não administradores precisam de permissão [D].
9. Dependências: AUT-048.
10. Integrações: WhatsApp.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/4891379-como-criar-editar-atividades-dentro-de-um-negocio (2026-09-16).
15. Aplicação no Studio Gestão: atividade avulsa "levar cílios extras" no negócio de uma noiva específica.
16. Complexidade: baixa.
17. Confiança: alta.

#### AUT-055 Variáveis nas atividades
1. Nome: Variáveis (Adicionar variáveis; Gerenciar campos).
2. Módulo: Cadência de atividades.
3. Objetivo: personalizar scripts e mensagens.
4. Problema que resolve: edição manual de nomes.
5. Funcionamento [D]: botão **Adicionar variáveis** com campos de **negócio**, **contato**, **organização** e **usuário**; novas variáveis a partir de campos de Contato, Organização e Negócio marcados em **gerenciar campos**.
6. Fluxo operacional: atividade > lápis > **Adicionar variáveis** [D].
7. Dados necessários: campos.
8. Regras de negócio: só campos marcados viram variável [D].
9. Dependências: campos personalizados.
10. Integrações: não se aplica.
11. Exceções: campo vazio não documentado [NV].
12. Limitações: sintaxe das variáveis não mostrada em texto [NV].
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/5120130-como-criar-alterar-e-utilizar-variaveis-nas-atividades (2025-05-09).
15. Aplicação no Studio Gestão: {nome_noiva}, {data_casamento}, {local_evento}, {maquiadora_responsavel}.
16. Complexidade: baixa.
17. Confiança: alta.

#### AUT-056 Agendar reunião (Google Meet ou Microsoft Teams)
1. Nome: Atividade de Agendamento.
2. Módulo: Cadência de atividades.
3. Objetivo: marcar reunião com link de vídeo.
4. Problema que resolve: agendamento sem sair do CRM.
5. Funcionamento [D]: selecionar atividade **Agendamento** (não **Reunião**) > agenda do usuário > disponibilidade (duração, fins de semana) > data e hora > **Agendar** > título, convidados, descrição; ícone do Meet ou Teams dá acesso à sala.
6. Fluxo operacional: ver acima [D].
7. Dados necessários: contas Google ou Microsoft conectadas de todos os usuários envolvidos.
8. Regras de negócio [D]: agendamento pelo ícone de ação rápida não conta nos indicadores; usuário sem conta conectada não aparece; conexão manual obrigatória mesmo com login Google/Microsoft (Mais > Conta > Login e Segurança > Contas Sociais > Editar > Conectar).
9. Dependências: integração de calendário.
10. Integrações: Google Calendar/Meet, Microsoft Teams.
11. Exceções: ver regras.
12. Limitações: ver regras.
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/4886762-como-agendar-uma-reuniao (2026-06-09).
15. Aplicação no Studio Gestão: mentorias online com link automático; para atendimentos presenciais, o equivalente é a agenda das profissionais.
16. Complexidade: alta (integração de calendário e disponibilidade).
17. Confiança: alta.

#### AUT-057 Enviar e-mail pela plataforma
1. Nome: Atividade E-mail.
2. Módulo: Cadência de atividades.
3. Objetivo: enviar e-mails do CRM.
4. Problema que resolve: histórico unificado.
5. Funcionamento [D]: conta Google (Gmail/Workspace) ou Microsoft (Outlook), um provedor por usuário; card > dia > atividade **E-mail** > lápis > assunto obrigatório, cópias, anexos > sair da edição > **Enviar**; também pelo botão de ação rápida.
6. Fluxo operacional: ver acima [D].
7. Dados necessários: conta de e-mail conectada.
8. Regras de negócio: assunto obrigatório [D].
9. Dependências: integração de e-mail.
10. Integrações: Google, Microsoft.
11. Exceções: mensagem de erro leva a Conta > Login e Segurança > Editar > conectar [D].
12. Limitações: envio de e-mail não aparece como ação de automação nos artigos do grupo [D por omissão].
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/4891414-com-enviar-um-e-mail-pela-plataforma (2026-06-09).
15. Aplicação no Studio Gestão: enviar contrato e orientações pré-noiva por e-mail.
16. Complexidade: média.
17. Confiança: alta.

#### AUT-058 No-show: marcar e editar data
1. Nome: No-Show.
2. Módulo: Cadência de atividades / Indicadores.
3. Objetivo: registrar ausência em reunião.
4. Problema que resolve: controle de faltas e reagendamento.
5. Funcionamento [D]: atividades do tipo **Reunião** têm caixinha de no-show; a atividade de no-show fica no histórico; indicadores mostram no-shows por data; recomenda-se arrastar para a etapa "No-show". Edição: três pontinhos > **Editar data e hora** > **Salvar**; hover mostra quem alterou; datas retroativas; só a última edição aparece; não altera responsável, tipo, notas.
6. Fluxo operacional: ver acima [D].
7. Dados necessários: atividade de reunião.
8. Regras de negócio: permissão "Editar data de no-show" [D].
9. Dependências: AUT-053.
10. Integrações: indicadores.
11. Exceções: não documentado.
12. Limitações: não há gatilho de automação "no-show marcado" documentado [D por omissão].
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8645099-como-marcar-no-show-na-clint (2025-10-16); https://ajuda.clint.digital/pt-BR/articles/12597455-como-editar-a-data-de-no-show (2025-10-16).
15. Aplicação no Studio Gestão: falta em prova de maquiagem ou aula de curso > etapa "No-show" > fluxo de reagendamento (via gatilho "mudou de etapa").
16. Complexidade: baixa.
17. Confiança: alta.

### Bloco 4: Pipeline (visualização, filtros, exportação)

#### AUT-059 Visualização de negócios por usuário
1. Nome: Visualização de negócios.
2. Módulo: Pipeline (Configurações da origem > Configurações gerais).
3. Objetivo: definir o que convidados enxergam.
4. Problema que resolve: privacidade entre vendedores.
5. Funcionamento: opções todos os negócios, apenas os seus, ou os seus e sem dono > **Salvar** [D].
6. Fluxo operacional: idem [D].
7. Dados necessários: origem.
8. Regras de negócio: configurado pelo administrador [D].
9. Dependências: perfis.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: artigo de 2024 [D].
13. Evidências: texto, 1 captura.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/6046757-visualizacao-de-negocios (2024-09-12).
15. Aplicação no Studio Gestão: cada maquiadora vê só suas noivas e as sem dono.
16. Complexidade: baixa.
17. Confiança: média (artigo antigo).

#### AUT-060 Filtros na pipeline
1. Nome: Filtros do funil.
2. Módulo: Pipeline.
3. Objetivo: segmentar negócios.
4. Problema que resolve: priorização.
5. Funcionamento [D]: Data (criação, ganho, perdido, agendamento; agendamento = dia da reunião marcada); Campos com filtro composto (contém, não contém, diferente, está vazio, não está vazio), E/OU e grupos, **Aplicar** (também em contatos, negócios e atividades); Tags (sem tag, **+ Adicionar condição**, **Possui tag**/**Não possui tag**, grupos E/OU); Dono (usuário, **Sem dono**, **Todos com dono**); Status (Aberto, Ganho, Perdido; motivo de perda); Atividades (mínimo e máximo de atividades concluídas; tempo na etapa).
6. Fluxo operacional: ver acima [D].
7. Dados necessários: não se aplica.
8. Regras de negócio: no filtro de atividades, selecionar primeiro o máximo e depois o mínimo [D].
9. Dependências: nenhuma.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/6662705-como-filtrar-na-pipeline (2026-06-15).
15. Aplicação no Studio Gestão: noivas com casamento em 30 dias sem prova feita; madrinhas sem dono.
16. Complexidade: média.
17. Confiança: alta.

#### AUT-061 Exportação de negócios e extração de uma etapa
1. Nome: Exportação de negócios (.CSV); extrair uma etapa.
2. Módulo: Pipeline.
3. Objetivo: tirar dados do funil.
4. Problema que resolve: análises externas.
5. Funcionamento [D]: escolher origem e filtros > ícone de exportação > CSV com negócios, data de criação, etapa, status, dono; se o pop-up for bloqueado: conta > ações em segundo plano > importação/exportação (abas Negócios, Contatos, Campanhas) > três pontos > baixar. Para uma etapa só: aplicar tag provisória a todos os negócios da etapa, filtrar pela tag, exportar e depois excluir a tag (mais > conta > configurações gerais > tags).
6. Fluxo operacional: ver acima [D].
7. Dados necessários: filtros.
8. Regras de negócio: a extração inclui todos os negócios visíveis [D].
9. Dependências: AUT-060.
10. Integrações: não se aplica.
11. Exceções: pop-up bloqueado [D].
12. Limitações: sem filtro direto por etapa na exportação (artigo de 2024-01) [D].
13. Evidências: texto, vídeo (rs5hbpT6daM), capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/7039106-como-fazer-exportacao-de-negocios (2024-09-12); https://ajuda.clint.digital/pt-BR/articles/8885796-como-extrair-somente-uma-etapa-da-minha-pipeline (2024-01-30).
15. Aplicação no Studio Gestão: exportar fechamentos do mês por tipo de serviço para o financeiro.
16. Complexidade: baixa.
17. Confiança: média (artigos antigos).

---

## F. Motor de automações

Esta seção junta, de forma literal, tudo o que os artigos dizem sobre o funcionamento do motor. Nomes entre aspas ou em negrito são os rótulos exibidos na interface, conforme o texto dos artigos.

### F.1 Componentes do construtor (paleta do menu lateral)
- Bloco inicial **Iniciar quando...** com **+ Novo gatilho** [D] https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint
- Menu lateral: **Gatilhos** [D] https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo; **Condições** [D] https://ajuda.clint.digital/pt-BR/articles/15182869-como-usar-a-condicao-de-negocio-em-automacoes; **Ação** / **+ Adicionar ação** [D] https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer; **Atraso** [D] https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo; Canais: **WhatsApp Oficial**, **SMS/SMS Flash**, **Mensagem de Voz**, **Instagram** [D] https://ajuda.clint.digital/pt-BR/articles/12770254-como-incluir-envio-de-sms-sms-flash-em-fluxos-de-automacao https://ajuda.clint.digital/pt-BR/articles/12771974-como-incluir-envio-de-mensagem-de-voz-em-fluxos-de-automacao https://ajuda.clint.digital/pt-BR/articles/14980054-como-adicionar-variaveis-e-emojis-em-mensagens-de-lista https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint; **Conversação** (abre **Iniciar atendimento** + **Conversação**) [D, fora do grupo] https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao
- Componentes listados sem detalhe: **Iniciar outra automação**, **Randomizador**, **Interações de conversa por IA** [D/NV] https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint
- Modos do fluxo: **Editor**, rascunho, **Salvar**, **Publicar**; aba **Insights** [D] https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint https://ajuda.clint.digital/pt-BR/articles/12601916-insights-em-automacoes

### F.2 Gatilhos (lista completa encontrada)
Família Negócios:
1. **Negócio criado** (origem e etapa específicas) [D] https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint
2. **Negócio mudou de etapa** (origem) [D] https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint
3. **Negócio atualizou o status** (aberto, ganho, perdido; origem) [D] https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint
4. **Tempo na etapa** (origem obrigatória, uma ou mais; etapas opcionais, uma ou mais; minutos, horas ou dias) [D] https://ajuda.clint.digital/pt-BR/articles/15345388-como-usar-gatilho-de-tempo-na-etapa

Família WhatsApp:
5. Mensagem do contato com comparadores **É**, **Contém**, **Contém palavra inteira**, **Começa com**, **Não contém** [D] https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint
6. **Clique em anúncio para WhatsApp** (CTWA; exige Facebook conectado) [D] https://ajuda.clint.digital/pt-BR/articles/14998038-como-usar-gatilho-de-click-to-whatsapp
7. Gatilho "contato fica sem responder" (1 minuto a 30 dias, uma vez ou repetido; conta a última mensagem do atendente, agente de IA, automação ou campanha; contagem pausável fora do horário) [D em artigo comercial; nome na interface NV] https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp

Família Instagram:
8. **Contato envia uma mensagem** [D] https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint
9. **Alguém comenta em um post** [D] https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint
10. **Alguém marca a conta em um story** (sem filtro de mensagem) [D] https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint
11. **Alguém responde a um story** [D] https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint
(8, 9 e 11 com comparadores É, Contém, Contém palavra inteira, Começa com, Não contém e opção de ignorar maiúsculas [D] https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint)

Família Campo:
12. **Campo** > **Valor do campo foi alterado** (campos de negócio e contato; comparadores "é maior que", "é igual a" e outros) [D] https://ajuda.clint.digital/pt-BR/articles/14978921-como-usar-o-gatilho-de-campos-em-automacoes

Família Data:
13. **Gatilho baseado em data** (campo de data do contato ou negócio; offset em minutos, horas ou dias antes/depois ou **no dia**; janela de dias da semana e horário; **repetição anual**) [D] https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data

Família Contatos:
14. Família existe [D] https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo; exemplos citados: contato criado, contato entrou em uma lista [D, de passagem] https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio; "Tag 'Lead quente' foi adicionada" [D, de passagem] https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo. Lista completa só em captura [NV].

Gatilho externo:
15. Campanha de WhatsApp com tipo de envio **Fluxo de automação**: cada contato que recebe a campanha entra no fluxo [D, fora do grupo] https://ajuda.clint.digital/pt-BR/articles/15961131-como-criar-um-fluxo-de-automacao-em-campanhas-de-whatsapp

### F.3 Condições (lista completa encontrada)
- **Tag**: **Contém**, **Não contém**, **Sem tag no contato** [D] https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos
- **Campo** (origens **Contatos**, **Empresas**, **Negócios**): **Contém**, **Não contém**, **Igual**, **Diferente**, **Está vazio**, **Não está vazio** [D] https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos
- **Negócio**: **Dono do negócio**, **Origem**, **Etapa**, **Status**, **Data de criação**, **Tempo na etapa** [D] https://ajuda.clint.digital/pt-BR/articles/15182869-como-usar-a-condicao-de-negocio-em-automacoes; **Possui negócio** / **Não possui negócio** [D] https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio
- **Horário atual**: tipos **Horário do dia** (com **Dias**) e **Data específica**; operadores **Após**, **Anterior**, **Entre**; fuso por condição [D] https://ajuda.clint.digital/pt-BR/articles/15607272-condicao-por-horario-atual-nas-automacoes

### F.4 Ações (lista completa encontrada)
Grupo Dados do contato:
- **Adicionar tag** [D] https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer

Grupo Atendimento:
- **Mudar setor e atendente** (antes **Atribuir atendente**) [D] https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer
- **Mudar status do atendimento** (**Aberto**, **Em espera**, **Encerrado**) [D] https://ajuda.clint.digital/pt-BR/articles/16110916-como-mudar-o-status-do-atendimento-em-fluxos-de-automacao

Grupo Integrações:
- **Enviar webhook** (**Criar integração**, método **POST**, mapeamento) [D] https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer
- **Enviar conversão para Meta Ads** (eventos listados em F.10) [D] https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint

Grupo CRM:
- **Salvar campos** (**Definir campo**, valor fixo) [D] https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer
- **Mover para etapa** (+ seletor de negócio) [D] https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer
- **Mover para origem** (etapa opcional) [D] https://ajuda.clint.digital/pt-BR/articles/14978681-como-mover-contatos-de-origem-em-automacoes
- **Criar negócio** (**Selecionar origem e etapa**) [D] https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer
- **Definir status do negócio** (**Selecionar status**: aberto, ganho, perdido; + seletor de negócio) [D] https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer

Seletor de negócio (contato com vários negócios), usado em Mover para etapa, Definir status e Enviar conversão: **Negócio referente à automação**, **Negócio mais recente**, **Primeiro negócio**, **Negócio com última atualização** [D] https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint

Envios (canais): WhatsApp Oficial (incluindo **Lista de mensagem**), SMS, SMS Flash, Mensagem de Voz, Instagram [D] https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral

Ações no caminho de número inválido do WhatsApp: aplicar tag, mover de etapa, adicionar à lista de bloqueio, caminho de limpeza [D] https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp

Ausências notáveis [D por omissão]: não há ação documentada de remover tag, criar atividade/tarefa, enviar e-mail, notificar usuário interno ou atualizar campo com valor dinâmico. O artigo 13892138 cita "criar atividades" e "alterar responsáveis" como exemplos de automação, mas nenhum artigo do grupo descreve essas ações [NV] https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint.

### F.5 Operadores lógicos
- Entre gatilhos: **OU** [D] https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo
- Dentro de um bloco de condição: **Corresponder a todas as condições** (E) ou **Corresponder a qualquer condição** (OU) [D] https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos
- Grupos de condições: possível criar mais de um grupo [D] https://ajuda.clint.digital/pt-BR/articles/15182869-como-usar-a-condicao-de-negocio-em-automacoes; operadores **E** / **OU** citados [D] https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio; semântica entre grupos [NV]
- Comparadores de texto (gatilhos de mensagem): É, Contém, Contém palavra inteira, Começa com, Não contém [D] https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint
- Comparadores de campo (gatilho): "é maior que", "é igual a" e outros [D] https://ajuda.clint.digital/pt-BR/articles/14978921-como-usar-o-gatilho-de-campos-em-automacoes
- Operadores de tempo: Após, Anterior, Entre [D] https://ajuda.clint.digital/pt-BR/articles/15607272-condicao-por-horario-atual-nas-automacoes

### F.6 Ramificações
- Condição: ramos **Sim** e **Não** [D] https://ajuda.clint.digital/pt-BR/articles/15607272-condicao-por-horario-atual-nas-automacoes; no modelo antigo, condição falsa "cessa" o fluxo [D] https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint
- Nó de WhatsApp: entregue; não entregue por bloqueio temporário (reenviar em 24h ou seguir); contato sem WhatsApp/número inválido; **Se o contato não responder** (prazo) [D] https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp
- Nó de WhatsApp com resposta selecionada pelo contato (salvar campos conforme a resposta) [D] https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint
- Conversação por IA: **Transição da Conversa** por resposta do lead, com "Sem resposta" obrigatória [D, fora do grupo] https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao
- Atraso por campo de data: campo vazio ou data passada > pular o atraso ou interromper o fluxo [D] https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo
- **Randomizador** (divisão aleatória) [NV] https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint

### F.7 Temporizadores e esperas
- **Atraso**: **Esperar um tempo**; **Até uma data fixa**; **Até um campo de data** (**Na data exata**, **Antes da data**, **Depois da data**; **Janela de disparo**; comportamento em casos especiais) [D] https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo
- Prazo de resposta no nó de WhatsApp: valor + Minutos ou Horas, contado a partir da entrega [D] https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp
- Prazo de expiração próprio do **Salvar dados** (valor não documentado) [D/NV] https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp
- Reenvio automático em 24h para bloqueio temporário [D] https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp
- Transição "Sem resposta" da IA em minutos, horas ou dias [D, fora do grupo] https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao
- Tempo de resposta do agente de IA (intervalo para esperar e responder) [D, fora do grupo] https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao
- Suspensão automática de 30 minutos ao responder pelo chat [D] https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico
- **Período de Envio** da mensagem de voz [D] https://ajuda.clint.digital/pt-BR/articles/12771974-como-incluir-envio-de-mensagem-de-voz-em-fluxos-de-automacao

### F.8 Agendamentos
- **Gatilho baseado em data**: ao publicar, agenda para novos contatos e negócios com o campo preenchido; edição e republicação reconciliam agendamentos sem perder disparos pendentes; identificador único por agendamento evita duplicidade; mudança do campo atualiza o agendamento; campo vazio não agenda [D] https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data
- **Tempo na etapa**: monitora apenas negócios que entram na etapa depois da criação do gatilho [D] https://ajuda.clint.digital/pt-BR/articles/15345388-como-usar-gatilho-de-tempo-na-etapa
- **Atraso até um campo de data**: data lida na chegada ao atraso; reentrada substitui o agendamento [D] https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo
- Campanha de WhatsApp com fluxo: envio agora ou agendado [D, fora do grupo] https://ajuda.clint.digital/pt-BR/articles/15961131-como-criar-um-fluxo-de-automacao-em-campanhas-de-whatsapp
- Mensagens agendadas do atendimento canceladas sem saldo [D] https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas

### F.9 Variáveis e campos dinâmicos
- Variáveis por ícone **{}** ou **{ }**: em SMS/SMS Flash e no cabeçalho e rodapé de **Lista de mensagem** do WhatsApp Oficial (ex.: nome do contato, valor do negócio) [D] https://ajuda.clint.digital/pt-BR/articles/12770254-como-incluir-envio-de-sms-sms-flash-em-fluxos-de-automacao https://ajuda.clint.digital/pt-BR/articles/14980054-como-adicionar-variaveis-e-emojis-em-mensagens-de-lista
- Variáveis de atividades: campos de **negócio**, **contato**, **organização**, **usuário**; novas variáveis via **gerenciar campos** [D] https://ajuda.clint.digital/pt-BR/articles/5120130-como-criar-alterar-e-utilizar-variaveis-nas-atividades
- Na retomada automática: nome do lead e assunto da última conversa [D] https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp
- Mapeamento de campos para a IA preencher [D, fora do grupo] https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao
- **Salvar campos**: valor fixo (não dinâmico) [D] https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer
- Valor da conversão Meta: **Valor do negócio**, **Campo personalizado** numérico ou **Valor fixo**; moeda de Configurações > Moeda [D] https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint
- Sintaxe literal das variáveis (ex.: chaves duplas) não aparece em texto [NV]

### F.10 Eventos de saída (Meta CAPI)
Conversão: Purchase, LeadSubmitted, QualifiedLead, InitiateCheckout, AddToCart, ViewContent. Pedidos: OrderCreated, OrderShipped, OrderDelivered, OrderCanceled, OrderReturned. Engajamento: CartAbandoned, RatingProvided, ReviewProvided. Com valor: Purchase, InitiateCheckout, AddToCart, OrderCreated, OrderShipped [D] https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint

### F.11 Automações recorrentes
- **Repetição anual** no Gatilho baseado em data [D] https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data
- Retomada "a cada intervalo enquanto o lead não responder" [D] https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp
- Condição Horário do dia repete diariamente [D] https://ajuda.clint.digital/pt-BR/articles/15607272-condicao-por-horario-atual-nas-automacoes
- Não há gatilho de agenda fixa (ex.: "toda segunda às 9h") documentado [D por omissão]

### F.12 Critérios de entrada e saída
Entrada:
- Evento do gatilho ocorre "exatamente conforme definido" [D] https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint
- Qualquer gatilho do fluxo (OU) [D] https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo
- Fluxo precisa estar publicado; rascunho e cópia duplicada não executam [D] https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint https://ajuda.clint.digital/pt-BR/articles/13826669-como-duplicar-uma-automacao-ja-existente
- Tempo na etapa: só entradas na etapa após a criação do gatilho [D] https://ajuda.clint.digital/pt-BR/articles/15345388-como-usar-gatilho-de-tempo-na-etapa
- CAPI: contato precisa ter vindo de CTWA e ter telefone [D] https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint
- Lista de bloqueio: contato nunca recebe disparos de automação [D] https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp
- Contato suspenso não recebe automações [D] https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico
Saída:
- Fim do grafo (último nó) [I]
- Condição falsa no modelo antigo encerra o fluxo [D] https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint
- Atraso por campo com opção "interromper o fluxo" [D] https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo
- Suspensão manual ou automática: fluxos interrompidos definitivamente [D] https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico
- Mesmo contato em outro fluxo com o mesmo dispositivo (bloco de IA): o primeiro é encerrado e estacionado [D, fora do grupo] https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao

### F.13 Interrupção de fluxos
- **Suspender** por segundos, minutos, horas, dias ou indefinidamente; **Reiniciar automações** [D] https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico
- Suspensão automática de 30 minutos quando o atendente responde pelo chat [D] https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico
- Só fluxos com ao menos um bloco de envio de WhatsApp podem ser suspensos [D] https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico
- Desativar automação com 1 clique na página inicial [D] https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral
- Saldo zero ou negativo: fluxos com Voz, SMS, SMS Flash, IA e modelos de WhatsApp suspensos [D] https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas
- Em 2025-06 a Clint dizia não ter suspensão automática de automações (contexto de spam por gatilho genérico) [D] https://ajuda.clint.digital/pt-BR/articles/11672609-boas-praticas-em-automacoes

### F.14 Reentrada
- Contato suspenso não volta ao ponto em que estava; só reentra pelo gatilho, reiniciando o fluxo [D] https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico
- Reentrar no atraso por campo de data substitui o agendamento anterior sem duplicar envios [D] https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo
- Reentrada no mesmo fluxo enquanto ainda está nele: não documentado [NV]

### F.15 Prevenção de duplicidade
- Gatilho baseado em data: agendamento com identificador único por registro e reconciliação na republicação [D] https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data
- Atraso por campo: substituição sem duplicar envios [D] https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo
- Recarga automática: só uma recarga por vez em processamento; limite diário [D] https://ajuda.clint.digital/pt-BR/articles/12860999-como-habilitar-a-recarga-automatica-na-sua-carteira-clint
- Condição **Não possui negócio** antes de **Criar negócio** [D, exemplo] https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio
- Boas práticas: evitar várias automações para o mesmo evento, usar condições contra conflitos, verificar conflito de gatilhos ao duplicar [D] https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint https://ajuda.clint.digital/pt-BR/articles/13826669-como-duplicar-uma-automacao-ja-existente
- Fluxo de IA no mesmo dispositivo: o último fluxo prevalece [D, fora do grupo] https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao

### F.16 Tratamento de erros
- Códigos Meta com reenvio em 24h: 131049, 130472, 131048, 131056, 130429, 80007 [D] https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp
- Contato sem WhatsApp ou inválido: caminho próprio, sem reenvio [D] https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp
- Spam: mensagem de erro em vermelho na conversa (health check) [D] https://ajuda.clint.digital/pt-BR/articles/11672609-boas-praticas-em-automacoes
- Mudar status do atendimento sem atendimento: ação sem efeito, fluxo segue [D] https://ajuda.clint.digital/pt-BR/articles/16110916-como-mudar-o-status-do-atendimento-em-fluxos-de-automacao
- CAPI sem telefone: evento não enviado; sem negócio: enviado sem valor; sucesso ou erro registrado no histórico [D] https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint
- Bloco pago sem saldo: ícone no bloco que causou a suspensão [D] https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo
- Recarga recusada: nova tentativa após 24 h [D] https://ajuda.clint.digital/pt-BR/articles/12860999-como-habilitar-a-recarga-automatica-na-sua-carteira-clint
- Webhook com falha: não documentado [NV]

### F.17 Histórico de execução
- "Todo envio (sucesso ou erro) fica registrado no histórico da automação, incluindo o evento, o valor e o canal usado" (CAPI) [D] https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint
- Lista de bloqueio: Clint ignora o envio e registra o motivo [D] https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp
- Mudança de status do atendimento aparece no histórico do atendimento como evento do sistema [D] https://ajuda.clint.digital/pt-BR/articles/16110916-como-mudar-o-status-do-atendimento-em-fluxos-de-automacao
- Histórico de versões publicado [D] https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint
- Histórico de uso da Carteira (por transação) [D] https://ajuda.clint.digital/pt-BR/articles/12069761-como-funciona-a-cobranca-de-interacoes-de-ia
- Tela de log por contato: não documentada [NV]

### F.18 Monitoramento
- **Insights** por gatilho e por bloco (ver AUT-038) [D] https://ajuda.clint.digital/pt-BR/articles/12601916-insights-em-automacoes
- Exportar CSV por bloco [D] https://ajuda.clint.digital/pt-BR/articles/15890522-como-exportar-contatos-dos-insights-de-automacoes-em-csv
- Filtro **Suspensas** no Atendimento [D] https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico
- Avisos de saldo (R$ 15,00, pop-up, e-mail, tag na lista) [D] https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo

### F.19 Testes
- Não há modo de teste ou simulação documentado. Recomendação: "Teste com um negócio real antes de aplicar em larga escala" [D] https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint
- Duplicar para testar variações [D] https://ajuda.clint.digital/pt-BR/articles/13826669-como-duplicar-uma-automacao-ja-existente
- Boa prática de insights: testar variações de mensagens e horários [D] https://ajuda.clint.digital/pt-BR/articles/12601916-insights-em-automacoes

### F.20 Versionamento
- Rascunho até publicar; cada publicação gera nova versão com histórico; execução usa a versão ativa no momento de entrada; condições novas não valem para quem já entrou ou está em atraso [D] https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo
- Republicação reconcilia agendamentos do gatilho de data [D] https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data
- Restaurar versão anterior: não documentado [NV]

### F.21 Limitações documentadas
- Criar negócio: comportamento de atualização contraditório (ver C) https://ajuda.clint.digital/pt-BR/articles/11672609-boas-praticas-em-automacoes https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer
- Salvar campos só com valor fixo [D] https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer
- Webhook só POST [D] https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer
- SMS 1060 caracteres; SMS Flash 160 [D] https://ajuda.clint.digital/pt-BR/articles/12770254-como-incluir-envio-de-sms-sms-flash-em-fluxos-de-automacao
- Voz: mp3, mínimo 3 s [D] https://ajuda.clint.digital/pt-BR/articles/12771974-como-incluir-envio-de-mensagem-de-voz-em-fluxos-de-automacao
- CAPI só para contatos CTWA [D] https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint
- Tempo na etapa sem retroatividade [D] https://ajuda.clint.digital/pt-BR/articles/15345388-como-usar-gatilho-de-tempo-na-etapa
- **Se o contato não responder** incompatível com **Salvar dados** no mesmo passo [D] https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp
- Variáveis em cabeçalho/rodapé só em listas do WhatsApp Oficial [D] https://ajuda.clint.digital/pt-BR/articles/14980054-como-adicionar-variaveis-e-emojis-em-mensagens-de-lista
- Possui negócio sem filtro de pipeline [D] https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio
- Prompt de IA até 5000 caracteres; histórico de 30 mensagens [D, fora do grupo] https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao
- 1 agente de IA incluso no módulo [D] https://ajuda.clint.digital/pt-BR/articles/12044652-como-contratar-o-modulo-de-automacoes-na-clint

### F.22 Cadência de atividades (como funciona)
- A cadência é um **modelo de etapas e atividades** criado na **Central de Modelos** e aplicado a uma origem; cada etapa tem atividades com tipo (Ligação, WhatsApp, Instagram, E-mail, Tarefa, Agendamento, Reunião), título, dia/prazo e script [D] https://ajuda.clint.digital/pt-BR/articles/8986165-como-definir-os-tipos-de-atividades-em-um-modelo
- Prazos são relativos à entrada do negócio na etapa (horas, dias, semanas, meses, anos); a data limite aparece quando o negócio entra na etapa [D] https://ajuda.clint.digital/pt-BR/articles/11704970-como-alterar-data-e-hora-das-atividades
- Atividade atrasada fica vermelha; se o negócio muda de etapa, a atividade não realizada não conta como atrasada; ao voltar de etapa, o prazo é recalculado considerando o tempo restante [D] https://ajuda.clint.digital/pt-BR/articles/11704970-como-alterar-data-e-hora-das-atividades
- Atividades executadas por pessoas: WhatsApp e Instagram têm o botão **Enviar mensagem**; Ligação abre VOIP; Reunião é concluída ou marcada **No-Show** [D] https://ajuda.clint.digital/pt-BR/articles/8986165-como-definir-os-tipos-de-atividades-em-um-modelo
- Atividades personalizadas (criadas no negócio ou no módulo) não entram no modelo e mantêm data fixa [D] https://ajuda.clint.digital/pt-BR/articles/11642894-como-funciona-o-modulo-de-atividades-da-clint https://ajuda.clint.digital/pt-BR/articles/4891379-como-criar-editar-atividades-dentro-de-um-negocio
- Execução e gestão: módulo **Atividades** com status Em dia/Atrasado/Concluído e ações em massa (Concluir, Data, Incluir/Remover tag, Ignorar) [D] https://ajuda.clint.digital/pt-BR/articles/11642894-como-funciona-o-modulo-de-atividades-da-clint https://ajuda.clint.digital/pt-BR/articles/11943082-como-realizar-acoes-em-massa-no-modulo-de-atividades
- A cadência não é executada pelo motor de automações: as atividades são tarefas para humanos; o vínculo com automações se dá pelo pipeline (etapa) [I]. O artigo 13892138 cita que automações podem "criar atividades", mas nenhuma ação desse tipo está descrita [NV] https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint

### F.23 Carteira Clint (saldo, cobrança e saldo negativo)
- Saldo pré-pago por conta, vinculado ao plano principal; recarga por PIX ou cartão; recarga automática com mínimo, valor e limite diário [D] https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e https://ajuda.clint.digital/pt-BR/articles/12067690-como-adicionar-saldo-na-sua-carteira-clint https://ajuda.clint.digital/pt-BR/articles/12860999-como-habilitar-a-recarga-automatica-na-sua-carteira-clint
- O que debita: interações de IA (por mensagem enviada pela IA, valor por modelo), SMS e SMS Flash (por envio), Voz (R$ 0,15 por 30 s), mensagens do WhatsApp Oficial entregues (Marketing R$ 0,54; Utilidade R$ 0,05; Serviço R$ 0,05 a partir de 01/10/2026), transcrições e "outros recursos" [D] https://ajuda.clint.digital/pt-BR/articles/12069761-como-funciona-a-cobranca-de-interacoes-de-ia https://ajuda.clint.digital/pt-BR/articles/12745121-como-funciona-a-cobranca-do-disparo-de-mensagens-de-voz-em-automacoes https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas https://ajuda.clint.digital/pt-BR/articles/12067690-como-adicionar-saldo-na-sua-carteira-clint
- Débito em tempo real; histórico com tipo, data e identificador; filtro por data; **Exportar.csv** [D] https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e https://ajuda.clint.digital/pt-BR/articles/12069761-como-funciona-a-cobranca-de-interacoes-de-ia
- Alerta em R$ 15,00 (aviso na tela e e-mail) [D] https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e
- Saldo R$ 0,00 ou menos / negativo: fluxos com IA, Voz, SMS, SMS Flash (e modelos de WhatsApp) pausados; automações continuam existindo; pop-up, tag e ícone; reativação automática ao voltar ao positivo (12884043) ou republicação (17234890); campanhas não disparam sem saldo para o envio completo; mensagens agendadas sem saldo são canceladas [D] https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas
- Recarga só por administrador [D] https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo
- O que acontece com o débito que torna o saldo negativo (ex.: a última mensagem é enviada mesmo sem saldo) não é documentado; o fato de existir "saldo negativo" sugere que o débito ocorre após a ação [I]

### F.24 Relação entre automações, pipeline e atividades
- Pipeline alimenta gatilhos: Negócio criado, Negócio mudou de etapa, Negócio atualizou o status, Tempo na etapa [D] https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint https://ajuda.clint.digital/pt-BR/articles/15345388-como-usar-gatilho-de-tempo-na-etapa
- Automações alteram o pipeline: Criar negócio, Mover para etapa, Mover para origem, Definir status do negócio, Salvar campos [D] https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer https://ajuda.clint.digital/pt-BR/articles/14978681-como-mover-contatos-de-origem-em-automacoes
- Condições leem o pipeline: Dono, Origem, Etapa, Status, Data de criação, Tempo na etapa, Possui negócio [D] https://ajuda.clint.digital/pt-BR/articles/15182869-como-usar-a-condicao-de-negocio-em-automacoes https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio
- Atividades dependem da etapa: ao mover um negócio (inclusive por automação), passam a valer as atividades e prazos da nova etapa [D para movimento em geral https://ajuda.clint.digital/pt-BR/articles/11704970-como-alterar-data-e-hora-das-atividades; para movimento feito por automação, I]
- Atividades não disparam automações nos artigos do grupo (não há gatilho "atividade concluída" ou "no-show") [D por omissão]; no-show é tratado movendo o negócio para a etapa "No-show", o que pode disparar "Negócio mudou de etapa" [I] https://ajuda.clint.digital/pt-BR/articles/8645099-como-marcar-no-show-na-clint
- Papéis segundo a Clint: agente de IA responde, qualifica, retoma e registra no CRM; automações disparam a retomada, movem etapa e trocam responsável; vendedor assume [D] https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp

### F.25 Exemplos completos de automações descritos nos artigos

Observação de fidelidade: os artigos descrevem exemplos em texto; nenhum traz o fluxo completo nó a nó. Os diagramas abaixo representam exatamente os passos descritos. Onde precisei ligar passos citados em partes diferentes do mesmo artigo, indico como inferência.

#### Exemplo 1: Follow-up automático com cadência 1, 3 e 7 dias e agente de IA
Fonte: https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp (2026-11-26), complementado por https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp.
Passo a passo (literal do artigo): (1) criar automação que dispara quando o contato fica sem responder e definir a espera (1 minuto a 30 dias); (2) marcar de quem conta a última mensagem (atendente, agente de IA, automação ou campanha); (3) escrever a retomada: texto livre dentro da janela de 24h ou modelo aprovado depois, com o nome do lead e o assunto; (4) definir repetição: uma vez ou a cada intervalo, com contagem pausada fora do horário se quiser; (5) colocar o agente de IA no fluxo: continua a conversa quando o lead responde e transfere para o vendedor quando está pronto. Cadência comum: 1, 3 e 7 dias. A retomada só sai para quem continua sem responder.

```mermaid
flowchart TD
    A["Gatilho: contato sem responder após o tempo definido (1 min a 30 dias)"] --> B["Considera a última mensagem de: atendente, agente de IA, automação ou campanha"]
    B --> C{"Janela de 24h aberta?"}
    C -- Sim --> D["Enviar retomada em texto livre com nome do lead e assunto"]
    C -- Não --> E["Enviar modelo aprovado pela Meta"]
    D --> F{"Lead respondeu?"}
    E --> F
    F -- Sim --> G["Agente de IA continua a conversa"]
    G --> H["Transfere para o vendedor com histórico quando o lead está pronto ou pede uma pessoa"]
    F -- Não --> I{"Repetição configurada?"}
    I -- "Sim, a cada intervalo (ex.: 1, 3 e 7 dias)" --> C
    I -- "Não, uma vez" --> J["Fim da retomada"]
```

#### Exemplo 2: Nó de envio de WhatsApp com caminhos de falha e de falta de resposta
Fonte: https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp (2026-07-29).
Passo a passo: (1) abrir o fluxo; (2) clicar no nó **Envio de mensagem de WhatsApp**; (3) escolher o comportamento para bloqueio temporário (**Reenviar em 24h** ou **Seguir no fluxo sem reenviar**) e a ação para contatos sem WhatsApp; (4) ativar **Se o contato não responder** e definir o prazo (valor + Minutos ou Horas); (5) conectar cada caminho ao próximo passo.

```mermaid
flowchart TD
    A["Envio de mensagem de WhatsApp"] --> B{"Resultado da entrega"}
    B -- "Entregue" --> C{"Contato respondeu dentro do prazo? (contagem a partir da entrega)"}
    C -- "Sim" --> D["Fluxo de resposta segue normalmente"]
    C -- "Não (Se o contato não responder)" --> E["Próximo passo configurado para quem não respondeu"]
    B -- "Bloqueio temporário (131049, 130472, 131048, 131056, 130429, 80007)" --> F{"Comportamento escolhido"}
    F -- "Reenviar em 24h (padrão)" --> G["Nova tentativa em 24h respeitando janelas da conta"]
    G -- "Entregue" --> C
    G -- "Falhou de novo" --> H["Segue para o próximo passo"]
    F -- "Seguir no fluxo sem reenviar" --> H
    B -- "Contato sem WhatsApp ou número inválido" --> I["Ação escolhida: aplicar tag, mover de etapa, lista de bloqueio ou caminho de limpeza (sem reenvio)"]
```

#### Exemplo 3: Contato sem negócio vira negócio; contato com negócio gera aviso
Fonte: https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio (2026-06-15).
Passo a passo (exemplos do artigo): "quando um contato é criado e não possui negócio > criar negócio no funil de prospecção"; "quando o contato entra em uma lista e possui negócio > enviar notificação ao vendedor responsável". A condição fica em **Condição** > **Negócio** > **Possui negócio** > operador > **Confirmar**. A ação "enviar notificação ao vendedor" não tem bloco correspondente descrito no grupo [NV]; os dois exemplos são fluxos separados no artigo.

```mermaid
flowchart TD
    subgraph F1["Fluxo A"]
        A1["Gatilho: contato criado"] --> B1{"Condição Negócio: Não possui negócio?"}
        B1 -- Sim --> C1["Ação CRM: Criar negócio no funil de prospecção (origem e etapa)"]
        B1 -- Não --> D1["Fim"]
    end
    subgraph F2["Fluxo B"]
        A2["Gatilho: contato entrou em uma lista"] --> B2{"Condição Negócio: Possui negócio?"}
        B2 -- Sim --> C2["Enviar notificação ao vendedor responsável"]
        B2 -- Não --> D2["Fim"]
    end
```

#### Exemplo 4: Horário comercial com Horário atual
Fonte: https://ajuda.clint.digital/pt-BR/articles/15607272-condicao-por-horario-atual-nas-automacoes (2026-06-23).
Passo a passo: abrir o fluxo; adicionar nó **Condição** > **+ Adicionar condição** > **Horário atual** > Tipo **Horário do dia** > operador **Entre** > horário de e para > **Dias** > confirmar fuso > salvar > conectar **Sim** e **Não**. Lógica do artigo: "se chegou em horário comercial > atender; caso contrário > agendar retorno". O artigo não diz quais blocos executam "atender" e "agendar retorno"; abaixo uso rótulos genéricos.

```mermaid
flowchart TD
    A["Contato chega ao nó de Condição"] --> B{"Horário atual: Horário do dia Entre início e fim, nos Dias marcados, no fuso da condição"}
    B -- Sim --> C["Atender"]
    B -- Não --> D["Agendar retorno"]
```

#### Exemplo 5: Lembrete por campo de data com reagendamento (consulta)
Fonte: https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo (2026-06-11).
Passo a passo: adicionar **Atraso** > **Até um campo de data** > campo de data e hora (ex.: data da consulta) > **Antes da data** 1 dia > janela de disparo opcional > casos especiais (sem data ou data passada: pular ou interromper) > **Salvar** > publicar. Exemplos do artigo: lembrar 1 dia antes da consulta; confirmar 2 horas antes; pesquisa no dia seguinte. Se a data mudar, basta o contato entrar novamente no atraso para substituir o agendamento. A ligação dos três exemplos num único fluxo é inferência minha [I].

```mermaid
flowchart TD
    A["Contato chega ao Atraso"] --> B{"Campo de data preenchido e no futuro?"}
    B -- "Não (vazio ou data passada)" --> C{"Comportamento em casos especiais"}
    C -- "Pular o atraso" --> E["Enviar lembrete"]
    C -- "Interromper o fluxo" --> X["Fluxo encerrado neste ponto"]
    B -- Sim --> D["Aguardar até 1 dia Antes da data, aplicando depois a Janela de disparo"]
    D --> E
    E --> F["Atraso: 2 horas Antes da data (confirmação)"]
    F --> G["Enviar confirmação"]
    G --> H["Atraso: Depois da data, 1 dia"]
    H --> I["Enviar pesquisa de satisfação"]
    R["Data reagendada: contato entra de novo no atraso"] -.-> D
```

#### Exemplo 6: Conversão para a Meta quando o negócio é ganho
Fonte: https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint (2026-06-25) e https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint (gatilho de status).
Passo a passo: (1) definir em que momento informar a conversão (ex.: "quando um negócio muda para ganho"); (2) abrir a automação > **Ação** > **Adicionar ação** > **Integrações** > **Enviar conversão para Meta Ads**; (3) **Evento** (ex.: Purchase); (4) **Selecione o negócio** (ex.: Negócio referente à Automação); (5) **Origem do valor** (Valor do negócio, Campo personalizado ou Valor fixo); (6) **Salvar**, salvar e publicar a automação. Regras de envio do artigo incluídas como decisões.

```mermaid
flowchart TD
    A["Gatilho: Negócio atualizou o status para ganho (origem X)"] --> B["Ação Integrações: Enviar conversão para Meta Ads, evento Purchase"]
    B --> C{"Contato veio de anúncio Click to WhatsApp?"}
    C -- Não --> N1["Evento não enviado à Meta"]
    C -- Sim --> D{"Contato tem telefone?"}
    D -- Não --> N2["Evento não enviado"]
    D -- Sim --> E{"Origem do valor"}
    E -- "Valor do negócio ou Campo personalizado, com negócio associado" --> F["Envia evento com valor na moeda da conta"]
    E -- "Valor do negócio ou Campo personalizado, sem negócio associado" --> G["Envia evento sem valor"]
    E -- "Valor fixo" --> F
    F --> H["Registro no histórico da automação: evento, valor, canal"]
    G --> H
    N1 --> H
    N2 --> H
```
Nota: o artigo diz que "todo envio (sucesso ou erro)" é registrado; não diz explicitamente que os casos "não enviado" geram registro, por isso as setas N1/N2 para H são inferência [I].

#### Exemplo 7: Qualificação com IA e transições (fora do grupo, citado pelo construtor)
Fonte: https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao (2026-07-01, fora do grupo); bloco listado em https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint.
Passo a passo: **Conversação** > **Iniciar atendimento** (agente, conta Meta, dispositivo, mapeamento de campos, modelo, tempo de resposta, criatividade, histórico) > bloco **Conversação** (**Adicionar texto**, **Prompt da conversa**, modelo **Fora da janela**, **Transição da Conversa** com "Sem resposta" obrigatória). Exemplo do artigo: IA pergunta "Você já usa algum CRM para organizar suas vendas?"; Sim > fluxo de comparação; Não > fluxo de educação; não responde ou em dúvida > fluxo de apoio com pergunta mais simples.

```mermaid
flowchart TD
    A["Iniciar atendimento: agente, conta Meta, dispositivo, campos mapeados"] --> B["Conversação: IA pergunta se o lead já usa um CRM"]
    B --> C{"Transição da Conversa"}
    C -- "Responde Sim" --> D["Fluxo de comparação de CRM"]
    C -- "Responde Não" --> E["Fluxo de educação"]
    C -- "Sem resposta no tempo limite ou em dúvida" --> F["Fluxo de apoio: pergunta mais simples sobre planilhas ou caderno"]
```

### F.26 Leitura para o Studio Gestão (síntese do motor)
- Modelo mínimo a reproduzir: gatilhos (eventos de pipeline, mensagem recebida, campo alterado, tempo na etapa, data relativa com repetição anual), condições (tag, campo, negócio, horário), ações (tag, responsável, status de atendimento, etapa, origem, status do negócio, criar negócio, salvar campo, webhook), envios (WhatsApp com caminhos de falha e prazo de resposta, SMS, Instagram), atrasos (tempo, data fixa, campo de data com janela) e insights por nó [I].
- Para noivas, o gatilho por data do casamento com offsets e o atraso por campo de data cobrem a maior parte da cadência pré-evento; a reconciliação de agendamentos quando a data muda é requisito obrigatório (casamentos remarcados) [I].
- Separar, como a Clint faz, a cadência humana (atividades por etapa) do motor automático, ligando os dois pelo pipeline [I].

---

## B. Regras, números e detalhes finos

Preços e planos
- Módulo de Automações: R$ 299,00/mês; contratação só por Administrador; inclui 1 Agente de IA; agentes extras contratados à parte https://ajuda.clint.digital/pt-BR/articles/12044652-como-contratar-o-modulo-de-automacoes-na-clint
- Artigo comercial: "todo plano tem pelo menos 1 agente de IA incluso", conversas cobradas por consumo e "teto de gasto que você define" https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp
- IA por interação: GPT-5 Mini R$ 0,05; GPT-4.1 Mini R$ 0,05; GPT-5 R$ 0,16; GPT-4.1 R$ 0,16; GPT-5.2 R$ 0,30; Claude 4.5 Haiku R$ 0,13; Claude 4.5 Sonnet R$ 0,38; cada mensagem enviada pela IA gera cobrança https://ajuda.clint.digital/pt-BR/articles/12069761-como-funciona-a-cobranca-de-interacoes-de-ia
- Voz: R$ 0,15 a cada 30 segundos de áudio; cada envio cobrado https://ajuda.clint.digital/pt-BR/articles/12745121-como-funciona-a-cobranca-do-disparo-de-mensagens-de-voz-em-automacoes
- WhatsApp Oficial (Brasil, por mensagem entregue): Marketing R$ 0,54; Utilidade R$ 0,05; Serviço R$ 0,05 a partir de 01/10/2026, gratuita até 30/09/2026; não entregue não é cobrada; vale para Atendimento, Automações e Campanhas; outros países pela tabela da Meta; exemplo 1.000 × R$ 0,54 = R$ 540,00 https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas
- SMS e SMS Flash: cada envio cobrado (valor no artigo 12578688, fora do grupo) https://ajuda.clint.digital/pt-BR/articles/12770254-como-incluir-envio-de-sms-sms-flash-em-fluxos-de-automacao
- CAPI: Meta cita redução média de até 17,8% no custo por resultado https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint

Carteira
- Alerta (tela e e-mail) quando o saldo atinge R$ 15,00 https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e
- Pausa ao chegar a R$ 0,00 ou menos https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e; "negativo" https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo; "chega a zero" para modelos de WhatsApp https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas
- Recarga automática: valor, gatilho de saldo mínimo, limite máximo diário ou sem limite; exemplo R$ 50,00 / R$ 100,00 / R$ 500,00 por dia; cartão "padrão para carteira" obrigatório; nova tentativa após 24 horas; uma recarga por vez https://ajuda.clint.digital/pt-BR/articles/12860999-como-habilitar-a-recarga-automatica-na-sua-carteira-clint
- QR Code PIX não pago fica em "Aguardando pagamento" https://ajuda.clint.digital/pt-BR/articles/12067690-como-adicionar-saldo-na-sua-carteira-clint
- Recargas só por administrador https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo
- URL da carteira: app.clint.digital/settings/wallet https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e

Gatilhos e tempos
- Comparadores de mensagem: É, Contém, Contém palavra inteira, Começa com, Não contém https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint
- Gatilhos combinados por OU https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo
- Tempo na etapa: minutos, horas ou dias; origem obrigatória; etapas opcionais (vazio = todas); só negócios que entram depois da criação https://ajuda.clint.digital/pt-BR/articles/15345388-como-usar-gatilho-de-tempo-na-etapa
- Gatilho baseado em data: offset em minutos, horas ou dias, antes/depois/no dia; janela de dias e horário; repetição anual; campo vazio não agenda; identificador único por agendamento https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data
- Follow-up por silêncio: 1 minuto a 30 dias; cadência sugerida 1, 3 e 7 dias https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp
- CTWA: 24h para responder e abrir janela de 72h; templates gratuitos na janela; após 72h só templates aprovados https://ajuda.clint.digital/pt-BR/articles/14998038-como-usar-gatilho-de-click-to-whatsapp
- Suspensão automática por 30 minutos ao responder pelo chat https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico
- Suspensão manual em segundos, minutos, horas, dias ou indefinida https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico
- Prazo "Se o contato não responder": Minutos ou Horas, contado da entrega https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp
- Reenvio de bloqueio temporário: 24h, uma tentativa https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp
- Atraso: Esperar um tempo, Até uma data fixa, Até um campo de data (Na data exata, Antes da data, Depois da data; minutos, horas, dias) https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo
- Horário atual: HH:mm; DD/MM/AAAA HH:mm; Após, Anterior, Entre; fuso exibido "(UTC−03:00)"; recomendado IANA "America/Sao_Paulo" https://ajuda.clint.digital/pt-BR/articles/15607272-condicao-por-horario-atual-nas-automacoes

Códigos de erro da Meta (reenvio em 24h)
- 131049 limite de mensagens de marketing por contato; 130472 número em experimento da Meta; 131048 limite de spam; 131056 limite de envios para o mesmo contato; 130429 limite de velocidade da API; 80007 limite de capacidade da conta https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp

Limites de conteúdo
- SMS 1060 caracteres; SMS Flash 160 https://ajuda.clint.digital/pt-BR/articles/12770254-como-incluir-envio-de-sms-sms-flash-em-fluxos-de-automacao
- Voz: mp3, mínimo 3 segundos https://ajuda.clint.digital/pt-BR/articles/12771974-como-incluir-envio-de-mensagem-de-voz-em-fluxos-de-automacao
- Prompt de IA 5000 caracteres; histórico de 30 mensagens (fora do grupo) https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao

Nomes literais de ações, condições e opções
- Ações: Adicionar tag; Mudar setor e atendente (antes Atribuir atendente); Mudar status do atendimento (Aberto, Em espera, Encerrado); Enviar webhook (Criar integração, POST); Enviar conversão para Meta Ads; Salvar campos (Definir campo); Mover para etapa; Mover para origem; Criar negócio (Selecionar origem e etapa); Definir status do negócio (Selecionar status) https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer https://ajuda.clint.digital/pt-BR/articles/16110916-como-mudar-o-status-do-atendimento-em-fluxos-de-automacao https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint https://ajuda.clint.digital/pt-BR/articles/14978681-como-mover-contatos-de-origem-em-automacoes
- Seletor de negócio: Negócio referente à automação; Negócio mais recente; Primeiro negócio; Negócio com última atualização https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer
- Condições: Contém, Não contém, Sem tag no contato (tag); Contém, Não contém, Igual, Diferente, Está vazio, Não está vazio (campo, em Contatos/Empresas/Negócios); Dono do negócio, Origem, Etapa, Status, Data de criação, Tempo na etapa, Possui negócio/Não possui negócio (negócio); Horário do dia, Data específica (horário atual) https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos https://ajuda.clint.digital/pt-BR/articles/15182869-como-usar-a-condicao-de-negocio-em-automacoes https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio https://ajuda.clint.digital/pt-BR/articles/15607272-condicao-por-horario-atual-nas-automacoes
- Correspondência: Corresponder a todas as condições; Corresponder a qualquer condição https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos
- Eventos CAPI: Purchase, LeadSubmitted, QualifiedLead, InitiateCheckout, AddToCart, ViewContent, OrderCreated, OrderShipped, OrderDelivered, OrderCanceled, OrderReturned, CartAbandoned, RatingProvided, ReviewProvided; com valor: Purchase, InitiateCheckout, AddToCart, OrderCreated, OrderShipped; origem do valor: Valor do negócio, Campo personalizado, Valor fixo https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint
- Nó de WhatsApp: Reenviar em 24h; Seguir no fluxo sem reenviar; Se o contato não responder; Salvar dados https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp
- Voz: Anexe um áudio; Configurações de Envio; Período de Envio; Não limitar período https://ajuda.clint.digital/pt-BR/articles/12771974-como-incluir-envio-de-mensagem-de-voz-em-fluxos-de-automacao
- Recarga: Adicionar saldo de; Quando meu saldo for inferior a; Com o limite máximo de recarga de; Sem limite máximo de recarga diário https://ajuda.clint.digital/pt-BR/articles/12860999-como-habilitar-a-recarga-automatica-na-sua-carteira-clint
- Duplicação: nome + "(Cópia)", rascunho https://ajuda.clint.digital/pt-BR/articles/13826669-como-duplicar-uma-automacao-ja-existente
- Variáveis: ícone {} / { } https://ajuda.clint.digital/pt-BR/articles/14980054-como-adicionar-variaveis-e-emojis-em-mensagens-de-lista https://ajuda.clint.digital/pt-BR/articles/12770254-como-incluir-envio-de-sms-sms-flash-em-fluxos-de-automacao; Adicionar variáveis (negócio, contato, organização, usuário) https://ajuda.clint.digital/pt-BR/articles/5120130-como-criar-alterar-e-utilizar-variaveis-nas-atividades

Permissões e perfis
- Contratar Automações: Administrador https://ajuda.clint.digital/pt-BR/articles/12044652-como-contratar-o-modulo-de-automacoes-na-clint
- Criar automação: permissão específica (nome só em captura) https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint
- Recarregar Carteira: administrador https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo
- Visão de atividades: Conta > Usuários > Permissões > Páginas; só administrador libera https://ajuda.clint.digital/pt-BR/articles/11705177-como-ativar-a-permissao-de-acesso-ao-modulo-de-atividades
- Configuração de Atividades (editar data de atividade específica) https://ajuda.clint.digital/pt-BR/articles/12500901-como-alterar-a-data-de-uma-atividade-especifica-dentro-de-um-negocio
- Editar data da conclusão de atividades https://ajuda.clint.digital/pt-BR/articles/12548833-como-editar-a-data-de-execucao-de-atividades-ja-concluidas-ou-ignoradas
- Editar data de no-show https://ajuda.clint.digital/pt-BR/articles/12597455-como-editar-a-data-de-no-show
- Não administradores precisam de permissão para editar atividades https://ajuda.clint.digital/pt-BR/articles/4891379-como-criar-editar-atividades-dentro-de-um-negocio
- Visualização de negócios configurada pelo administrador por origem (todos, só seus, seus e sem dono) https://ajuda.clint.digital/pt-BR/articles/6046757-visualizacao-de-negocios

Comportamentos em falha
- Sem atendimento: Mudar status do atendimento não tem efeito, fluxo segue https://ajuda.clint.digital/pt-BR/articles/16110916-como-mudar-o-status-do-atendimento-em-fluxos-de-automacao
- CAPI: sem telefone não envia; sem negócio envia sem valor; sucesso e erro no histórico https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint
- Saldo esgotado: fluxos pagos suspensos; campanhas não enviadas; agendadas canceladas https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas
- Spam: aviso vermelho (health check) na conversa https://ajuda.clint.digital/pt-BR/articles/11672609-boas-praticas-em-automacoes
- Lista de bloqueio: envio ignorado e motivo registrado; saída manual https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp
- Contato suspenso: fluxos interrompidos definitivamente, sem retomada do ponto https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico

Atividades e pipeline
- Status de atividade: Em dia, Atrasado, Concluído, Ignorada https://ajuda.clint.digital/pt-BR/articles/11642894-como-funciona-o-modulo-de-atividades-da-clint https://ajuda.clint.digital/pt-BR/articles/11943082-como-realizar-acoes-em-massa-no-modulo-de-atividades https://ajuda.clint.digital/pt-BR/articles/12548833-como-editar-a-data-de-execucao-de-atividades-ja-concluidas-ou-ignoradas
- Tipos: Ligação, WhatsApp, Instagram, E-mail, Tarefa, Agendamento, Reunião https://ajuda.clint.digital/pt-BR/articles/8986165-como-definir-os-tipos-de-atividades-em-um-modelo
- Prazos relativos em horas, dias, semanas, meses ou anos ("em 1 dia", "em 1 semana") https://ajuda.clint.digital/pt-BR/articles/11704970-como-alterar-data-e-hora-das-atividades
- Agendamento por ação rápida não conta nos indicadores https://ajuda.clint.digital/pt-BR/articles/4886762-como-agendar-uma-reuniao
- Filtro de data do pipeline: criação, ganho, perdido, agendamento https://ajuda.clint.digital/pt-BR/articles/6662705-como-filtrar-na-pipeline
- Filtro de atividades: selecionar máximo antes do mínimo https://ajuda.clint.digital/pt-BR/articles/6662705-como-filtrar-na-pipeline
- Exportação CSV de negócios: data de criação, etapa, status, dono https://ajuda.clint.digital/pt-BR/articles/7039106-como-fazer-exportacao-de-negocios

---

## C. Contradições e desatualizações

1. Lista de gatilhos e condições desatualizada em https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint (atualizado em 2026-03-17, mas com conteúdo antigo): diz que há só dois tipos de gatilho (WhatsApp e Negócios) e que a única condição é a de tag, que "cessa" o fluxo se falsa. Artigos posteriores mostram as famílias WhatsApp, Negócios e Contatos (https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo), Instagram, Campo, Tempo na etapa, Gatilho baseado em data, e condições de campo, negócio e horário, com ramos Sim/Não.
2. Nome da ação de atendimento: "Atribuir um atendente" em https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint x "Mudar setor e atendente (antes chamada de Atribuir atendente)" em https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer.
3. Criar negócio: https://ajuda.clint.digital/pt-BR/articles/11672609-boas-praticas-em-automacoes (2025-06) diz que cria um novo negócio e "não atualiza um existente"; https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer (2026-07) diz que, se já existir negócio vinculado, "ele será apenas atualizado". Provável mudança de comportamento; confirmar.
4. Reativação após falta de saldo: https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo diz que as automações são "reativadas automaticamente, sem necessidade de ajustes manuais"; https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas (mais recente, 2026-09) diz que, para automações com modelos de mensagem, "depois de recarregar, é só publicá-las novamente".
5. Limiar de pausa: "R$0,00 ou menos" (https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e), "negativo" (https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo), "chega a zero" (https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas).
6. Escopo da Carteira: https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e diz que os créditos são para funcionalidades "disponíveis exclusivamente dentro de fluxos de Automação" e lista como débitos IA e SMS; https://ajuda.clint.digital/pt-BR/articles/12067690-como-adicionar-saldo-na-sua-carteira-clint inclui mensagens da Meta e transcrições; https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas cobra também mensagens do Atendimento e das Campanhas.
7. Ações pagas que pausam: https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo lista Voz, SMS, SMS Flash e IA; https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e lista IA, Voz e SMS; https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas inclui automações que enviam modelos de WhatsApp.
8. Preço e inclusão do módulo: https://ajuda.clint.digital/pt-BR/articles/12044652-como-contratar-o-modulo-de-automacoes-na-clint (2025-09) trata Automações como add-on de R$ 299,00/mês com 1 agente; https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp (2026-11) afirma que automações e agentes "já vêm no plano" e que todo plano tem ao menos 1 agente. Pode ser mudança de política comercial.
9. Boas práticas https://ajuda.clint.digital/pt-BR/articles/11672609-boas-praticas-em-automacoes diz que não existe suspensão automática de automações; https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico descreve suspensão automática de 30 minutos ao responder pelo chat. São contextos diferentes, mas o artigo de boas práticas está desatualizado (2025-06).
10. Tag do contato ou do negócio: https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint fala em negócio que contém a tag; https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos fala em contato que possui a tag; https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer diz "adicionar tag aos contatos" e depois "aplicar aos negócios".
11. Comparadores de campo: o gatilho de campo cita "é maior que" e "é igual a" (https://ajuda.clint.digital/pt-BR/articles/14978921-como-usar-o-gatilho-de-campos-em-automacoes); a condição de campo só tem Contém, Não contém, Igual, Diferente, Está vazio, Não está vazio (https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos); o filtro do pipeline lista contém, não contém, diferente, está vazio, não está vazio, sem "igual" (https://ajuda.clint.digital/pt-BR/articles/6662705-como-filtrar-na-pipeline).
12. Entidades dos campos de data: atraso aceita campo do contato, negócio ou organização (https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo); gatilho baseado em data só contato ou negócio (https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data); condição de campo usa "Empresas" e atividades usam "Organização" para a mesma entidade (https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos https://ajuda.clint.digital/pt-BR/articles/5120130-como-criar-alterar-e-utilizar-variaveis-nas-atividades).
13. Caminho de menus inconsistente: https://ajuda.clint.digital/pt-BR/articles/15345388-como-usar-gatilho-de-tempo-na-etapa manda acessar "módulo de Negócios" e depois Automações; https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio fala em "Automação no menu lateral"; os demais falam em menu superior **Automações**. Rótulos "Adicionar gatilho" x "+ Novo gatilho" x "Gatilho" na aba lateral.
14. Prazo de resposta: no nó de WhatsApp só Minutos ou Horas (https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp); no follow-up comercial vai de 1 minuto a 30 dias (https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp); na IA, minutos, horas ou dias (https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao). Podem ser recursos diferentes.
15. Mensagem de voz: o texto diz "No caso de entender que faz-se necessário limitar o horário de envio... selecione 'Não limitar período'", lógica invertida; e o botão "Entenda como é feita a cobrança do envio de Voz" aponta para o artigo de SMS (https://ajuda.clint.digital/pt-BR/articles/12771974-como-incluir-envio-de-mensagem-de-voz-em-fluxos-de-automacao).
16. SMS com limite de 1060 caracteres (https://ajuda.clint.digital/pt-BR/articles/12770254-como-incluir-envio-de-sms-sms-flash-em-fluxos-de-automacao) é valor atípico; pode ser erro de digitação (ex.: 1600) [NV].
17. Botão de recarga automática em https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo aponta para a coleção, não para o artigo https://ajuda.clint.digital/pt-BR/articles/12860999-como-habilitar-a-recarga-automatica-na-sua-carteira-clint.
18. Insights: a visão geral cita "Quem iniciou, concluiu ou abandonou o fluxo" (https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral), métrica que não aparece no artigo detalhado (https://ajuda.clint.digital/pt-BR/articles/12601916-insights-em-automacoes).
19. Artigos antigos com chance de comportamento mudado: https://ajuda.clint.digital/pt-BR/articles/6046757-visualizacao-de-negocios e https://ajuda.clint.digital/pt-BR/articles/7039106-como-fazer-exportacao-de-negocios (2024-09), https://ajuda.clint.digital/pt-BR/articles/8885796-como-extrair-somente-uma-etapa-da-minha-pipeline (2024-01, workaround de tag para exportar uma etapa; menus "mais > conta"), https://ajuda.clint.digital/pt-BR/articles/8986165-como-definir-os-tipos-de-atividades-em-um-modelo (2025-03, diz que e-mail exige Gmail, enquanto https://ajuda.clint.digital/pt-BR/articles/4891414-com-enviar-um-e-mail-pela-plataforma de 2026 aceita Microsoft), https://ajuda.clint.digital/pt-BR/articles/5120130-como-criar-alterar-e-utilizar-variaveis-nas-atividades (2025-05).
20. Link interno antigo em https://ajuda.clint.digital/pt-BR/articles/4891379-como-criar-editar-atividades-dentro-de-um-negocio para intercom.help/clintcenter (domínio anterior da central).
21. Suspensão: o artigo diz que só fluxos com ao menos um bloco de WhatsApp podem ser suspensos, mas também que "todas as automações relacionadas a esse contato" são suspensas (https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico); não fica claro o que acontece com fluxos sem WhatsApp.

---

## D. Lacunas (só confirmáveis com conta autenticada)

1. Lista completa dos gatilhos de WhatsApp e de Contatos (aparecem só em capturas de https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo).
2. Funcionamento de **Iniciar outra automação** e **Randomizador** (percentuais, passagem de contexto) https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint.
3. Existência de ações de criar atividade, enviar e-mail, notificar usuário interno, remover tag e atualizar responsável do negócio (citadas genericamente em https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint).
4. Webhook: formato do payload, cabeçalhos, autenticação, timeout, retentativas, registro de falhas https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer.
5. Reentrada: um contato pode estar duas vezes no mesmo fluxo? O gatilho dispara de novo se o evento se repetir enquanto o contato está em atraso?
6. Concorrência entre fluxos: regra do "último fluxo prevalece" vale só para IA no mesmo dispositivo ou para qualquer envio? (https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao)
7. Onde fica o "histórico da automação" citado no CAPI, e se existe log por contato e por execução https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint.
8. Versionamento: é possível ver diferenças ou restaurar versões? https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint
9. Desativar uma automação: contatos em atraso são descartados ou continuam? https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral
10. Suspensão por saldo: contatos em atraso no momento da pausa retomam ou se perdem? https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo
11. Valor do prazo de expiração do **Salvar dados** e como funciona a captura de respostas https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp.
12. Comparadores completos do gatilho de campo e operadores de cada condição de negócio (ex.: Data de criação, Tempo na etapa) https://ajuda.clint.digital/pt-BR/articles/14978921-como-usar-o-gatilho-de-campos-em-automacoes https://ajuda.clint.digital/pt-BR/articles/15182869-como-usar-a-condicao-de-negocio-em-automacoes.
13. Semântica entre grupos de condições (E ou OU) https://ajuda.clint.digital/pt-BR/articles/15182869-como-usar-a-condicao-de-negocio-em-automacoes.
14. Gatilho baseado em data: registros já existentes com a data preenchida antes da publicação são agendados? Data passada? https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data
15. Comportamento do envio de voz fora do **Período de Envio** (espera ou descarta) https://ajuda.clint.digital/pt-BR/articles/12771974-como-incluir-envio-de-mensagem-de-voz-em-fluxos-de-automacao.
16. Preço do SMS e SMS Flash (artigo 12578688, fora do grupo).
17. Limites de quantidade (fluxos por conta, nós por fluxo, execuções por minuto).
18. Gatilho "Tempo na etapa": se o negócio sai e volta, o relógio reinicia?
19. Nome exato da permissão para criar automação (só em captura) https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint.
20. Valor mínimo de recarga PIX e regras de estorno https://ajuda.clint.digital/pt-BR/articles/12067690-como-adicionar-saldo-na-sua-carteira-clint.
21. Se a ação Mover para etapa executada por automação dispara outros fluxos com gatilho "Negócio mudou de etapa" (encadeamento e risco de laço).
22. Modo de teste ou simulação (não há menção).

---

## E. Linhas CSV

```csv
id,modulo,funcionalidade,objetivo,status_evidencia,plano_ou_restricao,fonte_url,atualizado_em,aplicacao_studio_gestao,complexidade,confianca
AUT-001,Automações,"Contratação do módulo de Automações","Liberar o construtor de fluxos","Confirmada por documentação oficial","R$ 299,00/mês; só Administrador; 1 agente de IA incluso","https://ajuda.clint.digital/pt-BR/articles/12044652-como-contratar-o-modulo-de-automacoes-na-clint",2025-09-11,"Automação como recurso de plano com 1 agente de atendimento para noivas e alunas",baixa,alta
AUT-002,Automações,"Criação de fluxo, rascunho, publicação e versões","Montar e publicar fluxos versionados","Confirmada por documentação oficial","Permissão de usuário para criar automação","https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint",2026-07-02,"Congelar versão do fluxo por cliente para noivas com evento distante",alta,alta
AUT-003,Automações,"Gatilhos e lógica OU entre múltiplos gatilhos","Definir eventos que iniciam o fluxo","Confirmada por documentação oficial","Lista completa só em capturas","https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo",2026-03-02,"Um fluxo iniciado por WhatsApp, Instagram ou negócio criado em Noivas",média,alta
AUT-004,Automações,"Gatilhos de negócio: criado, mudou de etapa, atualizou status","Reagir a eventos do pipeline","Confirmada por documentação oficial","Filtro por origem/etapa/status","https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint",2026-03-17,"Contrato assinado dispara boas-vindas e prova de maquiagem",média,alta
AUT-005,Automações,"Gatilho de mensagem de WhatsApp","Iniciar fluxo por palavra-chave","Confirmada por documentação oficial","Evitar palavras genéricas","https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint",2026-03-17,"Palavra orçamento noiva inicia qualificação",baixa,alta
AUT-006,Automações,"Gatilho Click to WhatsApp","Iniciar fluxo a partir de anúncio CTWA","Confirmada por documentação oficial","Facebook conectado; janela 24h/72h","https://ajuda.clint.digital/pt-BR/articles/14998038-como-usar-gatilho-de-click-to-whatsapp",2026-05-19,"Anúncios de Dia da Noiva e cursos com boas-vindas automáticas",alta,alta
AUT-007,Automações,"Gatilhos de Instagram (mensagem, comentário, menção em story, resposta a story)","Iniciar fluxo por interação no Instagram","Confirmada por documentação oficial","Instagram conectado; menção sem filtro de texto","https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint",2026-07-27,"Comentário em post de noiva gera DM com link de agenda",alta,alta
AUT-008,Automações,"Gatilho de campo (Valor do campo foi alterado)","Iniciar fluxo por alteração de campo","Confirmada por documentação oficial","Comparadores completos não documentados","https://ajuda.clint.digital/pt-BR/articles/14978921-como-usar-o-gatilho-de-campos-em-automacoes",2026-05-05,"Data do casamento preenchida inicia cadência pré-evento",média,alta
AUT-009,Automações,"Gatilho Tempo na etapa","Agir sobre negócios parados","Confirmada por documentação oficial","Sem retroatividade; origem obrigatória","https://ajuda.clint.digital/pt-BR/articles/15345388-como-usar-gatilho-de-tempo-na-etapa",2026-06-09,"Orçamento parado 3 dias gera follow-up",média,alta
AUT-010,Automações,"Gatilho baseado em data","Agendar fluxos por campo de data com offset e repetição anual","Confirmada por documentação oficial","Campo vazio não agenda","https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data",2026-06-09,"D-90, D-7, D+1 do casamento e aniversário de casamento anual",alta,alta
AUT-011,Automações,"Gatilhos de Contatos","Iniciar fluxo por eventos do contato","Não verificada","Lista só em captura","https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo",2026-03-02,"Tag madrinha adicionada inicia fluxo de pacote",média,baixa
AUT-012,Automações,"Condição de tag","Ramificar por tags","Confirmada por documentação oficial","Contém, Não contém, Sem tag no contato","https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos",2026-03-12,"Noiva VIP segue caminho com atendente sênior",baixa,alta
AUT-013,Automações,"Condição de campo","Ramificar por valor de campo","Confirmada por documentação oficial","Sem operadores numéricos documentados","https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos",2026-03-12,"Separar noiva, madrinha, social, curso e mentoria",baixa,alta
AUT-014,Automações,"Lógica entre condições (todas/qualquer) e grupos","Combinar critérios","Confirmada por documentação oficial","Semântica entre grupos não documentada","https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos",2026-03-12,"Noiva E data do casamento preenchida",média,média
AUT-015,Automações,"Condição de negócio","Ramificar por dono, origem, etapa, status, criação, tempo na etapa","Confirmada por documentação oficial","Operadores não documentados","https://ajuda.clint.digital/pt-BR/articles/15182869-como-usar-a-condicao-de-negocio-em-automacoes",2026-05-19,"Notificar a maquiadora dona do negócio",média,média
AUT-016,Automações,"Condição Possui/Não possui negócio","Verificar se o contato tem negócio","Confirmada por documentação oficial","Sem filtro de pipeline; negócio do gatilho conta","https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio",2026-06-15,"Contato novo sem negócio vira negócio em Leads Noivas",baixa,alta
AUT-017,Automações,"Condição Horário atual","Ramificar por hora, dia da semana ou data","Confirmada por documentação oficial","Fuso por condição; sem feriados","https://ajuda.clint.digital/pt-BR/articles/15607272-condicao-por-horario-atual-nas-automacoes",2026-06-23,"Fora do horário do estúdio responde e agenda retorno",baixa,alta
AUT-018,Automações,"Atrasos (tempo, data fixa, campo de data)","Pausar o fluxo até o momento certo","Confirmada por documentação oficial","Só campos data e hora; versão congelada","https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo",2026-06-11,"Lembrete 1 dia antes do atendimento e pesquisa no dia seguinte",alta,alta
AUT-019,Automações,"Envio WhatsApp Oficial e Lista de mensagem","Enviar mensagens pelo fluxo","Confirmada por documentação oficial","WhatsApp Oficial; cobrança por entrega","https://ajuda.clint.digital/pt-BR/articles/14980054-como-adicionar-variaveis-e-emojis-em-mensagens-de-lista",2026-05-05,"Lista de serviços com nome da cliente",alta,média
AUT-020,Automações,"Tratamento de não entregues e sem resposta","Evitar fluxos parados","Confirmada por documentação oficial","Reenvio único em 24h; incompatível com Salvar dados","https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp",2026-07-29,"Noiva sem resposta em 4h gera tarefa para vendedora",alta,alta
AUT-021,Automações,"Envio de SMS e SMS Flash","Enviar SMS no fluxo","Confirmada por documentação oficial","1060 e 160 caracteres; cobrado na Carteira","https://ajuda.clint.digital/pt-BR/articles/12770254-como-incluir-envio-de-sms-sms-flash-em-fluxos-de-automacao",2025-11-06,"SMS de confirmação na véspera do casamento",média,alta
AUT-022,Automações,"Envio de mensagem de voz","Disparar áudio como ligação","Confirmada por documentação oficial","mp3, mínimo 3 s; R$ 0,15 por 30 s","https://ajuda.clint.digital/pt-BR/articles/12771974-como-incluir-envio-de-mensagem-de-voz-em-fluxos-de-automacao",2025-11-10,"Áudio da maquiadora lembrando a prova",média,alta
AUT-023,Automações,"Envio de mensagem no Instagram","Responder por DM no fluxo","Confirmada por documentação oficial","Instagram conectado","https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint",2026-07-27,"DM com tabela de pacotes de madrinhas",média,alta
AUT-024,Automações,"Ação Adicionar tag","Marcar contatos no fluxo","Confirmada por documentação oficial","Sem ação de remover tag documentada","https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer",2026-07-28,"Tag interessada em curso",baixa,alta
AUT-025,Automações,"Ação Mudar setor e atendente","Direcionar atendimento","Confirmada por documentação oficial","Setor obrigatório; atendente opcional","https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer",2026-07-28,"Setor Noivas para a maquiadora responsável",baixa,alta
AUT-026,Automações,"Ação Mudar status do atendimento","Abrir, pôr em espera ou encerrar atendimento","Confirmada por documentação oficial","Sem atendimento não tem efeito","https://ajuda.clint.digital/pt-BR/articles/16110916-como-mudar-o-status-do-atendimento-em-fluxos-de-automacao",2026-07-29,"Encerrar atendimento após confirmação automática",baixa,alta
AUT-027,Automações,"Ação Enviar webhook","Enviar dados a sistema externo","Confirmada por documentação oficial","Só POST; falhas não documentadas","https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer",2026-07-28,"Integrar fechamento de pacote ao financeiro",média,média
AUT-028,Automações,"Ação Enviar conversão para Meta Ads (CAPI)","Devolver conversões à Meta","Confirmada por documentação oficial","Só contatos CTWA com telefone","https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint",2026-06-25,"Noiva ganha envia Purchase com valor do pacote",alta,alta
AUT-029,Automações,"Ação Salvar campos","Gravar valor fixo em campo","Confirmada por documentação oficial","Valor fixo","https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer",2026-07-28,"Registrar origem do lead Instagram",baixa,alta
AUT-030,Automações,"Ação Mover para etapa","Mover negócio no funil","Confirmada por documentação oficial","Seletor de negócio com 4 opções","https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer",2026-07-28,"Mover para Prova a agendar",baixa,alta
AUT-031,Automações,"Ação Mover para origem","Transferir entre funis","Confirmada por documentação oficial","Etapa opcional","https://ajuda.clint.digital/pt-BR/articles/14978681-como-mover-contatos-de-origem-em-automacoes",2026-05-05,"Noiva concluída vai para Pós-venda",baixa,média
AUT-032,Automações,"Ação Criar negócio","Criar negócio em origem e etapa","Confirmada por documentação oficial","Atualização de existente contraditória","https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer",2026-07-28,"Lead de curso vira negócio em Cursos",baixa,média
AUT-033,Automações,"Ação Definir status do negócio","Marcar aberto, ganho ou perdido","Confirmada por documentação oficial","Motivo de perda não documentado","https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer",2026-07-28,"Perdido após 3 follow-ups sem resposta",baixa,alta
AUT-034,Automações,"Iniciar outra automação e Randomizador","Encadear fluxos e dividir contatos","Não verificada","Sem documentação","https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint",2026-07-02,"Subfluxo de confirmação reutilizado; teste A/B de ofertas",média,baixa
AUT-035,Automações,"Interações de conversa por IA","IA conduz conversa e coleta campos","Confirmada por documentação oficial","Cobrança por interação; prompt 5000 caracteres","https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint | https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao",2026-07-02,"IA coleta data, local e número de madrinhas",alta,média
AUT-036,Automações,"Duplicar automação","Copiar fluxo como rascunho","Confirmada por documentação oficial","Cópia precisa ser publicada","https://ajuda.clint.digital/pt-BR/articles/13826669-como-duplicar-uma-automacao-ja-existente",2026-03-17,"Duplicar fluxo de noivas para madrinhas",baixa,alta
AUT-037,Automações,"Filtro por nome e ativar/desativar com 1 clique","Gerenciar muitos fluxos","Confirmada por documentação oficial","Efeito em contatos em andamento não documentado","https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral",2026-04-20,"Pausar fluxos de cursos fora de temporada",baixa,alta
AUT-038,Automações,"Insights em automações","Medir desempenho por gatilho e bloco","Confirmada por documentação oficial","Não documentado período","https://ajuda.clint.digital/pt-BR/articles/12601916-insights-em-automacoes",2026-05-21,"Ver quantas noivas responderam ao lembrete",média,alta
AUT-039,Automações,"Exportar contatos dos Insights em CSV","Baixar contatos de um bloco","Confirmada por documentação oficial","Só contatos visíveis no momento","https://ajuda.clint.digital/pt-BR/articles/15890522-como-exportar-contatos-dos-insights-de-automacoes-em-csv",2026-07-13,"Exportar madrinhas sem resposta para ligação",baixa,alta
AUT-040,Atendimento/Automações,"Suspender automações para um contato","Pausar robô durante atendimento humano","Confirmada por documentação oficial","Só fluxos com WhatsApp; auto 30 min ao responder","https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico",2026-01-15,"Pausar lembretes enquanto a maquiadora conversa com a noiva",média,alta
AUT-041,Automações,"Boas práticas e health check de spam","Evitar falhas de configuração","Confirmada por documentação oficial","Sem modo de teste","https://ajuda.clint.digital/pt-BR/articles/11672609-boas-praticas-em-automacoes | https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint",2025-06-28,"Validar nós soltos antes de publicar",baixa,alta
AUT-042,Automações/IA,"Follow-up automático por silêncio do lead","Retomar leads que pararam de responder","Confirmada por documentação oficial","Artigo comercial; nome do gatilho não informado","https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp",2026-11-26,"Retomada de orçamentos de noiva em 1, 3 e 7 dias",alta,média
AUT-043,Carteira Clint,"Carteira: saldo, PIX e cartões","Saldo pré-pago para recursos por uso","Confirmada por documentação oficial","Recarga só por administrador","https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e | https://ajuda.clint.digital/pt-BR/articles/12067690-como-adicionar-saldo-na-sua-carteira-clint | https://ajuda.clint.digital/pt-BR/articles/12067850-como-adicionar-editar-ou-remover-cartao-de-credito-na-carteira-clint",2026-07-08,"Créditos de SMS e IA por unidade; modelo para saldo de pacotes",média,alta
AUT-044,Carteira Clint/Automações,"Pausa de automações por saldo zerado ou negativo","Bloquear ações pagas sem saldo","Confirmada por documentação oficial","Regras de reativação conflitantes","https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo | https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas",2026-04-24,"Aviso à gestora antes de faltar saldo",média,média
AUT-045,Carteira Clint,"Recarga automática","Manter saldo sem intervenção","Confirmada por documentação oficial","Cartão padrão; limite diário; retentativa 24h","https://ajuda.clint.digital/pt-BR/articles/12860999-como-habilitar-a-recarga-automatica-na-sua-carteira-clint",2026-04-24,"Recarga automática de créditos de mensagens",média,alta
AUT-046,Carteira Clint,"Tabelas de cobrança (IA, Voz, WhatsApp, SMS)","Precificar ações pagas","Confirmada por documentação oficial","Marketing R$ 0,54; Utilidade R$ 0,05; Serviço R$ 0,05 desde 01/10/2026","https://ajuda.clint.digital/pt-BR/articles/12069761-como-funciona-a-cobranca-de-interacoes-de-ia | https://ajuda.clint.digital/pt-BR/articles/12745121-como-funciona-a-cobranca-do-disparo-de-mensagens-de-voz-em-automacoes | https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas",2026-09-30,"Usar Utilidade para lembretes de horário",média,alta
AUT-047,Atividades,"Módulo Visão de Atividades","Centralizar tarefas de todos os negócios","Confirmada por documentação oficial","Respeita permissões de origem","https://ajuda.clint.digital/pt-BR/articles/11642894-como-funciona-o-modulo-de-atividades-da-clint",2026-07-01,"Painel diário da recepção",média,alta
AUT-048,Conta/Atividades,"Permissões de atividades","Controlar acesso e edição","Confirmada por documentação oficial","Só administrador libera","https://ajuda.clint.digital/pt-BR/articles/11705177-como-ativar-a-permissao-de-acesso-ao-modulo-de-atividades",2025-07-04,"Só a gestora corrige datas retroativas",baixa,alta
AUT-049,Atividades,"Ações em massa (Concluir, Data, Tags, Ignorar)","Operar várias atividades","Confirmada por documentação oficial","Não documentado limite","https://ajuda.clint.digital/pt-BR/articles/11943082-como-realizar-acoes-em-massa-no-modulo-de-atividades",2025-10-02,"Remarcar confirmações de um dia fechado",baixa,alta
AUT-050,Atividades,"Prazo relativo e edição de data e hora","Prazos automáticos por etapa","Confirmada por documentação oficial","Recalcula ao voltar de etapa","https://ajuda.clint.digital/pt-BR/articles/11704970-como-alterar-data-e-hora-das-atividades",2025-07-04,"Cobrar assinatura do contrato em 2 dias",média,alta
AUT-051,Cadência de atividades,"Editar data de atividade específica no negócio","Ajustar exceção sem mudar modelo","Confirmada por documentação oficial","Permissão Configuração de Atividades","https://ajuda.clint.digital/pt-BR/articles/12500901-como-alterar-a-data-de-uma-atividade-especifica-dentro-de-um-negocio",2025-11-18,"Adiar a prova de uma noiva",baixa,alta
AUT-052,Cadência de atividades,"Editar data de execução de concluídas ou ignoradas","Corrigir histórico","Confirmada por documentação oficial","Permissão Editar data da conclusão de atividades","https://ajuda.clint.digital/pt-BR/articles/12548833-como-editar-a-data-de-execucao-de-atividades-ja-concluidas-ou-ignoradas",2025-10-14,"Registrar data real de atendimento social",baixa,alta
AUT-053,Cadência de atividades,"Tipos de atividade e modelos de cadência","Padronizar cadência por etapa","Confirmada por documentação oficial","Envio de WhatsApp depende de clique","https://ajuda.clint.digital/pt-BR/articles/8986165-como-definir-os-tipos-de-atividades-em-um-modelo",2025-03-10,"Modelo Noiva com etapas e atividades",média,alta
AUT-054,Cadência de atividades,"Criar e editar atividades no negócio","Atividades personalizadas","Confirmada por documentação oficial","Permissão para não administradores","https://ajuda.clint.digital/pt-BR/articles/4891379-como-criar-editar-atividades-dentro-de-um-negocio",2026-09-16,"Atividade avulsa para uma noiva",baixa,alta
AUT-055,Cadência de atividades,"Variáveis nas atividades","Personalizar scripts","Confirmada por documentação oficial","Só campos marcados","https://ajuda.clint.digital/pt-BR/articles/5120130-como-criar-alterar-e-utilizar-variaveis-nas-atividades",2025-05-09,"Variáveis nome da noiva e data do casamento",baixa,alta
AUT-056,Cadência de atividades,"Agendar reunião com Meet ou Teams","Marcar reunião com link","Confirmada por documentação oficial","Contas Google ou Microsoft conectadas","https://ajuda.clint.digital/pt-BR/articles/4886762-como-agendar-uma-reuniao",2026-06-09,"Mentorias online com link automático",alta,alta
AUT-057,Cadência de atividades,"Enviar e-mail pela plataforma","E-mail no CRM","Confirmada por documentação oficial","Google ou Microsoft; assunto obrigatório","https://ajuda.clint.digital/pt-BR/articles/4891414-com-enviar-um-e-mail-pela-plataforma",2026-06-09,"Enviar contrato e orientações pré-noiva",média,alta
AUT-058,Cadência de atividades,"No-show: marcar e editar data","Registrar ausências","Confirmada por documentação oficial","Permissão Editar data de no-show","https://ajuda.clint.digital/pt-BR/articles/8645099-como-marcar-no-show-na-clint | https://ajuda.clint.digital/pt-BR/articles/12597455-como-editar-a-data-de-no-show",2025-10-16,"Falta em prova ou aula leva a reagendamento",baixa,alta
AUT-059,Pipeline,"Visualização de negócios por usuário","Definir o que cada usuário vê","Confirmada por documentação oficial","Configurado pelo administrador; artigo de 2024","https://ajuda.clint.digital/pt-BR/articles/6046757-visualizacao-de-negocios",2024-09-12,"Maquiadora vê só suas noivas e sem dono",baixa,média
AUT-060,Pipeline,"Filtros na pipeline","Segmentar negócios","Confirmada por documentação oficial","Máximo antes do mínimo no filtro de atividades","https://ajuda.clint.digital/pt-BR/articles/6662705-como-filtrar-na-pipeline",2026-06-15,"Noivas com casamento em 30 dias sem prova",média,alta
AUT-061,Pipeline,"Exportação de negócios e extração de etapa","Exportar CSV do funil","Confirmada por documentação oficial","Sem filtro direto por etapa; artigos de 2024","https://ajuda.clint.digital/pt-BR/articles/7039106-como-fazer-exportacao-de-negocios | https://ajuda.clint.digital/pt-BR/articles/8885796-como-extrair-somente-uma-etapa-da-minha-pipeline",2024-09-12,"Fechamentos do mês por tipo de serviço",baixa,média
```
