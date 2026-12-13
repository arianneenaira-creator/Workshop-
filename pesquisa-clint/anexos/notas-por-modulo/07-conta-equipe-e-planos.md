# Grupo 7: Conta, equipe, planos, onboarding e programa de parceiros (Clint CRM)

Fonte única: artigos da central de ajuda oficial (ajuda.clint.digital) baixados em Markdown. 58 artigos lidos por inteiro.
Base de URL: todos os links abaixo são `https://ajuda.clint.digital/pt-BR/articles/...`, escritos por extenso.

Legenda de evidência usada no texto:
- **[C]** Confirmada por documentação oficial (o artigo diz explicitamente).
- **[I]** Inferência técnica (dedução minha; não é fato sobre a Clint).
- **[NV]** Não verificada (mencionada de passagem, sem detalhe, ou depende de conta autenticada).

---

## A. Inventário de funcionalidades

### EQP-001 Convite de novo usuário
1. **Nome:** Adicionar usuário (convite por e-mail).
2. **Módulo:** Conta / Configurações > Equipe > Usuários.
3. **Objetivo:** dar acesso a um novo membro da equipe com perfil e setor definidos.
4. **Problema que resolve:** entrada controlada de colaboradores, sem compartilhar login.
5. **Funcionamento:** o admin informa e-mail, grupo de permissões e setores de atendimento; o convidado recebe link por e-mail para criar o acesso; o assento é ativado automaticamente quando a conta do usuário é criada [C].
6. **Fluxo operacional:** versão 2026-09: menu canto superior direito > **Configurações** > seção **Equipe** > **Usuários** > **Adicionar usuário** > **Email** + **Grupo de permissões** > **Continuar** > **Setores de atendimento** > **Enviar convite** [C]. Versão alternativa: avatar > **Conta** > **Usuários** > **Adicionar usuário** > e-mail > grupo de permissão > setor de atendimento > **Enviar convite** > digitar **código de segurança** recebido por e-mail > **Continuar** [C]. Se o convite não chegar: **Reenviar convite** no menu do usuário ou copiar o link de acesso e enviar por outro canal [C].
7. **Dados necessários:** e-mail, grupo de permissões (já configurado na conta), setor(es) de atendimento (já criados).
8. **Regras de negócio:** só perfil administrador adiciona ou remove usuários [C]; a conta não pode ter mais usuários com assento ativo do que o limite contratado; contador **Assentos ativos** no topo da lista [C]; sem assento livre, é preciso comprar mais ou desativar alguém [C].
9. **Dependências:** grupos de permissão (EQP-006), setores de atendimento, assentos contratados (EQP-016).
10. **Integrações:** e-mail transacional (convite e código de segurança) [C].
11. **Exceções:** convite não recebido (reenviar ou copiar link) [C].
12. **Limitações:** limite de assentos do plano [C]; plano exato por número de usuários não detalhado aqui.
13. **Evidências:** texto passo a passo, capturas de tela, vídeo YouTube (pOYxT0UDWt8).
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/17152265-como-adicionar-um-novo-usuario-na-sua-conta-da-clint (2026-09-24); https://ajuda.clint.digital/pt-BR/articles/8055242-como-adicionar-um-novo-usuario-na-sua-conta (2026-09-16).
15. **Aplicação no Studio Gestão:** convite de maquiadoras, cabeleireiras, recepção e instrutoras de curso, escolhendo perfil (ex.: "Profissional", "Recepção", "Gestão") e setor (Noivas, Social, Cursos, Mentorias). Contador de assentos útil se o sistema for cobrado por usuário ou se houver limite de licenças.
16. **Complexidade:** média; exige convite com token, expiração, reenvio e vínculo com perfis e setores.
17. **Confiança:** alta.

### EQP-002 Desativar e reativar assento de usuário
1. **Nome:** Ativar/desativar assento.
2. **Módulo:** Conta > Usuários (`app.clint.digital/settings/users`).
3. **Objetivo:** suspender ou devolver o acesso sem excluir o cadastro.
4. **Problema que resolve:** colaborador afastado, temporário ou desligado, preservando histórico.
5. **Funcionamento:** ao desativar, o usuário perde o acesso imediatamente e o assento fica livre para outro uso; ao reativar, volta com o mesmo login e todas as informações vinculadas [C].
6. **Fluxo operacional:** menu **Usuários** > localizar usuário > ao lado do nome, opção **desativar o assento** (ou **ativar o assento**) [C].
7. **Dados necessários:** usuário existente.
8. **Regras de negócio:** usuário desativado continua ocupando um assento; se o assento foi contratado como adicional, a cobrança continua [C]. Contradição aparente: o mesmo artigo diz que o assento "pode ser utilizado por outra pessoa" [C]; a leitura coerente é que o assento contratado continua pago, mas pode ser reatribuído [I].
9. **Dependências:** gestão de assentos e plano.
10. **Integrações:** nenhuma citada.
11. **Exceções:** não documentado.
12. **Limitações:** cobrança do adicional segue ativa [C].
13. **Evidências:** texto e capturas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/13337037-como-desativar-ou-ativar-novamente-um-assento-de-usuario-na-clint (2026-01-07).
15. **Aplicação no Studio Gestão:** profissionais freelancers de alta temporada de casamentos (set a dez) podem ser desativadas na baixa temporada sem perder a agenda histórica e as avaliações; instrutoras de turma de curso ativadas só durante a turma.
16. **Complexidade:** baixa; flag de ativo e checagem na autenticação.
17. **Confiança:** alta.

### EQP-003 Exclusão de usuário com repasse de oportunidades
1. **Nome:** Excluir usuário.
2. **Módulo:** Conta > Usuários.
3. **Objetivo:** remover definitivamente um usuário desligado.
4. **Problema que resolve:** negócios sem dono após saída de vendedor.
5. **Funcionamento:** ao excluir, o sistema exige escolher outro usuário para receber as oportunidades do excluído [C].
6. **Fluxo operacional:** **Conta** > **Usuários** > três pontos do usuário > **Excluir usuário** > **Sim** > selecionar usuário destino > **Remover usuário** [C].
7. **Dados necessários:** usuário a excluir e usuário destino.
8. **Regras de negócio:** repasse obrigatório das oportunidades [C]; só admin remove usuários [C, artigo 8055242].
9. **Dependências:** negócios com dono.
10. **Integrações:** não documentado.
11. **Exceções:** não documentado (ex.: o que acontece com conversas, atividades, ligações gravadas) [NV].
12. **Limitações:** não diz se atividades e atendimentos também são transferidos [NV].
13. **Evidências:** texto e capturas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/8085509-como-excluir-usuarios (2026-09-16).
15. **Aplicação no Studio Gestão:** ao desligar uma consultora comercial, repassar orçamentos de noivas em aberto e follow-ups para outra consultora; no Studio, também repassar agendamentos futuros da profissional (regra própria, não documentada na Clint).
16. **Complexidade:** média; transferência em lote de entidades relacionadas.
17. **Confiança:** alta.

### EQP-004 Promover usuário a administrador
1. **Nome:** Tornar admin.
2. **Módulo:** Conta > Usuários.
3. **Objetivo:** conceder privilégios administrativos a outro usuário.
4. **Problema que resolve:** delegar gestão da conta a líderes.
5. **Funcionamento:** opção no menu do usuário [C].
6. **Fluxo operacional:** **Conta > Usuários** > três pontinhos do usuário > **Tornar admin** [C].
7. **Dados necessários:** usuário existente.
8. **Regras de negócio:** recomenda-se que só líderes e gestores sejam admins [C, 8029650].
9. **Dependências:** EQP-005.
10. **Integrações:** nenhuma.
11. **Exceções:** não documentado como remover o admin [NV].
12. **Limitações:** não documentado se há limite de admins [NV].
13. **Evidências:** texto e capturas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/6649347-como-adicionar-um-novo-administrador-na-sua-conta (2026-09-16).
15. **Aplicação no Studio Gestão:** dona do studio e gerente como admins; profissionais sem privilégio.
16. **Complexidade:** baixa.
17. **Confiança:** alta.

### EQP-005 Perfis Admin e usuário comum
1. **Nome:** Diferença de usuário Admin e usuário comum.
2. **Módulo:** Conta / Permissões.
3. **Objetivo:** separar acessos de gestão e de operação.
4. **Problema que resolve:** evitar que operadores alterem configurações, exportem base ou vejam financeiro.
5. **Funcionamento:** lista fixa do que o usuário comum NÃO pode fazer [C]: editar a cadência de atividades; configurar integrações; excluir campos; configurar origens; exportar contatos; visualizar todos os negócios; realizar campanhas em massa; acessar a aba de dados financeiros; adicionar novos usuários; adicionar créditos de VOIP.
6. **Fluxo operacional:** definido na promoção (EQP-004) ou por grupo de permissões (EQP-006).
7. **Dados necessários:** nenhum.
8. **Regras de negócio:** acima [C].
9. **Dependências:** EQP-006 refina isso por blocos.
10. **Integrações:** nenhuma.
11. **Exceções:** grupos personalizados podem liberar funções de admin a usuário comum (bloco Conta) [C, 9762670].
12. **Limitações:** artigo é uma lista binária; o modelo atual parece granular [I].
13. **Evidências:** texto.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/8029650-diferenca-de-usuario-admin-e-usuario-comum-na-conta-clint (2026-09-16).
15. **Aplicação no Studio Gestão:** profissional comum vê só as próprias clientes e agenda; não exporta base de noivas, não dispara campanhas em massa, não vê financeiro do studio.
16. **Complexidade:** baixa (se binário); média se combinado com granular.
17. **Confiança:** alta.

### EQP-006 Permissões por blocos e grupos personalizados
1. **Nome:** Permissões de usuários / Grupo de permissões.
2. **Módulo:** Conta > Usuários > usuário > aba **Permissões**.
3. **Objetivo:** definir o que cada usuário pode acessar, por blocos de funcionalidade, e salvar modelos reutilizáveis.
4. **Problema que resolve:** equipes diferentes (comercial, atendimento, financeiro) com acessos distintos; separação por agrupadores ou origens [C].
5. **Funcionamento:** seis blocos [C]: **Páginas** (abas principais: negócios, contatos, atendimento, campanhas, indicadores); **Atendimento** (ver dispositivos conectados, alterar status e setor, visualizar atendimentos, entre outros); **Negócios** (exclusão, desarquivamento, alteração de dono e visualização de negócios nas origens); **Origens** (integrações de checkout, criação de agrupadores e origens, configurações e alterações); **Contatos** (exclusão, exportação e ações em massa); **Conta** (funções de admin, ex.: dados financeiros, gerenciar usuários). Grupos personalizados: ajustar e **Salvar grupo personalizado** com nome [C].
6. **Fluxo operacional:** **Conta** > **Usuários** > clicar no usuário > aba **Permissões** > ajustar blocos; para ver grupos: seta em **Grupo de permissão**; para criar: ajustar e **Salvar grupo personalizado** [C].
7. **Dados necessários:** nome do grupo, conjunto de chaves de permissão.
8. **Regras de negócio:** grupo escolhido no convite define os acessos (EQP-001) [C]. Existe artigo separado "Permissão de usuários por origem" (8114083) e "permissões de usuário no Instagram" (8711973), não incluídos neste grupo [NV].
9. **Dependências:** origens, agrupadores, setores.
10. **Integrações:** a mesma tela de permissões é usada para limitar o acesso de agências parceiras (EQP-041) [C, 18700179].
11. **Exceções:** áreas sempre protegidas para agência, mesmo com permissão (EQP-041) [C].
12. **Limitações:** a lista exata de chaves por bloco não está documentada [NV]; artigo de 2024.
13. **Evidências:** texto, capturas, vídeo (t9GJsNzEkso).
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/9762670-permissoes-de-usuarios (2024-08-26).
15. **Aplicação no Studio Gestão:** grupos "Maquiadora" (agenda própria, fichas de clientes atendidas), "Consultora Noivas" (funil de noivas e madrinhas, orçamentos), "Coordenação Cursos" (turmas, alunas, mentorias), "Financeiro" (pacotes, recebimentos). Visibilidade por funil equivale a visibilidade por linha de negócio.
16. **Complexidade:** alta; RBAC granular com escopo por funil/setor e grupos salvos.
17. **Confiança:** média (descrição dos blocos é genérica).

### EQP-007 Status de disponibilidade e painel Atendentes
1. **Nome:** Disponibilidade (Online, Ausente, Offline) e painel **Atendentes**.
2. **Módulo:** Atendimento / perfil do usuário.
3. **Objetivo:** mostrar quem está pronto para atender e direcionar a distribuição de conversas.
4. **Problema que resolve:** conversas atribuídas a quem não está trabalhando.
5. **Funcionamento:** status aparece como indicador no avatar da barra lateral e no painel Atendentes [C]. Online = bolinha verde; Ausente = lua âmbar (logado mas afastado); Offline = bolinha cinza [C]. Nas Automações, o passo de atribuição com **Distribuir apenas para atendentes disponíveis** inclui só quem está Online; sem a opção, a rotação inclui todos [C].
6. **Fluxo operacional:** próprio status: clicar no avatar > linha com nome e status > escolher [C]. Painel: botão com ícone de fone no cabeçalho do **Atendimento** (número = quantos Online) > painel **Atendentes** com busca **Buscar membro...** e filtros **Status** e **Setor** com contagem; lista ordenada Online, Ausente, Offline e, dentro, por nome [C]. Alterar status de outra pessoa: menu da linha **Definir status de [nome]** > escolher; muda na hora, sem confirmação, com aviso [C].
7. **Dados necessários:** status por usuário, setor.
8. **Regras de negócio:** só admin ou quem tem permissão de gerenciar status vê o painel e altera status de outros [C].
9. **Dependências:** automações (passo de atribuição), setores.
10. **Integrações:** nenhuma.
11. **Exceções:** recurso em liberação gradual; sem a bolinha no avatar, não está ativo na conta [C].
12. **Limitações:** não documenta status automático por inatividade ou por horário [NV].
13. **Evidências:** texto detalhado.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/18336465-defina-sua-disponibilidade-e-veja-quem-esta-online-no-atendimento (2026-11-10).
15. **Aplicação no Studio Gestão:** maquiadora em atendimento presencial fica "Ausente" e não recebe novos leads de WhatsApp; recepção vê quem está livre para responder orçamento de madrinha. Distribuição de leads de noivas só para consultoras online.
16. **Complexidade:** média; presença em tempo real e integração com roteamento.
17. **Confiança:** alta.

### EQP-008 Informações pessoais do usuário
1. **Nome:** Informações Pessoais.
2. **Módulo:** Conta > Configurações pessoais.
3. **Objetivo:** manter dados do usuário que servem como variáveis em scripts [C].
4. **Problema que resolve:** personalizar mensagens com nome, WhatsApp e link de cada vendedor.
5. **Funcionamento:** campos editáveis: Nome completo; Telefone; Idioma; Fuso horário; WhatsApp; Link de usuário (ex.: link exclusivo de vendas); Identificador de usuário [C].
6. **Fluxo operacional:** **Conta** (canto superior direito) > **Editar** > alterar > **Salvar** [C].
7. **Dados necessários:** os campos acima.
8. **Regras de negócio:** usados como variáveis nos scripts [C]; nomes exatos das variáveis não documentados [NV].
9. **Dependências:** modelos de mensagem/atividade.
10. **Integrações:** nenhuma.
11. **Exceções:** não documentado.
12. **Limitações:** não documentado.
13. **Evidências:** texto e capturas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/8047120-como-editar-suas-informacoes-pessoais-na-clint (2026-09-16).
15. **Aplicação no Studio Gestão:** cada consultora com link próprio de agendamento ou de pagamento de sinal; variável {{profissional.whatsapp}} em mensagens de confirmação de prova de maquiagem.
16. **Complexidade:** baixa.
17. **Confiança:** alta.

### EQP-009 Login e segurança, senha, contas sociais e foto de perfil
1. **Nome:** Login e Segurança.
2. **Módulo:** Conta > Configurações pessoais.
3. **Objetivo:** troca de senha e conexão do provedor de e-mail e calendário.
4. **Problema que resolve:** credenciais pessoais e integração de agenda por usuário.
5. **Funcionamento:** aba individual; só o próprio usuário altera senha e conecta e-mail/calendário (Google: Gmail ou Workspace; Microsoft: Outlook); um provedor por vez [C]. Troca de senha: senha atual, nova, repetir, **Salvar** [C]. Foto de perfil vem da conta Google conectada; muda-se a foto no Google e reconecta em **Mais > Conta > Login e segurança > Contas sociais > Editar** [C]. Foto só aparece para usuários da conta, nunca para clientes [C].
6. **Fluxo operacional:** **Conta** > **Login e segurança** > senha ou seção **Contas sociais** [C].
7. **Dados necessários:** senha atual, nova senha; conta Google ou Microsoft.
8. **Regras de negócio:** um provedor por usuário; usuários da mesma conta podem usar provedores diferentes [C, 15426494].
9. **Dependências:** EQP-010, EQP-011.
10. **Integrações:** Google, Microsoft.
11. **Exceções:** não diz como a foto funciona para quem usa Microsoft [NV].
12. **Limitações:** não há menção a 2FA, política de senha, histórico de sessões ou restrição de IP [NV].
13. **Evidências:** texto e capturas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/8047251-login-e-seguranca (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/6383953-como-configurar-a-foto-de-perfil-da-minha-conta-na-clint (2026-09-16).
15. **Aplicação no Studio Gestão:** cada profissional conecta a própria agenda Google para bloquear horários pessoais; foto da profissional exibida internamente na escala.
16. **Complexidade:** média (OAuth por usuário).
17. **Confiança:** alta.

### EQP-010 Integração Google (Gmail e Agenda) e domínio próprio no Gmail
1. **Nome:** Integrar Gmail com a Clint; vincular domínio próprio no Gmail.
2. **Módulo:** Conta > Login e segurança.
3. **Objetivo:** enviar e-mails, agendar reuniões e marcar lembretes pela Clint [C].
4. **Problema que resolve:** atividades comerciais fora do CRM.
5. **Funcionamento:** OAuth com Google; para quem não tem Gmail/Workspace, artigo ensina a configurar POP3 (ex.: porta 995, SSL) e SMTP no Gmail para usar o domínio próprio [C].
6. **Fluxo operacional:** **Conta** > **Login e segurança** > **Editar** > **Conectar com o Google** > liberar permissões [C]. Se falhar: Google > Gerenciar sua Conta > Segurança > Suas conexões com apps e serviços de terceiros > Ver todas as conexões > Clint > Excluir todas as conexões atuais > conectar de novo [C].
7. **Dados necessários:** conta Google; dados POP3/SMTP do provedor (no caso de domínio próprio).
8. **Regras de negócio:** é a conexão social que define a foto do perfil (EQP-009) [C].
9. **Dependências:** EQP-009.
10. **Integrações:** Gmail, Google Agenda.
11. **Exceções:** provedor sem SMTP impede envio pelo Gmail [C].
12. **Limitações:** artigo de domínio próprio é de 2024-01 e trata de configuração do Gmail, não da Clint.
13. **Evidências:** texto, vídeo (oBRDw9_XxKw), capturas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/8047628-como-integrar-seu-gmail-com-a-clint (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/8839066-como-vincular-e-mail-de-dominio-proprio-no-gmail (2024-01-18).
15. **Aplicação no Studio Gestão:** sincronizar agendamentos de prova e de dia da noiva com Google Agenda de cada profissional; enviar contrato e orçamento por e-mail do domínio do studio.
16. **Complexidade:** média.
17. **Confiança:** alta.

### EQP-011 Integração Microsoft (Outlook, Calendar, Teams)
1. **Nome:** Integrar conta Microsoft.
2. **Módulo:** Conta > Login e segurança > Contas sociais.
3. **Objetivo:** usar Outlook para e-mail, Outlook Calendar para agenda e Teams para links de reunião [C].
4. **Problema que resolve:** empresas que não usam Google.
5. **Funcionamento:** após conectar, e-mails saem pelo Outlook, compromissos vão ao Outlook Calendar e reuniões geram links do Teams [C].
6. **Fluxo operacional:** conta no canto superior direito > **Login e segurança** > **Contas sociais** > **Conectar com a Microsoft** > login e permissões [C].
7. **Dados necessários:** conta Microsoft.
8. **Regras de negócio:** um provedor por usuário; para voltar ao Google, desconectar Microsoft e conectar Google [C]; pode exigir aprovação do administrador Microsoft da empresa [C].
9. **Dependências:** EQP-009.
10. **Integrações:** Outlook, Outlook Calendar, Microsoft Teams.
11. **Exceções:** políticas corporativas que bloqueiam consentimento [C].
12. **Limitações:** não documenta se o histórico de reuniões migra ao trocar de provedor [NV].
13. **Evidências:** texto, FAQ.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/15426494-como-integrar-sua-conta-microsoft-com-a-clint (2026-06-09).
15. **Aplicação no Studio Gestão:** baixa prioridade; mentorias online podem gerar link de videochamada automaticamente ao agendar.
16. **Complexidade:** média.
17. **Confiança:** alta.

### EQP-012 Idioma da interface
1. **Nome:** Alterar idioma.
2. **Módulo:** Conta.
3. **Objetivo:** interface em outro idioma para operações internacionais [C].
4. **Problema que resolve:** equipes que não falam português.
5. **Funcionamento:** cada usuário escolhe o próprio idioma, sem afetar os demais; o admin define o idioma padrão da conta [C]. Tradução instantânea [C].
6. **Fluxo operacional:** usuário: ícone da foto ou iniciais (canto superior direito) > escolher idioma [C]. Admin: conta > **Informações da conta** > idioma [C]. Também em Informações pessoais (EQP-008).
7. **Dados necessários:** idioma.
8. **Regras de negócio:** preferência individual sobrepõe o padrão [I].
9. **Dependências:** nenhuma.
10. **Integrações:** nenhuma.
11. **Exceções:** não documentado.
12. **Limitações:** idiomas disponíveis não listados no texto [NV].
13. **Evidências:** texto, vídeo (gLyE1ap6Dns).
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/10302034-como-alterar-o-idioma-na-clint (2025-01-15).
15. **Aplicação no Studio Gestão:** baixa prioridade; útil se houver curso para alunas de outros países (espanhol).
16. **Complexidade:** média (i18n da interface toda).
17. **Confiança:** alta.

### EQP-013 Moeda da conta, do agrupador e da origem
1. **Nome:** Alterar moeda.
2. **Módulo:** Conta > Informações da conta; Agrupador > Configurações; Origem > Configurações.
3. **Objetivo:** valores de negócio na moeda certa por conta, agrupador ou origem [C].
4. **Problema que resolve:** venda de produtos em mercados diferentes.
5. **Funcionamento:** três níveis de moeda [C]. Checkout integrado: se o agrupador está em dólar e o produto é vendido em reais (ou o inverso), a Clint converte automaticamente pela cotação atualizada do dólar [C]. Mover negócio entre origens de moedas diferentes NÃO converte: R$ 200 vira US$ 200; aparece aviso e **Continuar** troca só a moeda [C]. Na integração de checkout, passo 3 das **Configurações da integração** tem a moeda padrão [C].
6. **Fluxo operacional:** conta: menu superior direito > **Informações da conta** > moeda. Agrupador: três pontinhos > **Configurações** > **Configurações gerais** > moeda padrão. Origem: três pontos > **Configurações** > **Configurações gerais** > moeda [C].
7. **Dados necessários:** moeda.
8. **Regras de negócio:** só admin ou usuário com permissão nas configurações da origem/agrupador altera [C].
9. **Dependências:** origens, agrupadores, integrações de checkout.
10. **Integrações:** checkouts (exemplo com Hotmart) [C]; fonte da cotação não informada [NV].
11. **Exceções:** troca de origem sem conversão [C].
12. **Limitações:** lista de moedas não documentada [NV].
13. **Evidências:** texto, vídeo (9oSYVovLZis), exemplo com produto de R$ 3,90 na origem "Compras em aberto".
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/10305391-como-alterar-a-moeda-na-clint (2025-01-15).
15. **Aplicação no Studio Gestão:** baixa prioridade; serve para mentorias vendidas em dólar ou noivas de destino no exterior. A regra "mudar de funil não converte valor" é um alerta para não repetir.
16. **Complexidade:** média (moeda por funil e conversão em eventos externos).
17. **Confiança:** alta.

### EQP-014 Fuso horário
1. **Nome:** Alterar fuso horário.
2. **Módulo:** Conta > Informações da conta (e Informações pessoais).
3. **Objetivo:** atendimentos, registros e notificações no horário certo [C].
4. **Problema que resolve:** desencontro de horários em equipes distribuídas.
5. **Funcionamento:** todos os locais que exibem data e hora se ajustam ao fuso selecionado [C]; recarregar a página após a troca [C].
6. **Fluxo operacional:** conta (canto superior direito) > **Informações da conta** > campo **Fuso horário** > selecionar > atualizar página [C].
7. **Dados necessários:** fuso.
8. **Regras de negócio:** "Qualquer usuário da conta pode ajustar o fuso horário diretamente em seu acesso" [C]; não fica claro se é por usuário ou da conta inteira [NV].
9. **Dependências:** agenda, automações com janela de horário [I].
10. **Integrações:** não documentado.
11. **Exceções:** não documentado.
12. **Limitações:** ambiguidade acima.
13. **Evidências:** texto e capturas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/10593252-como-alterar-o-fuso-horario-da-sua-conta (2025-02-19).
15. **Aplicação no Studio Gestão:** casamentos de destino em outro estado (ex.: Nordeste em horário diferente na época de horário de verão, se voltar) e mentorias online; guardar tudo em UTC e exibir no fuso do usuário.
16. **Complexidade:** baixa a média.
17. **Confiança:** média.

### EQP-015 Dados financeiros (cadastro fiscal da conta)
1. **Nome:** Dados Financeiros.
2. **Módulo:** Conta > Configurações de pagamento.
3. **Objetivo:** guardar dados PF/PJ da conta para emissão de nota fiscal [C].
4. **Problema que resolve:** faturamento correto do cliente da Clint.
5. **Funcionamento:** guia editável só por administradores; todos os campos editáveis exceto **Razão Social** e **CNPJ** [C].
6. **Fluxo operacional:** **Conta** > menu **Dados Financeiros** [C].
7. **Dados necessários:** dados fiscais PF ou PJ.
8. **Regras de negócio:** conta criada como PF só vira PJ (e vice-versa) criando nova conta [C].
9. **Dependências:** emissão de NF (EQP-016, EQP-017).
10. **Integrações:** não documentado.
11. **Exceções:** não documentado.
12. **Limitações:** troca PF/PJ exige nova conta [C].
13. **Evidências:** texto e captura.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/8054808-dados-financeiros (2026-09-16).
15. **Aplicação no Studio Gestão:** cadastro fiscal do próprio studio para emitir NF de pacotes de noiva e cursos; travar CNPJ após emissão da primeira nota.
16. **Complexidade:** baixa.
17. **Confiança:** alta.

### EQP-016 Contratação de usuários e dispositivos adicionais
1. **Nome:** Contratar mais dispositivos e usuários (Editar plano).
2. **Módulo:** Conta > Alterar plano (`app.clint.digital/plan`).
3. **Objetivo:** ampliar assentos de usuário e dispositivos (números de WhatsApp) [C].
4. **Problema que resolve:** crescimento da equipe sem falar com vendas.
5. **Funcionamento:** tela mostra quantidade e valor por usuário e dispositivo de acordo com o plano; cobrança por cartão; NF enviada ao e-mail do CNPJ [C]. Primeira cobrança em pro rata; depois valor cheio [C]. Contratações são recorrentes no cartão, cobradas mensalmente, "diferente da forma de contratação da plataforma, não comprometendo seu limite" [C].
6. **Fluxo operacional:** menu superior direito > **Conta** > **Alterar plano** > **Editar plano** (só para o plano atual) > escolher quantidades > dados de cobrança > **Continuar contratação** > dados do cartão > **Atualizar plano** > recarregar com Ctrl + Shift + R [C].
7. **Dados necessários:** quantidade, dados de cobrança, cartão.
8. **Regras de negócio:** só o "usuário principal" executa [C].
9. **Dependências:** EQP-015, EQP-018.
10. **Integrações:** gateway de cartão (não nomeado) [NV].
11. **Exceções:** erros de transação (EQP-019).
12. **Limitações:** valores não publicados no artigo; pedir ao suporte [C].
13. **Evidências:** texto, vídeo (RF0C1NO6TN0).
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/8505119-como-contratar-mais-dispositivos-e-usuarios-dentro-da-clint (2026-07-31).
15. **Aplicação no Studio Gestão:** só se o Studio Gestão for oferecido como SaaS a outros studios; para uso interno, serve de referência para um controle de licenças.
16. **Complexidade:** alta (billing, pro rata, NF).
17. **Confiança:** alta.

### EQP-017 Extrato da conta
1. **Nome:** Extrato da conta.
2. **Módulo:** Configurações da Conta > Extrato (`app.clint.digital/settings/statement`).
3. **Objetivo:** ver todas as cobranças e pagamentos da assinatura [C].
4. **Problema que resolve:** conferência financeira, auditoria e contabilidade.
5. **Funcionamento:** tabela com colunas **Tipo** (Plano, VoIP, Créditos SMS, Créditos de Voz, Créditos SMS Flash, Crédito de carteira, Recarga de carteira, Atualização de assinatura, Cobrança de assinatura), **Data do pagamento**, **Data de vencimento**, **Valor**, **Pagamento** (Cartão de crédito ou Pix), **Status** (Pago, Pendente, Expirado, Reembolsado, Erro), **Mais informações (…)** [C]. Filtros por tipo, data, forma de pagamento e status, combináveis; exportação CSV; gerenciamento de cartões [C].
6. **Fluxo operacional:** **Configurações da Conta** > **Extrato** > filtros > exportar CSV [C].
7. **Dados necessários:** histórico de cobranças.
8. **Regras de negócio:** não documentado quem acessa; é área protegida para agências (EQP-041) [C].
9. **Dependências:** EQP-018, EQP-019.
10. **Integrações:** não documentado.
11. **Exceções:** status Expirado e Erro (EQP-019).
12. **Limitações:** não documentado.
13. **Evidências:** texto e capturas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/8698484-extrato-da-conta-acompanhe-todos-os-pagamentos-da-sua-conta-clint (2026-07-24).
15. **Aplicação no Studio Gestão:** modelo direto para o extrato de pagamentos de cada noiva (sinal, parcelas do pacote, saldo no dia), com os mesmos status (Pago, Pendente, Expirado, Reembolsado, Erro) e filtros por forma de pagamento; exportar CSV para a contabilidade.
16. **Complexidade:** média.
17. **Confiança:** alta.

### EQP-018 Cartões de crédito da conta
1. **Nome:** Cadastrar, tornar padrão e editar cartão.
2. **Módulo:** Conta > Extrato.
3. **Objetivo:** manter forma de pagamento da assinatura.
4. **Problema que resolve:** falha de cobrança por cartão vencido.
5. **Funcionamento:** adicionar cartão; definir um como padrão (próximas cobranças nele); editar ou remover [C].
6. **Fluxo operacional:** **Conta** > **Extrato** > **Adicionar cartão de crédito**; para editar: três pontos ao lado do cartão > **Editar cartão** > **Atualizar cartão** [C].
7. **Dados necessários:** dados do cartão.
8. **Regras de negócio:** opção "tornar padrão" só aparece com dois ou mais cartões cadastrados [C].
9. **Dependências:** EQP-017.
10. **Integrações:** gateway não nomeado [NV].
11. **Exceções:** não documentado.
12. **Limitações:** não documentado.
13. **Evidências:** texto, vídeo (vDTrehaFq1s).
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/8981509-como-cadastrar-um-novo-cartao-e-torna-lo-padrao (2025-04-03); https://ajuda.clint.digital/pt-BR/articles/9663665-como-editar-um-cartao-de-credito-na-sua-conta (2025-04-03).
15. **Aplicação no Studio Gestão:** cartão salvo (tokenizado no gateway) para cobrar parcelas do pacote de noiva ou mensalidade de mentoria de forma recorrente.
16. **Complexidade:** média (tokenização no gateway).
17. **Confiança:** alta.

### EQP-019 Fatura expirada, bloqueio de conta e códigos de erro de cobrança
1. **Nome:** Pagamento de fatura expirada; Erro na contratação.
2. **Módulo:** Conta > Extrato.
3. **Objetivo:** regularizar cobranças que falharam e orientar o cliente por código de erro.
4. **Problema que resolve:** inadimplência involuntária.
5. **Funcionamento:** recorrência não processada aparece como "expirado" no extrato; nova fatura é gerada; usuário é notificado na Clint [C]. Fatura expirada pode causar bloqueio da conta; tela de bloqueio tem **Concluir pagamento**, que leva ao extrato [C]. Tabela com cerca de 70 códigos de recusa da adquirente e ação recomendada (ver seção B) [C].
6. **Fluxo operacional:** notificação > **Concluir pagamento** > Extrato > pagar com cartão salvo ou novo [C].
7. **Dados necessários:** cartão válido.
8. **Regras de negócio:** ex.: código 67 = cartão bloqueado para compras hoje, desbloqueio automático à meia-noite; EE = parcela mínima R$ 5,00 [C].
9. **Dependências:** EQP-017, EQP-018.
10. **Integrações:** adquirente (códigos padrão de mercado) [I].
11. **Exceções:** códigos que permitem retentativa (05/R1) [C].
12. **Limitações:** prazo até o bloqueio não documentado [NV].
13. **Evidências:** texto e tabela.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/9541307-pagamento-de-fatura-expirada (2024-07-03); https://ajuda.clint.digital/pt-BR/articles/8975611-erro-na-contratacao-como-proceder (2024-03-04).
15. **Aplicação no Studio Gestão:** traduzir códigos de recusa em mensagens amigáveis para a noiva no link de pagamento; régua automática quando parcela expira, com bloqueio de remarcação até regularizar (regra própria).
16. **Complexidade:** média.
17. **Confiança:** alta.

### EQP-020 Carteira Clint e cobrança por consumo em reais
1. **Nome:** Cobrança em reais; Carteira Clint; teto de gasto dos agentes.
2. **Módulo:** Configurações > Conta > Carteira Clint.
3. **Objetivo:** cobrar plano e consumo (agentes de IA, WhatsApp Oficial, SMS, voz, ligações) em reais [C].
4. **Problema que resolve:** variação cambial e cobranças dispersas (Meta em dólar).
5. **Funcionamento:** tabela [C]: Plano, por usuário, no Extrato; Agentes de IA, por conversa conduzida, debitada da Carteira, com teto diário e mensal; Mensagens do WhatsApp Oficial, por mensagem entregue, pelos critérios da Meta (categoria Marketing, Utilidade, Autenticação ou Serviço e país do contato), debitadas da Carteira; Créditos de IA (Aura e construção de agentes), cartão ou Pix; SMS, voz e ligações pelo WhatsApp, pela Carteira ou créditos do canal. Carteira: saldo em reais, histórico por tipo e por usuário, CSV, notas fiscais do mês, recarga por Pix ou cartão com recarga automática [C]. Aba **Histórico de uso** com data, tipo, usuário e valor [C].
6. **Fluxo operacional:** **Configurações > Conta > Carteira Clint** > aba **Histórico de uso** [C].
7. **Dados necessários:** saldo, forma de pagamento.
8. **Regras de negócio:** número que paga a Meta pelo cartão do Meta Business é cobrado em dólar; para cobrar em reais é preciso migrar para a linha de crédito da Clint [C]. Teto de gasto dos agentes: ao atingir, aviso por e-mail e agente pausa até o período virar [C].
9. **Dependências:** WhatsApp Oficial, agentes de IA.
10. **Integrações:** Meta (BSP).
11. **Exceções:** um artigo diz que o teto é definido "com o suporte" (18493316); outros dizem "que você define" [C], ver seção C.
12. **Limitações:** valores por categoria estão em outro artigo (17234890), fora do grupo [NV].
13. **Evidências:** texto, tabela, FAQ.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/18493316-a-clint-cobra-em-reais-crm-com-whatsapp-sem-variacao-do-dolar (2026-11-18).
15. **Aplicação no Studio Gestão:** carteira interna de créditos para custo de mensagens de WhatsApp Oficial e IA, com teto mensal e alerta por e-mail à dona do studio; histórico por usuária para saber quem gastou mais em campanhas.
16. **Complexidade:** alta (ledger, débitos por consumo, recarga automática).
17. **Confiança:** alta.

### EQP-021 Planos e modelo de cobrança
1. **Nome:** Planos Basic, Pro, Max (e Elite em artigo de API).
2. **Módulo:** Conta > Plano.
3. **Objetivo:** definir o que cada assinatura libera.
4. **Problema que resolve:** escolha de plano por tamanho de time.
5. **Funcionamento:** cobrança por usuário, em reais, plano anual ou mensal sem fidelidade; todo plano inclui pelo menos 1 agente de IA, com uso por consumo e teto [C, 8021667]. Não há módulo vendido à parte para agentes, automações, campanhas ou indicadores [C]. Depois do teste, Basic, Pro ou Max "no plano anual" [C, 18683498]. Pro começa em 3 usuários, com 2 agentes de IA e 3 WhatsApp Oficiais; Max começa em 5 usuários [C, 18787527]. MCP faz parte do Max [C, 18514631]. API só no plano Elite [C, 11200658]. Instagram incluso e ilimitado em todos os planos [C, 8619614]. Suporte humano no chat depende do plano [C, 8021667].
6. **Fluxo operacional:** **Conta** > **Alterar plano** [C].
7. **Dados necessários:** não aplicável.
8. **Regras de negócio:** ver seção F.
9. **Dependências:** EQP-016.
10. **Integrações:** não aplicável.
11. **Exceções:** parceiro certificado tem Max grátis com 5 usuários enquanto tiver um cliente pagando [C].
12. **Limitações:** preços, limites do Basic e lista completa por plano estão na página useclint.com/planos, fora da central [C]; não verificados.
13. **Evidências:** texto espalhado em vários artigos.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/8021667-o-que-e-a-clint (2026-10-28); https://ajuda.clint.digital/pt-BR/articles/18683498-a-clint-e-um-crm-com-ia-que-oferece-teste-gratis-sem-pedir-cartao-de-credito (2026-12-01); https://ajuda.clint.digital/pt-BR/articles/18787527-a-clint-e-um-crm-com-automacao-comercial-para-empresas-que-vendem-por-indicacao-e-whatsapp (2026-12-04); https://ajuda.clint.digital/pt-BR/articles/11200658-como-funciona-a-api-da-clint (2026-07-01).
15. **Aplicação no Studio Gestão:** referência para "feature flags" por módulo (ex.: módulo Cursos só ativo para quem tem turma); se virar SaaS, planos por número de profissionais.
16. **Complexidade:** média (feature flags).
17. **Confiança:** média (informações fragmentadas e com nomes divergentes).

### EQP-022 Teste grátis de 7 dias sem cartão
1. **Nome:** Teste grátis.
2. **Módulo:** Cadastro (`app.useclint.com/signup/trial`).
3. **Objetivo:** autoatendimento de aquisição.
4. **Problema que resolve:** barreira de entrada (cartão, vendedor).
5. **Funcionamento:** 7 dias, plano completo com todos os recursos (agentes de IA, WhatsApp e Instagram pela API oficial, MCP), créditos de IA inclusos; se acabarem, adicionar saldo [C].
6. **Fluxo operacional:** e-mail ou **Criar conta com Google** > número de WhatsApp + código de 6 dígitos via WhatsApp > nome, sobrenome, senha, aceite dos Termos de Uso > perguntas sobre a empresa (ex.: tamanho do time comercial) > onboarding com Aura [C].
7. **Dados necessários:** e-mail, WhatsApp, nome, senha, dados da empresa.
8. **Regras de negócio:** sem cartão e sem vendedor [C]; indicados por parceiro ganham 14 dias [C, 12499050]; alunos de embaixador 30 dias [C, 11419153].
9. **Dependências:** EQP-025.
10. **Integrações:** WhatsApp (verificação), Google (login).
11. **Exceções:** não documentado o que acontece com os dados se não contratar [NV].
12. **Limitações:** 7 dias [C].
13. **Evidências:** texto, tabela de roteiro de teste.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/18683498-a-clint-e-um-crm-com-ia-que-oferece-teste-gratis-sem-pedir-cartao-de-credito (2026-12-01).
15. **Aplicação no Studio Gestão:** verificação de número de WhatsApp por código de 6 dígitos serve para o cadastro de clientes no portal da noiva ou de alunas no curso.
16. **Complexidade:** média.
17. **Confiança:** alta.

### EQP-023 API pública
1. **Nome:** API da Clint.
2. **Módulo:** Conta > API.
3. **Objetivo:** integrar sistemas externos.
4. **Problema que resolve:** ferramentas sem integração nativa.
5. **Funcionamento:** 8 grupos de endpoints: contatos, negócios, grupos, status de perda, origens, tags, usuários, campos personalizados da conta; autenticação por **API Token** nos cabeçalhos; documentação em clint-api.readme.io [C]. Atendimento (mensagens WhatsApp) em Beta, só para conexões via API Oficial: envio de vídeo por URL, áudio como nota de voz (PTT), filtros `last_message_at`, `last_response_at`, `created_at`, campo `updated_at`, endpoint de anotações internas em conversa para agentes de IA externos [C].
6. **Fluxo operacional:** **Conta** (canto superior direito) > **API** (coluna esquerda) > **Copiar** token [C].
7. **Dados necessários:** token.
8. **Regras de negócio:** só plano Elite tem a chave [C]; chaves de API são área protegida para agências [C, 18700179].
9. **Dependências:** plano.
10. **Integrações:** qualquer sistema; webhooks de saída nas automações e de entrada que criam negócio [C, 8021667].
11. **Exceções:** sem suporte ao módulo de atividades (criar, atualizar, concluir, excluir) [C].
12. **Limitações:** plano Elite; rate limit, paginação e versionamento não documentados aqui [NV].
13. **Evidências:** texto.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/11200658-como-funciona-a-api-da-clint (2026-07-01).
15. **Aplicação no Studio Gestão:** API para o site do studio criar lead de noiva com data do casamento; endpoint de anotação interna para registrar resumo de IA na conversa; desde o início incluir atividades/agendamentos na API (lacuna da Clint).
16. **Complexidade:** alta.
17. **Confiança:** alta.

### EQP-024 MCP da Clint
1. **Nome:** MCP da Clint (Claude, ChatGPT, Cursor).
2. **Módulo:** Integrações / IA.
3. **Objetivo:** consultar e operar o CRM conversando com assistentes de IA externos [C].
4. **Problema que resolve:** configuração e consulta sem abrir a interface.
5. **Funcionamento:** o assistente cria e edita origens, etapas, campos personalizados, tags, motivos de perda, modelos de mensagem e de atividade; cria e publica automações; monta indicadores; cria rascunho de agentes de IA (revisão e publicação na Clint) [C].
6. **Fluxo operacional:** não documentado neste grupo [NV].
7. **Dados necessários:** credencial do usuário.
8. **Regras de negócio:** o assistente vê e altera só o que o usuário já pode acessar [C].
9. **Dependências:** permissões (EQP-006).
10. **Integrações:** Claude, ChatGPT, Cursor e outras ferramentas compatíveis com MCP [C].
11. **Exceções:** agente fica como rascunho até publicação manual [C].
12. **Limitações:** plano Max; liberado no teste [C].
13. **Evidências:** texto.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/18514631-a-clint-e-um-crm-com-ia-que-monta-o-funil-de-vendas-sozinho-ao-comecar-a-usar (2026-11-19).
15. **Aplicação no Studio Gestão:** permitir que a dona pergunte "quantas noivas de março ainda não pagaram o sinal" por um assistente; herdar as permissões do usuário é regra a copiar.
16. **Complexidade:** alta.
17. **Confiança:** alta.

### EQP-025 Onboarding assistido pela Aura
1. **Nome:** Configuração inicial com a Aura (`app.useclint.com/onboarding`).
2. **Módulo:** Onboarding / IA.
3. **Objetivo:** montar a estrutura comercial da conta a partir da descrição do negócio [C].
4. **Problema que resolve:** CRM vazio no primeiro acesso.
5. **Funcionamento:** a Aura cria origens e etapas, motivos de perda, atividades, campos, tags, indicadores, automações e agentes de IA [C]. Modo guiado (aprovar cada passo com **Aceitar e continuar** ou **Sugerir mudança**) ou automático (em segundo plano, com barra de progresso no menu lateral, desligável a qualquer momento) [C]. Painel de progresso: Conectar WhatsApp, Negócio, Origens, Motivos de perda, Atividades, Campos, Tags, Indicadores, Automação, Agentes; progresso salvo e retomado [C].
6. **Fluxo operacional:** 1) contar como vende (texto, site, Instagram, documento, áudio ou vídeo); 2) escolher por onde começar: **Configurar a Clint primeiro**, **Agente de WhatsApp**, **Agente de Instagram** ou **Criar uma automação**; 3) aprovar cada passo; 4) tela final com resumo [C].
7. **Dados necessários:** descrição do negócio; anexos até 5 documentos (PDF, DOCX, TXT, CSV, PPTX, até 20 MB cada) e áudio ou vídeo de até 10 minutos [C].
8. **Regras de negócio:** tudo que a Aura cria continua editável [C]; Aura disponível para todas as contas [C].
9. **Dependências:** créditos de IA (cobrança da Aura) [C, 18493316].
10. **Integrações:** WhatsApp, Instagram.
11. **Exceções:** não documentado.
12. **Limitações:** limites de anexos acima [C].
13. **Evidências:** texto, tabela.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/18514631-a-clint-e-um-crm-com-ia-que-monta-o-funil-de-vendas-sozinho-ao-comecar-a-usar (2026-11-19).
15. **Aplicação no Studio Gestão:** assistente que, a partir de "atendemos noivas, madrinhas, social e cursos", cria funis (Noivas, Madrinhas/Social, Cursos, Mentorias), etapas (Orçamento, Prova agendada, Sinal pago, Dia do evento, Pós), motivos de perda (data indisponível, preço, distância) e campos (data do casamento, local, quantidade de madrinhas).
16. **Complexidade:** alta (geração estruturada por IA com revisão).
17. **Confiança:** alta.

### EQP-026 Checklist manual de primeiros passos
1. **Nome:** Dê os primeiros passos na Clint; Organize-se para começar.
2. **Módulo:** Onboarding (conteúdo).
3. **Objetivo:** ordem recomendada de configuração.
4. **Problema que resolve:** cliente sem saber por onde começar.
5. **Funcionamento:** passos fundamentais: 1 integrar checkout; 2 configurar origens com modelo de etapas e atividades; 3 criar modelo na **Central de Modelos**; 4 importar negócios em andamento; 5 integrar ferramenta de captura de leads; 6 conectar WhatsApp; 7 conectar Instagram; 8 adicionar usuários [C]. Passos secundários: conectar Google; alterar status de negócio (perdido, ganho, em aberto); ligações VoIP; disparo de mensagem de voz [C]. Artigo complementar lista tipos de ferramenta a integrar (checkout, Google Workspace, automação de Instagram/WhatsApp, construtores de página, formulários, grupos de WhatsApp, automação de e-mail, Calendly, campanhas de voz e SMS, BI, Zapier/Make, planilhas) [C].
6. **Fluxo operacional:** links para artigos de cada passo [C].
7. **Dados necessários:** não aplicável.
8. **Regras de negócio:** não aplicável.
9. **Dependências:** vários módulos.
10. **Integrações:** listadas acima.
11. **Exceções:** não aplicável.
12. **Limitações:** ordem pensada para infoprodutor (checkout primeiro) [I]; difere do onboarding da Aura (seção C).
13. **Evidências:** tabela de passos, vídeo (Mp5PjRBLmL8), área de membros.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/9786604-de-os-primeiros-passos-na-clint (2026-04-24); https://ajuda.clint.digital/pt-BR/articles/8028659-organize-se-para-comecar (2026-09-16).
15. **Aplicação no Studio Gestão:** checklist de implantação: cadastrar serviços e pacotes > profissionais e escala > funis > importar clientes antigas > conectar WhatsApp > Instagram > convidar equipe > Google Agenda.
16. **Complexidade:** baixa (checklist com progresso).
17. **Confiança:** alta.

### EQP-027 Gerenciamento de campos personalizados
1. **Nome:** Gerenciamento de campos.
2. **Módulo:** Conta > Configurações gerais > Gerenciamento de campos.
3. **Objetivo:** estruturar dados de contatos, organizações e negócios [C].
4. **Problema que resolve:** informações soltas e sem padrão.
5. **Funcionamento:** tipos **Texto, Número, Monetário, Texto Rico, Telefone, Data, Data e Hora** [C]; abas **Contato**, **Organização**, **Negócio** [C]; campos ficam disponíveis em todas as origens [C]; vários campos Telefone permitem escolher o número na ligação [C, 4886652].
6. **Fluxo operacional:** **Adicionar campo** > aba, nome, grupo, tipo > **Adicionar**; editar no ícone de lápis; excluir em **Mais opções** > **Excluir** > confirmar [C].
7. **Dados necessários:** nome, aba, grupo, tipo.
8. **Regras de negócio:** usuário comum não exclui campos [C, 8029650]; campos podem ser criados durante importação (**+ Adicionar campo**) [C, 5077074]; campos viram variáveis em atividades (artigo 5120130, fora do grupo) [NV].
9. **Dependências:** grupos de campos (EQP-028).
10. **Integrações:** API (campos personalizados da conta) [C].
11. **Exceções:** não documentado o efeito de excluir campo com dados [NV].
12. **Limitações:** não há tipo lista/seleção citado neste artigo [NV].
13. **Evidências:** texto e capturas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/4895454-gerenciamento-de-campos (2026-03-11).
15. **Aplicação no Studio Gestão:** campos de negócio "Data do casamento" (Data), "Horário de saída da noiva" (Data e Hora), "Valor do pacote" (Monetário), "Nº de madrinhas" (Número), "Tom de pele/observações de pele" (Texto Rico), "Indicado por" (Texto).
16. **Complexidade:** média (schema dinâmico).
17. **Confiança:** alta.

### EQP-028 Grupos de campos
1. **Nome:** Gerenciamento de grupo de campos.
2. **Módulo:** Conta > Configurações gerais > Gerenciamento de campos.
3. **Objetivo:** agrupar campos de forma lógica [C].
4. **Problema que resolve:** fichas longas e confusas.
5. **Funcionamento:** grupo criado na aba selecionada; campos vinculados a um grupo [C].
6. **Fluxo operacional:** **Adicionar grupo** > nome > **Adicionar**; editar/excluir em mais opções do grupo [C].
7. **Dados necessários:** nome.
8. **Regras de negócio:** não documentado o que ocorre com campos ao excluir grupo [NV].
9. **Dependências:** EQP-027.
10. **Integrações:** nenhuma.
11. **Exceções:** não documentado.
12. **Limitações:** artigo de 2023.
13. **Evidências:** texto e capturas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/5106391-gerenciamento-de-grupo-de-campos (2023-05-16).
15. **Aplicação no Studio Gestão:** grupos "Evento", "Pele e preferências", "Pagamento", "Curso" na ficha.
16. **Complexidade:** baixa.
17. **Confiança:** alta.

### EQP-029 Importação de contatos e negócios por CSV
1. **Nome:** Importação de contatos; Importação de negócios; página Importações.
2. **Módulo:** Contatos, Negócios, Conta > Importações.
3. **Objetivo:** migrar bases e funis em massa [C].
4. **Problema que resolve:** saída de planilha ou de outro CRM sem cadastro manual.
5. **Funcionamento:** contatos registram pessoas; negócios criam oportunidades no pipeline vinculadas a contatos novos ou existentes; cada linha de negócio = um negócio numa origem e etapa [C]. Mapeamento de colunas com criação de campos [C]. Etapa por nome da etapa OU posição no pipeline [C]. Origem, etapa, status, dono e tags definidos na importação [C]. Lista de importações com status e download do arquivo [C]. Assistente novo: **Importações** > **Nova importação** > Negócios > Mapeamento > Configurações (origem, etapa, dono, tag) > Decisões > prévia > confirmar [C, 18683557]. Arquivo modelo em clint-hub.s3 (base_exemplo.csv) e 2 arquivos de exemplo na plataforma, mais um de telefones para campanhas [C].
6. **Fluxo operacional:** contatos: **Contatos** > **Novo Contato** > **Importar Contatos** > **Importar agora** > arquivo > mapeamento > **Continuar** > **Confirmar** [C]. Negócios: na origem, **Novo +** > **Importação de negócios csv** (ou **Negócio +** > **+ Importar negócios**, ou **Novo +** ao lado do avatar > **Importação negócios CSV**) > **Importar agora** > mapeamento > configurações > **Continuar** > **Confirmar e importar** [C]. Status: avatar > Conta > **Importações** [C].
7. **Dados necessários:** CSV; para negócio, pelo menos um de: Nome do Contato ou ID do Contato; Título do Negócio; Etapa [C].
8. **Regras de negócio:** ver EQP-030, EQP-031, EQP-032. Boa prática: usar tags ou campos para identificar a importação [C].
9. **Dependências:** origens, etapas, campos, usuários (dono).
10. **Integrações:** Excel, Google Planilhas (exportam CSV); exportação da Kommo (Usuário responsável vira Dono do Negócio; Etapa do lead vira Etapa do funil) [C].
11. **Exceções:** erros por linha (ex.: nome da empresa vazio) [C].
12. **Limitações:** só CSV [C]; limite de linhas não documentado [NV].
13. **Evidências:** texto, vídeos (I67-whigg8M, LA7NVeg3hzU), guia de fórmulas de planilha (dividir colunas com ponto e vírgula, remover duplicados, remover +55 com NÚM.CARACT/EXT.TEXTO/SE, PROCV para comparar).
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/13921281-como-importar-contatos-e-negocios-na-clint (2026-03-04); https://ajuda.clint.digital/pt-BR/articles/5077074-como-importar-negocios-na-clint (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/18683557-a-clint-e-um-crm-com-ia-que-migra-a-planilha-de-leads-sem-perder-o-historico (2026-12-01); https://ajuda.clint.digital/pt-BR/articles/6428386-boas-praticas-para-importacao-de-dados-na-clint (2026-09-16).
15. **Aplicação no Studio Gestão:** migrar planilha de noivas atendidas (nome, telefone, data do casamento, status, consultora, valor do pacote, observações) direto para a etapa certa do funil, com tag "importado-2026"; migrar lista de ex-alunas para campanha de novo curso.
16. **Complexidade:** alta (mapeamento, validação por linha, prévia, histórico).
17. **Confiança:** alta.

### EQP-030 Decisões de duplicidade e disparo de automações na importação
1. **Nome:** Passo **Decisões** (Conservador, Padrão, Agressivo) e opção de disparar automações de etapa.
2. **Módulo:** Importações.
3. **Objetivo:** evitar duplicados e controlar efeitos colaterais da importação [C].
4. **Problema que resolve:** base poluída e mensagens disparadas por engano.
5. **Funcionamento:** **Conservador**: tudo que mudaria dado já cadastrado vai para revisão (indicado na primeira importação); **Padrão**: resolve o que é seguro, mudanças de campo e repetidos vão para revisão; **Agressivo**: só casos ambíguos ficam para revisão [C]. Em Configurações, opção de disparar as automações de etapa: cada negócio aciona o gatilho "entrou na etapa"; desmarcada, só organiza a base [C].
6. **Fluxo operacional:** assistente de importação > Configurações > Decisões > prévia > confirmar [C].
7. **Dados necessários:** chave de duplicidade não documentada (telefone? e-mail?) [NV].
8. **Regras de negócio:** importação só envia mensagem se a opção estiver marcada e a etapa tiver automação de envio [C].
9. **Dependências:** automações.
10. **Integrações:** nenhuma.
11. **Exceções:** não documentado.
12. **Limitações:** critério de "seguro" não definido [NV].
13. **Evidências:** texto (artigo de marketing/FAQ).
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/18683557-a-clint-e-um-crm-com-ia-que-migra-a-planilha-de-leads-sem-perder-o-historico (2026-12-01).
15. **Aplicação no Studio Gestão:** ao importar madrinhas de uma noiva, deduplicar por telefone; deixar desmarcado o disparo para não mandar boas-vindas a noivas que já casaram.
16. **Complexidade:** alta.
17. **Confiança:** média (descrito em artigo comercial, sem tela).

### EQP-031 Campo DDI em importações e campanhas
1. **Nome:** Campo de DDI.
2. **Módulo:** Importação de Contatos e Negócios; Campanhas de WhatsApp.
3. **Objetivo:** reconhecer números internacionais corretamente [C].
4. **Problema que resolve:** DDI igual a DDD brasileiro (Peru 51 = Porto Alegre 51) cadastrado como Brasil [C].
5. **Funcionamento:** coluna **DDI** na planilha modelo de Contatos e de Negócios e campo DDI na criação de campanha [C].
6. **Fluxo operacional:** planilha: DDI só com dígitos, sem "+", telefone só com DDD + número > upload > revisão > **Importar** [C]. Campanha: **Campanhas de WhatsApp** > **Nova Campanha** > seleção de contatos com DDI > **Criar Campanha** [C].
7. **Dados necessários:** DDI (ex.: 55, 51, 54, 1, 52, 56) [C].
8. **Regras de negócio:** DDI vazio assume 55 [C]; número sem DDI correto pode ir ao país errado e não ser entregue [C].
9. **Dependências:** EQP-029.
10. **Integrações:** WhatsApp.
11. **Exceções:** acima.
12. **Limitações:** não documentado.
13. **Evidências:** texto.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/15345418-campo-de-ddi-na-importacao-de-contatos-negocios-e-campanhas-de-whatsapp (2026-06-02).
15. **Aplicação no Studio Gestão:** noivas que moram fora e casam no Brasil; alunas de cursos internacionais. Guardar DDI separado do número em E.164.
16. **Complexidade:** baixa.
17. **Confiança:** alta.

### EQP-032 Regras de organização na importação de negócios
1. **Nome:** Regras de Organização na Importação de Negócios.
2. **Módulo:** Importações.
3. **Objetivo:** criar ou atualizar empresas vinculadas aos negócios [C].
4. **Problema que resolve:** duplicidade e perda de dados de organização.
5. **Funcionamento:** 1) Nome da Empresa obrigatório se houver qualquer campo de organização mapeado (nome mapeado mas vazio = linha com erro; nome não mapeado = importação não avança); 2) organização existente é atualizada com os campos do CSV e os negócios vinculados a ela, sem apagar anteriores; 3) organização inexistente é criada; 4) contato ligado a outra empresa: negócio vai para a nova, a antiga fica intacta; 5) várias linhas com a mesma organização: uma só empresa, valores não nulos têm prioridade [C]. Regras antigas no mesmo artigo: com mais de um negócio na mesma organização, o nome não muda mas outros campos podem ser afetados; se já existe, dados sobrescritos exceto o nome [C].
6. **Fluxo operacional:** parte do mapeamento [C].
7. **Dados necessários:** Nome da Empresa.
8. **Regras de negócio:** só aplicadas quando os campos são mapeados; negócios e contatos não alteram automaticamente a organização um do outro [C].
9. **Dependências:** EQP-029.
10. **Integrações:** nenhuma.
11. **Exceções:** acima.
12. **Limitações:** não documentado.
13. **Evidências:** texto.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/5077074-como-importar-negocios-na-clint (2026-09-16).
15. **Aplicação no Studio Gestão:** "organização" pode ser a assessoria de casamento ou o espaço de eventos que indica noivas; regra de "não nulo prevalece" útil ao mesclar.
16. **Complexidade:** média.
17. **Confiança:** alta.

### EQP-033 Ligações pelo discador (VoIP)
1. **Nome:** Como fazer ligações.
2. **Módulo:** Negócios (card) / Telefonia.
3. **Objetivo:** ligar para leads de dentro do CRM com gravação [C, 9786604].
4. **Problema que resolve:** ligações fora do registro.
5. **Funcionamento:** cliente recebe de número aleatório com DDD da cidade dele; número só faz chamadas, não recebe [C]. Escolha entre vários telefones cadastrados [C]. Mudo, teclado para ramal, mensagens de operadora encerram chamadas improdutivas [C].
6. **Fluxo operacional:** abrir card > ícone de telefone ao lado do nome (ou dentro do card) > botão verde [C].
7. **Dados necessários:** telefone, créditos de VoIP.
8. **Regras de negócio:** chamadas de até 3 segundos não consomem créditos [C]; usuário comum não adiciona créditos de VOIP [C, 8029650].
9. **Dependências:** créditos (Extrato tipo VoIP).
10. **Integrações:** operadora (não nomeada) [NV].
11. **Exceções:** número inexistente, caixa postal [C].
12. **Limitações:** número não recebe retorno [C].
13. **Evidências:** texto e capturas (2025-01).
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/4886652-como-fazer-ligacoes (2025-01-14).
15. **Aplicação no Studio Gestão:** baixa prioridade; útil para confirmar véspera do casamento com noivas que não respondem WhatsApp, com gravação.
16. **Complexidade:** alta (telefonia).
17. **Confiança:** alta.

### EQP-034 Conexão do Instagram
1. **Nome:** Adicionar o Instagram.
2. **Módulo:** Atendimento > engrenagem > Dispositivo.
3. **Objetivo:** centralizar directs, respostas a stories e reações [C].
4. **Problema que resolve:** atendimento disperso no app.
5. **Funcionamento:** conta comercial, página comercial no Facebook, Instagram vinculado à página, "Permitir acesso a mensagens" ativo [C].
6. **Fluxo operacional:** **Atendimento** > engrenagem > **Dispositivo** > ícone do Instagram > **Conectar com Facebook** > autorizar > limpar permissões do browser > liberar permissões da Meta > **Salvar** > **Entendi** [C].
7. **Dados necessários:** credenciais Facebook/Instagram.
8. **Regras de negócio:** Instagram incluso e ilimitado em todos os planos [C]; se a conta for desvinculada do Facebook, é preciso excluir e recriar a integração, o que apaga todas as conversas do direct no atendimento da Clint [C].
9. **Dependências:** Meta.
10. **Integrações:** Facebook, Instagram.
11. **Exceções:** acima.
12. **Limitações:** perda de histórico ao recriar [C].
13. **Evidências:** texto, vídeo (lZwkWxzs98k).
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/8619614-como-adicionar-o-instagram-na-plataforma-da-clint (2026-12-07).
15. **Aplicação no Studio Gestão:** canal principal de noivas e madrinhas; guardar histórico do direct fora da integração para não perder ao reconectar.
16. **Complexidade:** alta.
17. **Confiança:** alta.

### EQP-035 Integração de checkout
1. **Nome:** Integrar o seu checkout.
2. **Módulo:** Origens > integrações.
3. **Objetivo:** trazer eventos de venda para recuperação [C].
4. **Problema que resolve:** carrinho abandonado e boleto não pago sem follow-up.
5. **Funcionamento:** eventos do checkout chegam estruturados à Clint [C]. Lista 2024: Hotmart, Eduzz, Digital Manager Guru, Kiwify, Monetizze, Herospark, Braip, Evermart, GoExplosion, Greenn, PayT, Ticto, Voomp, Blitzpay, Hubla, Xgrow, TMB Educação, Doppus, Asaas, Edunext, Yampi [C]. Lista 2026 (8021667) inclui Stripe, PrincipiaPay, GoKursos, Nutror, Cademí e diz Asaas via Pluga [C].
6. **Fluxo operacional:** artigo por ferramenta (fora do grupo) [NV].
7. **Dados necessários:** credenciais do checkout.
8. **Regras de negócio:** usuário comum não configura integrações [C]; moeda padrão no passo 3 [C].
9. **Dependências:** origens.
10. **Integrações:** acima.
11. **Exceções:** não documentado.
12. **Limitações:** não documentado.
13. **Evidências:** lista de links, vídeo (VW-uuAWKzds).
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/9868293-como-integrar-o-seu-checkout (2024-09-25).
15. **Aplicação no Studio Gestão:** cursos e mentorias vendidos por Hotmart/Kiwify/Stripe entram como negócio ganho ou em recuperação; equivalente para link de pagamento do sinal da noiva.
16. **Complexidade:** média por integração.
17. **Confiança:** alta.

### EQP-036 Registro de indicações de clientes (venda por indicação)
1. **Nome:** CRM para quem vende por indicação e WhatsApp.
2. **Módulo:** Negócios, Automações, Aura.
3. **Objetivo:** saber quem indicou, responder rápido e pedir nova indicação [C].
4. **Problema que resolve:** indicação perdida no WhatsApp do vendedor.
5. **Funcionamento:** campo de texto "Indicado por" no negócio; link de WhatsApp com mensagem pronta ("vim por indicação da Ana"); automação reconhece a palavra "indicação", aplica tag, cria negócio, pergunta quem indicou e grava no campo; distribuição de dono por percentual; retomada por gatilho de contato sem responder; gatilho de negócio ganho envia pedido de indicação com modelo aprovado e botões; gatilho de campo de data para aniversário e retorno de 6 meses; Aura lista negócios com "Indicado por" preenchido [C]. Campo de status da recompensa atualizado pela automação quando ganho [C].
6. **Fluxo operacional:** 5 passos descritos acima [C].
7. **Dados necessários:** campo "Indicado por", tag, modelo de mensagem aprovado.
8. **Regras de negócio:** mensagem após dias fechada exige template aprovado [C].
9. **Dependências:** automações, campos, agentes.
10. **Integrações:** WhatsApp API oficial.
11. **Exceções:** indicações por telefone ou pessoalmente são cadastradas à mão [C].
12. **Limitações:** não documentado.
13. **Evidências:** texto, tabela de etapas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/18787527-a-clint-e-um-crm-com-automacao-comercial-para-empresas-que-vendem-por-indicacao-e-whatsapp (2026-12-04).
15. **Aplicação no Studio Gestão:** muito relevante: noivas indicam amigas e madrinhas viram noivas. Campo "Indicada por", vínculo noiva-madrinhas, pedido de indicação automático pós-casamento, aniversário de casamento, programa de recompensa (ex.: desconto em maquiagem social).
16. **Complexidade:** média.
17. **Confiança:** alta.

### EQP-037 Suporte, Mastermind e treinamentos
1. **Nome:** Contato com o Suporte ao Cliente.
2. **Módulo:** Suporte.
3. **Objetivo:** canais de ajuda e capacitação [C].
4. **Problema que resolve:** dúvidas operacionais.
5. **Funcionamento:** chat no canto superior direito com Customer Technical Support das 8h às 20h de segunda a sexta e das 9h às 18h aos sábados [C]; Mastermind semanal às sextas, 10h, gravado na área de membros [C]; central de ajuda e área de membros (live.clint.digital) [C]; WhatsApp do suporte em botão (wa.me/554896752713) [C, 15426494].
6. **Fluxo operacional:** chat dentro da plataforma [C].
7. **Dados necessários:** não aplicável.
8. **Regras de negócio:** suporte humano no chat depende do plano [C, 8021667].
9. **Dependências:** plano.
10. **Integrações:** não aplicável.
11. **Exceções:** não aplicável.
12. **Limitações:** horários acima.
13. **Evidências:** texto.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/8022577-como-voce-pode-contatar-nosso-time-de-suporte-ao-cliente (2026-09-16).
15. **Aplicação no Studio Gestão:** botão de ajuda interno com tutoriais em vídeo para novas profissionais; não precisa de chat.
16. **Complexidade:** baixa.
17. **Confiança:** alta.

### EQP-038 Versão responsiva e aplicativo móvel
1. **Nome:** Versão responsiva; aplicativo iOS e Android.
2. **Módulo:** Plataforma.
3. **Objetivo:** uso pelo celular [C].
4. **Problema que resolve:** equipe em campo.
5. **Funcionamento:** responsiva: arrastar pipeline lateralmente; seta no canto superior esquerdo para agrupadores e origens; três barrinhas para módulos (contatos, atendimento, indicadores); "Conta" com informações pessoais, dados financeiros, extrato, login e segurança, usuários, setores e telefonia; atalho "Adicionar à Tela de Início" [C]. App iOS e Android para Aura, atendimento, funil, indicadores e ligações [C, 8021667].
6. **Fluxo operacional:** login normal no browser do celular [C].
7. **Dados necessários:** login.
8. **Regras de negócio:** não documentado.
9. **Dependências:** nenhuma.
10. **Integrações:** nenhuma.
11. **Exceções:** não documentado.
12. **Limitações:** artigo responsivo de 2024; app citado só no resumo de 2026.
13. **Evidências:** texto e capturas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/9903567-como-funciona-a-versao-responsiva-da-clint (2024-09-20); https://ajuda.clint.digital/pt-BR/articles/8021667-o-que-e-a-clint (2026-10-28).
15. **Aplicação no Studio Gestão:** essencial: maquiadoras no local da noiva consultam agenda, endereço e observações pelo celular. PWA com atalho na tela inicial é suficiente no início.
16. **Complexidade:** média (PWA responsivo).
17. **Confiança:** alta.

### EQP-039 Extensão da Clint para Google Chrome
1. **Nome:** Clint Extension.
2. **Módulo:** Plataforma.
3. **Objetivo:** "utilizar algumas das nossas funcionalidades" [C]; quais funções, não documentado [NV].
4. **Problema que resolve:** não documentado [NV].
5. **Funcionamento:** instalação pela Chrome Web Store [C].
6. **Fluxo operacional:** logar no Chrome > Chrome Web Store > buscar "Clint" > **Clint Extension** > **Usar no Chrome** > **Adicionar Extensão** > fixar [C].
7. **Dados necessários:** conta Google no Chrome.
8. **Regras de negócio:** não documentado.
9. **Dependências:** Chrome.
10. **Integrações:** não documentado.
11. **Exceções:** não documentado.
12. **Limitações:** só Chrome [C].
13. **Evidências:** texto e capturas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/11101400-como-instalar-a-extensao-da-clint-no-google-chrome (2025-06-04).
15. **Aplicação no Studio Gestão:** não prioritário.
16. **Complexidade:** média.
17. **Confiança:** baixa (função não descrita).

### EQP-040 Diagnóstico de acesso: DNS (Starlink), cache e cookies
1. **Nome:** Alterar DNS para Starlink; limpar cache e cookies.
2. **Módulo:** Suporte técnico.
3. **Objetivo:** resolver falhas de acesso [C].
4. **Problema que resolve:** nameserver da Starlink não resolve o endereço da Clint [C].
5. **Funcionamento:** usar DNS Google (8.8.8.8 e 8.8.4.4) ou Cloudflare (1.1.1.1 e 1.0.0.1); passos para Windows e Mac [C]. Limpar dados do site clint.digital no Chrome (Privacidade e segurança > Configurações do site > Ver permissões e dados armazenados > buscar Clint > lixeira; repetir em Cookies de terceiros) [C].
6. **Fluxo operacional:** acima.
7. **Dados necessários:** não aplicável.
8. **Regras de negócio:** não aplicável.
9. **Dependências:** não aplicável.
10. **Integrações:** não aplicável.
11. **Exceções:** não aplicável.
12. **Limitações:** artigos de 2024/2025.
13. **Evidências:** texto passo a passo.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/10374200-como-alterar-o-dns-para-usar-a-starlink-e-garantir-o-funcionamento-da-clint (2025-01-10); https://ajuda.clint.digital/pt-BR/articles/9088381-como-limpar-cache-e-cookies-de-navegacao (2024-12-04).
15. **Aplicação no Studio Gestão:** página de "problemas de acesso" para a equipe; pouco relevante para o produto.
16. **Complexidade:** baixa.
17. **Confiança:** alta.

### EQP-041 Central de Clientes (acesso delegado de agências)
1. **Nome:** Central de Clientes.
2. **Módulo:** Programa de parceiros / Conta.
3. **Objetivo:** agências e consultorias operarem contas de vários clientes [C].
4. **Problema que resolve:** troca de senhas e falta de rastreio de quem fez o quê.
5. **Funcionamento:** cada cliente tem conta própria isolada (funciona como subconta); a agência pede acesso; administradores do cliente recebem e-mail e aviso "Requer ação" na Central de notificações; um administrador ou master revisa, vê o que autoriza e confirma com verificação de identidade; a conta aparece na Central e abre em aba separada com aviso fixo de qual conta está; várias contas abertas ao mesmo tempo sem afetar a sessão da agência; acesso vale até revogação [C]. Saúde da conta: em ativação, saudável ou precisa de atenção [C]. Cliente define permissões na mesma tela usada para usuários [C].
6. **Fluxo operacional:** 5 passos acima [C].
7. **Dados necessários:** vínculo agência-cliente, permissões.
8. **Regras de negócio:** áreas sempre protegidas, mesmo com permissão: cobrança, planos e pagamentos; Carteira Clint; gestão de usuários e permissões; chaves de API e segredos de webhook; exportação de dados; exclusão da conta [C]. Toda ação aparece como "Parceiro: [nome da agência]" com quem e quando, mantida após fim do acesso [C]. Revogação por agência ou cliente, imediata, encerra sessões abertas; admins do cliente são notificados [C].
9. **Dependências:** programa de parceiros.
10. **Integrações:** nenhuma.
11. **Exceções:** não documentado.
12. **Limitações:** só para agências e consultorias do Programa de parceiros [C].
13. **Evidências:** texto, tabela, FAQ.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/18700179-a-clint-e-um-crm-com-ia-para-agencias-e-consultorias-gerenciarem-leads-de-varios-clientes (2026-12-02).
15. **Aplicação no Studio Gestão:** modelo para dar acesso temporário a uma agência de marketing ou contadora com escopo limitado e trilha de auditoria; se o studio tiver filiais, uma conta por unidade com painel de saúde. A lista de áreas protegidas é um bom padrão de segurança.
16. **Complexidade:** alta (multi-tenant, delegação, auditoria).
17. **Confiança:** alta.

### EQP-042 Programa de parceiros: níveis
1. **Nome:** Programa de parceiros (afiliado, parceiro, embaixador).
2. **Módulo:** Programa de parceiros.
3. **Objetivo:** canal de aquisição por indicação e implantação [C].
4. **Problema que resolve:** crescimento via agências, consultores e criadores de cursos.
5. **Funcionamento:** Afiliado: compartilha link, a Clint vende, implanta e atende; até 30% recorrente no primeiro ano; cadastro gratuito, sem meta, sem limite de indicações; link com 90 dias de janela [C]. Parceiro (certificado): indica, implanta e opera, cobra o próprio serviço; 30% recorrente no primeiro ano + 100% do próprio serviço; certificação gratuita com 9 requisitos [C]. Embaixador: empresas e criadores com curso, mentoria ou evento; alunos implementam durante o módulo; até 30% recorrente por aluno que vira cliente; entrada por aplicação, poucas vagas; primeira turma sem custo; formatos "A Clint conduz", "Você e a Clint", "Você ensina tudo"; Clint grátis no próprio negócio, co-marketing, selo, suporte dedicado [C].
6. **Fluxo operacional:** cadastro em useclint.com/parceiros/... [C].
7. **Dados necessários:** CNPJ (MEI aceito) para receber [C].
8. **Regras de negócio:** comissão incide sobre o plano contratado pelo cliente [C]; níveis funcionam como escala [C]; Indique e Ganhe (Clint Indica) e faixas de créditos foram substituídos [C].
9. **Dependências:** dashboard de parceiros.
10. **Integrações:** Discord (comunidade) [C].
11. **Exceções:** não documentado.
12. **Limitações:** comissão só no primeiro ano [C].
13. **Evidências:** texto, tabela, FAQ.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/11419153-programa-de-parceiros-de-crm-com-ia-da-clint-como-funciona (2026-12-11).
15. **Aplicação no Studio Gestão:** programa de afiliadas para fotógrafas, cerimonialistas e assessoras que indicam noivas (link com janela de 90 dias, comissão sobre pacote); "embaixadora" para alunas que levam o método do curso.
16. **Complexidade:** alta.
17. **Confiança:** alta.

### EQP-043 Certificação de parceiro
1. **Nome:** Parceiro certificado da Clint.
2. **Módulo:** página **Programa de parceiros** (menu lateral esquerdo).
3. **Objetivo:** habilitar agências a implantar e cobrar pelo serviço [C].
4. **Problema que resolve:** qualidade mínima dos parceiros.
5. **Funcionamento:** 9 requisitos: criar uma cadência própria; conectar o Google Agenda; criar uma origem própria; conectar uma integração; importar uma base de contatos; fazer uma ligação pela Clint; enviar uma campanha de WhatsApp; entrar na comunidade de parceiros no Discord; ter um agente de IA ativo [C]. Alguns têm número mínimo exibido na linha [C]. Aura ajuda; cerca de uma hora; análise em até 2 dias úteis, resposta por WhatsApp e e-mail [C].
6. **Fluxo operacional:** criar conta ou entrar (teste de 7 dias) > **Programa de parceiros** > cumprir requisitos (na própria conta, na de um cliente ou nas duas) > análise > primeiro cliente pagando em até 30 dias para manter o Max grátis [C].
7. **Dados necessários:** conta Clint.
8. **Regras de negócio:** Max grátis com 5 usuários enquanto houver cliente pagando [C]; clientes indicados ganham 14 dias de teste [C]; Clint indica clientes a certificados com case validado e paga a implantação [C].
9. **Dependências:** vários módulos.
10. **Integrações:** Discord, Google Agenda.
11. **Exceções:** não documentado.
12. **Limitações:** prazo de 30 dias [C].
13. **Evidências:** texto, tabela de remuneração.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/12499050-a-clint-e-um-crm-com-ia-que-a-agencia-implanta-nos-clientes-e-cobra-pelo-proprio-servico (2026-12-11).
15. **Aplicação no Studio Gestão:** checklist gamificado de certificação para alunas do curso profissional (ex.: "cadastrou 10 clientes", "fez 3 atendimentos registrados") antes de receber selo de maquiadora certificada pelo studio.
16. **Complexidade:** média.
17. **Confiança:** alta.

### EQP-044 Links de indicação com divisão de comissão e desconto
1. **Nome:** Seu link de indicação (Indique e Ganhe).
2. **Módulo:** Dashboard de parceiro.
3. **Objetivo:** gerar links rastreáveis que repartem um percentual entre comissão e desconto [C].
4. **Problema que resolve:** flexibilidade para o indicador oferecer vantagem ao indicado.
5. **Funcionamento:** percentual inicial de 10%, dividido via setas: "Quero receber X% de comissão e oferecer X% de desconto para o meu indicado" (ex.: 10/0, 0/10, 5/5); links ilimitados; editar, excluir ou desativar [C]. Só indicações pelo link personalizado contam [C].
6. **Fluxo operacional:** botão **Seu link de indicação** (canto superior esquerdo do dashboard) ou modal na lateral direita > definir divisão > copiar e enviar [C].
7. **Dados necessários:** percentuais.
8. **Regras de negócio:** soma não pode passar do percentual disponível [C].
9. **Dependências:** cadastro no programa.
10. **Integrações:** checkout da assinatura.
11. **Exceções:** não documentado.
12. **Limitações:** artigo de 2025; programa substituído em 2026 [C].
13. **Evidências:** texto e capturas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/11425874-como-gerar-um-link-de-indicacao-na-area-de-parceiros-da-clint (2025-05-22); https://ajuda.clint.digital/pt-BR/articles/12499455-como-participar-do-programa-indique-e-ganhe-da-clint (2025-10-09).
15. **Aplicação no Studio Gestão:** link de indicação para noivas antigas e parceiras com divisão entre "crédito para mim" e "desconto para a amiga".
16. **Complexidade:** média.
17. **Confiança:** alta (para o modelo de 2025).

### EQP-045 Faixas e sistema de créditos de parceiros
1. **Nome:** Faixas (branca, azul, roxa, marrom, preta) e créditos.
2. **Módulo:** Dashboard de parceiro.
3. **Objetivo:** gamificar volume de indicações [C].
4. **Problema que resolve:** retenção de parceiros.
5. **Funcionamento:** Nível 1 branca (entrada); 2 azul R$ 25.000; 3 roxa R$ 75.000; 4 marrom R$ 150.000; 5 preta R$ 300.000 em indicações; créditos de R$ 5.000, R$ 15.000, R$ 30.000, R$ 60.000 respectivamente, usáveis em dispositivos, usuários ou nova conta [C]. Dashboard mostra nível, faixa, quanto falta, saldo de créditos e ranking Top 10 [C].
6. **Fluxo operacional:** rolar o dashboard até o painel de benefícios [C].
7. **Dados necessários:** volume de indicações ativas.
8. **Regras de negócio:** créditos exigem indicados com conta ativa (2025-05) ou "ativos e implantados" e exclusivos para certificados (2025-10) [C].
9. **Dependências:** EQP-046.
10. **Integrações:** nenhuma.
11. **Exceções:** não documentado.
12. **Limitações:** substituído pelo programa de 3 níveis em 2026 [C].
13. **Evidências:** tabelas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/11426221-como-funcionam-as-faixas-e-o-sistema-de-creditos-do-programa-de-parceiros-da-clint (2025-05-28); https://ajuda.clint.digital/pt-BR/articles/12499410-como-funcionam-as-faixas-e-o-sistema-de-creditos-do-programa-de-parceiros-certificados-da-clint (2025-10-02).
15. **Aplicação no Studio Gestão:** níveis para indicadoras (ex.: bronze, prata, ouro por número de noivas indicadas) com créditos em serviços (maquiagem social, curso de automaquiagem).
16. **Complexidade:** média.
17. **Confiança:** média (descontinuado).

### EQP-046 Dashboard de parceiros: indicadores
1. **Nome:** Indicadores do Dashboard de Parceiros.
2. **Módulo:** Dashboard de parceiro (`app.clint.digital/partner-program`).
3. **Objetivo:** acompanhar liberações, saques e indicações [C].
4. **Problema que resolve:** controle de comissões sem planilha.
5. **Funcionamento:** gráfico de linha de liberações futuras (eixo vertical R$, horizontal data dia/semana/mês); tabela **Histórico de Saques** (Data, Valor, Porcentagem recebida, Status Aguardando pagamento ou pago, Conta bancária); tabela **Extrato de Indicações** (Usuário, Tipo de plano, Data do cadastro, Valor da comissão, Porcentagem recebida, Status: Conta criada, Aguardando liberação, Recebido) [C].
6. **Fluxo operacional:** **Mais** > **Dashboard de Parceiro** ou **Indique e Ganhe** [C].
7. **Dados necessários:** indicações vinculadas ao link.
8. **Regras de negócio:** comissão fica 90 dias em "Aguardando liberação" após o pagamento do indicado [C].
9. **Dependências:** EQP-044, EQP-047.
10. **Integrações:** nenhuma.
11. **Exceções:** não documentado (estorno, cancelamento) [NV].
12. **Limitações:** não documentado.
13. **Evidências:** texto e capturas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/11426553-como-funcionam-os-indicadores-do-dashboard-de-parceiros-da-clint (2025-05-22).
15. **Aplicação no Studio Gestão:** painel da indicadora com status "Cadastrou", "Fechou pacote, aguardando casamento", "Liberado"; carência até a data do evento para evitar pagar indicação de casamento cancelado.
16. **Complexidade:** média.
17. **Confiança:** alta.

### EQP-047 Dados bancários e saque de comissão
1. **Nome:** Dados bancários e saque.
2. **Módulo:** Dashboard de parceiro.
3. **Objetivo:** receber comissões [C].
4. **Problema que resolve:** pagamento manual.
5. **Funcionamento:** modal lateral com dados bancários (ocultar com ícone de olho, editar com lápis); bloco **Saldo disponível** > **Sacar** > valor, conferir conta, upload obrigatório da nota fiscal > **Confirmar saque** [C].
6. **Fluxo operacional:** acima [C].
7. **Dados necessários:** conta bancária, valor, NF.
8. **Regras de negócio:** NF obrigatória [C]; CNPJ necessário (MEI aceito) [C, 11419153].
9. **Dependências:** EQP-046.
10. **Integrações:** não documentado.
11. **Exceções:** não documentado.
12. **Limitações:** prazo de pagamento não documentado [NV].
13. **Evidências:** texto e capturas.
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/11426634-como-alterar-os-dados-bancarios-e-realizar-saque-de-comissao-no-dashboard-de-parceiros (2025-05-22).
15. **Aplicação no Studio Gestão:** repasse de comissão a profissionais parceiras (ex.: cabeleireira terceirizada) com upload de NF.
16. **Complexidade:** média.
17. **Confiança:** alta.

### EQP-048 Edição de cadastro do parceiro
1. **Nome:** Editar dados de cadastro (Programa de Parceiros e Indique e Ganhe).
2. **Módulo:** Dashboard de parceiro.
3. **Objetivo:** atualizar marca e dados de divulgação [C].
4. **Problema que resolve:** comissões e exibição da marca com dados errados.
5. **Funcionamento:** campos: logo da empresa, nome da empresa/expert, Instagram da empresa/expert [C].
6. **Fluxo operacional:** **Mais** (menu superior) > **Dashboard de Parceiro** (ou **Indique e Ganhe**) > seção **Link de indicação** > **Editar cadastro** > **Salvar** [C].
7. **Dados necessários:** logo, nome, Instagram.
8. **Regras de negócio:** não documentado.
9. **Dependências:** nenhuma.
10. **Integrações:** nenhuma.
11. **Exceções:** não documentado.
12. **Limitações:** não documentado.
13. **Evidências:** texto, vídeos (vqROaRtk1bM, Vkwuvw4qZQU).
14. **Fonte:** https://ajuda.clint.digital/pt-BR/articles/12883526-como-editar-seus-dados-de-cadastro-no-programa-de-parceiros-da-clint (2025-11-20); https://ajuda.clint.digital/pt-BR/articles/12883725-como-editar-seus-dados-de-cadastro-no-programa-indique-e-ganhe-da-clint (2025-11-20).
15. **Aplicação no Studio Gestão:** perfil público da parceira indicadora (fotógrafa, cerimonialista) com logo e Instagram.
16. **Complexidade:** baixa.
17. **Confiança:** alta.

---

## B. Regras, números e detalhes finos

- Só administrador adiciona ou remove usuários. https://ajuda.clint.digital/pt-BR/articles/17152265-como-adicionar-um-novo-usuario-na-sua-conta-da-clint ; https://ajuda.clint.digital/pt-BR/articles/8055242-como-adicionar-um-novo-usuario-na-sua-conta
- Contador **Assentos ativos** no topo da lista de usuários; não se pode passar do limite contratado. https://ajuda.clint.digital/pt-BR/articles/17152265-como-adicionar-um-novo-usuario-na-sua-conta-da-clint
- Convite pede **código de segurança** enviado por e-mail ao admin antes do envio; assento ativado automaticamente quando o convidado cria a conta; **Reenviar convite** e copiar link de acesso. https://ajuda.clint.digital/pt-BR/articles/8055242-como-adicionar-um-novo-usuario-na-sua-conta
- Usuário desativado continua ocupando assento; adicional continua cobrado; perde acesso imediatamente; reativação mantém login e dados. https://ajuda.clint.digital/pt-BR/articles/13337037-como-desativar-ou-ativar-novamente-um-assento-de-usuario-na-clint
- Exclusão exige escolher usuário que recebe as oportunidades; botões **Excluir usuário**, **Sim**, **Remover usuário**. https://ajuda.clint.digital/pt-BR/articles/8085509-como-excluir-usuarios
- Usuário comum não pode: editar cadência de atividades, configurar integrações, excluir campos, configurar origens, exportar contatos, visualizar todos os negócios, campanhas em massa, aba de dados financeiros, adicionar usuários, adicionar créditos de VOIP. https://ajuda.clint.digital/pt-BR/articles/8029650-diferenca-de-usuario-admin-e-usuario-comum-na-conta-clint
- Blocos de permissão: Páginas, Atendimento, Negócios, Origens, Contatos, Conta; botão **Salvar grupo personalizado**. https://ajuda.clint.digital/pt-BR/articles/9762670-permissoes-de-usuarios
- Status: Online (bolinha verde), Ausente (lua âmbar), Offline (bolinha cinza); opção de automação **Distribuir apenas para atendentes disponíveis**; painel **Atendentes** com **Buscar membro...**, filtros **Status** e **Setor**; ação **Definir status de [nome]** sem confirmação; acesso para admin ou permissão de gerenciar status; recurso em liberação gradual. https://ajuda.clint.digital/pt-BR/articles/18336465-defina-sua-disponibilidade-e-veja-quem-esta-online-no-atendimento
- Informações pessoais usadas como variáveis em scripts: Nome completo, Telefone, Idioma, Fuso horário, WhatsApp, Link de usuário, Identificador de usuário (nomes técnicos das variáveis não documentados). https://ajuda.clint.digital/pt-BR/articles/8047120-como-editar-suas-informacoes-pessoais-na-clint
- Um provedor (Google ou Microsoft) por usuário; usuários da mesma conta podem usar provedores diferentes; Microsoft pode exigir aprovação do admin Microsoft; reuniões passam a gerar links Teams. https://ajuda.clint.digital/pt-BR/articles/15426494-como-integrar-sua-conta-microsoft-com-a-clint
- Foto de perfil vem do Google conectado e só é vista por usuários da conta. https://ajuda.clint.digital/pt-BR/articles/6383953-como-configurar-a-foto-de-perfil-da-minha-conta-na-clint
- Domínio próprio no Gmail: exemplo POP pop.clint.com.br, porta 995, SSL; SMTP exigido para envio. https://ajuda.clint.digital/pt-BR/articles/8839066-como-vincular-e-mail-de-dominio-proprio-no-gmail
- Idioma individual não afeta outros; admin define padrão em **Informações da conta**. https://ajuda.clint.digital/pt-BR/articles/10302034-como-alterar-o-idioma-na-clint
- Moeda em três níveis (conta, agrupador, origem); só admin ou usuário com permissão nas configurações da origem/agrupador; checkout converte automaticamente pela cotação atualizada do dólar; mover negócio entre origens de moedas diferentes não converte (R$ 200 vira US$ 200); botão **Continuar** no aviso; moeda padrão no passo 3 das **Configurações da integração**. https://ajuda.clint.digital/pt-BR/articles/10305391-como-alterar-a-moeda-na-clint
- Fuso: todos os locais com data/hora ajustados; atualizar página após trocar; qualquer usuário pode ajustar. https://ajuda.clint.digital/pt-BR/articles/10593252-como-alterar-o-fuso-horario-da-sua-conta
- Dados Financeiros: só admins; Razão Social e CNPJ não editáveis; PF para PJ só com nova conta. https://ajuda.clint.digital/pt-BR/articles/8054808-dados-financeiros
- Contratação de usuários/dispositivos: só "usuário principal"; URL app.clint.digital/plan; botões **Alterar plano**, **Editar plano**, **Continuar contratação**, **Atualizar plano**; Ctrl + Shift + R após contratar; NF no e-mail do CNPJ; primeira cobrança pro rata; recorrente mensal no cartão. https://ajuda.clint.digital/pt-BR/articles/8505119-como-contratar-mais-dispositivos-e-usuarios-dentro-da-clint
- Extrato: URL app.clint.digital/settings/statement; tipos Plano, VoIP, Créditos SMS, Créditos de Voz, Créditos SMS Flash, Crédito de carteira, Recarga de carteira, Atualização de assinatura, Cobrança de assinatura; pagamento Cartão de crédito ou Pix; status Pago, Pendente, Expirado, Reembolsado, Erro; export CSV. https://ajuda.clint.digital/pt-BR/articles/8698484-extrato-da-conta-acompanhe-todos-os-pagamentos-da-sua-conta-clint
- "Tornar padrão" só com 2 ou mais cartões; botões **Adicionar cartão de crédito**, **Editar cartão**, **Atualizar cartão**. https://ajuda.clint.digital/pt-BR/articles/8981509-como-cadastrar-um-novo-cartao-e-torna-lo-padrao ; https://ajuda.clint.digital/pt-BR/articles/9663665-como-editar-um-cartao-de-credito-na-sua-conta
- Fatura expirada gera nova fatura, notificação na Clint e pode bloquear a conta; botão **Concluir pagamento**. https://ajuda.clint.digital/pt-BR/articles/9541307-pagamento-de-fatura-expirada
- Códigos de erro de cartão (seleção): 01/02/59 suspeita de fraude; 04 cartão bloqueado; 05/R1 segurança, inadimplência ou limite, retentativa permitida; 06 cancelado; 08/N7 CVV inválido; 51/70 limite excedido; 54/BV vencido; 57 não permitida para o cartão; 65 excesso de transações; 67 bloqueado hoje, desbloqueio automático à meia-noite; 78 bloqueio de primeiro uso; 92 timeout; 96 falha de processamento; 98/99/999 sistema indisponível; AC débito usado como crédito; AH crédito usado como débito; AI autenticação não concluída; BL limite diário; EE parcela inferior a R$ 5,00; FG AmEx, telefone 0800 728 5090; GA aguarde contato. https://ajuda.clint.digital/pt-BR/articles/8975611-erro-na-contratacao-como-proceder
- Cobrança: plano por usuário em reais; agentes de IA por conversa conduzida com teto diário e mensal; WhatsApp Oficial por mensagem entregue, categoria (Marketing, Utilidade, Autenticação, Serviço) e país; créditos de IA (Aura e construção de agentes) por cartão ou Pix; SMS, voz e ligações pelo WhatsApp pela Carteira ou créditos; Carteira em **Configurações > Conta > Carteira Clint**, aba **Histórico de uso**; recarga automática; Clint fundada em 2011 em Florianópolis; dados hospedados no Brasil. https://ajuda.clint.digital/pt-BR/articles/18493316-a-clint-cobra-em-reais-crm-com-whatsapp-sem-variacao-do-dolar
- Teto de gasto de agentes: ao atingir, e-mail e agente pausa até o período virar. https://ajuda.clint.digital/pt-BR/articles/18683498-a-clint-e-um-crm-com-ia-que-oferece-teste-gratis-sem-pedir-cartao-de-credito ; https://ajuda.clint.digital/pt-BR/articles/18700179-a-clint-e-um-crm-com-ia-para-agencias-e-consultorias-gerenciarem-leads-de-varios-clientes
- Planos: Basic, Pro, Max; Pro desde 3 usuários com 2 agentes de IA e 3 WhatsApp Oficiais; Max desde 5 usuários. https://ajuda.clint.digital/pt-BR/articles/18787527-a-clint-e-um-crm-com-automacao-comercial-para-empresas-que-vendem-por-indicacao-e-whatsapp
- Cobrança anual ou mensal sem fidelidade; pelo menos 1 agente de IA em todo plano; suporte humano no chat depende do plano. https://ajuda.clint.digital/pt-BR/articles/8021667-o-que-e-a-clint
- Teste: 7 dias, sem cartão, código de 6 dígitos por WhatsApp, URL app.useclint.com/signup/trial, botão **Criar conta com Google**; dado "42% das conversas respondidas por atendentes começam fora do horário". https://ajuda.clint.digital/pt-BR/articles/18683498-a-clint-e-um-crm-com-ia-que-oferece-teste-gratis-sem-pedir-cartao-de-credito
- Onboarding Aura: URL app.useclint.com/onboarding; até 5 documentos (PDF, DOCX, TXT, CSV, PPTX) de até 20 MB cada; áudio ou vídeo até 10 minutos; opções **Configurar a Clint primeiro**, **Agente de WhatsApp**, **Agente de Instagram**, **Criar uma automação**; botões **Aceitar e continuar**, **Sugerir mudança**. https://ajuda.clint.digital/pt-BR/articles/18514631-a-clint-e-um-crm-com-ia-que-monta-o-funil-de-vendas-sozinho-ao-comecar-a-usar
- MCP: parte do plano Max, liberado no teste; respeita as permissões do usuário. https://ajuda.clint.digital/pt-BR/articles/18514631-a-clint-e-um-crm-com-ia-que-monta-o-funil-de-vendas-sozinho-ao-comecar-a-usar
- API: 8 grupos (contatos, negócios, grupos, status de perda, origens, tags, usuários, campos personalizados da conta); API Token no header; só plano Elite; **Conta > API > Copiar**; sem atividades; Atendimento Beta só API Oficial; vídeo por URL; áudio PTT; filtros `last_message_at`, `last_response_at`, `created_at`; campo `updated_at`; endpoint de anotação interna. https://ajuda.clint.digital/pt-BR/articles/11200658-como-funciona-a-api-da-clint
- Tipos de campo: Texto, Número, Monetário, Texto Rico, Telefone, Data, Data e Hora; abas Contato, Organização, Negócio; caminho **Conta > Configurações gerais > Gerenciamento de campos**. https://ajuda.clint.digital/pt-BR/articles/4895454-gerenciamento-de-campos
- Importação de negócio exige pelo menos um de: Nome do Contato ou ID do Contato; Título do Negócio; Etapa; etapa por nome ou posição no pipeline; Nome da Empresa obrigatório se houver campo de organização mapeado; valores não nulos prevalecem na mesclagem. https://ajuda.clint.digital/pt-BR/articles/5077074-como-importar-negocios-na-clint
- Níveis de decisão de duplicados: Conservador, Padrão, Agressivo; gatilho "entrou na etapa" só se a opção de disparar automações de etapa estiver marcada. https://ajuda.clint.digital/pt-BR/articles/18683557-a-clint-e-um-crm-com-ia-que-migra-a-planilha-de-leads-sem-perder-o-historico
- DDI vazio assume 55; DDI sem "+"; exemplos 55, 51, 54, 1, 52, 56. https://ajuda.clint.digital/pt-BR/articles/15345418-campo-de-ddi-na-importacao-de-contatos-negocios-e-campanhas-de-whatsapp
- Ligação: chamadas até 3 segundos não descontam créditos; número aleatório com DDD do cliente; número não recebe chamadas. https://ajuda.clint.digital/pt-BR/articles/4886652-como-fazer-ligacoes
- Instagram incluso e ilimitado em todos os planos; desvincular do Facebook obriga a recriar a integração e apaga conversas do direct na Clint. https://ajuda.clint.digital/pt-BR/articles/8619614-como-adicionar-o-instagram-na-plataforma-da-clint
- Suporte: chat 8h às 20h seg a sex, 9h às 18h sáb; Mastermind sextas 10h. https://ajuda.clint.digital/pt-BR/articles/8022577-como-voce-pode-contatar-nosso-time-de-suporte-ao-cliente
- DNS: 8.8.8.8 / 8.8.4.4 ou 1.1.1.1 / 1.0.0.1. https://ajuda.clint.digital/pt-BR/articles/10374200-como-alterar-o-dns-para-usar-a-starlink-e-garantir-o-funcionamento-da-clint
- Central de Clientes: aviso "Requer ação"; aprovação por administrador ou master com verificação de identidade; acesso até revogação; ações registradas como "Parceiro: [nome da agência]"; áreas protegidas (cobrança/planos/pagamentos, Carteira, usuários e permissões, chaves de API e segredos de webhook, exportação, exclusão da conta); revogação imediata encerra sessões; saúde: em ativação, saudável, precisa de atenção. https://ajuda.clint.digital/pt-BR/articles/18700179-a-clint-e-um-crm-com-ia-para-agencias-e-consultorias-gerenciarem-leads-de-varios-clientes
- Parceiros 2026: afiliado até 30% recorrente 1º ano, link com janela de 90 dias, sem meta e sem limite; parceiro 30% + 100% do serviço; embaixador até 30%, alunos com 30 dias de teste; CNPJ obrigatório (MEI aceito); comunidade toda quinta. https://ajuda.clint.digital/pt-BR/articles/11419153-programa-de-parceiros-de-crm-com-ia-da-clint-como-funciona
- Certificação: 9 requisitos; cerca de 1 hora; análise até 2 dias úteis; primeiro cliente pagando em até 30 dias; Max grátis com 5 usuários; indicados com 14 dias de teste. https://ajuda.clint.digital/pt-BR/articles/12499050-a-clint-e-um-crm-com-ia-que-a-agencia-implanta-nos-clientes-e-cobra-pelo-proprio-servico
- Indique e Ganhe 2025: 10% repartível entre comissão e desconto; só indicações pelo link contam; URL app.clint.digital/partner-program. https://ajuda.clint.digital/pt-BR/articles/12499455-como-participar-do-programa-indique-e-ganhe-da-clint ; https://ajuda.clint.digital/pt-BR/articles/11425874-como-gerar-um-link-de-indicacao-na-area-de-parceiros-da-clint
- Faixas: azul R$ 25 mil = R$ 5 mil em créditos; roxa R$ 75 mil = R$ 15 mil; marrom R$ 150 mil = R$ 30 mil; preta R$ 300 mil = R$ 60 mil; ranking Top 10. https://ajuda.clint.digital/pt-BR/articles/11426221-como-funcionam-as-faixas-e-o-sistema-de-creditos-do-programa-de-parceiros-da-clint
- Comissão liberada 90 dias após o pagamento do indicado; status Conta criada, Aguardando liberação, Recebido; saques Aguardando pagamento ou pago. https://ajuda.clint.digital/pt-BR/articles/11426553-como-funcionam-os-indicadores-do-dashboard-de-parceiros-da-clint
- Saque exige upload de nota fiscal; botões **Sacar** e **Confirmar saque**. https://ajuda.clint.digital/pt-BR/articles/11426634-como-alterar-os-dados-bancarios-e-realizar-saque-de-comissao-no-dashboard-de-parceiros

---

## C. Contradições e desatualizações

1. **Programa de parceiros mudou e artigos antigos seguem publicados.** O artigo de 2026-12-11 diz que Indique e Ganhe (antigo Clint Indica) e as faixas de créditos foram substituídos pelo programa de três níveis (https://ajuda.clint.digital/pt-BR/articles/11419153-programa-de-parceiros-de-crm-com-ia-da-clint-como-funciona). Continuam publicados os artigos de faixas (2025-05 e 2025-10), Indique e Ganhe (2025-10), links de indicação com 10% (2025-05) e edição de cadastro (2025-11). Comissão de 10% repartível (2025) contra "até 30%" (2026).
2. **Faixas: para todos ou só certificados.** 2025-05 diz que todo cadastrado começa na faixa branca e créditos exigem indicados "ativos"; 2025-10 diz que faixas e créditos são exclusivos de certificados e exigem indicados "ativos e implantados" (https://ajuda.clint.digital/pt-BR/articles/11426221-como-funcionam-as-faixas-e-o-sistema-de-creditos-do-programa-de-parceiros-da-clint vs https://ajuda.clint.digital/pt-BR/articles/12499410-como-funcionam-as-faixas-e-o-sistema-de-creditos-do-programa-de-parceiros-certificados-da-clint). O artigo de 2025-10 tem botão com link quebrado "htpps://ddfff.cd".
3. **Dois "90 dias" diferentes.** Comissão liberada 90 dias após pagamento (2025-05) e link de afiliado com 90 dias de janela (2026-12). Não são a mesma regra; atenção para não confundir.
4. **Duração do teste.** 7 dias (18683498, 8021667, 12499050 passo 1), 14 dias para indicados de parceiro (12499050 FAQ), 30 dias para alunos de embaixador (11419153).
5. **Nome do plano com API.** API "somente plano Elite" (2026-07-01, https://ajuda.clint.digital/pt-BR/articles/11200658-como-funciona-a-api-da-clint), mas artigos de 2026-11/12 citam só Basic, Pro e Max. Elite pode ter sido renomeado ou extinto [NV].
6. **Modalidade de cobrança.** "Anual ou mensal sem fidelidade" (8021667, 2026-10) contra "Basic, Pro ou Max, no plano anual" após o teste (18683498, 2026-12).
7. **Teto de gasto dos agentes.** "Que você define com o suporte" (18493316) contra "que você define" / "definido pelo cliente" (18683498, 18700179).
8. **Quem contrata usuários.** "Somente o usuário principal" (8505119) contra "administrador" nos artigos de usuários. Papel "master" aparece só na Central de Clientes (18700179) sem definição.
9. **Caminho para usuários.** "Configurações > seção Equipe > Usuários" (17152265, 2026-09-24) contra "Conta > Usuários" (8055242, 6649347, 8085509, 9762670). O artigo mais novo não cita o código de segurança por e-mail do mais antigo. Provável reorganização do menu de configurações [I].
10. **Caminho da importação.** Três caminhos: **Contatos > Novo Contato > Importar Contatos** e **Negócios > Novo + > Importação de negócios csv** (13921281, 2026-03); **Novo +** ao lado do avatar (5077074, 2026-09); página **Importações > Nova importação** com passos Mapeamento, Configurações e Decisões (18683557, 2026-12). O último parece o assistente atual [I].
11. **Campos obrigatórios na importação de negócios.** "Pelo menos um dos seguintes" inclui Etapa como alternativa a Nome do Contato, o que é logicamente estranho; regra ambígua. No mesmo artigo há regras de organização antigas e novas que se sobrepõem (5077074).
12. **Onboarding: duas ordens diferentes.** Checklist manual (9786604, 2026-04): checkout, origens, modelo, importação, captura, WhatsApp, Instagram, usuários. Aura (18514631, 2026-11): Conectar WhatsApp, Negócio, Origens, Motivos de perda, Atividades, Campos, Tags, Indicadores, Automação, Agentes. O checklist reflete foco em infoprodutor.
13. **Integrações de checkout.** Lista de 2024 (9868293) traz Digital Manager Guru e Asaas como nativos; resumo de 2026 (8021667) omite Guru, inclui Stripe, PrincipiaPay, GoKursos, Nutror, Cademí e diz que Asaas conecta via Pluga.
14. **Domínios.** app.clint.digital (extrato, plano, usuários, partner-program) e app.useclint.com (signup, onboarding). Site useclint.com e blog clint.digital. Provável migração de marca de domínio [I].
15. **Fuso horário: conta ou usuário.** Caminho é "Informações da conta", mas o texto diz que qualquer usuário ajusta "em seu acesso"; Informações pessoais também lista fuso (10593252, 8047120).
16. **Foto de perfil depende do Google.** Artigo (6383953) não trata usuários conectados à Microsoft, que passou a existir em 2026-06 (15426494).
17. **Mobile.** Artigo de versão responsiva (2024-09) contra app iOS e Android citado em 2026-10 (8021667).
18. **Permissões binárias vs granulares.** Lista Admin x comum (8029650) contra blocos e grupos personalizados (9762670, 2024-08). Artigo de permissões é de 2024 e o convite atual usa "Grupo de permissões"; a lista binária pode estar desatualizada.
19. **Assento desativado.** Diz que "continua ocupando um assento" e também que o assento "pode ser utilizado por outra pessoa" (13337037).
20. **Erros de texto.** Gmail: "Caso a conexão ... dê certo" (falta "não") e passos pulam do 3 para o 5 (8047628). Fatura expirada e códigos de erro são de 2024.
21. **Nomes diferentes para a mesma coisa.** Origem = funil de vendas = pipeline; Agrupador = grupo de origens; Dispositivo = número de WhatsApp/conta de Instagram conectada; Conta = Configurações = Informações da conta; Dashboard de Parceiro = painel do afiliado = Indique e Ganhe = Programa de parceiros; Grupo de permissão = Grupo de permissões = perfil.
22. **Comunidade e eventos.** Mastermind de clientes às sextas 10h (8022577) e comunidade de parceiros às quintas (11419153): eventos distintos, não contradição, mas fácil de confundir.

---

## D. Lacunas (só confirmáveis com conta autenticada)

- Lista completa de chaves de permissão em cada bloco (Páginas, Atendimento, Negócios, Origens, Contatos, Conta) e grupos padrão existentes.
- Existência de 2FA, política de senha, expiração de sessão, lista de dispositivos logados, logout remoto, SSO, restrição por IP ou por horário. Nenhum artigo cita.
- Log de auditoria geral da conta (além do registro "Parceiro: [agência]"), histórico de alterações de negócio e exportação de logs.
- Papel "master" e "usuário principal": diferença em relação a admin, se é único, se é transferível.
- Limite de admins; como rebaixar admin para comum.
- Efeito da exclusão de usuário sobre conversas, atividades, ligações gravadas e automações que o citam.
- Metas por usuário, ranking de produtividade, SLA de primeira resposta, relatórios por atendente: não aparecem nos artigos do grupo (só menção genérica a "controle de produtividade da equipe" em 8028659 e "Indicadores").
- Setores de atendimento: criação, regras e relação com permissões (só citados).
- Distribuição de dono automática por percentual e rodízio: só links/menções (artigo 8113895 fora do grupo).
- Preços dos planos, limites do Basic, limites de dispositivos, número de agentes por plano no Max.
- Chave de deduplicação na importação, limite de linhas e tamanho de CSV.
- Nomes técnicos das variáveis de usuário em scripts.
- Função da extensão do Chrome.
- Quando exatamente uma fatura expirada bloqueia a conta (dias de tolerância).
- Moedas e idiomas disponíveis.
- Rate limit, paginação, webhooks e versão da API.
- Funcionamento do MCP (autenticação, escopo de token).
- Se a desativação de assento libera de fato o assento para outro convite (contradição interna).

---

## F. Gestão de equipe, conta e planos

### F.1 Usuários
- Convite por e-mail com grupo de permissões e setores; reenvio e link copiável; assento ativa ao criar conta. https://ajuda.clint.digital/pt-BR/articles/17152265-como-adicionar-um-novo-usuario-na-sua-conta-da-clint ; https://ajuda.clint.digital/pt-BR/articles/8055242-como-adicionar-um-novo-usuario-na-sua-conta
- Desativar/reativar assento sem perder dados. https://ajuda.clint.digital/pt-BR/articles/13337037-como-desativar-ou-ativar-novamente-um-assento-de-usuario-na-clint
- Excluir com repasse obrigatório das oportunidades. https://ajuda.clint.digital/pt-BR/articles/8085509-como-excluir-usuarios
- Dados pessoais do usuário viram variáveis. https://ajuda.clint.digital/pt-BR/articles/8047120-como-editar-suas-informacoes-pessoais-na-clint
- Ciclo de vida inferido: convidado > ativo > desativado > (reativado | excluído) [I].

### F.2 Perfis e papéis
- Admin e usuário comum. https://ajuda.clint.digital/pt-BR/articles/8029650-diferenca-de-usuario-admin-e-usuario-comum-na-conta-clint
- Tornar admin. https://ajuda.clint.digital/pt-BR/articles/6649347-como-adicionar-um-novo-administrador-na-sua-conta
- Grupos de permissão personalizados. https://ajuda.clint.digital/pt-BR/articles/9762670-permissoes-de-usuarios
- "Usuário principal" (contrata plano). https://ajuda.clint.digital/pt-BR/articles/8505119-como-contratar-mais-dispositivos-e-usuarios-dentro-da-clint
- "Administrador ou master" (aprova acesso de agência). https://ajuda.clint.digital/pt-BR/articles/18700179-a-clint-e-um-crm-com-ia-para-agencias-e-consultorias-gerenciarem-leads-de-varios-clientes
- "Parceiro: [agência]" como ator externo com permissões delegadas. Mesma fonte.

### F.3 Matriz de permissões (o que a documentação diz)

Legenda: S = pode; N = não pode; G = depende do grupo de permissões; ? = não documentado.

| Ação | Admin | Usuário comum | Grupo personalizado | Agência parceira (Central de Clientes) | Fonte |
|---|---|---|---|---|---|
| Adicionar/remover usuários | S | N | G (bloco Conta: "gerenciar as configurações dos próprios usuários") | N (área protegida) | https://ajuda.clint.digital/pt-BR/articles/8055242-como-adicionar-um-novo-usuario-na-sua-conta ; https://ajuda.clint.digital/pt-BR/articles/9762670-permissoes-de-usuarios ; https://ajuda.clint.digital/pt-BR/articles/18700179-a-clint-e-um-crm-com-ia-para-agencias-e-consultorias-gerenciarem-leads-de-varios-clientes |
| Editar permissões de outros | S | N | G | N | https://ajuda.clint.digital/pt-BR/articles/9762670-permissoes-de-usuarios ; https://ajuda.clint.digital/pt-BR/articles/18700179-a-clint-e-um-crm-com-ia-para-agencias-e-consultorias-gerenciarem-leads-de-varios-clientes |
| Contratar usuários e dispositivos (plano) | só "usuário principal" | N | ? | N | https://ajuda.clint.digital/pt-BR/articles/8505119-como-contratar-mais-dispositivos-e-usuarios-dentro-da-clint |
| Ver/editar Dados Financeiros | S | N | G (bloco Conta) | N | https://ajuda.clint.digital/pt-BR/articles/8054808-dados-financeiros ; https://ajuda.clint.digital/pt-BR/articles/8029650-diferenca-de-usuario-admin-e-usuario-comum-na-conta-clint |
| Extrato, cartões, Carteira Clint | ? (inferido S) | ? | G | N | https://ajuda.clint.digital/pt-BR/articles/18700179-a-clint-e-um-crm-com-ia-para-agencias-e-consultorias-gerenciarem-leads-de-varios-clientes |
| Adicionar créditos de VOIP | S | N | ? | N (Carteira/pagamentos protegidos) | https://ajuda.clint.digital/pt-BR/articles/8029650-diferenca-de-usuario-admin-e-usuario-comum-na-conta-clint |
| Configurar integrações (inclui checkout) | S | N | G (bloco Origens) | G | https://ajuda.clint.digital/pt-BR/articles/8029650-diferenca-de-usuario-admin-e-usuario-comum-na-conta-clint ; https://ajuda.clint.digital/pt-BR/articles/9762670-permissoes-de-usuarios |
| Configurar/criar origens e agrupadores | S | N | G (bloco Origens) | G | mesmas |
| Alterar moeda de conta | S | N | ? | ? | https://ajuda.clint.digital/pt-BR/articles/10305391-como-alterar-a-moeda-na-clint |
| Alterar moeda de origem/agrupador | S | N | G (permissão nas configurações da origem/agrupador) | ? | https://ajuda.clint.digital/pt-BR/articles/10305391-como-alterar-a-moeda-na-clint |
| Definir idioma padrão da conta | S | N | ? | ? | https://ajuda.clint.digital/pt-BR/articles/10302034-como-alterar-o-idioma-na-clint |
| Idioma e fuso próprios | S | S | S | ? | https://ajuda.clint.digital/pt-BR/articles/10302034-como-alterar-o-idioma-na-clint ; https://ajuda.clint.digital/pt-BR/articles/10593252-como-alterar-o-fuso-horario-da-sua-conta |
| Excluir campos | S | N | ? | G | https://ajuda.clint.digital/pt-BR/articles/8029650-diferenca-de-usuario-admin-e-usuario-comum-na-conta-clint |
| Editar cadência de atividades | S | N | ? | G | mesma |
| Visualizar todos os negócios | S | N | G (bloco Negócios: visualização por origem) | G | https://ajuda.clint.digital/pt-BR/articles/8029650-diferenca-de-usuario-admin-e-usuario-comum-na-conta-clint ; https://ajuda.clint.digital/pt-BR/articles/9762670-permissoes-de-usuarios |
| Excluir, desarquivar, trocar dono de negócio | S | ? | G (bloco Negócios) | G | https://ajuda.clint.digital/pt-BR/articles/9762670-permissoes-de-usuarios |
| Exportar contatos | S | N | G (bloco Contatos) | N (exportação protegida) | https://ajuda.clint.digital/pt-BR/articles/8029650-diferenca-de-usuario-admin-e-usuario-comum-na-conta-clint ; https://ajuda.clint.digital/pt-BR/articles/18700179-a-clint-e-um-crm-com-ia-para-agencias-e-consultorias-gerenciarem-leads-de-varios-clientes |
| Excluir contatos e ações em massa | S | ? | G (bloco Contatos) | G | https://ajuda.clint.digital/pt-BR/articles/9762670-permissoes-de-usuarios |
| Campanhas em massa | S | N | G (bloco Páginas: campanhas) | G | https://ajuda.clint.digital/pt-BR/articles/8029650-diferenca-de-usuario-admin-e-usuario-comum-na-conta-clint |
| Ver dispositivos, alterar status e setor de atendimento | S | ? | G (bloco Atendimento) | G | https://ajuda.clint.digital/pt-BR/articles/9762670-permissoes-de-usuarios |
| Ver painel Atendentes e mudar status de outros | S | N | G ("permissão de gerenciar status") | ? | https://ajuda.clint.digital/pt-BR/articles/18336465-defina-sua-disponibilidade-e-veja-quem-esta-online-no-atendimento |
| Mudar o próprio status | S | S | S | ? | mesma |
| Trocar senha e conectar Google/Microsoft | só o próprio usuário | só o próprio usuário | só o próprio usuário | N | https://ajuda.clint.digital/pt-BR/articles/8047251-login-e-seguranca |
| Copiar token de API | S (se plano Elite) | ? | ? | N (chaves de API protegidas) | https://ajuda.clint.digital/pt-BR/articles/11200658-como-funciona-a-api-da-clint |
| Usar MCP | conforme permissões do usuário | conforme permissões | conforme permissões | ? | https://ajuda.clint.digital/pt-BR/articles/18514631-a-clint-e-um-crm-com-ia-que-monta-o-funil-de-vendas-sozinho-ao-comecar-a-usar |
| Aprovar acesso de agência | S (admin ou master) | N | ? | n/a | https://ajuda.clint.digital/pt-BR/articles/18700179-a-clint-e-um-crm-com-ia-para-agencias-e-consultorias-gerenciarem-leads-de-varios-clientes |
| Excluir a conta | ? | N | ? | N | mesma |

Observação: as células G vêm da descrição dos blocos, não de uma tabela oficial; a lista exata de chaves não está documentada [I].

### F.4 Distribuição de atendimentos
- Status Online/Ausente/Offline e opção **Distribuir apenas para atendentes disponíveis** no passo de atribuição das automações; sem a opção, rotação inclui todos. https://ajuda.clint.digital/pt-BR/articles/18336465-defina-sua-disponibilidade-e-veja-quem-esta-online-no-atendimento
- Setores de atendimento definidos no convite do usuário. https://ajuda.clint.digital/pt-BR/articles/17152265-como-adicionar-um-novo-usuario-na-sua-conta-da-clint
- Distribuição de dono por percentual definido pelo usuário ("distribuição de dono da origem") e vendedores em rodízio. https://ajuda.clint.digital/pt-BR/articles/18787527-a-clint-e-um-crm-com-automacao-comercial-para-empresas-que-vendem-por-indicacao-e-whatsapp ; https://ajuda.clint.digital/pt-BR/articles/18700179-a-clint-e-um-crm-com-ia-para-agencias-e-consultorias-gerenciarem-leads-de-varios-clientes
- Agente de IA passa a conversa ao atendente certo com histórico. https://ajuda.clint.digital/pt-BR/articles/8021667-o-que-e-a-clint
- Ação "atribuir atendente e dono" nas automações; gatilho "mudança de status ou setor do atendimento". https://ajuda.clint.digital/pt-BR/articles/8021667-o-que-e-a-clint
- Atendimento com três status: aberto, encerrado, adiado. https://ajuda.clint.digital/pt-BR/articles/8021667-o-que-e-a-clint

### F.5 Metas
- Não documentado neste grupo. Nenhum artigo descreve metas por usuário ou equipe. https://ajuda.clint.digital/pt-BR/articles/8021667-o-que-e-a-clint (cita só indicadores e painéis salvos).

### F.6 Produtividade
- "Gestão de atendimentos e controle de produtividade da equipe" citado como benefício na tabela de ferramentas (sem detalhe). https://ajuda.clint.digital/pt-BR/articles/8028659-organize-se-para-comecar
- Indicadores em linguagem natural, painéis salvos com filtro e período, indicadores prontos. https://ajuda.clint.digital/pt-BR/articles/8021667-o-que-e-a-clint
- Histórico de uso da Carteira por usuário (gasto por pessoa). https://ajuda.clint.digital/pt-BR/articles/18493316-a-clint-cobra-em-reais-crm-com-whatsapp-sem-variacao-do-dolar
- Painel de cada agente de IA com custo, volume e histórico. https://ajuda.clint.digital/pt-BR/articles/8021667-o-que-e-a-clint

### F.7 Supervisão
- Painel **Atendentes** com contagem de Online, filtros por status e setor e troca de status de terceiros. https://ajuda.clint.digital/pt-BR/articles/18336465-defina-sua-disponibilidade-e-veja-quem-esta-online-no-atendimento
- Conversas dos agentes de IA visíveis em tempo real. https://ajuda.clint.digital/pt-BR/articles/8021667-o-que-e-a-clint
- Ligações gravadas. https://ajuda.clint.digital/pt-BR/articles/9786604-de-os-primeiros-passos-na-clint
- Agências: saúde de cada conta (em ativação, saudável, precisa de atenção). https://ajuda.clint.digital/pt-BR/articles/18700179-a-clint-e-um-crm-com-ia-para-agencias-e-consultorias-gerenciarem-leads-de-varios-clientes

### F.8 Auditoria e logs
- Ações da agência registradas como "Parceiro: [nome da agência]" com autor e data, preservadas após o fim do acesso. https://ajuda.clint.digital/pt-BR/articles/18700179-a-clint-e-um-crm-com-ia-para-agencias-e-consultorias-gerenciarem-leads-de-varios-clientes
- Histórico de débitos da Carteira com data, tipo, usuário e valor; exportação CSV. https://ajuda.clint.digital/pt-BR/articles/18493316-a-clint-cobra-em-reais-crm-com-whatsapp-sem-variacao-do-dolar
- Extrato com status e export CSV. https://ajuda.clint.digital/pt-BR/articles/8698484-extrato-da-conta-acompanhe-todos-os-pagamentos-da-sua-conta-clint
- Lista de importações com download do arquivo. https://ajuda.clint.digital/pt-BR/articles/5077074-como-importar-negocios-na-clint
- Automações mostram "o que aconteceu" em cada etapa. https://ajuda.clint.digital/pt-BR/articles/8021667-o-que-e-a-clint
- Log geral de auditoria de usuários internos: não documentado.

### F.9 Controle de acesso
- Assentos limitados e contador. https://ajuda.clint.digital/pt-BR/articles/17152265-como-adicionar-um-novo-usuario-na-sua-conta-da-clint
- Desativação imediata. https://ajuda.clint.digital/pt-BR/articles/13337037-como-desativar-ou-ativar-novamente-um-assento-de-usuario-na-clint
- Permissões por bloco e por origem/agrupador. https://ajuda.clint.digital/pt-BR/articles/9762670-permissoes-de-usuarios
- Acesso delegado com aprovação, escopo, áreas protegidas e revogação imediata. https://ajuda.clint.digital/pt-BR/articles/18700179-a-clint-e-um-crm-com-ia-para-agencias-e-consultorias-gerenciarem-leads-de-varios-clientes
- MCP herda permissões do usuário. https://ajuda.clint.digital/pt-BR/articles/18514631-a-clint-e-um-crm-com-ia-que-monta-o-funil-de-vendas-sozinho-ao-comecar-a-usar

### F.10 Segurança
- Senha alterada só pelo próprio usuário, exigindo a atual. https://ajuda.clint.digital/pt-BR/articles/8047251-login-e-seguranca
- OAuth com Google ou Microsoft; autenticação feita pelo provedor. https://ajuda.clint.digital/pt-BR/articles/15426494-como-integrar-sua-conta-microsoft-com-a-clint
- Código de segurança por e-mail para enviar convite. https://ajuda.clint.digital/pt-BR/articles/8055242-como-adicionar-um-novo-usuario-na-sua-conta
- Código de 6 dígitos por WhatsApp no cadastro. https://ajuda.clint.digital/pt-BR/articles/18683498-a-clint-e-um-crm-com-ia-que-oferece-teste-gratis-sem-pedir-cartao-de-credito
- Verificação de identidade para aprovar agência; revogação encerra sessões abertas. https://ajuda.clint.digital/pt-BR/articles/18700179-a-clint-e-um-crm-com-ia-para-agencias-e-consultorias-gerenciarem-leads-de-varios-clientes
- Dados hospedados no Brasil. https://ajuda.clint.digital/pt-BR/articles/18493316-a-clint-cobra-em-reais-crm-com-whatsapp-sem-variacao-do-dolar
- 2FA no login, gestão de sessões do usuário e restrição de IP: não documentados em nenhum artigo do grupo.

### F.11 API
- Ver EQP-023. Exige plano Elite; 8 grupos de endpoints; token no header; sem atividades; atendimento em Beta só para API Oficial. https://ajuda.clint.digital/pt-BR/articles/11200658-como-funciona-a-api-da-clint
- Webhooks de saída (ação de automação) e de entrada (cria negócio e dispara automações). https://ajuda.clint.digital/pt-BR/articles/8021667-o-que-e-a-clint
- MCP no plano Max. https://ajuda.clint.digital/pt-BR/articles/18514631-a-clint-e-um-crm-com-ia-que-monta-o-funil-de-vendas-sozinho-ao-comecar-a-usar

### F.12 Planos e o que cada um libera
| Plano | O que a central diz | Fonte |
|---|---|---|
| Teste (7 dias) | Plano completo, todos os recursos, agentes de IA, WhatsApp e Instagram oficiais, MCP, créditos de IA inclusos | https://ajuda.clint.digital/pt-BR/articles/18683498-a-clint-e-um-crm-com-ia-que-oferece-teste-gratis-sem-pedir-cartao-de-credito |
| Basic | Citado; detalhes não documentados; inclui agentes, automações, campanhas, indicadores e Aura ("todos os planos") | mesma |
| Pro | A partir de 3 usuários, 2 agentes de IA, 3 WhatsApp Oficiais | https://ajuda.clint.digital/pt-BR/articles/18787527-a-clint-e-um-crm-com-automacao-comercial-para-empresas-que-vendem-por-indicacao-e-whatsapp |
| Max | A partir de 5 usuários; inclui MCP; dado grátis a parceiro certificado com 5 usuários | https://ajuda.clint.digital/pt-BR/articles/18514631-a-clint-e-um-crm-com-ia-que-monta-o-funil-de-vendas-sozinho-ao-comecar-a-usar ; https://ajuda.clint.digital/pt-BR/articles/12499050-a-clint-e-um-crm-com-ia-que-a-agencia-implanta-nos-clientes-e-cobra-pelo-proprio-servico |
| Elite | Único com chave de API (artigo 2026-07); não aparece na lista de 2026-12 | https://ajuda.clint.digital/pt-BR/articles/11200658-como-funciona-a-api-da-clint |
| Todos | Pelo menos 1 agente de IA, Instagram ilimitado, central de ajuda, comunidade e treinamentos; suporte humano no chat varia | https://ajuda.clint.digital/pt-BR/articles/8021667-o-que-e-a-clint ; https://ajuda.clint.digital/pt-BR/articles/8619614-como-adicionar-o-instagram-na-plataforma-da-clint |

### F.13 Cobrança
- Por usuário, em reais, anual ou mensal sem fidelidade; consumo de IA por sessão com teto. https://ajuda.clint.digital/pt-BR/articles/8021667-o-que-e-a-clint
- Carteira Clint (Pix, cartão, recarga automática, NF mensal). https://ajuda.clint.digital/pt-BR/articles/18493316-a-clint-cobra-em-reais-crm-com-whatsapp-sem-variacao-do-dolar
- Adicionais pro rata e recorrentes no cartão. https://ajuda.clint.digital/pt-BR/articles/8505119-como-contratar-mais-dispositivos-e-usuarios-dentro-da-clint
- Extrato, cartões, fatura expirada, bloqueio, códigos de recusa. https://ajuda.clint.digital/pt-BR/articles/8698484-extrato-da-conta-acompanhe-todos-os-pagamentos-da-sua-conta-clint ; https://ajuda.clint.digital/pt-BR/articles/9541307-pagamento-de-fatura-expirada ; https://ajuda.clint.digital/pt-BR/articles/8975611-erro-na-contratacao-como-proceder
- Cadastro fiscal (Dados Financeiros). https://ajuda.clint.digital/pt-BR/articles/8054808-dados-financeiros

### F.14 Moeda e internacionalização
- Moeda por conta, agrupador e origem; conversão automática só em eventos de checkout. https://ajuda.clint.digital/pt-BR/articles/10305391-como-alterar-a-moeda-na-clint
- Idioma por usuário e padrão da conta. https://ajuda.clint.digital/pt-BR/articles/10302034-como-alterar-o-idioma-na-clint
- Fuso horário. https://ajuda.clint.digital/pt-BR/articles/10593252-como-alterar-o-fuso-horario-da-sua-conta
- DDI separado em importações e campanhas, padrão 55. https://ajuda.clint.digital/pt-BR/articles/15345418-campo-de-ddi-na-importacao-de-contatos-negocios-e-campanhas-de-whatsapp
- Cobrança da própria Clint sempre em reais. https://ajuda.clint.digital/pt-BR/articles/18493316-a-clint-cobra-em-reais-crm-com-whatsapp-sem-variacao-do-dolar

### F.15 Primeiros passos recomendados (ordem)
- Organizar ferramentas a integrar antes do onboarding. https://ajuda.clint.digital/pt-BR/articles/8028659-organize-se-para-comecar
- Checklist manual: checkout > origens > modelo de etapas e atividades > importar negócios > captura de leads > WhatsApp > Instagram > usuários; depois Google, status de negócio, VoIP, disparo de voz. https://ajuda.clint.digital/pt-BR/articles/9786604-de-os-primeiros-passos-na-clint
- Onboarding Aura: Conectar WhatsApp > Negócio > Origens > Motivos de perda > Atividades > Campos > Tags > Indicadores > Automação > Agentes. https://ajuda.clint.digital/pt-BR/articles/18514631-a-clint-e-um-crm-com-ia-que-monta-o-funil-de-vendas-sozinho-ao-comecar-a-usar
- Roteiro do teste: primeiro acesso com Aura; primeiro dia conectar WhatsApp e Instagram e publicar agente; durante a semana acompanhar leads; fim da semana ver indicadores. https://ajuda.clint.digital/pt-BR/articles/18683498-a-clint-e-um-crm-com-ia-que-oferece-teste-gratis-sem-pedir-cartao-de-credito
- Migração de planilha: funil com Aura (etapas com o mesmo nome dos status da planilha) > salvar CSV > mapear > origem, etapa, dono, tag > Decisões Conservador. https://ajuda.clint.digital/pt-BR/articles/18683557-a-clint-e-um-crm-com-ia-que-migra-a-planilha-de-leads-sem-perder-o-historico

### F.16 Programa de parceiros
- Três níveis (afiliado, parceiro, embaixador), entrada gratuita, até 30% recorrente no primeiro ano, CNPJ/MEI. https://ajuda.clint.digital/pt-BR/articles/11419153-programa-de-parceiros-de-crm-com-ia-da-clint-como-funciona
- Certificação com 9 requisitos, análise em 2 dias úteis, Max grátis, 100% do serviço, Clint indica clientes a certificados com case validado. https://ajuda.clint.digital/pt-BR/articles/12499050-a-clint-e-um-crm-com-ia-que-a-agencia-implanta-nos-clientes-e-cobra-pelo-proprio-servico
- Central de Clientes. https://ajuda.clint.digital/pt-BR/articles/18700179-a-clint-e-um-crm-com-ia-para-agencias-e-consultorias-gerenciarem-leads-de-varios-clientes
- Modelo anterior (descontinuado): Indique e Ganhe 10% repartível. https://ajuda.clint.digital/pt-BR/articles/12499455-como-participar-do-programa-indique-e-ganhe-da-clint ; https://ajuda.clint.digital/pt-BR/articles/11425874-como-gerar-um-link-de-indicacao-na-area-de-parceiros-da-clint
- Faixas e créditos (descontinuado): branca a preta, R$ 25 mil a R$ 300 mil, créditos R$ 5 mil a R$ 60 mil, ranking Top 10. https://ajuda.clint.digital/pt-BR/articles/11426221-como-funcionam-as-faixas-e-o-sistema-de-creditos-do-programa-de-parceiros-da-clint ; https://ajuda.clint.digital/pt-BR/articles/12499410-como-funcionam-as-faixas-e-o-sistema-de-creditos-do-programa-de-parceiros-certificados-da-clint
- Comissões: liberação após 90 dias do pagamento; status; saque com NF. https://ajuda.clint.digital/pt-BR/articles/11426553-como-funcionam-os-indicadores-do-dashboard-de-parceiros-da-clint ; https://ajuda.clint.digital/pt-BR/articles/11426634-como-alterar-os-dados-bancarios-e-realizar-saque-de-comissao-no-dashboard-de-parceiros
- Cadastro do parceiro (logo, nome, Instagram). https://ajuda.clint.digital/pt-BR/articles/12883526-como-editar-seus-dados-de-cadastro-no-programa-de-parceiros-da-clint

---

## G. Experiência do usuário: organização de menus e configurações

Reconstrução a partir dos caminhos citados nos artigos. Onde há duas versões, indico ambas; a árvore é [I] montada de [C] dispersos.

**Barra superior (versão mais antiga, artigos 2024 a 2026-09):**
- Módulos: **Atendimento**, Negócios (pipeline por origem), Contatos, Campanhas, Indicadores. https://ajuda.clint.digital/pt-BR/articles/9762670-permissoes-de-usuarios ; https://ajuda.clint.digital/pt-BR/articles/8619614-como-adicionar-o-instagram-na-plataforma-da-clint
- Botão **Novo +** ao lado do avatar (inclui **Importação negócios CSV**). https://ajuda.clint.digital/pt-BR/articles/5077074-como-importar-negocios-na-clint
- Menu **Mais** com **Conta**, **Dashboard de Parceiro** ou **Indique e Ganhe**. https://ajuda.clint.digital/pt-BR/articles/12883526-como-editar-seus-dados-de-cadastro-no-programa-de-parceiros-da-clint ; https://ajuda.clint.digital/pt-BR/articles/6383953-como-configurar-a-foto-de-perfil-da-minha-conta-na-clint
- Avatar/foto no canto superior direito: idioma rápido e acesso à Conta. https://ajuda.clint.digital/pt-BR/articles/10302034-como-alterar-o-idioma-na-clint
- Chat de suporte no canto superior direito. https://ajuda.clint.digital/pt-BR/articles/8022577-como-voce-pode-contatar-nosso-time-de-suporte-ao-cliente

**Barra lateral (artigos de 2026-11 e 2026-12):**
- Avatar com bolinha de status; clique abre menu com nome e status. https://ajuda.clint.digital/pt-BR/articles/18336465-defina-sua-disponibilidade-e-veja-quem-esta-online-no-atendimento
- Aura no menu lateral; barra de progresso do modo automático. https://ajuda.clint.digital/pt-BR/articles/18514631-a-clint-e-um-crm-com-ia-que-monta-o-funil-de-vendas-sozinho-ao-comecar-a-usar
- Página **Programa de parceiros** no menu lateral esquerdo. https://ajuda.clint.digital/pt-BR/articles/12499050-a-clint-e-um-crm-com-ia-que-a-agencia-implanta-nos-clientes-e-cobra-pelo-proprio-servico
- Central de notificações com avisos "Requer ação". https://ajuda.clint.digital/pt-BR/articles/18700179-a-clint-e-um-crm-com-ia-para-agencias-e-consultorias-gerenciarem-leads-de-varios-clientes
- Leitura [I]: a Clint está migrando da barra superior para uma barra lateral, com a Aura como elemento central.

**Conta / Configurações (coluna esquerda):**
- Informações da conta (idioma padrão, moeda da conta, fuso). https://ajuda.clint.digital/pt-BR/articles/10305391-como-alterar-a-moeda-na-clint ; https://ajuda.clint.digital/pt-BR/articles/10593252-como-alterar-o-fuso-horario-da-sua-conta
- Informações pessoais (nome, telefone, idioma, fuso, WhatsApp, link de usuário, identificador). https://ajuda.clint.digital/pt-BR/articles/8047120-como-editar-suas-informacoes-pessoais-na-clint
- Login e segurança (senha, Contas sociais). https://ajuda.clint.digital/pt-BR/articles/8047251-login-e-seguranca
- Usuários (lista, Assentos ativos, Adicionar usuário, aba Permissões, Tornar admin, Excluir usuário, ativar/desativar assento, Reenviar convite); na versão nova dentro da seção **Equipe**. https://ajuda.clint.digital/pt-BR/articles/17152265-como-adicionar-um-novo-usuario-na-sua-conta-da-clint
- Setores e Telefonia. https://ajuda.clint.digital/pt-BR/articles/9903567-como-funciona-a-versao-responsiva-da-clint
- Dados Financeiros. https://ajuda.clint.digital/pt-BR/articles/8054808-dados-financeiros
- Extrato (com cartões). https://ajuda.clint.digital/pt-BR/articles/8698484-extrato-da-conta-acompanhe-todos-os-pagamentos-da-sua-conta-clint
- Carteira Clint (Histórico de uso). https://ajuda.clint.digital/pt-BR/articles/18493316-a-clint-cobra-em-reais-crm-com-whatsapp-sem-variacao-do-dolar
- Alterar plano / Editar plano. https://ajuda.clint.digital/pt-BR/articles/8505119-como-contratar-mais-dispositivos-e-usuarios-dentro-da-clint
- API (Copiar token). https://ajuda.clint.digital/pt-BR/articles/11200658-como-funciona-a-api-da-clint
- Importações. https://ajuda.clint.digital/pt-BR/articles/5077074-como-importar-negocios-na-clint
- Configurações gerais > Gerenciamento de campos (abas Contato, Organização, Negócio; Adicionar campo; Adicionar grupo). https://ajuda.clint.digital/pt-BR/articles/4895454-gerenciamento-de-campos

**Configurações contextuais (fora da página Conta):**
- Agrupador e origem: três pontinhos > **Configurações** > **Configurações gerais** (moeda e outros). https://ajuda.clint.digital/pt-BR/articles/10305391-como-alterar-a-moeda-na-clint
- Atendimento: engrenagem > **Dispositivo** (WhatsApp, Instagram). https://ajuda.clint.digital/pt-BR/articles/8619614-como-adicionar-o-instagram-na-plataforma-da-clint
- Atendimento: botão com ícone de fone e contador > painel **Atendentes**. https://ajuda.clint.digital/pt-BR/articles/18336465-defina-sua-disponibilidade-e-veja-quem-esta-online-no-atendimento
- Card do negócio: ícone de telefone para ligar. https://ajuda.clint.digital/pt-BR/articles/4886652-como-fazer-ligacoes
- Central de Modelos (modelos de etapas e atividades). https://ajuda.clint.digital/pt-BR/articles/9786604-de-os-primeiros-passos-na-clint

**Mobile:** três barrinhas (módulos), seta (agrupadores e origens), arrastar pipeline, Conta com informações pessoais, dados financeiros, extrato, login e segurança, usuários, setores e telefonia. https://ajuda.clint.digital/pt-BR/articles/9903567-como-funciona-a-versao-responsiva-da-clint

**Padrões de UX observados [I]:**
- Configuração pessoal e da conta misturadas na mesma área "Conta", separadas só por permissão.
- Ações destrutivas com confirmação e transferência obrigatória (excluir usuário), mas mudança de status de terceiros sem confirmação (só aviso).
- Avisos com efeito colateral explícito (troca de moeda sem conversão, perda de conversas do Instagram).
- Contadores no topo de listas (Assentos ativos, atendentes Online).
- Recursos em liberação gradual sinalizados por presença visual (bolinha no avatar).

**Recomendações para o Studio Gestão:**
- Separar "Minha conta" (perfil, senha, agenda conectada, status) de "Configurações do studio" (equipe, permissões, serviços, pacotes, funis, campos, financeiro, integrações).
- Seção "Equipe" com Usuários, Perfis de permissão, Setores (Noivas, Social, Cursos, Mentorias) e Escala.
- Status da profissional (Disponível, Em atendimento, Folga) ligado à agenda, não só manual.

---

## E. Linhas CSV

```csv
id,modulo,funcionalidade,objetivo,status_evidencia,plano_ou_restricao,fonte_url,atualizado_em,aplicacao_studio_gestao,complexidade,confianca
EQP-001,Conta/Equipe,Convite de novo usuário,"Dar acesso com grupo de permissões e setor",Confirmada por documentação oficial,"Só admin; limite de assentos contratados",https://ajuda.clint.digital/pt-BR/articles/17152265-como-adicionar-um-novo-usuario-na-sua-conta-da-clint,2026-09-24,"Convidar maquiadoras, recepção e instrutoras com perfil e setor",média,alta
EQP-002,Conta/Equipe,Desativar e reativar assento,Suspender acesso sem excluir,Confirmada por documentação oficial,"Assento adicional segue cobrado",https://ajuda.clint.digital/pt-BR/articles/13337037-como-desativar-ou-ativar-novamente-um-assento-de-usuario-na-clint,2026-01-07,"Freelancers de alta temporada ativadas só quando necessário",baixa,alta
EQP-003,Conta/Equipe,Exclusão de usuário com repasse,Remover usuário e transferir oportunidades,Confirmada por documentação oficial,Só admin,https://ajuda.clint.digital/pt-BR/articles/8085509-como-excluir-usuarios,2026-09-16,"Repassar orçamentos de noivas e agendamentos de profissional desligada",média,alta
EQP-004,Conta/Equipe,Tornar admin,Promover usuário a administrador,Confirmada por documentação oficial,Não documentado,https://ajuda.clint.digital/pt-BR/articles/6649347-como-adicionar-um-novo-administrador-na-sua-conta,2026-09-16,Dona e gerente como admins,baixa,alta
EQP-005,Conta/Permissões,Perfis Admin e usuário comum,Separar gestão de operação,Confirmada por documentação oficial,Lista fixa de restrições ao comum,https://ajuda.clint.digital/pt-BR/articles/8029650-diferenca-de-usuario-admin-e-usuario-comum-na-conta-clint,2026-09-16,"Profissional não exporta base nem vê financeiro",baixa,alta
EQP-006,Conta/Permissões,Permissões por blocos e grupos personalizados,Controle granular reutilizável,Confirmada por documentação oficial,Lista de chaves não documentada,https://ajuda.clint.digital/pt-BR/articles/9762670-permissoes-de-usuarios,2024-08-26,"Grupos Maquiadora, Consultora Noivas, Cursos, Financeiro",alta,média
EQP-007,Atendimento,Status de disponibilidade e painel Atendentes,Mostrar quem atende e filtrar distribuição,Confirmada por documentação oficial,"Liberação gradual; painel só admin ou permissão",https://ajuda.clint.digital/pt-BR/articles/18336465-defina-sua-disponibilidade-e-veja-quem-esta-online-no-atendimento,2026-11-10,"Profissional em atendimento presencial não recebe novos leads",média,alta
EQP-008,Conta/Pessoal,Informações pessoais,Dados do usuário como variáveis,Confirmada por documentação oficial,Nenhuma,https://ajuda.clint.digital/pt-BR/articles/8047120-como-editar-suas-informacoes-pessoais-na-clint,2026-09-16,"Link e WhatsApp da consultora em mensagens",baixa,alta
EQP-009,Conta/Pessoal,Login e segurança e foto de perfil,Senha e contas sociais por usuário,Confirmada por documentação oficial,"Um provedor por usuário; sem 2FA documentado",https://ajuda.clint.digital/pt-BR/articles/8047251-login-e-seguranca,2026-09-16,"Cada profissional conecta a própria agenda",média,alta
EQP-010,Integrações,Integração Google e domínio próprio,"E-mail, reuniões e lembretes pelo Google",Confirmada por documentação oficial,Nenhuma,https://ajuda.clint.digital/pt-BR/articles/8047628-como-integrar-seu-gmail-com-a-clint,2026-09-16,"Sincronizar provas e dia da noiva com Google Agenda",média,alta
EQP-011,Integrações,Integração Microsoft,"Outlook, Calendar e Teams",Confirmada por documentação oficial,Pode exigir aprovação do admin Microsoft,https://ajuda.clint.digital/pt-BR/articles/15426494-como-integrar-sua-conta-microsoft-com-a-clint,2026-06-09,Link de reunião automático em mentorias online,média,alta
EQP-012,Conta,Idioma,Interface por usuário e padrão da conta,Confirmada por documentação oficial,Padrão só admin,https://ajuda.clint.digital/pt-BR/articles/10302034-como-alterar-o-idioma-na-clint,2025-01-15,Cursos para alunas estrangeiras,média,alta
EQP-013,Conta/Origens,Moeda,"Moeda por conta, agrupador e origem",Confirmada por documentação oficial,"Admin ou permissão; sem conversão ao trocar origem",https://ajuda.clint.digital/pt-BR/articles/10305391-como-alterar-a-moeda-na-clint,2025-01-15,Mentorias vendidas em dólar,média,alta
EQP-014,Conta,Fuso horário,Datas e horas no fuso correto,Confirmada por documentação oficial,Ambíguo se é por usuário,https://ajuda.clint.digital/pt-BR/articles/10593252-como-alterar-o-fuso-horario-da-sua-conta,2025-02-19,Casamentos de destino e mentorias online,baixa,média
EQP-015,Conta/Pagamento,Dados financeiros,Cadastro fiscal para NF,Confirmada por documentação oficial,"Só admin; CNPJ e Razão Social travados",https://ajuda.clint.digital/pt-BR/articles/8054808-dados-financeiros,2026-09-16,Cadastro fiscal do studio,baixa,alta
EQP-016,Conta/Plano,Contratar usuários e dispositivos,Ampliar assentos e números,Confirmada por documentação oficial,"Só usuário principal; pro rata; cartão",https://ajuda.clint.digital/pt-BR/articles/8505119-como-contratar-mais-dispositivos-e-usuarios-dentro-da-clint,2026-07-31,Controle de licenças se virar SaaS,alta,alta
EQP-017,Conta/Pagamento,Extrato da conta,Ver cobranças com filtros e CSV,Confirmada por documentação oficial,Área protegida para agências,https://ajuda.clint.digital/pt-BR/articles/8698484-extrato-da-conta-acompanhe-todos-os-pagamentos-da-sua-conta-clint,2026-07-24,Extrato de pagamentos de cada noiva,média,alta
EQP-018,Conta/Pagamento,Cartões de crédito,"Cadastrar, tornar padrão e editar",Confirmada por documentação oficial,Padrão só com 2 ou mais cartões,https://ajuda.clint.digital/pt-BR/articles/8981509-como-cadastrar-um-novo-cartao-e-torna-lo-padrao,2025-04-03,Cobrança recorrente de parcelas e mentorias,média,alta
EQP-019,Conta/Pagamento,Fatura expirada e códigos de erro,Regularizar cobranças falhas,Confirmada por documentação oficial,Pode bloquear a conta,https://ajuda.clint.digital/pt-BR/articles/9541307-pagamento-de-fatura-expirada,2024-07-03,Régua de parcela vencida e mensagens de recusa amigáveis,média,alta
EQP-020,Conta/Pagamento,Carteira Clint e cobrança em reais,Consumo de IA e mensagens em reais,Confirmada por documentação oficial,"Teto diário e mensal; Meta em dólar se pago fora",https://ajuda.clint.digital/pt-BR/articles/18493316-a-clint-cobra-em-reais-crm-com-whatsapp-sem-variacao-do-dolar,2026-11-18,Carteira de créditos de WhatsApp e IA com teto,alta,alta
EQP-021,Conta/Plano,Planos e modelo de cobrança,Definir o que cada assinatura libera,Confirmada por documentação oficial,"Basic, Pro (3 usuários), Max (5), Elite (API)",https://ajuda.clint.digital/pt-BR/articles/8021667-o-que-e-a-clint,2026-10-28,Feature flags por módulo,média,média
EQP-022,Onboarding,Teste grátis de 7 dias,Aquisição sem cartão nem vendedor,Confirmada por documentação oficial,7 dias,https://ajuda.clint.digital/pt-BR/articles/18683498-a-clint-e-um-crm-com-ia-que-oferece-teste-gratis-sem-pedir-cartao-de-credito,2026-12-01,Verificação de WhatsApp por código no cadastro de clientes,média,alta
EQP-023,Integrações,API pública,Integrar sistemas externos,Confirmada por documentação oficial,"Plano Elite; sem atividades; atendimento Beta",https://ajuda.clint.digital/pt-BR/articles/11200658-como-funciona-a-api-da-clint,2026-07-01,API do site para criar lead de noiva,alta,alta
EQP-024,Integrações/IA,MCP da Clint,Operar CRM por Claude ou ChatGPT,Confirmada por documentação oficial,Plano Max; respeita permissões,https://ajuda.clint.digital/pt-BR/articles/18514631-a-clint-e-um-crm-com-ia-que-monta-o-funil-de-vendas-sozinho-ao-comecar-a-usar,2026-11-19,Perguntas sobre sinais pendentes via assistente,alta,alta
EQP-025,Onboarding/IA,Onboarding com Aura,Montar estrutura da conta por IA,Confirmada por documentação oficial,"5 docs de 20 MB; áudio ou vídeo 10 min",https://ajuda.clint.digital/pt-BR/articles/18514631-a-clint-e-um-crm-com-ia-que-monta-o-funil-de-vendas-sozinho-ao-comecar-a-usar,2026-11-19,"Gerar funis Noivas, Social, Cursos, Mentorias",alta,alta
EQP-026,Onboarding,Checklist de primeiros passos,Ordem recomendada de configuração,Confirmada por documentação oficial,Nenhuma,https://ajuda.clint.digital/pt-BR/articles/9786604-de-os-primeiros-passos-na-clint,2026-04-24,Checklist de implantação do studio,baixa,alta
EQP-027,Conta/Campos,Gerenciamento de campos,Campos personalizados tipados,Confirmada por documentação oficial,Comum não exclui campos,https://ajuda.clint.digital/pt-BR/articles/4895454-gerenciamento-de-campos,2026-03-11,"Data do casamento, valor do pacote, nº de madrinhas",média,alta
EQP-028,Conta/Campos,Grupos de campos,Organizar campos na ficha,Confirmada por documentação oficial,Nenhuma,https://ajuda.clint.digital/pt-BR/articles/5106391-gerenciamento-de-grupo-de-campos,2023-05-16,"Grupos Evento, Pele, Pagamento, Curso",baixa,alta
EQP-029,Importações,Importação de contatos e negócios,Migrar bases e funis por CSV,Confirmada por documentação oficial,Só CSV,https://ajuda.clint.digital/pt-BR/articles/5077074-como-importar-negocios-na-clint,2026-09-16,Migrar planilha de noivas para a etapa certa,alta,alta
EQP-030,Importações,Decisões de duplicidade e disparo de automações,Evitar duplicados e mensagens indevidas,Confirmada por documentação oficial,Chave de duplicidade não documentada,https://ajuda.clint.digital/pt-BR/articles/18683557-a-clint-e-um-crm-com-ia-que-migra-a-planilha-de-leads-sem-perder-o-historico,2026-12-01,Deduplicar madrinhas por telefone,alta,média
EQP-031,Importações/Campanhas,Campo DDI,Números internacionais corretos,Confirmada por documentação oficial,DDI vazio assume 55,https://ajuda.clint.digital/pt-BR/articles/15345418-campo-de-ddi-na-importacao-de-contatos-negocios-e-campanhas-de-whatsapp,2026-06-02,Noivas que moram no exterior,baixa,alta
EQP-032,Importações,Regras de organização na importação,Criar ou atualizar empresas,Confirmada por documentação oficial,Nome da Empresa obrigatório se mapear organização,https://ajuda.clint.digital/pt-BR/articles/5077074-como-importar-negocios-na-clint,2026-09-16,Assessorias e espaços de evento como organização,média,alta
EQP-033,Negócios/Telefonia,Ligações VoIP,Ligar e gravar pelo CRM,Confirmada por documentação oficial,"Créditos; até 3 s grátis; número não recebe",https://ajuda.clint.digital/pt-BR/articles/4886652-como-fazer-ligacoes,2025-01-14,Confirmação de véspera com gravação,alta,alta
EQP-034,Atendimento,Conexão do Instagram,Centralizar directs,Confirmada por documentação oficial,"Ilimitado; recriar apaga conversas",https://ajuda.clint.digital/pt-BR/articles/8619614-como-adicionar-o-instagram-na-plataforma-da-clint,2026-12-07,Canal principal de noivas e madrinhas,alta,alta
EQP-035,Integrações,Integração de checkout,Eventos de venda para recuperação,Confirmada por documentação oficial,Comum não configura,https://ajuda.clint.digital/pt-BR/articles/9868293-como-integrar-o-seu-checkout,2024-09-25,Cursos e mentorias vendidos em plataformas,média,alta
EQP-036,Negócios/Automações,Registro de indicações de clientes,"Saber quem indicou e pedir nova indicação",Confirmada por documentação oficial,Template aprovado para mensagem tardia,https://ajuda.clint.digital/pt-BR/articles/18787527-a-clint-e-um-crm-com-automacao-comercial-para-empresas-que-vendem-por-indicacao-e-whatsapp,2026-12-04,"Campo Indicada por, pedido pós-casamento, aniversário",média,alta
EQP-037,Suporte,"Suporte, Mastermind e treinamentos",Canais de ajuda,Confirmada por documentação oficial,"Chat seg-sex 8h-20h, sáb 9h-18h; varia por plano",https://ajuda.clint.digital/pt-BR/articles/8022577-como-voce-pode-contatar-nosso-time-de-suporte-ao-cliente,2026-09-16,Tutoriais internos para novas profissionais,baixa,alta
EQP-038,Plataforma,Versão responsiva e app móvel,Uso pelo celular,Confirmada por documentação oficial,Nenhuma,https://ajuda.clint.digital/pt-BR/articles/9903567-como-funciona-a-versao-responsiva-da-clint,2024-09-20,Maquiadora consulta agenda e endereço no local,média,alta
EQP-039,Plataforma,Extensão Chrome,Não documentado,Não verificada,Só Chrome,https://ajuda.clint.digital/pt-BR/articles/11101400-como-instalar-a-extensao-da-clint-no-google-chrome,2025-06-04,Não prioritário,média,baixa
EQP-040,Suporte técnico,"DNS Starlink, cache e cookies",Resolver falhas de acesso,Confirmada por documentação oficial,Nenhuma,https://ajuda.clint.digital/pt-BR/articles/10374200-como-alterar-o-dns-para-usar-a-starlink-e-garantir-o-funcionamento-da-clint,2025-01-10,Página de problemas de acesso,baixa,alta
EQP-041,Parceiros/Conta,Central de Clientes,Acesso delegado de agências com auditoria,Confirmada por documentação oficial,"Só parceiros; áreas sensíveis protegidas",https://ajuda.clint.digital/pt-BR/articles/18700179-a-clint-e-um-crm-com-ia-para-agencias-e-consultorias-gerenciarem-leads-de-varios-clientes,2026-12-02,Acesso limitado e auditado para agência de marketing ou filiais,alta,alta
EQP-042,Parceiros,Níveis do programa de parceiros,"Afiliado, parceiro e embaixador",Confirmada por documentação oficial,"Até 30% no 1º ano; CNPJ ou MEI",https://ajuda.clint.digital/pt-BR/articles/11419153-programa-de-parceiros-de-crm-com-ia-da-clint-como-funciona,2026-12-11,Afiliadas cerimonialistas e fotógrafas,alta,alta
EQP-043,Parceiros,Certificação de parceiro,Habilitar agências implantadoras,Confirmada por documentação oficial,"9 requisitos; análise 2 dias úteis; cliente em 30 dias",https://ajuda.clint.digital/pt-BR/articles/12499050-a-clint-e-um-crm-com-ia-que-a-agencia-implanta-nos-clientes-e-cobra-pelo-proprio-servico,2026-12-11,Certificação gamificada de alunas do curso,média,alta
EQP-044,Parceiros,Links de indicação com divisão,Repartir comissão e desconto,Confirmada por documentação oficial,"10% total; modelo descontinuado",https://ajuda.clint.digital/pt-BR/articles/11425874-como-gerar-um-link-de-indicacao-na-area-de-parceiros-da-clint,2025-05-22,Crédito para indicadora e desconto para amiga,média,alta
EQP-045,Parceiros,Faixas e créditos,Gamificar volume de indicações,Confirmada por documentação oficial,"Descontinuado; R$ 25 mil a R$ 300 mil",https://ajuda.clint.digital/pt-BR/articles/11426221-como-funcionam-as-faixas-e-o-sistema-de-creditos-do-programa-de-parceiros-da-clint,2025-05-28,Níveis de indicadora com créditos em serviços,média,média
EQP-046,Parceiros,Dashboard de parceiros,"Liberações, saques e indicações",Confirmada por documentação oficial,Liberação 90 dias após pagamento,https://ajuda.clint.digital/pt-BR/articles/11426553-como-funcionam-os-indicadores-do-dashboard-de-parceiros-da-clint,2025-05-22,Carência até a data do casamento,média,alta
EQP-047,Parceiros,Dados bancários e saque,Receber comissões,Confirmada por documentação oficial,NF obrigatória,https://ajuda.clint.digital/pt-BR/articles/11426634-como-alterar-os-dados-bancarios-e-realizar-saque-de-comissao-no-dashboard-de-parceiros,2025-05-22,Repasse a profissionais parceiras com NF,média,alta
EQP-048,Parceiros,Edição de cadastro do parceiro,"Atualizar logo, nome e Instagram",Confirmada por documentação oficial,Nenhuma,https://ajuda.clint.digital/pt-BR/articles/12883526-como-editar-seus-dados-de-cadastro-no-programa-de-parceiros-da-clint,2025-11-20,Perfil da parceira indicadora,baixa,alta
```
