# Grupo 3: WhatsApp Oficial, Campanhas, SMS, SMS Flash e Mensagem de Voz (Clint CRM)

Leitura de 50 artigos da central de ajuda (ajuda.clint.digital), todos lidos por inteiro. Data desta análise: 2026-12-13.

Legenda de evidência usada em todo o documento:
- **[C]** Confirmada por documentação oficial (o artigo diz explicitamente).
- **[I]** Inferência técnica (dedução minha, não dita pelo artigo).
- **[NV]** Não verificada (o artigo não diz e não dá para deduzir com segurança).
- **[META]** Regra que depende da Meta e pode ter mudado depois da data de atualização do artigo.

Observação geral: nenhum artigo deste grupo descreve a arquitetura interna da Clint. Tudo o que for dito sobre "como a Clint faz por dentro" é [I].

---

## A. Inventário de funcionalidades

### WOC-001 Conexão padrão de número no WhatsApp Oficial (Cadastro Incorporado da Meta)
1. Nome: Conectar dispositivo de WhatsApp Oficial (fluxo padrão, "Novo dispositivo" / "Conectar WhatsApp" / "Adicionar número").
2. Módulo: Atendimento (também chamado Conversas) > Configurações > Dispositivos > WhatsApp API Oficial.
3. Objetivo: ligar um número da API Oficial (WhatsApp Business Platform / Cloud API) à Clint para atender, automatizar e disparar.
4. Problema que resolve: evita montar a integração no painel do Facebook; centraliza vários atendentes num mesmo número sem celular ligado [C].
5. Funcionamento: assistente em etapas dentro da Clint que abre o pop-up da Meta (Cadastro Incorporado / Embedded Signup). Após o login a Clint faz "verificação automática das informações recebidas" e, no caso das novas conexões, "a vinculação à linha de crédito" automaticamente [C] (https://ajuda.clint.digital/pt-BR/articles/13612949-como-conectar-um-novo-dispositivo-de-whatsapp-oficial-na-clint, https://ajuda.clint.digital/pt-BR/articles/14499588-meu-numero-em-modo-coexistencia-nao-conecta-a-api-oficial-o-que-fazer).
6. Fluxo operacional [C] (https://ajuda.clint.digital/pt-BR/articles/13612949-como-conectar-um-novo-dispositivo-de-whatsapp-oficial-na-clint): Atendimento > **Configurações** > **Configuração de canais** > **Dispositivo** > **WhatsApp API Oficial** > **Novo dispositivo** > no pop-up escolher o cartão **Novo Dispositivo** (o outro cartão é **Coexistência**) > Etapa 1 **Conta**: marcar "Tenho uma conta no Meta Business Manager e estou ciente das permissões necessárias" > **Continuar** (botão desabilitado até marcar) > Etapa 2 **Telefone**: marcar "Tenho um número pronto que atende aos requisitos" > **Continuar** > Etapa 3 **Login**: **Conectar com Facebook** > login > **Continuar** > selecionar **Portfólio Empresarial**, **Conta do WhatsApp Business**, **Página do Facebook**, **Conta de Anúncios** > **Avançar** > tela de número: "Usar um número do WhatsApp novo ou existente" com duas opções (**Adicionar um número do WhatsApp**, escolhendo SMS ou ligação para o código; ou **Selecionar o número que está no seu WhatsApp Business**) > **Confirmar** permissões > **Concluir** > a Clint valida > definir **Nome do dispositivo** e **Setor** de atendimento > **Finalizar** > **Fechar e concluir**. Versão resumida em https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial: Conversas > engrenagem > **Dispositivos** > **Conectar WhatsApp** > **Conectar com o Facebook** > selecionar conta comercial e número > confirmar código.
7. Dados necessários: conta Facebook pessoal com acesso administrativo ao Meta Business Manager; empresa verificada "quando aplicável"; número corporativo com DDI e DDD que receba SMS ou ligação; nome do dispositivo; setor [C] (https://ajuda.clint.digital/pt-BR/articles/13612949-como-conectar-um-novo-dispositivo-de-whatsapp-oficial-na-clint, https://ajuda.clint.digital/pt-BR/articles/13675861-como-conectar-dispositivo-de-whatsapp-oficial-na-clint).
8. Regras de negócio: permissão de usuário **Adicionar um novo dispositivo** obrigatória [C] (https://ajuda.clint.digital/pt-BR/articles/13612949-como-conectar-um-novo-dispositivo-de-whatsapp-oficial-na-clint, https://ajuda.clint.digital/pt-BR/articles/13675861-como-conectar-dispositivo-de-whatsapp-oficial-na-clint). As opções da Meta "Adicionar número mais tarde" e "Usar apenas nome de exibição" não permitem prosseguir na Clint [C] (https://ajuda.clint.digital/pt-BR/articles/13612949-como-conectar-um-novo-dispositivo-de-whatsapp-oficial-na-clint). Verificação em duas etapas do número deve estar desativada [C] (https://ajuda.clint.digital/pt-BR/articles/13612949-como-conectar-um-novo-dispositivo-de-whatsapp-oficial-na-clint, https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial). Número não pode estar ativo no WhatsApp comum ou Business App (salvo coexistência) [C] (https://ajuda.clint.digital/pt-BR/articles/13675861-como-conectar-dispositivo-de-whatsapp-oficial-na-clint).
9. Dependências: Meta Business Manager, WABA, setores de atendimento já criados na Clint [I].
10. Integrações: Meta (Facebook Login, WhatsApp Business Platform).
11. Exceções: "Dispositivo criado, mas não conectado" quando o registro na Meta falha, causa mais comum PIN de duas etapas ativo; solução: desativar PIN, **Fechar e concluir** e refazer autenticação na lista de dispositivos [C] (https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint). Número pendente: ver WOC-003. Número ausente no modal: ver WOC-004.
12. Limitações: no plano Pro, 3 números inclusos; no Max, ilimitados; Basic e Pro podem adicionar números [C] (https://ajuda.clint.digital/pt-BR/articles/18514574-a-clint-e-um-crm-com-ia-que-ja-vem-com-whatsapp-e-instagram-pela-api-oficial-da-meta). Preço de número adicional não documentado [NV].
13. Evidências: texto passo a passo, capturas de tela, vídeo YouTube (s_3u7tACenk) e imagem da tela de permissão.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/13612949-como-conectar-um-novo-dispositivo-de-whatsapp-oficial-na-clint (2026-02-09); https://ajuda.clint.digital/pt-BR/articles/13675861-como-conectar-dispositivo-de-whatsapp-oficial-na-clint (2026-02-09); https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial (2026-09-24); https://ajuda.clint.digital/pt-BR/articles/18514574-a-clint-e-um-crm-com-ia-que-ja-vem-com-whatsapp-e-instagram-pela-api-oficial-da-meta (2026-11-19).
15. Aplicação no Studio Gestão: conectar o número comercial do estúdio (noivas e cursos) com setores separados, por exemplo "Noivas", "Social/Madrinhas" e "Cursos e Mentorias", para que cada conversa caia na equipe certa.
16. Complexidade: alta. Exige ser parceiro/BSP ou usar um BSP, implementar Embedded Signup, webhooks e tratamento de estados.
17. Confiança: alta.

### WOC-002 Cadastro de número novo na Meta e prazo de aprovação
1. Nome: Cadastrar um novo número na API Oficial (pelo WhatsApp Manager da Meta).
2. Módulo: fora da Clint (Meta Business), pré-requisito do Atendimento.
3. Objetivo: registrar o número e o perfil comercial na Meta.
4. Problema: número precisa existir e estar aprovado na Meta antes de operar.
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/11426821-como-cadastrar-um-novo-numero-na-api-oficial-do-whatsapp): em business.facebook.com/latest/whatsapp_manager/phone_numbers clicar **Adicionar telefone**, preencher **Nome** (nome de exibição visível no WhatsApp), **Categoria**, **Descrição da empresa** > **Avançar** > número com DDD > código de verificação. Perfil editável (nome, foto, endereço, e-mail, site) em **Perfil** > **Salvar**; depois análise da Meta e possibilidade de pedir o selo de conta comercial oficial.
6. Fluxo operacional: descrito no item 5.
7. Dados: conta Facebook com página da empresa vinculada; número em nome de empresa, válido com DDI e DDD, que receba chamada ou SMS; CNPJ, razão social, site, atividade comercial consistentes [C].
8. Regras: número não pode estar em conta ativa do WhatsApp Messenger ou Business; se estiver, excluir a conta antes [C]. Cada troca de número reinicia a análise [C] (https://ajuda.clint.digital/pt-BR/articles/11426821-como-cadastrar-um-novo-numero-na-api-oficial-do-whatsapp, https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial).
9. Dependências: verificação da empresa no Business Manager acelera [C].
10. Integrações: Meta.
11. Exceções: número usado antes pode exigir processo de desassociação [C].
12. Limitações: prazo médio 1 a 7 dias úteis; até 14 dias úteis com pendências [C] [META].
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11426821-como-cadastrar-um-novo-numero-na-api-oficial-do-whatsapp (2025-12-08); https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial (2026-09-24).
15. Aplicação: checklist interno de onboarding do número do estúdio (CNPJ, site, nome de exibição "Studio X Maquiagem e Penteado").
16. Complexidade: baixa para o Studio (é processo externo; só documentar e exibir status).
17. Confiança: alta.

### WOC-003 Validação do número e status "Pendente"
1. Nome: Validar número e remover status Pendente na Meta.
2. Módulo: Meta Business (Gerenciador do WhatsApp); afeta Atendimento.
3. Objetivo: provar posse do número para ativar a API.
4. Problema: número pendente não envia mensagens, não inicia conversas, não conclui automações [C] (https://ajuda.clint.digital/pt-BR/articles/13118464-como-validar-o-numero-do-whatsapp-oficial-e-remover-o-status-pendente-na-meta).
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/13118464-como-validar-o-numero-do-whatsapp-oficial-e-remover-o-status-pendente-na-meta): Gerenciador de Negócios > **Todas as ferramentas** > **Gerenciador do WhatsApp** > clicar no número pendente > método **SMS** (código de 6 dígitos) ou **Ligação** (código falado) > digitar código. Status muda Pendente para Ativo/Connected.
6. Fluxo: idem item 5; depois reabrir o fluxo na Clint.
7. Dados: acesso ao chip; DDI correto (+55).
8. Regras: pré-requisitos: WhatsApp comum e Business App inativos no número, chip recebe SMS e ligação inclusive internacionais, aparelho ligado com sinal [C]. Se falhar: sair do app, aguardar 5 a 30 minutos, tentar de novo [C].
9. Dependências: verificação da empresa no Meta Business destrava pendência; sem verificação a Meta limita conversas novas por dia [C] (https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial).
10. Integrações: Meta.
11. Exceções: não valida com número virtual sem chamada, VoIP sem ligação internacional, WhatsApp comum ativo, requisições repetidas com falha, chip bloqueado pela operadora, número preso em outra WABA ou BSP, sem billing habilitado "em alguns cenários" [C]. Número em outra WABA: pedir ao provedor "Remover o número da WABA, billing e liberar para nova ativação", 1 a 5 dias úteis [C].
12. Limitações: [META] tudo depende das regras de verificação da Meta.
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/13118464-como-validar-o-numero-do-whatsapp-oficial-e-remover-o-status-pendente-na-meta (2025-12-10); https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial (2026-09-24).
15. Aplicação: tela de status do canal no Studio com explicação do que fazer em cada estado (pendente, ativo, restrito).
16. Complexidade: baixa (exibir status vindo da API da Meta e texto de ajuda).
17. Confiança: alta.

### WOC-004 Número que não aparece no modal da Meta / número preso em outro parceiro
1. Nome: Diagnóstico de número inelegível na conexão.
2. Módulo: Atendimento > Configurações > Dispositivo > WhatsApp Oficial.
3. Objetivo: orientar a liberação do número.
4. Problema: o modal da Meta só lista números elegíveis [C] (https://ajuda.clint.digital/pt-BR/articles/13047413-o-que-fazer-quando-o-numero-nao-aparece-no-modal-da-meta-para-conexao-com-a-api-oficial).
5. Funcionamento: cinco causas e soluções [C] (https://ajuda.clint.digital/pt-BR/articles/13047413-o-que-fazer-quando-o-numero-nao-aparece-no-modal-da-meta-para-conexao-com-a-api-oficial): (1) número ativo em app WhatsApp comum/Business: desinstalar ou sair e aguardar algumas horas; (2) vinculado a outra WABA ou BSP (Take, Zenvia, 360dialog etc.): pedir "Remoção completa do número da WABA, incluindo billing e migração total", 1 a 5 dias; (3) número não adicionado ao Business Manager correto; (4) Business Manager não verificado; (5) usuário sem permissão no BM: pedir ao administrador. Após corrigir, aguardar de algumas horas até 2 dias úteis e refazer em **Atendimento → Configurações → Dispositivo → WhatsApp Oficial → Conectar número**. Em https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial: remover parceiro em Gerenciador de Negócios > **Contas** > **Contas do WhatsApp** > conta > aba **Parceiros** > **Gerenciar** > **Remover acesso**.
6. Fluxo: checklist rápido de 7 itens (deslogado do app, recebe ligação/SMS, não está em outra WABA, sem linha de crédito ativa em outro provedor, BM verificado, permissão administrativa, número adicionado ao ativo de WhatsApp no BM) [C] (https://ajuda.clint.digital/pt-BR/articles/13047413-o-que-fazer-quando-o-numero-nao-aparece-no-modal-da-meta-para-conexao-com-a-api-oficial).
7. Dados: acesso administrativo ao BM.
8. Regras: "Um número da API Oficial só conecta na Clint se nenhum outro parceiro da Meta estiver vinculado a ele" [C] (https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial).
9. Dependências: provedor anterior.
10. Integrações: Meta.
11. Exceções: ver WOC-005 (linha de crédito).
12. Limitações: prazos externos [META].
13. Evidências: texto, captura do modal.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/13047413-o-que-fazer-quando-o-numero-nao-aparece-no-modal-da-meta-para-conexao-com-a-api-oficial (2025-12-19); https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial (2026-09-24).
15. Aplicação: assistente de diagnóstico de conexão no Studio (perguntas sim/não).
16. Complexidade: baixa.
17. Confiança: alta.

### WOC-005 Linha de crédito vinculada ao número (verificar e consequências)
1. Nome: Identificar e tratar número com linha de crédito vinculada.
2. Módulo: Meta Business; afeta conexão na Clint.
3. Objetivo: saber se a WABA tem forma de pagamento (linha de crédito ou cartão).
4. Problema: número com linha de crédito de outro faturador pode impedir a ativação [C].
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/14552730-como-identificar-se-meu-numero-de-api-oficial-esta-vinculado-a-uma-linha-de-credito): acessar business.facebook.com/latest/settings/whatsapp_account > clicar na WABA (conferir aba **Phone Numbers**) > aba **Summary** > campo **Payment Method** mostra "Linha de crédito" ou "Cartão de crédito".
6. Fluxo: item 5.
7. Dados: acesso à WABA.
8. Regras: número criado do zero nasce sem linha de crédito [C] (https://ajuda.clint.digital/pt-BR/articles/13047214-o-que-fazer-quando-o-numero-que-voce-deseja-usar-na-api-oficial-do-whatsapp-ja-possui-uma-linha-de-credito-vinculada). Segundo https://ajuda.clint.digital/pt-BR/articles/13047214-o-que-fazer-quando-o-numero-que-voce-deseja-usar-na-api-oficial-do-whatsapp-ja-possui-uma-linha-de-credito-vinculada e https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial: não é possível reutilizar número que já tem linha de crédito vinculada, nem migrar a linha, nem desvincular sem afetar faturamento; orientação "criar um novo número do zero" [C] [META].
9. Dependências: WOC-006 e WOC-007 descrevem migração que, na prática, contorna parte disso (ver seção C).
10. Integrações: Meta.
11. Exceções: contradição com os artigos de migração (seção C).
12. Limitações: [META].
13. Evidências: texto e captura.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/14552730-como-identificar-se-meu-numero-de-api-oficial-esta-vinculado-a-uma-linha-de-credito (2026-04-13); https://ajuda.clint.digital/pt-BR/articles/13047214-o-que-fazer-quando-o-numero-que-voce-deseja-usar-na-api-oficial-do-whatsapp-ja-possui-uma-linha-de-credito-vinculada (2025-12-19); https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial (2026-09-24).
15. Aplicação: baixa relevância direta; útil para documentação interna de suporte se o Studio operar como cliente de um BSP.
16. Complexidade: baixa.
17. Confiança: média (há contradições entre artigos).

### WOC-006 Migração de número WhatsApp Oficial de outra plataforma para a Clint
1. Nome: Migrar número da API Oficial de outro provedor.
2. Módulo: Atendimento > Configurações > Dispositivos > WhatsApp Oficial.
3. Objetivo: trazer o mesmo número sem trocar, passando o faturamento para a linha de crédito da Clint.
4. Problema: cadastro direto falha por causa da linha de crédito de outro provedor [C] (https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint).
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint): o número é migrado para uma WABA nova criada dentro do fluxo da Clint. Preserva: número, nome de exibição aprovado, qualidade, limites de envio, status de conta comercial oficial, templates aprovados (quando elegíveis). Não migra: histórico de conversas da plataforma anterior, templates não aprovados, números de teste.
6. Fluxo [C]: Atendimento > **Configurações** > **Configuração de atendimento** > **Dispositivos** > **WhatsApp Oficial** > **Novo dispositivo** > cartão **Novo dispositivo** (não Coexistência) > etapas **Conta** e **Telefone** > **Conectar com o Facebook** > **Continuar** > Portfólio empresarial > **Criar uma conta do WhatsApp Business** (não selecionar WABA existente) > nome da empresa, categoria, fuso horário > **Avançar** > **Adicionar um novo número** com o MESMO número > alerta de número registrado em outra conta (esperado) > SMS ou ligação > código > **Confirmar** > **Concluir** > etapa **Configurações**: Nome do dispositivo, Setor de atendimento > **Finalizar** > **Fechar e concluir**.
7. Dados: acesso ao BM, telefone em mãos para código.
8. Regras: PIN de duas etapas desativado no Gerenciador do WhatsApp > Números de telefone (reativar depois); NÃO excluir o número do sistema antigo (pode causar bloqueio temporário e perda de qualidade); nome de exibição aprovado sem alterações pendentes [C].
9. Dependências: WOC-001.
10. Integrações: Meta.
11. Exceções [C]: tela "Migração necessária" aparece se escolher WABA existente: **Continuar**, logar de novo e criar WABA nova. "Dispositivo criado, mas não conectado": PIN ainda ativo.
12. Limitações: depois da migração, conta antiga mostra status **Transferido**; na linha de crédito da Clint, **Conectado**; templates aprovados copiados em alguns minutos e automações, campanhas e atividades atualizadas automaticamente; cobrança passa para a linha de crédito da Clint [C].
13. Evidências: texto detalhado com imagens de cada tela.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint (2026-10-13).
15. Aplicação: se o Studio trocar de BSP no futuro, reproduzir a lista "o que é preservado / o que se perde".
16. Complexidade: alta (depende de fluxo da Meta de migração entre WABAs).
17. Confiança: alta.

### WOC-007 Migração obrigatória para a linha de crédito da Clint (e desativação de 2FA)
1. Nome: Migração para a linha de crédito da Clint.
2. Módulo: Atendimento > Configurações > Dispositivo > WhatsApp Oficial (aviso "atualização necessária").
3. Objetivo: passar números já conectados, mas faturados por outra WABA/forma de pagamento, para WABA nova gerenciada pela Clint.
4. Problema: unificar faturamento das mensagens na Clint [C] (https://ajuda.clint.digital/pt-BR/articles/13942104-como-realizar-a-migracao-para-a-linha-de-credito-da-clint).
5. Funcionamento [C]: botão **Atualizar** no aviso > modal com vídeo > **Continuar** > tela de "gestão financeira" > **Continuar** > tela com novos valores de cobrança e link **Tabela de Valores** > **Iniciar Migração** > Etapa 1 Conta > Etapa 2 Telefone > Etapa 3 **Migração** (marcar "Estou ciente dos passos necessários para a migração da minha conta do WhatsApp Business") > Etapa 4 **Login** > criar WABA nova com o mesmo número > código de 6 dígitos > **Confirmar** > **Concluir** > Nome do dispositivo, Setor > **Atualizar** > **Fechar e concluir**. Status **Aguardando migração** até virar **Conectado**; se passar de 15 minutos, 3 pontos do dispositivo > **Reautenticar**.
6. Fluxo: item 5. Desativar 2FA [C] (https://ajuda.clint.digital/pt-BR/articles/15366957-como-desativar-a-autenticacao-em-duas-etapas-2fa-para-realizar-a-migracao): business.facebook.com/latest/settings/whatsapp_account > WABA > **Gerenciador do WhatsApp** > número > aba **Confirmação em duas etapas** > **Desativar a confirmação em duas etapas** > migrar > reativar.
7. Dados: acesso ao BM e ao chip.
8. Regras: migração obrigatória até data limite informada pela Clint; após o prazo, números não migrados "poderão enfrentar limitações ou interrupções" [C] (data não informada no artigo [NV]). Com 2FA ativo a migração trava em "Aguardando migração"; nesse caso não reiniciar por conta própria, chamar o suporte [C] (https://ajuda.clint.digital/pt-BR/articles/15366957-como-desativar-a-autenticacao-em-duas-etapas-2fa-para-realizar-a-migracao).
9. Dependências: WOC-006.
10. Integrações: Meta.
11. Exceções: travamento por 2FA.
12. Limitações: tabela de valores só em imagem/tela, não no texto [NV].
13. Evidências: texto, vídeo YouTube (5mutx3WeZH4), capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/13942104-como-realizar-a-migracao-para-a-linha-de-credito-da-clint (2026-03-31); https://ajuda.clint.digital/pt-BR/articles/15366957-como-desativar-a-autenticacao-em-duas-etapas-2fa-para-realizar-a-migracao (2026-06-03).
15. Aplicação: referência de como comunicar mudança de cobrança a clientes; pouco aplicável diretamente.
16. Complexidade: alta.
17. Confiança: alta para o fluxo; média para o efeito sobre histórico (contradição na seção C).

### WOC-008 Coexistência: conectar o app WhatsApp Business à Clint
1. Nome: Coexistência (Co-Ex) no WhatsApp Oficial.
2. Módulo: Atendimento > Configurações > Dispositivo > WhatsApp API Oficial > Novo dispositivo > **Coexistência**.
3. Objetivo: usar o mesmo número no app WhatsApp Business do celular e na Clint (API) ao mesmo tempo [C] (https://ajuda.clint.digital/pt-BR/articles/13368061-coexistencia-no-whatsapp-oficial-saiba-como-usar-o-whatsapp-business-app-junto-com-a-clint).
4. Problema: equipe que não quer abandonar o app, mas quer automações, templates e gestão.
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/13368061-coexistencia-no-whatsapp-oficial-saiba-como-usar-o-whatsapp-business-app-junto-com-a-clint): mesmas etapas Conta, Telefone e Login; no modal da Meta escolher Portfólio, **Conectar um app do WhatsApp Business**, Página e Conta de Anúncios > informar número > no celular: **Conectar** > **Conectar-se à Plataforma do WhatsApp Business** > marcar **Compartilhar todas as conversas** > **Confirmar** > ler QR Code ou usar código de acesso > confirmar conta > revisar dados > **Confirmar** > **Concluir** > Nome do dispositivo, Setor > **Finalizar** > **Fechar e concluir**. Guia interativo externo em lp.useclint.com/clint_coex.
6. Fluxo: item 5; casos de uso em https://ajuda.clint.digital/pt-BR/articles/13337704-casos-de-uso-da-coexistencia-no-whatsapp-oficial: (1) Business app para Co-Ex (mais comum, não perde histórico do app); (2) número novo para Co-Ex (instalar app, ativar, criar BM/WABA no modal); (3) API Oficial para Co-Ex (excluir dispositivo na Clint, excluir número da WABA, instalar app, vincular ao portfólio, reconectar; perde histórico na Clint e templates precisam ser recriados; não reversível sem nova migração); (4.1) Co-Ex para API pura (excluir dispositivo na Clint; no app Configurações > Conta > **Plataforma do WhatsApp Business** > Clint > **Desconectar**; reconectar como API); (4.2) desconexão total (excluir dispositivo; no app **Remover a Clint**); (5) WhatsApp comum para Co-Ex (migrar para Business, irreversível, histórico mantido no app).
7. Dados: app Business ativo, celular em mãos com internet, BM com administrador.
8. Regras [C] (https://ajuda.clint.digital/pt-BR/articles/13368061-coexistencia-no-whatsapp-oficial-saiba-como-usar-o-whatsapp-business-app-junto-com-a-clint): WABA NÃO pode ter meio de pagamento ou linha de crédito cadastrada; número não pode ter Co-Ex ativa em outra plataforma (ex.: Kommo); 2FA "da WABA" removido temporariamente (não confundir com PIN do app) e reativado depois. Sincronização de histórico: ao marcar "Compartilhar todas as conversas" leva cerca de 1 hora para começar; chats carregam aos poucos, alguns em branco no início; sincroniza mensagens novas, contatos e histórico; NÃO sincroniza grupos (em desenvolvimento), mensagens de WhatsApp para Windows e WearOS, status, catálogo, chamadas. Para puxar histórico depois: reautenticar o dispositivo, reler QR Code e marcar a opção. Mesmo número pode estar no Manychat e na Clint ao mesmo tempo (artigo próprio fora do grupo).
9. Dependências: WOC-001, WOC-009, WOC-010.
10. Integrações: Meta, Manychat.
11. Exceções: ver WOC-010.
12. Limitações: limites de envio menores (ver WOC-023); templates sincronizados manualmente [C] (https://ajuda.clint.digital/pt-BR/articles/13337704-casos-de-uso-da-coexistencia-no-whatsapp-oficial).
13. Evidências: texto, tabelas, vídeo YouTube (2WU8QMUoyZs), guia interativo.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/13368061-coexistencia-no-whatsapp-oficial-saiba-como-usar-o-whatsapp-business-app-junto-com-a-clint (2026-07-21); https://ajuda.clint.digital/pt-BR/articles/13337704-casos-de-uso-da-coexistencia-no-whatsapp-oficial (2026-04-10).
15. Aplicação: muito relevante. A dona do estúdio costuma atender noivas pelo celular; Co-Ex permite manter o app e ter histórico, IA e automações no Studio Gestão.
16. Complexidade: alta (depende de BSP com suporte a coexistência e sincronização de histórico).
17. Confiança: alta.

### WOC-009 Coexistência: regras e comportamentos conhecidos
1. Nome: Regras e limitações da Coexistência.
2. Módulo: Atendimento.
3. Objetivo: explicar diferenças app versus API.
4. Problema: usuário acha que é bug quando conversa iniciada por template não aparece no app.
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/13701697-regras-e-comportamentos-da-coexistencia-de-whatsapp-oficial): template enviado pela Clint para conversa inexistente no app não cria a conversa no app; ela aparece quando o contato responde ou quando se envia mensagem manual pelo app. Se a conversa já existia, o template aparece normalmente. Verificação de entrega: abrir conversa no Atendimento e checar status **Entregue** ou **Lida**.
6. Fluxo: item 5.
7. Dados: não se aplica.
8. Regras [C]: tabela App x API: envio de templates (App não, API sim); automações e chatbots (App não, API sim); mensagens manuais (ambos); conversa criada automaticamente (App sempre, API após resposta do contato); catálogo e status (App sim, API não); chamadas de voz/vídeo (App sim, API não); edição de mensagens (nenhum); listas de transmissão (nenhum). Também desabilitados: mensagens temporárias, sincronização de grupos, localização ao vivo. Cobrança: app não é cobrado pela API; envios pela Clint seguem a política de cobrança [C] (https://ajuda.clint.digital/pt-BR/articles/13368061-coexistencia-no-whatsapp-oficial-saiba-como-usar-o-whatsapp-business-app-junto-com-a-clint, https://ajuda.clint.digital/pt-BR/articles/13337704-casos-de-uso-da-coexistencia-no-whatsapp-oficial).
9. Dependências: WOC-008.
10. Integrações: Meta.
11. Exceções: nenhuma documentada além das listadas.
12. Limitações: [META] todas são regras da Meta para Co-Ex.
13. Evidências: texto e tabelas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/13701697-regras-e-comportamentos-da-coexistencia-de-whatsapp-oficial (2026-03-02); https://ajuda.clint.digital/pt-BR/articles/13368061-coexistencia-no-whatsapp-oficial-saiba-como-usar-o-whatsapp-business-app-junto-com-a-clint (2026-07-21).
15. Aplicação: explicar à equipe do estúdio que lembretes automáticos de prova de maquiagem não aparecem no celular até a noiva responder.
16. Complexidade: média (só documentação e exibição de status, mas exige entender a Co-Ex).
17. Confiança: alta.

### WOC-010 Coexistência: número não conecta (três caminhos)
1. Nome: Solução de problemas da conexão em Co-Ex.
2. Módulo: Atendimento > Configurações > Canais > WhatsApp API Oficial.
3. Objetivo: destravar a conexão Co-Ex.
4. Problema: Co-Ex ativa em outra plataforma ou WABA com forma de pagamento/linha de crédito [C] (https://ajuda.clint.digital/pt-BR/articles/14499588-meu-numero-em-modo-coexistencia-nao-conecta-a-api-oficial-o-que-fazer).
5. Funcionamento [C]: Opção 1 migrar a WABA para outro portfólio sem forma de pagamento (no app: Configurações > Conta > **Plataforma do WhatsApp Business** > **Desconectar**, sem desinstalar; no Business Suite: Configurações > Contas > **Contas do WhatsApp Business** > WABA > (⋯) > **Remover do portfólio empresarial**; no portfólio de destino: **+ Adicionar** > **Vincular uma conta do WhatsApp Business**; reconectar na Clint). Opção 2 conectar outro número (nunca registrado em WABA, ou em WABA sem forma de pagamento e sem Co-Ex): **Adicionar número** > Embedded Signup; ativação costuma ser imediata. Opção 3 remover Co-Ex: backup opcional (Configurações > Conversas > **Backup de conversas**), **Apagar minha conta** no app, reconectar o mesmo número como API pura; não usar mais o app com esse número.
6. Fluxo: item 5. Comparativo: mantém número (1 sim, 2 não, 3 sim); mantém app (1 sim, 2 sim em outro número, 3 não); velocidade (média, rápida, média); exige outro portfólio (1 sim).
7. Dados: segundo portfólio Meta (opção 1).
8. Regras: remover a WABA do portfólio não exclui conta, número, conversas ou templates [C]. Portfólio de destino não pode ter forma de pagamento [C].
9. Dependências: WOC-008.
10. Integrações: Meta.
11. Exceções: conflitos de sessão se o app continuar instalado com o mesmo número após remover Co-Ex [C].
12. Limitações: [META].
13. Evidências: texto e tabela.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/14499588-meu-numero-em-modo-coexistencia-nao-conecta-a-api-oficial-o-que-fazer (2026-04-09).
15. Aplicação: baixa; documentação de suporte.
16. Complexidade: baixa (conteúdo de ajuda).
17. Confiança: alta.

### WOC-011 Perfil do número (foto, nome, descrição)
1. Nome: Foto de perfil do número oficial.
2. Módulo: Meta Business (não é configurado na Clint) [C].
3. Objetivo: identidade visual do número.
4. Problema: usuário procura na Clint e não acha.
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/13119800-como-colocar-foto-de-perfil-no-numero-do-whatsapp-api-oficial-da-meta): business.facebook.com/wa/manage/phone-numbers/ > número > **Perfil** > Foto de Perfil > **Escolher Arquivo** > **Abrir** > **Salvar**.
6. Fluxo: item 5.
7. Dados: imagem JPG ou PNG, mínimo 192 x 192 px [C].
8. Regras: Meta pode recusar imagens inadequadas; aparece na hora para novos contatos; contatos antigos podem ver cache por algumas horas [C].
9. Dependências: número ativo.
10. Integrações: Meta.
11. Exceções: recusa pela Meta.
12. Limitações: [META].
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/13119800-como-colocar-foto-de-perfil-no-numero-do-whatsapp-api-oficial-da-meta (2025-12-10); https://ajuda.clint.digital/pt-BR/articles/11426821-como-cadastrar-um-novo-numero-na-api-oficial-do-whatsapp (2025-12-08).
15. Aplicação: checklist de marca no onboarding.
16. Complexidade: baixa (a API da Meta permite editar perfil, mas não é obrigatório) [I].
17. Confiança: alta.

### WOC-012 Forma de pagamento na Meta e erro 131042
1. Nome: Configurar pagamento do WhatsApp Oficial na Meta / resolver erro 131042.
2. Módulo: Meta Business Suite.
3. Objetivo: habilitar cobrança para que a Meta permita envios.
4. Problema: sem forma de pagamento válida nenhuma mensagem oficial sai [C] (https://ajuda.clint.digital/pt-BR/articles/13055152-erro-131042-problema-de-cobranca-ou-pagamento-bloqueando-o-envio-ao-enviar-mensagem-o-que-significa-e-como-resolver).
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/13122286-como-configurar-a-forma-de-pagamento-do-whatsapp-oficial-dentro-da-meta): **Configurações** > **Faturamento e pagamentos** > **Formas de pagamento** > **Adicionar** (Adicionar forma de pagamento da empresa) > cartão, país, dados fiscais > **Avançar** > **Salvar**. Normaliza em minutos; falhas recorrentes em horas; análise financeira mais tempo; sem ajuste na Clint.
6. Fluxo alternativo [C] (https://ajuda.clint.digital/pt-BR/articles/13055152-erro-131042-problema-de-cobranca-ou-pagamento-bloqueando-o-envio-ao-enviar-mensagem-o-que-significa-e-como-resolver): Business Manager (billing_hub/payment_settings) > **Configurações de pagamento** > **Adicionar forma de pagamento**; ou Business Manager > Ativo do WhatsApp > Pagamentos > Adicionar Forma de Pagamento.
7. Dados: cartão válido.
8. Regras: erro 131042 indica método não configurado, expirado/recusado, pendência na WABA, saldo negativo/limite, linha de crédito não aprovada ou suspensa, sem forma de cobrança para a API. NÃO é causado por instabilidade da Clint, template, API, automação nem "falta de saldo na Carteira Clint" [C]. Outros cenários: limite do cartão, limite diário/mensal sem autorização adicional, número ativado com outro provedor sem saldo liberado, conta suspensa [C].
9. Dependências: depende do modelo de cobrança (Meta direto versus linha de crédito Clint; ver seção C).
10. Integrações: Meta.
11. Exceções: mensagem "Billing incomplete / incomplete setup" também citada [C] (https://ajuda.clint.digital/pt-BR/articles/13122286-como-configurar-a-forma-de-pagamento-do-whatsapp-oficial-dentro-da-meta).
12. Limitações: [META]. Artigo afirma "A Clint (ainda) não faz a cobrança de mensagens" [C] na data 2025-12-10, superado depois (seção C).
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/13122286-como-configurar-a-forma-de-pagamento-do-whatsapp-oficial-dentro-da-meta (2025-12-10); https://ajuda.clint.digital/pt-BR/articles/13055152-erro-131042-problema-de-cobranca-ou-pagamento-bloqueando-o-envio-ao-enviar-mensagem-o-que-significa-e-como-resolver (2025-12-19).
15. Aplicação: no Studio, tratar o erro 131042 com mensagem clara ao usuário e alerta para a gestora financeira.
16. Complexidade: baixa (mapear código de erro para texto).
17. Confiança: alta para o erro; média para quem cobra.

### WOC-013 Política de cobrança da Meta por mensagem e repasse pela Clint
1. Nome: Cobrança por mensagem (a partir de 1º de julho de 2025) e cobrança em reais na Carteira Clint.
2. Módulo: WhatsApp Oficial (transversal: Atendimento, Campanhas, Automação).
3. Objetivo: explicar custos.
4. Problema: mudança de cobrança por sessão de 24h para cobrança por mensagem [C] (https://ajuda.clint.digital/pt-BR/articles/11696903-nova-politica-de-cobranca-do-whatsapp-business-o-que-voce-precisa-saber-a-partir-de-1%C2%BA-de-julho-de-2025).
5. Funcionamento [C] [META] (https://ajuda.clint.digital/pt-BR/articles/11696903-nova-politica-de-cobranca-do-whatsapp-business-o-que-voce-precisa-saber-a-partir-de-1%C2%BA-de-julho-de-2025): categorias Marketing (sempre cobrada, mesmo dentro da janela), Utilidade (grátis dentro da janela de 24h aberta pelo cliente, cobrada fora), Autenticação (sempre cobrada, com desconto por volume), Serviço/mensagens livres (grátis dentro da janela; o artigo diz "cobradas apenas se enviadas após esse período", o que na prática não é possível fora da janela [I]). Entrada gratuita: cliente vindo de anúncio "Enviar mensagem no WhatsApp" ou botão de ação no Facebook, com resposta em até 24h, abre janela de até 72h sem tarifa para qualquer categoria. Descontos por volume para utilidade e autenticação, exemplo de faixas: base, -5%, -10%, -15%, -20%, por categoria e país.
6. Fluxo: nenhum na interface.
7. Dados: categoria do template e país do destinatário.
8. Regras: a partir de https://ajuda.clint.digital/pt-BR/articles/18514574-a-clint-e-um-crm-com-ia-que-ja-vem-com-whatsapp-e-instagram-pela-api-oficial-da-meta (2026-11-19): "As mensagens do WhatsApp Oficial são cobradas pela Meta por mensagem entregue. Na Clint, essa cobrança sai em reais, na Carteira Clint" [C]. Após migração, mensagens cobradas pela linha de crédito da Clint [C] (https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint). Na Marketing Messages API o preço máximo exibido é "já com as taxas da Clint" [C] (https://ajuda.clint.digital/pt-BR/articles/17152263-marketing-messages-api-entrega-otimizada-e-cliques-medidos), o que confirma margem da Clint sobre o preço Meta. Valor da taxa não documentado [NV].
9. Dependências: WOC-007, WOC-027.
10. Integrações: Meta.
11. Exceções: Co-Ex: mensagens enviadas pelo app não são cobradas [C].
12. Limitações: tabela de valores não está no texto [NV].
13. Evidências: texto; links para business.whatsapp.com/products/platform-pricing e developers.facebook.com/docs/whatsapp/pricing.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11696903-nova-politica-de-cobranca-do-whatsapp-business-o-que-voce-precisa-saber-a-partir-de-1%C2%BA-de-julho-de-2025 (2025-07-02); https://ajuda.clint.digital/pt-BR/articles/18514574-a-clint-e-um-crm-com-ia-que-ja-vem-com-whatsapp-e-instagram-pela-api-oficial-da-meta (2026-11-19); https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint (2026-10-13); https://ajuda.clint.digital/pt-BR/articles/17152263-marketing-messages-api-entrega-otimizada-e-cliques-medidos (2026-09-24).
15. Aplicação: o Studio deve preferir lembretes de prova e confirmação de horário como templates de Utilidade dentro da janela (custo zero) e reservar Marketing para campanhas de temporada de casamentos; contabilizar custo por mensagem no financeiro.
16. Complexidade: média (registrar categoria, país e custo estimado por envio).
17. Confiança: média (regras da Meta mudam; repasse da Clint pouco detalhado).

### WOC-014 Janela de atendimento de 24 horas e indicador no chat
1. Nome: Janela de conversação no WhatsApp Oficial.
2. Módulo: Atendimento.
3. Objetivo: indicar quando é possível mandar mensagem livre.
4. Problema: fora da janela só templates [C].
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/9518759-como-funcionam-as-janelas-de-conversacao-no-whatsapp-oficial): janela abre quando o contato envia ou responde; template não abre a janela, só a resposta do contato; fecha 24h após a última mensagem recebida do contato. O chat mostra o tempo; três estados visuais: janela fechada, aberta com mais de 5 horas restantes, aberta com menos de 5 horas restantes. Filtros avançados do atendimento permitem selecionar conversas dentro ou fora da janela.
6. Fluxo: Atendimento > filtros avançados > dentro/fora da janela.
7. Dados: horário da última mensagem recebida.
8. Regras: dentro da janela, mensagens livres ou templates; fora, só templates [C] [META].
9. Dependências: WOC-015.
10. Integrações: Meta.
11. Exceções: janela estendida de 72h para entradas por anúncio (WOC-013) não é citada neste artigo [C ausência].
12. Limitações: [META].
13. Evidências: texto, imagens dos estados, vídeo YouTube (-bS9BB1mwOs).
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/9518759-como-funcionam-as-janelas-de-conversacao-no-whatsapp-oficial (2026-02-06); https://ajuda.clint.digital/pt-BR/articles/12293892-como-fazer-um-agendamento-de-mensagem-de-modelos-do-whatsapp-oficial-pela-versao-mobile (2025-10-02).
15. Aplicação: badge de janela no inbox do Studio com cor (fechada, mais de 5h, menos de 5h) e filtro "precisa responder antes de fechar" para atendentes de noivas.
16. Complexidade: baixa (cálculo a partir do último inbound).
17. Confiança: alta.

### WOC-015 Gestão de modelos de mensagem dentro da Clint (criar, editar, excluir, mapear variáveis)
1. Nome: Modelos de mensagem (templates) no WhatsApp Oficial.
2. Módulo: Atendimento > Configurações > WhatsApp Oficial > **Modelos de mensagem**.
3. Objetivo: criar, editar, excluir e analisar templates sem abrir o Gerenciador da Meta [C] (https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta).
4. Problema: dependência do painel da Meta.
5. Funcionamento [C]: listagem com status de cada modelo e **filtro de modelos** (seleção múltipla). Atalho em Configurações também existe, mas o acesso completo (criação, edição, exclusão e "análise de performance") é dentro de WhatsApp Oficial.
6. Fluxo [C]: **Criar modelo** > **Canal WhatsApp** > **Nome** (Clint converte para minúsculas e sublinhados) > **Idioma** > **Categoria** > opcional **Amostra de mídia** (texto curto ou mídia imagem/vídeo/documento ou HTTPS público) > **Mensagem** (variáveis {{1}}, {{2}} com exemplo para cada) > opcional **Rodapé** e **Botões** (botão de URL aceita variável dinâmica no final do link; preview mostra URL resolvida) > **Enviar para análise**. Com variáveis, status **{} Variáveis pendentes** > clicar > **+ Mapear variável** para cada uma > escolher campo > **Salvar**. Editar: ícone de lápis > alterar mensagem, cabeçalho, rodapé, botões e categoria > **Salvar alterações** > volta para **Em análise**. Excluir: ícone de lixeira > digitar **APAGAR** > **Sim**.
7. Dados: canal oficial conectado; nome, idioma, categoria, corpo, exemplos de variáveis, campos da Clint para mapear.
8. Regras [C]: só usa modelo aprovado; com variáveis, só após mapeamento. Nome, idioma e canal não podem ser editados. Ícone de edição só aparece em modelos já sincronizados com a Meta. Exclusão irreversível, remove todas as versões de idioma, Meta bloqueia reuso do mesmo nome por cerca de 30 dias [META]. Se o modelo está em automações, a Clint avisa quais fluxos serão impactados. Sem canal conectado, o sistema avisa antes de prosseguir. Modelos fora das políticas (spam, abuso) podem ser reprovados.
9. Dependências: WOC-001; campos personalizados da Clint.
10. Integrações: Meta (API de templates).
11. Exceções: reprovação pela Meta (motivos não detalhados) [NV].
12. Limitações: categorias aceitas não listadas neste artigo; pela política de preços são Marketing, Utilidade, Autenticação [C] (https://ajuda.clint.digital/pt-BR/articles/11696903-nova-politica-de-cobranca-do-whatsapp-business-o-que-voce-precisa-saber-a-partir-de-1%C2%BA-de-julho-de-2025). Limites de quantidade de botões, tamanho do texto e tipos de cabeçalho não documentados [NV].
13. Evidências: texto, vídeo YouTube (wdpdqFM_8uw).
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta (2026-07-01); https://ajuda.clint.digital/pt-BR/articles/17152263-marketing-messages-api-entrega-otimizada-e-cliques-medidos (2026-09-24).
15. Aplicação: biblioteca de templates do Studio: "lembrete_prova_maquiagem" (Utilidade, variáveis nome da noiva, data, hora, endereço), "confirmacao_pacote_madrinhas", "lembrete_aula_curso", "follow_up_orcamento_noiva" (Marketing), com variáveis ligadas a campos da agenda e do pacote.
16. Complexidade: alta (CRUD de templates via API da Meta, sincronização de status, mapeamento de variáveis para campos).
17. Confiança: alta.

### WOC-016 Modelos criados na Meta e sincronizados (fluxo antigo) / atalhos de acesso
1. Nome: Criar template no Facebook e mapear variáveis na Clint; acessar modelos.
2. Módulo: Meta (Gerenciador do WhatsApp) + Clint (Modelos de mensagem).
3. Objetivo: usar templates da Meta dentro da Clint.
4. Problema: antes de 2026-07 a Clint não criava templates [C] (https://ajuda.clint.digital/pt-BR/articles/13704739-como-acessar-seus-modelos-de-mensagem-de-whatsapp-oficial).
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/9462866-como-criar-modelos-de-mensagem-para-o-whatsapp-oficial-com-variaveis-personalizadas): Facebook > **Gerenciador de Anúncios** > aba **Campanhas** > **Caixa de Entrada** > menu (☰) > **Gerenciador do WhatsApp** > **Gerenciar Modelos** > escolher tipo > **Avançar**. Após aprovação, sincronizar na Clint, escolher variáveis e **Salvar**. "Modelos de mensagem que não têm variáveis mapeadas não ficam disponíveis para envio". Usados no atendimento e em atividades.
6. Fluxo de acesso [C] (https://ajuda.clint.digital/pt-BR/articles/13704739-como-acessar-seus-modelos-de-mensagem-de-whatsapp-oficial): Atendimento > **Configurações** > **Modelos de mensagem**; ou **Dispositivo** > **WhatsApp Oficial** > **Modelos de Mensagem**; ou Menu Superior > **Mais** > **Modelos de Mensagem**.
7. Dados: WhatsApp Business sincronizado na Meta.
8. Regras: personalização por variável não deve mudar o sentido da mensagem; linguagem clara e profissional [C].
9. Dependências: WOC-015 substitui parte disso.
10. Integrações: Meta.
11. Exceções: não documentado.
12. Limitações: desatualizado em relação a https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta.
13. Evidências: texto, dois vídeos YouTube (cvliPjPsUqc, UCnJvm7jRV4).
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/9462866-como-criar-modelos-de-mensagem-para-o-whatsapp-oficial-com-variaveis-personalizadas (2025-04-03); https://ajuda.clint.digital/pt-BR/articles/13704739-como-acessar-seus-modelos-de-mensagem-de-whatsapp-oficial (2026-02-11).
15. Aplicação: botão "Sincronizar templates" no Studio para modelos criados fora.
16. Complexidade: média.
17. Confiança: média (artigos antigos).

### WOC-017 Remover modelo da Clint e suspensão automática de automações
1. Nome: Remover modelo de mensagem.
2. Módulo: Atendimento > canal WhatsApp Oficial (app.clint.digital/chat/settings/channels/whatsapp-official) > aba **Modelos de Mensagem**.
3. Objetivo: limpar lista de modelos.
4. Problema: modelos em desuso confundem envio.
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/12885024-como-remover-um-modelo-de-mensagem-de-whatsapp-oficial-na-clint): lixeira > confirmar **Sim**. Remove só da Clint; para apagar de vez, excluir no painel da Meta; ressincronizar faz voltar. Se em automações, pop-up lista fluxos impactados; confirmar em **Excluir e Suspender** suspende imediatamente esses fluxos.
6. Fluxo: item 5.
7. Dados: nenhum.
8. Regras: fluxos suspensos devem ser revisados e reativados manualmente [C].
9. Dependências: Automações.
10. Integrações: Meta.
11. Exceções: ver contradição com WOC-015 (seção C).
12. Limitações: não documentado.
13. Evidências: texto, vídeo YouTube (79LNjiqYbpc).
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12885024-como-remover-um-modelo-de-mensagem-de-whatsapp-oficial-na-clint (2025-11-27).
15. Aplicação: no Studio, ao excluir template usado em lembrete automático de agenda, pausar a automação e avisar quem a criou.
16. Complexidade: média (rastrear dependências template-automação).
17. Confiança: média (comportamento pode ter mudado com https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta).

### WOC-018 Agendamento de mensagem com modelo (web)
1. Nome: Agendar mensagem no chat do WhatsApp Oficial.
2. Módulo: Atendimento (chat).
3. Objetivo: programar follow-up respeitando a janela de 24h.
4. Problema: no momento do envio a janela pode estar aberta ou fechada.
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/11950700-como-fazer-agendamento-de-mensagem-com-modelos-do-whatsapp-oficial): o modal tem dois conteúdos: um modelo (enviado se a janela estiver fechada na hora) e uma mensagem personalizada (enviada se a janela estiver aberta). A decisão é feita na hora do envio [C] (https://ajuda.clint.digital/pt-BR/articles/12293892-como-fazer-um-agendamento-de-mensagem-de-modelos-do-whatsapp-oficial-pela-versao-mobile).
6. Fluxo [C]: **Atendimento** > chat da API Oficial > **Agendar mensagem** (barra inferior) > **+ Selecionar modelo** > **Selecionar** > escrever mensagem personalizada > **Adicionar** > data e hora > **Confirmar**. Cancelar: ícone de relógio na lateral direita do chat > modal de mensagens agendadas > lixeira.
7. Dados: template aprovado, texto livre, data/hora.
8. Regras: nenhuma além da janela.
9. Dependências: WOC-014, WOC-015.
10. Integrações: Meta.
11. Exceções: o que acontece se o template for excluído antes do envio não documentado [NV].
12. Limitações: não documentado.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11950700-como-fazer-agendamento-de-mensagem-com-modelos-do-whatsapp-oficial (2025-09-19).
15. Aplicação: atendente agenda "Oi Ana, amanhã é sua prova de maquiagem às 10h" com fallback de template de Utilidade. Padrão dual (template + texto livre) é ótimo para o Studio.
16. Complexidade: média (job agendado com decisão em tempo de execução).
17. Confiança: alta.

### WOC-019 Agendamento de mensagem pela versão mobile
1. Nome: Agendamento pelo celular (browser).
2. Módulo: Atendimento (versão mobile web em app.clint.digital/login).
3. Objetivo: o mesmo do WOC-018 longe do computador.
4. Problema: follow-up fora do escritório.
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/12293892-como-fazer-um-agendamento-de-mensagem-de-modelos-do-whatsapp-oficial-pela-versao-mobile): menu de 3 linhas > **Atendimento** > conversa. Janela aberta: **+** > ícone de relógio. Janela fechada: **Agendar Mensagem** > **+Selecionar Modelo** > **Selecionar** > texto para janela aberta > **+Adicionar** > data e hora > **Confirmar** > aviso de sucesso.
6. Fluxo: item 5.
7. Dados: idem WOC-018.
8. Regras: idem.
9. Dependências: WOC-018.
10. Integrações: Meta.
11. Exceções: não documentado.
12. Limitações: não é app nativo, roda no browser [C].
13. Evidências: texto e capturas (numeração do artigo pula de 7 para 10).
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12293892-como-fazer-um-agendamento-de-mensagem-de-modelos-do-whatsapp-oficial-pela-versao-mobile (2025-10-02).
15. Aplicação: maquiadora em evento agenda retorno para madrinhas pelo celular.
16. Complexidade: baixa se o Studio for responsivo.
17. Confiança: alta.

### WOC-020 Campanha de WhatsApp Oficial (mensagem única)
1. Nome: Campanha de WhatsApp Oficial / disparo em massa.
2. Módulo: Campanhas > WhatsApp.
3. Objetivo: enviar um template aprovado para muitos contatos, agora ou agendado.
4. Problema: comunicação ativa em escala dentro das regras da Meta.
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/11155266-como-fazer-uma-campanha-de-whatsapp-oficial): escolhe conta Meta, dispositivo, tipo de envio (**Mensagem única** ou **Fluxo de automação**), template, momento, contatos, configurações opcionais.
6. Fluxo [C]: Menu Superior **Campanhas** > **WhatsApp** > **Enviar Whatsapp** > **Nome**, **Conta da Meta**, **Dispositivo de WhatsApp** > tipo de envio > **+ Selecionar Modelo** > **Selecionar** > enviar agora ou agendar (data e hora) > **Próximo** > selecionar contatos existentes (filtros por campos, tags, origens) ou importar CSV > **Salvar Seleção** > **Configurações Opcionais**: adicionar tag, criar negócios em uma origem, status de conversa, atendente > **Próximo** > revisar > **Enviar WhatsApp**.
7. Dados: template aprovado com variáveis mapeadas; lista de contatos; CSV com telefone no padrão DDI+DDD+número (ex.: +554898075430).
8. Regras [C]: criar negócio em origem atualiza negócio existente em vez de criar outro. Para distribuir conversas entre usuários: ativar **Criar negócios em uma origem** (com distribuição automática de dono configurada) e selecionar **Manter atendente de acordo com a distribuição de dono do negócio**. Volume total depende das limitações do dispositivo (ver WOC-023).
9. Dependências: dispositivo oficial conectado, templates, origens/funil, distribuição de dono.
10. Integrações: Meta.
11. Exceções: com Marketing Messages API e preço máximo, campanha não é criada se a rota não puder ser confirmada (WOC-027) [C].
12. Limitações: "A cobrança do envio de mensagens, por enquanto, é gerenciada pela própria Meta" [C] no artigo de 2026-07-17 (contradição, seção C). Limite de contatos por campanha não documentado [NV].
13. Evidências: texto, vídeo YouTube (EqAmxXj9lPA), capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11155266-como-fazer-uma-campanha-de-whatsapp-oficial (2026-07-17).
15. Aplicação: campanha "agenda de noivas 2027 aberta" para leads com opt-in, criando negócio no funil "Noivas" e distribuindo para a maquiadora responsável; campanha de abertura de turma de curso com tag "interesse_curso".
16. Complexidade: alta (fila de envio, limites, status por contato, criação de negócio e distribuição).
17. Confiança: alta.

### WOC-021 Campanha de WhatsApp com fluxo de automação
1. Nome: Fluxo de automação em Campanhas de WhatsApp.
2. Módulo: Campanhas > WhatsApp (construtor de automação embutido).
3. Objetivo: cada contato que recebe o disparo entra num fluxo de ações [C] (https://ajuda.clint.digital/pt-BR/articles/15961131-como-criar-um-fluxo-de-automacao-em-campanhas-de-whatsapp).
4. Problema: disparo isolado sem continuidade.
5. Funcionamento [C]: tipo de envio **Fluxo de automação**; na tela do fluxo, modelo em **Fora da janela** via **+ Selecionar modelo** e montagem no construtor; componente **Iniciar outra automação** reaproveita automação existente.
6. Fluxo [C]: Campanhas > WhatsApp > **Enviar WhatsApp** > nome, Conta da Meta, Dispositivo > **Fluxo de automação** > agora ou agendado > **Próximo** > montar fluxo > **Salvar** > **Próximo** > contatos > **Salvar Seleção** > Configurações Opcionais > **Próximo** > **Enviar WhatsApp**.
7. Dados: idem WOC-020.
8. Regras: as mesmas regras de negócio/atendente do WOC-020 [C].
9. Dependências: módulo de Automações (artigo 13892138, fora do grupo).
10. Integrações: Meta.
11. Exceções: não documentado.
12. Limitações: não documentado [NV].
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15961131-como-criar-um-fluxo-de-automacao-em-campanhas-de-whatsapp (2026-07-17).
15. Aplicação: campanha de reativação de noivas que pediram orçamento e sumiram: template de Marketing, se responder "SIM" a IA qualifica data e local e cria tarefa para a consultora.
16. Complexidade: alta.
17. Confiança: alta.

### WOC-022 Relatórios das campanhas de WhatsApp Oficial
1. Nome: Relatório de campanha de WhatsApp.
2. Módulo: Campanhas > WhatsApp.
3. Objetivo: medir entrega e leitura.
4. Problema: saber quem não recebeu.
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/11158267-entenda-os-relatorios-das-campanhas-de-whatsapp-oficial): visão geral com **adicionados para envio**, **enviados**, **entregues**, **lidas**, **erro**; por campanha: nome, data de agendamento ou envio, conta, dispositivo, status geral e barra colorida com tooltip (lidas, entregues, erro, invalidadas). Relatório individual ao clicar; aba **Detalhes** com status por número. Filtros: data de agendamento, nome, status, data de criação, conta, dispositivo.
6. Fluxo: Campanhas > WhatsApp > clicar na campanha > **Detalhes**.
7. Dados: status de webhook da Meta [I].
8. Regras: definições na seção F.
9. Dependências: WOC-020.
10. Integrações: Meta.
11. Exceções: status "Erro de processamento".
12. Limitações: exportação CSV não citada para WhatsApp (citada para SMS e Voz) [NV]. Cliques em botões só com MM API (WOC-027).
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11158267-entenda-os-relatorios-das-campanhas-de-whatsapp-oficial (2025-09-17).
15. Aplicação: painel por campanha no Studio com funil enviados > entregues > lidas > respondeu > virou orçamento.
16. Complexidade: média.
17. Confiança: alta.

### WOC-023 Limites diários de envio e qualidade do número
1. Nome: Limites diários (messaging limits) e qualidade.
2. Módulo: WhatsApp Oficial (afeta Campanhas).
3. Objetivo: explicar quantas conversas novas podem ser iniciadas por dia.
4. Problema: campanhas maiores que o limite.
5. Funcionamento [C] [META] (https://ajuda.clint.digital/pt-BR/articles/14050475-entenda-os-limites-diarios-de-envio-de-mensagens-no-whatsapp-oficial): limite conta conversas novas iniciadas pela empresa em 24h; não se aplica a respostas. API Oficial: inicial sem verificação até 250; após verificar negócio até 1.000; depois até 10.000; uso consolidado até 100.000; máximo ilimitado. Meta avalia a cada 6 horas; sobe se nos últimos 7 dias iniciou conversas com pelo menos metade do limite atual e manteve boa qualidade. Coexistência: padrão 250; após 1.000 conversas em 30 dias com boa qualidade, 1.000; lista de envio em massa no máximo 256 contatos; sem verificação de negócio disponível; abrir o app ao menos uma vez a cada 13 dias. Limite compartilhado entre números da mesma conta Meta: o total é o do número de maior capacidade, não a soma. Limite por contato: no máximo 2 mensagens de marketing por dia somando todas as empresas.
6. Fluxo: nenhum.
7. Dados: qualidade (alta, média, baixa).
8. Regras: qualidade alta pode subir limite, média mantém, baixa pode reduzir [C]. Monitorar status verde/amarelo/vermelho e "Tier 1, 2 ou 3" [C] (https://ajuda.clint.digital/pt-BR/articles/11095990-como-evitar-o-banimento-de-chip-no-whatsapp-oficial).
9. Dependências: verificação de empresa.
10. Integrações: Meta.
11. Exceções: não documentado o que a Clint faz com contatos acima do limite (fila, falha, adiamento) [NV].
12. Limitações: [META] tudo.
13. Evidências: texto e tabelas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/14050475-entenda-os-limites-diarios-de-envio-de-mensagens-no-whatsapp-oficial (2026-03-12); https://ajuda.clint.digital/pt-BR/articles/11095990-como-evitar-o-banimento-de-chip-no-whatsapp-oficial (2025-04-16); https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial (2026-09-24).
15. Aplicação: o Studio deve mostrar o limite atual antes do disparo e dividir campanhas grandes em lotes diários; evitar marketing diário para a mesma noiva.
16. Complexidade: média.
17. Confiança: média (regras Meta mudam com frequência).

### WOC-024 Prevenção de banimento e reputação
1. Nome: Boas práticas para evitar banimento do número.
2. Módulo: WhatsApp Oficial.
3. Objetivo: manter reputação.
4. Problema: número limitado ou banido temporária ou permanentemente [C].
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/11095990-como-evitar-o-banimento-de-chip-no-whatsapp-oficial): Meta avalia taxa de bloqueios, denúncias, qualidade das mensagens, frequência e volume. Práticas: opt-in (formulário, conversa anterior, campanha com consentimento), templates aprovados, evitar excesso de palavras sensíveis ("promoção", "urgente", "última chance"), começar com volumes menores com contatos frios, priorizar engajados, monitorar qualidade semanalmente, tom humanizado com nome do cliente, primeira mensagem de valor, opção de saída ("responder 'sair'").
6. Fluxo: checklist final de 8 itens.
7. Dados: consentimento.
8. Regras: causas de banimento: massa sem consentimento, conteúdo sensível/enganoso, alta taxa de bloqueio/denúncia, falta de opt-in, ignorar alertas da Meta, automações mal configuradas [C].
9. Dependências: WOC-023, WOC-025.
10. Integrações: Meta.
11. Exceções: não documentado.
12. Limitações: [META].
13. Evidências: texto com exemplos de mensagem boa e ruim.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/11095990-como-evitar-o-banimento-de-chip-no-whatsapp-oficial (2025-04-16).
15. Aplicação: campo de opt-in no cadastro da cliente (data, origem, texto do consentimento), palavra de saída que aplica tag "nao_enviar_marketing".
16. Complexidade: baixa a média.
17. Confiança: alta.

### WOC-025 Erro 131049 e recuperação de qualidade
1. Nome: Erro 131049 "Para manter o engajamento saudável do ecossistema".
2. Módulo: WhatsApp Oficial.
3. Objetivo: explicar restrição por engajamento.
4. Problema: mensagens não entregues em massa.
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/13055717-erro-131049-para-manter-o-engajamento-saudavel-do-ecossistema-o-que-significa-e-como-resolver): Meta detecta padrão intrusivo (volume sem resposta, repetição, bloqueios, sem contexto/consentimento, templates massivos com baixo engajamento, bases frias, excesso fora da janela). Impacto: bloqueio parcial ou total de templates, limites menores, dificuldade de iniciar conversas, entregas em massa falhando; conversas na janela com engajamento real tendem a não ser afetadas.
6. Fluxo de recuperação [C]: parar massivos, priorizar conversas reais, pausar templates fracos, campanhas menores e segmentadas, CTA que pede resposta ("Responda SIM"). Volta ao normal em 2 a 14 dias, sem prazo fixo.
7. Dados: não se aplica.
8. Regras: em https://ajuda.clint.digital/pt-BR/articles/15247462-pausa-temporaria-de-modelos-de-marketing-do-whatsapp-oficial-para-numeros-dos-eua, o mesmo código 131049 identifica template de Marketing bloqueado para número dos EUA [C].
9. Dependências: WOC-023, WOC-026.
10. Integrações: Meta.
11. Exceções: ver acima.
12. Limitações: [META].
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/13055717-erro-131049-para-manter-o-engajamento-saudavel-do-ecossistema-o-que-significa-e-como-resolver (2025-12-09); https://ajuda.clint.digital/pt-BR/articles/15247462-pausa-temporaria-de-modelos-de-marketing-do-whatsapp-oficial-para-numeros-dos-eua (2026-09-02).
15. Aplicação: ao receber 131049, o Studio deve marcar o contato, não reenviar automaticamente e sugerir retomar por outra via (SMS ou ligação humana).
16. Complexidade: baixa.
17. Confiança: alta.

### WOC-026 Pausa de templates de Marketing para números dos EUA
1. Nome: Pausa temporária de Marketing para EUA.
2. Módulo: WhatsApp Oficial.
3. Objetivo: informar restrição da Meta.
4. Problema: envios para clientes nos EUA falham.
5. Funcionamento [C] [META] (https://ajuda.clint.digital/pt-BR/articles/15247462-pausa-temporaria-de-modelos-de-marketing-do-whatsapp-oficial-para-numeros-dos-eua): desde 1º de abril de 2025, templates de Marketing pausados para números dos EUA; Utilidade funciona; Marketing fora dos EUA funciona; empresa sediada nos EUA pode enviar Marketing para outros países; mensagens livres na janela funcionam; Canadá (+1) não é afetado. Anúncios Click to WhatsApp seguem ativos, só o reengajamento por template de Marketing para EUA fica pausado. Bloqueio retorna 131049 ("Esta mensagem não foi entregue a fim de manter um ecossistema saudável"). Teste em número americano: o número de teste precisa mandar mensagem antes para abrir a janela. Sem prazo para retomada.
6. Fluxo: nenhum.
7. Dados: país do destinatário.
8. Regras: item 5.
9. Dependências: WOC-013.
10. Integrações: Meta.
11. Exceções: não documentado.
12. Limitações: [META] pode ter sido revogado ou ampliado.
13. Evidências: texto e FAQ.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/15247462-pausa-temporaria-de-modelos-de-marketing-do-whatsapp-oficial-para-numeros-dos-eua (2026-09-02).
15. Aplicação: noivas brasileiras que moram nos EUA (destination wedding): usar Utilidade ou esperar a noiva escrever.
16. Complexidade: baixa (validar país antes do disparo).
17. Confiança: média.

### WOC-027 Marketing Messages API (MM API) e preço máximo por mil entregas
1. Nome: Marketing Messages API, lance (MAX PRICE) e alcance estimado.
2. Módulo: WhatsApp Oficial > aba **Dispositivos** > dispositivo > aba **Marketing Messages API**; Modelos de mensagem.
3. Objetivo: rota da Meta para templates de Marketing com entrega otimizada e medição de cliques em botões de link [C] (https://ajuda.clint.digital/pt-BR/articles/17152263-marketing-messages-api-entrega-otimizada-e-cliques-medidos).
4. Problema: melhorar alcance e medir cliques.
5. Funcionamento [C]: vale para Campanha, Automação e atividades, apenas templates de Marketing. Liga e desliga por número; coluna **MM API** mostra a rota. Lance: campo **Máximo que você paga** (selo **MAX PRICE**), em reais, preço final com taxas da Clint, por 1.000 mensagens entregues; mostra **Preço de tabela hoje** e porcentagem acima/abaixo; há teto. **Remover lance e usar preço de tabela** só antes de gravar na Meta. Coluna **PREÇO MÁXIMO** (por 1.000 entregues) na lista: "Preço de tabela" e "Sem lance definido", ou **Lance externo** (definido no Gerenciador do WhatsApp, cobrado pelo preço de tabela). Painel **Alcance estimado para este lance** com país e janela (**Último dia**, **Últimos 7 dias**, **Últimos 14 dias**, **Últimos 28 dias**), colunas **Lance**, **Pessoas alcançadas**, **Custo**.
6. Fluxo [C]: aba **Dispositivos** > dispositivo > aba **Marketing Messages API** > chave **Usar a Marketing Messages API neste dispositivo** > **Salvar alterações** > selo **Ativo**.
7. Dados: categoria Marketing, país, lance.
8. Regras [C]: aba só para administradores; dono do BM deve aceitar os termos de mensagens de marketing no WhatsApp Manager; ativar não exige recadastro nem nova aprovação de templates; desligar perde otimização e medição de cliques; paga só o entregue, nunca acima do lance. Modelo com lance gravado sai obrigatoriamente pela MM API, verificado em Conversas, Campanha, Automação e integrações por API; recusado na hora, sem fallback. Quatro motivos de recusa: dispositivo sem MM API; botão de Flow (Meta não aceita lance com Flow); modelo saiu da categoria Marketing; rota não confirmada (categoria ou dispositivo não identificados). Em Campanha, a campanha não é criada até corrigir. Campo desabilitado quando: número sem MM API, conta não liberada pela Meta para preço máximo, ou recurso depende do plano.
9. Dependências: WOC-015, WOC-020.
10. Integrações: Meta (Marketing Messages API).
11. Exceções: sem histórico suficiente o painel avisa em vez de estimar.
12. Limitações: plano exigido não especificado ("depende de habilitação no seu plano") [NV]. [META] recurso novo, sujeito a mudança.
13. Evidências: texto (artigo referencia link app.useclint.com/help, domínio diferente).
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/17152263-marketing-messages-api-entrega-otimizada-e-cliques-medidos (2026-09-24).
15. Aplicação: baixa prioridade para o Studio; útil só para campanhas grandes de cursos. Medição de cliques no botão de link do template seria útil para landing de inscrição de curso.
16. Complexidade: alta.
17. Confiança: alta (artigo recente e detalhado).

### WOC-028 Visão geral: Clint como BSP com WhatsApp e Instagram oficiais, planos e IA
1. Nome: Canais Meta oficiais na Clint (WhatsApp Oficial, Co-Ex, Instagram Direct).
2. Módulo: Conversas.
3. Objetivo: posicionamento e resumo de planos.
4. Problema: comparar com WhatsApp Web/QR Code.
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/18514574-a-clint-e-um-crm-com-ia-que-ja-vem-com-whatsapp-e-instagram-pela-api-oficial-da-meta): Clint é Meta Business Partner e BSP; conexão pelo cadastro da Meta, sem QR Code de WhatsApp Web e sem celular ligado (QR só na Co-Ex). Mesma caixa de Conversas para WhatsApp e Instagram (directs, comentários, menções, respostas a stories); contatos dos dois canais podem ter históricos mesclados. Ligações de WhatsApp citadas como recurso do WhatsApp Oficial.
6. Fluxo: links para WOC-001, WOC-008 e artigo de Instagram.
7. Dados: não se aplica.
8. Regras [C]: Instagram Direct ilimitado em Basic, Pro e Max; WhatsApp Oficial: 3 números no Pro, ilimitados no Max, Basic e Pro podem adicionar números; todo plano com pelo menos 1 agente de IA, conversas cobradas por consumo com teto diário e mensal definido pelo cliente; mensagens do WhatsApp cobradas por mensagem entregue, em reais, na Carteira Clint.
9. Dependências: Agentes de IA, Aura, funil, automações, API e webhooks.
10. Integrações: Meta.
11. Exceções: não documentado.
12. Limitações: preços dos planos não citados [NV].
13. Evidências: texto, tabela, case WBC Trade (agente responde 8 em 10 contatos novos em até 5 minutos).
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/18514574-a-clint-e-um-crm-com-ia-que-ja-vem-com-whatsapp-e-instagram-pela-api-oficial-da-meta (2026-11-19).
15. Aplicação: inbox único WhatsApp + Instagram no Studio (noivas chegam muito pelo Instagram).
16. Complexidade: alta.
17. Confiança: alta (artigo é também material de marketing).

### WOC-029 Campanha de SMS
1. Nome: Disparo de SMS em massa.
2. Módulo: Campanhas > SMS.
3. Objetivo: SMS com link clicável para conversão.
4. Problema: canal adicional fora do WhatsApp.
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/6170675-como-fazer-uma-campaha-de-sms, https://ajuda.clint.digital/pt-BR/articles/8029533-como-funcionam-os-disparos-de-sms): nome, texto, agora ou agendado, contatos, revisão. Créditos pré-bloqueados ao selecionar contatos; limpeza automática de inválidos e duplicados.
6. Fluxo [C] (https://ajuda.clint.digital/pt-BR/articles/6170675-como-fazer-uma-campaha-de-sms): **Campanhas** > **Enviar SMS** > nome e texto > agora ou agendar > **Próximo** > contatos por quatro vias: **selecionar contatos** (só contatos com telefone, filtros) > **Salvar seleção**; **Importar telefones .csv** > **Importar agora** > arquivo só com coluna Telefone > associar a **Número de Telefone** > **Continuar** > **Continuar**; **Adicionar contato** (nome e telefone); **inserir um número manualmente** > Enter ou **+** > revisar > **Enviar SMS**.
7. Dados: texto, telefones.
8. Regras [C]: até 1060 caracteres; cada 160 caracteres consome 1 crédito; mensagem com caracteres especiais consome 2 créditos (https://ajuda.clint.digital/pt-BR/articles/8029533-como-funcionam-os-disparos-de-sms); SMS sem acentuação por padrão das operadoras; links passam por moderação; palavras proibidas (religiosas, políticas, nomes de bancos, xingamentos, operadoras) no corpo e no link.
9. Dependências: créditos (WOC-035).
10. Integrações: operadoras (não nomeadas) [NV].
11. Exceções: ver relatórios.
12. Limitações: ver seção F.
13. Evidências: texto, vídeo YouTube (bz17NIgiY94).
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/6170675-como-fazer-uma-campaha-de-sms (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/8029533-como-funcionam-os-disparos-de-sms (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/6561059-faq-campanhas (2023-04-17).
15. Aplicação: lembrete de véspera para noivas e madrinhas com link do endereço (Waze/Maps) quando o WhatsApp falhar; aviso de turma de curso.
16. Complexidade: média (integração com gateway de SMS, cobrança por crédito).
17. Confiança: alta.

### WOC-030 Link rastreável em SMS
1. Nome: Contabilização de cliques no link do SMS.
2. Módulo: Campanhas > SMS.
3. Objetivo: encurtar e rastrear link automaticamente [C] (https://ajuda.clint.digital/pt-BR/articles/12857099-como-incluir-link-traqueavel-em-campanhas-de-sms).
4. Problema: medir interesse sem ferramenta externa.
5. Funcionamento [C]: ao colar link no texto aparece a opção **Habilitar contabilização de cliques no link**; ativada, a Clint converte em link curto rastreável no momento do envio; o contato vê o link curto.
6. Fluxo [C]: escrever SMS > colar URL > ativar opção > seguir campanha. Relatório: Campanhas > SMS > **Ver Relatório** > área **Cliques no link** (quantas vezes clicado) > **Detalhes** lista contatos com status **Clicou no link**.
7. Dados: URL.
8. Regras: não precisa encurtar por fora [C].
9. Dependências: WOC-029.
10. Integrações: encurtador próprio [I].
11. Exceções: não documentado (domínio do link curto, validade) [NV].
12. Limitações: "quantas vezes" clicado, sem distinguir cliques únicos [NV].
13. Evidências: texto, vídeo YouTube (CB4AasKyjl4).
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/12857099-como-incluir-link-traqueavel-em-campanhas-de-sms (2025-11-18).
15. Aplicação: SMS com link para formulário de briefing da noiva ou inscrição em curso, marcando quem clicou para follow-up.
16. Complexidade: média (encurtador com redirecionamento e registro por contato).
17. Confiança: alta.

### WOC-031 Relatórios de campanhas de SMS
1. Nome: Relatório de SMS.
2. Módulo: Campanhas > SMS.
3. Objetivo: acompanhar entrega e créditos.
4. Problema: saber quem recebeu.
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/8029599-entenda-os-relatorios-das-campanhas-de-sms, https://ajuda.clint.digital/pt-BR/articles/6326549-relatorio-de-campanha-de-sms): relatório gerado conforme envio, até 24h para concluir; tela inicial com data e créditos; status de campanha; sumário; detalhamento por número; **Baixar .CSV**; campanha registrada no histórico de cada contato existente.
6. Fluxo: clicar na campanha.
7. Dados: retorno da operadora.
8. Regras: definições na seção F.
9. Dependências: WOC-029.
10. Integrações: operadoras.
11. Exceções: "Não entregue" por celular desligado, inativo, fora de cobertura, problema na operadora.
12. Limitações: erros de cópia no artigo (ver seção C).
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8029599-entenda-os-relatorios-das-campanhas-de-sms (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/6326549-relatorio-de-campanha-de-sms (2022-09-16).
15. Aplicação: registrar no histórico da cliente cada SMS enviado e status.
16. Complexidade: média.
17. Confiança: média (inconsistências textuais).

### WOC-032 SMS Flash
1. Nome: Disparo de SMS Flash.
2. Módulo: Campanhas > SMS > aba **SMS Flash**.
3. Objetivo: mensagem em tela cheia ("pop-up") que não vai para a caixa de entrada [C] (https://ajuda.clint.digital/pt-BR/articles/8029618-como-fazer-disparo-de-sms-flash).
4. Problema: chamar atenção imediata.
5. Funcionamento [C]: nome, mensagem, agora ou agendado, pré-visualização em tempo real à direita, contatos por CSV ou da plataforma. Métricas na tela: campanha, data de agendamento, créditos consumidos, resultado, status.
6. Fluxo [C]: Campanhas > **Enviar SMS Flash** (ou Enviar SMS > SMS Flash) > nome > mensagem > agora/agendar > **Próximo** > CSV ou contatos > **Próximo**. Créditos em **Créditos de SMS**.
7. Dados: texto, contatos.
8. Regras [C]: links não são clicáveis; acentos desabilitados na plataforma; algumas operadoras não entregam como Flash para 100% da base; números Vivo recebem como SMS padrão.
9. Dependências: créditos de SMS [C].
10. Integrações: operadoras.
11. Exceções: fallback para SMS padrão.
12. Limitações: tabela de valores só em imagem [NV]; limite de caracteres não documentado [NV].
13. Evidências: texto, vídeo YouTube (HZPAVDhtyPs), imagem da tabela.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8029618-como-fazer-disparo-de-sms-flash (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/8135750-saiba-mais-sobre-as-campanhas-de-mensagem-de-voz-sms-e-sms-flash (2026-09-16).
15. Aplicação: pouco útil para beleza; talvez "Sua maquiadora chega em 15 min" no dia do casamento.
16. Complexidade: média (depende do gateway suportar classe 0).
17. Confiança: média.

### WOC-033 Campanha de Mensagem de Voz (ligação gravada em massa)
1. Nome: Disparo de Mensagem de Voz.
2. Módulo: Campanhas > Mensagem de Voz.
3. Objetivo: ligação gravada personalizada do especialista para a base [C] (https://ajuda.clint.digital/pt-BR/articles/6170676-como-fazer-disparo-de-mensagem-de-voz-em-massa).
4. Problema: lembretes humanizados e presença em eventos.
5. Funcionamento [C]: anexar ou gravar áudio na plataforma, agora ou agendado, contatos (mesmas quatro vias do SMS), revisar, enviar.
6. Fluxo [C]: **Campanhas** > **Mensagem de Voz** > **Enviar mensagem de voz** > nome > anexar ou gravar áudio > imediato ou agendado > **Próximo** > contatos > revisar > **Enviar mensagem de voz**.
7. Dados: áudio mp3, mp4, m4a, ogg, wav, acc, mpeg [C].
8. Regras [C] (https://ajuda.clint.digital/pt-BR/articles/8029136-como-funcionam-os-disparos-de-mensagens-de-voz): cada bloco de 30 segundos = 1 crédito; cobrança pelo tempo ouvido (1 a 30s = 1 crédito; 31 a 45s de um áudio de 45s = +1); créditos pré-bloqueados pelo pior caso (todos ouvem tudo) e diferença devolvida; sem limite de duração, recomendado até 30 segundos; envio imediato em até 15 minutos; agendado começa na hora e pode levar até 1 hora; número exibido: DDD da região do lead + número aleatório das linhas da Clint.
9. Dependências: créditos de Voz.
10. Integrações: operadoras.
11. Exceções: inválidos e duplicados removidos.
12. Limitações: ver seção F.
13. Evidências: texto, vídeo YouTube (TYA-tfDlzNo).
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/6170676-como-fazer-disparo-de-mensagem-de-voz-em-massa (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/8029136-como-funcionam-os-disparos-de-mensagens-de-voz (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/6561059-faq-campanhas (2023-04-17).
15. Aplicação: áudio da dona do estúdio convidando ex-alunas para nova turma de curso, ou lembrete para madrinhas do horário de chegada.
16. Complexidade: alta (telefonia, detecção de atendimento, tempo ouvido).
17. Confiança: alta.

### WOC-034 Relatórios de Mensagem de Voz
1. Nome: Relatório de Mensagem de Voz.
2. Módulo: Campanhas > Mensagem de Voz.
3. Objetivo: medir atendimento e escuta.
4. Problema: saber quem ouviu.
5. Funcionamento [C] (https://ajuda.clint.digital/pt-BR/articles/8029331-entenda-os-relatorios-de-mensagens-de-voz, https://ajuda.clint.digital/pt-BR/articles/6329344-relatorio-de-campanha-de-mensagem-de-voz): tela inicial com data, quantos atenderam, créditos; gráfico de atendidos; status em tempo real; sumário; detalhamento; ouvir o áudio enviado; **Baixar .CSV**; histórico do contato. Até 24h para concluir.
6. Fluxo: clicar na campanha.
7. Dados: retorno de telefonia.
8. Regras: definições na seção F.
9. Dependências: WOC-033.
10. Integrações: operadoras.
11. Exceções: telefone inexistente/inválido.
12. Limitações: não documentado.
13. Evidências: texto e capturas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8029331-entenda-os-relatorios-de-mensagens-de-voz (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/6329344-relatorio-de-campanha-de-mensagem-de-voz (2022-09-16).
15. Aplicação: priorizar ligação humana para quem "Ouviu tudo".
16. Complexidade: média.
17. Confiança: alta.

### WOC-035 Créditos de campanhas (pacotes e quantidade personalizada)
1. Nome: Compra de créditos de SMS, SMS Flash e Voz.
2. Módulo: Campanhas > **Créditos de SMS** / **Créditos de Voz** / **Adquirir créditos**.
3. Objetivo: pré-pago para campanhas.
4. Problema: pagar só o que usa.
5. Funcionamento [C]: tela com saldo à esquerda e pacotes à direita; pagamento boleto (compensação até 3 dias) ou cartão; PIX via chat (https://ajuda.clint.digital/pt-BR/articles/8029576-como-adicionar-creditos-para-enviar-sms, https://ajuda.clint.digital/pt-BR/articles/8029182-como-adicionar-creditos-para-enviar-mensagens-de-voz). Compra personalizada (https://ajuda.clint.digital/pt-BR/articles/15325706-compre-uma-quantidade-personalizada-de-creditos-em-campanhas): bloco **Comprar uma quantidade específica**, linha "Aplicando R$ X por crédito", botão **Selecionar - R$ XX,XX** (rótulo transcrito da captura), PIX ou cartão; preço do maior pacote cujo tamanho é menor ou igual à quantidade; abaixo do menor pacote usa preço do menor; mínimo R$ 5,00; máximo por transação do processador; divisor **OU ESCOLHA UM PACOTE SUGERIDO**.
6. Fluxo: item 5.
7. Dados: quantidade, meio de pagamento.
8. Regras [C]: créditos não expiram; módulo Campanhas não tem custo próprio (https://ajuda.clint.digital/pt-BR/articles/6561059-faq-campanhas).
9. Dependências: WOC-029, WOC-032, WOC-033.
10. Integrações: processador de pagamento (não nomeado).
11. Exceções: valor acima do máximo: fazer duas compras.
12. Limitações: tabela de preços na seção F.
13. Evidências: texto e tabelas.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8029576-como-adicionar-creditos-para-enviar-sms (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/8029182-como-adicionar-creditos-para-enviar-mensagens-de-voz (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/15325706-compre-uma-quantidade-personalizada-de-creditos-em-campanhas (2026-06-01); https://ajuda.clint.digital/pt-BR/articles/6561059-faq-campanhas (2023-04-17).
15. Aplicação: modelo de carteira pré-paga com faixa de preço por volume, reaproveitável para créditos de IA ou SMS no Studio.
16. Complexidade: média.
17. Confiança: alta.

### WOC-036 Higienização de base e pré-bloqueio de créditos
1. Nome: Limpeza automática de números e reserva de créditos.
2. Módulo: Campanhas (SMS, Voz; WhatsApp mostra "invalidadas").
3. Objetivo: não gastar créditos com inválidos.
4. Problema: bases importadas com duplicados e erros.
5. Funcionamento [C]: remove duplicados e erros de formatação (DDD inexistente, caracteres especiais, letras) antes do envio; esses não são cobrados; créditos reservados ao selecionar contatos (https://ajuda.clint.digital/pt-BR/articles/8029136-como-funcionam-os-disparos-de-mensagens-de-voz, https://ajuda.clint.digital/pt-BR/articles/8029533-como-funcionam-os-disparos-de-sms, https://ajuda.clint.digital/pt-BR/articles/6326549-relatorio-de-campanha-de-sms).
6. Fluxo: automático.
7. Dados: telefones.
8. Regras: item 5.
9. Dependências: WOC-035.
10. Integrações: nenhuma.
11. Exceções: "Invalidados pela operadora" detectados só depois [C].
12. Limitações: regra exata de validação não documentada [NV].
13. Evidências: texto.
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8029136-como-funcionam-os-disparos-de-mensagens-de-voz (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/8029533-como-funcionam-os-disparos-de-sms (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/6326549-relatorio-de-campanha-de-sms (2022-09-16); https://ajuda.clint.digital/pt-BR/articles/6561059-faq-campanhas (2023-04-17).
15. Aplicação: normalizar telefones das clientes no formato E.164 ao cadastrar (noiva, mãe da noiva, madrinhas) e deduplicar antes de qualquer disparo.
16. Complexidade: baixa.
17. Confiança: alta.

### WOC-037 Estratégia combinada Voz + SMS + SMS Flash
1. Nome: Uso conjunto dos canais de campanha.
2. Módulo: Campanhas.
3. Objetivo: impacto individual e humanizado em massa [C] (https://ajuda.clint.digital/pt-BR/articles/8135750-saiba-mais-sobre-as-campanhas-de-mensagem-de-voz-sms-e-sms-flash).
4. Problema: atenção e conversão em lançamentos, eventos, lives.
5. Funcionamento [C]: Voz gera conexão (ligação do especialista), SMS converte com link, SMS Flash chama atenção sem link. No áudio, avisar que um SMS virá em seguida (https://ajuda.clint.digital/pt-BR/articles/6561059-faq-campanhas, https://ajuda.clint.digital/pt-BR/articles/8029136-como-funcionam-os-disparos-de-mensagens-de-voz).
6. Fluxo: disparar campanhas em paralelo (sem orquestração automática documentada) [I].
7. Dados: não se aplica.
8. Regras: nenhuma específica.
9. Dependências: WOC-029, WOC-032, WOC-033.
10. Integrações: operadoras.
11. Exceções: não documentado.
12. Limitações: não há sequência automática entre canais documentada [NV].
13. Evidências: texto, vídeo YouTube (NNRlXH38Wzc).
14. Fonte: https://ajuda.clint.digital/pt-BR/articles/8135750-saiba-mais-sobre-as-campanhas-de-mensagem-de-voz-sms-e-sms-flash (2026-09-16); https://ajuda.clint.digital/pt-BR/articles/6561059-faq-campanhas (2023-04-17).
15. Aplicação: lançamento de mentoria: áudio da mentora + SMS com link de inscrição + WhatsApp template para quem tem opt-in.
16. Complexidade: média.
17. Confiança: média.

---

## B. Regras, números e detalhes finos

WhatsApp Oficial: conexão, número e conta
- Permissão de usuário "Adicionar um novo dispositivo" exigida para cadastrar dispositivo oficial. https://ajuda.clint.digital/pt-BR/articles/13612949-como-conectar-um-novo-dispositivo-de-whatsapp-oficial-na-clint https://ajuda.clint.digital/pt-BR/articles/13675861-como-conectar-dispositivo-de-whatsapp-oficial-na-clint
- Checkboxes obrigatórios: "Tenho uma conta no Meta Business Manager e estou ciente das permissões necessárias"; "Tenho um número pronto que atende aos requisitos"; na migração, "Estou ciente dos passos necessários para a migração da minha conta do WhatsApp Business". https://ajuda.clint.digital/pt-BR/articles/13612949-como-conectar-um-novo-dispositivo-de-whatsapp-oficial-na-clint https://ajuda.clint.digital/pt-BR/articles/13942104-como-realizar-a-migracao-para-a-linha-de-credito-da-clint
- Ativos selecionados no modal da Meta: Portfólio Empresarial, Conta do WhatsApp Business, Página do Facebook, Conta de Anúncios. https://ajuda.clint.digital/pt-BR/articles/13612949-como-conectar-um-novo-dispositivo-de-whatsapp-oficial-na-clint
- Opções "Adicionar número mais tarde" e "Usar apenas nome de exibição" não funcionam na Clint. https://ajuda.clint.digital/pt-BR/articles/13612949-como-conectar-um-novo-dispositivo-de-whatsapp-oficial-na-clint
- Ao final: Nome do dispositivo + Setor de atendimento + Finalizar (ou Atualizar, na migração) + Fechar e concluir. https://ajuda.clint.digital/pt-BR/articles/13612949-como-conectar-um-novo-dispositivo-de-whatsapp-oficial-na-clint https://ajuda.clint.digital/pt-BR/articles/13942104-como-realizar-a-migracao-para-a-linha-de-credito-da-clint
- Aprovação de número: 1 a 7 dias úteis; até 14 dias úteis com pendências. [META] https://ajuda.clint.digital/pt-BR/articles/11426821-como-cadastrar-um-novo-numero-na-api-oficial-do-whatsapp https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial
- Liberação após correções do modal: de algumas horas até 2 dias úteis. https://ajuda.clint.digital/pt-BR/articles/13047413-o-que-fazer-quando-o-numero-nao-aparece-no-modal-da-meta-para-conexao-com-a-api-oficial
- Liberação de número em outro BSP/WABA: 1 a 5 dias (úteis em https://ajuda.clint.digital/pt-BR/articles/13118464-como-validar-o-numero-do-whatsapp-oficial-e-remover-o-status-pendente-na-meta). https://ajuda.clint.digital/pt-BR/articles/13047413-o-que-fazer-quando-o-numero-nao-aparece-no-modal-da-meta-para-conexao-com-a-api-oficial https://ajuda.clint.digital/pt-BR/articles/13118464-como-validar-o-numero-do-whatsapp-oficial-e-remover-o-status-pendente-na-meta
- Validação: código de 6 dígitos por SMS, ou código falado por ligação; retry após 5 a 30 minutos. https://ajuda.clint.digital/pt-BR/articles/13118464-como-validar-o-numero-do-whatsapp-oficial-e-remover-o-status-pendente-na-meta
- Estados de número: Pendente (Pending), Ativo/Connected. https://ajuda.clint.digital/pt-BR/articles/13118464-como-validar-o-numero-do-whatsapp-oficial-e-remover-o-status-pendente-na-meta
- Estados de dispositivo na Clint: "Aguardando migração", "Conectado", "Dispositivo criado, mas não conectado"; tela "Migração necessária"; status na conta antiga "Transferido"/"Transferred". https://ajuda.clint.digital/pt-BR/articles/13942104-como-realizar-a-migracao-para-a-linha-de-credito-da-clint https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint
- "Aguardando migração" por mais de 15 minutos: 3 pontos > Reautenticar. Se travou por 2FA: chamar suporte, não reiniciar. https://ajuda.clint.digital/pt-BR/articles/13942104-como-realizar-a-migracao-para-a-linha-de-credito-da-clint https://ajuda.clint.digital/pt-BR/articles/15366957-como-desativar-a-autenticacao-em-duas-etapas-2fa-para-realizar-a-migracao
- Foto de perfil: JPG ou PNG, mínimo 192 x 192 px; cache de algumas horas para contatos antigos. https://ajuda.clint.digital/pt-BR/articles/13119800-como-colocar-foto-de-perfil-no-numero-do-whatsapp-api-oficial-da-meta
- Pagamento normaliza em minutos; falhas recorrentes em horas. https://ajuda.clint.digital/pt-BR/articles/13122286-como-configurar-a-forma-de-pagamento-do-whatsapp-oficial-dentro-da-meta
- Migração preserva número, nome de exibição, qualidade, limites, status de conta oficial, templates aprovados elegíveis; não migra histórico anterior, templates não aprovados, números de teste. https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint
- Não excluir o número do sistema antigo antes de migrar (risco de bloqueio temporário e perda de qualidade). https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint
- Plano: WhatsApp Oficial 3 números no Pro, ilimitados no Max; Basic e Pro podem adicionar números; Instagram Direct ilimitado em Basic, Pro, Max; pelo menos 1 agente de IA por plano com teto de gasto diário e mensal. https://ajuda.clint.digital/pt-BR/articles/18514574-a-clint-e-um-crm-com-ia-que-ja-vem-com-whatsapp-e-instagram-pela-api-oficial-da-meta

Coexistência
- Pré-requisitos: app Business ativo; WABA sem meio de pagamento ou linha de crédito; sem Co-Ex ativa em outra plataforma (ex.: Kommo); 2FA removido temporariamente; administrador do BM; celular em mãos. https://ajuda.clint.digital/pt-BR/articles/13368061-coexistencia-no-whatsapp-oficial-saiba-como-usar-o-whatsapp-business-app-junto-com-a-clint
- Opção no celular: "Compartilhar todas as conversas" (texto de 2026-07-21 diz que sincroniza; nota antiga no mesmo artigo diz "ainda não está disponível na Clint"). https://ajuda.clint.digital/pt-BR/articles/13368061-coexistencia-no-whatsapp-oficial-saiba-como-usar-o-whatsapp-business-app-junto-com-a-clint
- Sincronização de histórico começa em cerca de 1 hora. https://ajuda.clint.digital/pt-BR/articles/13368061-coexistencia-no-whatsapp-oficial-saiba-como-usar-o-whatsapp-business-app-junto-com-a-clint
- Não sincroniza: grupos, WhatsApp para Windows e WearOS, status, catálogo, chamadas de voz/vídeo. https://ajuda.clint.digital/pt-BR/articles/13368061-coexistencia-no-whatsapp-oficial-saiba-como-usar-o-whatsapp-business-app-junto-com-a-clint
- Limites Co-Ex: 250 conversas novas por dia; 1.000 após 1.000 conversas em 30 dias com boa qualidade; lista de envio em massa até 256 contatos; abrir o app ao menos uma vez a cada 13 dias. [META] https://ajuda.clint.digital/pt-BR/articles/14050475-entenda-os-limites-diarios-de-envio-de-mensagens-no-whatsapp-oficial
- Desabilitados na Co-Ex: templates pelo app, edição de mensagens, mensagens temporárias, listas de transmissão, sincronização de grupos, localização ao vivo. [META] https://ajuda.clint.digital/pt-BR/articles/13701697-regras-e-comportamentos-da-coexistencia-de-whatsapp-oficial
- Caminho no app para desconectar: Configurações > Conta > Plataforma do WhatsApp Business > Desconectar / Remover a Clint. https://ajuda.clint.digital/pt-BR/articles/13337704-casos-de-uso-da-coexistencia-no-whatsapp-oficial https://ajuda.clint.digital/pt-BR/articles/14499588-meu-numero-em-modo-coexistencia-nao-conecta-a-api-oficial-o-que-fazer

Cobrança e limites (Meta)
- Cobrança por mensagem desde 1º de julho de 2025, por categoria e país. [META] https://ajuda.clint.digital/pt-BR/articles/11696903-nova-politica-de-cobranca-do-whatsapp-business-o-que-voce-precisa-saber-a-partir-de-1%C2%BA-de-julho-de-2025
- Marketing sempre cobrado; Utilidade grátis na janela de 24h; Autenticação sempre cobrada com desconto por volume; Serviço grátis na janela. [META] https://ajuda.clint.digital/pt-BR/articles/11696903-nova-politica-de-cobranca-do-whatsapp-business-o-que-voce-precisa-saber-a-partir-de-1%C2%BA-de-julho-de-2025
- Janela gratuita estendida de até 72h para entradas por anúncio "Enviar mensagem no WhatsApp" ou botão de ação no Facebook, se a empresa responder em até 24h. [META] https://ajuda.clint.digital/pt-BR/articles/11696903-nova-politica-de-cobranca-do-whatsapp-business-o-que-voce-precisa-saber-a-partir-de-1%C2%BA-de-julho-de-2025
- Faixas de desconto exemplo: base, -5%, -10%, -15%, -20%, por categoria e país. [META] https://ajuda.clint.digital/pt-BR/articles/11696903-nova-politica-de-cobranca-do-whatsapp-business-o-que-voce-precisa-saber-a-partir-de-1%C2%BA-de-julho-de-2025
- Utilidade dentro da janela grátis "desde 1º de abril de 2025" (segundo outro artigo). [META] https://ajuda.clint.digital/pt-BR/articles/15247462-pausa-temporaria-de-modelos-de-marketing-do-whatsapp-oficial-para-numeros-dos-eua
- Mensagens cobradas por mensagem entregue, em reais, na Carteira Clint. https://ajuda.clint.digital/pt-BR/articles/18514574-a-clint-e-um-crm-com-ia-que-ja-vem-com-whatsapp-e-instagram-pela-api-oficial-da-meta
- Preço máximo MM API em reais, com taxas da Clint, por 1.000 entregues; histórico de 1, 7, 14 ou 28 dias. https://ajuda.clint.digital/pt-BR/articles/17152263-marketing-messages-api-entrega-otimizada-e-cliques-medidos
- Limites diários API: 250 (sem verificação), 1.000 (verificado), 10.000, 100.000, ilimitado. Avaliação a cada 6 horas; aumento se usou pelo menos metade do limite nos últimos 7 dias com boa qualidade. [META] https://ajuda.clint.digital/pt-BR/articles/14050475-entenda-os-limites-diarios-de-envio-de-mensagens-no-whatsapp-oficial
- Limite compartilhado entre números da mesma conta Meta = o maior limite entre eles, não a soma. [META] https://ajuda.clint.digital/pt-BR/articles/14050475-entenda-os-limites-diarios-de-envio-de-mensagens-no-whatsapp-oficial
- Máximo 2 mensagens de marketing por contato por dia, somando todas as empresas. [META] https://ajuda.clint.digital/pt-BR/articles/14050475-entenda-os-limites-diarios-de-envio-de-mensagens-no-whatsapp-oficial
- Qualidade: verde/amarelo/vermelho; nível Tier 1, 2 ou 3. [META] https://ajuda.clint.digital/pt-BR/articles/11095990-como-evitar-o-banimento-de-chip-no-whatsapp-oficial
- Recuperação de qualidade após 131049: 2 a 14 dias. [META] https://ajuda.clint.digital/pt-BR/articles/13055717-erro-131049-para-manter-o-engajamento-saudavel-do-ecossistema-o-que-significa-e-como-resolver
- Pausa de Marketing para EUA desde 1º de abril de 2025, sem prazo de retomada; Canadá não afetado. [META] https://ajuda.clint.digital/pt-BR/articles/15247462-pausa-temporaria-de-modelos-de-marketing-do-whatsapp-oficial-para-numeros-dos-eua

Templates
- Formato de variáveis {{1}}, {{2}}, com exemplo obrigatório para cada. https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta
- Nome convertido para minúsculas e sublinhados. https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta
- Status citados: aprovado, "Em análise", "{} Variáveis pendentes". Botão "+ Mapear variável". https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta
- Não editáveis: nome, idioma, canal. https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta
- Exclusão: digitar APAGAR; remove todas as versões de idioma; nome bloqueado por cerca de 30 dias na Meta. [META] https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta
- Exclusão antiga: só remove da Clint; botão "Excluir e Suspender" suspende automações que usam o modelo. https://ajuda.clint.digital/pt-BR/articles/12885024-como-remover-um-modelo-de-mensagem-de-whatsapp-oficial-na-clint
- Botão de URL aceita variável dinâmica no final do link. https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta
- Template com botão de Flow não aceita lance (preço máximo). [META] https://ajuda.clint.digital/pt-BR/articles/17152263-marketing-messages-api-entrega-otimizada-e-cliques-medidos
- Templates sem variáveis mapeadas não ficam disponíveis para envio. https://ajuda.clint.digital/pt-BR/articles/9462866-como-criar-modelos-de-mensagem-para-o-whatsapp-oficial-com-variaveis-personalizadas
- Na Co-Ex, templates precisam ser sincronizados manualmente. https://ajuda.clint.digital/pt-BR/articles/13337704-casos-de-uso-da-coexistencia-no-whatsapp-oficial

Janela e agendamento
- Janela de 24h abre com mensagem do contato, fecha 24h após a última mensagem recebida; template não abre janela. [META] https://ajuda.clint.digital/pt-BR/articles/9518759-como-funcionam-as-janelas-de-conversacao-no-whatsapp-oficial
- Indicador visual com corte em 5 horas restantes. https://ajuda.clint.digital/pt-BR/articles/9518759-como-funcionam-as-janelas-de-conversacao-no-whatsapp-oficial
- Agendamento com par template (janela fechada) + texto livre (janela aberta), decidido na hora do envio. https://ajuda.clint.digital/pt-BR/articles/11950700-como-fazer-agendamento-de-mensagem-com-modelos-do-whatsapp-oficial https://ajuda.clint.digital/pt-BR/articles/12293892-como-fazer-um-agendamento-de-mensagem-de-modelos-do-whatsapp-oficial-pela-versao-mobile

Campanhas WhatsApp
- CSV: telefone DDI+DDD+número, ex. +554898075430. https://ajuda.clint.digital/pt-BR/articles/11155266-como-fazer-uma-campanha-de-whatsapp-oficial https://ajuda.clint.digital/pt-BR/articles/15961131-como-criar-um-fluxo-de-automacao-em-campanhas-de-whatsapp
- Configurações opcionais: tag, criar negócios em uma origem (atualiza negócio existente), status de conversa, atendente, "Manter atendente de acordo com a distribuição de dono do negócio". https://ajuda.clint.digital/pt-BR/articles/11155266-como-fazer-uma-campanha-de-whatsapp-oficial
- Status de campanha: Agendado, Cancelado, Completo, Em progresso, Erro de processamento. https://ajuda.clint.digital/pt-BR/articles/11158267-entenda-os-relatorios-das-campanhas-de-whatsapp-oficial
- Filtros de relatório: data de agendamento, nome, status, data de criação, conta, dispositivo. https://ajuda.clint.digital/pt-BR/articles/11158267-entenda-os-relatorios-das-campanhas-de-whatsapp-oficial
- MM API: recusa sem fallback por 4 motivos; campanha não é criada até corrigir. https://ajuda.clint.digital/pt-BR/articles/17152263-marketing-messages-api-entrega-otimizada-e-cliques-medidos

Códigos de erro
- 131042: problema de cobrança ou pagamento na Meta. https://ajuda.clint.digital/pt-BR/articles/13055152-erro-131042-problema-de-cobranca-ou-pagamento-bloqueando-o-envio-ao-enviar-mensagem-o-que-significa-e-como-resolver https://ajuda.clint.digital/pt-BR/articles/13122286-como-configurar-a-forma-de-pagamento-do-whatsapp-oficial-dentro-da-meta
- 131049: engajamento/ecossistema saudável; também bloqueio de Marketing para EUA. https://ajuda.clint.digital/pt-BR/articles/13055717-erro-131049-para-manter-o-engajamento-saudavel-do-ecossistema-o-que-significa-e-como-resolver https://ajuda.clint.digital/pt-BR/articles/15247462-pausa-temporaria-de-modelos-de-marketing-do-whatsapp-oficial-para-numeros-dos-eua
- "Billing incomplete / incomplete setup": configuração de cobrança incompleta. https://ajuda.clint.digital/pt-BR/articles/13122286-como-configurar-a-forma-de-pagamento-do-whatsapp-oficial-dentro-da-meta

SMS, SMS Flash, Voz
- SMS até 1060 caracteres; 1 crédito por 160 caracteres. https://ajuda.clint.digital/pt-BR/articles/6170675-como-fazer-uma-campaha-de-sms https://ajuda.clint.digital/pt-BR/articles/8029533-como-funcionam-os-disparos-de-sms https://ajuda.clint.digital/pt-BR/articles/6561059-faq-campanhas
- Caractere especial no SMS consome 2 créditos. https://ajuda.clint.digital/pt-BR/articles/8029533-como-funcionam-os-disparos-de-sms
- SMS sem acentuação; SMS Flash com acentos bloqueados na plataforma. https://ajuda.clint.digital/pt-BR/articles/6561059-faq-campanhas https://ajuda.clint.digital/pt-BR/articles/8029618-como-fazer-disparo-de-sms-flash
- Palavras proibidas em SMS (exemplos): gerente de projetos, eleições, cancelamento, suspeito, seu dispositivo, recrutando, C A I X A, periodo, part-time/full-time, Vereadora (https://ajuda.clint.digital/pt-BR/articles/6561059-faq-campanhas); STF, Superior Tribunal Eleitoral, Urnas, ditadura, deputadoFederal, deputadoEstadual, Invasao, RUSSIA, PALESTINA, MUCULMANO, GAZA (https://ajuda.clint.digital/pt-BR/articles/8029533-como-funcionam-os-disparos-de-sms).
- Links de SMS passam por moderação. https://ajuda.clint.digital/pt-BR/articles/8029533-como-funcionam-os-disparos-de-sms https://ajuda.clint.digital/pt-BR/articles/6561059-faq-campanhas
- Opção "Habilitar contabilização de cliques no link"; métrica "Cliques no link"; status "Clicou no link". https://ajuda.clint.digital/pt-BR/articles/12857099-como-incluir-link-traqueavel-em-campanhas-de-sms
- SMS Flash: links não clicáveis; operadora Vivo recebe SMS padrão. https://ajuda.clint.digital/pt-BR/articles/8029618-como-fazer-disparo-de-sms-flash
- Voz: 30 segundos = 1 crédito; cobra só ligação atendida, pelo tempo ouvido; recomendado até 30s; formatos mp3, mp4, m4a, ogg, wav, acc, mpeg. https://ajuda.clint.digital/pt-BR/articles/8029136-como-funcionam-os-disparos-de-mensagens-de-voz https://ajuda.clint.digital/pt-BR/articles/6170676-como-fazer-disparo-de-mensagem-de-voz-em-massa
- Disparo imediato em até 15 minutos; agendado pode levar até 1 hora. https://ajuda.clint.digital/pt-BR/articles/8029136-como-funcionam-os-disparos-de-mensagens-de-voz https://ajuda.clint.digital/pt-BR/articles/6561059-faq-campanhas
- Relatório completo em até 24h. https://ajuda.clint.digital/pt-BR/articles/8029599-entenda-os-relatorios-das-campanhas-de-sms https://ajuda.clint.digital/pt-BR/articles/8029331-entenda-os-relatorios-de-mensagens-de-voz
- Número exibido na Voz: DDD do lead + número aleatório das linhas da Clint. https://ajuda.clint.digital/pt-BR/articles/8029136-como-funcionam-os-disparos-de-mensagens-de-voz
- Preço SMS por crédito: 100 R$ 0,20; 500 R$ 0,15; 1.000 R$ 0,12; 5.000 R$ 0,11; 10.000 R$ 0,10; 20.000 R$ 0,09; 50.000 R$ 0,08; 100.000 R$ 0,07. https://ajuda.clint.digital/pt-BR/articles/8029576-como-adicionar-creditos-para-enviar-sms
- Preço Voz por crédito: 100 R$ 0,35; 500 R$ 0,30; 1.000 R$ 0,22; 5.000 R$ 0,20; 10.000 R$ 0,15; 20.000 R$ 0,14; 50.000 R$ 0,13; 100.000 R$ 0,12. https://ajuda.clint.digital/pt-BR/articles/8029182-como-adicionar-creditos-para-enviar-mensagens-de-voz
- SMS Flash usa "Créditos de SMS"; tabela própria só em imagem. https://ajuda.clint.digital/pt-BR/articles/8029618-como-fazer-disparo-de-sms-flash
- Compra personalizada: mínimo R$ 5,00; máximo por transação do processador; PIX ou cartão. https://ajuda.clint.digital/pt-BR/articles/15325706-compre-uma-quantidade-personalizada-de-creditos-em-campanhas
- Boleto: até 3 dias de compensação; PIX pelo chat (artigos de créditos). https://ajuda.clint.digital/pt-BR/articles/8029576-como-adicionar-creditos-para-enviar-sms https://ajuda.clint.digital/pt-BR/articles/8029182-como-adicionar-creditos-para-enviar-mensagens-de-voz
- Créditos não expiram. https://ajuda.clint.digital/pt-BR/articles/6561059-faq-campanhas https://ajuda.clint.digital/pt-BR/articles/8029136-como-funcionam-os-disparos-de-mensagens-de-voz https://ajuda.clint.digital/pt-BR/articles/8029533-como-funcionam-os-disparos-de-sms

---

## C. Contradições e desatualizações

1. **Quem cobra as mensagens do WhatsApp Oficial.** https://ajuda.clint.digital/pt-BR/articles/13122286-como-configurar-a-forma-de-pagamento-do-whatsapp-oficial-dentro-da-meta (2025-12-10) diz "A Clint (ainda) não faz a cobrança"; https://ajuda.clint.digital/pt-BR/articles/11155266-como-fazer-uma-campanha-de-whatsapp-oficial (2026-07-17) ainda diz "por enquanto, é gerenciada pela própria Meta"; https://ajuda.clint.digital/pt-BR/articles/13047214-o-que-fazer-quando-o-numero-que-voce-deseja-usar-na-api-oficial-do-whatsapp-ja-possui-uma-linha-de-credito-vinculada diz que a linha de crédito é configurada no Gerenciador da Meta. Já https://ajuda.clint.digital/pt-BR/articles/13942104-como-realizar-a-migracao-para-a-linha-de-credito-da-clint (2026-03-31) torna obrigatória a migração para a "linha de crédito da Clint", https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint (2026-10-13) diz que todas as mensagens passam a ser cobradas pela linha da Clint e https://ajuda.clint.digital/pt-BR/articles/18514574-a-clint-e-um-crm-com-ia-que-ja-vem-com-whatsapp-e-instagram-pela-api-oficial-da-meta (2026-11-19) diz que a cobrança sai em reais na Carteira Clint. O modelo atual parece ser cobrança pela Clint [I]; os artigos antigos estão desatualizados.
2. **Número com linha de crédito vinculada.** https://ajuda.clint.digital/pt-BR/articles/13047214-o-que-fazer-quando-o-numero-que-voce-deseja-usar-na-api-oficial-do-whatsapp-ja-possui-uma-linha-de-credito-vinculada e https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial dizem que não existe processo para reaproveitar ou migrar; https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint e https://ajuda.clint.digital/pt-BR/articles/13942104-como-realizar-a-migracao-para-a-linha-de-credito-da-clint ensinam a migrar o mesmo número para WABA nova da Clint mesmo vindo de outra plataforma com linha de crédito. Provável diferença entre "linha de crédito" de outro BSP e "migração de WABA" da Meta, mas os artigos não explicam [NV].
3. **Histórico na migração.** https://ajuda.clint.digital/pt-BR/articles/13942104-como-realizar-a-migracao-para-a-linha-de-credito-da-clint diz que "histórico de conversas e templates são preservados"; https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint diz que o histórico da plataforma anterior não aparece na Clint e só templates aprovados elegíveis são copiados.
4. **Criação de templates.** https://ajuda.clint.digital/pt-BR/articles/13704739-como-acessar-seus-modelos-de-mensagem-de-whatsapp-oficial (2026-02-11) e https://ajuda.clint.digital/pt-BR/articles/9462866-como-criar-modelos-de-mensagem-para-o-whatsapp-oficial-com-variaveis-personalizadas (2025-04-03) dizem que templates são criados na Meta; https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta (2026-07-01) permite criar, editar e excluir na Clint.
5. **Exclusão de templates.** https://ajuda.clint.digital/pt-BR/articles/12885024-como-remover-um-modelo-de-mensagem-de-whatsapp-oficial-na-clint (2025-11-27): remove só da Clint, confirmação "Sim", modelo volta ao ressincronizar, botão "Excluir e Suspender". https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta: exclusão irreversível, digitar APAGAR, remove todas as versões de idioma e bloqueia o nome por 30 dias (sugere exclusão na Meta). Comportamento atual provável é o do artigo mais novo [I].
6. **Utilidade gratuita na janela.** https://ajuda.clint.digital/pt-BR/articles/11696903-nova-politica-de-cobranca-do-whatsapp-business-o-que-voce-precisa-saber-a-partir-de-1%C2%BA-de-julho-de-2025 diz "a partir de 1º de julho de 2025"; https://ajuda.clint.digital/pt-BR/articles/15247462-pausa-temporaria-de-modelos-de-marketing-do-whatsapp-oficial-para-numeros-dos-eua diz "desde 1º de abril de 2025".
7. **Qual 2FA desativar.** https://ajuda.clint.digital/pt-BR/articles/13368061-coexistencia-no-whatsapp-oficial-saiba-como-usar-o-whatsapp-business-app-junto-com-a-clint diz desativar o 2FA "da WABA", não o PIN do app, e o checklist diz "2FA do Meta Business Manager"; https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint e https://ajuda.clint.digital/pt-BR/articles/15366957-como-desativar-a-autenticacao-em-duas-etapas-2fa-para-realizar-a-migracao mandam desativar a "Confirmação em duas etapas" (PIN) do número no Gerenciador do WhatsApp; https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial manda desativar "no aplicativo"; https://ajuda.clint.digital/pt-BR/articles/13612949-como-conectar-um-novo-dispositivo-de-whatsapp-oficial-na-clint diz "2FA desativada no WhatsApp". Há também o erro de digitação "WAVA".
8. **"Compartilhar todas as conversas" na Co-Ex.** No mesmo artigo https://ajuda.clint.digital/pt-BR/articles/13368061-coexistencia-no-whatsapp-oficial-saiba-como-usar-o-whatsapp-business-app-junto-com-a-clint: um aviso diz que a opção "ainda não está disponível na Clint" e outra seção diz que sincroniza o histórico.
9. **Nomes de menus.** "Atendimento" versus "Conversas" (https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial, https://ajuda.clint.digital/pt-BR/articles/18514574-a-clint-e-um-crm-com-ia-que-ja-vem-com-whatsapp-e-instagram-pela-api-oficial-da-meta); "Configuração de canais > Dispositivo" versus "Configuração de atendimento > Dispositivos" (https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint) versus "Configurações > Canais" (https://ajuda.clint.digital/pt-BR/articles/14499588-meu-numero-em-modo-coexistencia-nao-conecta-a-api-oficial-o-que-fazer); "Novo dispositivo" versus "Conectar WhatsApp" versus "Adicionar número" versus "Conectar número"; "WhatsApp API Oficial", "WhatsApp Oficial" e "WhatsApp Official" (https://ajuda.clint.digital/pt-BR/articles/14050475-entenda-os-limites-diarios-de-envio-de-mensagens-no-whatsapp-oficial); "Enviar Whatsapp" versus "Enviar WhatsApp". https://ajuda.clint.digital/pt-BR/articles/13675861-como-conectar-dispositivo-de-whatsapp-oficial-na-clint descreve ordem diferente de seleção de ativos (conta e perfil antes do portfólio).
10. **Relatório de SMS com texto de Voz.** https://ajuda.clint.digital/pt-BR/articles/8029599-entenda-os-relatorios-das-campanhas-de-sms diz que "Envio em andamento" é "Sua mensagem de voz" e que créditos de SMS consideram "apenas as ligações que foram atendidas" (erro de cópia). https://ajuda.clint.digital/pt-BR/articles/6326549-relatorio-de-campanha-de-sms (2022) diz corretamente que créditos consideram números enviados após higienização.
11. **Status de campanha SMS.** https://ajuda.clint.digital/pt-BR/articles/6326549-relatorio-de-campanha-de-sms (2022) não tem "Processando"; https://ajuda.clint.digital/pt-BR/articles/8029599-entenda-os-relatorios-das-campanhas-de-sms tem. WhatsApp usa outro vocabulário (Completo, Em progresso, Erro de processamento).
12. **Créditos SMS por caractere especial.** https://ajuda.clint.digital/pt-BR/articles/6170675-como-fazer-uma-campaha-de-sms diz que acima de 160 caracteres consome 2 ou mais créditos; https://ajuda.clint.digital/pt-BR/articles/8029533-como-funcionam-os-disparos-de-sms diz que caracteres especiais consomem 2 créditos; ao mesmo tempo o SMS é enviado sem acento.
13. **Formas de pagamento de créditos.** https://ajuda.clint.digital/pt-BR/articles/8029576-como-adicionar-creditos-para-enviar-sms e https://ajuda.clint.digital/pt-BR/articles/8029182-como-adicionar-creditos-para-enviar-mensagens-de-voz: boleto ou cartão, PIX só pelo chat. https://ajuda.clint.digital/pt-BR/articles/15325706-compre-uma-quantidade-personalizada-de-creditos-em-campanhas (2026-06-01): PIX ou cartão direto, sem boleto citado.
14. **Listas de palavras proibidas** diferentes entre https://ajuda.clint.digital/pt-BR/articles/6561059-faq-campanhas e https://ajuda.clint.digital/pt-BR/articles/8029533-como-funcionam-os-disparos-de-sms.
15. **Tiers de limite.** https://ajuda.clint.digital/pt-BR/articles/11095990-como-evitar-o-banimento-de-chip-no-whatsapp-oficial fala em "Tier 1, 2 ou 3"; https://ajuda.clint.digital/pt-BR/articles/14050475-entenda-os-limites-diarios-de-envio-de-mensagens-no-whatsapp-oficial usa cinco níveis (250 a ilimitado).
16. **Artigos antigos:** https://ajuda.clint.digital/pt-BR/articles/6326549-relatorio-de-campanha-de-sms e https://ajuda.clint.digital/pt-BR/articles/6329344-relatorio-de-campanha-de-mensagem-de-voz (2022), https://ajuda.clint.digital/pt-BR/articles/6561059-faq-campanhas (2023), https://ajuda.clint.digital/pt-BR/articles/9462866-como-criar-modelos-de-mensagem-para-o-whatsapp-oficial-com-variaveis-personalizadas (2025-04), https://ajuda.clint.digital/pt-BR/articles/11095990-como-evitar-o-banimento-de-chip-no-whatsapp-oficial (2025-04). Links internos apontam para slugs antigos (ex.: 6170675-como-fazer-disparo-de-sms-em-massa; 9400428 para conectar API). https://ajuda.clint.digital/pt-BR/articles/17152263-marketing-messages-api-entrega-otimizada-e-cliques-medidos linka para domínio app.useclint.com/help, e https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial para ajuda.clint.digital/help/whatsapp-oficial/..., formatos de URL diferentes do padrão.
17. **Numeração do passo a passo mobile** salta de 7 para 10 em https://ajuda.clint.digital/pt-BR/articles/12293892-como-fazer-um-agendamento-de-mensagem-de-modelos-do-whatsapp-oficial-pela-versao-mobile.
18. https://ajuda.clint.digital/pt-BR/articles/18514574-a-clint-e-um-crm-com-ia-que-ja-vem-com-whatsapp-e-instagram-pela-api-oficial-da-meta afirma que a Clint conecta "sem QR Code de WhatsApp Web"; não há neste grupo artigo sobre WhatsApp não oficial na Clint, então não dá para dizer se esse canal ainda existe [NV].

---

## D. Lacunas (só confirmáveis com conta autenticada)

- Como cancelar uma campanha de WhatsApp, SMS ou Voz (status "Cancelado" existe, ação não é descrita) e se é possível pausar ou editar campanha agendada.
- O que a Clint faz quando a campanha excede o limite diário da Meta (fila para o dia seguinte, falha, aviso prévio).
- Limite máximo de contatos por campanha de WhatsApp e velocidade de envio.
- Se existe exportação CSV no relatório de WhatsApp e se há métricas de resposta ou conversão no relatório.
- Valor das taxas da Clint sobre o preço da Meta e tabela de valores da linha de crédito (só aparece numa tela do fluxo de migração).
- Data limite da migração obrigatória para a linha de crédito.
- Preço de número adicional de WhatsApp nos planos Basic e Pro; preço dos planos.
- Plano que libera preço máximo da MM API.
- Tabela de preço do SMS Flash (está em imagem) e limite de caracteres do SMS Flash.
- Quais campos da Clint podem ser mapeados nas variáveis dos templates (nome, campos personalizados, dados do negócio?).
- Tipos de cabeçalho, quantidade de botões, categorias exibidas e mensagens de reprovação na criação de templates.
- O que acontece com mensagem agendada cujo template foi excluído ou reprovado.
- Comportamento de opt-out: se a Clint reconhece "sair" automaticamente e bloqueia envios futuros.
- Como a Clint exibe qualidade do número e tier (o artigo sugere que sim, "no seu provedor oficial (como a Clint)", mas não mostra onde).
- Como os erros 131042 e 131049 aparecem na interface (no chat, no relatório, notificação).
- Se SMS e Voz respeitam algum horário permitido de envio.
- Detalhes do recurso "ligações de WhatsApp" citado em https://ajuda.clint.digital/pt-BR/articles/18514574-a-clint-e-um-crm-com-ia-que-ja-vem-com-whatsapp-e-instagram-pela-api-oficial-da-meta.
- Diferença prática, dentro da Clint, entre WhatsApp não oficial (QR Code) e Oficial: nenhum artigo deste grupo trata do canal não oficial.

---

## F. Campanhas, Meta e conformidade

### F.1 WhatsApp não oficial versus API Oficial na Clint
- Neste grupo não há artigo sobre o canal não oficial (QR Code / WhatsApp Web) na Clint. O que existe é a comparação do lado oficial. https://ajuda.clint.digital/pt-BR/articles/18514574-a-clint-e-um-crm-com-ia-que-ja-vem-com-whatsapp-e-instagram-pela-api-oficial-da-meta
- API Oficial conecta pelo cadastro da Meta, sem QR Code de WhatsApp Web e sem celular ligado; QR Code só aparece na coexistência. [C] https://ajuda.clint.digital/pt-BR/articles/18514574-a-clint-e-um-crm-com-ia-que-ja-vem-com-whatsapp-e-instagram-pela-api-oficial-da-meta
- Vantagens declaradas da API: estabilidade (conexão com a Meta, não com um aparelho), vários atendentes no mesmo número, menos risco de bloqueio, templates aprovados para iniciar conversa com janela fechada. [C] https://ajuda.clint.digital/pt-BR/articles/18514574-a-clint-e-um-crm-com-ia-que-ja-vem-com-whatsapp-e-instagram-pela-api-oficial-da-meta
- Também: centralizar atendimentos, automações, agentes de IA e relatórios, "evitar bloqueios comuns do WhatsApp Business App", não depender de um celular. [C] https://ajuda.clint.digital/pt-BR/articles/13675861-como-conectar-dispositivo-de-whatsapp-oficial-na-clint
- Diferença para o app Business: API é só para empresas, via CRM/BSP, vinculada a Business Manager e com monitoramento de reputação. [C] https://ajuda.clint.digital/pt-BR/articles/11095990-como-evitar-o-banimento-de-chip-no-whatsapp-oficial
- Mesmo na API Oficial, o número pode ser limitado ou banido. [C] https://ajuda.clint.digital/pt-BR/articles/11095990-como-evitar-o-banimento-de-chip-no-whatsapp-oficial
- Recursos só oficiais: templates, campanhas com template, MM API, relatório de entrega por envio. [C] https://ajuda.clint.digital/pt-BR/articles/18514574-a-clint-e-um-crm-com-ia-que-ja-vem-com-whatsapp-e-instagram-pela-api-oficial-da-meta https://ajuda.clint.digital/pt-BR/articles/17152263-marketing-messages-api-entrega-otimizada-e-cliques-medidos

### F.2 Conexão e validação de número
- Requisitos: Facebook com acesso administrativo ao BM, empresa verificada quando aplicável, número corporativo com DDI/DDD que receba SMS ou ligação, 2FA desativada, número fora do WhatsApp comum/Business (salvo Co-Ex). [C] https://ajuda.clint.digital/pt-BR/articles/13612949-como-conectar-um-novo-dispositivo-de-whatsapp-oficial-na-clint https://ajuda.clint.digital/pt-BR/articles/13675861-como-conectar-dispositivo-de-whatsapp-oficial-na-clint https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial
- Fluxo da Clint em etapas Conta > Telefone > Login (Embedded Signup) > Nome do dispositivo e Setor. [C] https://ajuda.clint.digital/pt-BR/articles/13612949-como-conectar-um-novo-dispositivo-de-whatsapp-oficial-na-clint
- Cadastro na Meta (Adicionar telefone, Nome, Categoria, Descrição). [C] https://ajuda.clint.digital/pt-BR/articles/11426821-como-cadastrar-um-novo-numero-na-api-oficial-do-whatsapp
- Aprovação 1 a 7 dias úteis, até 14. [C] [META, data 2025-12-08] https://ajuda.clint.digital/pt-BR/articles/11426821-como-cadastrar-um-novo-numero-na-api-oficial-do-whatsapp
- Validação por SMS (6 dígitos) ou Ligação; Pendente para Ativo. [C] [META] https://ajuda.clint.digital/pt-BR/articles/13118464-como-validar-o-numero-do-whatsapp-oficial-e-remover-o-status-pendente-na-meta
- Número não aparece no modal: 5 causas. [C] https://ajuda.clint.digital/pt-BR/articles/13047413-o-que-fazer-quando-o-numero-nao-aparece-no-modal-da-meta-para-conexao-com-a-api-oficial
- Remover outro parceiro: aba Parceiros > Gerenciar > Remover acesso. [C] [META, interface da Meta pode mudar] https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial
- Linha de crédito: ver Summary > Payment Method. [C] [META] https://ajuda.clint.digital/pt-BR/articles/14552730-como-identificar-se-meu-numero-de-api-oficial-esta-vinculado-a-uma-linha-de-credito
- Migração entre plataformas criando WABA nova com o mesmo número. [C] [META] https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint
- Migração obrigatória para linha de crédito da Clint. [C] https://ajuda.clint.digital/pt-BR/articles/13942104-como-realizar-a-migracao-para-a-linha-de-credito-da-clint
- Sem verificação da empresa, a Meta limita conversas novas por dia. [C] [META] https://ajuda.clint.digital/pt-BR/articles/17152264-como-conectar-um-numero-de-whatsapp-oficial

### F.3 Coexistência com o WhatsApp Business app
- Definição: mesmo número no app e na Clint simultaneamente. [C] [META] https://ajuda.clint.digital/pt-BR/articles/13368061-coexistencia-no-whatsapp-oficial-saiba-como-usar-o-whatsapp-business-app-junto-com-a-clint
- Pré-requisitos e checklist de 7 itens. [C] https://ajuda.clint.digital/pt-BR/articles/13368061-coexistencia-no-whatsapp-oficial-saiba-como-usar-o-whatsapp-business-app-junto-com-a-clint
- Cinco casos de uso (app, número novo, API para Co-Ex, Co-Ex para API ou desconexão, WhatsApp comum para Co-Ex). [C] https://ajuda.clint.digital/pt-BR/articles/13337704-casos-de-uso-da-coexistencia-no-whatsapp-oficial
- Comportamento: template iniciado pela Clint não aparece no app até resposta. [C] [META, 2026-03-02] https://ajuda.clint.digital/pt-BR/articles/13701697-regras-e-comportamentos-da-coexistencia-de-whatsapp-oficial
- Tabela App x API e funções desabilitadas. [C] [META] https://ajuda.clint.digital/pt-BR/articles/13701697-regras-e-comportamentos-da-coexistencia-de-whatsapp-oficial
- Cobrança: app não cobra; Clint segue tabela. [C] [META] https://ajuda.clint.digital/pt-BR/articles/13368061-coexistencia-no-whatsapp-oficial-saiba-como-usar-o-whatsapp-business-app-junto-com-a-clint https://ajuda.clint.digital/pt-BR/articles/13337704-casos-de-uso-da-coexistencia-no-whatsapp-oficial
- Limites: 250 a 1.000/dia, lista até 256, abrir o app a cada 13 dias, sem verificação de negócio. [C] [META, 2026-03-12] https://ajuda.clint.digital/pt-BR/articles/14050475-entenda-os-limites-diarios-de-envio-de-mensagens-no-whatsapp-oficial
- Problemas e três caminhos. [C] https://ajuda.clint.digital/pt-BR/articles/14499588-meu-numero-em-modo-coexistencia-nao-conecta-a-api-oficial-o-que-fazer
- Uso com Manychat no mesmo número (artigo externo ao grupo). [C] https://ajuda.clint.digital/pt-BR/articles/13368061-coexistencia-no-whatsapp-oficial-saiba-como-usar-o-whatsapp-business-app-junto-com-a-clint

### F.4 Templates: categorias, aprovação, variáveis
- Categorias: Marketing, Utilidade, Autenticação; mensagens livres são "Serviço". [C] [META, 2025-07-02] https://ajuda.clint.digital/pt-BR/articles/11696903-nova-politica-de-cobranca-do-whatsapp-business-o-que-voce-precisa-saber-a-partir-de-1%C2%BA-de-julho-de-2025
- Criação na Clint: Canal, Nome, Idioma, Categoria, Amostra de mídia, Mensagem, Rodapé, Botões, Enviar para análise. [C] https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta
- Variáveis {{1}}, {{2}} com exemplos; status "{} Variáveis pendentes"; "+ Mapear variável" para campos da Clint. [C] https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta
- Sem mapeamento, o template não fica disponível para envio. [C] https://ajuda.clint.digital/pt-BR/articles/9462866-como-criar-modelos-de-mensagem-para-o-whatsapp-oficial-com-variaveis-personalizadas
- Aprovação: todo modelo passa por análise da Meta; spam, abuso ou violação de termos reprovam. [C] [META] https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta https://ajuda.clint.digital/pt-BR/articles/9462866-como-criar-modelos-de-mensagem-para-o-whatsapp-oficial-com-variaveis-personalizadas
- Edição volta para "Em análise"; nome, idioma e canal fixos. [C] [META] https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta
- Exclusão bloqueia nome por cerca de 30 dias. [C] [META] https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta
- Evitar palavras sensíveis em excesso ("promoção", "urgente", "última chance"). [C] https://ajuda.clint.digital/pt-BR/articles/11095990-como-evitar-o-banimento-de-chip-no-whatsapp-oficial
- Lance (preço máximo) só para Marketing e incompatível com botão de Flow. [C] [META, 2026-09-24] https://ajuda.clint.digital/pt-BR/articles/17152263-marketing-messages-api-entrega-otimizada-e-cliques-medidos

### F.5 Janela de 24 horas
- Abre com mensagem do contato, fecha 24h após a última mensagem recebida; template não abre janela; fora da janela só templates. [C] [META] https://ajuda.clint.digital/pt-BR/articles/9518759-como-funcionam-as-janelas-de-conversacao-no-whatsapp-oficial
- Indicador no chat (fechada, mais de 5h, menos de 5h) e filtro dentro/fora da janela. [C] https://ajuda.clint.digital/pt-BR/articles/9518759-como-funcionam-as-janelas-de-conversacao-no-whatsapp-oficial
- Dentro da janela: Serviço e Utilidade grátis. [C] [META] https://ajuda.clint.digital/pt-BR/articles/11696903-nova-politica-de-cobranca-do-whatsapp-business-o-que-voce-precisa-saber-a-partir-de-1%C2%BA-de-julho-de-2025
- Janela estendida de 72h para entrada por anúncio CTWA ou botão do Facebook com resposta em 24h. [C] [META, 2025-07-02] https://ajuda.clint.digital/pt-BR/articles/11696903-nova-politica-de-cobranca-do-whatsapp-business-o-que-voce-precisa-saber-a-partir-de-1%C2%BA-de-julho-de-2025
- Agendamento com template de fallback se a janela estiver fechada. [C] https://ajuda.clint.digital/pt-BR/articles/11950700-como-fazer-agendamento-de-mensagem-com-modelos-do-whatsapp-oficial https://ajuda.clint.digital/pt-BR/articles/12293892-como-fazer-um-agendamento-de-mensagem-de-modelos-do-whatsapp-oficial-pela-versao-mobile

### F.6 Política de cobrança da Meta e repasse da Clint
- Cobrança por mensagem desde 1º de julho de 2025 (antes por sessão de 24h). [C] [META, 2025-07-02] https://ajuda.clint.digital/pt-BR/articles/11696903-nova-politica-de-cobranca-do-whatsapp-business-o-que-voce-precisa-saber-a-partir-de-1%C2%BA-de-julho-de-2025
- Regras por categoria e descontos por volume em Utilidade e Autenticação. [C] [META] https://ajuda.clint.digital/pt-BR/articles/11696903-nova-politica-de-cobranca-do-whatsapp-business-o-que-voce-precisa-saber-a-partir-de-1%C2%BA-de-julho-de-2025
- Política oficial e preços: links para business.whatsapp.com/products/platform-pricing e developers.facebook.com/docs/whatsapp/pricing. https://ajuda.clint.digital/pt-BR/articles/11696903-nova-politica-de-cobranca-do-whatsapp-business-o-que-voce-precisa-saber-a-partir-de-1%C2%BA-de-julho-de-2025
- Forma de pagamento na Meta obrigatória (modelo antigo): Faturamento e pagamentos > Formas de pagamento > Adicionar. [C] https://ajuda.clint.digital/pt-BR/articles/13122286-como-configurar-a-forma-de-pagamento-do-whatsapp-oficial-dentro-da-meta
- Modelo atual: cobrança por mensagem entregue, em reais, na Carteira Clint, via linha de crédito da Clint. [C] https://ajuda.clint.digital/pt-BR/articles/18514574-a-clint-e-um-crm-com-ia-que-ja-vem-com-whatsapp-e-instagram-pela-api-oficial-da-meta https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint https://ajuda.clint.digital/pt-BR/articles/13942104-como-realizar-a-migracao-para-a-linha-de-credito-da-clint
- Preço exibido na MM API inclui taxas da Clint; paga-se só o entregue, nunca acima do lance; "Lance externo" é cobrado pelo preço de tabela. [C] https://ajuda.clint.digital/pt-BR/articles/17152263-marketing-messages-api-entrega-otimizada-e-cliques-medidos
- Co-Ex: mensagens pelo app não cobradas. [C] https://ajuda.clint.digital/pt-BR/articles/13368061-coexistencia-no-whatsapp-oficial-saiba-como-usar-o-whatsapp-business-app-junto-com-a-clint
- Erro 131042 não é causado por falta de saldo na Carteira Clint. [C] https://ajuda.clint.digital/pt-BR/articles/13055152-erro-131042-problema-de-cobranca-ou-pagamento-bloqueando-o-envio-ao-enviar-mensagem-o-que-significa-e-como-resolver
- Valor da taxa da Clint e tabela atual não estão no texto. [NV]

### F.7 Campanhas de WhatsApp: segmentação, disparo, agendamento, cancelamento, relatórios
- Segmentação: contatos existentes com filtros por campos, tags, origens; ou CSV com DDI+DDD+número. [C] https://ajuda.clint.digital/pt-BR/articles/11155266-como-fazer-uma-campanha-de-whatsapp-oficial https://ajuda.clint.digital/pt-BR/articles/15961131-como-criar-um-fluxo-de-automacao-em-campanhas-de-whatsapp
- Disparo: Nome, Conta da Meta, Dispositivo, tipo (Mensagem única ou Fluxo de automação), template aprovado. [C] https://ajuda.clint.digital/pt-BR/articles/11155266-como-fazer-uma-campanha-de-whatsapp-oficial
- Agendamento: data e horário no passo do template (mensagem única) ou antes do fluxo. [C] https://ajuda.clint.digital/pt-BR/articles/11155266-como-fazer-uma-campanha-de-whatsapp-oficial https://ajuda.clint.digital/pt-BR/articles/15961131-como-criar-um-fluxo-de-automacao-em-campanhas-de-whatsapp
- Pós-disparo: tag, criar/atualizar negócio em origem, status de conversa, atendente, distribuição por dono do negócio. [C] https://ajuda.clint.digital/pt-BR/articles/11155266-como-fazer-uma-campanha-de-whatsapp-oficial
- Cancelamento: existe status "Cancelado" ("Sua campanha foi cancelada e o envio não foi realizado"), mas a ação de cancelar não é descrita. [C status] [NV ação] https://ajuda.clint.digital/pt-BR/articles/11158267-entenda-os-relatorios-das-campanhas-de-whatsapp-oficial
- Status: Agendado, Cancelado, Completo, Em progresso (enviado ao servidor responsável e em processamento), Erro de processamento (não enviada). [C] https://ajuda.clint.digital/pt-BR/articles/11158267-entenda-os-relatorios-das-campanhas-de-whatsapp-oficial
- Métricas e definições [C] https://ajuda.clint.digital/pt-BR/articles/11158267-entenda-os-relatorios-das-campanhas-de-whatsapp-oficial:
  - **Adicionados para envio**: total de números adicionados ou importados, sem higienização.
  - **Enviados**: números considerados válidos e enviados para a "operadora".
  - **Entregues**: entregues no destinatário e confirmados pelo WhatsApp.
  - **Lidas**: mensagens lidas.
  - **Erro**: números inválidos ou inexistentes identificados na resposta da operadora.
  - Barra colorida com lidas, entregues, erro e "invalidadas" (definição de "invalidadas" não dada).
- Aba "Detalhes" com status por número; filtros por data de agendamento, nome, status, data de criação, conta, dispositivo. [C] https://ajuda.clint.digital/pt-BR/articles/11158267-entenda-os-relatorios-das-campanhas-de-whatsapp-oficial
- Cliques em botões de link: só com MM API ativa. [C] https://ajuda.clint.digital/pt-BR/articles/17152263-marketing-messages-api-entrega-otimizada-e-cliques-medidos
- Volume depende dos limites do dispositivo. [C] https://ajuda.clint.digital/pt-BR/articles/11155266-como-fazer-uma-campanha-de-whatsapp-oficial https://ajuda.clint.digital/pt-BR/articles/14050475-entenda-os-limites-diarios-de-envio-de-mensagens-no-whatsapp-oficial

### F.8 Follow-up e reativação
- Agendamento de mensagem no chat (web e mobile) para follow-up com fallback de template. [C] https://ajuda.clint.digital/pt-BR/articles/11950700-como-fazer-agendamento-de-mensagem-com-modelos-do-whatsapp-oficial https://ajuda.clint.digital/pt-BR/articles/12293892-como-fazer-um-agendamento-de-mensagem-de-modelos-do-whatsapp-oficial-pela-versao-mobile
- Campanha com fluxo de automação, inclusive "Iniciar outra automação". [C] https://ajuda.clint.digital/pt-BR/articles/15961131-como-criar-um-fluxo-de-automacao-em-campanhas-de-whatsapp
- Templates servem para follow-ups e disparos ativos fora da janela. [C] https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta
- Reativação de base fria é o principal risco de 131049 e de banimento: começar com volumes menores, priorizar contatos engajados, CTA que pede resposta, não insistir com a mesma copy. [C] [META] https://ajuda.clint.digital/pt-BR/articles/13055717-erro-131049-para-manter-o-engajamento-saudavel-do-ecossistema-o-que-significa-e-como-resolver https://ajuda.clint.digital/pt-BR/articles/11095990-como-evitar-o-banimento-de-chip-no-whatsapp-oficial
- Lista de público preferencial: quem já interagiu, pediu informações, está em negociação, já comprou, está em onboarding ou suporte. [C] https://ajuda.clint.digital/pt-BR/articles/13055717-erro-131049-para-manter-o-engajamento-saudavel-do-ecossistema-o-que-significa-e-como-resolver
- Link rastreável no SMS para identificar quem clicou e criar follow-ups. [C] https://ajuda.clint.digital/pt-BR/articles/12857099-como-incluir-link-traqueavel-em-campanhas-de-sms

### F.9 Prevenção de banimento e qualidade do número
- Indicadores avaliados pela Meta: bloqueios, denúncias, qualidade, frequência e volume. [C] [META] https://ajuda.clint.digital/pt-BR/articles/11095990-como-evitar-o-banimento-de-chip-no-whatsapp-oficial
- Qualidade verde/amarelo/vermelho e Tier 1 a 3. [C] [META, 2025-04-16] https://ajuda.clint.digital/pt-BR/articles/11095990-como-evitar-o-banimento-de-chip-no-whatsapp-oficial
- Qualidade alta sobe limite, média mantém, baixa reduz. [C] [META] https://ajuda.clint.digital/pt-BR/articles/14050475-entenda-os-limites-diarios-de-envio-de-mensagens-no-whatsapp-oficial
- Boas práticas: opt-in, templates aprovados, segmentação, personalização, opção de saída, monitorar semanalmente. [C] https://ajuda.clint.digital/pt-BR/articles/11095990-como-evitar-o-banimento-de-chip-no-whatsapp-oficial
- Ao migrar, não excluir o número do sistema antigo (perda de qualidade). [C] https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint

### F.10 Códigos de erro citados
- **131042** "Problema de cobrança ou pagamento bloqueando o envio". Significado: Meta bloqueia envios por falta de forma de cobrança válida ou pendência (método ausente, expirado, recusado; pendência na WABA; saldo negativo/limite; linha de crédito não aprovada/suspensa; sem cobrança para a API; conta suspensa; número de outro provedor sem saldo liberado). Solução: configurar ou atualizar forma de pagamento no Business Manager; liberação automática em minutos a horas. [C] [META, 2025-12-19] https://ajuda.clint.digital/pt-BR/articles/13055152-erro-131042-problema-de-cobranca-ou-pagamento-bloqueando-o-envio-ao-enviar-mensagem-o-que-significa-e-como-resolver https://ajuda.clint.digital/pt-BR/articles/13122286-como-configurar-a-forma-de-pagamento-do-whatsapp-oficial-dentro-da-meta
- **131049** "Para manter o engajamento saudável do ecossistema" / "Esta mensagem não foi entregue a fim de manter um ecossistema saudável". Significado: restrição por baixo engajamento, envio intrusivo ou base fria; também bloqueio de template de Marketing para números dos EUA. Solução: parar disparos massivos, priorizar conversas reais, pausar templates fracos, segmentar, CTA de resposta; para EUA usar Utilidade ou janela de 24h. Recuperação em 2 a 14 dias. [C] [META] https://ajuda.clint.digital/pt-BR/articles/13055717-erro-131049-para-manter-o-engajamento-saudavel-do-ecossistema-o-que-significa-e-como-resolver https://ajuda.clint.digital/pt-BR/articles/15247462-pausa-temporaria-de-modelos-de-marketing-do-whatsapp-oficial-para-numeros-dos-eua
- **"Billing incomplete / incomplete setup"**: configuração de cobrança incompleta; mesma solução do 131042. [C] https://ajuda.clint.digital/pt-BR/articles/13122286-como-configurar-a-forma-de-pagamento-do-whatsapp-oficial-dentro-da-meta
- Erros da MM API (sem código numérico): dispositivo sem MM API; botão de Flow com lance; modelo fora da categoria Marketing; rota não confirmada. Solução descrita em cada caso. [C] https://ajuda.clint.digital/pt-BR/articles/17152263-marketing-messages-api-entrega-otimizada-e-cliques-medidos
- Estados de conexão tratados como erro: "Dispositivo criado, mas não conectado" (PIN ativo), "Migração necessária" (WABA existente escolhida), "Aguardando migração" travado (2FA). [C] https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint https://ajuda.clint.digital/pt-BR/articles/13942104-como-realizar-a-migracao-para-a-linha-de-credito-da-clint https://ajuda.clint.digital/pt-BR/articles/15366957-como-desativar-a-autenticacao-em-duas-etapas-2fa-para-realizar-a-migracao

### F.11 Mensagens de voz
- Custo: 1 crédito por bloco de 30s ouvido; só ligações atendidas; reserva pelo pior caso e devolução da diferença. [C] https://ajuda.clint.digital/pt-BR/articles/8029136-como-funcionam-os-disparos-de-mensagens-de-voz https://ajuda.clint.digital/pt-BR/articles/8029331-entenda-os-relatorios-de-mensagens-de-voz
- Preço por crédito de R$ 0,35 (100) a R$ 0,12 (100.000). [C] https://ajuda.clint.digital/pt-BR/articles/8029182-como-adicionar-creditos-para-enviar-mensagens-de-voz
- Áudio sem limite de duração, recomendado até 30s; formatos mp3, mp4, m4a, ogg, wav, acc, mpeg. [C] https://ajuda.clint.digital/pt-BR/articles/8029136-como-funcionam-os-disparos-de-mensagens-de-voz https://ajuda.clint.digital/pt-BR/articles/6170676-como-fazer-disparo-de-mensagem-de-voz-em-massa
- Envio imediato em até 15 min; agendado pode levar até 1h. [C] https://ajuda.clint.digital/pt-BR/articles/8029136-como-funcionam-os-disparos-de-mensagens-de-voz
- Número exibido: DDD do lead + número aleatório das linhas da Clint. [C] https://ajuda.clint.digital/pt-BR/articles/8029136-como-funcionam-os-disparos-de-mensagens-de-voz
- Métricas [C] https://ajuda.clint.digital/pt-BR/articles/8029331-entenda-os-relatorios-de-mensagens-de-voz https://ajuda.clint.digital/pt-BR/articles/6329344-relatorio-de-campanha-de-mensagem-de-voz: Adicionados para envio (sem higienização); Duplicados (desconsiderados); Erros de formatação (desconsiderados, sem cobrança); Enviados (válidos enviados à operadora); Atenderam; Ouviram a metade (até a metade, conforme tamanho do áudio); Ouviram mais da metade; Ouviram tudo; Não atendidos; Invalidados pela operadora; Créditos (só atendidas).
- Status de campanha: Agendado, Processando, Envio em andamento, Envio finalizado, Concluído, Cancelado, Erro no envio. Status por número: Atendido, Não atendido, Envio agendado, Envio pendente, Aguardando status, Erro no envio, Telefone inválido, Telefone inexistente. [C] https://ajuda.clint.digital/pt-BR/articles/8029331-entenda-os-relatorios-de-mensagens-de-voz
- Exportação "Baixar .CSV" e registro no histórico do contato. [C] https://ajuda.clint.digital/pt-BR/articles/8029331-entenda-os-relatorios-de-mensagens-de-voz

### F.12 SMS
- Até 1060 caracteres; 1 crédito a cada 160; caracteres especiais consomem 2 créditos; sem acento. [C] https://ajuda.clint.digital/pt-BR/articles/8029533-como-funcionam-os-disparos-de-sms https://ajuda.clint.digital/pt-BR/articles/6170675-como-fazer-uma-campaha-de-sms https://ajuda.clint.digital/pt-BR/articles/6561059-faq-campanhas
- Preço por crédito de R$ 0,20 (100) a R$ 0,07 (100.000). [C] https://ajuda.clint.digital/pt-BR/articles/8029576-como-adicionar-creditos-para-enviar-sms
- Moderação de links e palavras proibidas. [C] https://ajuda.clint.digital/pt-BR/articles/8029533-como-funcionam-os-disparos-de-sms https://ajuda.clint.digital/pt-BR/articles/6561059-faq-campanhas
- Métricas [C] https://ajuda.clint.digital/pt-BR/articles/8029599-entenda-os-relatorios-das-campanhas-de-sms https://ajuda.clint.digital/pt-BR/articles/6326549-relatorio-de-campanha-de-sms: Adicionados para envio; Duplicados; Erros de formatação; Enviados; Entregues (entregues no dispositivo e confirmados pela operadora); Não entregues (celular desligado, inativo, sem cobertura, falha de operadora ou rede); Invalidados pela operadora; Créditos utilizados (números enviados após higienização, segundo https://ajuda.clint.digital/pt-BR/articles/6326549-relatorio-de-campanha-de-sms); Cliques no link (https://ajuda.clint.digital/pt-BR/articles/12857099-como-incluir-link-traqueavel-em-campanhas-de-sms).
- Status por número: Aguardando status, Enviado para operadora, Entregue, Não entregue, Telefone inválido, Erro no envio, Clicou no link. [C] https://ajuda.clint.digital/pt-BR/articles/8029599-entenda-os-relatorios-das-campanhas-de-sms https://ajuda.clint.digital/pt-BR/articles/12857099-como-incluir-link-traqueavel-em-campanhas-de-sms
- Link rastreável: opção "Habilitar contabilização de cliques no link", link curto automático no envio. [C] https://ajuda.clint.digital/pt-BR/articles/12857099-como-incluir-link-traqueavel-em-campanhas-de-sms
- Relatório em até 24h; CSV; histórico do contato. [C] https://ajuda.clint.digital/pt-BR/articles/8029599-entenda-os-relatorios-das-campanhas-de-sms

### F.13 SMS Flash
- Mensagem em tela cheia que não vai para a caixa de entrada. [C] https://ajuda.clint.digital/pt-BR/articles/8029618-como-fazer-disparo-de-sms-flash
- Sem links clicáveis; sem acentos (bloqueado na plataforma); Vivo recebe como SMS padrão; nem todas as operadoras entregam como Flash. [C] https://ajuda.clint.digital/pt-BR/articles/8029618-como-fazer-disparo-de-sms-flash
- Usa Créditos de SMS; tabela de preço só em imagem. [C] [NV preço] https://ajuda.clint.digital/pt-BR/articles/8029618-como-fazer-disparo-de-sms-flash
- Compra personalizada de créditos vale para SMS, SMS Flash e Voz; mínimo R$ 5,00. [C] https://ajuda.clint.digital/pt-BR/articles/15325706-compre-uma-quantidade-personalizada-de-creditos-em-campanhas
- Papel na estratégia: exige atenção, sem conversão por link. [C] https://ajuda.clint.digital/pt-BR/articles/8135750-saiba-mais-sobre-as-campanhas-de-mensagem-de-voz-sms-e-sms-flash

### F.14 Itens dependentes da Meta que podem ter mudado (resumo para revisão)
| Regra | Data do artigo | URL |
|---|---|---|
| Cobrança por mensagem, categorias, 72h, descontos | 2025-07-02 | https://ajuda.clint.digital/pt-BR/articles/11696903-nova-politica-de-cobranca-do-whatsapp-business-o-que-voce-precisa-saber-a-partir-de-1%C2%BA-de-julho-de-2025 |
| Utilidade grátis na janela (abril ou julho de 2025) | 2026-09-02 | https://ajuda.clint.digital/pt-BR/articles/15247462-pausa-temporaria-de-modelos-de-marketing-do-whatsapp-oficial-para-numeros-dos-eua |
| Pausa de Marketing para EUA | 2026-09-02 | https://ajuda.clint.digital/pt-BR/articles/15247462-pausa-temporaria-de-modelos-de-marketing-do-whatsapp-oficial-para-numeros-dos-eua |
| Limites diários 250 a ilimitado, avaliação a cada 6h, regra de metade em 7 dias | 2026-03-12 | https://ajuda.clint.digital/pt-BR/articles/14050475-entenda-os-limites-diarios-de-envio-de-mensagens-no-whatsapp-oficial |
| Limite compartilhado por conta Meta | 2026-03-12 | https://ajuda.clint.digital/pt-BR/articles/14050475-entenda-os-limites-diarios-de-envio-de-mensagens-no-whatsapp-oficial |
| 2 marketing por contato por dia | 2026-03-12 | https://ajuda.clint.digital/pt-BR/articles/14050475-entenda-os-limites-diarios-de-envio-de-mensagens-no-whatsapp-oficial |
| Limites e regras da Coexistência (256, 13 dias) | 2026-03-12 | https://ajuda.clint.digital/pt-BR/articles/14050475-entenda-os-limites-diarios-de-envio-de-mensagens-no-whatsapp-oficial |
| Funções desabilitadas na Coexistência | 2026-03-02 | https://ajuda.clint.digital/pt-BR/articles/13701697-regras-e-comportamentos-da-coexistencia-de-whatsapp-oficial |
| Tier 1 a 3 e cores de qualidade | 2025-04-16 | https://ajuda.clint.digital/pt-BR/articles/11095990-como-evitar-o-banimento-de-chip-no-whatsapp-oficial |
| Prazos de aprovação de número | 2025-12-08 | https://ajuda.clint.digital/pt-BR/articles/11426821-como-cadastrar-um-novo-numero-na-api-oficial-do-whatsapp |
| Bloqueio de nome de template por 30 dias | 2026-07-01 | https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta |
| MM API, lance, Flow incompatível | 2026-09-24 | https://ajuda.clint.digital/pt-BR/articles/17152263-marketing-messages-api-entrega-otimizada-e-cliques-medidos |
| Erros 131042 e 131049 | 2025-12-19 / 2025-12-09 | https://ajuda.clint.digital/pt-BR/articles/13055152-erro-131042-problema-de-cobranca-ou-pagamento-bloqueando-o-envio-ao-enviar-mensagem-o-que-significa-e-como-resolver https://ajuda.clint.digital/pt-BR/articles/13055717-erro-131049-para-manter-o-engajamento-saudavel-do-ecossistema-o-que-significa-e-como-resolver |
| Foto de perfil 192 px | 2025-12-10 | https://ajuda.clint.digital/pt-BR/articles/13119800-como-colocar-foto-de-perfil-no-numero-do-whatsapp-api-oficial-da-meta |

---

## E. Linhas CSV

```csv
id,modulo,funcionalidade,objetivo,status_evidencia,plano_ou_restricao,fonte_url,atualizado_em,aplicacao_studio_gestao,complexidade,confianca
WOC-001,Atendimento > Dispositivos,Conexão padrão de número WhatsApp Oficial (Cadastro Incorporado),"Ligar número da API Oficial à Clint para atender, automatizar e disparar",Confirmada por documentação oficial,"Permissão Adicionar um novo dispositivo; Pro 3 números, Max ilimitado; 2FA desativada",https://ajuda.clint.digital/pt-BR/articles/13612949-como-conectar-um-novo-dispositivo-de-whatsapp-oficial-na-clint,2026-02-09,"Número do estúdio com setores Noivas, Social/Madrinhas e Cursos",alta,alta
WOC-002,Meta Business,Cadastro de número novo na Meta e prazo de aprovação,Registrar número e perfil comercial,Confirmada por documentação oficial,"1 a 7 dias úteis, até 14 [META]",https://ajuda.clint.digital/pt-BR/articles/11426821-como-cadastrar-um-novo-numero-na-api-oficial-do-whatsapp,2025-12-08,Checklist de onboarding do número do estúdio,baixa,alta
WOC-003,Meta Business,Validação de número e status Pendente,Provar posse do número e ativar API,Confirmada por documentação oficial,"Código de 6 dígitos por SMS ou ligação; retry 5 a 30 min",https://ajuda.clint.digital/pt-BR/articles/13118464-como-validar-o-numero-do-whatsapp-oficial-e-remover-o-status-pendente-na-meta,2025-12-10,Tela de status do canal com orientação,baixa,alta
WOC-004,Atendimento > Dispositivos,Diagnóstico de número ausente no modal / parceiro preso,Liberar número para conexão,Confirmada por documentação oficial,"Liberação de horas a 2 dias úteis; outro BSP 1 a 5 dias",https://ajuda.clint.digital/pt-BR/articles/13047413-o-que-fazer-quando-o-numero-nao-aparece-no-modal-da-meta-para-conexao-com-a-api-oficial,2025-12-19,Assistente de diagnóstico de conexão,baixa,alta
WOC-005,Meta Business,Verificar linha de crédito vinculada ao número,Saber se a WABA tem forma de pagamento,Confirmada por documentação oficial,Número com linha de crédito não reaproveitável (contraditório),https://ajuda.clint.digital/pt-BR/articles/14552730-como-identificar-se-meu-numero-de-api-oficial-esta-vinculado-a-uma-linha-de-credito,2026-04-13,Documentação interna de suporte,baixa,média
WOC-006,Atendimento > Dispositivos,Migração de número de outra plataforma para a Clint,Trazer mesmo número e faturar pela Clint,Confirmada por documentação oficial,"PIN desativado; não excluir do sistema antigo; histórico anterior não migra",https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint,2026-10-13,Referência para troca futura de provedor,alta,alta
WOC-007,Atendimento > Dispositivos,Migração obrigatória para linha de crédito da Clint,Unificar faturamento das mensagens na Clint,Confirmada por documentação oficial,"Obrigatória até data limite; 2FA trava em Aguardando migração; Reautenticar após 15 min",https://ajuda.clint.digital/pt-BR/articles/13942104-como-realizar-a-migracao-para-a-linha-de-credito-da-clint,2026-03-31,Pouco aplicável; modelo de comunicação de mudança de cobrança,alta,média
WOC-008,Atendimento > Dispositivos,Coexistência (app WhatsApp Business + Clint),Usar o mesmo número no app e na Clint,Confirmada por documentação oficial,"WABA sem meio de pagamento; 2FA removido; sincronização ~1h; sem grupos",https://ajuda.clint.digital/pt-BR/articles/13368061-coexistencia-no-whatsapp-oficial-saiba-como-usar-o-whatsapp-business-app-junto-com-a-clint,2026-07-21,Dona do estúdio mantém o app e ganha histórico e automações,alta,alta
WOC-009,Atendimento,Regras e comportamentos da Coexistência,Explicar diferenças app x API,Confirmada por documentação oficial,"Template não cria conversa no app; sem edição, listas, temporárias, localização ao vivo [META]",https://ajuda.clint.digital/pt-BR/articles/13701697-regras-e-comportamentos-da-coexistencia-de-whatsapp-oficial,2026-03-02,Explicar à equipe por que lembretes não aparecem no celular,média,alta
WOC-010,Atendimento > Canais,Solução de problemas da conexão em Coexistência,Destravar Co-Ex com três caminhos,Confirmada por documentação oficial,Portfólio de destino sem forma de pagamento,https://ajuda.clint.digital/pt-BR/articles/14499588-meu-numero-em-modo-coexistencia-nao-conecta-a-api-oficial-o-que-fazer,2026-04-09,Conteúdo de ajuda,baixa,alta
WOC-011,Meta Business,Foto e perfil do número oficial,Identidade visual do número,Confirmada por documentação oficial,"JPG ou PNG, mínimo 192x192 px; não configurável na Clint",https://ajuda.clint.digital/pt-BR/articles/13119800-como-colocar-foto-de-perfil-no-numero-do-whatsapp-api-oficial-da-meta,2025-12-10,Checklist de marca,baixa,alta
WOC-012,Meta Business,Forma de pagamento na Meta e erro 131042,Habilitar cobrança para liberar envios,Confirmada por documentação oficial,Sem pagamento válido nenhuma mensagem sai [META],https://ajuda.clint.digital/pt-BR/articles/13055152-erro-131042-problema-de-cobranca-ou-pagamento-bloqueando-o-envio-ao-enviar-mensagem-o-que-significa-e-como-resolver,2025-12-19,Mapear 131042 para alerta ao financeiro,baixa,média
WOC-013,WhatsApp Oficial,Cobrança por mensagem da Meta e repasse em reais pela Clint,Explicar custos por categoria e janela,Confirmada por documentação oficial,"Desde 01/07/2025; Marketing sempre cobrado; Utilidade grátis na janela; 72h por anúncio [META]",https://ajuda.clint.digital/pt-BR/articles/11696903-nova-politica-de-cobranca-do-whatsapp-business-o-que-voce-precisa-saber-a-partir-de-1%C2%BA-de-julho-de-2025,2025-07-02,Preferir Utilidade na janela para lembretes; custo por envio no financeiro,média,média
WOC-014,Atendimento,Janela de atendimento de 24h e indicador,Mostrar quando mensagem livre é permitida,Confirmada por documentação oficial,"Fecha 24h após última mensagem do contato; corte visual em 5h",https://ajuda.clint.digital/pt-BR/articles/9518759-como-funcionam-as-janelas-de-conversacao-no-whatsapp-oficial,2026-02-06,Badge de janela e filtro no inbox,baixa,alta
WOC-015,Atendimento > WhatsApp Oficial,"Gestão de modelos na Clint (criar, editar, excluir, mapear variáveis)",Gerir templates sem abrir a Meta,Confirmada por documentação oficial,"Aprovação da Meta; nome/idioma/canal fixos; nome bloqueado 30 dias após exclusão",https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta,2026-07-01,"Biblioteca de templates: prova de maquiagem, pacote madrinhas, aula de curso",alta,alta
WOC-016,Atendimento / Meta,Templates criados na Meta e sincronizados (fluxo antigo),Usar templates da Meta na Clint,Confirmada por documentação oficial,Sem variáveis mapeadas o template não envia,https://ajuda.clint.digital/pt-BR/articles/9462866-como-criar-modelos-de-mensagem-para-o-whatsapp-oficial-com-variaveis-personalizadas,2025-04-03,Botão de sincronizar templates,média,média
WOC-017,Atendimento > WhatsApp Oficial,Remover modelo e suspender automações dependentes,Limpar modelos sem quebrar fluxos,Confirmada por documentação oficial,Excluir e Suspender suspende fluxos na hora,https://ajuda.clint.digital/pt-BR/articles/12885024-como-remover-um-modelo-de-mensagem-de-whatsapp-oficial-na-clint,2025-11-27,Pausar automação de lembrete se template for removido,média,média
WOC-018,Atendimento,Agendamento de mensagem com template de fallback (web),Programar follow-up respeitando a janela,Confirmada por documentação oficial,Template obrigatório para caso de janela fechada,https://ajuda.clint.digital/pt-BR/articles/11950700-como-fazer-agendamento-de-mensagem-com-modelos-do-whatsapp-oficial,2025-09-19,Agendar lembrete de prova com fallback de Utilidade,média,alta
WOC-019,Atendimento (mobile web),Agendamento pela versão mobile,Agendar longe do computador,Confirmada por documentação oficial,Via browser em app.clint.digital,https://ajuda.clint.digital/pt-BR/articles/12293892-como-fazer-um-agendamento-de-mensagem-de-modelos-do-whatsapp-oficial-pela-versao-mobile,2025-10-02,Maquiadora agenda retorno durante evento,baixa,alta
WOC-020,Campanhas > WhatsApp,Campanha de WhatsApp Oficial (mensagem única),Disparar template aprovado em massa agora ou agendado,Confirmada por documentação oficial,"Template aprovado; CSV DDI+DDD+número; limites diários da Meta",https://ajuda.clint.digital/pt-BR/articles/11155266-como-fazer-uma-campanha-de-whatsapp-oficial,2026-07-17,Campanha de agenda de noivas criando negócio no funil,alta,alta
WOC-021,Campanhas > WhatsApp,Campanha de WhatsApp com fluxo de automação,Cada destinatário entra num fluxo de ações,Confirmada por documentação oficial,Dispositivo oficial conectado,https://ajuda.clint.digital/pt-BR/articles/15961131-como-criar-um-fluxo-de-automacao-em-campanhas-de-whatsapp,2026-07-17,Reativação de noivas com qualificação por IA,alta,alta
WOC-022,Campanhas > WhatsApp,Relatórios de campanha de WhatsApp,"Medir adicionados, enviados, entregues, lidas, erro",Confirmada por documentação oficial,Exportação não documentada,https://ajuda.clint.digital/pt-BR/articles/11158267-entenda-os-relatorios-das-campanhas-de-whatsapp-oficial,2025-09-17,Funil de campanha até orçamento,média,alta
WOC-023,WhatsApp Oficial,Limites diários de envio e qualidade,Explicar quantas conversas novas por dia,Confirmada por documentação oficial,"250/1.000/10.000/100.000/ilimitado; Co-Ex 250/1.000; 2 marketing por contato/dia [META]",https://ajuda.clint.digital/pt-BR/articles/14050475-entenda-os-limites-diarios-de-envio-de-mensagens-no-whatsapp-oficial,2026-03-12,Mostrar limite e dividir campanhas em lotes,média,média
WOC-024,WhatsApp Oficial,Prevenção de banimento e reputação,Manter número saudável,Confirmada por documentação oficial,Banimento temporário ou permanente [META],https://ajuda.clint.digital/pt-BR/articles/11095990-como-evitar-o-banimento-de-chip-no-whatsapp-oficial,2025-04-16,Campo de opt-in e palavra de saída,baixa,alta
WOC-025,WhatsApp Oficial,Erro 131049 e recuperação de qualidade,Tratar restrição por baixo engajamento,Confirmada por documentação oficial,Recuperação em 2 a 14 dias [META],https://ajuda.clint.digital/pt-BR/articles/13055717-erro-131049-para-manter-o-engajamento-saudavel-do-ecossistema-o-que-significa-e-como-resolver,2025-12-09,Marcar contato e sugerir outro canal,baixa,alta
WOC-026,WhatsApp Oficial,Pausa de Marketing para números dos EUA,Informar restrição da Meta,Confirmada por documentação oficial,Desde 01/04/2025 sem prazo de retomada [META],https://ajuda.clint.digital/pt-BR/articles/15247462-pausa-temporaria-de-modelos-de-marketing-do-whatsapp-oficial-para-numeros-dos-eua,2026-09-02,Noivas no exterior: usar Utilidade ou janela,baixa,média
WOC-027,WhatsApp Oficial > Dispositivos,Marketing Messages API e preço máximo por mil entregas,Entrega otimizada e cliques medidos em Marketing,Confirmada por documentação oficial,"Só administradores; termos aceitos no BM; plano pode exigir habilitação; sem fallback",https://ajuda.clint.digital/pt-BR/articles/17152263-marketing-messages-api-entrega-otimizada-e-cliques-medidos,2026-09-24,Medir cliques em campanhas de cursos,alta,alta
WOC-028,Conversas,Clint BSP com WhatsApp Oficial e Instagram na mesma caixa,Visão geral de canais e planos,Confirmada por documentação oficial,"Instagram ilimitado; WhatsApp 3 no Pro, ilimitado no Max; 1 agente de IA por plano",https://ajuda.clint.digital/pt-BR/articles/18514574-a-clint-e-um-crm-com-ia-que-ja-vem-com-whatsapp-e-instagram-pela-api-oficial-da-meta,2026-11-19,Inbox único WhatsApp + Instagram para noivas,alta,alta
WOC-029,Campanhas > SMS,Campanha de SMS,SMS em massa com link,Confirmada por documentação oficial,"1060 caracteres; 1 crédito/160; sem acento; palavras proibidas; moderação de links",https://ajuda.clint.digital/pt-BR/articles/6170675-como-fazer-uma-campaha-de-sms,2026-09-16,Lembrete de véspera com link de endereço,média,alta
WOC-030,Campanhas > SMS,Link rastreável em SMS,Encurtar e contar cliques,Confirmada por documentação oficial,Opção Habilitar contabilização de cliques no link,https://ajuda.clint.digital/pt-BR/articles/12857099-como-incluir-link-traqueavel-em-campanhas-de-sms,2025-11-18,Link de briefing da noiva ou inscrição em curso,média,alta
WOC-031,Campanhas > SMS,Relatórios de SMS,Acompanhar entrega e créditos,Confirmada por documentação oficial,Relatório em até 24h; CSV,https://ajuda.clint.digital/pt-BR/articles/8029599-entenda-os-relatorios-das-campanhas-de-sms,2026-09-16,Histórico de SMS na ficha da cliente,média,média
WOC-032,Campanhas > SMS Flash,Disparo de SMS Flash,Mensagem em tela cheia,Confirmada por documentação oficial,"Sem links clicáveis; sem acento; Vivo recebe SMS padrão",https://ajuda.clint.digital/pt-BR/articles/8029618-como-fazer-disparo-de-sms-flash,2026-09-16,Aviso de chegada no dia do casamento,média,média
WOC-033,Campanhas > Mensagem de Voz,Campanha de Mensagem de Voz,Ligação gravada em massa,Confirmada por documentação oficial,"30s = 1 crédito; só atendidas; até 15 min imediato",https://ajuda.clint.digital/pt-BR/articles/8029136-como-funcionam-os-disparos-de-mensagens-de-voz,2026-09-16,Áudio da dona convidando ex-alunas para nova turma,alta,alta
WOC-034,Campanhas > Mensagem de Voz,Relatórios de Mensagem de Voz,Medir atendimento e escuta,Confirmada por documentação oficial,Relatório em até 24h; CSV,https://ajuda.clint.digital/pt-BR/articles/8029331-entenda-os-relatorios-de-mensagens-de-voz,2026-09-16,Priorizar ligação humana para quem ouviu tudo,média,alta
WOC-035,Campanhas,Créditos de campanhas (pacotes e quantidade personalizada),Pré-pago para SMS/Flash/Voz,Confirmada por documentação oficial,"Mínimo R$ 5,00; créditos não expiram; boleto até 3 dias",https://ajuda.clint.digital/pt-BR/articles/15325706-compre-uma-quantidade-personalizada-de-creditos-em-campanhas,2026-06-01,Carteira pré-paga com faixas de preço,média,alta
WOC-036,Campanhas,Higienização de base e pré-bloqueio de créditos,Não gastar créditos com inválidos,Confirmada por documentação oficial,Duplicados e erros de formatação não cobrados,https://ajuda.clint.digital/pt-BR/articles/8029136-como-funcionam-os-disparos-de-mensagens-de-voz,2026-09-16,Normalizar telefones E.164 e deduplicar,baixa,alta
WOC-037,Campanhas,Estratégia combinada Voz + SMS + SMS Flash,Impacto humanizado e conversão,Confirmada por documentação oficial,Sem orquestração automática documentada,https://ajuda.clint.digital/pt-BR/articles/8135750-saiba-mais-sobre-as-campanhas-de-mensagem-de-voz-sms-e-sms-flash,2026-09-16,Lançamento de mentoria multicanal,média,média
```
