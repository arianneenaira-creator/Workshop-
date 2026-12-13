# 02. Inventário funcional completo

Este inventário reúne as 453 funcionalidades encontradas nas fontes públicas da Clint até 13/12/2026, organizadas em oito grupos. A versão em planilha está em [`02-inventario-funcional.csv`](02-inventario-funcional.csv), com as colunas id, grupo, módulo, funcionalidade, objetivo, status da evidência, plano ou restrição, fonte, data de atualização da fonte, aplicação no Studio Gestão, complexidade e confiança.

Pensa comigo sobre como ler isso. Cada linha é uma funcionalidade que aparece descrita em uma fonte oficial, e a ficha completa dela, com os 17 campos do protocolo (nome, módulo, objetivo, problema, funcionamento, fluxo, dados, regras, dependências, integrações, exceções, limitações, evidências, fonte, aplicação no Studio Gestão, complexidade e confiança), está na seção A da nota do módulo correspondente, dentro de [`anexos/notas-por-modulo/`](anexos/notas-por-modulo/). Aqui fica a visão de conjunto, para achar rápido e comparar.

## Como ler as colunas

O status da evidência segue a classificação pedida na missão. Quase tudo aqui é "Confirmada por documentação oficial", com dois qualificadores que valem atenção: "texto promocional" quando a fonte oficial é uma página de venda ou um artigo com cara de anúncio, e "descrição sem passo a passo" quando o artigo cita a funcionalidade mas não mostra como ela funciona. Nada aqui é "Confirmada por teste autorizado", já que nenhum teste com conta foi feito nesta etapa.

A confiança mede outra coisa, o quanto a descrição parece atual e consistente. Uma funcionalidade pode estar confirmada por documentação oficial e ter confiança média, quando o artigo é antigo, foi republicado em lote em 16/09/2026 sem sinal de revisão, ou contradiz outro artigo. As contradições estão listadas em [`09-lacunas-de-investigacao.md`](09-lacunas-de-investigacao.md).

A complexidade é uma estimativa funcional do esforço de ter algo parecido no Studio Gestão, olhando regras, estados e dependências. Ela não é uma medição do código do Studio Gestão, que não foi auditado, e não diz nada sobre o que o Studio Gestão já tem ou deixa de ter.

## Visão por grupo

| Grupo | Funcionalidades | Nota com as fichas completas |
|---|---|---|
| Motor de automações | 61 | [01-automacoes.md](anexos/notas-por-modulo/01-automacoes.md) |
| IA e Aura | 78 | [02-inteligencia-artificial.md](anexos/notas-por-modulo/02-inteligencia-artificial.md) |
| Central de atendimento | 58 | [04-central-de-atendimento.md](anexos/notas-por-modulo/04-central-de-atendimento.md) |
| WhatsApp Oficial e campanhas | 37 | [03-whatsapp-oficial-e-campanhas.md](anexos/notas-por-modulo/03-whatsapp-oficial-e-campanhas.md) |
| CRM e indicadores | 61 | [05-crm-e-indicadores.md](anexos/notas-por-modulo/05-crm-e-indicadores.md) |
| Integrações | 96 | [06-integracoes.md](anexos/notas-por-modulo/06-integracoes.md) |
| Equipe, conta e planos | 48 | [07-conta-equipe-e-planos.md](anexos/notas-por-modulo/07-conta-equipe-e-planos.md) |
| API e site comercial | 14 | [00-api-site-e-fontes-externas.md](anexos/notas-por-modulo/00-api-site-e-fontes-externas.md) |
| **Total** | **453** | |

Distribuição por status da evidência: Confirmada por documentação oficial (421), Confirmada por documentação oficial (texto promocional) (18), Confirmada por documentação oficial (descrição sem passo a passo) (9), Não verificada (5).

Distribuição por confiança: alta (345), média (96), baixa (12).

## Motor de automações

Fichas completas em [01-automacoes.md](anexos/notas-por-modulo/01-automacoes.md).

| ID | Funcionalidade | Status | Plano ou restrição | Complexidade | Confiança | Fonte |
|---|---|---|---|---|---|---|
| AUT-001 | Contratação do módulo de Automações | Doc. oficial | R$ 299,00/mês; só Administrador; 1 agente de IA incluso | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12044652-como-contratar-o-modulo-de-automacoes-na-clint) |
| AUT-002 | Criação de fluxo, rascunho, publicação e versões | Doc. oficial | Permissão de usuário para criar automação | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint) |
| AUT-003 | Gatilhos e lógica OU entre múltiplos gatilhos | Doc. oficial | Lista completa só em capturas | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo) |
| AUT-004 | Gatilhos de negócio: criado, mudou de etapa, atualizou status | Doc. oficial | Filtro por origem/etapa/status | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint) |
| AUT-005 | Gatilho de mensagem de WhatsApp | Doc. oficial | Evitar palavras genéricas | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint) |
| AUT-006 | Gatilho Click to WhatsApp | Doc. oficial | Facebook conectado; janela 24h/72h | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/14998038-como-usar-gatilho-de-click-to-whatsapp) |
| AUT-007 | Gatilhos de Instagram (mensagem, comentário, menção em story, resposta a story) | Doc. oficial | Instagram conectado; menção sem filtro de texto | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint) |
| AUT-008 | Gatilho de campo (Valor do campo foi alterado) | Doc. oficial | Comparadores completos não documentados | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/14978921-como-usar-o-gatilho-de-campos-em-automacoes) |
| AUT-009 | Gatilho Tempo na etapa | Doc. oficial | Sem retroatividade; origem obrigatória | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15345388-como-usar-gatilho-de-tempo-na-etapa) |
| AUT-010 | Gatilho baseado em data | Doc. oficial | Campo vazio não agenda | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data) |
| AUT-011 | Gatilhos de Contatos | Não verificada | Lista só em captura | média | baixa | [link](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo) |
| AUT-012 | Condição de tag | Doc. oficial | Contém, Não contém, Sem tag no contato | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos) |
| AUT-013 | Condição de campo | Doc. oficial | Sem operadores numéricos documentados | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos) |
| AUT-014 | Lógica entre condições (todas/qualquer) e grupos | Doc. oficial | Semântica entre grupos não documentada | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos) |
| AUT-015 | Condição de negócio | Doc. oficial | Operadores não documentados | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/15182869-como-usar-a-condicao-de-negocio-em-automacoes) |
| AUT-016 | Condição Possui/Não possui negócio | Doc. oficial | Sem filtro de pipeline; negócio do gatilho conta | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio) |
| AUT-017 | Condição Horário atual | Doc. oficial | Fuso por condição; sem feriados | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15607272-condicao-por-horario-atual-nas-automacoes) |
| AUT-018 | Atrasos (tempo, data fixa, campo de data) | Doc. oficial | Só campos data e hora; versão congelada | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo) |
| AUT-019 | Envio WhatsApp Oficial e Lista de mensagem | Doc. oficial | WhatsApp Oficial; cobrança por entrega | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/14980054-como-adicionar-variaveis-e-emojis-em-mensagens-de-lista) |
| AUT-020 | Tratamento de não entregues e sem resposta | Doc. oficial | Reenvio único em 24h; incompatível com Salvar dados | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp) |
| AUT-021 | Envio de SMS e SMS Flash | Doc. oficial | 1060 e 160 caracteres; cobrado na Carteira | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12770254-como-incluir-envio-de-sms-sms-flash-em-fluxos-de-automacao) |
| AUT-022 | Envio de mensagem de voz | Doc. oficial | mp3, mínimo 3 s; R$ 0,15 por 30 s | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12771974-como-incluir-envio-de-mensagem-de-voz-em-fluxos-de-automacao) |
| AUT-023 | Envio de mensagem no Instagram | Doc. oficial | Instagram conectado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint) |
| AUT-024 | Ação Adicionar tag | Doc. oficial | Sem ação de remover tag documentada | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer) |
| AUT-025 | Ação Mudar setor e atendente | Doc. oficial | Setor obrigatório; atendente opcional | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer) |
| AUT-026 | Ação Mudar status do atendimento | Doc. oficial | Sem atendimento não tem efeito | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/16110916-como-mudar-o-status-do-atendimento-em-fluxos-de-automacao) |
| AUT-027 | Ação Enviar webhook | Doc. oficial | Só POST; falhas não documentadas | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer) |
| AUT-028 | Ação Enviar conversão para Meta Ads (CAPI) | Doc. oficial | Só contatos CTWA com telefone | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint) |
| AUT-029 | Ação Salvar campos | Doc. oficial | Valor fixo | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer) |
| AUT-030 | Ação Mover para etapa | Doc. oficial | Seletor de negócio com 4 opções | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer) |
| AUT-031 | Ação Mover para origem | Doc. oficial | Etapa opcional | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/14978681-como-mover-contatos-de-origem-em-automacoes) |
| AUT-032 | Ação Criar negócio | Doc. oficial | Atualização de existente contraditória | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer) |
| AUT-033 | Ação Definir status do negócio | Doc. oficial | Motivo de perda não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer) |
| AUT-034 | Iniciar outra automação e Randomizador | Não verificada | Sem documentação | média | baixa | [link](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint) |
| AUT-035 | Interações de conversa por IA | Doc. oficial | Cobrança por interação; prompt 5000 caracteres | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint) |
| AUT-036 | Duplicar automação | Doc. oficial | Cópia precisa ser publicada | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/13826669-como-duplicar-uma-automacao-ja-existente) |
| AUT-037 | Filtro por nome e ativar/desativar com 1 clique | Doc. oficial | Efeito em contatos em andamento não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral) |
| AUT-038 | Insights em automações | Doc. oficial | Não documentado período | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12601916-insights-em-automacoes) |
| AUT-039 | Exportar contatos dos Insights em CSV | Doc. oficial | Só contatos visíveis no momento | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15890522-como-exportar-contatos-dos-insights-de-automacoes-em-csv) |
| AUT-040 | Suspender automações para um contato | Doc. oficial | Só fluxos com WhatsApp; auto 30 min ao responder | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico) |
| AUT-041 | Boas práticas e health check de spam | Doc. oficial | Sem modo de teste | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11672609-boas-praticas-em-automacoes) |
| AUT-042 | Follow-up automático por silêncio do lead | Doc. oficial | Artigo comercial; nome do gatilho não informado | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp) |
| AUT-043 | Carteira: saldo, PIX e cartões | Doc. oficial | Recarga só por administrador | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e) |
| AUT-044 | Pausa de automações por saldo zerado ou negativo | Doc. oficial | Regras de reativação conflitantes | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo) |
| AUT-045 | Recarga automática | Doc. oficial | Cartão padrão; limite diário; retentativa 24h | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12860999-como-habilitar-a-recarga-automatica-na-sua-carteira-clint) |
| AUT-046 | Tabelas de cobrança (IA, Voz, WhatsApp, SMS) | Doc. oficial | Marketing R$ 0,54; Utilidade R$ 0,05; Serviço R$ 0,05 desde 01/10/2026 | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12069761-como-funciona-a-cobranca-de-interacoes-de-ia) |
| AUT-047 | Módulo Visão de Atividades | Doc. oficial | Respeita permissões de origem | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11642894-como-funciona-o-modulo-de-atividades-da-clint) |
| AUT-048 | Permissões de atividades | Doc. oficial | Só administrador libera | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11705177-como-ativar-a-permissao-de-acesso-ao-modulo-de-atividades) |
| AUT-049 | Ações em massa (Concluir, Data, Tags, Ignorar) | Doc. oficial | Não documentado limite | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11943082-como-realizar-acoes-em-massa-no-modulo-de-atividades) |
| AUT-050 | Prazo relativo e edição de data e hora | Doc. oficial | Recalcula ao voltar de etapa | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11704970-como-alterar-data-e-hora-das-atividades) |
| AUT-051 | Editar data de atividade específica no negócio | Doc. oficial | Permissão Configuração de Atividades | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12500901-como-alterar-a-data-de-uma-atividade-especifica-dentro-de-um-negocio) |
| AUT-052 | Editar data de execução de concluídas ou ignoradas | Doc. oficial | Permissão Editar data da conclusão de atividades | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12548833-como-editar-a-data-de-execucao-de-atividades-ja-concluidas-ou-ignoradas) |
| AUT-053 | Tipos de atividade e modelos de cadência | Doc. oficial | Envio de WhatsApp depende de clique | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8986165-como-definir-os-tipos-de-atividades-em-um-modelo) |
| AUT-054 | Criar e editar atividades no negócio | Doc. oficial | Permissão para não administradores | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/4891379-como-criar-editar-atividades-dentro-de-um-negocio) |
| AUT-055 | Variáveis nas atividades | Doc. oficial | Só campos marcados | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/5120130-como-criar-alterar-e-utilizar-variaveis-nas-atividades) |
| AUT-056 | Agendar reunião com Meet ou Teams | Doc. oficial | Contas Google ou Microsoft conectadas | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/4886762-como-agendar-uma-reuniao) |
| AUT-057 | Enviar e-mail pela plataforma | Doc. oficial | Google ou Microsoft; assunto obrigatório | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/4891414-com-enviar-um-e-mail-pela-plataforma) |
| AUT-058 | No-show: marcar e editar data | Doc. oficial | Permissão Editar data de no-show | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8645099-como-marcar-no-show-na-clint) |
| AUT-059 | Visualização de negócios por usuário | Doc. oficial | Configurado pelo administrador; artigo de 2024 | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/6046757-visualizacao-de-negocios) |
| AUT-060 | Filtros na pipeline | Doc. oficial | Máximo antes do mínimo no filtro de atividades | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6662705-como-filtrar-na-pipeline) |
| AUT-061 | Exportação de negócios e extração de etapa | Doc. oficial | Sem filtro direto por etapa; artigos de 2024 | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/7039106-como-fazer-exportacao-de-negocios) |

## IA e Aura

Fichas completas em [02-inteligencia-artificial.md](anexos/notas-por-modulo/02-inteligencia-artificial.md).

| ID | Funcionalidade | Status | Plano ou restrição | Complexidade | Confiança | Fonte |
|---|---|---|---|---|---|---|
| IA-001 | Agentes de IA (conceito) | Doc. oficial | Exige Módulo de Automações | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12043205-o-que-sao-os-agentes-de-ia-da-clint) |
| IA-002 | Criar, editar e excluir agente | Doc. oficial | Instruções até 5.000 caracteres; exclusão só sem uso em fluxos | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12052502-como-criar-editar-ou-excluir-um-agente-de-ia) |
| IA-003 | Avatar do agente | Doc. oficial | Jpeg até 5 MB; não muda foto do WhatsApp | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12052502-como-criar-editar-ou-excluir-um-agente-de-ia) |
| IA-004 | Base de conhecimento | Doc. oficial | Máx. 50 arquivos de 4 MB; formatos não listados | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12052517-como-construir-uma-base-de-conhecimento-para-o-seu-agente-de-ia) |
| IA-005 | Vincular base ao agente | Doc. oficial | Só bases já criadas | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12052517-como-construir-uma-base-de-conhecimento-para-o-seu-agente-de-ia) |
| IA-006 | Contratar agentes adicionais | Doc. oficial | R$ 99,00/mês por agente; 1 incluso com Automações | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/12122677-como-contratar-agentes-de-ia-na-clint) |
| IA-007 | Bloco Iniciar atendimento | Doc. oficial | Histórico de 30 mensagens; custo por modelo | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao) |
| IA-008 | Mapeamento de campos pela IA | Doc. oficial | Tipos de campo não documentados | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao) |
| IA-009 | Bloco Conversação | Doc. oficial | Prompt até 5.000 caracteres; Sem resposta obrigatória | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao) |
| IA-010 | Transição da Conversa (intenção) | Doc. oficial | Mecanismo de decisão não documentado | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao) |
| IA-011 | Modelo de IA e temperatura | Doc. oficial | R$ 0,05 a R$ 0,38 por interação | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/13455783-modelos-de-ia-e-temperatura-para-suas-automacoes-na-clint) |
| IA-012 | Cobrança por interação de IA | Doc. oficial | Unidade diverge (mensagem x sessão) | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/12069761-como-funciona-a-cobranca-de-interacoes-de-ia) |
| IA-013 | Conflito de fluxos no mesmo dispositivo | Doc. oficial | Primeiro fluxo é encerrado e estacionado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao) |
| IA-014 | Agentes com observatório | Doc. oficial (descrição sem passo a passo) | Somente nova versão | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint) |
| IA-015 | Aba Testar e bateria de testes | Doc. oficial (texto promocional) | Não documentado custo | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/18700333-a-clint-e-um-crm-com-ia-que-padroniza-o-atendimento-comercial-sem-contratar-mais-gente) |
| IA-016 | Ferramentas de CRM do agente | Doc. oficial (texto promocional) | Lista completa não documentada | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/18669172-a-clint-e-um-crm-com-ia-que-substitui-o-chatbot-do-whatsapp-por-agente-de-ia) |
| IA-017 | Agendamento pelo agente | Doc. oficial (texto promocional) | Agenda só para contas liberadas | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/18734487-a-clint-e-um-crm-com-ia-que-reduz-o-tempo-entre-o-primeiro-contato-e-a-reuniao-comercial) |
| IA-018 | No-show automático no Meet | Doc. oficial (texto promocional) | Só salas Meet criadas pelo agente | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/18734487-a-clint-e-um-crm-com-ia-que-reduz-o-tempo-entre-o-primeiro-contato-e-a-reuniao-comercial) |
| IA-019 | Lead scoring A a D | Doc. oficial (texto promocional) | Escala é exemplo | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/18630764-a-clint-e-um-crm-com-ia-que-qualifica-leads-automaticamente-antes-de-passar-para-o-time-comercial) |
| IA-020 | Enriquecimento com pesquisa na internet | Doc. oficial (texto promocional) | Fontes e custo não documentados | média | baixa | [link](https://ajuda.clint.digital/pt-BR/articles/18594697-a-clint-e-um-crm-com-ia-que-responde-e-qualifica-leads-no-whatsapp-na-hora-inclusive-fora-do-horario-comercial) |
| IA-021 | Briefing para vendedor | Doc. oficial (texto promocional) | Formato não documentado | baixa | baixa | [link](https://ajuda.clint.digital/pt-BR/articles/18630764-a-clint-e-um-crm-com-ia-que-qualifica-leads-automaticamente-antes-de-passar-para-o-time-comercial) |
| IA-022 | Preencher CRM pela transcrição | Doc. oficial (texto promocional) | Só Meet documentado | média | baixa | [link](https://ajuda.clint.digital/pt-BR/articles/18594697-a-clint-e-um-crm-com-ia-que-responde-e-qualifica-leads-no-whatsapp-na-hora-inclusive-fora-do-horario-comercial) |
| IA-023 | Eventos de conversão Meta e Google | Doc. oficial (texto promocional) | Eventos não documentados | média | baixa | [link](https://ajuda.clint.digital/pt-BR/articles/18669172-a-clint-e-um-crm-com-ia-que-substitui-o-chatbot-do-whatsapp-por-agente-de-ia) |
| IA-024 | Transferência para humano com contexto | Doc. oficial (texto promocional) | Regras de pausa não documentadas | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/18594697-a-clint-e-um-crm-com-ia-que-responde-e-qualifica-leads-no-whatsapp-na-hora-inclusive-fora-do-horario-comercial) |
| IA-025 | Teto de gasto diário e mensal | Doc. oficial (texto promocional) | Agente pausa até o período virar | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/18669172-a-clint-e-um-crm-com-ia-que-substitui-o-chatbot-do-whatsapp-por-agente-de-ia) |
| IA-026 | Agentes inclusos por plano | Doc. oficial (texto promocional) | Basic 1, Pro 2, Max 4 | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/18732111-a-clint-serve-como-plataforma-de-qualificacao-de-leads-para-times-comerciais-pequenos) |
| IA-027 | Rascunho via Claude ou ChatGPT conectados | Doc. oficial (texto promocional) | Conexão não documentada | média | baixa | [link](https://ajuda.clint.digital/pt-BR/articles/18669172-a-clint-e-um-crm-com-ia-que-substitui-o-chatbot-do-whatsapp-por-agente-de-ia) |
| IA-028 | Confirmação com botões e remarcação pelo agente | Doc. oficial (texto promocional) | Fluxo montado pelo cliente | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/18548537-a-clint-e-um-crm-com-ia-que-confirma-consultas-e-automatiza-agendamentos-e-atendimento-da-clinica-pelo-whatsapp) |
| IA-029 | Aura copilota | Doc. oficial (descrição sem passo a passo) | Somente nova versão | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint) |
| IA-030 | Aura no Atendimento | Doc. oficial (descrição sem passo a passo) | Somente nova versão | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint) |
| IA-031 | Onboarding guiado pela Aura | Doc. oficial (descrição sem passo a passo) | Somente nova versão | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint) |
| IA-032 | Aura no editor de automações | Doc. oficial (descrição sem passo a passo) | Somente nova versão | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint) |
| IA-033 | Gráficos com a Aura | Doc. oficial (descrição sem passo a passo) | Somente nova versão | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint) |
| IA-034 | Conexões da Aura | Doc. oficial (descrição sem passo a passo) | Contas com recurso liberado | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint) |
| IA-035 | Ajuste do agente via Aura | Doc. oficial (texto promocional) | Sem passo a passo | alta | baixa | [link](https://ajuda.clint.digital/pt-BR/articles/18732111-a-clint-serve-como-plataforma-de-qualificacao-de-leads-para-times-comerciais-pequenos) |
| IA-036 | Análise Comercial | Doc. oficial (descrição sem passo a passo) | Somente nova versão | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint) |
| IA-037 | Central de Ajuda com agente de IA | Doc. oficial (descrição sem passo a passo) | Somente nova versão | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint) |
| IA-038 | Transcrição do Google Meet | Doc. oficial | Só Google Meet e Chrome; contratação por usuário | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11101543-transcricao-de-chamadas-i-a) |
| IA-039 | Vincular transcrição a negócio | Doc. oficial | Automático só se agendada pela Clint | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11101543-transcricao-de-chamadas-i-a) |
| IA-040 | Página Transcrições | Doc. oficial | Requer liberação do usuário | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11101543-transcricao-de-chamadas-i-a) |
| IA-041 | Perguntar à IA sobre a transcrição | Doc. oficial | Custo e modelo não documentados | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11101543-transcricao-de-chamadas-i-a) |
| IA-042 | Contratar Transcrição | Doc. oficial | Só admin; pró-rata; preço não informado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11524345-como-contratar-a-transcricao-de-chamadas-i-a) |
| IA-043 | Habilitar Transcrição por usuário | Doc. oficial | Só usuários com assento | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11524543-como-habilitar-a-transcricao-de-chamadas-para-um-usuario) |
| IA-044 | Versão anterior x nova versão | Doc. oficial | Versão anterior até 02/11/2026 | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint) |
| IA-045 | Menu lateral, busca global e aparência | Doc. oficial | Somente nova versão | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint) |
| IA-046 | Agenda com Google e Outlook | Doc. oficial | Contas com recurso liberado | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint) |
| IA-047 | Horários de atendimento | Doc. oficial | Contas com recurso liberado | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint) |
| IA-048 | Demais recursos da nova versão | Doc. oficial | Somente nova versão | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint) |
| IA-049 | Distribuição de dono com percentual | Doc. oficial | Não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7004080-novidades-fevereiro-2023) |
| IA-050 | Variáveis de campos e de agendamento | Doc. oficial | Não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11908488-novidades-4-2025-descricao-das-etapas-da-pipeline-novas-variaveis-e-muito-mais) |
| IA-051 | Webhooks de entrada | Doc. oficial | Não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7004080-novidades-fevereiro-2023) |
| IA-052 | Restrições para não administradores | Doc. oficial | Lista de 2023 | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/7004080-novidades-fevereiro-2023) |
| IA-053 | Ações em massa | Doc. oficial | Restrito a admin em 2023 | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7170518-novidades-abril-2023) |
| IA-054 | Gerenciamento de campos e grupos | Doc. oficial | Não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7170518-novidades-abril-2023) |
| IA-055 | Tags automáticas e filtros de tag | Doc. oficial | Não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7883584-novidades-maio-2023) |
| IA-056 | Atribuição de ganho | Doc. oficial | Alteração restringível a admin | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/7924917-novidades-junho-2023) |
| IA-057 | No-show manual | Doc. oficial | Não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7924917-novidades-junho-2023) |
| IA-058 | Notas | Doc. oficial | Edição e exclusão só admin | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7924917-novidades-junho-2023) |
| IA-059 | Nova visão de origens e grupos | Doc. oficial | Ocultar vale por usuário | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8022886-novidades-junho-2023-2) |
| IA-060 | Checkouts e regras de produto | Doc. oficial | Não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7883584-novidades-maio-2023) |
| IA-061 | Filtros de funil e contatos | Doc. oficial | Não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8022886-novidades-junho-2023-2) |
| IA-062 | Sincronização, chamadas perdidas, contatos compartilhados | Doc. oficial | Não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8541990-novidades-novembro-2023) |
| IA-063 | Transferência de setor, mensagens rápidas com anexo | Doc. oficial | Título e texto divergem | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/8712010-novidades-janeiro-2024) |
| IA-064 | Bloqueio de telefone e Instagram com conversa | Doc. oficial | Não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9294682-novidades-maio-2024) |
| IA-065 | Chat Pop-up | Doc. oficial | Depende de permissão | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10103019-novidades-novembro-2024) |
| IA-066 | Aba conversas no negócio | Doc. oficial | Depende de permissão | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10103019-novidades-novembro-2024) |
| IA-067 | Respostas rápidas (agendamento e celular) | Doc. oficial | Não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10103019-novidades-novembro-2024) |
| IA-068 | Atalho para Instagram e botão de suporte | Doc. oficial | Não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10103019-novidades-novembro-2024) |
| IA-069 | Central de Modelos | Doc. oficial | Não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10406890-novidades-1-2025-central-de-modelos-mais-etapas-na-pipeline-e-internacionalizacao) |
| IA-070 | Idioma da interface | Doc. oficial | Idiomas não listados | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10406890-novidades-1-2025-central-de-modelos-mais-etapas-na-pipeline-e-internacionalizacao) |
| IA-071 | Moeda da conta e da origem | Doc. oficial | Só admin ou permissão de configuração | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10406890-novidades-1-2025-central-de-modelos-mais-etapas-na-pipeline-e-internacionalizacao) |
| IA-072 | Fuso horário | Doc. oficial | Escopo conta x usuário ambíguo | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/10592579-novidades-2-2025-edicao-de-mensagens-novos-modelos-de-cadencias-novas-moedas-e-mais) |
| IA-073 | Edição de mensagens no WhatsApp | Doc. oficial | Limite de tempo não citado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10592579-novidades-2-2025-edicao-de-mensagens-novos-modelos-de-cadencias-novas-moedas-e-mais) |
| IA-074 | Abrir negócio em nova aba | Doc. oficial | Não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10592579-novidades-2-2025-edicao-de-mensagens-novos-modelos-de-cadencias-novas-moedas-e-mais) |
| IA-075 | Agendamento com modelos da API Oficial | Doc. oficial | Modelo aprovado pela Meta | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11908488-novidades-4-2025-descricao-das-etapas-da-pipeline-novas-variaveis-e-muito-mais) |
| IA-076 | Exportação e melhorias de negócio 2023 | Doc. oficial | Não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7004080-novidades-fevereiro-2023) |
| IA-077 | Remetente de e-mail | Doc. oficial | Não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7170518-novidades-abril-2023) |
| IA-078 | Portal de feedback | Doc. oficial | Não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10592579-novidades-2-2025-edicao-de-mensagens-novos-modelos-de-cadencias-novas-moedas-e-mais) |

## Central de atendimento

Fichas completas em [04-central-de-atendimento.md](anexos/notas-por-modulo/04-central-de-atendimento.md).

| ID | Funcionalidade | Status | Plano ou restrição | Complexidade | Confiança | Fonte |
|---|---|---|---|---|---|---|
| ATD-001 | Caixa de entrada unificada e gerenciador de conversas | Doc. oficial | Aba Todos completa só para admin | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8156771-como-gerenciar-sua-caixa-de-entrada-do-whatsapp) |
| ATD-002 | Filtros da caixa de entrada | Doc. oficial | não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8156784-como-utilizar-os-filtros-no-whatsapp) |
| ATD-003 | Conexão WhatsApp não oficial por QR Code | Doc. oficial | Permissão de conectar dispositivo; risco de banimento | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8156772-como-configurar-um-novo-canal-de-comunicacao) |
| ATD-004 | Sincronização de mensagens antigas | Doc. oficial | Depende do plano; 30 min a 1 h | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/8712577-como-conectar-um-novo-dispositivo-sincronizando-as-mensagens-antigas) |
| ATD-005 | Editar desconectar e excluir dispositivo | Doc. oficial | Excluir apaga conversas permanentemente | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8156772-como-configurar-um-novo-canal-de-comunicacao) |
| ATD-006 | Arquivar e desarquivar dispositivo | Doc. oficial | Arquivar: permissão de dispositivo; desarquivar: admin | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8688226-como-arquivar-um-dispositivo-e-manter-o-historico-na-clint) |
| ATD-007 | Coexistência WhatsApp Business Manychat Clint | Doc. oficial | Beta; app 2.24.5+; conta Business com atividade prévia | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/11327121-conexao-com-coexistencia-saiba-como-conectar-o-mesmo-dispositivo-do-whatsapp-business-na-manychat-e-na-clint) |
| ATD-008 | Tratamento de JID e LID | Doc. oficial | Só API não oficial; suporte completo previsto início 2026 | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/12945864-o-que-sao-jid-e-lid-no-whatsapp-e-como-isso-impacta-sua-conta-da-clint) |
| ATD-009 | Aviso de shadowban | Doc. oficial | Canal QR | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/14820334-shadowban-no-whatsapp-o-que-e-e-como-evitar) |
| ATD-010 | Orientação sobre banimento | Doc. oficial | Aguardar 24 h antes do QR; sem garantia de recuperação | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8160709-o-que-fazer-caso-seu-numero-de-whatsapp-seja-banido-e-como-evitar-novos-bloqueios) |
| ATD-011 | Aviso Aguardando essa mensagem | Doc. oficial | Celular online | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8612839-o-que-significa-a-frase-aguardando-essa-mensagem-isso-pode-demorar-um-pouco) |
| ATD-012 | Canal Instagram Direct | Doc. oficial | Incluso e ilimitado em Basic, Pro e Max | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12062792-a-clint-e-um-crm-com-ia-que-atende-instagram-direct-e-whatsapp-no-mesmo-lugar) |
| ATD-013 | Comentários e menções do Instagram no chat | Doc. oficial | Ativação por conta | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10371831-como-ativar-o-recebimento-de-comentarios-e-mencoes-do-instagram-na-clint) |
| ATD-014 | Janela de 7 dias e Respostas Privadas | Doc. oficial | 7 dias só para mensagens humanas; 1 resposta privada por comentário | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9917512-regras-de-mensagens-do-instagram) |
| ATD-015 | Destinatário principal no Facebook | Doc. oficial | Configuração no Instagram só pelo app do celular | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/9507461-como-tornar-a-clint-destinatario-principal-no-facebook-para-o-envio-de-mensagens-no-instagram) |
| ATD-016 | Permissões por conta de Instagram | Doc. oficial | não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8711973-como-alterar-as-permissoes-de-usuario-no-instagram-no-atendimento-da-clint) |
| ATD-017 | Mescla de contatos do Instagram | Doc. oficial | Bloqueada se ambos têm chat aberto | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9827111-como-fazer-a-mescla-de-instagram) |
| ATD-018 | Conversas duplicadas no WhatsApp | Doc. oficial | não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9402483-conversas-duplicadas-no-whatsapp) |
| ATD-019 | Setores de atendimento | Doc. oficial | não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8306932-como-configurar-os-setores-de-atendimento-no-whatsapp) |
| ATD-020 | Troca de atendente | Doc. oficial | Permissão de troca de atendente | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8770221-como-transferir-a-conversa-de-atendente-ou-setor-no-atendimento-de-whatsapp) |
| ATD-021 | Transferência de setor com nota | Doc. oficial | Novo dispositivo inicia conversa em branco | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8770221-como-transferir-a-conversa-de-atendente-ou-setor-no-atendimento-de-whatsapp) |
| ATD-022 | Ações em massa | Doc. oficial | não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8178042-como-executar-acoes-em-massa-no-atendimento) |
| ATD-023 | Conversa em espera | Doc. oficial | Remoção só manual | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8308850-como-colocar-uma-conversa-em-espera-no-whatsapp) |
| ATD-024 | Fechar e reabrir conversa | Doc. oficial | Envio de mensagem reabre | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8312159-como-fechar-uma-conversa-no-whatsapp) |
| ATD-025 | Marcar como não lida | Doc. oficial | não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8688069-como-marcar-uma-conversa-como-nao-lida) |
| ATD-026 | Nova conversa | Doc. oficial | Template após 24h no WhatsApp Oficial | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8307821-como-abrir-uma-nova-conversa-no-whatsapp) |
| ATD-027 | Alterar dispositivo de envio | Doc. oficial | Dispositivo Principal por usuário | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8312240-como-alterar-o-dispositivo-para-enviar-mensagem) |
| ATD-028 | Compositor e ações sobre mensagens | Doc. oficial | Sem envio de figurinhas | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8312304-conheca-os-icones-rapidos-para-enviar-mensagens) |
| ATD-029 | Envio de arquivos | Doc. oficial | Áudio 16MB OGG, doc 1000MB, imagem 5MB, vídeo 16MB, sticker 100KB | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/8499791-como-enviar-arquivos-no-novo-modulo-de-atendimento) |
| ATD-030 | Editar mensagem enviada | Doc. oficial | 15 minutos; indisponível na API oficial | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10592992-como-editar-uma-mensagem-no-modulo-de-atendimento) |
| ATD-031 | Fixar mensagem | Doc. oficial | Uma fixada por vez | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15809968-como-fixar-uma-mensagem-no-atendimento) |
| ATD-032 | Respostas rápidas | Doc. oficial | Áudio até 16MB | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8307097-como-adicionar-respostas-rapidas-no-atendimento) |
| ATD-033 | Assinatura de atendimento | Doc. oficial | não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8307050-como-configurar-uma-assinatura-em-todas-mensagens-utilizadas) |
| ATD-034 | Agendamento de mensagem (web) | Doc. oficial | Delay de 3 s entre blocos | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8307490-como-fazer-um-agendamento-de-mensagem-de-whatsapp) |
| ATD-035 | Agendamento pelo navegador do celular | Doc. oficial | Via navegador; app nativo não cita | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/12292656-como-fazer-um-agendamento-de-mensagem-de-whatsapp-ou-instagram-pela-versao-mobile) |
| ATD-036 | Notas internas na conversa | Doc. oficial | Não editáveis | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9072450-notas-no-whatsapp-ou-instagram-como-ter-anotacoes-nas-conversas) |
| ATD-037 | Painel do CRM ao lado da conversa | Doc. oficial | não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8308454-como-editar-atualizar-negocios-pelo-whatsapp) |
| ATD-038 | Criação automática de negócios | Doc. oficial | Só primeira mensagem de texto; dispositivo conectado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9015029-como-criar-negocios-automaticos-atraves-do-whatsapp-ou-instagram-na-clint) |
| ATD-039 | Grupos de WhatsApp | Doc. oficial | Só QR; liberação via suporte; número admin do grupo | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/18317873-como-usar-grupos-de-whatsapp-no-atendimento) |
| ATD-040 | Chat Pop-Up | Doc. oficial | Filtros não editáveis no pop-up | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12821896-chat-pop-up-o-que-e-e-como-funciona) |
| ATD-041 | Envio de WhatsApp por atividade | Doc. oficial | Artigo de 2023 possivelmente desatualizado | baixa | baixa | [link](https://ajuda.clint.digital/pt-BR/articles/4891409-como-enviar-whatsapp-na-clint) |
| ATD-042 | Extensão da Clint no WhatsApp Web | Doc. oficial | Google Chrome | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/6772278-como-instalar-a-extensao-da-clint-no-whatsapp-web) |
| ATD-043 | Criar e editar negócio pela extensão | Doc. oficial | Depende da extensão | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/6782020-como-adicionar-o-negocio-pela-extensao-do-whatsapp) |
| ATD-044 | Agentes de IA e gatilhos de Instagram | Doc. oficial | 1/2/4 agentes por plano; consumo com teto | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/12062792-a-clint-e-um-crm-com-ia-que-atende-instagram-direct-e-whatsapp-no-mesmo-lugar) |
| ATD-045 | Saldo e tarifas de ligação | Doc. oficial | R$ 0,22 a 0,30/min por plano antigo; só atendidas | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/5062483-como-adicionar-saldo-para-ligar-dentro-da-plataforma-da-clint) |
| ATD-046 | Gravações das ligações | Doc. oficial | Retenção não documentada | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/4895400-como-ouvir-gravacoes-das-ligacoes) |
| ATD-047 | Ligações internacionais e Bina Inteligente | Doc. oficial | Habilitação via suporte; R$ 0,55 a 8,57 | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/9094948-como-ligar-para-o-exterior-pela-clint) |
| ATD-048 | Diagnóstico de erros nas ligações | Doc. oficial | Chrome ou Edge; latência até 200ms | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7282153-erro-nas-ligacoes) |
| ATD-049 | Login no app | Doc. oficial | Acesso mobile habilitado por organização | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15649345-como-fazer-login-no-app-da-clint) |
| ATD-050 | Navegação e Home do app | Doc. oficial | Abas por permissão | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15649348-conhecendo-o-app-da-clint-navegacao-e-tela-inicial) |
| ATD-051 | Negócios no app (Kanban) | Doc. oficial | Permissão de negócios | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15649356-negocios-no-app-usando-o-quadro-de-pipelines) |
| ATD-052 | Detalhe do negócio e atividades no app | Doc. oficial | Reunião via Google Calendar | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15649362-detalhes-do-negocio-e-atividades-no-app) |
| ATD-053 | Atendimentos no app | Doc. oficial | Permissão; template após 24h no Oficial | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15649366-atendimentos-no-app-respondendo-conversas-pelo-celular) |
| ATD-054 | Ligações VoIP no app | Doc. oficial | Permissão de microfone | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15649370-como-fazer-ligacoes-pelo-app-da-clint) |
| ATD-055 | E-mail pelo app | Doc. oficial | não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15649374-enviando-e-mail-pelo-app-da-clint) |
| ATD-056 | Indicadores no app | Doc. oficial | Permissão de dashboards | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15649375-indicadores-no-app-acompanhe-seus-dashboards) |
| ATD-057 | Copiloto | Doc. oficial | não documentado | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/15649379-copiloto-o-assistente-de-ia-no-app-da-clint) |
| ATD-058 | Notificações push e central | Doc. oficial | Autorização do sistema operacional | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15649384-notificacoes-no-app-push-e-central-de-notificacoes) |

## WhatsApp Oficial e campanhas

Fichas completas em [03-whatsapp-oficial-e-campanhas.md](anexos/notas-por-modulo/03-whatsapp-oficial-e-campanhas.md).

| ID | Funcionalidade | Status | Plano ou restrição | Complexidade | Confiança | Fonte |
|---|---|---|---|---|---|---|
| WOC-001 | Conexão padrão de número WhatsApp Oficial (Cadastro Incorporado) | Doc. oficial | Permissão Adicionar um novo dispositivo; Pro 3 números, Max ilimitado; 2FA desativada | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/13612949-como-conectar-um-novo-dispositivo-de-whatsapp-oficial-na-clint) |
| WOC-002 | Cadastro de número novo na Meta e prazo de aprovação | Doc. oficial | 1 a 7 dias úteis, até 14 [META] | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11426821-como-cadastrar-um-novo-numero-na-api-oficial-do-whatsapp) |
| WOC-003 | Validação de número e status Pendente | Doc. oficial | Código de 6 dígitos por SMS ou ligação; retry 5 a 30 min | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/13118464-como-validar-o-numero-do-whatsapp-oficial-e-remover-o-status-pendente-na-meta) |
| WOC-004 | Diagnóstico de número ausente no modal / parceiro preso | Doc. oficial | Liberação de horas a 2 dias úteis; outro BSP 1 a 5 dias | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/13047413-o-que-fazer-quando-o-numero-nao-aparece-no-modal-da-meta-para-conexao-com-a-api-oficial) |
| WOC-005 | Verificar linha de crédito vinculada ao número | Doc. oficial | Número com linha de crédito não reaproveitável (contraditório) | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/14552730-como-identificar-se-meu-numero-de-api-oficial-esta-vinculado-a-uma-linha-de-credito) |
| WOC-006 | Migração de número de outra plataforma para a Clint | Doc. oficial | PIN desativado; não excluir do sistema antigo; histórico anterior não migra | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/13632759-como-migrar-seu-numero-whatsapp-oficial-de-outra-plataforma-para-a-clint) |
| WOC-007 | Migração obrigatória para linha de crédito da Clint | Doc. oficial | Obrigatória até data limite; 2FA trava em Aguardando migração; Reautenticar após 15 min | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/13942104-como-realizar-a-migracao-para-a-linha-de-credito-da-clint) |
| WOC-008 | Coexistência (app WhatsApp Business + Clint) | Doc. oficial | WABA sem meio de pagamento; 2FA removido; sincronização ~1h; sem grupos | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/13368061-coexistencia-no-whatsapp-oficial-saiba-como-usar-o-whatsapp-business-app-junto-com-a-clint) |
| WOC-009 | Regras e comportamentos da Coexistência | Doc. oficial | Template não cria conversa no app; sem edição, listas, temporárias, localização ao vivo [META] | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/13701697-regras-e-comportamentos-da-coexistencia-de-whatsapp-oficial) |
| WOC-010 | Solução de problemas da conexão em Coexistência | Doc. oficial | Portfólio de destino sem forma de pagamento | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/14499588-meu-numero-em-modo-coexistencia-nao-conecta-a-api-oficial-o-que-fazer) |
| WOC-011 | Foto e perfil do número oficial | Doc. oficial | JPG ou PNG, mínimo 192x192 px; não configurável na Clint | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/13119800-como-colocar-foto-de-perfil-no-numero-do-whatsapp-api-oficial-da-meta) |
| WOC-012 | Forma de pagamento na Meta e erro 131042 | Doc. oficial | Sem pagamento válido nenhuma mensagem sai [META] | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/13055152-erro-131042-problema-de-cobranca-ou-pagamento-bloqueando-o-envio-ao-enviar-mensagem-o-que-significa-e-como-resolver) |
| WOC-013 | Cobrança por mensagem da Meta e repasse em reais pela Clint | Doc. oficial | Desde 01/07/2025; Marketing sempre cobrado; Utilidade grátis na janela; 72h por anúncio [META] | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/11696903-nova-politica-de-cobranca-do-whatsapp-business-o-que-voce-precisa-saber-a-partir-de-1%C2%BA-de-julho-de-2025) |
| WOC-014 | Janela de atendimento de 24h e indicador | Doc. oficial | Fecha 24h após última mensagem do contato; corte visual em 5h | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9518759-como-funcionam-as-janelas-de-conversacao-no-whatsapp-oficial) |
| WOC-015 | Gestão de modelos na Clint (criar, editar, excluir, mapear variáveis) | Doc. oficial | Aprovação da Meta; nome/idioma/canal fixos; nome bloqueado 30 dias após exclusão | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta) |
| WOC-016 | Templates criados na Meta e sincronizados (fluxo antigo) | Doc. oficial | Sem variáveis mapeadas o template não envia | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/9462866-como-criar-modelos-de-mensagem-para-o-whatsapp-oficial-com-variaveis-personalizadas) |
| WOC-017 | Remover modelo e suspender automações dependentes | Doc. oficial | Excluir e Suspender suspende fluxos na hora | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/12885024-como-remover-um-modelo-de-mensagem-de-whatsapp-oficial-na-clint) |
| WOC-018 | Agendamento de mensagem com template de fallback (web) | Doc. oficial | Template obrigatório para caso de janela fechada | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11950700-como-fazer-agendamento-de-mensagem-com-modelos-do-whatsapp-oficial) |
| WOC-019 | Agendamento pela versão mobile | Doc. oficial | Via browser em app.clint.digital | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12293892-como-fazer-um-agendamento-de-mensagem-de-modelos-do-whatsapp-oficial-pela-versao-mobile) |
| WOC-020 | Campanha de WhatsApp Oficial (mensagem única) | Doc. oficial | Template aprovado; CSV DDI+DDD+número; limites diários da Meta | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11155266-como-fazer-uma-campanha-de-whatsapp-oficial) |
| WOC-021 | Campanha de WhatsApp com fluxo de automação | Doc. oficial | Dispositivo oficial conectado | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15961131-como-criar-um-fluxo-de-automacao-em-campanhas-de-whatsapp) |
| WOC-022 | Relatórios de campanha de WhatsApp | Doc. oficial | Exportação não documentada | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11158267-entenda-os-relatorios-das-campanhas-de-whatsapp-oficial) |
| WOC-023 | Limites diários de envio e qualidade | Doc. oficial | 250/1.000/10.000/100.000/ilimitado; Co-Ex 250/1.000; 2 marketing por contato/dia [META] | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/14050475-entenda-os-limites-diarios-de-envio-de-mensagens-no-whatsapp-oficial) |
| WOC-024 | Prevenção de banimento e reputação | Doc. oficial | Banimento temporário ou permanente [META] | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11095990-como-evitar-o-banimento-de-chip-no-whatsapp-oficial) |
| WOC-025 | Erro 131049 e recuperação de qualidade | Doc. oficial | Recuperação em 2 a 14 dias [META] | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/13055717-erro-131049-para-manter-o-engajamento-saudavel-do-ecossistema-o-que-significa-e-como-resolver) |
| WOC-026 | Pausa de Marketing para números dos EUA | Doc. oficial | Desde 01/04/2025 sem prazo de retomada [META] | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/15247462-pausa-temporaria-de-modelos-de-marketing-do-whatsapp-oficial-para-numeros-dos-eua) |
| WOC-027 | Marketing Messages API e preço máximo por mil entregas | Doc. oficial | Só administradores; termos aceitos no BM; plano pode exigir habilitação; sem fallback | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/17152263-marketing-messages-api-entrega-otimizada-e-cliques-medidos) |
| WOC-028 | Clint BSP com WhatsApp Oficial e Instagram na mesma caixa | Doc. oficial | Instagram ilimitado; WhatsApp 3 no Pro, ilimitado no Max; 1 agente de IA por plano | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/18514574-a-clint-e-um-crm-com-ia-que-ja-vem-com-whatsapp-e-instagram-pela-api-oficial-da-meta) |
| WOC-029 | Campanha de SMS | Doc. oficial | 1060 caracteres; 1 crédito/160; sem acento; palavras proibidas; moderação de links | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6170675-como-fazer-uma-campaha-de-sms) |
| WOC-030 | Link rastreável em SMS | Doc. oficial | Opção Habilitar contabilização de cliques no link | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12857099-como-incluir-link-traqueavel-em-campanhas-de-sms) |
| WOC-031 | Relatórios de SMS | Doc. oficial | Relatório em até 24h; CSV | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/8029599-entenda-os-relatorios-das-campanhas-de-sms) |
| WOC-032 | Disparo de SMS Flash | Doc. oficial | Sem links clicáveis; sem acento; Vivo recebe SMS padrão | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/8029618-como-fazer-disparo-de-sms-flash) |
| WOC-033 | Campanha de Mensagem de Voz | Doc. oficial | 30s = 1 crédito; só atendidas; até 15 min imediato | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8029136-como-funcionam-os-disparos-de-mensagens-de-voz) |
| WOC-034 | Relatórios de Mensagem de Voz | Doc. oficial | Relatório em até 24h; CSV | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8029331-entenda-os-relatorios-de-mensagens-de-voz) |
| WOC-035 | Créditos de campanhas (pacotes e quantidade personalizada) | Doc. oficial | Mínimo R$ 5,00; créditos não expiram; boleto até 3 dias | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15325706-compre-uma-quantidade-personalizada-de-creditos-em-campanhas) |
| WOC-036 | Higienização de base e pré-bloqueio de créditos | Doc. oficial | Duplicados e erros de formatação não cobrados | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8029136-como-funcionam-os-disparos-de-mensagens-de-voz) |
| WOC-037 | Estratégia combinada Voz + SMS + SMS Flash | Doc. oficial | Sem orquestração automática documentada | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/8135750-saiba-mais-sobre-as-campanhas-de-mensagem-de-voz-sms-e-sms-flash) |

## CRM e indicadores

Fichas completas em [05-crm-e-indicadores.md](anexos/notas-por-modulo/05-crm-e-indicadores.md).

| ID | Funcionalidade | Status | Plano ou restrição | Complexidade | Confiança | Fonte |
|---|---|---|---|---|---|---|
| CRM-001 | Central de Modelos de etapas e atividades | Doc. oficial | Plano não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10362123-como-funciona-a-central-de-modelos-da-clint) |
| CRM-002 | Criar modelo de etapas e atividades | Doc. oficial | Mínimo 2 etapas; modelos ilimitados | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10365143-como-criar-um-novo-modelo-de-etapas-e-atividades-na-central-de-modelos) |
| CRM-003 | Editar modelo na Central | Doc. oficial | Exclusão de negócios irreversível; desfazer só última alteração | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10366168-como-editar-um-modelo-de-etapas-e-atividades) |
| CRM-004 | Editar modelo a partir da origem | Doc. oficial | Excluir negócios em uma origem exclui nas demais do mesmo modelo | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10366387-como-editar-um-modelo-de-etapas-e-atividades-a-partir-de-uma-origem) |
| CRM-005 | Trocar modelo da origem | Doc. oficial | Origem customizada perde estrutura se não salvar como modelo antes | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10369976-como-alterar-o-modelo-de-etapas-e-atividades-de-uma-origem) |
| CRM-006 | Compartilhar e importar modelo entre contas | Doc. oficial | Sincronização após importação não documentada | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10374984-como-compartilhar-e-importar-um-modelo-de-etapas-e-atividades-da-clint) |
| CRM-007 | Atividades no negócio (modelo e customizadas) | Doc. oficial | Sem reordenação dentro do negócio | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10370330-como-funcionam-as-atividades-dentro-de-um-um-negocio) |
| CRM-008 | Criar origem (simples ou com modelo) | Doc. oficial | Permissão específica para criar com modelo (nome só em imagem) | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/13916097-como-criar-uma-nova-origem-de-negocios) |
| CRM-009 | Grupos (agrupadores) de origens | Doc. oficial | Toda origem precisa de grupo | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8113576-como-organizar-suas-origens) |
| CRM-010 | Arquivar e desarquivar origens e grupos | Doc. oficial | Origem arquivada com grupo só volta desarquivando o grupo | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8985468-como-arquivar-e-desarquivar-origens) |
| CRM-011 | Visão Única de Origens | Doc. oficial | Máximo 100 origens por Visualização | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10514043-como-funciona-a-visao-unica-de-origens) |
| CRM-012 | Aviso de etapa excluída com integração | Doc. oficial | Não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10383780-aviso-relacionado-a-exclusao-de-etapa-com-integracao) |
| CRM-013 | Pipeline da origem e card do negócio | Doc. oficial | VOIP depende de saldo | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/5764258-tour-pela-origem) |
| CRM-014 | Alerta visual de tempo na etapa | Doc. oficial | Crítico maior que Atenção; só visual | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15181526-como-configurar-alerta-visual-de-tempo-nas-etapas-de-negocios) |
| CRM-015 | Preview de Atendimento no card | Doc. oficial | Respeita permissão de chat | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/13868979-preview-de-atendimento-visualize-as-ultimas-mensagens-direto-no-card-do-negocio) |
| CRM-016 | Próximo negócio | Doc. oficial | Não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/13402079-como-funciona-a-navegacao-de-proximo-negocio-na-clint) |
| CRM-017 | Criar negócio manualmente | Doc. oficial | Não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/4886908-como-adicionar-negocios-manualmente-na-clint) |
| CRM-018 | Abas e atalhos do negócio | Doc. oficial | Agenda Google/Microsoft; VOIP com saldo | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9741298-como-funciona-um-negocio) |
| CRM-019 | Mover negócio de etapa ou origem | Doc. oficial | Campos obrigatórios podem bloquear | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/4891377-como-alterar-negocios-de-etapa-ou-de-origem) |
| CRM-020 | Status do negócio | Doc. oficial | Ganho pode ser restrito a admin | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/4891402-como-alterar-o-status-de-um-negocio) |
| CRM-021 | Motivos de perda | Doc. oficial | Não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/5599489-como-configurar-os-seus-motivos-de-perda) |
| CRM-022 | Campos obrigatórios por origem | Doc. oficial | Só texto, número e data; por origem | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/14659449-campos-obrigatorios-por-origem) |
| CRM-023 | Excluir negócio ou contato | Doc. oficial | Histórico preservado se contato voltar | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/4891422-como-excluir-um-negocio-ou-contato) |
| CRM-024 | Ações em massa em negócios | Doc. oficial | Permissão de ações em massa ou admin | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/5705212-como-realizar-acao-em-massa-nos-negocios) |
| CRM-025 | Notas | Doc. oficial | Editar/excluir só admin | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7967746-como-adicionar-notas-nos-negocios) |
| CRM-026 | Lembretes | Doc. oficial | Exige conexão Google ou Microsoft | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/5746309-como-criar-um-lembrete) |
| CRM-027 | Agendar reunião em outra agenda | Doc. oficial | Depende de acesso no Google | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/8194863-como-agendar-reuniao-em-outra-agenda) |
| CRM-028 | Atribuição de ganho automática | Doc. oficial | Ajustes de data/usuário do ganho só admin | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7970909-como-funciona-a-atribuicao-de-ganho-automatica-para-um-dono-de-negocio) |
| CRM-029 | Dono do negócio manual | Doc. oficial | Não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/4891374-como-adicionar-um-dono-ao-negocio) |
| CRM-030 | Regras de dono do negócio (macro) | Doc. oficial | Não vale para compras aprovadas e assinaturas ativas | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7897396-regras-de-dono-do-negocio) |
| CRM-031 | Distribuição de dono automática | Doc. oficial | Só admin; soma 100%; não vale para importação/manual | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8113895-distribuicao-de-dono-automatica) |
| CRM-032 | Distribuição manual em massa de dono | Doc. oficial | Depende de ação em massa | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9548970-acao-em-massa-de-dono-para-leads-ja-cadastrados-na-origem) |
| CRM-033 | Permissão de usuários por origem | Doc. oficial | Só admin define; lista vazia = sem restrição | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8114083-permissao-de-usuarios-por-origem) |
| CRM-034 | Notificações de negócio e mensagens | Doc. oficial | Por origem | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8114108-como-ativar-as-notificacoes-na-clint) |
| CRM-035 | Contato x negócio e múltiplos negócios | Doc. oficial | Sem trava nativa documentada | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11334931-por-que-um-contato-pode-ter-mais-de-um-negocio-em-andamento-na-clint) |
| CRM-036 | Módulo de Contatos | Doc. oficial | Não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/5945703-modulo-de-contatos-visao-geral) |
| CRM-037 | Criar e editar contato; negócio para contato existente | Doc. oficial | Não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/5949249-como-adicionar-um-contato-manualmente-na-clint) |
| CRM-038 | Alterar e-mail e organização | Doc. oficial | Substituição sobrescreve dados do contato | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/5679776-como-alterar-o-e-mail-do-contato) |
| CRM-039 | Alterar telefone com conversas existentes | Doc. oficial | Não documentado | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/9612709-como-alterar-o-telefone-do-contato) |
| CRM-040 | Filtros em contatos e negócios | Doc. oficial | Segmentos salvos não documentados | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/13162835-filtros-em-contatos) |
| CRM-041 | Filtro por origem e etapa em Contatos e Atendimento | Doc. oficial | Etapa exige origem selecionada | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10374326-como-utilizar-o-filtro-de-origens-e-etapas-no-modulo-de-contatos-e-atendimento) |
| CRM-042 | Ações em massa em contatos | Doc. oficial | Exportar só admin | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/5949255-como-realizar-acoes-em-massa-nos-contatos) |
| CRM-043 | Mescla de contatos | Doc. oficial | Destino de negócios não documentado | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6634184-como-fazer-a-mescla-de-contatos) |
| CRM-044 | Exportação de contatos e negócios | Doc. oficial | Contatos só admin | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6863713-como-fazer-exportacao-de-contatos) |
| CRM-045 | Importação de contatos CSV | Doc. oficial | Precisa Nome, Telefone ou Email | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8456934-como-importar-contatos-na-clint) |
| CRM-046 | Importar para atualizar negócios (procedimento) | Doc. oficial | Procedimento manual | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8601206-como-importar-contatos-para-atualizar-negocios) |
| CRM-047 | Limpar duplicados na origem (procedimento) | Doc. oficial | Processo manual e destrutivo | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9086391-como-limpar-dados-duplicados-na-origem) |
| CRM-048 | Tags | Doc. oficial | Excluir remove de todos os contatos | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6879867-como-gerenciar-tags) |
| CRM-049 | Tag automática via formulário | Doc. oficial | Depende de integração | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8047618-como-inserir-tag-em-contatos-de-acordo-com-o-preenchimento-do-seu-formulario) |
| CRM-050 | Anexos em contatos | Doc. oficial | 25MB por arquivo; 4 permissões | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/13123117-anexos-em-contatos) |
| CRM-051 | Campos e grupos de campos | Doc. oficial | Informações gerais obrigatórias | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9086188-como-ocultar-grupos-de-campos) |
| CRM-052 | Histórico e filtros do histórico | Doc. oficial | Não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/5998273-como-filtrar-no-historico) |
| CRM-053 | Negócios arquivados por checkout | Doc. oficial | Desarquivar só admin; artigo de 2023 | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/7142808-negocios-arquivados) |
| CRM-054 | Pontuação de contato via ActiveCampaign | Doc. oficial | Depende do plano do ActiveCampaign | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8036951-como-trabalhar-com-pontuacao-de-contato-no-activecampaing-integrado-com-a-clint) |
| CRM-055 | UTMs e rastreamento | Não verificada | Uso na Clint não documentado | baixa | baixa | [link](https://ajuda.clint.digital/pt-BR/articles/7943873-a-importancia-das-utms-e-do-rastreamento-de-leads) |
| CRM-056 | Indicadores legados (Negócios Ligações Atividades Funil) | Doc. oficial | Contabiliza por quem executou a ação; artigo de 2024 | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/5173348-como-acompanhar-meus-indicadores-pela-plataforma) |
| CRM-057 | Dashboards a partir de modelos | Doc. oficial | Módulo pode não estar disponível (acionar suporte) | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8380801-como-adicionar-um-dashboard-de-indicadores-na-clint) |
| CRM-058 | Indicador personalizado (construtor de charts) | Doc. oficial | Permissão; Pizza/Donut/Funil/KPI 1 indicador, Número 2 | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/17152245-como-criar-e-editar-um-indicador-personalizado) |
| CRM-059 | Editar chart, ações, legado e Aura | Doc. oficial | Permissão de criar charts | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12361575-como-editar-personalizar-um-indicador) |
| CRM-060 | Metas e projeções | Doc. oficial | Permissões listadas só em imagem; fórmula não documentada | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/13762374-como-acompanhar-metas-e-projecoes-nos-indicadores) |
| CRM-061 | Detalhes dos indicadores (drill-down) | Doc. oficial | Não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/14979547-como-visualizar-detalhes-dos-indicadores) |

## Integrações

Fichas completas em [06-integracoes.md](anexos/notas-por-modulo/06-integracoes.md).

| ID | Funcionalidade | Status | Plano ou restrição | Complexidade | Confiança | Fonte |
|---|---|---|---|---|---|---|
| INT-001 | Central de integrações e Nova integração | Doc. oficial | Lista de nativas só em imagem | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/13918694-como-fazer-uma-nova-integracao-na-clint) |
| INT-002 | Webhook de entrada (Receber Webhook) | Doc. oficial | Exige e-mail ou telefone; apenas POST documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook) |
| INT-003 | Mapeamento de campos e descoberta de payload | Doc. oficial | Nomes exatos e sensíveis a maiúsculas | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6864368-como-identificar-os-campos-que-sao-enviados-via-webhook-por-outras-ferramentas) |
| INT-004 | Atualização de etapa, status, dono e origem via webhook | Doc. oficial | Nome de etapa exato; dono por e-mail ou identificador | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7884105-como-configurar-um-webhook-da-clint-para-a-clint-para-atualizar-negocios) |
| INT-005 | Webhook de saída (Enviar Webhook) | Doc. oficial | Desativa após 3 falhas; pode exigir liberação pelo suporte | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook) |
| INT-006 | Webhook Clint para Clint | Doc. oficial | Status chega como Aberto entre origens | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7967281-como-criar-webhook-da-clint-para-a-clint-a-partir-de-um-gatilho) |
| INT-007 | Histórico de webhooks e reprocessamento | Doc. oficial | Retenção de 3 meses; só entrada | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/13452350-historico-de-webhooks-nas-integracoes-da-origem) |
| INT-008 | Investigar e reenviar webhooks no checkout | Doc. oficial | Evermart só via suporte | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9749496-como-investigar-e-reprocessar-o-webhook-na-eduzz) |
| INT-009 | Ferramentas de Checkout (nativa) | Doc. oficial | Admin ou produtor no checkout; cria agrupador | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6359355-hotmart-como-integrar-seu-checkout) |
| INT-010 | Regras de negócio dos eventos de checkout | Doc. oficial | Chave de ligação não documentada | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6560777-regras-de-negocios-integracoes-com-plataformas-de-checkout) |
| INT-011 | Configurações adicionais do agrupador | Doc. oficial | Sem usuários selecionados = sem restrição | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8052975-unificando-oportunidades-produtos-de-diferentes-plataformas-de-checkout-agrupados-com-eficiencia) |
| INT-012 | Vários checkouts no mesmo agrupador e origens de eventos | Doc. oficial | Acesso de administrador à API do checkout | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9992820-como-integrar-mais-de-um-checkout-no-mesmo-agrupador) |
| INT-013 | Importação retroativa de oportunidades | Doc. oficial | Documentada só para Hotmart | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/6359355-hotmart-como-integrar-seu-checkout) |
| INT-014 | Importação de dados antigos do checkout por planilha | Doc. oficial | Tag sem mapeamento substitui tags | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8792513-como-importar-dados-antigos-do-checkout) |
| INT-015 | Importação de negócios por CSV e migração de CRM | Doc. oficial | Regras de sobrescrita de organização | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9917138-como-transferir-seus-leads-da-kommo-para-a-clint) |
| INT-016 | Recuperação de carrinho com agente de IA no WhatsApp | Doc. oficial | Agente cobrado por consumo, teto diário e mensal; Pro 2 agentes, Max 4 | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/18938513-a-clint-e-um-crm-com-ia-que-recupera-carrinho-abandonado-pelo-whatsapp) |
| INT-017 | Google Sheets: distribuição, envio e recebimento via Make | Doc. oficial | Depende do Make; sem conector nativo | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8129645-como-receber-dados-de-uma-planilha-do-google-sheets-por-integracao-com-a-clint) |
| INT-018 | Formulários e captura de leads | Doc. oficial | Nomes exatos; token Typeform expira | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6495688-como-integrar-o-elementor-com-a-clint) |
| INT-019 | Agendamento (Calendly e YouCanBookMe) | Doc. oficial | Calendly Professional/Teams/Enterprise via Active | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8180022-como-integrar-o-youcanbookme-na-clint) |
| INT-020 | Ferramentas de automação de mensagens | Doc. oficial | Instagram via Manychat envia só nome e @ | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6622986-como-integrar-o-manychat-com-a-clint) |
| INT-021 | Zapier, Make, n8n e Pluga | Doc. oficial | Sem app oficial documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8637936-como-integrar-a-n8n-com-a-clint) |
| INT-022 | Plataformas de cursos e webinar | Doc. oficial | Usar só Atualizar após o primeiro webhook | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8557796-como-integrar-a-cademi-com-a-clint) |
| INT-023 | Gerar cobrança no Asaas por gatilho | Doc. oficial | Exige Pluga e campos documento/valor/vencimento | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8857756-asaas-enviando-gatilho-para-criar-uma-nova-cobranca) |
| INT-T01 | Hotmart | Doc. oficial | Webhook versão 2.0; Hottok | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6359355-hotmart-como-integrar-seu-checkout) |
| INT-T02 | Eduzz V2 | Doc. oficial | Produtor principal; novo token quebra integração | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/14785197-eduzz-como-integrar-seu-checkout) |
| INT-T03 | Eduzz V1 (legado) | Doc. oficial | Versão antiga | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/9190227-como-adicionar-um-produto-no-webhook-da-eduzz) |
| INT-T04 | Kiwify | Doc. oficial | não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6695097-kiwify-como-integrar-seu-checkout) |
| INT-T05 | Monetizze | Doc. oficial | não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6695158-monetizze-como-integrar-seu-checkout) |
| INT-T06 | Braip | Doc. oficial | não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6708076-braip-como-integrar-seu-checkout) |
| INT-T07 | Evermart | Doc. oficial | Reenvio só pelo suporte Evermart | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6708165-evermart-como-integrar-seu-checkout) |
| INT-T08 | Herospark | Doc. oficial | Um webhook por evento | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6752091-herospark-como-integrar-seu-checkout) |
| INT-T09 | Greenn | Doc. oficial | não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6928030-greenn-como-integrar-seu-checkout) |
| INT-T10 | TMB Educação | Doc. oficial | Três webhooks | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7845726-tmb-educacao-como-integrar-seu-checkout) |
| INT-T11 | GoExplosion | Doc. oficial | não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7861254-goexplosion-como-integrar-seu-checkout) |
| INT-T12 | Doppus | Doc. oficial | não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7947744-doppus-como-integrar-seu-checkout) |
| INT-T13 | Hubla (nativa) | Doc. oficial | Selecionar todos os V2 exceto abandono | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9511972-hubla-como-integrar-seu-checkout) |
| INT-T14 | Hubla (webhook) | Doc. oficial | Sem regras automáticas de checkout | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9336410-como-integrar-a-hubla-por-webhook-com-a-clint) |
| INT-T15 | Ticto | Doc. oficial | não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8685534-ticto-como-integrar-seu-checkout) |
| INT-T16 | PayT (nativa) | Doc. oficial | não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9297870-payt-como-integrar-seu-checkout) |
| INT-T17 | PayT (webhook V1) | Doc. oficial | Uma integração por evento | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8618630-como-integrar-a-payt-via-webhook-com-a-clint) |
| INT-T18 | XGrow | Doc. oficial | Não envia expiradas e assinaturas em atraso/canceladas | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9558316-xgrow-como-integrar-seu-checkout) |
| INT-T19 | Voomp | Doc. oficial | não documentado | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/8196010-voomp-como-integrar-seu-checkout) |
| INT-T20 | Digital Manager Guru | Doc. oficial | não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6545166-digital-manager-guru-como-integrar-seu-checkout) |
| INT-T21 | Stripe | Doc. oficial | Mapeamento depende do evento | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10508765-stripe-como-integrar-seu-checkout) |
| INT-T22 | PrincipiaPay | Doc. oficial | Admin; uma integração por evento | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10873185-principiapay-como-integrar-seu-checkout-via-webhook) |
| INT-T23 | Asaas via Pluga (recebimento) | Doc. oficial | Depende do Pluga | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8174683-asaas-como-integrar-seu-checkout-via-pluga) |
| INT-T24 | Asaas via Pluga (criar cobrança) | Doc. oficial | Depende do Pluga | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8857756-asaas-enviando-gatilho-para-criar-uma-nova-cobranca) |
| INT-T25 | Yampi | Doc. oficial | Origens criadas manualmente | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/8646605-yampi-como-integrar-seu-checkout) |
| INT-T26 | Edunext | Doc. oficial | Não envia eventos separados | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9043960-edunext-como-integrar-seu-checkout) |
| INT-T27 | BlitzPay | Doc. oficial | não documentado | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/7920643-blitzpay-como-integrar-seu-checkout) |
| INT-T28 | Lastlink | Doc. oficial | Origens criadas manualmente | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/9584670-como-integrar-a-lastlink-com-a-clint) |
| INT-T29 | WooCommerce | Doc. oficial | Segredo não preenchido | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9279648-como-integrar-o-woocommerce-com-a-clint) |
| INT-T30 | Facebook Lead Ads | Doc. oficial | Passos detalhados só em imagem | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6424907-como-integrar-o-facebook-leads-com-a-clint) |
| INT-T31 | Elementor | Doc. oficial | Nomes sensíveis a maiúsculas | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6495688-como-integrar-o-elementor-com-a-clint) |
| INT-T32 | Elementor com Make (qualificação) | Doc. oficial | Depende do Make | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9497160-como-integrar-formulario-elementor-qualificando-as-respostas-com-make) |
| INT-T33 | RD Station Marketing | Doc. oficial | não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6503038-como-integrar-a-rd-station-com-a-clint) |
| INT-T34 | GreatPages | Doc. oficial | não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6503449-como-integrar-o-greatpages-com-a-clint) |
| INT-T35 | Lead Lovers | Doc. oficial | não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6503488-como-integrar-o-lead-lovers-com-a-clint) |
| INT-T36 | Active Campaign | Doc. oficial | URL e chave de API | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6640061-como-integrar-o-active-campaign-com-a-clint) |
| INT-T37 | Typeform | Doc. oficial | Token pessoal expira | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6864251-como-integrar-o-typeform-com-a-clint) |
| INT-T38 | Respondi App | Doc. oficial | Pergunta sem ponto final | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7308711-como-integrar-o-respondi-app-com-a-clint) |
| INT-T39 | Yay Forms | Doc. oficial | não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8175246-como-integrar-a-yay-forms-com-a-clint) |
| INT-T40 | Quill Forms | Doc. oficial | não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9592348-como-integrar-o-quill-forms-com-a-clint) |
| INT-T41 | Forms.app | Doc. oficial | não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9691571-como-integrar-o-forms-app-com-a-clint) |
| INT-T42 | Google Forms via Make | Doc. oficial | Depende do Make | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10450911-como-integrar-o-google-forms-com-a-clint-via-make) |
| INT-T43 | Tally via Make | Doc. oficial | Depende do Make | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9320221-como-integrar-a-tally-via-make-com-a-clint) |
| INT-T44 | Mailchimp via Make | Doc. oficial | Depende do Make | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/9331522-como-integrar-o-mailchimp-via-make-com-a-clint) |
| INT-T45 | ClickSend via Make | Doc. oficial | Make aberto só em RUN ONCE | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/9527602-como-integrar-a-clicksend-via-make-com-a-clint) |
| INT-T46 | Builderall | Doc. oficial | não documentado | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/8500491-como-integrar-o-builderall-com-a-clint) |
| INT-T47 | Wix | Doc. oficial | não documentado | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/9441167-como-integrar-a-wix-com-a-clint) |
| INT-T48 | Brevo | Doc. oficial | não documentado | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/8933778-como-integrar-a-brevo-com-a-clint) |
| INT-T49 | Kommo (webhook) | Doc. oficial | Funil da Kommo não envia contato | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/9511855-como-integrar-a-komo-com-a-clint) |
| INT-T50 | Tintim | Doc. oficial | Uma URL por gatilho | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/9405773-como-integrar-a-tintim-com-a-clint) |
| INT-T51 | Manychat | Doc. oficial | Chave de API | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6622986-como-integrar-o-manychat-com-a-clint) |
| INT-T52 | BotConversa (atualizar) | Doc. oficial | Modo Teste para amostra | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10226433-como-integrar-a-clint-com-o-botconversa-para-atualizar-negocios) |
| INT-T53 | BotConversa (envio) | Doc. oficial | não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8106259-como-integrar-a-clint-com-o-botconversa-para-o-envio-de-mensagens) |
| INT-T54 | Digisac | Doc. oficial | não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6554568-como-integrar-o-digisac-com-a-clint) |
| INT-T55 | Typebot direto | Doc. oficial | não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6963112-como-integrar-o-typebot-com-a-clint) |
| INT-T56 | Typebot via Make | Doc. oficial | Depende do Make | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8269334-como-integrar-o-typebot-via-make-com-a-clint) |
| INT-T57 | Devzapp direto | Doc. oficial | Sem tag automática | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/7869112-como-integrar-o-devzapp-com-a-clint-para-criar-atualizar-negocios) |
| INT-T58 | Devzapp via Active | Doc. oficial | Requer Active Campaign | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/7884917-como-integrar-a-devzapp-com-a-clint-atraves-do-active-campaign) |
| INT-T59 | WATI | Doc. oficial | não documentado | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/9319821-como-integrar-o-wati-com-a-clint) |
| INT-T60 | NicoChat | Doc. oficial | não documentado | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/9497120-como-integrar-o-nicochat-com-a-clint) |
| INT-T61 | SellFlux | Doc. oficial | Cada gatilho reposiciona etapa | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8809351-como-integrar-o-sellflux-com-a-clint) |
| INT-T62 | Dispara Aí | Doc. oficial | não documentado | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/8500999-como-integrar-a-dispara-ai-com-a-clint) |
| INT-T63 | PlugLead | Doc. oficial | não documentado | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/9566554-como-integrar-a-pluglead-com-a-clint) |
| INT-T64 | Sendflow | Doc. oficial | não documentado | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/9518212-como-integrar-o-sendflow-com-a-clint) |
| INT-T65 | Calendly via Active Campaign | Doc. oficial | Calendly Professional/Teams/Enterprise | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7036703-como-integrar-o-calendly-com-a-clint-atraves-do-active-campaign) |
| INT-T66 | Calendly via Make | Doc. oficial | Evento tipo RODIZIO para distribuição | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/7908691-como-integrar-o-calendly-via-make-com-a-clint) |
| INT-T67 | YouCanBookMe | Doc. oficial | não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8180022-como-integrar-o-youcanbookme-na-clint) |
| INT-T68 | Cademí | Doc. oficial | Atualizar após o primeiro webhook | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8557796-como-integrar-a-cademi-com-a-clint) |
| INT-T69 | GoKursos | Doc. oficial | não documentado | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/8568653-como-utilizar-a-integracao-da-gokursos-para-acompanhar-a-jornada-do-seu-aluno) |
| INT-T70 | Nutror | Doc. oficial | Um webhook por gatilho de etapa | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8570588-como-integrar-a-nutror-com-a-clint) |
| INT-T71 | Hotwebinar | Doc. oficial | não documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10012104-como-integrar-o-hotwebinar-com-a-clint) |
| INT-T72 | Zapier | Doc. oficial | não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8653427-como-integrar-a-zapier-com-a-clint) |
| INT-T73 | n8n | Doc. oficial | Trocar URL de teste pela de produção | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8637936-como-integrar-a-n8n-com-a-clint) |

## Equipe, conta e planos

Fichas completas em [07-conta-equipe-e-planos.md](anexos/notas-por-modulo/07-conta-equipe-e-planos.md).

| ID | Funcionalidade | Status | Plano ou restrição | Complexidade | Confiança | Fonte |
|---|---|---|---|---|---|---|
| EQP-001 | Convite de novo usuário | Doc. oficial | Só admin; limite de assentos contratados | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/17152265-como-adicionar-um-novo-usuario-na-sua-conta-da-clint) |
| EQP-002 | Desativar e reativar assento | Doc. oficial | Assento adicional segue cobrado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/13337037-como-desativar-ou-ativar-novamente-um-assento-de-usuario-na-clint) |
| EQP-003 | Exclusão de usuário com repasse | Doc. oficial | Só admin | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8085509-como-excluir-usuarios) |
| EQP-004 | Tornar admin | Doc. oficial | Não documentado | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/6649347-como-adicionar-um-novo-administrador-na-sua-conta) |
| EQP-005 | Perfis Admin e usuário comum | Doc. oficial | Lista fixa de restrições ao comum | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8029650-diferenca-de-usuario-admin-e-usuario-comum-na-conta-clint) |
| EQP-006 | Permissões por blocos e grupos personalizados | Doc. oficial | Lista de chaves não documentada | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/9762670-permissoes-de-usuarios) |
| EQP-007 | Status de disponibilidade e painel Atendentes | Doc. oficial | Liberação gradual; painel só admin ou permissão | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/18336465-defina-sua-disponibilidade-e-veja-quem-esta-online-no-atendimento) |
| EQP-008 | Informações pessoais | Doc. oficial | Nenhuma | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8047120-como-editar-suas-informacoes-pessoais-na-clint) |
| EQP-009 | Login e segurança e foto de perfil | Doc. oficial | Um provedor por usuário; sem 2FA documentado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8047251-login-e-seguranca) |
| EQP-010 | Integração Google e domínio próprio | Doc. oficial | Nenhuma | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8047628-como-integrar-seu-gmail-com-a-clint) |
| EQP-011 | Integração Microsoft | Doc. oficial | Pode exigir aprovação do admin Microsoft | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15426494-como-integrar-sua-conta-microsoft-com-a-clint) |
| EQP-012 | Idioma | Doc. oficial | Padrão só admin | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10302034-como-alterar-o-idioma-na-clint) |
| EQP-013 | Moeda | Doc. oficial | Admin ou permissão; sem conversão ao trocar origem | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10305391-como-alterar-a-moeda-na-clint) |
| EQP-014 | Fuso horário | Doc. oficial | Ambíguo se é por usuário | baixa | média | [link](https://ajuda.clint.digital/pt-BR/articles/10593252-como-alterar-o-fuso-horario-da-sua-conta) |
| EQP-015 | Dados financeiros | Doc. oficial | Só admin; CNPJ e Razão Social travados | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8054808-dados-financeiros) |
| EQP-016 | Contratar usuários e dispositivos | Doc. oficial | Só usuário principal; pro rata; cartão | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8505119-como-contratar-mais-dispositivos-e-usuarios-dentro-da-clint) |
| EQP-017 | Extrato da conta | Doc. oficial | Área protegida para agências | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8698484-extrato-da-conta-acompanhe-todos-os-pagamentos-da-sua-conta-clint) |
| EQP-018 | Cartões de crédito | Doc. oficial | Padrão só com 2 ou mais cartões | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8981509-como-cadastrar-um-novo-cartao-e-torna-lo-padrao) |
| EQP-019 | Fatura expirada e códigos de erro | Doc. oficial | Pode bloquear a conta | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9541307-pagamento-de-fatura-expirada) |
| EQP-020 | Carteira Clint e cobrança em reais | Doc. oficial | Teto diário e mensal; Meta em dólar se pago fora | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/18493316-a-clint-cobra-em-reais-crm-com-whatsapp-sem-variacao-do-dolar) |
| EQP-021 | Planos e modelo de cobrança | Doc. oficial | Basic, Pro (3 usuários), Max (5), Elite (API) | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/8021667-o-que-e-a-clint) |
| EQP-022 | Teste grátis de 7 dias | Doc. oficial | 7 dias | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/18683498-a-clint-e-um-crm-com-ia-que-oferece-teste-gratis-sem-pedir-cartao-de-credito) |
| EQP-023 | API pública | Doc. oficial | Plano Elite; sem atividades; atendimento Beta | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11200658-como-funciona-a-api-da-clint) |
| EQP-024 | MCP da Clint | Doc. oficial | Plano Max; respeita permissões | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/18514631-a-clint-e-um-crm-com-ia-que-monta-o-funil-de-vendas-sozinho-ao-comecar-a-usar) |
| EQP-025 | Onboarding com Aura | Doc. oficial | 5 docs de 20 MB; áudio ou vídeo 10 min | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/18514631-a-clint-e-um-crm-com-ia-que-monta-o-funil-de-vendas-sozinho-ao-comecar-a-usar) |
| EQP-026 | Checklist de primeiros passos | Doc. oficial | Nenhuma | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9786604-de-os-primeiros-passos-na-clint) |
| EQP-027 | Gerenciamento de campos | Doc. oficial | Comum não exclui campos | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/4895454-gerenciamento-de-campos) |
| EQP-028 | Grupos de campos | Doc. oficial | Nenhuma | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/5106391-gerenciamento-de-grupo-de-campos) |
| EQP-029 | Importação de contatos e negócios | Doc. oficial | Só CSV | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/5077074-como-importar-negocios-na-clint) |
| EQP-030 | Decisões de duplicidade e disparo de automações | Doc. oficial | Chave de duplicidade não documentada | alta | média | [link](https://ajuda.clint.digital/pt-BR/articles/18683557-a-clint-e-um-crm-com-ia-que-migra-a-planilha-de-leads-sem-perder-o-historico) |
| EQP-031 | Campo DDI | Doc. oficial | DDI vazio assume 55 | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/15345418-campo-de-ddi-na-importacao-de-contatos-negocios-e-campanhas-de-whatsapp) |
| EQP-032 | Regras de organização na importação | Doc. oficial | Nome da Empresa obrigatório se mapear organização | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/5077074-como-importar-negocios-na-clint) |
| EQP-033 | Ligações VoIP | Doc. oficial | Créditos; até 3 s grátis; número não recebe | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/4886652-como-fazer-ligacoes) |
| EQP-034 | Conexão do Instagram | Doc. oficial | Ilimitado; recriar apaga conversas | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8619614-como-adicionar-o-instagram-na-plataforma-da-clint) |
| EQP-035 | Integração de checkout | Doc. oficial | Comum não configura | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9868293-como-integrar-o-seu-checkout) |
| EQP-036 | Registro de indicações de clientes | Doc. oficial | Template aprovado para mensagem tardia | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/18787527-a-clint-e-um-crm-com-automacao-comercial-para-empresas-que-vendem-por-indicacao-e-whatsapp) |
| EQP-037 | Suporte, Mastermind e treinamentos | Doc. oficial | Chat seg-sex 8h-20h, sáb 9h-18h; varia por plano | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/8022577-como-voce-pode-contatar-nosso-time-de-suporte-ao-cliente) |
| EQP-038 | Versão responsiva e app móvel | Doc. oficial | Nenhuma | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/9903567-como-funciona-a-versao-responsiva-da-clint) |
| EQP-039 | Extensão Chrome | Não verificada | Só Chrome | média | baixa | [link](https://ajuda.clint.digital/pt-BR/articles/11101400-como-instalar-a-extensao-da-clint-no-google-chrome) |
| EQP-040 | DNS Starlink, cache e cookies | Doc. oficial | Nenhuma | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/10374200-como-alterar-o-dns-para-usar-a-starlink-e-garantir-o-funcionamento-da-clint) |
| EQP-041 | Central de Clientes | Doc. oficial | Só parceiros; áreas sensíveis protegidas | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/18700179-a-clint-e-um-crm-com-ia-para-agencias-e-consultorias-gerenciarem-leads-de-varios-clientes) |
| EQP-042 | Níveis do programa de parceiros | Doc. oficial | Até 30% no 1º ano; CNPJ ou MEI | alta | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11419153-programa-de-parceiros-de-crm-com-ia-da-clint-como-funciona) |
| EQP-043 | Certificação de parceiro | Doc. oficial | 9 requisitos; análise 2 dias úteis; cliente em 30 dias | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12499050-a-clint-e-um-crm-com-ia-que-a-agencia-implanta-nos-clientes-e-cobra-pelo-proprio-servico) |
| EQP-044 | Links de indicação com divisão | Doc. oficial | 10% total; modelo descontinuado | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11425874-como-gerar-um-link-de-indicacao-na-area-de-parceiros-da-clint) |
| EQP-045 | Faixas e créditos | Doc. oficial | Descontinuado; R$ 25 mil a R$ 300 mil | média | média | [link](https://ajuda.clint.digital/pt-BR/articles/11426221-como-funcionam-as-faixas-e-o-sistema-de-creditos-do-programa-de-parceiros-da-clint) |
| EQP-046 | Dashboard de parceiros | Doc. oficial | Liberação 90 dias após pagamento | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11426553-como-funcionam-os-indicadores-do-dashboard-de-parceiros-da-clint) |
| EQP-047 | Dados bancários e saque | Doc. oficial | NF obrigatória | média | alta | [link](https://ajuda.clint.digital/pt-BR/articles/11426634-como-alterar-os-dados-bancarios-e-realizar-saque-de-comissao-no-dashboard-de-parceiros) |
| EQP-048 | Edição de cadastro do parceiro | Doc. oficial | Nenhuma | baixa | alta | [link](https://ajuda.clint.digital/pt-BR/articles/12883526-como-editar-seus-dados-de-cadastro-no-programa-de-parceiros-da-clint) |

## API e site comercial

Fichas completas em [00-api-site-e-fontes-externas.md](anexos/notas-por-modulo/00-api-site-e-fontes-externas.md).

| ID | Funcionalidade | Status | Plano ou restrição | Complexidade | Confiança | Fonte |
|---|---|---|---|---|---|---|
| API-001 | Autenticação por token de conta com escopos | Doc. oficial | Escopos citados em operações v2; onde configurar escopos não documentado | média | alta | [link](https://clint-api.readme.io/llms.txt) |
| API-002 | Recusa ao mover negócio para origem onde o contato já tem negócio (409 deal_already_in_origin) | Doc. oficial | Negócio removido continua ocupando a vaga | média | alta | [link](https://clint-api.readme.io/reference/post_v1-deals-id) |
| API-003 | Telefone congelado após validação no WhatsApp e force_phone_update | Doc. oficial | Menos de 11 dígitos com DDI é recusado | média | alta | [link](https://clint-api.readme.io/reference/post_v1-deals-id) |
| API-004 | Mensagem agendada com cancelamento por resposta, janela ou template | Doc. oficial | Mínimo 5 min, máximo 90 dias; saldo verificado na criação e no envio | média | alta | [link](https://clint-api.readme.io/reference/post_v2-messages-scheduled) |
| API-005 | Janela de 24 horas sem fallback automático para template | Doc. oficial | 400 WINDOW_CLOSED | baixa | alta | [link](https://clint-api.readme.io/reference/post_v2-messages-template) |
| API-006 | Webhooks de saída para WhatsApp, SMS e voz, com HMAC em SMS, voz e mensagens recebidas (status do WhatsApp sem assinatura) | Doc. oficial | Uma URL por conta; sem eventos de CRM na referência | média | alta | [link](https://clint-api.readme.io/llms.txt) |
| API-007 | Orquestração de conversa entre apps parceiros (idle/owned) | Doc. oficial | 409 THREAD_NOT_OWNED; posse expira em 24 h | alta | alta | [link](https://clint-api.readme.io/reference/get_v2-chats-contact-contactid) |
| API-008 | Indicador digitando acionável por integração | Doc. oficial | Até 25 s; uma chamada a cada 10 s por chat | baixa | alta | [link](https://clint-api.readme.io/reference/post_v2-chats-id-typing) |
| API-009 | Histórico do negócio com resumo pronto em português | Doc. oficial | Inclui eventos de integração | média | alta | [link](https://clint-api.readme.io/llms.txt) |
| API-010 | Dashboards e gráficos executáveis pela API | Doc. oficial | 10 gráficos por página; feature por conta | média | alta | [link](https://clint-api.readme.io/llms.txt) |
| SITE-001 | Planos BASIC, PRO e MAX com créditos Aura e agentes por plano | Doc. oficial (texto promocional) | Página de 24/11/2026; preços não aparecem na versão .md | baixa | média | [link](https://www.useclint.com/planos) |
| SITE-002 | Aura como copilota que cria funil, cadência, automação e agentes | Doc. oficial (texto promocional) | "Você aprova antes de colocar em ação" | alta | média | [link](https://www.useclint.com/clint-ia) |
| SITE-003 | 14 agentes prontos por função | Doc. oficial (texto promocional) | Estatísticas de resultado sem metodologia | alta | média | [link](https://www.useclint.com/agentes-ia-whatsapp-instagram) |
| SITE-004 | Integrações com ERPs e Google Calendar bidirecional | Não verificada | Sem artigo de ajuda; sugere projeto sob demanda | alta | baixa | [link](https://www.useclint.com/integracoes) |
