# Grupo 4: Atendimento (WhatsApp, Instagram, VOIP, App mobile)

Fonte: 57 artigos da central de ajuda oficial da Clint (ajuda.clint.digital), lidos por inteiro (56 da lista do grupo + o último item da lista, 9917512, que estava sem quebra de linha final). Prefixo dos ids: ATD.

Legenda de evidência usada em todo o documento:
- [C] Confirmada por documentação oficial (o artigo diz explicitamente).
- [I] Inferência técnica (dedução minha; não é fato sobre a Clint).
- [NV] Não verificada (afirmação de marketing ou dado que o artigo apenas sugere).

Observação de datas: 20 artigos têm "Atualizado em 2026-09-16T13:2x" com minutos sequenciais, o que indica uma republicação em lote (por exemplo troca de layout ou de links) e não necessariamente revisão de conteúdo [I]. Os vídeos e capturas desses artigos podem ser bem mais antigos (há capturas de 2023 nos nomes de arquivo das imagens) [C para os nomes de arquivo, I para a conclusão].

---

## A. Inventário de funcionalidades

### ATD-001 Caixa de entrada unificada e gerenciador de conversas
1. Nome: Caixa de entrada (gerenciador de conversas) do Módulo de Atendimento.
2. Módulo: Atendimento.
3. Objetivo: centralizar conversas de WhatsApp e Instagram de toda a equipe numa só lista, com status e histórico. [C]
4. Problema que resolve: troca constante de aplicativo, conversas sem dono, perda de histórico quando o vendedor sai. [C/I]
5. Funcionamento: lista de conversas com abas/status "Atribuídos a mim" (padrão ao abrir), "Não atribuídos", "Em espera", "Em aberto" (com ou sem atendente), "Fechadas" e "Todos". "Todos" mostra todas as conversas do dispositivo só para administrador; para os demais, só as atribuídas a ele ou sem atribuição. Ordenação por "aguardando interação há mais tempo", criação mais/menos recente e última interação. Pesquisa por contato ou conteúdo de mensagem (qualquer trecho). [C]
6. Fluxo: Atendimento (barra superior; em artigo de 2026-12 aparece como "Conversas" no menu lateral) > lista à esquerda > clicar no contato > chat; campo de pesquisa ao lado da lupa no topo da lista. [C]
7. Dados: conversa, contato, dispositivo/canal, atendente, setor, status, tags. [C]
8. Regras: visibilidade por permissão (admin vê tudo do dispositivo). Ações ficam registradas no histórico, visíveis só para usuários. [C]
9. Dependências: canal conectado (ATD-003/ATD-012); permissões de usuário. [C]
10. Integrações: WhatsApp (QR), WhatsApp Oficial, Instagram. [C]
11. Exceções: o artigo traz um "(?)" solto após "opção padrão selecionada", sinal de texto não revisado. [C]
12. Limitações: não documentado (sem limite de conversas citado).
13. Evidências: texto e capturas; link para artigo de filtros.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8156771-como-gerenciar-sua-caixa-de-entrada-do-whatsapp (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/8341921-conheca-o-modulo-de-atendimento-do-seu-crm-favorito (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/12062792-a-clint-e-um-crm-com-ia-que-atende-instagram-direct-e-whatsapp-no-mesmo-lugar (2026-12-07).
15. Studio Gestão: uma caixa única para noivas, madrinhas, social, alunas de curso e mentorados; aba "Atribuídos a mim" para cada profissional ver só suas noivas; ordenação "aguardando há mais tempo" para não deixar orçamento de noiva sem resposta.
16. Complexidade: alta; exige modelo de conversa multicanal, estados, permissões e busca full text.
17. Confiança: alta.

### ATD-002 Filtros da caixa de entrada
1. Nome: Filtros do Módulo de Atendimento.
2. Módulo: Atendimento.
3. Objetivo: segmentar conversas por atributos da conversa, do negócio, do contato e do canal. [C]
4. Problema: achar conversas prioritárias (não respondidas, de um dono, de uma origem). [C]
5. Funcionamento: quatro grupos de filtro: Conversas, Negócios, Contatos, Canais. Conversas: filtros rápidos "Atribuídas a mim", "Não atribuídas", "Sem resposta", "Lidas", "Não lidas"; data de criação do atendimento; status (aberto, fechada, em espera); atendente (usuário); setor. Negócios: data de criação do negócio (ou mudança de status no dia), com/sem negócio, status do negócio (aberto, ganho, perdido), dono do negócio, negócios nas origens. Contatos: tags. Canais: canal e dispositivo. Filtros combináveis. [C]
6. Fluxo: na lista de conversas, abrir filtros > escolher grupo > marcar critérios. [C]
7. Dados: status, atendente, setor, datas, negócio (status, dono, origem), tags, dispositivo. [C]
8. Regras: "Sem resposta" = conversas que você ainda não respondeu. [C] O filtro aplicado no módulo é herdado pelo Chat Pop-Up como "filtro personalizado" e não pode ser alterado lá. [C]
9. Dependências: CRM (negócios, origens, tags). [C]
10. Integrações: não documentado.
11. Exceções: não documentado.
12. Limitações: não documentado (não diz se filtros podem ser salvos).
13. Evidências: vídeo YouTube uOyvPwK5Az0, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8156784-como-utilizar-os-filtros-no-whatsapp (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/12821896-chat-pop-up-o-que-e-e-como-funciona (2025-11-14).
15. Studio Gestão: filtro por "origem" (Noivas 2027, Cursos, Mentoria), por status do negócio (ganho = noiva fechada) e por tag (ex.: "madrinha", "prova agendada"); filtro "Sem resposta" como fila de trabalho diária.
16. Complexidade: média; consultas cruzando conversa, negócio e contato.
17. Confiança: alta.

### ATD-003 Conexão de WhatsApp não oficial por QR Code (dispositivo)
1. Nome: Novo dispositivo WhatsApp (conexão via QR Code).
2. Módulo: Atendimento > Configurações > Dispositivo/Canais.
3. Objetivo: ligar um número de WhatsApp (app comum ou Business) à Clint lendo QR Code. [C]
4. Problema: atender pelo número já usado pela empresa sem migrar para a API oficial. [I]
5. Funcionamento: cria um "dispositivo" com nome interno e setor de atendimento; oferece "sincronizar as mensagens antigas" e "habilitar o dispositivo para todos os usuários do setor"; depois exibe QR Code no modal. O artigo de JID/LID classifica esta conexão como "API não-oficial (dispositivos conectados via QR Code)". [C]
6. Fluxo: Atendimento > engrenagem > Dispositivo > Configuração de canais > WhatsApp > Novo dispositivo > Nome + Setor > Confirmar > marcar opções > Confirmar > escanear QR Code. Variante (8712577): engrenagem > Canais > ícone WhatsApp > Nome + Setor > Continuar > opções > Continuar > ler QR. [C]
7. Dados: nome do dispositivo, setor, número (no aparelho). [C]
8. Regras: requer permissão de usuário específica para conectar dispositivo (mostrada só em imagem, nome não transcrito). Sincronização de antigas "no caso de ter permissão de acordo com o plano contratado". [C]
9. Dependências: celular com WhatsApp online; setor criado (ATD-019). [C/I]
10. Integrações: WhatsApp (protocolo não oficial). [C]
11. Exceções: excluir dispositivo apaga permanentemente todo o conteúdo das conversas dele (ATD-005). [C]
12. Limitações: risco de banimento e shadowban (ATD-009/010); efeitos de LID (ATD-008); número de dispositivos por plano não documentado.
13. Evidências: vídeo gs6jFD0Xzws, capturas do modal.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8156772-como-configurar-um-novo-canal-de-comunicacao (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/8712577-como-conectar-um-novo-dispositivo-sincronizando-as-mensagens-antigas (2026-07-31); https://ajuda.clint.digital/pt-BR/articles/12945864-o-que-sao-jid-e-lid-no-whatsapp-e-como-isso-impacta-sua-conta-da-clint (2025-11-28).
15. Studio Gestão: conectar o WhatsApp do estúdio e o WhatsApp pessoal de cada maquiadora como dispositivos separados ligados ao setor certo; avaliar com cuidado o risco antes de usar conexão não oficial para disparos.
16. Complexidade: alta; manter sessão de WhatsApp não oficial estável é trabalho contínuo e arriscado [I].
17. Confiança: alta.

### ATD-004 Sincronização de mensagens antigas
1. Nome: Sincronizar conversas antigas ao conectar.
2. Módulo: Atendimento > Configurações.
3. Objetivo: trazer o histórico existente no aparelho para a Clint. [C]
4. Problema: perder contexto de conversas anteriores à conexão. [C]
5. Funcionamento: opção marcada no passo de criação do dispositivo. Pode levar de 30 minutos a 1 hora, dependendo do volume de dados do número. [C]
6. Fluxo: ver ATD-003, tela "sincronizar as conversas antigas". [C]
7. Dados: histórico do aparelho. [C]
8. Regras: depende do plano contratado. [C] Na coexistência com Manychat, o histórico anterior do WhatsApp Business não é transferido para Manychat nem Clint (afirmação do artigo de coexistência), embora o próprio passo de conexão à Clint ofereça sincronizar. [C]
9. Dependências: dispositivo conectado.
10. Integrações: WhatsApp.
11. Exceções: com LID, a sincronização pode trazer dados incompletos ou faltar conversas recentes. [C]
12. Limitações: plano exigido não especificado; profundidade do histórico não documentada.
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8712577-como-conectar-um-novo-dispositivo-sincronizando-as-mensagens-antigas (2026-07-31); https://ajuda.clint.digital/pt-BR/articles/8156772-como-configurar-um-novo-canal-de-comunicacao (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/12945864-o-que-sao-jid-e-lid-no-whatsapp-e-como-isso-impacta-sua-conta-da-clint (2025-11-28).
15. Studio Gestão: ao implantar, importar as conversas de noivas já em negociação para não perder orçamentos e combinados de prova.
16. Complexidade: alta; importação assíncrona com deduplicação.
17. Confiança: média (regra de plano vaga).

### ATD-005 Editar, desconectar e excluir dispositivo
1. Nome: Gestão de dispositivos.
2. Módulo: Atendimento > Configurações > Dispositivo.
3. Objetivo: renomear, trocar equipe vinculada, desconectar ou excluir dispositivo. [C]
4. Problema: troca de número, saída de funcionário. [I]
5. Funcionamento: na lista, clicar no nome > alterar nome ou equipe > "Salvar alterações"; "Desconectar" interrompe recebimento; exclusão pela lista ou modal. [C]
6. Fluxo: engrenagem > Dispositivo > lista > ação. [C]
7. Dados: nome, equipe/setor. [C]
8. Regras: excluir apaga de forma permanente todo o conteúdo das conversas do dispositivo. [C]
9. Dependências: permissão de dispositivo. [I]
10. Integrações: WhatsApp, Instagram.
11. Exceções: para guardar histórico, usar arquivar (ATD-006). [C/I]
12. Limitações: não documentado.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8156772-como-configurar-um-novo-canal-de-comunicacao (2026-09-16).
15. Studio Gestão: exigir confirmação forte e preferir arquivamento quando uma profissional sai da equipe.
16. Complexidade: baixa.
17. Confiança: alta.

### ATD-006 Arquivar e desarquivar dispositivo mantendo histórico
1. Nome: Arquivar dispositivo.
2. Módulo: Atendimento > Configurações > Canais > WhatsApp.
3. Objetivo: manter as conversas salvas com o dispositivo desconectado. [C]
4. Problema: número desativado sem perder histórico. [C]
5. Funcionamento: opção "arquivar" na lista; confirmação digitando a palavra "arquivar" e "Sim". Arquivados aparecem em "Mostrar arquivados"; "Desarquivar dispositivo" exige digitar "desarquivar" e "Sim". Dispositivo arquivado não recebe mensagens. [C]
6. Fluxo: configurações de WhatsApp (app.clint.digital/chat/settings/channels/whatsapp) > arquivar > digitar "arquivar" > Sim. Depois, se outro dispositivo substitui: Atendimento > Configurações > Canais > Whatsapp > Usuários e Permissões > coluna "Dispositivo Principal" > adicionar o novo. [C]
7. Dados: dispositivo, dispositivo principal por usuário. [C]
8. Regras: arquivar exige permissão de adicionar dispositivo; desarquivar exige ser administrador da conta. [C]
9. Dependências: permissões (ATD-016 equivalente para WhatsApp). [C]
10. Integrações: WhatsApp.
11. Exceções: sem atualizar o "Dispositivo Principal", o usuário não envia mensagens pelas atividades. [C]
12. Limitações: não documentado.
13. Evidências: texto, capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8688226-como-arquivar-um-dispositivo-e-manter-o-historico-na-clint (2025-09-29).
15. Studio Gestão: quando uma maquiadora deixa o estúdio, arquivar o número dela e manter as conversas com as noivas atendidas.
16. Complexidade: baixa a média.
17. Confiança: alta.

### ATD-007 Coexistência WhatsApp Business + Manychat + Clint
1. Nome: Conexão com Coexistência.
2. Módulo: Atendimento (integração externa).
3. Objetivo: usar o mesmo número do app WhatsApp Business no Manychat (automação) e na Clint (atendimento). [C]
4. Problema: manter automações do Manychat e ver as respostas dentro do CRM. [C]
5. Funcionamento: conecta no Manychat pelo modo coexistência (Meta) e na Clint por QR Code como dispositivo WhatsApp; mensagens disparadas por gatilho no Manychat (exemplo: palavra "interesse") aparecem no chat da Clint. [C]
6. Fluxo Manychat: Configurações > WhatsApp > Conectar > "Conecte seu WhatsApp Business com o modo de coexistência" > Continuar > "Entre Na Página de Login do Meta" > login Facebook > conta comercial > dados da empresa > "Conecte seu app WhatsApp Business existente" > número > código de verificação recebido no chat "Facebook Business" > revisar acesso > QR Code no app > "Ler QR code". Fluxo Clint: Atendimento > Configurações > Dispositivo > WhatsApp > nome + setor > Confirmar > sincronizar/habilitar > ler QR. [C]
7. Dados: número, conta comercial Facebook, dados da empresa. [C]
8. Regras: integração do app Business com Manychat em beta; só contas com atividade anterior no WhatsApp Business; versão do app 2.24.5 ou mais recente; importação de histórico no Manychat de 1, 90 ou 180 dias; erro "Número de telefone não tem permissão para conectar" se não cumprir requisito. [C]
9. Dependências: Meta Business, Manychat. [C]
10. Integrações: Manychat, Meta. [C]
11. Exceções: histórico anterior não vai para Manychat nem Clint. [C]
12. Limitações: beta, conjunto limitado de funções. [C]
13. Evidências: passo a passo com capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11327121-conexao-com-coexistencia-saiba-como-conectar-o-mesmo-dispositivo-do-whatsapp-business-na-manychat-e-na-clint (2025-05-09).
15. Studio Gestão: referência de que automação externa e CRM podem compartilhar número; útil se o estúdio já usa robô de captação para cursos.
16. Complexidade: alta (dependente de Meta e terceiros).
17. Confiança: média (beta, artigo de 2025-05).

### ATD-008 Tratamento de JID e LID (WhatsApp não oficial)
1. Nome: Suporte a LID.
2. Módulo: Atendimento (infraestrutura WhatsApp não oficial).
3. Objetivo: manter contatos identificados quando o WhatsApp passa a entregar um identificador privado (LID) em vez do número (JID). [C]
4. Problema: conversas que chegam só com LID, sem telefone, gerando falhas de sincronização e duplicidade. [C]
5. Funcionamento: JID era baseado no telefone (ex.: 5511999999999@s.whatsapp.net); LID é código interno aleatório (ex.: abc123def456@lid). A Clint atualizou internamente o LID de todos os contatos do Módulo de Atendimento ("100% concluída"). Em desenvolvimento: suporte a contatos que chegam só com LID. [C]
6. Fluxo: nenhum para o usuário.
7. Dados: telefone, JID, LID por contato. [C]
8. Regras: afeta só API não oficial (QR Code); API oficial não é afetada. [C]
9. Dependências: dispositivo QR. [C]
10. Integrações: WhatsApp.
11. Exceções: novas conversas podem não aparecer no módulo; sincronização pode faltar conversas recentes; risco de duplicidade e perda de histórico. [C]
12. Limitações: previsão de suporte completo "Início de 2026" (artigo de 2025-11-28; situação atual não verificada). [C/NV]
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12945864-o-que-sao-jid-e-lid-no-whatsapp-e-como-isso-impacta-sua-conta-da-clint (2025-11-28).
15. Studio Gestão: no modelo de dados, guardar telefone e identificadores do canal separados e permitir que um contato tenha vários identificadores; nunca usar o telefone como única chave.
16. Complexidade: alta.
17. Confiança: alta para o problema; baixa para o estado atual.

### ATD-009 Detecção de shadowban ("WhatsApp optou por não entregar")
1. Nome: Aviso de não entrega / shadowban.
2. Módulo: Atendimento.
3. Objetivo: sinalizar mensagens que o WhatsApp não entregou e orientar o usuário. [C]
4. Problema: queda silenciosa de entrega em contas de API não oficial. [C]
5. Funcionamento: a Clint mostra, na mensagem, o aviso "WhatsApp optou por não entregar". O artigo lista sinais (queda de entrega, aumento de não lidas, menos respostas, spam, avisos de "comportamento suspeito") e um teste com 3 a 5 pessoas próximas. [C]
6. Fluxo: não há tela; recomendações: parar disparos, descanso de 48h a 72h sem envios massivos, personalizar, segmentar, pausas naturais, migrar para API oficial. [C]
7. Dados: status de entrega por mensagem. [I]
8. Regras: não testar com contatos que não têm seu número salvo. [C]
9. Dependências: canal QR. [C]
10. Integrações: WhatsApp.
11. Exceções: não documentado.
12. Limitações: a Clint não oferece ferramenta de diagnóstico além do aviso [I].
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/14820334-shadowban-no-whatsapp-o-que-e-e-como-evitar (2026-04-29).
15. Studio Gestão: exibir status de entrega por mensagem e alertar quando lembretes de prova/data do casamento não forem entregues, sugerindo contato por ligação.
16. Complexidade: média (depende do que o canal informa).
17. Confiança: alta.

### ATD-010 Orientação sobre banimento de número
1. Nome: Recuperação e prevenção de banimento.
2. Módulo: Atendimento (conteúdo de suporte).
3. Objetivo: explicar motivos de banimento e boas práticas. [C]
4. Problema: perda do número de atendimento. [C]
5. Funcionamento: lista causas (apps modificados, envio em massa sem opt-in, violações, qualidade baixa); revisão via "Qualidade da conta" (Account Quality) e "Solicitar revisão" (Request Review) no Meta Business Manager; em caso irrecuperável, novo número e contato com suporte da Clint para reconfigurar e arquivar histórico. [C]
6. Fluxo: boas práticas: maturação do chip, interagir pelo celular antes, aguardar pelo menos 24 horas após registrar o número antes de ler o QR Code, chip físico em aparelho 4G, opt-in, não repetir foto de perfil (fazer print e subir como arquivo novo), pedir que o contato salve o número. [C]
7. Dados: não se aplica.
8. Regras: Meta proibirá bots de uso geral na API a partir de 2026 (afirmação do artigo). [C]
9. Dependências: não se aplica.
10. Integrações: Meta Business Manager.
11. Exceções: Meta pode negar revisão. [C]
12. Limitações: sem garantia de recuperação. [C]
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8160709-o-que-fazer-caso-seu-numero-de-whatsapp-seja-banido-e-como-evitar-novos-bloqueios (2025-11-18).
15. Studio Gestão: checklist de implantação de número e política interna de disparos (lembretes só para clientes com opt-in, sem listas compradas).
16. Complexidade: baixa (conteúdo e regras de uso).
17. Confiança: alta.

### ATD-011 Aviso "Aguardando essa mensagem. Isso pode demorar um pouco."
1. Nome: Mensagem pendente de criptografia.
2. Módulo: Atendimento.
3. Objetivo: explicar mensagem recebida ainda não decifrável. [C]
4. Problema: cliente envia algo que aparece como pendente. [C]
5. Funcionamento: aparece quando o conteúdo ainda não foi criptografado/entregue; causas: reinstalação recente do app ou versão antiga do WhatsApp; WhatsApp do celular precisa estar online. [C]
6. Fluxo: pedir que o destinatário abra o WhatsApp e atualize. [C]
7. Dados: não se aplica.
8. Regras: não documentado.
9. Dependências: celular online. [C]
10. Integrações: WhatsApp.
11. Exceções: mensagem incompatível com versão exige atualizar. [C]
12. Limitações: a Clint não resolve sozinha. [I]
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8612839-o-que-significa-a-frase-aguardando-essa-mensagem-isso-pode-demorar-um-pouco (2026-01-28).
15. Studio Gestão: mapear estados de mensagem do canal e mostrar texto explicativo ao atendente.
16. Complexidade: baixa.
17. Confiança: alta.

### ATD-012 Instagram Direct como canal de atendimento
1. Nome: Canal Instagram.
2. Módulo: Atendimento.
3. Objetivo: atender Directs, respostas a stories, comentários e menções na mesma caixa do WhatsApp. [C]
4. Problema: DM do Instagram fora do CRM. [C]
5. Funcionamento: quatro tipos de interação viram conversa: Directs, respostas a stories, comentários em publicações (post, anúncio, reels) e menções (story, legenda, comentário). Agentes de IA respondem primeiro e passam ao atendente com histórico. Automações com gatilhos de direct, story, menção e comentário, com resposta pública automática opcional. Gatilho "Contato sem responder" vale para Instagram e WhatsApp Oficial. [C]
6. Fluxo de conexão: perfil comercial vinculado a página do Facebook com acesso a mensagens liberado > Conversas (menu lateral) > engrenagem > Dispositivos > ícone Instagram > "Conectar com Facebook" > liberar permissões > salvar. [C]
7. Dados: conta comercial, página do Facebook. [C]
8. Regras: Instagram incluso e ilimitado em Basic, Pro e Max; usuários mínimos 1/3/5; WhatsApp Oficial adicional por número (Basic), 3 inclusos (Pro), ilimitado (Max); agentes de IA 1/2/4; sessões de IA cobradas por consumo com teto diário e mensal configurável; teste grátis de 7 dias sem cartão. [C]
9. Dependências: Facebook/Meta. [C]
10. Integrações: Meta (API oficial). [C]
11. Exceções: ver janela de 7 dias (ATD-014) e destinatário principal (ATD-015).
12. Limitações: valores dos planos não publicados ("fale com um consultor"). [C]
13. Evidências: texto, tabela, links. Cita dado interno "42% das conversas respondidas por atendentes começam fora do horário" e estudo MIT/InsideSales 2007 (21 vezes maior chance em até 5 minutos). [C para a citação, NV para os números]
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12062792-a-clint-e-um-crm-com-ia-que-atende-instagram-direct-e-whatsapp-no-mesmo-lugar (2026-12-07).
15. Studio Gestão: Instagram é o principal canal de entrada de noivas e alunas; respostas a stories e comentários em posts de trabalhos de noiva devem virar conversa e lead.
16. Complexidade: alta (Graph API, webhooks, revisão de app Meta).
17. Confiança: alta (artigo recente, tom de marketing).

### ATD-013 Comentários e menções do Instagram no chat
1. Nome: Receber comentários e menções.
2. Módulo: Atendimento > Configurações > Dispositivo > Instagram.
3. Objetivo: centralizar comentários e menções como conversas. [C]
4. Problema: comentários sem resposta e oportunidades perdidas. [C]
5. Funcionamento: chaves "Receber comentários no chat" e "Receber menções no chat" por conta; no chat, o item mostra o tipo (comentário/menção), uma janela com o comentário e ícone para abrir a publicação no Instagram. [C]
6. Fluxo: Atendimento > engrenagem > "Dispositivo" > Instagram > clicar na conta > ativar as chaves > "Salvar alterações" (barra inferior). 7 passos. [C]
7. Dados: comentário, publicação, autor. [C]
8. Regras: resposta privada a comentário segue ATD-014. [C]
9. Dependências: conta Instagram conectada. [C]
10. Integrações: Meta.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/10371831-como-ativar-o-recebimento-de-comentarios-e-mencoes-do-instagram-na-clint (2025-01-10); https://ajuda.clint.digital/pt-BR/articles/12062792-a-clint-e-um-crm-com-ia-que-atende-instagram-direct-e-whatsapp-no-mesmo-lugar (2026-12-07).
15. Studio Gestão: comentário "quero saber o valor" em post de maquiagem de noiva abre conversa e permite resposta privada com tabela de pacotes.
16. Complexidade: média.
17. Confiança: alta.

### ATD-014 Janela de 7 dias, Tag Human Agent e Respostas Privadas (Instagram)
1. Nome: Regras de mensagens do Instagram.
2. Módulo: Atendimento > Instagram.
3. Objetivo: aplicar regras da Meta mostrando prazo restante. [C]
4. Problema: tentativa de envio fora da janela, bloqueio pela Meta. [C]
5. Funcionamento: regra padrão Meta 24 horas; a Tag Human Agent, aplicada automaticamente a mensagens manuais, estende para 7 dias contados da última interação do contato. Temporizador no chat mostra tempo restante ao passar o cursor. Fechada a janela, não é possível enviar; o contato precisa mandar nova mensagem. Atividades do tipo Instagram seguem a mesma regra; com janela fechada aparece tarja "Aguardando resposta do contato". Respostas Privadas: uma única mensagem privada (um único bloco) a quem comentou, em até 7 dias após o comentário (post, anúncio ou reels), com aviso "clint.digital enviou uma mensagem para você sobre um comentário que você fez na postagem deles. Veja o Post". [C]
6. Fluxo: responder no chat ou pela atividade (abre janela para escolher mensagens, enviadas em um único bloco). [C]
7. Dados: data da última mensagem do contato, data do comentário. [C]
8. Regras: temporizador do comentário só ativa se não houver conversa de DM aberta com o contato; após resposta, temporizador some e conversa fica aberta; sem resposta em 7 dias, conversa encerrada; atividade com vários blocos selecionados é enviada como bloco único; não se envia outra até o usuário responder. [C]
9. Dependências: ATD-013. [C]
10. Integrações: Meta.
11. Exceções: ver regras acima.
12. Limitações: janela de 7 dias só para mensagens humanas [C]; automações ficam na janela padrão [I].
13. Evidências: texto e capturas do temporizador.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/9917512-regras-de-mensagens-do-instagram (2026-01-28).
15. Studio Gestão: mostrar contador de janela na conversa da noiva que veio pelo Instagram e sugerir migrar para WhatsApp antes de fechar.
16. Complexidade: média.
17. Confiança: alta.

### ATD-015 Clint como destinatário principal das mensagens do Instagram
1. Nome: Destinatário principal (Facebook).
2. Módulo: Atendimento > Instagram (configuração externa).
3. Objetivo: garantir que a Clint controle a conversa quando há outro app (ex.: Manychat). [C]
4. Problema: só um app controla a conversa por vez. [C]
5. Funcionamento: no Facebook, Configurações da Página > "Configurações avançadas de mensagens" > alterar destinatário principal do Instagram para a Clint. Alternativa: encerrar a conversa no Manychat. Também é preciso configurar no app do Instagram (não funciona pelo Instagram web nem app de computador). [C]
6. Fluxo: 4 passos no Facebook + configuração no app. [C]
7. Dados: não se aplica.
8. Regras: um destinatário principal por vez. [C]
9. Dependências: página do Facebook, conta comercial. [C]
10. Integrações: Manychat, Meta.
11. Exceções: quando não for possível, encerrar a conversa no Manychat. [C]
12. Limitações: configuração no Instagram só pelo celular. [C]
13. Evidências: capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/9507461-como-tornar-a-clint-destinatario-principal-no-facebook-para-o-envio-de-mensagens-no-instagram (2024-06-21).
15. Studio Gestão: incluir no guia de implantação do Instagram do estúdio.
16. Complexidade: baixa (documentação), sem código.
17. Confiança: média (artigo de 2024; telas da Meta mudam).

### ATD-016 Permissões de usuário por conta de Instagram
1. Nome: Usuários e permissões (Instagram).
2. Módulo: Atendimento > Configurações > Canais > Instagram.
3. Objetivo: limitar a quais contas de Instagram cada usuário tem acesso. [C]
4. Problema: equipe vendo contas que não usa. [C]
5. Funcionamento: em app.clint.digital/chat/settings/channels/instagram > "Usuários e permissões", vincular cada usuário a contas. Sem permissão, sem acesso. [C]
6. Fluxo: 3 passos. [C]
7. Dados: usuário x conta. [C]
8. Regras: acesso por conta. [C]
9. Dependências: contas conectadas.
10. Integrações: Instagram.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8711973-como-alterar-as-permissoes-de-usuario-no-instagram-no-atendimento-da-clint (2024-09-11).
15. Studio Gestão: perfil do estúdio visível para recepção; perfil da escola de cursos visível só para a equipe de cursos.
16. Complexidade: baixa.
17. Confiança: alta.

### ATD-017 Mescla de contatos do Instagram
1. Nome: Mescla de Instagram.
2. Módulo: Contatos (afeta Atendimento).
3. Objetivo: unificar contatos com o mesmo @. [C]
4. Problema: duplicidade de cadastro. [C]
5. Funcionamento: módulo de contatos exibe "X contatos duplicados" ao lado de "Novo Contato +"; janela de mesclagem lista contatos com mesmo @; escolher dados a manter e o @; botão "Mesclar contatos com o Instagram <@>". [C]
6. Fluxo: Contatos > "X contatos duplicados" > selecionar dados > Mesclar. 4 passos. [C]
7. Dados: @ do Instagram, telefone. [C]
8. Regras: se os dois contatos têm chats abertos (WhatsApp ou Instagram), o sistema não permite a mescla; é preciso mudar telefone ou @ de um. Se só um tem chat aberto, é obrigatório manter o telefone/@ do chat aberto. [C]
9. Dependências: Módulo de contatos.
10. Integrações: Instagram.
11. Exceções: as duas regras acima.
12. Limitações: idem.
13. Evidências: vídeo mQ-p-blxAgk.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/9827111-como-fazer-a-mescla-de-instagram (2024-09-11); https://ajuda.clint.digital/pt-BR/articles/12062792-a-clint-e-um-crm-com-ia-que-atende-instagram-direct-e-whatsapp-no-mesmo-lugar (2026-12-07).
15. Studio Gestão: a noiva chega pelo Instagram e depois passa o WhatsApp; unificar num cadastro com todo o histórico.
16. Complexidade: média.
17. Confiança: alta.

### ATD-018 Conversas duplicadas no WhatsApp
1. Nome: Diagnóstico de conversas duplicadas.
2. Módulo: Atendimento.
3. Objetivo: diferenciar conversa por dispositivo de contato duplicado. [C]
4. Problema: dois chats para a mesma pessoa. [C]
5. Funcionamento: um chat por dispositivo (número da empresa) que conversa com o contato; no mesmo dispositivo, dois chats indicam dois contatos com números diferentes. Solução: colocar o mesmo número nos dois e mesclar. [C]
6. Fluxo: identificar dispositivo no chat > mesclar contato. [C]
7. Dados: dispositivo, telefone. [C]
8. Regras: conversa é única por par contato x dispositivo [C/I].
9. Dependências: mescla de contatos.
10. Integrações: WhatsApp.
11. Exceções: conflita com a regra de não mesclar contatos com chats abertos (ATD-017). [C]
12. Limitações: não documentado.
13. Evidências: exemplos com nomes e números reais de clientes/funcionários nas capturas e no texto. [C]
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/9402483-conversas-duplicadas-no-whatsapp (2024-06-10).
15. Studio Gestão: chave de conversa = contato + canal + número da empresa; mãe da noiva com dois números exige mescla.
16. Complexidade: média.
17. Confiança: alta.

### ATD-019 Setores de atendimento
1. Nome: Setores.
2. Módulo: Atendimento > Configurações.
3. Objetivo: separar funções (Comercial, Sucesso do Cliente, Financeiro). [C]
4. Problema: chamados misturados entre áreas. [C]
5. Funcionamento: aba "Setores" com "Novo setor", edição (lápis) de nome e usuários, remoção de usuário (lixeira); setores pré-definidos podem ser excluídos. Dispositivo é vinculado a um setor na criação. [C]
6. Fluxo: Atendimento > engrenagem > "Canais" (ou direto "Setores") > WhatsApp > aba Setores > "Novo setor". [C]
7. Dados: nome do setor, usuários. [C]
8. Regras: não documentado (não há regra de distribuição automática dentro do setor nestes artigos).
9. Dependências: usuários.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: vídeo aPgXa5Me3Vc.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8306932-como-configurar-os-setores-de-atendimento-no-whatsapp (2026-09-16).
15. Studio Gestão: setores "Noivas", "Social", "Cursos e Mentorias", "Financeiro/Pós-venda".
16. Complexidade: baixa.
17. Confiança: alta.

### ATD-020 Troca de atendente (transferência entre pessoas)
1. Nome: Alterar atendente da conversa.
2. Módulo: Atendimento.
3. Objetivo: passar a conversa para outra pessoa ou área. [C]
4. Problema: repasse informal sem registro. [C]
5. Funcionamento: na barra superior do chat, clicar no atendente atual e escolher o novo; a troca fica no histórico. [C]
6. Fluxo: abrir chat > clicar no nome do atendente > escolher. 2 passos. [C]
7. Dados: atendente. [C]
8. Regras: exige permissão de troca de atendente, habilitada nas configurações de permissão do módulo (app.clint.digital/chat/settings/channels/whatsapp). [C]
9. Dependências: permissões.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: não há nota opcional na troca de atendente (só na troca de setor) [C pela ausência; I].
13. Evidências: vídeo elPgjv6Q9-w; capturas do histórico.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8308929-como-trocar-de-atendente-no-whatsapp (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/8770221-como-transferir-a-conversa-de-atendente-ou-setor-no-atendimento-de-whatsapp (2024-10-11).
15. Studio Gestão: recepção qualifica a noiva e passa para a maquiadora responsável pela data.
16. Complexidade: baixa.
17. Confiança: alta.

### ATD-021 Transferência de setor com nota e escolha de dispositivo
1. Nome: Alterar setor da conversa.
2. Módulo: Atendimento.
3. Objetivo: mover conversa entre setores mantendo contexto. [C]
4. Problema: perda de contexto no repasse entre áreas. [C]
5. Funcionamento: ícone de setor ao lado do atendente > novo setor > janela com nota interna opcional (não aparece ao cliente) > escolha "Continuar no dispositivo atual" (mantém histórico, só muda setor) ou "Iniciar em um novo dispositivo" (conversa em branco por outro número; histórico anterior acessível em "Conversas" na coluna da direita). [C]
6. Fluxo: 3 passos. [C]
7. Dados: setor, nota, dispositivo. [C]
8. Regras: nota só interna, registrada no histórico. [C]
9. Dependências: setores, múltiplos dispositivos. [C]
10. Integrações: WhatsApp.
11. Exceções: novo dispositivo = outro número, nova conversa. [C]
12. Limitações: não documentado.
13. Evidências: capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8770221-como-transferir-a-conversa-de-atendente-ou-setor-no-atendimento-de-whatsapp (2024-10-11).
15. Studio Gestão: noiva fechada passa do setor Noivas (número comercial) para Pós-venda/Financeiro, com nota "sinal pago, prova dia X".
16. Complexidade: média.
17. Confiança: alta.

### ATD-022 Ações em massa
1. Nome: Ações em massa no atendimento.
2. Módulo: Atendimento.
3. Objetivo: alterar várias conversas de uma vez. [C]
4. Problema: reorganização manual lenta. [C]
5. Funcionamento: botão "Mais" > "Selecionar" > marcar conversas > ação no centro da tela: "Alterar Status", "Atendente", "Alterar Setor", "Adicionar Tag" (este exige "Salvar"; os demais salvam automaticamente). Cada ação fica registrada na conversa, visível só para usuários. [C]
6. Fluxo: 5 a 6 passos. [C]
7. Dados: status, atendente, setor, tags. [C]
8. Regras: registro no histórico. [C]
9. Dependências: setores, tags.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: limite de seleção não documentado.
13. Evidências: vídeo Plkm1kyW7xM.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8178042-como-executar-acoes-em-massa-no-atendimento (2026-09-16).
15. Studio Gestão: após temporada de casamentos, fechar em lote conversas antigas; redistribuir conversas quando uma profissional entra de férias.
16. Complexidade: baixa a média.
17. Confiança: alta.

### ATD-023 Conversa em espera
1. Nome: Colocar conversa em espera.
2. Módulo: Atendimento.
3. Objetivo: marcar conversas que aguardam terceiros ou processo. [C]
4. Problema: esquecer conversas pendentes. [C]
5. Funcionamento: ícone de relógio na linha do nome liga e desliga o status "Em espera"; status não sai automaticamente ao responder, só clicando de novo; filtrável. Ação registrada no histórico só para usuários. [C]
6. Fluxo: 1 clique. [C]
7. Dados: status. [C]
8. Regras: remoção manual obrigatória. [C]
9. Dependências: filtros.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: sem prazo ou lembrete automático de saída da espera nestes artigos [I].
13. Evidências: capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8308850-como-colocar-uma-conversa-em-espera-no-whatsapp (2026-09-16).
15. Studio Gestão: "em espera" enquanto a noiva confirma data com a igreja/cerimonialista; idealmente com data de retorno.
16. Complexidade: baixa.
17. Confiança: alta.

### ATD-024 Fechar e reabrir conversa
1. Nome: Encerrar conversa.
2. Módulo: Atendimento.
3. Objetivo: concluir atendimentos ou encerrar perdidos, limpando a caixa. [C]
4. Problema: caixa poluída. [C]
5. Funcionamento: ícone de check fecha; filtro rápido "Fechadas"; reabrir clicando no mesmo ícone ou enviando mensagem (reabre automaticamente). Alterações ficam no histórico. [C]
6. Fluxo: 1 clique. [C]
7. Dados: status. [C]
8. Regras: envio de mensagem reabre. [C] Se o cliente responder, reabertura automática não documentada [NV].
9. Dependências: não se aplica.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: sem motivo de encerramento obrigatório citado. [I]
13. Evidências: vídeo QqNWZ65ri0Q.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8312159-como-fechar-uma-conversa-no-whatsapp (2026-09-16).
15. Studio Gestão: fechar conversa ao concluir o atendimento do dia do casamento; registrar motivo (fechou, perdeu, só dúvida) seria melhoria.
16. Complexidade: baixa.
17. Confiança: alta.

### ATD-025 Marcar conversa como não lida
1. Nome: Marcar como não lida.
2. Módulo: Atendimento.
3. Objetivo: lembrar de voltar a uma conversa já aberta. [C]
4. Problema: conversa lida e esquecida. [C]
5. Funcionamento: setinha ao lado do contato na lista (ou hover na conversa) > "Marcar como não lida"; bolinha azul indica; filtro "Não lidas". Também no Chat Pop-Up (três pontos ou seta ao lado do nome). [C]
6. Fluxo: 2 cliques. [C]
7. Dados: flag de leitura por usuário ou por conversa (não documentado). 
8. Regras: não documentado.
9. Dependências: filtros.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8688069-como-marcar-uma-conversa-como-nao-lida (2023-12-08); https://ajuda.clint.digital/pt-BR/articles/8312304-conheca-os-icones-rapidos-para-enviar-mensagens (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/12821896-chat-pop-up-o-que-e-e-como-funciona (2025-11-14).
15. Studio Gestão: maquiadora marca como não lida a mensagem da noiva com referência de maquiagem para responder depois do atendimento.
16. Complexidade: baixa.
17. Confiança: alta.

### ATD-026 Abrir nova conversa
1. Nome: Nova conversa.
2. Módulo: Atendimento.
3. Objetivo: iniciar conversa com contato do CRM ou novo. [C]
4. Problema: começar contato ativo sem usar o celular. [C]
5. Funcionamento: ícone de ações rápidas > "Nova conversa" > selecionar contato e dispositivo; se o contato não existe, criar contato rápido. [C]
6. Fluxo: 3 passos. [C]
7. Dados: contato, dispositivo. [C]
8. Regras: WhatsApp Oficial exige template fora da janela de 24h (citado no artigo do app). [C]
9. Dependências: dispositivo.
10. Integrações: WhatsApp, Instagram (Instagram exige contato ter escrito antes, ATD-014). [C/I]
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: capturas de 2023.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8307821-como-abrir-uma-nova-conversa-no-whatsapp (2026-09-16).
15. Studio Gestão: iniciar conversa com madrinha indicada pela noiva, escolhendo o número do estúdio.
16. Complexidade: baixa.
17. Confiança: alta.

### ATD-027 Alterar dispositivo de envio (e Dispositivo Principal)
1. Nome: Alterar dispositivo.
2. Módulo: Atendimento / Atividades (cadência).
3. Objetivo: escolher por qual número a mensagem sai. [C]
4. Problema: usuário com mais de um número. [C]
5. Funcionamento: em atividade de WhatsApp da cadência, seta ao lado de "Enviar WhatsApp" > "Alterar dispositivo" > escolher > "Salvar"; a partir daí todas as mensagens vão pelo dispositivo escolhido. Ou por nova conversa escolhendo o dispositivo. Cada usuário tem um "Dispositivo Principal" em Usuários e Permissões. [C]
6. Fluxo: 3 passos. [C]
7. Dados: dispositivo por usuário. [C]
8. Regras: escolha persiste ("a partir de agora todas suas mensagens"). [C]
9. Dependências: ATD-006, cadências.
10. Integrações: WhatsApp.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: vídeo b1zrIrW7Pdo.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8312240-como-alterar-o-dispositivo-para-enviar-mensagem (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/8688226-como-arquivar-um-dispositivo-e-manter-o-historico-na-clint (2025-09-29).
15. Studio Gestão: lembretes automáticos saem pelo número do estúdio; conversa técnica sai pelo número da maquiadora.
16. Complexidade: baixa.
17. Confiança: alta.

### ATD-028 Compositor de mensagens e ações sobre mensagens
1. Nome: Ícones rápidos do chat.
2. Módulo: Atendimento.
3. Objetivo: enviar mídia e agir sobre mensagens como no WhatsApp. [C]
4. Problema: paridade com o app do WhatsApp. [I]
5. Funcionamento: emoji (emojis e GIFs), clipe (documentos), câmera (imagens/vídeos), microfone (grava, ouve, apaga, regrava antes de enviar; enviar clicando, não com Enter), quadrado com coração (respostas rápidas), ícone de assinatura (liga/desliga). Reagir com emoji ao passar o mouse; responder ou apagar pela seta da mensagem, com "Apagar para todos" ou "Apagar para mim". Figurinhas: só recebe e visualiza, não envia. [C]
6. Fluxo: 1 a 2 cliques por ação. [C]
7. Dados: mídia, reação. [C]
8. Regras: navegador precisa permitir microfone. [C]
9. Dependências: canal.
10. Integrações: WhatsApp, Instagram.
11. Exceções: API oficial não permite editar nem excluir (ATD-030). [C]
12. Limitações: sem envio de figurinha. [C]
13. Evidências: vídeo vj__zacRyno.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8312304-conheca-os-icones-rapidos-para-enviar-mensagens (2026-09-16).
15. Studio Gestão: enviar áudio explicando pacote de noiva, fotos de portfólio e PDF de contrato direto da conversa.
16. Complexidade: média.
17. Confiança: alta.

### ATD-029 Envio de arquivos: formatos e tamanhos
1. Nome: Envio de arquivos.
2. Módulo: Atendimento.
3. Objetivo: compartilhar arquivos do computador. [C]
4. Problema: enviar contrato, portfólio. [I]
5. Funcionamento: clipe > selecionar arquivo; ou arrastar e soltar; ou colar. Formatos: imagens png, jpeg, webp, svg, gif; vídeo mp4, mov, quicktime; áudio mp3, ogg, wav, m4a, x-m4a, mpeg; documentos csv, pdf, txt, docx, doc, xlsx, xls. [C]
6. Fluxo: 3 passos. [C]
7. Dados: arquivo. [C]
8. Regras: limites: Áudio 16MB (somente formato OGG), Documento 1000MB, Imagens 5MB, Sticker 100KB, Vídeo 16MB. Áudio de resposta rápida: máximo 16MB. [C]
9. Dependências: canal.
10. Integrações: WhatsApp.
11. Exceções: contradição áudio "somente OGG" x lista com mp3/wav/m4a (ver C).
12. Limitações: as acima.
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8499791-como-enviar-arquivos-no-novo-modulo-de-atendimento (2024-04-15); https://ajuda.clint.digital/pt-BR/articles/8307097-como-adicionar-respostas-rapidas-no-atendimento (2026-09-16).
15. Studio Gestão: validar tamanho antes do upload; comprimir vídeos de antes e depois para caber em 16MB.
16. Complexidade: baixa a média.
17. Confiança: média (artigo de 2024 com contradição).

### ATD-030 Editar mensagem enviada
1. Nome: Editar mensagem.
2. Módulo: Atendimento.
3. Objetivo: corrigir mensagem já enviada. [C]
4. Problema: erro de digitação/valor. [C]
5. Funcionamento: passar o mouse > editar > alterar > "Enviar"; mensagem mostra "editada" ao destinatário, sem histórico de edições. [C]
6. Fluxo: 3 passos. [C]
7. Dados: mensagem. [C]
8. Regras: prazo de 15 minutos após o envio (regra da Meta). Não é possível editar nem excluir mensagens enviadas pela API Oficial do WhatsApp. [C]
9. Dependências: canal QR. [I]
10. Integrações: WhatsApp.
11. Exceções: API oficial. [C]
12. Limitações: 15 minutos. [C]
13. Evidências: capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/10592992-como-editar-uma-mensagem-no-modulo-de-atendimento (2025-11-21).
15. Studio Gestão: corrigir valor de pacote enviado errado; bloquear botão após 15 min.
16. Complexidade: baixa (se o canal suportar).
17. Confiança: alta.

### ATD-031 Fixar mensagem
1. Nome: Fixar mensagem no atendimento.
2. Módulo: Atendimento.
3. Objetivo: destacar no topo um combinado, link ou dado crítico. [C]
4. Problema: informação importante perdida no meio da conversa. [C]
5. Funcionamento: hover > seta > "Fixar mensagem"; aparece no topo para todos os participantes do atendimento; desafixar pelo X ou pela seta > "Desafixar mensagem". [C]
6. Fluxo: 3 passos. [C]
7. Dados: id da mensagem fixada. [C]
8. Regras: uma mensagem fixada por vez; nova substitui a anterior. [C]
9. Dependências: não se aplica.
10. Integrações: não documentado se reflete no WhatsApp do cliente [NV].
11. Exceções: não documentado.
12. Limitações: uma por vez. [C]
13. Evidências: capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15809968-como-fixar-uma-mensagem-no-atendimento (2026-07-29).
15. Studio Gestão: fixar a mensagem com data, horário e local do casamento ou a referência de maquiagem escolhida.
16. Complexidade: baixa.
17. Confiança: alta.

### ATD-032 Respostas rápidas
1. Nome: Respostas rápidas.
2. Módulo: Atendimento > Configurações.
3. Objetivo: salvar e reutilizar mensagens frequentes (preços, funcionamento, objeções). [C]
4. Problema: retrabalho e respostas inconsistentes. [C]
5. Funcionamento: criação com texto, "Adicionar", atalho, canal (Instagram, WhatsApp ou ambos), compartilhamento com outros usuários; "Salvar". Uso: ícone de coração na barra inferior do chat > escolher ou buscar pelo atalho; "+ Nova resposta" cria pelo próprio chat. Pode ser áudio (máx. 16MB). Disponível também em agendamentos, Chat Pop-Up e app. [C]
6. Fluxo criação: Atendimento > engrenagem > "Respostas rápidas" > "Adicionar resposta rápida" > texto > Adicionar > atalho/canal/compartilhar > Salvar (7 passos). Uso: 2 cliques. [C]
7. Dados: texto/mídia, atalho, canais, compartilhada (sim/não), autor. [C]
8. Regras: respostas não compartilhadas são pessoais [I].
9. Dependências: não se aplica.
10. Integrações: WhatsApp, Instagram.
11. Exceções: não documentado.
12. Limitações: áudio 16MB. [C]
13. Evidências: capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8307097-como-adicionar-respostas-rapidas-no-atendimento (2026-09-16).
15. Studio Gestão: atalhos "/pacote-noiva", "/madrinha", "/curso-automaquiagem", "/cuidados-pre-noiva" com variáveis de nome e data.
16. Complexidade: baixa.
17. Confiança: alta.

### ATD-033 Assinatura de atendimento
1. Nome: Assinatura de atendimento.
2. Módulo: Conta > Informações Pessoais; Atendimento.
3. Objetivo: identificar o atendente quando vários usam o mesmo número. [C]
4. Problema: cliente não sabe quem responde. [C]
5. Funcionamento: "Conta" > "Informações Pessoais" > "Assinatura de atendimento" > "Editar" > posição no começo ou no final > "Salvar assinatura"; no chat, ícone liga/desliga a assinatura; desligado, mensagens saem sem assinatura. [C]
6. Fluxo: 5 passos + 1 no chat. [C]
7. Dados: texto da assinatura, posição. [C]
8. Regras: por usuário. [C]
9. Dependências: não se aplica.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: vídeo DuT9AK5uXkw.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8307050-como-configurar-uma-assinatura-em-todas-mensagens-utilizadas (2026-09-16).
15. Studio Gestão: "Ana (maquiadora)" no início das mensagens no número compartilhado do estúdio.
16. Complexidade: baixa.
17. Confiança: alta.

### ATD-034 Agendamento de mensagem (web)
1. Nome: Agendamento de Mensagem.
2. Módulo: Atendimento.
3. Objetivo: programar follow-ups. [C]
4. Problema: esquecer retornos. [C]
5. Funcionamento: ícone de relógio no chat > modal com texto, delay de 3 segundos, emojis, arquivos, imagens, áudios, respostas rápidas salvas ou variáveis > "Adicionar" > data e horário > "Criar agendamento". Exclusão: relógio no canto superior direito do chat > lixeira; ou engrenagem > "Mensagens agendadas". No Chat Pop-Up: três pontos > "Mensagens agendadas". [C]
6. Fluxo: 4 a 5 passos. [C]
7. Dados: blocos de mensagem, data/hora, variáveis. [C]
8. Regras: não documentado se cancela quando o contato responde [NV].
9. Dependências: dispositivo conectado no horário [I].
10. Integrações: WhatsApp, Instagram (mobile cita ambos).
11. Exceções: falha de envio agendado não documentada.
12. Limitações: não documentado.
13. Evidências: vídeo zeAUO46cqpI.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8307490-como-fazer-um-agendamento-de-mensagem-de-whatsapp (2026-09-16).
15. Studio Gestão: agendar mensagem de véspera da prova e do casamento, lembrete de pagamento da segunda parcela, boas-vindas de turma de curso.
16. Complexidade: média (fila de jobs, fuso, falha).
17. Confiança: alta.

### ATD-035 Agendamento de mensagem pelo navegador do celular
1. Nome: Agendamento na versão mobile (web).
2. Módulo: Atendimento (web responsivo).
3. Objetivo: agendar fora do computador. [C]
4. Problema: mobilidade. [C]
5. Funcionamento: app.clint.digital/login no navegador > 3 linhas (canto superior esquerdo) > Atendimento > conversa > "+" > relógio > texto (delays, emojis, arquivos, imagens, áudios, respostas rápidas, variáveis) > Adicionar > data/hora > Criar agendamento. [C]
6. Fluxo: 8 passos. [C]
7. Dados: idem ATD-034.
8. Regras: vale para WhatsApp ou Instagram. [C]
9. Dependências: login web.
10. Integrações: WhatsApp, Instagram.
11. Exceções: não documentado.
12. Limitações: artigo anterior ao app nativo; o app nativo não menciona agendamento (ver F). [C/I]
13. Evidências: capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12292656-como-fazer-um-agendamento-de-mensagem-de-whatsapp-ou-instagram-pela-versao-mobile (2025-09-19).
15. Studio Gestão: maquiadora em atendimento externo agenda lembrete para a noiva pelo celular.
16. Complexidade: baixa (se a web é responsiva).
17. Confiança: média.

### ATD-036 Notas internas na conversa
1. Nome: Notas no WhatsApp ou Instagram.
2. Módulo: Atendimento.
3. Objetivo: anotações da equipe dentro da conversa. [C]
4. Problema: troca de informação interna fora da ferramenta. [C]
5. Funcionamento: ícone de nota > texto > "Salvar nota"; visível a todos os usuários com acesso à conversa; nome do autor aparece como assinatura acima. Também ao transferir setor (nota de transferência). [C]
6. Fluxo: 3 passos. [C]
7. Dados: texto, autor, data. [C]
8. Regras: qualquer usuário com acesso à conversa pode criar; não é possível editar após envio; cliente não vê. [C]
9. Dependências: não se aplica.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: sem edição; menção a usuário (@) em nota não documentada. [C/NV]
13. Evidências: capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/9072450-notas-no-whatsapp-ou-instagram-como-ter-anotacoes-nas-conversas (2024-12-04); https://ajuda.clint.digital/pt-BR/articles/8770221-como-transferir-a-conversa-de-atendente-ou-setor-no-atendimento-de-whatsapp (2024-10-11).
15. Studio Gestão: notas como "pele oleosa, alergia a cílios X", "noiva prefere maquiagem leve", visíveis para a equipe do dia.
16. Complexidade: baixa.
17. Confiança: alta.

### ATD-037 Painel do CRM ao lado da conversa
1. Nome: Atualizar negócios pelo atendimento.
2. Módulo: Atendimento + CRM.
3. Objetivo: consultar e atualizar CRM sem sair da conversa. [C]
4. Problema: CRM desatualizado. [C]
5. Funcionamento: coluna lateral com: Ações rápidas (agendar reunião, enviar e-mail, agendar lembrete e mensagem de WhatsApp, abrir negócio e contato completo); Negócio selecionado (origem, se há mais de um negócio, valor, alterar status com detalhes e etapa, criar negócio, ver outros negócios); Contato (ver/editar); Negócio (origem, etapa, dono, valor, status, tags); Notas (campo personalizado); Histórico (todas as interações desde a entrada do contato, incluindo checkouts, integrações, campanhas de voz e SMS, ligações). Também lista "Conversas" anteriores (outros dispositivos). [C]
6. Fluxo: coluna direita do chat. [C]
7. Dados: negócio, contato, tags, notas, histórico. [C]
8. Regras: não documentado.
9. Dependências: CRM.
10. Integrações: checkout de pagamento (eventos aparecem no histórico). [C]
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: vídeo wDIBrka33SI; vídeo t8PJqb2ffRk.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8308454-como-editar-atualizar-negocios-pelo-whatsapp (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/8341921-conheca-o-modulo-de-atendimento-do-seu-crm-favorito (2026-09-16).
15. Studio Gestão: na conversa da noiva, ver pacote contratado, valor, sinal pago, data do evento, profissionais escaladas e próximos agendamentos.
16. Complexidade: média.
17. Confiança: alta.

### ATD-038 Criação automática de negócios a partir da primeira mensagem
1. Nome: Criação de negócio automática.
2. Módulo: Atendimento > Configurações > Canais.
3. Objetivo: criar negócio no funil quando o lead manda a primeira mensagem. [C]
4. Problema: leads não registrados. [C]
5. Funcionamento: por dispositivo/conta, ativar "Criação de negócio" e cadastrar condições com origem, etapa, tag opcional e opção "Manter atendente de acordo com a distribuição de dono do negócio"; várias condições com gatilhos, origens e tags diferentes. Tipos: "Igual a", "Começa com", "Contém", "Qualquer mensagem". [C]
6. Fluxo: Atendimento > engrenagem > Canais > WhatsApp > dispositivo > "Criação de negócio" > ativar > condição + origem + etapa + tag > escrever gatilhos. 5 passos. [C]
7. Dados: texto da primeira mensagem, origem, etapa, tag. [C]
8. Regras: gatilho é sempre a primeira mensagem do contato no chat; áudios, fotos e vídeos não acionam; se já houve conversa ou se a empresa iniciou, não cria; dispositivo desconectado não cria. [C]
9. Dependências: funil, origens, distribuição de dono (não detalhada aqui). [C]
10. Integrações: WhatsApp e Instagram (exemplo de "Eu quero" pelo direct). [C]
11. Exceções: as regras acima.
12. Limitações: idem.
13. Evidências: vídeo BMUCpr_vrP0.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/9015029-como-criar-negocios-automaticos-atraves-do-whatsapp-ou-instagram-na-clint (2026-07-16).
15. Studio Gestão: "Contém: noiva" cria negócio em "Noivas > Novo contato"; "Começa com: curso" cria em "Cursos"; após live de lançamento de mentoria, "Eu quero" cria negócio com tag da turma.
16. Complexidade: média.
17. Confiança: alta.

### ATD-039 Grupos de WhatsApp no atendimento
1. Nome: Grupos.
2. Módulo: Atendimento > Configurações > Grupos.
3. Objetivo: atender grupos na mesma caixa das conversas individuais. [C]
4. Problema: grupos fora do CRM. [C]
5. Funcionamento: ativar grupo existente (aba "Selecionar existente") ou criar grupo (aba "Criar grupo" com nome, descrição e participantes). No grupo: remetente de cada mensagem; menções com @ ou "Mencionar todos"; painel com "Participantes" (abrir conversa individual, criar contato), solicitações de entrada com "Aprovar" e "Recusar"; gestão com "Editar nome e descrição", "Adicionar participantes", "Remover do grupo"; "Excluir" tira o grupo do Atendimento sem apagar histórico. [C]
6. Fluxo: ativar: configurações > Grupos > "Adicionar grupo" > dispositivo > "Ativar" (4). Criar: "Adicionar grupo" > "Criar grupo" > dispositivo > nome/descrição > participantes > "Criar" (4 a 5). [C]
7. Dados: grupo, participantes, telefone. [C]
8. Regras: só canais por dispositivo (QR); WhatsApp Oficial não participa de grupos. Permissão específica para gerenciar; sem ela só visualiza. Alterações exigem que o número conectado seja administrador do grupo (senão aviso e não aplica). Só contatos com telefone podem ser adicionados; os demais recebem convite. Solicitação via link com telefone oculto não pode ser aprovada pela Clint. [C]
9. Dependências: dispositivo conectado. [C]
10. Integrações: WhatsApp.
11. Exceções: recurso liberado sob pedido ao suporte se o cartão "Grupos" não aparecer. [C]
12. Limitações: as acima.
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/18317873-como-usar-grupos-de-whatsapp-no-atendimento (2026-11-09).
15. Studio Gestão: grupo "Noiva + madrinhas + mãe" para alinhar horários do dia; grupos de turma de curso e de mentoria acompanhados pela equipe.
16. Complexidade: alta.
17. Confiança: alta.

### ATD-040 Chat Pop-Up
1. Nome: Chat Pop-Up.
2. Módulo: Atendimento (global, todas as telas).
3. Objetivo: ver e responder conversas de qualquer tela. [C]
4. Problema: sair do funil/atividades para responder. [C]
5. Funcionamento: ícone de balão no canto inferior direito abre lista de conversas (filtrada por permissões). Na janela: texto, emojis, anexos, imagens, vídeos, áudios, respostas rápidas, assinaturas, notas internas, agendar mensagens, colocar em espera, encerrar, transferir para setor ou membro. Três pontos: "Abrir o chat no módulo de atendimento", "Iniciar uma nova conversa", "Copiar o link da conversa", "Marcar como não lida", "Mensagens agendadas". Ícone de maleta mostra negócios vinculados e alterna entre eles (some se não houver negócio). Setas de próxima/anterior seguem a ordem da pipeline (etapa e sequência dos negócios). Filtros por status; filtro do módulo é herdado como "filtro personalizado" e não pode ser alterado no pop-up. Na pipeline, ícone de balão do card abre o pop-up da conversa. [C]
6. Fluxo: 1 clique para abrir. [C]
7. Dados: idem caixa. [C]
8. Regras: permissões do usuário. [C]
9. Dependências: ATD-001, ATD-002.
10. Integrações: CRM.
11. Exceções: não documentado.
12. Limitações: filtros não editáveis no pop-up. [C]
13. Evidências: capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12821896-chat-pop-up-o-que-e-e-como-funciona (2025-11-14).
15. Studio Gestão: responder noivas enquanto monta a agenda da semana ou confere o financeiro; percorrer as noivas da etapa "Prova agendada" com as setas.
16. Complexidade: média.
17. Confiança: alta.

### ATD-041 Envio de WhatsApp por atividade do negócio (modo antigo)
1. Nome: Enviar WhatsApp pela atividade.
2. Módulo: CRM > Atividades.
3. Objetivo: enviar mensagem a partir de atividade do tipo WhatsApp no card do lead. [C]
4. Problema: padronizar abordagem com variáveis. [C]
5. Funcionamento: atividade WhatsApp com texto editável; "Enviar WhatsApp" permite escolher WhatsApp Web ou WhatsApp App instalado; botão de ação rápida abre a conversa ou envia direto sem atividade; recomenda variáveis. Exige dispositivo cadastrado. [C]
6. Fluxo: card > atividade > editar (sair do modo de edição) > "Enviar WhatsApp". [C]
7. Dados: texto, variáveis. [C]
8. Regras: sair do modo de edição antes de enviar. [C]
9. Dependências: atividades personalizadas, dispositivo. [C]
10. Integrações: WhatsApp Web/App. [C]
11. Exceções: não documentado.
12. Limitações: artigo de 2023, provavelmente anterior ao módulo atual. [C/I]
13. Evidências: capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/4891409-como-enviar-whatsapp-na-clint (2023-10-19).
15. Studio Gestão: atividade "Enviar orçamento" com texto padrão e variáveis {nome}, {data_evento}.
16. Complexidade: baixa.
17. Confiança: baixa (desatualizado).

### ATD-042 Extensão da Clint no WhatsApp Web
1. Nome: Clint Extension (Chrome).
2. Módulo: Extensão WhatsApp Web.
3. Objetivo: usar CRM dentro do WhatsApp Web. [C]
4. Problema: quem atende pelo WhatsApp Web. [I]
5. Funcionamento: Chrome Web Store > buscar Clint > "Clint Extension" > "Usar no Chrome" > fixar > atualizar WhatsApp Web > login com e-mail e senha da Clint. [C]
6. Fluxo: 4 a 5 passos. [C]
7. Dados: credenciais. [C]
8. Regras: não documentado.
9. Dependências: Chrome. [C]
10. Integrações: WhatsApp Web.
11. Exceções: não documentado.
12. Limitações: só Chrome (citado). [C]
13. Evidências: tutorial em vídeo citado.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/6772278-como-instalar-a-extensao-da-clint-no-whatsapp-web (2026-09-16).
15. Studio Gestão: opção leve para profissionais que não querem abandonar o WhatsApp Web.
16. Complexidade: média (extensão sobre DOM de terceiro, frágil) [I].
17. Confiança: média.

### ATD-043 Criar e editar negócio pela extensão
1. Nome: Adicionar negócio pela extensão.
2. Módulo: Extensão WhatsApp Web.
3. Objetivo: criar/editar negócio do contato no WhatsApp Web. [C]
4. Problema: registrar oportunidade sem sair do WhatsApp. [C]
5. Funcionamento: após criar contato, "Adicionar negócio" > dados > "Criar negócio"; ou na listagem "Criar novo negócio"; lista negócios com origem, etapa, status, valor e dono; aba "Negócio" altera origem, etapa, dono, status, valor e tags > "Salvar". [C]
6. Fluxo: 2 a 3 passos. [C]
7. Dados: negócio. [C]
8. Regras: não documentado.
9. Dependências: ATD-042.
10. Integrações: WhatsApp Web.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/6782020-como-adicionar-o-negocio-pela-extensao-do-whatsapp (2026-09-16).
15. Studio Gestão: criar negócio "Madrinha" a partir do WhatsApp Web.
16. Complexidade: média.
17. Confiança: média.

### ATD-044 Agentes de IA e automações no atendimento (menção)
1. Nome: Agentes de IA no Instagram e WhatsApp; gatilhos de automação de Instagram.
2. Módulo: IA / Automações (citados no Atendimento).
3. Objetivo: IA responde primeiro, qualifica e agenda; repassa ao humano com contexto. [C]
4. Problema: respostas fora do horário (42% segundo a Clint). [C/NV]
5. Funcionamento: agentes respondem, tiram dúvidas, qualificam e agendam; transferem ao atendente certo com histórico. Automações disparam por direct, resposta a story, menção e comentário, com resposta pública automática opcional; gatilho "Contato sem responder" para Instagram e WhatsApp Oficial. [C]
6. Fluxo: não documentado neste grupo.
7. Dados: não documentado.
8. Regras: 1/2/4 agentes por plano; sessões cobradas por consumo com teto diário e mensal configurável. [C]
9. Dependências: canais conectados.
10. Integrações: Meta.
11. Exceções: não documentado.
12. Limitações: preços não publicados.
13. Evidências: texto de marketing.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12062792-a-clint-e-um-crm-com-ia-que-atende-instagram-direct-e-whatsapp-no-mesmo-lugar (2026-12-07).
15. Studio Gestão: IA responde de madrugada a noiva perguntando disponibilidade de data e passa para a recepção pela manhã com o resumo.
16. Complexidade: alta.
17. Confiança: média (detalhes em outros grupos).

### ATD-045 VOIP: saldo e tarifas de ligação
1. Nome: Telefonia (adicionar saldo).
2. Módulo: Conta > Telefonia (VOIP).
3. Objetivo: comprar créditos para ligar pela plataforma. [C]
4. Problema: ligações registradas no CRM sem telefone físico. [I]
5. Funcionamento: "Conta" (canto superior direito) > painel do usuário > "Telefonia" (lado esquerdo) mostra todas as ligações com negócio, data, duração e valor; "Adicionar saldo" > PIX ou cartão de crédito; valor sugerido ou digitado; cartão salvo reaparece; aviso quando créditos estão acabando. [C]
6. Fluxo: 4 a 5 passos. [C]
7. Dados: saldo, extrato de ligações. [C]
8. Regras: tarifas por minuto: R$ 0,30 (plano Starter), R$ 0,25 (Growth), R$ 0,22 (Elite); somente chamadas atendidas geram cobrança. [C]
9. Dependências: navegador com microfone. [C]
10. Integrações: gateway PIX/cartão (não nomeado).
11. Exceções: não documentado.
12. Limitações: nomes de planos antigos (ver C). [C]
13. Evidências: vídeo S4puDntzGTA.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/5062483-como-adicionar-saldo-para-ligar-dentro-da-plataforma-da-clint (2025-05-19).
15. Studio Gestão: provavelmente dispensável no início; ligação de confirmação de noiva pode ser feita pelo WhatsApp. Registrar ligações manuais já cobre a necessidade.
16. Complexidade: alta (telefonia, cobrança, pré-pago).
17. Confiança: média (tarifas podem ter mudado).

### ATD-046 VOIP: gravações das ligações
1. Nome: Ouvir gravações.
2. Módulo: CRM > Histórico do negócio/lead.
3. Objetivo: ouvir ligações feitas pela plataforma. [C]
4. Problema: revisar e treinar abordagem. [I]
5. Funcionamento: histórico do lead > ligação > player; ícone para continuar ouvindo em barra lateral enquanto usa a plataforma; no Chrome, três pontos > "Fazer o download" ou "Velocidade da reprodução". [C]
6. Fluxo: 2 a 3 passos. [C]
7. Dados: arquivo de áudio por ligação. [C]
8. Regras: não documentado (consentimento, retenção).
9. Dependências: ATD-045.
10. Integrações: navegador.
11. Exceções: layout varia por navegador. [C]
12. Limitações: retenção não documentada.
13. Evidências: vídeo SAOueJ0iDwk.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/4895400-como-ouvir-gravacoes-das-ligacoes (2024-09-12).
15. Studio Gestão: baixa prioridade.
16. Complexidade: média.
17. Confiança: alta.

### ATD-047 VOIP: ligações internacionais e Bina Inteligente
1. Nome: Ligações para o exterior; Bina Inteligente.
2. Módulo: VOIP.
3. Objetivo: ligar para outros países e ajustar DDD de origem. [C]
4. Problema: atender clientes no exterior; taxa de atendimento. [I]
5. Funcionamento: funcionalidade precisa ser habilitada (contato com suporte/gerente); mesmo caminho das ligações nacionais. Bina Inteligente: para Brasil, Colômbia e México, ajusta o DDD de quem liga para o do destinatário. [C]
6. Fluxo: não documentado (habilitação via suporte). [C]
7. Dados: país, número. [C]
8. Regras (preço por minuto): Alemanha R$ 5,54; Angola R$ 6,33; Argentina R$ 0,92; Áustria R$ 2,86; Bélgica R$ 6,60; Bolívia R$ 3,74; Chile R$ 0,92; Colômbia R$ 0,70; Costa Rica R$ 1,30; Equador R$ 3,97; Espanha R$ 5,05; Estados Unidos R$ 0,55; França R$ 2,55; Guatemala R$ 3,20; Honduras R$ 3,06; Irlanda R$ 1,89; Itália R$ 5,04; Japão R$ 1,24; México R$ 0,56; Países Baixos R$ 8,57; Panamá R$ 1,42; Paraguai R$ 0,92; Peru R$ 0,92; Portugal R$ 5,00; Reino Unido R$ 6,35; Uruguai R$ 0,92; Venezuela R$ 0,92. Tabela não diz explicitamente "por minuto", mas o texto fala em cobrança por minuto. [C/I]
9. Dependências: ATD-045.
10. Integrações: operadora não nomeada.
11. Exceções: valores podem variar conforme acordo. [C]
12. Limitações: habilitação manual. [C]
13. Evidências: tabela.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/9094948-como-ligar-para-o-exterior-pela-clint (2025-08-14).
15. Studio Gestão: noivas de destination wedding em Portugal; usar WhatsApp em vez de VOIP internacional.
16. Complexidade: alta.
17. Confiança: média.

### ATD-048 VOIP: diagnóstico de erros nas ligações
1. Nome: Erro nas ligações.
2. Módulo: VOIP.
3. Objetivo: orientar correção de problemas de áudio e conexão. [C]
4. Problema: chamadas mudas, voz robotizada, ligação que não chama. [C]
5. Funcionamento: requisitos: Chrome ou Edge atualizado; headset USB (ex.: Plantronics C3210 Blackwire USB); teste em speedtest.clint.digital; latência ideal até 200ms; permissões de câmera e microfone pelo ícone ao lado da URL > "Configurações do Site" > Permitir. Softwares que interferem: McAfee, Avast, Norton, Microsoft Teams, Skype, Discord, Zoom, extensões que bloqueiam conexões; no Mac, FaceTime. Desativar melhorias de áudio e "modo exclusivo"; Realtek no Windows 11; USB não suspenso no plano de energia; usar só a conta Google que fará as ligações. [C]
6. Fluxo: checklist. [C]
7. Dados: não se aplica.
8. Regras: latência máxima recomendada 200ms. [C]
9. Dependências: navegador WebRTC [I].
10. Integrações: speedtest próprio.
11. Exceções: persistindo, contato pelo chat. [C]
12. Limitações: só navegador desktop no web (app tem VoIP próprio, ATD-054). [C/I]
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/7282153-erro-nas-ligacoes (2026-05-25).
15. Studio Gestão: referência para página de suporte se um dia houver chamadas pelo navegador.
16. Complexidade: baixa (conteúdo).
17. Confiança: alta.

### ATD-049 App mobile: login
1. Nome: Login no App da Clint.
2. Módulo: App Clint (iOS/Android).
3. Objetivo: acessar o CRM pelo celular. [C]
4. Problema: mobilidade. [C]
5. Funcionamento: baixar na App Store (id6767614423) ou Google Play (digital.clint.mobile); entrar com e-mail, Apple ou Google; verificação em duas etapas citada na descrição. [C]
6. Fluxo: 1 passo + 2FA. [C]
7. Dados: e-mail. [C]
8. Regras: acesso pelo app precisa estar habilitado para a organização; erros "App não habilitado" e "Conta não encontrada" (Apple/Google com e-mail diferente); usar o mesmo método de login com que a conta foi criada. [C]
9. Dependências: habilitação pelo administrador/suporte. [C]
10. Integrações: Apple, Google.
11. Exceções: erros acima. [C]
12. Limitações: liberação por organização (critério não documentado).
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15649345-como-fazer-login-no-app-da-clint (2026-07-30).
15. Studio Gestão: app para maquiadoras em campo; habilitação por perfil.
16. Complexidade: média.
17. Confiança: alta.

### ATD-050 App mobile: navegação e Home
1. Nome: Barra de abas e tela inicial.
2. Módulo: App Clint.
3. Objetivo: acesso rápido às áreas principais. [C]
4. Problema: uso no celular. [C]
5. Funcionamento: barra inferior com Home, Negócios, Atendimentos, Indicadores, Perfil e Copiloto (o texto diz "cinco áreas" e lista seis); Home com saudação, negócios recentes e atendimentos recentes; puxar para atualizar. Abas aparecem conforme permissões. [C]
6. Fluxo: 1 toque por área. [C]
7. Dados: recentes do usuário. [C]
8. Regras: permissões controlam abas. [C]
9. Dependências: ATD-049.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: artigo com nota interna não removida "falta colocar o link dos ajudas nos botões depois de publicados". [C]
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15649348-conhecendo-o-app-da-clint-navegacao-e-tela-inicial (2026-08-03).
15. Studio Gestão: Home do app com "próximos atendimentos de hoje" (agenda) além de recentes.
16. Complexidade: média.
17. Confiança: alta.

### ATD-051 App mobile: Negócios (Kanban)
1. Nome: Quadro de pipelines no app.
2. Módulo: App Clint > Negócios.
3. Objetivo: acompanhar e mover negócios. [C]
4. Problema: gestão de funil fora do computador. [C]
5. Funcionamento: selecionar grupo de origem e origem (app lembra a última); deslizar horizontal (etapas) e vertical (negócios); card abre detalhe; "Mover" > etapa (salva automaticamente); filtros > "Aplicar"; "+" > tipo > dados > "Salvar"; se a origem não existe, o app guia a criação. [C]
6. Fluxo: mover 2; filtrar 2; criar 3. [C]
7. Dados: origem, etapa, negócio. [C]
8. Regras: aba só com permissão de negócios. [C]
9. Dependências: CRM.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: arrastar card não citado (move por botão) [C/I].
13. Evidências: nota interna "(falta colocar o link do artigo após publicarmos)". [C]
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15649356-negocios-no-app-usando-o-quadro-de-pipelines (2026-08-03).
15. Studio Gestão: mover noiva de "Prova agendada" para "Prova realizada" logo após a prova, no celular.
16. Complexidade: média.
17. Confiança: alta.

### ATD-052 App mobile: detalhe do negócio e atividades
1. Nome: Detalhe do negócio no app.
2. Módulo: App Clint > Negócios.
3. Objetivo: gerir atividades, notas, arquivos e histórico. [C]
4. Problema: atualizar o CRM em campo. [C]
5. Funcionamento: abas Atividades, Contato, Empresa, Negócio, Notas, Arquivos, Histórico; "+ Criar atividade" > tipo > data/descrição > "Salvar"; marcar "Concluída"; Ligação e Email executáveis no app; Reunião abre agendamento no Google Calendar; "Mover" etapa; "V" no canto superior direito muda status (ganho/perdido); "Enviar arquivo"; histórico registra alterações automaticamente. Atalhos "Ligar", "E-mail", "Clint IA". [C]
6. Fluxo: atividade 4 passos; status 1 a 2. [C]
7. Dados: atividades, notas, arquivos. [C]
8. Regras: não documentado.
9. Dependências: Google Calendar para reunião. [C]
10. Integrações: Google Calendar.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15649362-detalhes-do-negocio-e-atividades-no-app (2026-07-31).
15. Studio Gestão: após o casamento, anexar fotos do resultado e marcar ganho/concluído no celular.
16. Complexidade: média.
17. Confiança: alta.

### ATD-053 App mobile: Atendimentos
1. Nome: Atendimentos no App.
2. Módulo: App Clint > Atendimentos.
3. Objetivo: responder conversas pelo celular. [C]
4. Problema: tempo de resposta fora do computador. [C]
5. Funcionamento: filtros por status; busca por nome, telefone ou e-mail; "Nova conversa" (escolher ou cadastrar contato); escrever, escolher tipo de conteúdo, "template de WhatsApp Oficial" pré-aprovado pela Meta, "resposta rápida"; responder mensagem específica, reagir, editar, copiar; três pontinhos com ações (não listadas); avisos no topo: dispositivo desconectado, conversa arquivada, janela de 24h encerrada. [C]
6. Fluxo: abrir conversa 2 a 4 toques. [C]
7. Dados: idem web. [C]
8. Regras: WhatsApp Oficial exige iniciar com modelo após 24h da última mensagem do cliente; o app avisa. Aba só com permissão. [C]
9. Dependências: canais.
10. Integrações: "WhatsApp, Instagram, SMS e outros canais" segundo o artigo. [C/NV]
11. Exceções: avisos acima. [C]
12. Limitações: notas, agendamento, espera, fixar, grupos e ações em massa não citados no app (ver F). [C pela ausência]
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15649366-atendimentos-no-app-respondendo-conversas-pelo-celular (2026-08-03).
15. Studio Gestão: maquiadora responde a noiva no intervalo entre atendimentos; transferência e encerramento pelo celular.
16. Complexidade: alta (app nativo com tempo real).
17. Confiança: alta.

### ATD-054 App mobile: ligações VoIP
1. Nome: Ligações pelo app.
2. Módulo: App Clint.
3. Objetivo: ligar pela internet e registrar no negócio. [C]
4. Problema: ligar fora do computador. [C]
5. Funcionamento: atalho "Ligar" no negócio ou Atividades > Ligação; status em tempo real (conectando, chamando, em chamada); controles Mudo, Áudio (alto-falante), Teclado; script da atividade na tela; "Encerrar"; registro automático no histórico. Pede permissão de microfone na primeira vez. [C]
6. Fluxo: 3 passos. [C]
7. Dados: ligação, script. [C]
8. Regras: não documentado (cobrança presumivelmente igual ao VOIP web) [I].
9. Dependências: saldo VOIP [I].
10. Integrações: VoIP.
11. Exceções: não documentado.
12. Limitações: gravação no app não citada.
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15649370-como-fazer-ligacoes-pelo-app-da-clint (2026-07-31).
15. Studio Gestão: baixa prioridade; script útil para ligação de confirmação de véspera.
16. Complexidade: alta.
17. Confiança: alta.

### ATD-055 App mobile: e-mail
1. Nome: Enviar e-mail pelo app.
2. Módulo: App Clint.
3. Objetivo: e-mail a partir do negócio, registrado no CRM. [C]
4. Problema: comunicação formal pelo celular. [C]
5. Funcionamento: negócio > "E-mail" > assunto e corpo (variáveis preenchidas automaticamente) > anexos com barra de progresso > "Enviar"; rascunho automático; descrição cita escolha de conta e modelos. [C]
6. Fluxo: 5 passos. [C]
7. Dados: conta de e-mail, assunto, corpo, anexos. [C]
8. Regras: não documentado.
9. Dependências: conta de e-mail conectada [I].
10. Integrações: e-mail.
11. Exceções: aguardar upload de anexos grandes. [C]
12. Limitações: não documentado.
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15649374-enviando-e-mail-pelo-app-da-clint (2026-07-31).
15. Studio Gestão: enviar contrato e orientações pré-noiva por e-mail.
16. Complexidade: média.
17. Confiança: alta.

### ATD-056 App mobile: Indicadores
1. Nome: Indicadores no App.
2. Módulo: App Clint > Indicadores.
3. Objetivo: acompanhar dashboards. [C]
4. Problema: gestão sem computador. [C]
5. Funcionamento: "Buscar dashboard"; puxar para atualizar; abrir; tocar fatia/barra para detalhe; "Personalizado" > Período > Usuário, Grupo de origem, Origem. Cita receita, funil, ranking de vendedores. [C]
6. Fluxo: 3 a 5 passos. [C]
7. Dados: dashboards. [C]
8. Regras: aba só com permissão de dashboards. [C]
9. Dependências: dashboards web.
10. Integrações: não se aplica.
11. Exceções: não documentado.
12. Limitações: criação/edição de dashboard no app não citada.
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15649375-indicadores-no-app-acompanhe-seus-dashboards (2026-06-26).
15. Studio Gestão: dona do estúdio acompanha faturamento de noivas do mês e ocupação da agenda pelo celular.
16. Complexidade: média.
17. Confiança: alta.

### ATD-057 App mobile: Copiloto (IA)
1. Nome: Copiloto.
2. Módulo: App Clint.
3. Objetivo: assistente de IA para ideias de abordagem, follow-up, boas-vindas e dúvidas de processo. [C]
4. Problema: apoio ao vendedor. [C]
5. Funcionamento: no negócio, "Clint IA" > ícone de microfone e "Pergunte ao Copiloto..." > resposta em tempo real em fio contínuo. [C]
6. Fluxo: 2 a 3 passos. [C]
7. Dados: contexto do negócio [I].
8. Regras: não documentado (custo, limites).
9. Dependências: não documentado.
10. Integrações: modelo de IA não nomeado.
11. Exceções: não documentado.
12. Limitações: não documentado.
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15649379-copiloto-o-assistente-de-ia-no-app-da-clint (2026-08-03).
15. Studio Gestão: pedir sugestão de mensagem de follow-up para noiva que sumiu após orçamento.
16. Complexidade: média a alta.
17. Confiança: média.

### ATD-058 App mobile: notificações push e central
1. Nome: Notificações no App.
2. Módulo: App Clint > Perfil.
3. Objetivo: avisos com app fechado e histórico de avisos. [C]
4. Problema: perder mensagens e movimentos. [C]
5. Funcionamento: avatar > "Preferências de notificações" > escolher canais (dispositivos) > "Buscar dispositivo" > "marcar/desmarcar todos"; central com avisos de chat e de negócios com horário. Requer autorização no iOS/Android. [C]
6. Fluxo: 3 a 5 passos. [C]
7. Dados: preferências por dispositivo/canal. [C]
8. Regras: granularidade por dispositivo (número/conta). [C]
9. Dependências: push do sistema. [C]
10. Integrações: APNs/FCM [I].
11. Exceções: não documentado.
12. Limitações: tipos de evento além de chat/negócio não documentados.
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15649384-notificacoes-no-app-push-e-central-de-notificacoes (2026-07-31).
15. Studio Gestão: maquiadora recebe push só do número dela e do setor Noivas; dona recebe tudo.
16. Complexidade: média.
17. Confiança: alta.

---

## B. Regras, números e detalhes finos

- Editar mensagem: até 15 minutos após o envio; mostra "editada"; sem histórico de edições; regra da Meta. https://ajuda.clint.digital/pt-BR/articles/10592992-como-editar-uma-mensagem-no-modulo-de-atendimento
- API Oficial do WhatsApp: não permite editar nem excluir mensagens enviadas. https://ajuda.clint.digital/pt-BR/articles/10592992-como-editar-uma-mensagem-no-modulo-de-atendimento
- Apagar mensagem: "Apagar para todos" ou "Apagar para mim". https://ajuda.clint.digital/pt-BR/articles/8312304-conheca-os-icones-rapidos-para-enviar-mensagens
- Figurinhas: só recebimento/visualização. https://ajuda.clint.digital/pt-BR/articles/8312304-conheca-os-icones-rapidos-para-enviar-mensagens
- Áudio gravado: enviar clicando, não com Enter. Mesma URL.
- Limites de arquivo: Áudio 16MB (somente OGG), Documento 1000MB, Imagens 5MB, Sticker 100KB, Vídeo 16MB. Formatos: png, jpeg, webp, svg, gif; mp4, mov, quicktime; mp3, ogg, wav, m4a, x-m4a, mpeg; csv, pdf, txt, docx, doc, xlsx, xls. https://ajuda.clint.digital/pt-BR/articles/8499791-como-enviar-arquivos-no-novo-modulo-de-atendimento
- Resposta rápida em áudio: máximo 16MB. https://ajuda.clint.digital/pt-BR/articles/8307097-como-adicionar-respostas-rapidas-no-atendimento
- Resposta rápida: atalho, canal (Instagram, WhatsApp ou ambos), compartilhar com outros usuários. Mesma URL.
- Agendamento: delay de 3 segundos entre blocos; variáveis; "Criar agendamento"; exclusão pelo relógio no canto superior direito ou engrenagem > "Mensagens agendadas". https://ajuda.clint.digital/pt-BR/articles/8307490-como-fazer-um-agendamento-de-mensagem-de-whatsapp
- Fixar: uma mensagem por vez; nova substitui. https://ajuda.clint.digital/pt-BR/articles/15809968-como-fixar-uma-mensagem-no-atendimento
- Notas: não editáveis após salvar; autor como assinatura; invisíveis ao cliente; qualquer usuário com acesso à conversa cria. https://ajuda.clint.digital/pt-BR/articles/9072450-notas-no-whatsapp-ou-instagram-como-ter-anotacoes-nas-conversas
- Em espera: não sai automaticamente ao responder. https://ajuda.clint.digital/pt-BR/articles/8308850-como-colocar-uma-conversa-em-espera-no-whatsapp
- Conversa fechada reabre ao enviar mensagem. https://ajuda.clint.digital/pt-BR/articles/8312159-como-fechar-uma-conversa-no-whatsapp
- Status do gerenciador: Atribuídos a mim (padrão), Não atribuídos, Em espera, Em aberto, Fechadas, Todos (admin vê tudo do dispositivo; demais veem atribuídas a si ou sem atribuição). https://ajuda.clint.digital/pt-BR/articles/8156771-como-gerenciar-sua-caixa-de-entrada-do-whatsapp
- Ordenação: aguardando interação há mais tempo, criação mais/menos recente, última interação. Mesma URL.
- Filtros rápidos: Atribuídas a mim, Não atribuídas, Sem resposta, Lidas, Não lidas. Filtros de negócio: data de criação (ou mudança de status no dia), com/sem negócio, status aberto/ganho/perdido, dono, origens. Contatos: tags. Canais: canal/dispositivo. https://ajuda.clint.digital/pt-BR/articles/8156784-como-utilizar-os-filtros-no-whatsapp
- Ações em massa: Alterar Status, Atendente, Alterar Setor, Adicionar Tag (com Salvar); registradas na conversa, invisíveis ao contato. https://ajuda.clint.digital/pt-BR/articles/8178042-como-executar-acoes-em-massa-no-atendimento
- Transferência de setor: opções "Continuar no dispositivo atual" e "Iniciar em um novo dispositivo"; nota interna opcional. https://ajuda.clint.digital/pt-BR/articles/8770221-como-transferir-a-conversa-de-atendente-ou-setor-no-atendimento-de-whatsapp
- Troca de atendente exige permissão "troca de atendente" nas configurações do módulo. Mesma URL.
- Criação automática de negócio: condições "Igual a", "Começa com", "Contém", "Qualquer mensagem"; opção "Manter atendente de acordo com a distribuição de dono do negócio"; só primeira mensagem do contato; áudio, foto e vídeo não acionam; não cria se a empresa iniciou ou se já havia conversa; não cria com dispositivo desconectado. https://ajuda.clint.digital/pt-BR/articles/9015029-como-criar-negocios-automaticos-atraves-do-whatsapp-ou-instagram-na-clint
- Sincronização de conversas antigas: 30 minutos a 1 hora; depende do plano. https://ajuda.clint.digital/pt-BR/articles/8712577-como-conectar-um-novo-dispositivo-sincronizando-as-mensagens-antigas ; https://ajuda.clint.digital/pt-BR/articles/8156772-como-configurar-um-novo-canal-de-comunicacao
- Canais suportados: WhatsApp, WhatsApp Oficial, Instagram. https://ajuda.clint.digital/pt-BR/articles/8156772-como-configurar-um-novo-canal-de-comunicacao
- Excluir dispositivo apaga permanentemente as conversas dele. Mesma URL.
- Arquivar: digitar "arquivar" + "Sim"; desarquivar: "Mostrar arquivados" > "Desarquivar dispositivo" > digitar "desarquivar" + "Sim"; desarquivar só administrador; arquivar exige permissão de adicionar dispositivo; coluna "Dispositivo Principal" em Usuários e Permissões. URLs internas citadas: app.clint.digital/settings/users e app.clint.digital/chat/settings/channels/whatsapp. https://ajuda.clint.digital/pt-BR/articles/8688226-como-arquivar-um-dispositivo-e-manter-o-historico-na-clint
- URL de permissões de Instagram: app.clint.digital/chat/settings/channels/instagram. https://ajuda.clint.digital/pt-BR/articles/8711973-como-alterar-as-permissoes-de-usuario-no-instagram-no-atendimento-da-clint
- JID ex.: 5511999999999@s.whatsapp.net; LID ex.: abc123def456@lid; atualização interna de LID 100% concluída; suporte completo previsto para início de 2026; só API não oficial. https://ajuda.clint.digital/pt-BR/articles/12945864-o-que-sao-jid-e-lid-no-whatsapp-e-como-isso-impacta-sua-conta-da-clint
- Shadowban: aviso "WhatsApp optou por não entregar"; teste com 3 a 5 pessoas; descanso de 48h a 72h sem envio massivo. https://ajuda.clint.digital/pt-BR/articles/14820334-shadowban-no-whatsapp-o-que-e-e-como-evitar
- Banimento: aguardar pelo menos 24 horas após registrar o número antes de ler o QR Code; chip físico em aparelho 4G; Meta proibirá bots de uso geral na API a partir de 2026; "Account Quality" e "Request Review" no Business Manager. https://ajuda.clint.digital/pt-BR/articles/8160709-o-que-fazer-caso-seu-numero-de-whatsapp-seja-banido-e-como-evitar-novos-bloqueios
- Coexistência: Manychat beta; app WhatsApp Business 2.24.5 ou mais recente; histórico importável no Manychat de 1, 90 ou 180 dias; erro "Número de telefone não tem permissão para conectar". https://ajuda.clint.digital/pt-BR/articles/11327121-conexao-com-coexistencia-saiba-como-conectar-o-mesmo-dispositivo-do-whatsapp-business-na-manychat-e-na-clint
- Instagram: janela padrão Meta 24 horas; estendida para 7 dias pela Tag Human Agent (só mensagens manuais), contada da última interação do contato; temporizador com tempo restante; tarja "Aguardando resposta do contato"; resposta privada: uma única mensagem, um único bloco, até 7 dias após o comentário em post, anúncio ou reels; texto exibido ao cliente "clint.digital enviou uma mensagem para você sobre um comentário que você fez na postagem deles. Veja o Post". https://ajuda.clint.digital/pt-BR/articles/9917512-regras-de-mensagens-do-instagram
- Chaves do Instagram: "Receber comentários no chat" e "Receber menções no chat". https://ajuda.clint.digital/pt-BR/articles/12062792-a-clint-e-um-crm-com-ia-que-atende-instagram-direct-e-whatsapp-no-mesmo-lugar
- Planos: Basic/Pro/Max; usuários mínimos 1/3/5; Instagram ilimitado em todos; WhatsApp Oficial adicional por número/3 inclusos/ilimitado; agentes de IA 1/2/4; IA cobrada por consumo com teto diário e mensal; teste de 7 dias sem cartão; gatilhos de automação direct, story, menção, comentário; gatilho "Contato sem responder" (Instagram e WhatsApp Oficial). Mesma URL.
- Instagram destinatário principal: Configurações da Página > "Configurações avançadas de mensagens"; configuração no Instagram só pelo app do celular. https://ajuda.clint.digital/pt-BR/articles/9507461-como-tornar-a-clint-destinatario-principal-no-facebook-para-o-envio-de-mensagens-no-instagram
- Mescla de Instagram: bloqueada se ambos os contatos têm chat aberto; obrigatório manter o identificador do chat aberto se só um tiver. https://ajuda.clint.digital/pt-BR/articles/9827111-como-fazer-a-mescla-de-instagram
- Grupos: só canais por dispositivo; WhatsApp Oficial não; número conectado precisa ser admin do grupo; só contatos com telefone; solicitação por link com telefone oculto não aprovável pela Clint; recurso liberado via suporte; "Mencionar todos". https://ajuda.clint.digital/pt-BR/articles/18317873-como-usar-grupos-de-whatsapp-no-atendimento
- Chat Pop-Up: balão no canto inferior direito; setas seguem a ordem da pipeline (etapa e sequência); filtro do módulo herdado e não editável. https://ajuda.clint.digital/pt-BR/articles/12821896-chat-pop-up-o-que-e-e-como-funciona
- VOIP: R$ 0,30/min (Starter), R$ 0,25/min (Growth), R$ 0,22/min (Elite); só chamadas atendidas são cobradas; pagamento PIX ou cartão; aviso de saldo baixo. https://ajuda.clint.digital/pt-BR/articles/5062483-como-adicionar-saldo-para-ligar-dentro-da-plataforma-da-clint
- VOIP internacional: 27 países com preços de R$ 0,55 (EUA) a R$ 8,57 (Países Baixos); Bina Inteligente para Brasil, Colômbia e México; habilitação via suporte. https://ajuda.clint.digital/pt-BR/articles/9094948-como-ligar-para-o-exterior-pela-clint
- VOIP: latência ideal até 200ms; Chrome ou Edge; headset USB; speedtest.clint.digital. https://ajuda.clint.digital/pt-BR/articles/7282153-erro-nas-ligacoes
- App: erros "App não habilitado" e "Conta não encontrada"; login por e-mail, Apple ou Google; 2FA na descrição. https://ajuda.clint.digital/pt-BR/articles/15649345-como-fazer-login-no-app-da-clint
- App: WhatsApp Oficial exige template após 24h; avisos de dispositivo desconectado, conversa arquivada e janela de 24h encerrada. https://ajuda.clint.digital/pt-BR/articles/15649366-atendimentos-no-app-respondendo-conversas-pelo-celular
- App: permissões controlam abas Negócios, Atendimentos, Indicadores. https://ajuda.clint.digital/pt-BR/articles/15649348-conhecendo-o-app-da-clint-navegacao-e-tela-inicial
- Permissões citadas por nome ou descrição: conectar dispositivo (nome só em imagem); adicionar novo dispositivo (para arquivar); administrador (desarquivar; ver "Todos"); troca de atendente; gerenciar grupos; acesso por conta de Instagram; acesso a negócios, atendimentos, dashboards (app); "acesso mobile" por organização. URLs acima.

---

## C. Contradições e desatualizações

1. Nome e posição do menu: artigos antigos dizem "Atendimento na barra superior"; o artigo de 2026-12 diz "Conversas no menu lateral". Engrenagem descrita "no canto esquerdo" (respostas rápidas) e "no canto superior" (coexistência). https://ajuda.clint.digital/pt-BR/articles/12062792-a-clint-e-um-crm-com-ia-que-atende-instagram-direct-e-whatsapp-no-mesmo-lugar ; https://ajuda.clint.digital/pt-BR/articles/8307097-como-adicionar-respostas-rapidas-no-atendimento
2. Nome da tela de canais: "Dispositivo", "Dispositivos", "Canais", "Configuração de canais". Botões "Confirmar" (8156772, 11327121) vs "Continuar" (8712577) no mesmo fluxo.
3. Planos: VOIP cita Starter/Growth/Elite (2025-05); artigo de 2026-12 cita Basic/Pro/Max. Tarifas VOIP provavelmente desatualizadas. https://ajuda.clint.digital/pt-BR/articles/5062483-como-adicionar-saldo-para-ligar-dentro-da-plataforma-da-clint
4. "Os dois canais rodam pela API oficial" (12062792) vs oferta e documentação ativa de WhatsApp por QR Code (API não oficial), inclusive grupos (2026-11). A Clint mantém os dois modelos.
5. Áudio "somente formato OGG" vs lista de formatos de áudio com mp3, wav, m4a (mesmo artigo, de 2024-04). https://ajuda.clint.digital/pt-BR/articles/8499791-como-enviar-arquivos-no-novo-modulo-de-atendimento
6. "Apagar para todos" (8312304) vs "não é possível editar ou excluir mensagens enviadas pela API Oficial" (10592992): a primeira vale só para QR [I]. O app diz "edite ou copie mensagens" sem ressalva.
7. Mescla: 9402483 diz "basta colocar o mesmo número nos dois e mesclá-los"; 9827111 diz que contatos com chats abertos não podem ser mesclados sem alterar telefone/@ de um.
8. App: "cinco áreas principais" mas lista seis (Home, Negócios, Atendimentos, Indicadores, Perfil, Copiloto); o artigo do Copiloto diz que ele é acessado pelo botão "Clint IA" dentro do negócio. https://ajuda.clint.digital/pt-BR/articles/15649348-conhecendo-o-app-da-clint-navegacao-e-tela-inicial ; https://ajuda.clint.digital/pt-BR/articles/15649379-copiloto-o-assistente-de-ia-no-app-da-clint
9. App cita "WhatsApp, Instagram, SMS e outros canais" em Atendimentos; a configuração de canais lista só WhatsApp, WhatsApp Oficial e Instagram. https://ajuda.clint.digital/pt-BR/articles/15649366-atendimentos-no-app-respondendo-conversas-pelo-celular
10. Artigos do app publicados com notas internas: "falta colocar o link dos ajudas nos botões depois de publicados" e "(falta colocar o link do artigo após publicarmos)", com botões apontando para https://ajuda.clint.digital/pt-BR/ genérico.
11. Agendamento pelo celular via navegador (2025-09) é anterior ao app nativo (artigos de 2026-06 a 2026-08); o app não menciona agendamento.
12. LID: previsão "Início de 2026" num artigo de 2025-11; estado em 2026-12 não documentado.
13. 4891409 (2023-10) descreve envio redirecionando ao WhatsApp Web/App, comportamento anterior ao Módulo de Atendimento.
14. 8688069 (2023-12) e 9402483 (2024-06) com capturas antigas; 9507461 (2024-06) com telas do Facebook que mudam com frequência.
15. Relógio: o mesmo ícone de relógio aparece para "Em espera" (linha do nome) e para "Agendamento" (compositor e canto superior direito). Possível ambiguidade de interface ou de redação.
16. Chat Pop-Up permite "Transferir" e "Encerrar" com nome diferente do módulo ("Fechar conversa").
17. Coexistência: diz que histórico do WhatsApp Business não é transferido para a Clint, mas o passo de conexão à Clint oferece sincronizar mensagens antigas.
18. Republicação em lote (2026-09-16) dá aparência de atualização a artigos com conteúdo e vídeos de 2023.
19. Filtros: artigo 8178042 aponta para slug antigo "8156784-como-filtrar-por-conversas-no-whatsapp", hoje "como-utilizar-os-filtros-no-whatsapp"; nomes de títulos mudaram.
20. Instagram 7 dias: 9917512 diz que a janela de 24h "deve ser aberta após a resposta do contato"; 12062792 diz "a janela conta a partir da última mensagem do contato". Coerentes, mas redação diferente.

---

## D. Lacunas (exigem conta autenticada)

- Nome exato e lista completa das permissões de usuário do Atendimento (a de conectar dispositivo só aparece em imagem).
- Quantidade de dispositivos WhatsApp não oficial por plano; quais planos sincronizam mensagens antigas e com que profundidade.
- Como a Clint detecta e avisa queda de conexão do QR Code (além do aviso "dispositivo desconectado" no app); se há reconexão automática, alerta por e-mail ou push.
- Regras de distribuição automática de conversas (rodízio, por carga, por setor); só aparece "Manter atendente de acordo com a distribuição de dono do negócio".
- Fila de espera, limite de conversas simultâneas por atendente, SLA, tempo de primeira resposta, encerramento automático por inatividade.
- Se respostas rápidas aceitam variáveis e quais variáveis existem no chat.
- Gestão de templates do WhatsApp Oficial (criação, aprovação, categorias, custo) não está neste grupo.
- Comportamento da mensagem agendada se o contato responder antes, se o dispositivo cair ou se a janela de 24h/7 dias estiver fechada; registro de falha.
- Estados de entrega exibidos (enviado, entregue, lido, erro) e tratamento de erro de envio além de "WhatsApp optou por não entregar".
- Menções a colegas (@usuário) em notas internas; notificação ao mencionado.
- Interação IA x humano na mesma conversa: como pausar o agente, como ver que a IA respondeu, devolução para a IA.
- Retenção e consentimento das gravações de ligação; gravação no app.
- Lista exata das ações nos três pontinhos do app; paridade de notas, agendamentos, espera, fixar, grupos no app.
- Se "Marcar como não lida" é por usuário ou global.
- Situação atual do suporte a LID puro.
- Critérios para liberar o app mobile e o recurso de Grupos por organização.

---

## F. Central de atendimento (visão por tema)

**F.1 WhatsApp não oficial (QR Code): conexão, riscos, quedas, JID/LID**
- Conexão: dispositivo com nome interno e setor, opções de sincronizar antigas e habilitar para todo o setor, leitura de QR Code no celular. [C] https://ajuda.clint.digital/pt-BR/articles/8156772-como-configurar-um-novo-canal-de-comunicacao ; https://ajuda.clint.digital/pt-BR/articles/8712577-como-conectar-um-novo-dispositivo-sincronizando-as-mensagens-antigas
- O celular precisa ficar online para mensagens serem cifradas e entregues ("Aguardando essa mensagem..."). [C] https://ajuda.clint.digital/pt-BR/articles/8612839-o-que-significa-a-frase-aguardando-essa-mensagem-isso-pode-demorar-um-pouco
- Riscos: shadowban (aviso "WhatsApp optou por não entregar"), banimento, "pode parar de funcionar a qualquer momento, sem suporte oficial". [C] https://ajuda.clint.digital/pt-BR/articles/14820334-shadowban-no-whatsapp-o-que-e-e-como-evitar ; https://ajuda.clint.digital/pt-BR/articles/8160709-o-que-fazer-caso-seu-numero-de-whatsapp-seja-banido-e-como-evitar-novos-bloqueios
- Quedas: dispositivo desconectado não cria negócio automático [C] (https://ajuda.clint.digital/pt-BR/articles/9015029-como-criar-negocios-automaticos-atraves-do-whatsapp-ou-instagram-na-clint); app mostra aviso de dispositivo desconectado no topo da conversa [C] (https://ajuda.clint.digital/pt-BR/articles/15649366-atendimentos-no-app-respondendo-conversas-pelo-celular); "Desconectar" manual [C] (8156772). Reconexão automática e alerta de queda: não documentados.
- JID/LID: contatos que chegam só com LID podem não aparecer ou sincronizar incompletos; risco de duplicidade; suporte completo previsto para início de 2026. [C] https://ajuda.clint.digital/pt-BR/articles/12945864-o-que-sao-jid-e-lid-no-whatsapp-e-como-isso-impacta-sua-conta-da-clint
- Só o QR suporta grupos, edição e exclusão de mensagens. [C] https://ajuda.clint.digital/pt-BR/articles/18317873-como-usar-grupos-de-whatsapp-no-atendimento ; https://ajuda.clint.digital/pt-BR/articles/10592992-como-editar-uma-mensagem-no-modulo-de-atendimento
- Lição para o Studio Gestão [I]: tratar o canal QR como instável por natureza: estado de conexão visível, alerta ativo de queda, fila de reenvio, chave de contato independente do telefone, e usar API oficial para lembretes automáticos de agenda.

**F.2 Instagram Direct**
- Directs, respostas a stories, comentários e menções viram conversas; incluso e ilimitado em todos os planos. [C] https://ajuda.clint.digital/pt-BR/articles/12062792-a-clint-e-um-crm-com-ia-que-atende-instagram-direct-e-whatsapp-no-mesmo-lugar
- Janela de 7 dias com Human Agent; resposta privada única em até 7 dias do comentário. [C] https://ajuda.clint.digital/pt-BR/articles/9917512-regras-de-mensagens-do-instagram
- Ativação de comentários/menções por conta. [C] https://ajuda.clint.digital/pt-BR/articles/10371831-como-ativar-o-recebimento-de-comentarios-e-mencoes-do-instagram-na-clint
- Conflito com Manychat resolvido pelo destinatário principal. [C] https://ajuda.clint.digital/pt-BR/articles/9507461-como-tornar-a-clint-destinatario-principal-no-facebook-para-o-envio-de-mensagens-no-instagram
- Permissão por conta e mescla por @. [C] https://ajuda.clint.digital/pt-BR/articles/8711973-como-alterar-as-permissoes-de-usuario-no-instagram-no-atendimento-da-clint ; https://ajuda.clint.digital/pt-BR/articles/9827111-como-fazer-a-mescla-de-instagram

**F.3 Histórico de conversas**
- Histórico por contato na caixa; busca por conteúdo. [C] https://ajuda.clint.digital/pt-BR/articles/8156771-como-gerenciar-sua-caixa-de-entrada-do-whatsapp
- Aba Histórico ao lado do chat com todas as interações (checkout, integrações, voz, SMS, ligações). [C] https://ajuda.clint.digital/pt-BR/articles/8308454-como-editar-atualizar-negocios-pelo-whatsapp ; https://ajuda.clint.digital/pt-BR/articles/8341921-conheca-o-modulo-de-atendimento-do-seu-crm-favorito
- Ações internas (espera, transferência, massa, fechamento) registradas na conversa, invisíveis ao cliente. [C] https://ajuda.clint.digital/pt-BR/articles/8178042-como-executar-acoes-em-massa-no-atendimento ; https://ajuda.clint.digital/pt-BR/articles/8308850-como-colocar-uma-conversa-em-espera-no-whatsapp
- Conversas de outro dispositivo em "Conversas" na coluna direita. [C] https://ajuda.clint.digital/pt-BR/articles/8770221-como-transferir-a-conversa-de-atendente-ou-setor-no-atendimento-de-whatsapp
- Preservação: arquivar dispositivo mantém; excluir apaga; excluir grupo do Atendimento mantém histórico. [C] https://ajuda.clint.digital/pt-BR/articles/8688226-como-arquivar-um-dispositivo-e-manter-o-historico-na-clint ; https://ajuda.clint.digital/pt-BR/articles/8156772-como-configurar-um-novo-canal-de-comunicacao ; https://ajuda.clint.digital/pt-BR/articles/18317873-como-usar-grupos-de-whatsapp-no-atendimento

**F.4 Mensagens programadas**
- Web: relógio > blocos (delay 3s, mídia, respostas rápidas, variáveis) > data/hora; gestão no chat ou em engrenagem > "Mensagens agendadas". [C] https://ajuda.clint.digital/pt-BR/articles/8307490-como-fazer-um-agendamento-de-mensagem-de-whatsapp
- Mobile web: 8 passos. [C] https://ajuda.clint.digital/pt-BR/articles/12292656-como-fazer-um-agendamento-de-mensagem-de-whatsapp-ou-instagram-pela-versao-mobile
- Chat Pop-Up: agendar e ver "Mensagens agendadas". [C] https://ajuda.clint.digital/pt-BR/articles/12821896-chat-pop-up-o-que-e-e-como-funciona
- Lacuna: comportamento em falha ou com resposta do contato.

**F.5 Respostas rápidas**
- Criadas em configurações ou no chat ("+ Nova resposta"); atalho; canal; compartilhamento; áudio até 16MB; ícone de coração. [C] https://ajuda.clint.digital/pt-BR/articles/8307097-como-adicionar-respostas-rapidas-no-atendimento
- Usáveis em agendamento, pop-up e app. [C] (8307490, 12821896, 15649366)

**F.6 Templates**
- App: "template de WhatsApp Oficial" pré-aprovado pela Meta obrigatório após 24h. [C] https://ajuda.clint.digital/pt-BR/articles/15649366-atendimentos-no-app-respondendo-conversas-pelo-celular
- O artigo de assinatura chama respostas rápidas de "templates de mensagens" (link com slug "crie-e-gerencie-seus-templates-de-mensagens" que leva às respostas rápidas). [C] https://ajuda.clint.digital/pt-BR/articles/8307050-como-configurar-uma-assinatura-em-todas-mensagens-utilizadas
- Atividades com mensagem e variáveis funcionam como modelos de abordagem. [C] https://ajuda.clint.digital/pt-BR/articles/4891409-como-enviar-whatsapp-na-clint
- Gestão de templates oficiais: fora deste grupo.

**F.7 Notificações**
- App: push por dispositivo/canal, "Buscar dispositivo", "marcar/desmarcar todos", central com avisos de chat e negócio. [C] https://ajuda.clint.digital/pt-BR/articles/15649384-notificacoes-no-app-push-e-central-de-notificacoes
- Web: bolinha azul de não lida, aviso de saldo VOIP baixo, menções/comentários do Instagram identificados no chat. [C] https://ajuda.clint.digital/pt-BR/articles/8688069-como-marcar-uma-conversa-como-nao-lida ; https://ajuda.clint.digital/pt-BR/articles/5062483-como-adicionar-saldo-para-ligar-dentro-da-plataforma-da-clint ; https://ajuda.clint.digital/pt-BR/articles/10371831-como-ativar-o-recebimento-de-comentarios-e-mencoes-do-instagram-na-clint
- Notificação de navegador (desktop) não documentada.

**F.8 Transferência de atendimento**
- Atendente: 2 passos, exige permissão, registrada. [C] https://ajuda.clint.digital/pt-BR/articles/8308929-como-trocar-de-atendente-no-whatsapp
- Setor: nota interna opcional, manter dispositivo ou iniciar em novo. [C] https://ajuda.clint.digital/pt-BR/articles/8770221-como-transferir-a-conversa-de-atendente-ou-setor-no-atendimento-de-whatsapp
- Em massa. [C] https://ajuda.clint.digital/pt-BR/articles/8178042-como-executar-acoes-em-massa-no-atendimento
- Pop-up e app também transferem. [C] https://ajuda.clint.digital/pt-BR/articles/12821896-chat-pop-up-o-que-e-e-como-funciona ; https://ajuda.clint.digital/pt-BR/articles/15649366-atendimentos-no-app-respondendo-conversas-pelo-celular
- IA transfere ao atendente com contexto. [C] https://ajuda.clint.digital/pt-BR/articles/12062792-a-clint-e-um-crm-com-ia-que-atende-instagram-direct-e-whatsapp-no-mesmo-lugar

**F.9 Atendimento simultâneo e filas**
- Vários atendentes por dispositivo, organizados em setores; "habilitar dispositivo para todos os usuários do setor"; assinatura para diferenciar quem responde. [C] https://ajuda.clint.digital/pt-BR/articles/8306932-como-configurar-os-setores-de-atendimento-no-whatsapp ; https://ajuda.clint.digital/pt-BR/articles/8307050-como-configurar-uma-assinatura-em-todas-mensagens-utilizadas
- Fila de fato: lista "Não atribuídos" + ordenação "aguardando interação há mais tempo". [C/I] https://ajuda.clint.digital/pt-BR/articles/8156771-como-gerenciar-sua-caixa-de-entrada-do-whatsapp
- Distribuição: só "Manter atendente de acordo com a distribuição de dono do negócio" na criação automática. [C] https://ajuda.clint.digital/pt-BR/articles/9015029-como-criar-negocios-automaticos-atraves-do-whatsapp-ou-instagram-na-clint
- Pop-up com setas para alternar entre atendimentos abertos na ordem da pipeline. [C] https://ajuda.clint.digital/pt-BR/articles/12821896-chat-pop-up-o-que-e-e-como-funciona
- Limite de conversas por atendente, rodízio, SLA: não documentados.

**F.10 Controle de conversas não respondidas**
- Filtro "Sem resposta"; "Não lidas"; marcar como não lida; ordenação por espera. [C] https://ajuda.clint.digital/pt-BR/articles/8156784-como-utilizar-os-filtros-no-whatsapp ; https://ajuda.clint.digital/pt-BR/articles/8688069-como-marcar-uma-conversa-como-nao-lida
- Automação "Contato sem responder" (Instagram e WhatsApp Oficial). [C] https://ajuda.clint.digital/pt-BR/articles/12062792-a-clint-e-um-crm-com-ia-que-atende-instagram-direct-e-whatsapp-no-mesmo-lugar
- Temporizador da janela de 7 dias no Instagram. [C] https://ajuda.clint.digital/pt-BR/articles/9917512-regras-de-mensagens-do-instagram

**F.11 Comunicação interna entre vendedores (notas, menções)**
- Notas internas com autor, não editáveis, invisíveis ao cliente. [C] https://ajuda.clint.digital/pt-BR/articles/9072450-notas-no-whatsapp-ou-instagram-como-ter-anotacoes-nas-conversas
- Nota na transferência de setor. [C] https://ajuda.clint.digital/pt-BR/articles/8770221-como-transferir-a-conversa-de-atendente-ou-setor-no-atendimento-de-whatsapp
- "Copiar o link da conversa" para compartilhar com outros atendentes. [C] https://ajuda.clint.digital/pt-BR/articles/12821896-chat-pop-up-o-que-e-e-como-funciona
- Mensagem fixada visível a todos os participantes do atendimento. [C] https://ajuda.clint.digital/pt-BR/articles/15809968-como-fixar-uma-mensagem-no-atendimento
- Menções (@) documentadas só para participantes de grupo de WhatsApp (externas), não para colegas em notas. [C] https://ajuda.clint.digital/pt-BR/articles/18317873-como-usar-grupos-de-whatsapp-no-atendimento

**F.12 Atendimento humano e por IA na mesma conversa**
- Agentes de IA respondem primeiro e passam ao atendente com histórico, sem o cliente repetir. [C] https://ajuda.clint.digital/pt-BR/articles/12062792-a-clint-e-um-crm-com-ia-que-atende-instagram-direct-e-whatsapp-no-mesmo-lugar
- Tag Human Agent aplicada automaticamente só às mensagens manuais, o que implica distinção técnica entre envio humano e automático. [C/I] https://ajuda.clint.digital/pt-BR/articles/9917512-regras-de-mensagens-do-instagram
- Manychat + Clint no mesmo número (automação externa + humano). [C] https://ajuda.clint.digital/pt-BR/articles/11327121-conexao-com-coexistencia-saiba-como-conectar-o-mesmo-dispositivo-do-whatsapp-business-na-manychat-e-na-clint
- Copiloto (IA de apoio ao vendedor, não responde ao cliente). [C] https://ajuda.clint.digital/pt-BR/articles/15649379-copiloto-o-assistente-de-ia-no-app-da-clint
- Como pausar/retomar a IA na conversa: não documentado neste grupo.

**F.13 Tratamento de falhas de envio**
- "WhatsApp optou por não entregar" (shadowban). [C] https://ajuda.clint.digital/pt-BR/articles/14820334-shadowban-no-whatsapp-o-que-e-e-como-evitar
- "Aguardando essa mensagem. Isso pode demorar um pouco." (criptografia). [C] https://ajuda.clint.digital/pt-BR/articles/8612839-o-que-significa-a-frase-aguardando-essa-mensagem-isso-pode-demorar-um-pouco
- Avisos no app: dispositivo desconectado, conversa arquivada, janela de 24h encerrada. [C] https://ajuda.clint.digital/pt-BR/articles/15649366-atendimentos-no-app-respondendo-conversas-pelo-celular
- Instagram: envio bloqueado com janela fechada; tarja "Aguardando resposta do contato". [C] https://ajuda.clint.digital/pt-BR/articles/9917512-regras-de-mensagens-do-instagram
- Limites de tamanho de arquivo. [C] https://ajuda.clint.digital/pt-BR/articles/8499791-como-enviar-arquivos-no-novo-modulo-de-atendimento
- Grupo: aviso quando o número não é admin e a alteração não é aplicada. [C] https://ajuda.clint.digital/pt-BR/articles/18317873-como-usar-grupos-de-whatsapp-no-atendimento
- Reenvio automático ou botão "tentar novamente": não documentado.

**F.14 Chat Pop-Up**
- Todas as funções detalhadas em ATD-040. https://ajuda.clint.digital/pt-BR/articles/12821896-chat-pop-up-o-que-e-e-como-funciona

**F.15 VOIP (ligações, gravação, custo)**
- Ligações pelo navegador e pelo app, registradas no negócio; script na tela (app). [C] https://ajuda.clint.digital/pt-BR/articles/15649370-como-fazer-ligacoes-pelo-app-da-clint
- Gravação no histórico do lead, download e velocidade. [C] https://ajuda.clint.digital/pt-BR/articles/4895400-como-ouvir-gravacoes-das-ligacoes
- Custo: pré-pago, R$ 0,22 a R$ 0,30/min conforme plano antigo; só chamadas atendidas; internacional R$ 0,55 a R$ 8,57; Bina Inteligente BR/CO/MX. [C] https://ajuda.clint.digital/pt-BR/articles/5062483-como-adicionar-saldo-para-ligar-dentro-da-plataforma-da-clint ; https://ajuda.clint.digital/pt-BR/articles/9094948-como-ligar-para-o-exterior-pela-clint
- Requisitos técnicos e problemas comuns. [C] https://ajuda.clint.digital/pt-BR/articles/7282153-erro-nas-ligacoes

**F.16 Aplicativo mobile: o que existe e o que falta em relação à web**
- Existe [C]: login (e-mail, Apple, Google, 2FA), Home com recentes, Negócios (Kanban, mover, filtrar, criar), detalhe com 7 abas, atividades, ligação VoIP com script, e-mail com rascunho automático, Atendimentos (filtros por status, busca, nova conversa, templates oficiais, respostas rápidas, responder, reagir, editar, copiar, transferir, encerrar), Indicadores com filtros, Copiloto, push e central de notificações. URLs: 15649345, 15649348, 15649356, 15649362, 15649366, 15649370, 15649374, 15649375, 15649379, 15649384 (https://ajuda.clint.digital/pt-BR/articles/<id>).
- Não citado no app (pode existir sem documentação) [C pela ausência; NV quanto à existência]: notas internas na conversa, agendamento de mensagem (só via navegador mobile, 12292656), colocar em espera, fixar mensagem, ações em massa, grupos de WhatsApp, assinatura, configurações de canais/dispositivos (QR Code), criação automática de negócios, setores, respostas rápidas (criação), gravações de ligações, adicionar saldo VOIP, criação/edição de dashboards, automações, comentários/menções do Instagram, filtros de negócio/contato/canal na caixa (só "por status" citado), mescla de contatos.
- Restrição: acesso mobile precisa ser habilitado por organização. [C] https://ajuda.clint.digital/pt-BR/articles/15649345-como-fazer-login-no-app-da-clint

---

## G. Estrutura de telas e UX observável

**Menus principais (web)**: barra superior com "Atendimento" (artigos até 2026-09) ou menu lateral "Conversas" (2026-12); módulo de contatos na barra superior; "Conta" no canto superior direito (painel do usuário com "Informações Pessoais" e "Telefonia"). [C]

**Configurações do Atendimento (engrenagem)**: "Dispositivo/Dispositivos" com "Configuração de canais" (WhatsApp Oficial, WhatsApp, Instagram); "Canais" > WhatsApp com abas "Setores" e "Usuários e Permissões" (coluna "Dispositivo Principal"); por dispositivo: "Criação de negócio"; por conta Instagram: chaves de comentários/menções e "Usuários e permissões"; "Respostas rápidas"; "Mensagens agendadas"; cartão "Grupos" (abas "Selecionar existente" e "Criar grupo"); "Mostrar arquivados". [C]

**Lista de conversas**: status/abas Atribuídos a mim, Não atribuídos, Em espera, Em aberto, Fechadas, Todos; filtros rápidos Atribuídas a mim, Não atribuídas, Sem resposta, Lidas, Não lidas; grupos de filtro Conversas, Negócios, Contatos, Canais; ordenação; pesquisa com lupa; botão "Mais" > "Selecionar" (massa); ícone de ações rápidas > "Nova conversa"; setinha no item > "Marcar como não lida"; bolinha azul. [C]

**Cabeçalho do chat**: nome do contato; atendente atual (clicável); ícone de setor; relógio (em espera); check (fechar); relógio no canto superior direito (agendadas); mensagem fixada com X; temporizador de janela (Instagram). [C]

**Compositor**: emoji/GIF, clipe, câmera, microfone, coração (respostas rápidas), assinatura, ícone de nota, relógio (agendar). Sobre a mensagem: reação, seta com Responder, Apagar (para todos/para mim), Editar, Fixar/Desafixar mensagem. [C]

**Coluna direita**: Ações rápidas, Negócio selecionado, Contato, Negócio, Notas, Histórico, Conversas (outros dispositivos). [C]

**Chat Pop-Up**: balão no canto inferior direito; lista com filtros por status; três pontos (Abrir no módulo, Iniciar nova conversa, Copiar link, Marcar como não lida, Mensagens agendadas); maleta (negócios); setas de próximo/anterior. [C]

**App**: abas Home, Negócios, Atendimentos, Indicadores, Perfil, Copiloto; detalhe do negócio com abas Atividades, Contato, Empresa, Negócio, Notas, Arquivos, Histórico; botões Mover, V (status), Ligar, E-mail, Clint IA, + Criar atividade, Enviar arquivo, Nova conversa, Personalizado, Buscar dashboard, Preferências de notificações. [C]

**Quantidade de passos (conforme os artigos)**:
| Tarefa | Passos | Fonte |
|---|---|---|
| Conectar WhatsApp por QR | ~8 cliques + leitura do QR | 8156772 |
| Conectar Instagram | 4 | 12062792 |
| Ativar comentários/menções do Instagram | 7 | 10371831 |
| Criar setor | 3 a 4 | 8306932 |
| Criar resposta rápida | 7 | 8307097 |
| Usar resposta rápida | 2 | 8307097 |
| Configurar assinatura | 5 (+1 no chat) | 8307050 |
| Agendar mensagem (web) | 4 a 5 | 8307490 |
| Agendar mensagem (navegador do celular) | 8 | 12292656 |
| Trocar atendente | 2 | 8770221 |
| Transferir setor | 3 | 8770221 |
| Colocar em espera / fechar / reabrir | 1 | 8308850, 8312159 |
| Marcar como não lida | 2 | 8688069 |
| Fixar mensagem | 3 | 15809968 |
| Criar nota interna | 3 | 9072450 |
| Editar mensagem | 3 (até 15 min) | 10592992 |
| Ação em massa | 5 a 6 | 8178042 |
| Nova conversa | 3 | 8307821 |
| Arquivar dispositivo | 3 a 4 | 8688226 |
| Ativar criação automática de negócio | 5 | 9015029 |
| Ativar grupo existente / criar grupo | 4 / 4 a 5 | 18317873 |
| Mesclar contatos do Instagram | 4 | 9827111 |
| Adicionar saldo VOIP | 4 a 5 | 5062483 |
| Ouvir gravação | 2 a 3 | 4895400 |
| App: mover negócio / filtrar / criar | 2 / 2 / 3 | 15649356 |
| App: criar atividade | 4 | 15649362 |
| App: ligar | 3 | 15649370 |
| App: enviar e-mail | 5 | 15649374 |
| App: filtrar dashboard | 3 | 15649375 |
| App: configurar notificações | 3 a 5 | 15649384 |

Padrões de UX observáveis [I]: ações destrutivas com confirmação por digitação ("arquivar", "desarquivar"); ações de estado em um clique (espera, fechar); tudo registrado no histórico interno; configurações concentradas na engrenagem do módulo; filtros do módulo propagados ao pop-up; app com ações por botão em vez de arrastar.

---

## E. Linhas CSV

```csv
id,modulo,funcionalidade,objetivo,status_evidencia,plano_ou_restricao,fonte_url,atualizado_em,aplicacao_studio_gestao,complexidade,confianca
ATD-001,Atendimento,Caixa de entrada unificada e gerenciador de conversas,"Centralizar WhatsApp e Instagram com status, ordenação e busca",Confirmada por documentação oficial,"Aba Todos completa só para admin",https://ajuda.clint.digital/pt-BR/articles/8156771-como-gerenciar-sua-caixa-de-entrada-do-whatsapp,2026-09-16,"Caixa única para noivas, madrinhas, cursos e mentorias",alta,alta
ATD-002,Atendimento,Filtros da caixa de entrada,"Segmentar por conversa, negócio, contato e canal",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/8156784-como-utilizar-os-filtros-no-whatsapp,2026-09-16,"Filtro Sem resposta e por origem Noivas/Cursos",média,alta
ATD-003,Atendimento,Conexão WhatsApp não oficial por QR Code,Conectar número via QR como dispositivo,Confirmada por documentação oficial,"Permissão de conectar dispositivo; risco de banimento",https://ajuda.clint.digital/pt-BR/articles/8156772-como-configurar-um-novo-canal-de-comunicacao,2026-09-16,Conectar número do estúdio e das profissionais por setor,alta,alta
ATD-004,Atendimento,Sincronização de mensagens antigas,Importar histórico do aparelho,Confirmada por documentação oficial,"Depende do plano; 30 min a 1 h",https://ajuda.clint.digital/pt-BR/articles/8712577-como-conectar-um-novo-dispositivo-sincronizando-as-mensagens-antigas,2026-07-31,Importar conversas de noivas em negociação,alta,média
ATD-005,Atendimento,Editar desconectar e excluir dispositivo,Gerir dispositivos conectados,Confirmada por documentação oficial,Excluir apaga conversas permanentemente,https://ajuda.clint.digital/pt-BR/articles/8156772-como-configurar-um-novo-canal-de-comunicacao,2026-09-16,Preferir arquivar quando profissional sai,baixa,alta
ATD-006,Atendimento,Arquivar e desarquivar dispositivo,Manter histórico com dispositivo desconectado,Confirmada por documentação oficial,"Arquivar: permissão de dispositivo; desarquivar: admin",https://ajuda.clint.digital/pt-BR/articles/8688226-como-arquivar-um-dispositivo-e-manter-o-historico-na-clint,2025-09-29,Guardar conversas de maquiadora desligada,baixa,alta
ATD-007,Atendimento,Coexistência WhatsApp Business Manychat Clint,Mesmo número em automação externa e CRM,Confirmada por documentação oficial,"Beta; app 2.24.5+; conta Business com atividade prévia",https://ajuda.clint.digital/pt-BR/articles/11327121-conexao-com-coexistencia-saiba-como-conectar-o-mesmo-dispositivo-do-whatsapp-business-na-manychat-e-na-clint,2025-05-09,Referência para robô de captação de cursos,alta,média
ATD-008,Atendimento,Tratamento de JID e LID,Identificar contatos que chegam só com LID,Confirmada por documentação oficial,"Só API não oficial; suporte completo previsto início 2026",https://ajuda.clint.digital/pt-BR/articles/12945864-o-que-sao-jid-e-lid-no-whatsapp-e-como-isso-impacta-sua-conta-da-clint,2025-11-28,Contato com vários identificadores e não só telefone,alta,média
ATD-009,Atendimento,Aviso de shadowban,Sinalizar mensagem não entregue pelo WhatsApp,Confirmada por documentação oficial,Canal QR,https://ajuda.clint.digital/pt-BR/articles/14820334-shadowban-no-whatsapp-o-que-e-e-como-evitar,2026-04-29,Alerta quando lembrete de prova não for entregue,média,alta
ATD-010,Atendimento,Orientação sobre banimento,Prevenir e recuperar número banido,Confirmada por documentação oficial,"Aguardar 24 h antes do QR; sem garantia de recuperação",https://ajuda.clint.digital/pt-BR/articles/8160709-o-que-fazer-caso-seu-numero-de-whatsapp-seja-banido-e-como-evitar-novos-bloqueios,2025-11-18,Checklist de implantação e política de disparos,baixa,alta
ATD-011,Atendimento,Aviso Aguardando essa mensagem,Explicar mensagem pendente de criptografia,Confirmada por documentação oficial,Celular online,https://ajuda.clint.digital/pt-BR/articles/8612839-o-que-significa-a-frase-aguardando-essa-mensagem-isso-pode-demorar-um-pouco,2026-01-28,Texto explicativo de estado de mensagem,baixa,alta
ATD-012,Atendimento,Canal Instagram Direct,"Directs, stories, comentários e menções na caixa única",Confirmada por documentação oficial,"Incluso e ilimitado em Basic, Pro e Max",https://ajuda.clint.digital/pt-BR/articles/12062792-a-clint-e-um-crm-com-ia-que-atende-instagram-direct-e-whatsapp-no-mesmo-lugar,2026-12-07,Principal canal de entrada de noivas e alunas,alta,alta
ATD-013,Atendimento,Comentários e menções do Instagram no chat,Transformar comentários e menções em conversas,Confirmada por documentação oficial,Ativação por conta,https://ajuda.clint.digital/pt-BR/articles/10371831-como-ativar-o-recebimento-de-comentarios-e-mencoes-do-instagram-na-clint,2025-01-10,Comentário em post de noiva vira lead,média,alta
ATD-014,Atendimento,Janela de 7 dias e Respostas Privadas,Aplicar regras da Meta com temporizador,Confirmada por documentação oficial,"7 dias só para mensagens humanas; 1 resposta privada por comentário",https://ajuda.clint.digital/pt-BR/articles/9917512-regras-de-mensagens-do-instagram,2026-01-28,Contador de janela na conversa da noiva,média,alta
ATD-015,Atendimento,Destinatário principal no Facebook,Dar controle das DMs à Clint,Confirmada por documentação oficial,Configuração no Instagram só pelo app do celular,https://ajuda.clint.digital/pt-BR/articles/9507461-como-tornar-a-clint-destinatario-principal-no-facebook-para-o-envio-de-mensagens-no-instagram,2024-06-21,Guia de implantação do Instagram,baixa,média
ATD-016,Atendimento,Permissões por conta de Instagram,Restringir acesso por conta,Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/8711973-como-alterar-as-permissoes-de-usuario-no-instagram-no-atendimento-da-clint,2024-09-11,Perfil da escola visível só para equipe de cursos,baixa,alta
ATD-017,Contatos,Mescla de contatos do Instagram,Unificar contatos com mesmo @,Confirmada por documentação oficial,Bloqueada se ambos têm chat aberto,https://ajuda.clint.digital/pt-BR/articles/9827111-como-fazer-a-mescla-de-instagram,2024-09-11,Unificar noiva que veio do Instagram e passou WhatsApp,média,alta
ATD-018,Atendimento,Conversas duplicadas no WhatsApp,Diferenciar multi-dispositivo de contato duplicado,Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/9402483-conversas-duplicadas-no-whatsapp,2024-06-10,Chave conversa = contato + canal + número,média,alta
ATD-019,Atendimento,Setores de atendimento,Separar áreas de atendimento,Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/8306932-como-configurar-os-setores-de-atendimento-no-whatsapp,2026-09-16,"Setores Noivas, Social, Cursos, Financeiro",baixa,alta
ATD-020,Atendimento,Troca de atendente,Repassar conversa com registro,Confirmada por documentação oficial,Permissão de troca de atendente,https://ajuda.clint.digital/pt-BR/articles/8770221-como-transferir-a-conversa-de-atendente-ou-setor-no-atendimento-de-whatsapp,2024-10-11,Recepção passa noiva para maquiadora,baixa,alta
ATD-021,Atendimento,Transferência de setor com nota,Mover entre setores mantendo contexto,Confirmada por documentação oficial,Novo dispositivo inicia conversa em branco,https://ajuda.clint.digital/pt-BR/articles/8770221-como-transferir-a-conversa-de-atendente-ou-setor-no-atendimento-de-whatsapp,2024-10-11,Noiva fechada vai para pós-venda com nota,média,alta
ATD-022,Atendimento,Ações em massa,"Alterar status, atendente, setor e tags em lote",Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/8178042-como-executar-acoes-em-massa-no-atendimento,2026-09-16,Redistribuir conversas em férias de profissional,baixa,alta
ATD-023,Atendimento,Conversa em espera,Marcar conversas aguardando terceiros,Confirmada por documentação oficial,Remoção só manual,https://ajuda.clint.digital/pt-BR/articles/8308850-como-colocar-uma-conversa-em-espera-no-whatsapp,2026-09-16,Aguardando confirmação de data da noiva,baixa,alta
ATD-024,Atendimento,Fechar e reabrir conversa,Limpar caixa de entrada,Confirmada por documentação oficial,Envio de mensagem reabre,https://ajuda.clint.digital/pt-BR/articles/8312159-como-fechar-uma-conversa-no-whatsapp,2026-09-16,Encerrar após o casamento,baixa,alta
ATD-025,Atendimento,Marcar como não lida,Lembrar de voltar à conversa,Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/8688069-como-marcar-uma-conversa-como-nao-lida,2023-12-08,Voltar à referência de maquiagem enviada,baixa,alta
ATD-026,Atendimento,Nova conversa,Iniciar conversa com contato existente ou novo,Confirmada por documentação oficial,Template após 24h no WhatsApp Oficial,https://ajuda.clint.digital/pt-BR/articles/8307821-como-abrir-uma-nova-conversa-no-whatsapp,2026-09-16,Contatar madrinha indicada,baixa,alta
ATD-027,Atendimento,Alterar dispositivo de envio,Escolher número de saída,Confirmada por documentação oficial,Dispositivo Principal por usuário,https://ajuda.clint.digital/pt-BR/articles/8312240-como-alterar-o-dispositivo-para-enviar-mensagem,2026-09-16,Lembretes pelo número do estúdio,baixa,alta
ATD-028,Atendimento,Compositor e ações sobre mensagens,"Mídia, reação, responder, apagar",Confirmada por documentação oficial,Sem envio de figurinhas,https://ajuda.clint.digital/pt-BR/articles/8312304-conheca-os-icones-rapidos-para-enviar-mensagens,2026-09-16,"Enviar áudio, portfólio e contrato",média,alta
ATD-029,Atendimento,Envio de arquivos,Compartilhar arquivos com limites,Confirmada por documentação oficial,"Áudio 16MB OGG, doc 1000MB, imagem 5MB, vídeo 16MB, sticker 100KB",https://ajuda.clint.digital/pt-BR/articles/8499791-como-enviar-arquivos-no-novo-modulo-de-atendimento,2024-04-15,Validar tamanho de vídeos de antes e depois,baixa,média
ATD-030,Atendimento,Editar mensagem enviada,Corrigir mensagem,Confirmada por documentação oficial,"15 minutos; indisponível na API oficial",https://ajuda.clint.digital/pt-BR/articles/10592992-como-editar-uma-mensagem-no-modulo-de-atendimento,2025-11-21,Corrigir valor de pacote,baixa,alta
ATD-031,Atendimento,Fixar mensagem,Destacar combinado no topo,Confirmada por documentação oficial,Uma fixada por vez,https://ajuda.clint.digital/pt-BR/articles/15809968-como-fixar-uma-mensagem-no-atendimento,2026-07-29,Fixar data e local do casamento,baixa,alta
ATD-032,Atendimento,Respostas rápidas,Reutilizar mensagens frequentes,Confirmada por documentação oficial,Áudio até 16MB,https://ajuda.clint.digital/pt-BR/articles/8307097-como-adicionar-respostas-rapidas-no-atendimento,2026-09-16,Atalhos de pacotes de noiva e cursos,baixa,alta
ATD-033,Atendimento,Assinatura de atendimento,Identificar atendente em número compartilhado,Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/8307050-como-configurar-uma-assinatura-em-todas-mensagens-utilizadas,2026-09-16,Nome da maquiadora nas mensagens,baixa,alta
ATD-034,Atendimento,Agendamento de mensagem (web),Programar follow-ups,Confirmada por documentação oficial,Delay de 3 s entre blocos,https://ajuda.clint.digital/pt-BR/articles/8307490-como-fazer-um-agendamento-de-mensagem-de-whatsapp,2026-09-16,Lembrete de véspera da prova e do casamento,média,alta
ATD-035,Atendimento,Agendamento pelo navegador do celular,Agendar fora do computador,Confirmada por documentação oficial,Via navegador; app nativo não cita,https://ajuda.clint.digital/pt-BR/articles/12292656-como-fazer-um-agendamento-de-mensagem-de-whatsapp-ou-instagram-pela-versao-mobile,2025-09-19,Maquiadora agenda lembrete em campo,baixa,média
ATD-036,Atendimento,Notas internas na conversa,Anotações da equipe invisíveis ao cliente,Confirmada por documentação oficial,Não editáveis,https://ajuda.clint.digital/pt-BR/articles/9072450-notas-no-whatsapp-ou-instagram-como-ter-anotacoes-nas-conversas,2024-12-04,Registrar alergias e preferências da noiva,baixa,alta
ATD-037,Atendimento,Painel do CRM ao lado da conversa,Atualizar negócio sem sair do chat,Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/8308454-como-editar-atualizar-negocios-pelo-whatsapp,2026-09-16,"Ver pacote, sinal, data e equipe na conversa",média,alta
ATD-038,Atendimento,Criação automática de negócios,Criar negócio na primeira mensagem,Confirmada por documentação oficial,"Só primeira mensagem de texto; dispositivo conectado",https://ajuda.clint.digital/pt-BR/articles/9015029-como-criar-negocios-automaticos-atraves-do-whatsapp-ou-instagram-na-clint,2026-07-16,"Palavra-chave cria negócio em Noivas, Cursos ou Mentoria",média,alta
ATD-039,Atendimento,Grupos de WhatsApp,Atender grupos na caixa única,Confirmada por documentação oficial,"Só QR; liberação via suporte; número admin do grupo",https://ajuda.clint.digital/pt-BR/articles/18317873-como-usar-grupos-de-whatsapp-no-atendimento,2026-11-09,Grupo noiva e madrinhas; grupos de turma,alta,alta
ATD-040,Atendimento,Chat Pop-Up,Responder de qualquer tela,Confirmada por documentação oficial,Filtros não editáveis no pop-up,https://ajuda.clint.digital/pt-BR/articles/12821896-chat-pop-up-o-que-e-e-como-funciona,2025-11-14,Responder noivas enquanto monta a agenda,média,alta
ATD-041,CRM,Envio de WhatsApp por atividade,Enviar mensagem a partir de atividade do negócio,Confirmada por documentação oficial,Artigo de 2023 possivelmente desatualizado,https://ajuda.clint.digital/pt-BR/articles/4891409-como-enviar-whatsapp-na-clint,2023-10-19,Atividade Enviar orçamento com variáveis,baixa,baixa
ATD-042,Extensão,Extensão da Clint no WhatsApp Web,CRM dentro do WhatsApp Web,Confirmada por documentação oficial,Google Chrome,https://ajuda.clint.digital/pt-BR/articles/6772278-como-instalar-a-extensao-da-clint-no-whatsapp-web,2026-09-16,Opção leve para profissionais,média,média
ATD-043,Extensão,Criar e editar negócio pela extensão,Registrar oportunidade no WhatsApp Web,Confirmada por documentação oficial,Depende da extensão,https://ajuda.clint.digital/pt-BR/articles/6782020-como-adicionar-o-negocio-pela-extensao-do-whatsapp,2026-09-16,Criar negócio Madrinha no WhatsApp Web,média,média
ATD-044,IA/Automações,Agentes de IA e gatilhos de Instagram,IA responde primeiro e transfere ao humano,Confirmada por documentação oficial,"1/2/4 agentes por plano; consumo com teto",https://ajuda.clint.digital/pt-BR/articles/12062792-a-clint-e-um-crm-com-ia-que-atende-instagram-direct-e-whatsapp-no-mesmo-lugar,2026-12-07,IA responde disponibilidade de data à noite,alta,média
ATD-045,VOIP,Saldo e tarifas de ligação,Comprar crédito pré-pago para ligar,Confirmada por documentação oficial,"R$ 0,22 a 0,30/min por plano antigo; só atendidas",https://ajuda.clint.digital/pt-BR/articles/5062483-como-adicionar-saldo-para-ligar-dentro-da-plataforma-da-clint,2025-05-19,Baixa prioridade,alta,média
ATD-046,VOIP,Gravações das ligações,Ouvir e baixar gravações,Confirmada por documentação oficial,Retenção não documentada,https://ajuda.clint.digital/pt-BR/articles/4895400-como-ouvir-gravacoes-das-ligacoes,2024-09-12,Baixa prioridade,média,alta
ATD-047,VOIP,Ligações internacionais e Bina Inteligente,Ligar ao exterior e ajustar DDD,Confirmada por documentação oficial,"Habilitação via suporte; R$ 0,55 a 8,57",https://ajuda.clint.digital/pt-BR/articles/9094948-como-ligar-para-o-exterior-pela-clint,2025-08-14,Noivas de destination wedding (preferir WhatsApp),alta,média
ATD-048,VOIP,Diagnóstico de erros nas ligações,Orientar correção de áudio e conexão,Confirmada por documentação oficial,"Chrome ou Edge; latência até 200ms",https://ajuda.clint.digital/pt-BR/articles/7282153-erro-nas-ligacoes,2026-05-25,Página de suporte se houver chamadas,baixa,alta
ATD-049,App,Login no app,Acessar CRM pelo celular,Confirmada por documentação oficial,Acesso mobile habilitado por organização,https://ajuda.clint.digital/pt-BR/articles/15649345-como-fazer-login-no-app-da-clint,2026-07-30,App para maquiadoras em campo,média,alta
ATD-050,App,Navegação e Home do app,Acesso rápido às áreas principais,Confirmada por documentação oficial,Abas por permissão,https://ajuda.clint.digital/pt-BR/articles/15649348-conhecendo-o-app-da-clint-navegacao-e-tela-inicial,2026-08-03,Home com atendimentos do dia,média,alta
ATD-051,App,Negócios no app (Kanban),Acompanhar e mover negócios,Confirmada por documentação oficial,Permissão de negócios,https://ajuda.clint.digital/pt-BR/articles/15649356-negocios-no-app-usando-o-quadro-de-pipelines,2026-08-03,Mover noiva de etapa após a prova,média,alta
ATD-052,App,Detalhe do negócio e atividades no app,"Atividades, notas, arquivos e histórico",Confirmada por documentação oficial,Reunião via Google Calendar,https://ajuda.clint.digital/pt-BR/articles/15649362-detalhes-do-negocio-e-atividades-no-app,2026-07-31,Anexar fotos do resultado,média,alta
ATD-053,App,Atendimentos no app,Responder conversas pelo celular,Confirmada por documentação oficial,"Permissão; template após 24h no Oficial",https://ajuda.clint.digital/pt-BR/articles/15649366-atendimentos-no-app-respondendo-conversas-pelo-celular,2026-08-03,Responder noiva entre atendimentos,alta,alta
ATD-054,App,Ligações VoIP no app,Ligar com script e registrar,Confirmada por documentação oficial,Permissão de microfone,https://ajuda.clint.digital/pt-BR/articles/15649370-como-fazer-ligacoes-pelo-app-da-clint,2026-07-31,Ligação de confirmação de véspera,alta,alta
ATD-055,App,E-mail pelo app,Enviar e-mail do negócio,Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/15649374-enviando-e-mail-pelo-app-da-clint,2026-07-31,Enviar contrato e orientações,média,alta
ATD-056,App,Indicadores no app,Acompanhar dashboards,Confirmada por documentação oficial,Permissão de dashboards,https://ajuda.clint.digital/pt-BR/articles/15649375-indicadores-no-app-acompanhe-seus-dashboards,2026-06-26,Faturamento de noivas no celular,média,alta
ATD-057,App,Copiloto,Assistente de IA para o vendedor,Confirmada por documentação oficial,não documentado,https://ajuda.clint.digital/pt-BR/articles/15649379-copiloto-o-assistente-de-ia-no-app-da-clint,2026-08-03,Sugestão de follow-up para noiva sumida,média,média
ATD-058,App,Notificações push e central,Avisos com app fechado,Confirmada por documentação oficial,Autorização do sistema operacional,https://ajuda.clint.digital/pt-BR/articles/15649384-notificacoes-no-app-push-e-central-de-notificacoes,2026-07-31,Push só do número e setor da profissional,média,alta
```
