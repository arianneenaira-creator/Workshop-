# 03. Engenharia reversa das automações

Investigação funcional do motor de automações da Clint CRM, para servir de referência ao Studio Gestão. Coleta encerrada em 13/12/2026. Nenhum teste foi feito em conta da Clint: tudo o que está aqui vem da central de ajuda, da referência pública da API, do site comercial e das capturas de tela publicadas nos próprios artigos.

Fontes principais: notas de módulo `anexos/notas-por-modulo/01-automacoes.md` (seções A, B, C, D e F), seção 6 de `00-api-site-e-fontes-externas.md`, e os trechos sobre automação em `02-inteligencia-artificial.md`, `03-whatsapp-oficial-e-campanhas.md` e `06-integracoes.md`. Os pontos duvidosos foram conferidos no texto original dos artigos.

---

## 1. Como ler este documento

### 1.1 Legenda de classificação

Cada afirmação sobre a Clint traz uma etiqueta e a URL de onde saiu.

| Etiqueta | Classificação | Quando uso |
|---|---|---|
| **DOC** | Confirmada por documentação oficial | O artigo da central de ajuda ou a referência da API diz isso de forma explícita. |
| **DOC-P** | Confirmada por documentação oficial, em texto promocional | Artigos da central no formato "A Clint é um CRM com IA que...": falam em nome da Clint, mas sem passo a passo de tela, sem nome exato de botão. Valem como declaração do fabricante, não como manual. |
| **DEMO** | Confirmada por demonstração | Visto em captura de tela oficial publicada num artigo. Vale para a data da captura. |
| **INF** | Inferência técnica | Dedução minha a partir de peças documentadas. Nunca é fato sobre a arquitetura interna da Clint. |
| **NV** | Não verificada | Citada de passagem, sem detalhe, ou dependente de algo que não deu para abrir. |
| **NI** | Não identificada | Procurei e não encontrei em nenhuma fonte. |
| **PROMESSA** | Promessa comercial (equivale a Não verificada) | Afirmação que aparece só no site comercial useclint.com, sem artigo de ajuda ou API que a sustente. |

Os links aparecem como "art. NNNN", com o número do artigo da central de ajuda. Datas entre parênteses são a data de atualização informada pela central.

### 1.2 Ressalvas que valem para o documento inteiro

**Nova versão da plataforma.** A Clint lançou uma nova versão (app.useclint.com, menu lateral) e a versão anterior (app.clint.digital, menu no topo) deixou de funcionar em 02/11/2026 (DOC, [art. 17604347](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint)). Muitos artigos de automação ainda mandam abrir "Automações no menu superior" ou "menu superior > Mais", que é o caminho da versão anterior. Os nomes de blocos e regras tendem a continuar valendo, já que as automações foram mantidas na migração ("Canais, checkouts, webhooks, chaves de API e automações continuam ativos", DOC, [art. 17604347](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint)), mas **qualquer caminho de menu citado aqui pode estar desatualizado**.

**O que mudou nas automações com a nova versão** (DOC, [art. 17604347](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint)): gatilho de mensagem recebida que escolhe entre todas as mensagens ou só a primeira; criação de tags direto na condição; a Aura (IA da Clint) ao lado do editor para montar ou ajustar o fluxo conversando; Central de Notificações com categoria **Automação** e aviso quando uma automação é suspensa. Nenhum desses recursos tem passo a passo próprio.

**Datas de atualização.** Cerca de 40% dos artigos da central têm data de 16/09/2026 com segundos de diferença, sinal de republicação em lote. Data recente não prova que o conteúdo foi revisado. Exemplo concreto: o art. 11146305 tem data de 17/03/2026 e descreve uma versão bem mais antiga do construtor (só dois tipos de gatilho e uma única condição).

**Capturas de gatilhos.** A lista de gatilhos do painel vem de capturas oficiais do art. 12893406, atualizado em 02/03/2026 (DEMO, [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo)). Artigos posteriores citam gatilhos que não aparecem nessas capturas, o que indica que a lista cresceu depois de março.

**Nomes de planos.** Artigos antigos citam Starter, Growth e Elite; o site atual (24/11/2026) usa BASIC, PRO e MAX.

**Sem teste.** Não existe nesta etapa nenhuma afirmação "confirmada por teste". Os pontos que só uma conta de teste resolve estão na seção 7.

---

## 2. Visão geral do motor

### 2.1 Conceitos

**Fluxo (automação).** Um grafo visual montado no modo **Editor**, com nome próprio. Nasce como rascunho ao clicar em **Nova automação+**, dar nome e **Salvar** (DOC, [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint)). Cada conta vê a lista "LISTAGEM DE AUTOMAÇÕES DA SUA CONTA", com busca por nome e chave ON/OFF em cada linha (DEMO, captura no [art. 12844101](https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral)).

**Gatilho.** O evento que coloca um contato dentro do fluxo, configurado no bloco inicial **Iniciar quando...** com **+ Novo gatilho** (DOC, [art. 16074880](https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint)). Um fluxo pode ter vários gatilhos, combinados por **OU**: qualquer um deles inicia o fluxo (DOC, [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo)). O fluxo só inicia quando o evento acontece "exatamente conforme definido" (DOC, [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint)).

**Bloco (componente).** Tudo o que vem depois do gatilho. A paleta documentada tem: envio de WhatsApp Oficial, SMS/SMS Flash, Mensagem de Voz, Instagram, **Ações**, **Atrasos**, **Condições**, **Iniciar outra automação**, **Randomizador** e **Interações de conversa por IA** (DOC, [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint); [art. 16074880](https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint)).

**Versão publicada.** Enquanto o fluxo é editado, ele permanece como rascunho e as alterações não afetam a operação. **Publicar** ativa o fluxo e cada publicação gera uma nova versão registrada em histórico (DOC, [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint)).

**Contato dentro do fluxo.** Cada contato que entra fica preso à versão ativa no momento da entrada. Se uma condição for acrescentada depois que ele entrou, ou enquanto ele espera num atraso, ele não volta para reavaliar; a nova condição só vale para quem entrar depois da nova publicação (DOC, [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint); [art. 15460229](https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo)). A Clint não usa o termo "instância"; chamo assim por clareza (INF).

**Contratação.** Em 2025 o módulo era um adicional de R$ 299,00/mês, contratado só por Administrador, com 1 agente de IA incluso (DOC, [art. 12044652](https://ajuda.clint.digital/pt-BR/articles/12044652-como-contratar-o-modulo-de-automacoes-na-clint)). Em novembro de 2026 um artigo promocional diz que automações e agentes "já vêm no plano" (DOC-P, [art. 18621500](https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp)) e o site lista "10 automações" no plano BASIC (PROMESSA, [site, /planos](https://www.useclint.com/planos)). A política vigente precisa ser confirmada (seção 7). Para criar automação é preciso uma permissão de usuário cujo nome aparece só numa captura (NV, [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint)).

### 2.2 Ciclo de vida de uma automação

O diagrama junta o que está documentado sobre os estados do fluxo. As transições de saldo e de modelo removido vêm de artigos diferentes, que se contradizem em parte (seção 4.12 e seção 7).

```mermaid
stateDiagram-v2
    state "Rascunho (nunca publicada)" as Rascunho
    state "Publicada, versão N ativa" as Publicada
    state "Publicada com edição pendente (versão N segue valendo)" as Edicao
    state "Desativada pela chave ON/OFF" as Desativada
    state "Suspensa por saldo" as SuspSaldo
    state "Suspensa por modelo removido" as SuspModelo

    [*] --> Rascunho: Nova automação ou Duplicar (cópia)
    Rascunho --> Rascunho: Salvar
    Rascunho --> Publicada: Publicar gera a versão 1
    Publicada --> Edicao: editar blocos no Editor
    Edicao --> Publicada: Publicar gera a versão N+1
    Publicada --> Desativada: desligar na lista
    Desativada --> Publicada: religar na lista
    Publicada --> SuspSaldo: saldo zero ou negativo e bloco pago
    SuspSaldo --> Publicada: recarga, reativação automática ou nova publicação
    Publicada --> SuspModelo: modelo excluído com Excluir e Suspender
    SuspModelo --> Publicada: revisão e reativação manual
```

| Transição | Classificação | Fonte |
|---|---|---|
| Rascunho, Salvar, Publicar, nova versão a cada publicação, histórico de versões | DOC | [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint) |
| Edição sem efeito até nova publicação; quem já entrou segue a versão antiga | DOC | [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint), [art. 15460229](https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo) |
| Duplicar cria cópia em rascunho com o nome original + "(Cópia)"; a cópia só roda depois de publicada | DOC | [art. 13826669](https://ajuda.clint.digital/pt-BR/articles/13826669-como-duplicar-uma-automacao-ja-existente) |
| Ativar e desativar com 1 clique na página inicial do módulo | DOC | [art. 12844101](https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral) |
| O que acontece com contatos em andamento quando o fluxo é desativado | NV | [art. 12844101](https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral) |
| Suspensão por saldo zero ou negativo, com tag e ícone na lista e ícone no bloco causador | DOC | [art. 12884043](https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo), [art. 12578508](https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e) |
| Reativação automática ao voltar ao saldo positivo | DOC | [art. 12884043](https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo) |
| Para fluxos que enviam modelos de WhatsApp: "é só publicá-las novamente" depois de recarregar | DOC | [art. 17234890](https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas) |
| Remover modelo usado em automação: pop-up lista os fluxos e **Excluir e Suspender** suspende na hora; reativação manual | DOC (artigo de 2025, pode ter mudado) | [art. 12885024](https://ajuda.clint.digital/pt-BR/articles/12885024-como-remover-um-modelo-de-mensagem-de-whatsapp-oficial-na-clint) |
| Aviso de suspensão na Central de Notificações (nova versão) | DOC | [art. 17604347](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint) |
| Restaurar versão anterior ou comparar versões | NI | [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint) |

### 2.3 Um contato dentro do fluxo

Este segundo diagrama mostra o percurso de um contato. A estrutura geral é inferência minha; cada transição rotulada tem fonte na tabela de regras da seção 4.

```mermaid
stateDiagram-v2
    state "Entrou pelo gatilho, versão fixada" as Entrou
    state "Executando blocos" as Executando
    state "Aguardando" as Aguardando
    state "Interrompido" as Interrompido
    state "Concluído" as Concluido

    [*] --> Entrou
    Entrou --> Executando
    Executando --> Aguardando: atraso, prazo de resposta, reenvio em 24h, espera da IA
    Aguardando --> Executando: prazo vencido, resposta ou data atingida
    Executando --> Concluido: último bloco do ramo
    Executando --> Interrompido: atraso por campo configurado para interromper
    Aguardando --> Interrompido: suspensão manual ou automática de 30 min
    Aguardando --> Interrompido: outro fluxo de IA iniciado no mesmo dispositivo
    Interrompido --> Entrou: só se o gatilho disparar de novo
    Concluido --> [*]
```

---

## 3. Catálogo completo

### 3.1 Gatilhos

| Família | Gatilho (rótulo da tela) | Parâmetros e regra | Classificação | Fonte |
|---|---|---|---|---|
| Negócios | **Negócio criado** | Origem e etapa específicas ("em uma determinada origem e etapa") | DOC e DEMO | [art. 11146305](https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint), [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo) |
| Negócios | **Negócio mudou de etapa** / **Negócio entrou na etapa** | O texto do artigo antigo diz "mudou de etapa", com origem; a captura de março de 2026 mostra "Negócio entrou na etapa (de uma determinada origem)". Se são o mesmo gatilho renomeado ou dois gatilhos distintos não está claro | DOC e DEMO; equivalência NV | [art. 11146305](https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint), [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo) |
| Negócios | **Negócio atualizou o status** | Status aberto, ganho ou perdido, por origem | DOC e DEMO | [art. 11146305](https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint), [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo) |
| Negócios | **Dono do negócio** | "Teve o dono alterado em uma determinada origem". Só aparece na captura, sem texto explicativo | DEMO | [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo) |
| Negócios | **Tempo na etapa** | Origem obrigatória (uma ou mais); etapas opcionais (vazio = todas da origem); tempo em minutos, horas ou dias. Só vale para negócios que entram na etapa depois que o gatilho foi adicionado | DOC | [art. 15345388](https://ajuda.clint.digital/pt-BR/articles/15345388-como-usar-gatilho-de-tempo-na-etapa) |
| WhatsApp | **Contato envia uma mensagem** | Comparadores **É**, **Contém**, **Contém palavra inteira**, **Começa com**, **Não contém** + palavra. Na nova versão, escolha entre todas as mensagens ou só a primeira | DOC e DEMO | [art. 11146305](https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint), [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo), [art. 17604347](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint) |
| WhatsApp | **Clique em anúncio para WhatsApp** (CTWA) | Exige conta do Facebook conectada. Janela: a empresa tem até 24h para responder e abrir a janela de 72h; dentro dela, se o contato não responder em 24h, só templates (gratuitos); depois de 72h, só templates aprovados | DOC | [art. 14998038](https://ajuda.clint.digital/pt-BR/articles/14998038-como-usar-gatilho-de-click-to-whatsapp) |
| WhatsApp e Instagram | Contato fica sem responder (nome na tela não informado) | Espera de 1 minuto a 30 dias; escolhe-se de quem conta a última mensagem (atendente, agente de IA, automação ou campanha); uma vez ou repetido; contagem pode pausar fora do horário de atendimento; só sai para quem continua sem responder | DOC-P; rótulo NV | [art. 18621500](https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp) |
| Instagram | **Contato envia uma mensagem** | Aba **Mensagem** com os cinco comparadores e opção de ignorar maiúsculas; aba **Dispositivo de envio** com a conta monitorada | DOC | [art. 16074880](https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint) |
| Instagram | **Alguém comenta em um post** | Mesmos comparadores. Filtro por post específico não documentado | DOC; filtro NV | [art. 16074880](https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint) |
| Instagram | **Alguém marca a conta em um story** | Sem filtro de mensagem: dispara em toda menção | DOC | [art. 16074880](https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint) |
| Instagram | **Alguém responde a um story** | Mesmos comparadores | DOC | [art. 16074880](https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint) |
| Campo | **Campo** > **Valor do campo foi alterado** | Campos de negócio ou de contato; dispara quando o valor muda e a comparação é verdadeira. Comparadores citados: "é maior que", "é igual a", "entre outros" | DOC; lista completa NV | [art. 14978921](https://ajuda.clint.digital/pt-BR/articles/14978921-como-usar-o-gatilho-de-campos-em-automacoes) |
| Data | **Gatilho baseado em data** | Campo de data do contato ou do negócio; offset em minutos, horas ou dias antes ou depois, ou **no dia**; janela de execução (dias da semana e horário); **repetição anual** opcional. Detalhes na seção 3.5 | DOC | [art. 15436623](https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data) |
| Contatos | **Tag adicionada** | O exemplo do artigo é "Tag 'Lead quente' foi adicionada" | DEMO e DOC | [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo) |
| Contatos | **Tag removida** | Só na captura | DEMO | [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo) |
| Contatos | Contato criado | Citado como exemplo de uso de condição | DOC (de passagem) | [art. 15502817](https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio) |
| Contatos | Contato entrou em uma lista | Citado como exemplo de uso de condição | DOC (de passagem) | [art. 15502817](https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio) |
| Atividades | Categoria do painel | Aparece em cinza claro em duas capturas e ausente numa terceira; nenhum gatilho interno visível | DEMO (categoria); gatilhos NI | [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo) |
| Campanha | Categoria do painel | Mesma situação da categoria Atividades | DEMO (categoria); gatilhos NI | [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo) |
| Campanha | Entrada via campanha com tipo de envio **Fluxo de automação** | Cada contato que recebe a campanha entra no fluxo; a campanha pode ser enviada agora ou agendada | DOC | [art. 15961131](https://ajuda.clint.digital/pt-BR/articles/15961131-como-criar-um-fluxo-de-automacao-em-campanhas-de-whatsapp) |
| Site comercial | "Negócio criado", "Lead novo entra", "Card muda de etapa", "3 dias sem resposta", "Reunião marcada", "Campanha respondida" | Lista de exemplos da página de automações. "Reunião marcada" e "Campanha respondida" não têm artigo de ajuda | PROMESSA | [site, /automacoes](https://www.useclint.com/automacoes) |

Gatilhos procurados e **não identificados** em nenhuma fonte (NI): agenda fixa recorrente ("toda segunda às 9h"); atividade concluída; no-show marcado; webhook de entrada que inicia uma automação diretamente; endpoint da API pública para iniciar ou consultar automações (a referência tem 90 operações em 21 grupos e nenhum grupo de automações, [referência da API](https://clint-api.readme.io/llms.txt)). Um webhook de entrada pode criar ou atualizar um negócio, o que por sua vez dispararia **Negócio criado** ou um gatilho de etapa (INF, [art. 6495685](https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook)).

### 3.2 Condições e operadores lógicos

**Condições**

| Condição | Opções literais | Observações | Classificação | Fonte |
|---|---|---|---|---|
| **Tag** | **Contém**, **Não contém**, **Sem tag no contato** | Artigo antigo fala em tag do negócio e diz que condição falsa "cessa" o fluxo; artigo de 2026 fala em tag do contato | DOC; alvo (contato ou negócio) contraditório | [art. 14047895](https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos), [art. 11146305](https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint) |
| **Campo** | Origem do campo: **Contatos**, **Empresas**, **Negócios**. Operadores: **Contém**, **Não contém**, **Igual**, **Diferente**, **Está vazio**, **Não está vazio** | Campos padrão ou personalizados. Não há operador numérico ou de data (maior, menor, antes, depois) | DOC; ausência de operador numérico NI | [art. 14047895](https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos) |
| **Negócio** | **Dono do negócio**, **Origem**, **Etapa**, **Status**, **Data de criação**, **Tempo na etapa** | Caminho: aba lateral **Condições** > **Negócio** > condição > **Confirmar** > novo grupo ou **Salvar**. Operadores de cada condição e qual negócio é avaliado quando o contato tem vários não são documentados | DOC; operadores NV | [art. 15182869](https://ajuda.clint.digital/pt-BR/articles/15182869-como-usar-a-condicao-de-negocio-em-automacoes) |
| **Possui negócio** / **Não possui negócio** | Possui = pelo menos 1 negócio aberto, ganho ou perdido, em qualquer pipeline | Sem filtro de pipeline ou status. O negócio que disparou a automação entra na conta, então em fluxos iniciados por negócio a condição tende a ser sempre verdadeira; o uso natural é com gatilhos de contato | DOC | [art. 15502817](https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio) |
| **Horário atual** | Tipo **Horário do dia** (HH:mm, repete todo dia, com filtro **Dias**) ou **Data específica** (DD/MM/AAAA HH:mm). Operadores **Após**, **Anterior**, **Entre** (de/para) | Fuso por condição, padrão = fuso da conta exibido como "(UTC−03:00)"; recomendação de formato IANA (America/Sao_Paulo). Dia não marcado = falso. Não lê nenhum dado do contato. Feriados não documentados | DOC; feriados NI | [art. 15607272](https://ajuda.clint.digital/pt-BR/articles/15607272-condicao-por-horario-atual-nas-automacoes) |
| Criação de tag dentro da condição | Nova versão | Sem passo a passo | DOC | [art. 17604347](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint) |
| "CONDIÇÃO Lead respondeu? Sim/Não" | Ilustração do site | Na documentação, o equivalente é o caminho **Se o contato não responder** do nó de WhatsApp (seção 3.4) | PROMESSA | [site, /automacoes](https://www.useclint.com/automacoes) |

O art. 14047895 (12/03/2026) diz que só existem dois tipos de condição, tag e campo. Os artigos de condição de negócio (19/05/2026), Possui negócio (15/06/2026) e Horário atual (23/06/2026) são posteriores: a lista cresceu, não há contradição de fundo.

**Operadores lógicos**

| Onde | Operador | Classificação | Fonte |
|---|---|---|---|
| Entre gatilhos do mesmo fluxo | **OU**: qualquer gatilho inicia o fluxo. Não existe E entre gatilhos documentado | DOC; ausência de E NI | [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo) |
| Dentro de um bloco de condição | **Corresponder a todas as condições** (E) ou **Corresponder a qualquer condição** (OU) | DOC | [art. 14047895](https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos) |
| Entre grupos de condições | Dá para criar mais de um grupo; operadores **E** / **OU** citados ao combinar Possui negócio com outras condições. Semântica exata entre grupos não explicada | DOC; semântica NV | [art. 15182869](https://ajuda.clint.digital/pt-BR/articles/15182869-como-usar-a-condicao-de-negocio-em-automacoes), [art. 15502817](https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio) |
| Texto de mensagem (gatilhos de WhatsApp e Instagram) | **É**, **Contém**, **Contém palavra inteira**, **Começa com**, **Não contém**; no Instagram, opção de não diferenciar maiúsculas | DOC | [art. 11146305](https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint), [art. 16074880](https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint) |
| Gatilho de campo | "é maior que", "é igual a" e outros | DOC; lista NV | [art. 14978921](https://ajuda.clint.digital/pt-BR/articles/14978921-como-usar-o-gatilho-de-campos-em-automacoes) |
| Horário | **Após**, **Anterior**, **Entre** | DOC | [art. 15607272](https://ajuda.clint.digital/pt-BR/articles/15607272-condicao-por-horario-atual-nas-automacoes) |
| Saída da condição | Ramos **Sim** e **Não** (citados no artigo de Horário atual) | DOC | [art. 15607272](https://ajuda.clint.digital/pt-BR/articles/15607272-condicao-por-horario-atual-nas-automacoes) |

### 3.3 Ações

**Ações de CRM, atendimento e integração**

| Grupo | Ação (rótulo) | Configuração | Regras documentadas | Classificação | Fonte |
|---|---|---|---|---|---|
| Dados do contato | **Adicionar tag** | Modal à esquerda > tag > **Salvar** | O texto diz aplicar "aos contatos" e depois "aos negócios". Não existe ação de remover tag documentada | DOC; remover tag NI | [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer) |
| Atendimento | **Mudar setor e atendente** (antes **Atribuir atendente**) | Setor obrigatório, atendente opcional e do setor | Definir atendente abre o atendimento automaticamente; sem atendente, muda só o setor. Rodízio não documentado | DOC; rodízio NI na ajuda | [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer) |
| Atendimento | **Mudar status do atendimento** | **Aberto**, **Em espera**, **Encerrado** | Vale para o atendimento mais recente do contato, em qualquer canal; Encerrado grava a data de encerramento; aparece no histórico do atendimento como evento do sistema; sem atendimento, não faz nada e o fluxo segue | DOC | [art. 16110916](https://ajuda.clint.digital/pt-BR/articles/16110916-como-mudar-o-status-do-atendimento-em-fluxos-de-automacao) |
| Integrações | **Enviar webhook** | **Criar integração** > nome > método **POST** > mapeamento de campos > **Salvar** | Só POST documentado nesta ação. Payload, cabeçalhos, autenticação, timeout e retentativas não documentados | DOC; detalhes NV | [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer) |
| Integrações | **Enviar conversão para Meta Ads** | **Evento**; **Selecione o negócio**; **Origem do valor** (Valor do negócio, Campo personalizado numérico, Valor fixo) | Só funciona para contatos que vieram de anúncio CTWA; sem telefone não envia; sem negócio associado envia sem valor; moeda de Configurações > Moeda; todo envio, com sucesso ou erro, fica no histórico da automação. Eventos na tabela abaixo | DOC | [art. 15263583](https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint) |
| CRM | **Salvar campos** | **Definir campo** > campo > valor | Valor fixo: todo contato que passa recebe o mesmo valor | DOC | [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer) |
| CRM | **Mover para etapa** | Etapa + seletor de negócio | Seletor serve para contato com mais de um negócio | DOC | [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer) |
| CRM | **Mover para origem** | Origem destino + etapa opcional | Qual negócio é movido quando há vários não é dito | DOC; escolha do negócio NV | [art. 14978681](https://ajuda.clint.digital/pt-BR/articles/14978681-como-mover-contatos-de-origem-em-automacoes) |
| CRM | **Criar negócio** | **Selecionar origem e etapa** | Artigo de 2025: cria novo e não atualiza existente. Artigo de 2026: se já houver negócio vinculado, ele é apenas atualizado. A API recusa dois negócios do mesmo contato na mesma origem ao mover (409 `deal_already_in_origin`) | DOC, contraditório | [art. 11672609](https://ajuda.clint.digital/pt-BR/articles/11672609-boas-praticas-em-automacoes), [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer), [API `post_v1-deals-id`](https://clint-api.readme.io/reference/post_v1-deals-id) |
| CRM | **Definir status do negócio** | **Selecionar status** (aberto, ganho, perdido) + seletor de negócio | Motivo de perda por automação não documentado | DOC; motivo NV | [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer) |
| Fluxo | **Iniciar outra automação** | Componente listado | Em campanhas, serve para reaproveitar uma automação já configurada. Passagem de contexto e o que acontece com o fluxo de origem não documentados | DOC; comportamento NV | [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint), [art. 15961131](https://ajuda.clint.digital/pt-BR/articles/15961131-como-criar-um-fluxo-de-automacao-em-campanhas-de-whatsapp) |
| Fluxo | **Randomizador** | Componente listado | Nada além do nome. Divisão percentual para teste A/B é suposição | DOC (nome); comportamento NV | [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint) |

**Seletor de negócio** (usado em Mover para etapa, Definir status e Enviar conversão): **Negócio referente à automação**, **Negócio mais recente**, **Primeiro negócio**, **Negócio com última atualização** (DOC, [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer), [art. 15263583](https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint)).

**Eventos de conversão para a Meta** (DOC, [art. 15263583](https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint))

| Grupo | Eventos | Aceita valor |
|---|---|---|
| Conversão | Purchase, LeadSubmitted, QualifiedLead, InitiateCheckout, AddToCart, ViewContent | Purchase, InitiateCheckout, AddToCart |
| Pedidos | OrderCreated, OrderShipped, OrderDelivered, OrderCanceled, OrderReturned | OrderCreated, OrderShipped |
| Engajamento | CartAbandoned, RatingProvided, ReviewProvided | nenhum |

**Envios por canal (blocos de mensagem)**

| Bloco | Configuração | Regras | Classificação | Fonte |
|---|---|---|---|---|
| **WhatsApp Oficial** (nó "Envio de mensagem de WhatsApp") | Dispositivo; tipos de mensagem, incluindo **Lista de mensagem** com variáveis e emojis no cabeçalho e no rodapé | Caminhos de entregue, não entregue e **Se o contato não responder** (seção 4.7). Opção **Salvar dados** com prazo próprio de expiração. Cobrança por mensagem entregue. Outros tipos (texto, botões, mídia) não detalhados | DOC; tipos NV | [art. 14980054](https://ajuda.clint.digital/pt-BR/articles/14980054-como-adicionar-variaveis-e-emojis-em-mensagens-de-lista), [art. 16107937](https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp), [art. 17234890](https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas) |
| **SMS/SMS Flash** | Tipo **SMS** ou **SMS Flash** + texto com variáveis | Limite de 1060 caracteres (SMS) e 160 (SMS Flash); cada envio cobrado | DOC; valor 1060 suspeito (seção 7) | [art. 12770254](https://ajuda.clint.digital/pt-BR/articles/12770254-como-incluir-envio-de-sms-sms-flash-em-fluxos-de-automacao) |
| **Mensagem de Voz** | **Anexe um áudio** (mp3, mínimo 3 s) > **Configurações de Envio** > **Período de Envio** ou **Não limitar período** | R$ 0,15 a cada 30 s de áudio. O que acontece fora do período (espera ou descarte) não é dito | DOC; fora do período NV | [art. 12771974](https://ajuda.clint.digital/pt-BR/articles/12771974-como-incluir-envio-de-mensagem-de-voz-em-fluxos-de-automacao), [art. 12745121](https://ajuda.clint.digital/pt-BR/articles/12745121-como-funciona-a-cobranca-do-disparo-de-mensagens-de-voz-em-automacoes) |
| **Instagram** | **Conta de Instagram** > conteúdo > **Salvar** | Janela de 24h do Instagram não mencionada | DOC; janela NV | [art. 16074880](https://ajuda.clint.digital/pt-BR/articles/16074880-como-usar-o-instagram-nas-automacoes-da-clint) |
| **Conversação** (IA) | Abre dois blocos: **Iniciar atendimento** (agente, conta da Meta, dispositivo de WhatsApp, mapeamento de campos, modelo de IA, tempo de resposta, criatividade, histórico das últimas 30 mensagens) e **Conversação** (prompt de até 5.000 caracteres, modelo **Fora da janela**, **Transição da Conversa** com "Sem resposta" obrigatória) | Conversação só funciona com Iniciar atendimento antes. Fora da janela de 24h a IA não escreve livremente, só envia o modelo escolhido. Artigo descreve a versão anterior | DOC (versão anterior) | [art. 12044946](https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao) |

**Ações citadas sem documentação de bloco**

| Ação | Onde aparece | Classificação | Fonte |
|---|---|---|---|
| "Criar atividades", "alterar responsáveis" | Frase de abertura do artigo de criação de fluxo, sem bloco correspondente | NV | [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint) |
| "Enviar notificação ao vendedor responsável" | Exemplo de uso da condição Possui negócio, sem bloco correspondente | NV | [art. 15502817](https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio) |
| "Criar tarefa", "Distribuir para o time", "vendedor da vez", "Notificar o gestor", "Enviar WhatsApp", "Mover o card", "Adicionar tag" | Página de automações do site | PROMESSA (as três últimas têm equivalente documentado) | [site, /automacoes](https://www.useclint.com/automacoes) |
| Remover tag, enviar e-mail, criar atividade, notificar usuário interno, gravar campo com valor dinâmico | Procurado em todos os artigos de automação | NI | [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer) |

**Saídas para sistemas externos: três mecanismos diferentes**

É fácil confundir. A Clint tem pelo menos três formas de mandar dados para fora, com regras distintas:

| Mecanismo | Onde se configura | Eventos | Método e regras | Classificação | Fonte |
|---|---|---|---|---|---|
| Ação **Enviar webhook** | Dentro do fluxo de automação | O ponto do fluxo onde o bloco está | POST; falhas não documentadas | DOC | [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer) |
| Integração **Enviar Webhook** da origem | Origem > Configurações > Integrações > **+Nova Integração** > **Webhook** > **Enviar Webhook** | "Negócio criado", "Negócio entrou na etapa", "Qualquer mudança de etapa", "Negócio mudou de status" | GET ou POST; Content-Type JSON; desativado depois de 3 falhas consecutivas; pode não aparecer na conta (pedir ao suporte) | DOC | [art. 6495685](https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook), [art. 8129107](https://ajuda.clint.digital/pt-BR/articles/8129107-como-atualizar-uma-planilha-do-google-sheets-enviando-dados-atraves-da-clint) |
| Webhooks da API v2 | `PUT /v2/webhooks` e `PUT /v2/webhooks/whatsapp` | Mensagens de WhatsApp (`sent`, `delivered`, `read`, `error`, `received`) e SMS/voz; nenhum evento de CRM | Uma URL por conta; assinatura HMAC no cabeçalho `X-Clint-Signature` para SMS, voz e `received`; os eventos de status do WhatsApp (`sent`, `delivered`, `read`, `error`) não são assinados, segundo a referência | DOC | [API `put_v2-webhooks`](https://clint-api.readme.io/reference/put_v2-webhooks), [API `put_v2-webhooks-whatsapp`](https://clint-api.readme.io/reference/put_v2-webhooks-whatsapp) |

### 3.4 Temporizadores e atrasos

| Recurso | Opções literais | Regras | Classificação | Fonte |
|---|---|---|---|---|
| **Atraso** > **Esperar um tempo** | Período fixo (ex.: 30 minutos) | Limite máximo não documentado | DOC; limite NI | [art. 15460229](https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo) |
| **Atraso** > **Até uma data fixa** | Mesma data e hora para todos | | DOC | [art. 15460229](https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo) |
| **Atraso** > **Até um campo de data** | **Campo de data** (data e hora do contato, negócio ou organização); **Momento do disparo**: **Na data exata**, **Antes da data**, **Depois da data**, em minutos, horas ou dias; **Janela de disparo** opcional (horários e dias da semana); **Comportamento em casos especiais** (campo sem data ou data já passada): pular o atraso e continuar, ou interromper o fluxo | A data é lida quando o contato chega ao atraso. Se a data mudar depois, "basta o contato entrar novamente no atraso" para substituir o agendamento anterior sem duplicar envios. Só campos do tipo data e hora aparecem. A janela é aplicada depois do cálculo de antes/depois. Quem já espera segue a versão em que entrou | DOC | [art. 15460229](https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo) |
| Prazo **Se o contato não responder** (nó de WhatsApp) | Valor numérico + **Minutos** ou **Horas** | Contado a partir da entrega; vale por passo; não pode ser usado junto com **Salvar dados** no mesmo passo; se a mensagem não for entregue, o prazo não começa | DOC; valor máximo NI | [art. 16107937](https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp) |
| Prazo de expiração do **Salvar dados** | Existe | Valor e funcionamento não documentados | DOC (existência); valor NV | [art. 16107937](https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp) |
| **Reenviar em 24h** | Padrão para bloqueio temporário da Meta | Uma única nova tentativa; mostra data e hora da tentativa; respeita regras e janelas de envio da conta | DOC | [art. 16107937](https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp) |
| Transição **Sem resposta** (IA) | Tempo limite em minutos, horas ou dias | Obrigatória no bloco Conversação | DOC (versão anterior) | [art. 12044946](https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao) |
| **Tempo de Resposta** (IA) | Intervalo que o agente espera antes de responder | Valores possíveis não documentados | DOC; valores NV | [art. 12044946](https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao) |
| Suspensão automática ao responder pelo chat | 30 minutos | Ver seção 4.4 | DOC | [art. 12070107](https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico) |
| **Período de Envio** (voz) | Horário limite ou **Não limitar período** | Texto do artigo tem lógica invertida (seção 7) | DOC | [art. 12771974](https://ajuda.clint.digital/pt-BR/articles/12771974-como-incluir-envio-de-mensagem-de-voz-em-fluxos-de-automacao) |
| Espera do follow-up por silêncio | 1 minuto a 30 dias | Repetição "a cada intervalo" enquanto o lead não responder; contagem pausável fora do horário | DOC-P | [art. 18621500](https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp) |
| "AGUARDAR 2 dias" | Ilustração do site | | PROMESSA | [site, /automacoes](https://www.useclint.com/automacoes) |

### 3.5 Agendamentos e gatilho por data com repetição anual

**Gatilho baseado em data, em detalhe** (DOC, [art. 15436623](https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data))

1. Abrir a automação > **Adicionar gatilho** > **Gatilho baseado em data**.
2. Escolher o **campo de data** do contato ou do negócio (vencimento, renovação ou qualquer campo personalizado do tipo data).
3. **Offset**: quantidade de minutos, horas ou dias antes ou depois da data, ou **no dia**.
4. **Janela de execução**: dias da semana e horário em que o disparo pode acontecer.
5. **Repetição anual** opcional (aniversários, renovações).
6. Salvar e publicar.

Regras do mesmo artigo:

- Ao publicar, a Clint agenda a execução "para todos os novos contatos e negócios preenchidos com a data do gatilho". Se registros que já tinham a data antes da publicação entram no agendamento, o texto não esclarece (NV).
- Editar e republicar **reconcilia** os agendamentos existentes, sem perder disparos pendentes.
- **Cada agendamento é identificado de forma única**, para que a mesma automação não dispare duas vezes para o mesmo registro.
- Quando o valor do campo muda no contato ou no negócio, o agendamento é **atualizado automaticamente** para a nova data.
- Campo vazio: nenhum agendamento para aquele registro.
- Data já passada, ou offset que cai antes do momento atual: não documentado (NV).

**Todos os mecanismos de agendamento encontrados**

| Mecanismo | Como agenda | Reação a mudança de data | Classificação | Fonte |
|---|---|---|---|---|
| Gatilho baseado em data | Por registro, a partir de um campo de data, com offset, janela e repetição anual | Atualiza sozinho quando o campo muda; reconcilia ao republicar | DOC | [art. 15436623](https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data) |
| Atraso até um campo de data | Por contato, lendo o campo na chegada ao atraso | Só substitui o agendamento se o contato entrar de novo no atraso | DOC | [art. 15460229](https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo) |
| Tempo na etapa | Por negócio, a partir da entrada na etapa | Só negócios que entram depois da criação do gatilho; o que acontece se sai e volta à etapa não é dito | DOC; saída e volta NV | [art. 15345388](https://ajuda.clint.digital/pt-BR/articles/15345388-como-usar-gatilho-de-tempo-na-etapa) |
| Campanha de WhatsApp com fluxo | Envio agora ou em data e hora escolhidas | Pela API: reagendar entre 5 minutos e 90 dias à frente; nada pode mudar a menos de 1 minuto do envio | DOC | [art. 15961131](https://ajuda.clint.digital/pt-BR/articles/15961131-como-criar-um-fluxo-de-automacao-em-campanhas-de-whatsapp), [API `patch_v2-campaigns-scheduled-id`](https://clint-api.readme.io/reference/patch_v2-campaigns-scheduled-id) |
| Mensagem agendada no chat | Modal com um modelo (sai se a janela estiver fechada) e uma mensagem personalizada (sai se estiver aberta); a escolha é feita na hora do envio | Cancelável pelo ícone de relógio no chat | DOC | [art. 11950700](https://ajuda.clint.digital/pt-BR/articles/11950700-como-fazer-agendamento-de-mensagem-com-modelos-do-whatsapp-oficial), [art. 12293892](https://ajuda.clint.digital/pt-BR/articles/12293892-como-fazer-um-agendamento-de-mensagem-de-modelos-do-whatsapp-oficial-pela-versao-mobile) |
| Mensagem agendada pela API | Template para um momento futuro (mínimo 5 minutos, máximo 90 dias, ISO 8601 com fuso); aparece na lista de agendamentos do app | Estados `SCHEDULED`, `NOT_SENT`, `EXPIRED`; motivos de não envio `WINDOW_CLOSED`, `TEMPLATE_UNAVAILABLE`, `CONTACT_REPLIED` (só os nomes; o significado de cada um não é descrito, e a leitura "o contato respondeu antes" é INF); saldo verificado na criação (402) e de novo no envio | DOC; significado dos motivos INF | [API `post_v2-messages-scheduled`](https://clint-api.readme.io/reference/post_v2-messages-scheduled), [API `get_v2-messages-scheduled`](https://clint-api.readme.io/reference/get_v2-messages-scheduled) |
| Mensagens agendadas sem saldo | | Canceladas se não houver saldo no momento do envio | DOC | [art. 17234890](https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas) |
| Agenda recorrente fixa ("toda segunda às 9h") | | | NI | |

Se `CONTACT_REPLIED` significar o que o nome sugere, a Clint tem um mecanismo nativo de "agendamento que não sai quando o contato responde", ao menos para mensagens agendadas (INF a partir do nome do motivo na API).

### 3.6 Variáveis e campos dinâmicos (nomes literais)

| Onde | Nome na tela | O que entra | Classificação | Fonte |
|---|---|---|---|---|
| SMS e SMS Flash | ícone **{ }** | Dados do contato e do negócio | DOC | [art. 12770254](https://ajuda.clint.digital/pt-BR/articles/12770254-como-incluir-envio-de-sms-sms-flash-em-fluxos-de-automacao) |
| **Lista de mensagem** do WhatsApp Oficial | ícone **{}** no cabeçalho e no rodapé | Ex.: nome do contato, valor do negócio. Só em listas do WhatsApp Oficial | DOC | [art. 14980054](https://ajuda.clint.digital/pt-BR/articles/14980054-como-adicionar-variaveis-e-emojis-em-mensagens-de-lista) |
| Modelos de mensagem (templates) | Variáveis `{{1}}`, `{{2}}` com exemplo; status **{} Variáveis pendentes**; **+ Mapear variável** > campo > **Salvar** | Modelo com variáveis só fica disponível depois do mapeamento. Botão de URL aceita variável no fim do link | DOC | [art. 15503467](https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta) |
| Templates pela API | Variáveis com fonte `field` ou `fixed` | | DOC | [referência da API](https://clint-api.readme.io/llms.txt) |
| Atividades (scripts) | **Adicionar variáveis** | Campos de **negócio**, **contato**, **organização** e **usuário**; só campos marcados em **gerenciar campos** viram variável | DOC | [art. 5120130](https://ajuda.clint.digital/pt-BR/articles/5120130-como-criar-alterar-e-utilizar-variaveis-nas-atividades) |
| Follow-up por silêncio | Sem rótulo | Nome do lead e assunto da última conversa | DOC-P | [art. 18621500](https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp) |
| Bloco de IA | **Mapeamento** > campo > **Adicionar** > **Descrição para o Agente de IA** | A IA preenche campos do CRM a partir da conversa, seguindo a descrição escrita pelo usuário | DOC (versão anterior) | [art. 12044946](https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao) |
| **Salvar campos** | **Definir campo** | Valor fixo, sem variável nem fórmula | DOC | [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer) |
| **Enviar conversão para Meta Ads** | **Origem do valor** | **Valor do negócio**, **Campo personalizado** numérico, **Valor fixo** | DOC | [art. 15263583](https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint) |
| Sintaxe da variável dentro do texto (chaves duplas, nome do campo) em SMS e listas | | Só aparece em captura | NV | [art. 12770254](https://ajuda.clint.digital/pt-BR/articles/12770254-como-incluir-envio-de-sms-sms-flash-em-fluxos-de-automacao) |
| Comportamento com variável de campo vazio | | | NI | |

---

## 4. Regras de execução

### 4.1 Critérios de entrada

| Regra | Classificação | Fonte |
|---|---|---|
| O fluxo precisa estar publicado; rascunho e cópia duplicada não executam | DOC | [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint), [art. 13826669](https://ajuda.clint.digital/pt-BR/articles/13826669-como-duplicar-uma-automacao-ja-existente) |
| Qualquer gatilho do fluxo inicia a execução (OU) | DOC | [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo) |
| O evento precisa ocorrer exatamente como configurado | DOC | [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint) |
| Tempo na etapa: só negócios que entram na etapa depois que o gatilho foi criado | DOC | [art. 15345388](https://ajuda.clint.digital/pt-BR/articles/15345388-como-usar-gatilho-de-tempo-na-etapa) |
| Gatilho baseado em data: só registros com o campo preenchido | DOC | [art. 15436623](https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data) |
| Contato na **lista de bloqueio** nunca recebe disparos de automação: o envio é ignorado e o motivo registrado; saída da lista sempre manual | DOC | [art. 16107937](https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp) |
| Contato com automações suspensas não recebe automações enquanto durar a suspensão | DOC | [art. 12070107](https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico) |
| Fluxo suspenso por saldo não executa blocos pagos | DOC | [art. 12884043](https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo) |

### 4.2 Critérios de saída

| Regra | Classificação | Fonte |
|---|---|---|
| Fim do ramo (último bloco) | INF | |
| Condição falsa encerra o fluxo (modelo antigo, condição de tag) | DOC, possivelmente superado pelos ramos Sim/Não | [art. 11146305](https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint) |
| Atraso por campo com "interromper o fluxo" para campo vazio ou data passada | DOC | [art. 15460229](https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo) |
| Suspensão manual ou automática: os fluxos ficam interrompidos definitivamente | DOC | [art. 12070107](https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico) |
| Mesmo contato em mais de um fluxo com o mesmo dispositivo (bloco de IA): o primeiro fluxo é encerrado e "estacionado" e a conversa segue só pelo último iniciado | DOC (versão anterior) | [art. 12044946](https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao) |

### 4.3 Ramificações

| Ponto de ramificação | Ramos | Classificação | Fonte |
|---|---|---|---|
| Condição | **Sim** e **Não** | DOC | [art. 15607272](https://ajuda.clint.digital/pt-BR/articles/15607272-condicao-por-horario-atual-nas-automacoes) |
| Nó de WhatsApp | Entregue; não entregue por bloqueio temporário (reenviar ou seguir); contato sem WhatsApp ou número inválido; **Se o contato não responder** | DOC | [art. 16107937](https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp) |
| Nó de WhatsApp com resposta escolhida pelo contato | Salvar campos conforme a resposta selecionada | DOC (artigo antigo) | [art. 11146305](https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint) |
| Conversação por IA | **Transição da Conversa** por intenção da resposta, mais "Sem resposta" obrigatória | DOC (versão anterior) | [art. 12044946](https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao) |
| Atraso por campo de data | Campo vazio ou data passada: pular ou interromper | DOC | [art. 15460229](https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo) |
| **Randomizador** | Divisão aleatória, sem detalhe | NV | [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint) |

### 4.4 Interrupção e suspensão quando o atendente responde

- **Suspensão manual por contato**: no chat, lateral direita > **Suspender** > tempo em segundos, minutos, horas ou dias, ou **Suspender indefinidamente**. Reativação por **Reiniciar automações**. Filtro **Suspensas** no Atendimento (DOC, [art. 12070107](https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico)).
- **Suspensão automática de 30 minutos**: ao responder uma mensagem pelo chat, todas as automações daquele contato ficam suspensas por 30 minutos (DOC, [art. 12070107](https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico)).
- **Efeito**: suspender afeta todas as automações relacionadas ao contato. Ele **não volta ao ponto em que estava**: os fluxos em andamento ficam interrompidos definitivamente, a menos que o gatilho dispare de novo e reinicie o fluxo do começo (DOC, [art. 12070107](https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico)).
- **Escopo**: só fluxos com pelo menos um bloco de envio de WhatsApp podem ser suspensos. O mesmo artigo diz que "todas as automações" do contato são suspensas; o que acontece com fluxos sem WhatsApp fica em aberto (DOC, contradição interna, [art. 12070107](https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico)).
- **Consequência prática**: um atendente que responde uma vez pelo chat encerra de vez as cadências automáticas em curso para aquele contato (INF a partir das duas regras acima). Isso é bom para não falar por cima de uma pessoa, mas exige cuidado em cadências longas, como a de pré-evento.
- **Desativar a automação** na lista: possível com 1 clique; efeito sobre quem está no meio do fluxo não documentado (DOC; efeito NV, [art. 12844101](https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral)).
- Em junho de 2025 a Clint dizia não ter suspensão automática de automações (DOC, desatualizado, [art. 11672609](https://ajuda.clint.digital/pt-BR/articles/11672609-boas-praticas-em-automacoes)).

### 4.5 Reentrada

- Contato interrompido só volta pelo gatilho, reiniciando o fluxo (DOC, [art. 12070107](https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico)).
- Reentrar no atraso por campo de data substitui o agendamento anterior sem duplicar envios (DOC, [art. 15460229](https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo)). Como provocar essa reentrada não é explicado.
- Se o mesmo contato pode estar duas vezes no mesmo fluxo, ou se o gatilho dispara de novo enquanto ele espera num atraso: não documentado (NI).
- Se uma ação da própria automação (Mover para etapa, Salvar campos) dispara outros fluxos com gatilho de etapa ou de campo, com risco de laço: não documentado (NI).

### 4.6 Prevenção de duplicidade

| Mecanismo | Classificação | Fonte |
|---|---|---|
| Gatilho baseado em data: identificador único por agendamento e por registro; reconciliação ao republicar | DOC | [art. 15436623](https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data) |
| Atraso por campo: reentrada substitui o agendamento, sem duplicar envio | DOC | [art. 15460229](https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo) |
| Condição **Não possui negócio** antes de **Criar negócio** | DOC (exemplo do artigo) | [art. 15502817](https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio) |
| Criar negócio atualiza o negócio existente (artigo de 2026; o de 2025 diz o contrário) | DOC, contraditório | [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer), [art. 11672609](https://ajuda.clint.digital/pt-BR/articles/11672609-boas-praticas-em-automacoes) |
| API: ao mover negócio de origem, recusa se o contato já tiver negócio na origem de destino (409 `deal_already_in_origin`) | DOC | [API `post_v1-deals-id`](https://clint-api.readme.io/reference/post_v1-deals-id) |
| Boas práticas: evitar várias automações para o mesmo evento, usar condições contra conflito, conferir conflito de gatilhos ao duplicar | DOC | [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint), [art. 13826669](https://ajuda.clint.digital/pt-BR/articles/13826669-como-duplicar-uma-automacao-ja-existente) |
| Fluxos de IA no mesmo dispositivo: o último iniciado prevalece | DOC (versão anterior) | [art. 12044946](https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao) |
| Mensagem agendada não enviada com motivo `CONTACT_REPLIED` (provavelmente: o contato respondeu antes) | DOC para o motivo; INF para o significado | [API `get_v2-messages-scheduled`](https://clint-api.readme.io/reference/get_v2-messages-scheduled) |
| Recarga automática: só uma recarga por vez em processamento, limite máximo diário opcional | DOC | [art. 12860999](https://ajuda.clint.digital/pt-BR/articles/12860999-como-habilitar-a-recarga-automatica-na-sua-carteira-clint) |

### 4.7 Tratamento de erros do nó de WhatsApp

O nó **Envio de mensagem de WhatsApp** foi desenhado para que o fluxo nunca fique parado (DOC, [art. 16107937](https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp)). Depois do disparo, a Clint acompanha a entrega:

- **Entregue**: segue para o próximo passo.
- **Não entregue**: a Clint mostra o motivo em linguagem simples e manda o contato para o tratamento escolhido.

| Caso | Opções | Detalhe | Classificação |
|---|---|---|---|
| Bloqueio temporário | **Reenviar em 24h** (padrão) ou **Seguir no fluxo sem reenviar** | O reenvio é uma única tentativa, mostra data e hora, respeita regras e janelas da conta. Se falhar de novo, segue para o próximo passo | DOC |
| Contato sem WhatsApp ou número inválido | Aplicar tag, mover de etapa, adicionar à lista de bloqueio ou seguir um caminho de limpeza | Sem reenvio. Se o número voltar a ter WhatsApp, o contato sai desse estado no próximo disparo entregue; a lista de bloqueio só se deixa manualmente | DOC |
| **Se o contato não responder** | Prazo em Minutos ou Horas | Conta a partir da entrega; resposta antes do prazo segue o fluxo normal; incompatível com **Salvar dados** no mesmo passo; cada automação tem sua contagem | DOC |

**Códigos da Meta que entram no reenvio de 24h** (DOC, [art. 16107937](https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp))

| Código | Significado resumido |
|---|---|
| 131049 | Contato atingiu o limite de mensagens de marketing que pode receber |
| 130472 | Número do contato está num experimento da Meta |
| 131048 | Limite de spam: a Meta pausou envios do número pela qualidade ou volume recente |
| 131056 | Muitas mensagens para o mesmo contato em pouco tempo |
| 130429 | Limite de velocidade da API Oficial |
| 80007 | Conta atingiu o limite de capacidade do período |

Outros erros e falhas:

- Envio excessivo gera aviso em vermelho na conversa (health check de spam) (DOC, [art. 11672609](https://ajuda.clint.digital/pt-BR/articles/11672609-boas-praticas-em-automacoes)).
- Fora da janela de 24h, só modelos aprovados (DOC, [art. 9518759](https://ajuda.clint.digital/pt-BR/articles/9518759-como-funcionam-as-janelas-de-conversacao-no-whatsapp-oficial)). Na API, a mensagem livre com botões fora da janela recebe 400 com código `WINDOW_CLOSED`, sem troca automática por template (DOC, [API `post_v2-messages-buttons`](https://clint-api.readme.io/reference/post_v2-messages-buttons)).
- Modelo usado em automação removido: suspende os fluxos impactados (DOC, artigo de 2025, [art. 12885024](https://ajuda.clint.digital/pt-BR/articles/12885024-como-remover-um-modelo-de-mensagem-de-whatsapp-oficial-na-clint)). O artigo de 2026 sobre gestão de modelos só diz que a Clint avisa quais fluxos serão impactados (DOC, [art. 15503467](https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta)).
- Falha da ação **Enviar webhook**: não documentada (NV). Para o webhook de saída da origem, 3 falhas seguidas desativam a integração (DOC, [art. 6495685](https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook)).

### 4.8 Histórico de execução

| O que existe | Classificação | Fonte |
|---|---|---|
| Histórico de versões publicadas | DOC | [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint) |
| "Histórico da automação" com cada envio de conversão para a Meta (sucesso ou erro, evento, valor, canal) | DOC | [art. 15263583](https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint) |
| Lista de bloqueio: envio ignorado e motivo registrado | DOC | [art. 16107937](https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp) |
| Mudança de status de atendimento registrada no histórico do atendimento como evento do sistema | DOC | [art. 16110916](https://ajuda.clint.digital/pt-BR/articles/16110916-como-mudar-o-status-do-atendimento-em-fluxos-de-automacao) |
| Histórico do negócio pela API (mudanças de etapa, status, dono, notas, tags, e-mails, SMS, ligações, atividades concluídas, eventos de integração) | DOC | [referência da API](https://clint-api.readme.io/llms.txt) |
| Histórico de uso da Carteira, por transação | DOC | [art. 12069761](https://ajuda.clint.digital/pt-BR/articles/12069761-como-funciona-a-cobranca-de-interacoes-de-ia) |
| Tela de log por contato e por execução, mostrando por quais blocos passou | NI | |
| Onde fica, na tela, o "histórico da automação" citado no artigo de conversões | NV | [art. 15263583](https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint) |

### 4.9 Monitoramento e Insights

Aba **Insights** dentro do fluxo (DOC, [art. 12601916](https://ajuda.clint.digital/pt-BR/articles/12601916-insights-em-automacoes)): seleciona-se um ou mais gatilhos e aparece o total de execuções desde a ativação. Por bloco:

| Bloco | Métrica |
|---|---|
| Ações | Taxa de execução e de conclusão |
| SMS e Voz | Disparos realizados e entregues, taxa de sucesso, falhas |
| WhatsApp | Enviadas, entregues, respondidas |
| Condições | Percentual por condição |
| Atrasos | Quantos seguiram e quantos ainda aguardam |
| IA | Contatos que iniciaram, média de interações até a transição, percentual por transição |

Complementos:

- Clicar num bloco abre a lista de contatos que passaram por ele, com **Exportar CSV**; exporta só os contatos visíveis no bloco no momento da consulta (DOC, [art. 15890522](https://ajuda.clint.digital/pt-BR/articles/15890522-como-exportar-contatos-dos-insights-de-automacoes-em-csv)).
- A visão geral cita "quem iniciou, concluiu ou abandonou o fluxo", métrica que não aparece no artigo detalhado (DOC, divergente, [art. 12844101](https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral)).
- Se os números separam versões do fluxo, e por quanto tempo ficam guardados: não documentado (NV).
- Avisos de saldo, filtro **Suspensas** no Atendimento e notificações de automação suspensa completam o monitoramento (DOC, [art. 12578508](https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e), [art. 12070107](https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico), [art. 17604347](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint)).

### 4.10 Testes

Não há modo de teste, simulação ou execução em sandbox documentado para automações. A recomendação oficial é "Teste com um negócio real antes de aplicar em larga escala" (DOC, [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint)). Outras sugestões: duplicar para testar variações (DOC, [art. 13826669](https://ajuda.clint.digital/pt-BR/articles/13826669-como-duplicar-uma-automacao-ja-existente)) e testar mensagens e horários olhando os Insights (DOC, [art. 12601916](https://ajuda.clint.digital/pt-BR/articles/12601916-insights-em-automacoes)).

A aba **Testar** com "bateria de testes" e clientes fictícios existe para **agentes de IA** na nova versão, não para fluxos de automação (DOC-P, [art. 18669172](https://ajuda.clint.digital/pt-BR/articles/18669172-a-clint-e-um-crm-com-ia-que-substitui-o-chatbot-do-whatsapp-por-agente-de-ia)).

### 4.11 Versionamento

- Rascunho até publicar; cada publicação gera nova versão; versões anteriores ficam no histórico (DOC, [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint)).
- A versão é fixada na entrada do contato; quem já está num atraso segue a versão em que entrou (DOC, [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint), [art. 15460229](https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo)).
- Republicar reconcilia os agendamentos do gatilho baseado em data (DOC, [art. 15436623](https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data)).
- O que acontece com um contato parado num bloco que foi apagado na versão nova: não documentado (NV).
- Restaurar, comparar ou nomear versões: não identificado (NI).

### 4.12 Efeito da Carteira Clint

A Carteira é um saldo pré-pago da conta, debitado em tempo real (DOC, [art. 12578508](https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e)). Recarga por PIX ou cartão de crédito, só por administrador, com opção de recarga automática (valor, saldo mínimo que dispara, limite diário opcional; cobrança recusada é tentada de novo após 24 horas) (DOC, [art. 12067690](https://ajuda.clint.digital/pt-BR/articles/12067690-como-adicionar-saldo-na-sua-carteira-clint), [art. 12884043](https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo), [art. 12860999](https://ajuda.clint.digital/pt-BR/articles/12860999-como-habilitar-a-recarga-automatica-na-sua-carteira-clint)).

**O que debita dentro das automações** (DOC):

| Item | Valor documentado | Fonte |
|---|---|---|
| Interação de IA, por mensagem enviada pela IA no fluxo | GPT-5 Mini R$ 0,05; GPT-4.1 Mini R$ 0,05; GPT-5 R$ 0,16; GPT-4.1 R$ 0,16; GPT-5.2 R$ 0,30; Claude 4.5 Haiku R$ 0,13; Claude 4.5 Sonnet R$ 0,38 | [art. 12069761](https://ajuda.clint.digital/pt-BR/articles/12069761-como-funciona-a-cobranca-de-interacoes-de-ia) |
| Mensagem de voz | R$ 0,15 a cada 30 s de áudio | [art. 12745121](https://ajuda.clint.digital/pt-BR/articles/12745121-como-funciona-a-cobranca-do-disparo-de-mensagens-de-voz-em-automacoes) |
| WhatsApp Oficial, por mensagem entregue (Brasil) | Marketing R$ 0,54; Utilidade R$ 0,05; Serviço R$ 0,05 a partir de 01/10/2026. Não entregue não é cobrada. Vale para Atendimento, Automações e Campanhas | [art. 17234890](https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas) |
| SMS e SMS Flash | Cobrado por envio; valor fora dos artigos lidos | [art. 12770254](https://ajuda.clint.digital/pt-BR/articles/12770254-como-incluir-envio-de-sms-sms-flash-em-fluxos-de-automacao) |

Artigos promocionais de 2026 falam em IA cobrada "por sessão" e não por mensagem (DOC-P, [art. 18669172](https://ajuda.clint.digital/pt-BR/articles/18669172-a-clint-e-um-crm-com-ia-que-substitui-o-chatbot-do-whatsapp-por-agente-de-ia)): diferença relevante, listada na seção 7.

**Saldo baixo, zero ou negativo**

| Situação | Comportamento | Classificação | Fonte |
|---|---|---|---|
| Saldo atinge R$ 15,00 | Aviso na tela e e-mail recomendando recarga | DOC | [art. 12578508](https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e) |
| Saldo chega a R$ 0,00 ou menos | Fluxos com IA, Voz ou SMS pausados automaticamente | DOC | [art. 12578508](https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e) |
| Saldo fica negativo | Todos os fluxos com ações pagas (Voz, SMS, SMS Flash, IA) interrompidos imediatamente; as automações continuam existindo, só suspensas; pop-up no topo, tag e ícone na lista, ícone no bloco que causou a suspensão | DOC | [art. 12884043](https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo) |
| Saldo chega a zero | Automações que enviam **modelos de WhatsApp** são suspensas | DOC | [art. 17234890](https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas) |
| Campanha | Não é enviada se o saldo não cobrir o envio completo | DOC | [art. 17234890](https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas) |
| Mensagem agendada | Cancelada se não houver saldo no momento do envio | DOC | [art. 17234890](https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas) |
| Reativação | "Reativadas automaticamente, sem necessidade de ajustes manuais" (art. 12884043) **contra** "depois de recarregar, é só publicá-las novamente" (art. 17234890, mais novo, para fluxos com modelos) | DOC, contraditório | [art. 12884043](https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo), [art. 17234890](https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas) |
| Fluxos sem ação paga | Não são afetados | DOC | [art. 12884043](https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo) |
| Contatos que estavam esperando num atraso durante a suspensão | Não documentado | NV | [art. 12884043](https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo) |
| Débito que deixa o saldo negativo | A existência de "saldo negativo" sugere que a cobrança acontece depois da ação | INF | |
| Teto de gasto diário e mensal do agente de IA | Ao atingir, e-mail e o agente pausa até o período virar | DOC-P | [art. 18669172](https://ajuda.clint.digital/pt-BR/articles/18669172-a-clint-e-um-crm-com-ia-que-substitui-o-chatbot-do-whatsapp-por-agente-de-ia) |

### 4.13 Limitações conhecidas

| Limitação | Classificação | Fonte |
|---|---|---|
| Entre gatilhos só existe OU | DOC | [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo) |
| Condição de campo sem comparação numérica ou de data | DOC (por ausência) | [art. 14047895](https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos) |
| Possui negócio sem filtro de pipeline ou status | DOC | [art. 15502817](https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio) |
| Salvar campos só com valor fixo | DOC | [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer) |
| Ação Enviar webhook só com POST, sem autenticação documentada | DOC | [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer) |
| Conversão para a Meta só para contatos vindos de CTWA e com telefone | DOC | [art. 15263583](https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint) |
| Tempo na etapa sem retroatividade | DOC | [art. 15345388](https://ajuda.clint.digital/pt-BR/articles/15345388-como-usar-gatilho-de-tempo-na-etapa) |
| Prazo de resposta do nó de WhatsApp só em minutos ou horas | DOC | [art. 16107937](https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp) |
| Se o contato não responder e Salvar dados não convivem no mesmo passo | DOC | [art. 16107937](https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp) |
| Um único reenvio automático (24h) em bloqueio temporário | DOC | [art. 16107937](https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp) |
| Variáveis em cabeçalho e rodapé só em listas do WhatsApp Oficial | DOC | [art. 14980054](https://ajuda.clint.digital/pt-BR/articles/14980054-como-adicionar-variaveis-e-emojis-em-mensagens-de-lista) |
| SMS 1060 caracteres, SMS Flash 160; voz em mp3 com no mínimo 3 s | DOC | [art. 12770254](https://ajuda.clint.digital/pt-BR/articles/12770254-como-incluir-envio-de-sms-sms-flash-em-fluxos-de-automacao), [art. 12771974](https://ajuda.clint.digital/pt-BR/articles/12771974-como-incluir-envio-de-mensagem-de-voz-em-fluxos-de-automacao) |
| Prompt de IA até 5.000 caracteres; histórico de contexto de 30 mensagens | DOC | [art. 12044946](https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao) |
| Suspensão por contato, não por fluxo; interrompe de vez | DOC | [art. 12070107](https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico) |
| Sem modo de teste para fluxos | DOC (por ausência) | [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint) |
| Sem gatilho de agenda fixa recorrente | NI | |
| Sem ação de remover tag, criar atividade ou enviar e-mail | NI | [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer) |
| Limites de quantidade (fluxos por conta, blocos por fluxo, execuções por minuto). O site fala em 10 automações no BASIC | NI na ajuda; PROMESSA no site | [site, /planos](https://www.useclint.com/planos) |
| Nenhum endpoint de automação na API pública | NI | [referência da API](https://clint-api.readme.io/llms.txt) |

---

## 5. Cadência de atividades e relação com os outros módulos

### 5.1 Cadência de atividades: o que é

A cadência da Clint não roda dentro do motor de automações. Ela é um **modelo de etapas e atividades** criado na **Central de Modelos** e aplicado a uma origem. Cada etapa tem atividades com tipo, título, dia ou prazo e script (DOC, [art. 8986165](https://ajuda.clint.digital/pt-BR/articles/8986165-como-definir-os-tipos-de-atividades-em-um-modelo)).

- **Tipos**: **Ligação** (script e botão que abre o VOIP), **WhatsApp** e **Instagram** (mensagens separadas com botão **Enviar mensagem**), **E-mail**, **Tarefa** (lembrete interno), **Agendamento** (marca reunião e envia convite), **Reunião** (concluir ou marcar **No-Show**) (DOC, [art. 8986165](https://ajuda.clint.digital/pt-BR/articles/8986165-como-definir-os-tipos-de-atividades-em-um-modelo)).
- **Prazos relativos** à entrada do negócio na etapa ("em 1 dia", "em 1 semana", em horas, dias, semanas, meses ou anos). Atividade fora do prazo fica vermelha e mostra há quanto tempo está atrasada. Se o negócio avança com atividades pendentes da etapa anterior, o tempo de execução delas volta a ser exibido; se o negócio retorna à etapa anterior, o prazo é recalculado a partir da nova data de entrada, considerando o tempo restante (DOC, [art. 11704970](https://ajuda.clint.digital/pt-BR/articles/11704970-como-alterar-data-e-hora-das-atividades)).
- **Execução humana**: mesmo as atividades de WhatsApp e Instagram dependem do clique em **Enviar mensagem**, ou seja, são semiautomáticas (DOC para o botão, INF para "semiautomático", [art. 8986165](https://ajuda.clint.digital/pt-BR/articles/8986165-como-definir-os-tipos-de-atividades-em-um-modelo)).
- **Gestão** no módulo **Atividades**: filtro por status Em dia, Atrasado e Concluído; ações em massa para concluir, alterar a data, incluir ou remover tags e **Ignorar** (DOC, [art. 11642894](https://ajuda.clint.digital/pt-BR/articles/11642894-como-funciona-o-modulo-de-atividades-da-clint), [art. 11943082](https://ajuda.clint.digital/pt-BR/articles/11943082-como-realizar-acoes-em-massa-no-modulo-de-atividades)).
- **Atividades personalizadas**: criadas direto no negócio, ficam exclusivas daquele negócio e não entram no modelo; a visão de atividades mostra as das etapas atuais, as concluídas e as personalizadas (DOC, [art. 4891379](https://ajuda.clint.digital/pt-BR/articles/4891379-como-criar-editar-atividades-dentro-de-um-negocio), [art. 11642894](https://ajuda.clint.digital/pt-BR/articles/11642894-como-funciona-o-modulo-de-atividades-da-clint)).
- **Pela API**, atividades têm os tipos `CALL`, `MAIL`, `SCHEDULE`, `TASK`, `MEETING`, `WHATSAPP`, `INSTAGRAM`; reabrir uma atividade criada por modelo de etapa depois que o negócio saiu daquela etapa é recusado (DOC, [API `post_v2-activities-id-complete`](https://clint-api.readme.io/reference/post_v2-activities-id-complete)).

O vínculo entre cadência e automações acontece pelo pipeline: uma automação que move o negócio de etapa faz valer as atividades e prazos da nova etapa (DOC para o movimento em geral, INF para o movimento feito por automação). Não há gatilho "atividade concluída" nem "no-show marcado" documentado; a orientação para no-show é arrastar o negócio para uma etapa "No-show", o que pode disparar um gatilho de etapa (DOC para a orientação, INF para o encadeamento, [art. 8645099](https://ajuda.clint.digital/pt-BR/articles/8645099-como-marcar-no-show-na-clint)).

### 5.2 Quem faz o quê, segundo a própria Clint

Um artigo promocional divide os papéis assim (DOC-P, [art. 18621500](https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp)): o **agente de IA** responde na hora, faz perguntas de qualificação, retoma quem parou e registra no CRM; as **automações** disparam a retomada no tempo certo, movem o negócio de etapa e trocam o responsável; o **vendedor** assume a conversa qualificada com o histórico.

### 5.3 Mapa das relações

```mermaid
flowchart LR
    subgraph Entrada["Origem dos eventos"]
        WA["WhatsApp Oficial e Instagram"]
        CTWA["Anúncio Click to WhatsApp"]
        WH["Webhook de entrada ou checkout"]
        CAMP["Campanhas de WhatsApp"]
    end
    subgraph CRM["CRM"]
        PIPE["Pipeline: origens, etapas, status, dono"]
        CAMPOS["Campos de contato e negócio, tags"]
        CAD["Cadência: atividades por etapa"]
    end
    AUTO["Motor de automações"]
    IA["Agente de IA no bloco Conversação"]
    ATD["Atendimento (chat humano)"]
    CART["Carteira Clint"]
    EXT["Meta CAPI e sistemas externos"]

    WA -- "mensagem recebida" --> AUTO
    CTWA -- "clique no anúncio" --> AUTO
    CAMP -- "tipo Fluxo de automação" --> AUTO
    WH -- "cria ou atualiza negócio" --> PIPE
    PIPE -- "criado, etapa, status, dono, tempo na etapa" --> AUTO
    CAMPOS -- "campo alterado, data, tag" --> AUTO
    AUTO -- "criar negócio, mover etapa ou origem, status" --> PIPE
    AUTO -- "salvar campo, adicionar tag" --> CAMPOS
    PIPE -- "etapa nova ativa atividades e prazos" --> CAD
    CAD -- "pessoa executa e clica Enviar mensagem" --> ATD
    AUTO -- "Iniciar atendimento e Conversação" --> IA
    IA -- "preenche campos mapeados" --> CAMPOS
    IA -- "transição leva o fluxo adiante" --> AUTO
    AUTO -- "setor, atendente, status do atendimento" --> ATD
    ATD -- "resposta pelo chat suspende 30 min" --> AUTO
    AUTO -- "debita IA, SMS, voz, modelos" --> CART
    CART -- "saldo zero suspende fluxos pagos" --> AUTO
    AUTO -- "Enviar webhook e conversão Meta" --> EXT
```

| Seta | Classificação | Fonte |
|---|---|---|
| Mensagem, CTWA, campanha com fluxo como entrada | DOC | [art. 11146305](https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint), [art. 14998038](https://ajuda.clint.digital/pt-BR/articles/14998038-como-usar-gatilho-de-click-to-whatsapp), [art. 15961131](https://ajuda.clint.digital/pt-BR/articles/15961131-como-criar-um-fluxo-de-automacao-em-campanhas-de-whatsapp) |
| Webhook de entrada cria ou atualiza negócio | DOC | [art. 6495685](https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook) |
| Webhook de entrada levando a uma automação pelo gatilho de negócio | INF | |
| Gatilhos de pipeline e de campo, data e tag | DOC e DEMO | [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo), [art. 15345388](https://ajuda.clint.digital/pt-BR/articles/15345388-como-usar-gatilho-de-tempo-na-etapa), [art. 14978921](https://ajuda.clint.digital/pt-BR/articles/14978921-como-usar-o-gatilho-de-campos-em-automacoes), [art. 15436623](https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data) |
| Ações de CRM sobre pipeline, campos e tags | DOC | [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer), [art. 14978681](https://ajuda.clint.digital/pt-BR/articles/14978681-como-mover-contatos-de-origem-em-automacoes) |
| Etapa nova ativa atividades e prazos | DOC (movimento em geral); INF (movimento por automação) | [art. 11704970](https://ajuda.clint.digital/pt-BR/articles/11704970-como-alterar-data-e-hora-das-atividades) |
| Atividade executada por pessoa no Atendimento | DOC | [art. 8986165](https://ajuda.clint.digital/pt-BR/articles/8986165-como-definir-os-tipos-de-atividades-em-um-modelo) |
| IA no fluxo, mapeamento de campos, transições | DOC (versão anterior) | [art. 12044946](https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao) |
| Ações de atendimento | DOC | [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer), [art. 16110916](https://ajuda.clint.digital/pt-BR/articles/16110916-como-mudar-o-status-do-atendimento-em-fluxos-de-automacao) |
| Suspensão de 30 min ao responder pelo chat | DOC | [art. 12070107](https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico) |
| Débito e suspensão por saldo | DOC | [art. 12884043](https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo), [art. 17234890](https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas) |
| Webhook e conversão Meta como saída | DOC | [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer), [art. 15263583](https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint) |

---

## 6. Exemplos completos

Os artigos descrevem exemplos em texto; nenhum mostra um fluxo completo nó a nó. Os diagramas seguem exatamente os passos descritos. Onde liguei peças que estão em partes diferentes de um artigo, ou em artigos diferentes, marco como inferência.

Os exemplos 6.1 a 6.8 são da Clint. Os exemplos 6.9 e 6.10 são **hipóteses de adaptação para o Studio Gestão**: mostram como os blocos documentados da Clint poderiam ser combinados num caso de estúdio de beleza. **Não são funcionalidades da Clint** e não afirmam nada sobre o que o Studio Gestão tem ou deixa de ter hoje: são candidatos a adaptação.

### 6.1 Follow-up por silêncio do lead, cadência de 1, 3 e 7 dias, com agente de IA

**Fonte**: [art. 18621500](https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp) (DOC-P, 26/11/2026), complementado por [art. 16107937](https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp) (DOC).

**Passo a passo descrito**

1. Criar uma automação que dispara quando o contato fica sem responder e definir a espera (1 minuto a 30 dias).
2. Marcar de quem conta a última mensagem: atendente, agente de IA, automação ou campanha.
3. Escrever a retomada: texto livre dentro da janela de 24h, ou modelo aprovado pela Meta depois dela, com o nome do lead e o assunto da última conversa.
4. Definir repetição: uma vez ou a cada intervalo, com contagem pausada fora do horário de atendimento se desejado.
5. Colocar o agente de IA no fluxo: continua a conversa quando o lead responde e transfere para o vendedor quando ele está pronto.

Cadência sugerida: 1, 3 e 7 dias, mensagens curtas e diferentes. A retomada só sai para quem continua sem responder.

```mermaid
flowchart TD
    A["Gatilho: contato sem responder após o tempo definido, de 1 min a 30 dias"] --> B["Conta a última mensagem de atendente, agente de IA, automação ou campanha"]
    B --> C{"Janela de 24h aberta?"}
    C -- "Sim" --> D["Retomada em texto livre com nome do lead e assunto"]
    C -- "Não" --> E["Modelo aprovado pela Meta"]
    D --> F{"Lead respondeu?"}
    E --> F
    F -- "Sim" --> G["Agente de IA continua a conversa"]
    G --> H["Transfere ao vendedor com histórico quando o lead está pronto ou pede uma pessoa"]
    F -- "Não" --> I{"Repetição configurada?"}
    I -- "Sim, a cada intervalo, ex. 1, 3 e 7 dias" --> C
    I -- "Não, uma vez" --> J["Fim da retomada"]
```

**Onde há inferência**: a decisão "janela aberta?" está no passo 3, mas o artigo não diz se é a Clint que escolhe sozinha entre texto livre e modelo ou se o usuário configura os dois (o padrão de mensagem agendada com modelo e texto, [art. 11950700](https://ajuda.clint.digital/pt-BR/articles/11950700-como-fazer-agendamento-de-mensagem-com-modelos-do-whatsapp-oficial), sugere a primeira opção) (INF). O nome do gatilho na tela não é informado (NV). A cadência 1, 3 e 7 como intervalos variáveis dentro de uma única repetição também não fica clara: "a cada intervalo" sugere intervalo fixo (NV).

### 6.2 Nó de WhatsApp com caminhos de falha e de falta de resposta

**Fonte**: [art. 16107937](https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp) (DOC, 29/07/2026).

**Passo a passo descrito**

1. Abrir o fluxo.
2. Clicar no nó **Envio de mensagem de WhatsApp**.
3. Escolher o comportamento para bloqueio temporário (**Reenviar em 24h** ou **Seguir no fluxo sem reenviar**) e a ação para contatos sem WhatsApp.
4. Ativar **Se o contato não responder** e definir o prazo (valor + Minutos ou Horas).
5. Conectar cada caminho ao próximo passo.

```mermaid
flowchart TD
    A["Envio de mensagem de WhatsApp"] --> B{"Resultado da entrega"}
    B -- "Entregue" --> C{"Respondeu dentro do prazo? Contagem a partir da entrega"}
    C -- "Sim" --> D["Fluxo de resposta segue normalmente"]
    C -- "Não, Se o contato não responder" --> E["Próximo passo para quem não respondeu"]
    B -- "Bloqueio temporário: 131049, 130472, 131048, 131056, 130429, 80007" --> F{"Comportamento escolhido"}
    F -- "Reenviar em 24h, padrão" --> G["Nova tentativa única em 24h, respeitando janelas da conta"]
    G -- "Entregue" --> C
    G -- "Falhou de novo" --> H["Segue para o próximo passo"]
    F -- "Seguir no fluxo sem reenviar" --> H
    B -- "Contato sem WhatsApp ou número inválido" --> I["Tag, mover de etapa, lista de bloqueio ou caminho de limpeza, sem reenvio"]
```

**Onde há inferência**: o artigo diz que, se o reenvio for entregue, "o fluxo continua normalmente"; a seta de G para a checagem de resposta C é minha leitura de "normalmente" (INF).

### 6.3 Contato sem negócio vira negócio; contato com negócio gera aviso

**Fonte**: [art. 15502817](https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio) (DOC, 15/06/2026).

**Passo a passo descrito**: dois exemplos de uso separados no artigo. (a) Quando um contato é criado e não possui negócio, criar negócio no funil de prospecção. (b) Quando o contato entra em uma lista e possui negócio, enviar notificação ao vendedor responsável. A condição fica em **Condição** > **Negócio** > **Possui negócio** > operador > **Confirmar**.

```mermaid
flowchart TD
    subgraph FA["Fluxo A"]
        A1["Gatilho: contato criado"] --> B1{"Condição Negócio: Não possui negócio?"}
        B1 -- "Sim" --> C1["Ação CRM: Criar negócio no funil de prospecção, com origem e etapa"]
        B1 -- "Não" --> D1["Fim"]
    end
    subgraph FB["Fluxo B"]
        A2["Gatilho: contato entrou em uma lista"] --> B2{"Condição Negócio: Possui negócio?"}
        B2 -- "Sim" --> C2["Enviar notificação ao vendedor responsável"]
        B2 -- "Não" --> D2["Fim"]
    end
```

**Onde há inferência**: os ramos "Não" levando a "Fim" são meus (INF). Não existe bloco de "notificação ao vendedor" documentado (NV); na prática, a única forma documentada de avisar alguém é **Mudar setor e atendente** ou um webhook.

### 6.4 Horário comercial com a condição Horário atual

**Fonte**: [art. 15607272](https://ajuda.clint.digital/pt-BR/articles/15607272-condicao-por-horario-atual-nas-automacoes) (DOC, 23/06/2026).

**Passo a passo descrito**: abrir o fluxo > nó **Condição** > **+ Adicionar condição** > **Horário atual** > Tipo **Horário do dia** > operador **Entre** > horário de e para > **Dias** > confirmar fuso > salvar > conectar **Sim** e **Não**. Lógica do artigo: dentro do horário comercial, atender; fora, agendar retorno.

```mermaid
flowchart TD
    A["Contato chega ao nó de Condição"] --> B{"Horário atual: Horário do dia Entre início e fim, nos Dias marcados, no fuso da condição"}
    B -- "Sim" --> C["Atender"]
    B -- "Não" --> D["Agendar retorno"]
```

**Onde há inferência**: o artigo não diz quais blocos executam "atender" e "agendar retorno"; os rótulos são genéricos de propósito.

### 6.5 Lembrete por campo de data com reagendamento

**Fonte**: [art. 15460229](https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo) (DOC, 11/06/2026).

**Passo a passo descrito**: adicionar **Atraso** > **Até um campo de data** > campo de data e hora (ex.: data da consulta) > **Antes da data** 1 dia > janela de disparo opcional > casos especiais (sem data ou data passada: pular ou interromper) > **Salvar** > publicar. Exemplos do artigo: lembrar 1 dia antes da consulta, confirmar 2 horas antes, pesquisa no dia seguinte. Se a data mudar, o contato precisa entrar de novo no atraso para que o agendamento seja substituído.

```mermaid
flowchart TD
    A["Contato chega ao Atraso"] --> B{"Campo de data preenchido e no futuro?"}
    B -- "Não, vazio ou data passada" --> C{"Comportamento em casos especiais"}
    C -- "Pular o atraso" --> E["Enviar lembrete"]
    C -- "Interromper o fluxo" --> X["Fluxo encerrado neste ponto"]
    B -- "Sim" --> D["Aguardar até 1 dia Antes da data, aplicando depois a Janela de disparo"]
    D --> E
    E --> F["Atraso: 2 horas Antes da data"]
    F --> G["Enviar confirmação"]
    G --> H["Atraso: Depois da data, 1 dia"]
    H --> I["Enviar pesquisa de satisfação"]
    R["Data reagendada: contato entra de novo no atraso"] -.-> D
```

**Onde há inferência**: a ligação dos três exemplos num único fluxo é minha (INF). Como fazer o contato "entrar de novo" no atraso não é explicado (NV); esse é o ponto fraco do atraso para eventos que costumam ser remarcados, e por isso o exemplo 6.9 prefere o gatilho baseado em data.

### 6.6 Conversão para a Meta quando o negócio é ganho

**Fonte**: [art. 15263583](https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint) (DOC, 25/06/2026) e [art. 11146305](https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint) (gatilho de status).

**Passo a passo descrito**

1. Definir quando informar a conversão (ex.: quando o negócio muda para ganho).
2. Abrir a automação > **Ação** > **Adicionar ação** > **Integrações** > **Enviar conversão para Meta Ads**.
3. **Evento** (ex.: Purchase).
4. **Selecione o negócio** (ex.: Negócio referente à automação).
5. **Origem do valor** (Valor do negócio, Campo personalizado ou Valor fixo).
6. **Salvar**, salvar e publicar a automação.

```mermaid
flowchart TD
    A["Gatilho: Negócio atualizou o status para ganho, origem X"] --> B["Ação Integrações: Enviar conversão para Meta Ads, evento Purchase"]
    B --> C{"Contato veio de anúncio Click to WhatsApp?"}
    C -- "Não" --> N1["Evento não enviado"]
    C -- "Sim" --> D{"Contato tem telefone?"}
    D -- "Não" --> N2["Evento não enviado"]
    D -- "Sim" --> E{"Origem do valor"}
    E -- "Valor do negócio ou campo, com negócio associado" --> F["Envia evento com valor na moeda da conta"]
    E -- "Valor do negócio ou campo, sem negócio associado" --> G["Envia evento sem valor"]
    E -- "Valor fixo" --> F
    F --> H["Registro no histórico da automação: evento, valor, canal"]
    G --> H
```

**Onde há inferência**: as regras de envio do artigo viraram decisões no diagrama; a ordem das verificações é minha (INF). O artigo diz que todo envio, com sucesso ou erro, é registrado; não diz se os casos "não enviado" geram registro, por isso não liguei N1 e N2 ao histórico (NV).

### 6.7 Qualificação com IA e transições

**Fonte**: [art. 12044946](https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao) (DOC, 01/07/2026, versão anterior); bloco listado em [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint).

**Passo a passo descrito**: menu lateral **Conversação** > bloco **Iniciar atendimento** > **Adicionar configuração** (agente, conta da Meta, dispositivo, mapeamento de campos, modelo, tempo de resposta, criatividade, histórico) > bloco **Conversação** (**Adicionar texto**, **Prompt da conversa**, modelo **Fora da janela**, **Transição da Conversa** com "Sem resposta" obrigatória) > **Salvar** > continuar o fluxo com ações, atrasos e condições. Exemplo do artigo: a IA pergunta se o lead já usa algum CRM; Sim leva ao fluxo de comparação; Não, ao fluxo de educação; sem resposta ou em dúvida, ao fluxo de apoio com pergunta mais simples.

```mermaid
flowchart TD
    A["Iniciar atendimento: agente, conta Meta, dispositivo, campos mapeados, modelo"] --> B["Conversação: IA pergunta se o lead já usa um CRM"]
    B --> W{"Janela de 24h aberta?"}
    W -- "Não" --> M["Envia o modelo definido em Fora da janela"]
    W -- "Sim" --> C{"Transição da Conversa"}
    M --> C
    C -- "Responde Sim" --> D["Fluxo de comparação de CRM"]
    C -- "Responde Não" --> E["Fluxo de educação"]
    C -- "Sem resposta no tempo limite ou em dúvida" --> F["Fluxo de apoio com pergunta mais simples"]
```

**Onde há inferência**: a posição da checagem de janela antes da conversa é minha leitura da regra "fora da janela a IA não envia mensagens automaticamente" (INF). Como a IA classifica a resposta numa transição não é documentado (NV). Na nova versão, o comportamento do agente passou para a tela Agentes; onde se escolhe o modelo hoje não está documentado (NV, [art. 17604347](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint)).

### 6.8 Confirmação de consulta com botões, remarcação e pós-consulta (caso de clínicas)

**Fonte**: [art. 18548537](https://ajuda.clint.digital/pt-BR/articles/18548537-a-clint-e-um-crm-com-ia-que-confirma-consultas-e-automatiza-agendamentos-e-atendimento-da-clinica-pelo-whatsapp) (DOC-P, 23/11/2026), que remete ao passo a passo do [art. 15436623](https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data) (DOC).

**Passo a passo descrito**

1. A data da consulta fica num campo de data do paciente, preenchido pelo agente de IA ao agendar, pela recepção ou por integração. Esse campo dispara a confirmação.
2. Antes da consulta (ex.: 24 horas), sai um modelo aprovado pela Meta com os botões **Confirmar**, **Remarcar** e **Cancelar**, em horário fixo e só nos dias escolhidos.
3. Quem confirma passa para a etapa "Confirmado".
4. Quem pede para remarcar fala com o agente de IA, que oferece horários livres.
5. Quem não responde recebe um segundo lembrete e depois vai para a fila da recepção.
6. Quem falta entra numa automação de resgate; a mesma data dispara o pós-consulta (ex.: retorno de 6 meses).

```mermaid
flowchart TD
    A["Campo Data da consulta preenchido por agente, recepção ou integração"] --> B["Gatilho baseado em data: 24h antes, janela de dias e horário"]
    B --> C["Modelo aprovado com botões Confirmar, Remarcar, Cancelar"]
    C --> D{"Resposta do paciente"}
    D -- "Confirmar" --> E["Mover para etapa Confirmado"]
    D -- "Remarcar" --> F["Agente de IA oferece horários livres e marca nova data"]
    F --> G["Campo de data muda e o agendamento do gatilho é atualizado"]
    D -- "Cancelar" --> H["Funil atualizado, horário livre para a recepção"]
    D -- "Sem resposta" --> I["Segundo lembrete"]
    I --> J{"Respondeu?"}
    J -- "Não" --> K["Conversa vai para a fila da recepção"]
    J -- "Sim" --> D
    L["Paciente faltou"] --> M["Automação de resgate com mensagem para remarcar"]
    N["Mesma data, offset depois"] --> O["Pós-consulta, ex. retorno de 6 meses"]
```

**Onde há inferência**: o artigo é promocional e não diz quais blocos fazem cada passo. Como o nó de WhatsApp ramifica por botão clicado não está documentado em nenhum artigo de automação (NV); os caminhos documentados do nó são entrega, falha e falta de resposta. Uma pista: na API, o toque num botão de resposta chega ao chat como mensagem com o título do botão (DOC, [API `post_v2-messages-buttons`](https://clint-api.readme.io/reference/post_v2-messages-buttons)), o que permitiria tratar "Confirmar" com o gatilho **Contato envia uma mensagem** e o comparador **É** (INF). A atualização do agendamento quando o agente remarca (G) vem da regra do gatilho baseado em data (DOC, [art. 15436623](https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data)) aplicada ao caso (INF). Como "faltou" é detectado e vira gatilho não é dito (NV): o único registro de falta documentado é a marcação manual de no-show ([art. 8645099](https://ajuda.clint.digital/pt-BR/articles/8645099-como-marcar-no-show-na-clint)).

### 6.9 Hipótese de adaptação A: cadência pré-casamento por data do evento, com remarcação

> **Exemplo de adaptação para o Studio Gestão, não funcionalidade da Clint.** Combina blocos documentados da Clint num caso de noivas. Os nomes de campos, etapas e mensagens são ilustrativos. É candidato a adaptação; não presume nada sobre o que o Studio Gestão já faz.

**Ideia**: cada marco antes e depois do casamento vira um fluxo curto com o seu próprio **Gatilho baseado em data**, todos lendo o mesmo campo "Data do casamento" no negócio da noiva. Assim, quando o casamento é remarcado, cada agendamento se atualiza sozinho (regra documentada do gatilho, [art. 15436623](https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data)), sem depender de o contato "entrar de novo" num atraso, que é a limitação do exemplo 6.5.

**Passo a passo proposto**

1. Campo personalizado "Data do casamento" (data e hora) no negócio, preenchido pela atendente ou pela IA no mapeamento de campos (blocos documentados: [art. 15436623](https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data), [art. 12044946](https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao)).
2. Fluxo "D-90 Prova": Gatilho baseado em data, 90 dias antes, janela segunda a sábado em horário comercial. Condição de negócio **Status** = ganho, para só falar com quem fechou contrato. Envio de WhatsApp com modelo de Utilidade (R$ 0,05 por entrega, contra R$ 0,54 de Marketing, [art. 17234890](https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas)) convidando para agendar a prova, com **Se o contato não responder** em 24 horas. Sem resposta: **Mover para etapa** "Prova a agendar" e **Mudar setor e atendente** para a atendente responsável. Número inválido: **Adicionar tag** "telefone inválido".
3. Fluxo "D-7 Confirmação": mesmo desenho, mensagem de confirmação de horário e local.
4. Fluxo "D-1 Lembrete": mensagem curta; em paralelo, **Mudar status do atendimento** para Aberto, para a equipe ver a conversa na fila.
5. Fluxo "D+1 Pós-evento": pedido de fotos e avaliação; **Mover para origem** "Pós-venda" (bloco documentado, [art. 14978681](https://ajuda.clint.digital/pt-BR/articles/14978681-como-mover-contatos-de-origem-em-automacoes)).
6. Fluxo "Aniversário de casamento": Gatilho baseado em data com **repetição anual**, offset **no dia**.
7. Fluxo "Remarcação": gatilho **Campo** > **Valor do campo foi alterado** em "Data do casamento", com condição de tag "data confirmada" **Contém**, para não confundir o primeiro preenchimento com uma remarcação. Envia confirmação da nova data e **Adicionar tag** "remarcado".

```mermaid
flowchart TD
    DATA["Campo do negócio: Data do casamento"]
    DATA --> G90["Gatilho baseado em data: 90 dias antes"]
    DATA --> G7["Gatilho baseado em data: 7 dias antes"]
    DATA --> G1["Gatilho baseado em data: 1 dia antes"]
    DATA --> GP["Gatilho baseado em data: 1 dia depois"]
    DATA --> GA["Gatilho baseado em data: no dia, repetição anual"]

    G90 --> S90{"Condição Negócio: Status ganho?"}
    S90 -- "Não" --> F90["Fim"]
    S90 -- "Sim" --> W90["WhatsApp modelo Utilidade: agendar prova, Se o contato não responder em 24 horas"]
    W90 -- "Respondeu" --> R90["Atendente ou agente de IA conduz o agendamento"]
    W90 -- "Não respondeu" --> M90["Mover para etapa Prova a agendar e Mudar setor e atendente"]
    W90 -- "Número inválido" --> T90["Adicionar tag telefone inválido"]

    G7 --> W7["WhatsApp: confirmação de horário e local"]
    G1 --> W1["WhatsApp: lembrete do dia seguinte"]
    W1 --> A1["Mudar status do atendimento: Aberto"]
    GP --> WP["WhatsApp: pedido de fotos e avaliação"]
    WP --> OP["Mover para origem Pós-venda"]
    GA --> WA["WhatsApp: mensagem de aniversário de casamento"]

    REM["Gatilho Campo: Valor do campo foi alterado em Data do casamento"] --> CT{"Condição Tag: data confirmada Contém?"}
    CT -- "Sim" --> WR["WhatsApp: confirma a nova data"]
    WR --> TR["Adicionar tag remarcado"]
    CT -- "Não" --> TC["Adicionar tag data confirmada"]
    DATA -. "nova data reagenda D-90, D-7, D-1, D+1 e anual" .-> G90
```

**Classificação das peças**

| Peça | Classificação | Fonte |
|---|---|---|
| Gatilho baseado em data com offset, janela, repetição anual e atualização automática ao mudar o campo | DOC | [art. 15436623](https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data) |
| Condição de negócio Status | DOC | [art. 15182869](https://ajuda.clint.digital/pt-BR/articles/15182869-como-usar-a-condicao-de-negocio-em-automacoes) |
| Nó de WhatsApp com Se o contato não responder e caminho de número inválido | DOC | [art. 16107937](https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp) |
| Mover para etapa, Mudar setor e atendente, Adicionar tag, Mover para origem, Mudar status do atendimento | DOC | [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer), [art. 14978681](https://ajuda.clint.digital/pt-BR/articles/14978681-como-mover-contatos-de-origem-em-automacoes), [art. 16110916](https://ajuda.clint.digital/pt-BR/articles/16110916-como-mudar-o-status-do-atendimento-em-fluxos-de-automacao) |
| Gatilho de campo alterado | DOC | [art. 14978921](https://ajuda.clint.digital/pt-BR/articles/14978921-como-usar-o-gatilho-de-campos-em-automacoes) |
| Usar a tag "data confirmada" para distinguir primeiro preenchimento de remarcação | INF (desenho meu) | |
| Dividir a cadência em vários fluxos curtos em vez de um fluxo longo com atrasos | INF (desenho meu) | |
| Se o gatilho de campo dispara no primeiro preenchimento | NV | [art. 14978921](https://ajuda.clint.digital/pt-BR/articles/14978921-como-usar-o-gatilho-de-campos-em-automacoes) |
| Se o D-90 dispara quando o contrato é fechado com menos de 90 dias de antecedência (data já passada para aquele offset) | NV | [art. 15436623](https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data) |

**Riscos documentados que afetam esta adaptação**: uma resposta da atendente pelo chat suspende as automações do contato por 30 minutos e interrompe de vez os fluxos em andamento ([art. 12070107](https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico)); com fluxos curtos por marco, isso afeta só o marco em curso, e os próximos marcos continuam agendados pelo gatilho de data (INF). Saldo zerado suspende fluxos que enviam modelos ([art. 17234890](https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas)).

### 6.10 Hipótese de adaptação B: follow-up de orçamento de madrinhas

> **Exemplo de adaptação para o Studio Gestão, não funcionalidade da Clint.** Mesma ressalva do exemplo anterior.

**Ideia**: quando a atendente envia o orçamento de um grupo de madrinhas e move o negócio para a etapa "Orçamento enviado", a automação faz até três retomadas espaçadas, para só quem não respondeu, e devolve o caso para uma pessoa quando a cliente responde ou quando as tentativas acabam.

**Passo a passo proposto**

1. Gatilho de negócio de etapa ("Negócio mudou de etapa" ou "Negócio entrou na etapa", rótulo a confirmar) na origem "Madrinhas", etapa "Orçamento enviado" ([art. 11146305](https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint), [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo)).
2. Condição **Horário atual**, **Horário do dia** **Entre** 09:00 e 19:00, segunda a sábado. Fora do horário: **Atraso** **Esperar um tempo** até a manhã seguinte (aproximação; o atraso de tempo fixo não tem janela documentada).
3. Envio de WhatsApp 1 (modelo, já que a janela de 24h pode ter fechado), com **Se o contato não responder** em 24 horas.
4. Sem resposta: **Atraso** **Esperar um tempo** de 2 dias, envio 2 com novo prazo de 24 horas.
5. Sem resposta: **Atraso** de 4 dias, envio 3 com prazo de 24 horas (fecha a sequência 1, 3 e 7 dias sugerida em [art. 18621500](https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp)).
6. Sem resposta após o terceiro envio: **Mover para etapa** "Sem retorno" e **Adicionar tag** "follow-up esgotado". A decisão de marcar como perdido fica com uma pessoa, já que motivo de perda por automação não é documentado.
7. Em qualquer resposta: **Mudar setor e atendente** (setor Madrinhas, atendente responsável) e **Mudar status do atendimento** para Aberto. Opcionalmente, um bloco **Conversação** com agente de IA para tirar dúvidas de preço e pacote antes de passar para a pessoa.
8. Número inválido em qualquer envio: tag "telefone inválido".
9. Acompanhar pelos **Insights**: quantas responderam em cada envio e quantas ainda aguardam nos atrasos ([art. 12601916](https://ajuda.clint.digital/pt-BR/articles/12601916-insights-em-automacoes)).

```mermaid
flowchart TD
    A["Gatilho: negócio entra na etapa Orçamento enviado, origem Madrinhas"] --> B{"Horário atual: Entre 09:00 e 19:00, segunda a sábado?"}
    B -- "Não" --> B2["Atraso: Esperar um tempo até a manhã seguinte"]
    B -- "Sim" --> W1
    B2 --> W1["WhatsApp 1, modelo: retomada do orçamento, Se o contato não responder em 24 horas"]
    W1 -- "Respondeu" --> H["Mudar setor e atendente: Madrinhas, e Mudar status do atendimento: Aberto"]
    W1 -- "Número inválido" --> INV["Adicionar tag telefone inválido"]
    W1 -- "Não respondeu" --> D2["Atraso: Esperar um tempo, 2 dias"]
    D2 --> W2["WhatsApp 2, Se o contato não responder em 24 horas"]
    W2 -- "Respondeu" --> H
    W2 -- "Número inválido" --> INV
    W2 -- "Não respondeu" --> D3["Atraso: Esperar um tempo, 4 dias"]
    D3 --> W3["WhatsApp 3, Se o contato não responder em 24 horas"]
    W3 -- "Respondeu" --> H
    W3 -- "Número inválido" --> INV
    W3 -- "Não respondeu" --> P["Mover para etapa Sem retorno e Adicionar tag follow-up esgotado"]
    H -. "opcional" .-> IA["Conversação com agente de IA antes da pessoa assumir"]
    X["Atendente responde pelo chat"] -. "suspende 30 min e interrompe o fluxo" .-> D2
```

**Classificação das peças**

| Peça | Classificação | Fonte |
|---|---|---|
| Gatilho de etapa por origem | DOC e DEMO; rótulo exato NV | [art. 11146305](https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint), [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo) |
| Condição Horário atual | DOC | [art. 15607272](https://ajuda.clint.digital/pt-BR/articles/15607272-condicao-por-horario-atual-nas-automacoes) |
| Atraso Esperar um tempo | DOC | [art. 15460229](https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo) |
| Prazo Se o contato não responder em horas e caminho de número inválido | DOC | [art. 16107937](https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp) |
| Mover para etapa, Adicionar tag, Mudar setor e atendente, Mudar status do atendimento | DOC | [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer), [art. 16110916](https://ajuda.clint.digital/pt-BR/articles/16110916-como-mudar-o-status-do-atendimento-em-fluxos-de-automacao) |
| Bloco Conversação com agente de IA | DOC (versão anterior) | [art. 12044946](https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao) |
| Resposta da atendente interrompe o fluxo | DOC | [art. 12070107](https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico) |
| Uso de "Esperar um tempo" como substituto de janela de horário | INF (aproximação minha) | |
| Alternativa: gatilho **Tempo na etapa** em "Orçamento enviado" para um fluxo separado de último contato | DOC para o gatilho; INF para o uso | [art. 15345388](https://ajuda.clint.digital/pt-BR/articles/15345388-como-usar-gatilho-de-tempo-na-etapa) |
| Alternativa: gatilho de follow-up por silêncio, se estiver disponível na conta | DOC-P | [art. 18621500](https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp) |

**Custos a considerar**: retomada de orçamento tende a ser classificada como Marketing pela Meta (R$ 0,54 por entrega no Brasil), e a Meta pode reclassificar Utilidade como Marketing se houver conteúdo promocional (DOC, [art. 17234890](https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas)). Três envios por madrinha sem resposta somam até R$ 1,62 por negócio (cálculo meu a partir da tabela).

---

## 7. Contradições e pontos a confirmar em conta de teste

**Contradições entre fontes**

1. **Nome e quantidade dos gatilhos de etapa.** O artigo antigo cita "Negócio mudou de etapa"; a captura de março de 2026 mostra "Negócio entrou na etapa"; o webhook de saída da origem tem os dois ("Negócio entrou na etapa" e "Qualquer mudança de etapa"). Confirmar se a automação tem um ou dois gatilhos de etapa e se dispara ao voltar de etapa. [art. 11146305](https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint), [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo), [art. 6495685](https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook)
2. **Gatilhos que só existem em captura.** "Dono do negócio" e "Tag removida" aparecem só na captura, e as categorias Atividades e Campanha aparecem em cinza ou somem. Confirmar o que está liberado hoje. [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo)
3. **Lista de gatilhos e condições do artigo antigo.** O art. 11146305 (data de 17/03/2026) diz que só há dois tipos de gatilho (WhatsApp e Negócios) e uma condição (tag) que "cessa" o fluxo. Os artigos posteriores mostram muito mais. [art. 11146305](https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint), [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo)
4. **Criar negócio cria ou atualiza?** 2025: cria novo e não atualiza. 2026: se já existir negócio vinculado, apenas atualiza. A API impede dois negócios do mesmo contato na mesma origem ao mover. [art. 11672609](https://ajuda.clint.digital/pt-BR/articles/11672609-boas-praticas-em-automacoes), [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer), [API `post_v1-deals-id`](https://clint-api.readme.io/reference/post_v1-deals-id)
5. **Reativação depois de falta de saldo.** Automática (art. 12884043) contra "é só publicá-las novamente" (art. 17234890, mais novo). [art. 12884043](https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo), [art. 17234890](https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas)
6. **Limiar da pausa por saldo.** "R$ 0,00 ou menos", "negativo" e "chega a zero" em três artigos. [art. 12578508](https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e), [art. 12884043](https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo), [art. 17234890](https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas)
7. **Quais blocos pausam por saldo.** IA, Voz e SMS (art. 12578508); Voz, SMS, SMS Flash e IA (art. 12884043); também modelos de WhatsApp (art. 17234890). [art. 12578508](https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e), [art. 12884043](https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo), [art. 17234890](https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas)
8. **Escopo da Carteira.** "Exclusivamente dentro de fluxos de Automação" (art. 12578508) contra cobrança também de mensagens do Atendimento e das Campanhas (art. 17234890). [art. 12578508](https://ajuda.clint.digital/pt-BR/articles/12578508-carteira-clint-o-que-e), [art. 17234890](https://ajuda.clint.digital/pt-BR/articles/17234890-quanto-custam-as-mensagens-do-whatsapp-oficial-e-como-sao-cobradas)
9. **Preço e inclusão do módulo.** Adicional de R$ 299,00/mês com 1 agente (2025) contra "já vêm no plano" (2026) e "10 automações" no BASIC no site. [art. 12044652](https://ajuda.clint.digital/pt-BR/articles/12044652-como-contratar-o-modulo-de-automacoes-na-clint), [art. 18621500](https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp), [site, /planos](https://www.useclint.com/planos)
10. **Unidade de cobrança da IA.** Por mensagem enviada pela IA no fluxo contra por sessão (artigos promocionais de 2026). [art. 12069761](https://ajuda.clint.digital/pt-BR/articles/12069761-como-funciona-a-cobranca-de-interacoes-de-ia), [art. 18669172](https://ajuda.clint.digital/pt-BR/articles/18669172-a-clint-e-um-crm-com-ia-que-substitui-o-chatbot-do-whatsapp-por-agente-de-ia)
11. **Suspensão automática.** Em 2025 "não existe" (contexto de spam); em 2026 existe a de 30 minutos ao responder pelo chat. [art. 11672609](https://ajuda.clint.digital/pt-BR/articles/11672609-boas-praticas-em-automacoes), [art. 12070107](https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico)
12. **Escopo da suspensão por contato.** Só fluxos com bloco de WhatsApp podem ser suspensos, mas "todas as automações" do contato são suspensas. [art. 12070107](https://ajuda.clint.digital/pt-BR/articles/12070107-como-suspender-as-automacoes-para-um-contato-especifico)
13. **Tag do contato ou do negócio.** Condição e ação de tag falam ora em contato, ora em negócio. [art. 11146305](https://ajuda.clint.digital/pt-BR/articles/11146305-como-funciona-o-modulo-de-automacoes-na-clint), [art. 14047895](https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos), [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer)
14. **Comparadores de campo.** Gatilho cita "é maior que"; condição só tem Contém, Não contém, Igual, Diferente, Está vazio, Não está vazio; filtro do pipeline não tem "igual". [art. 14978921](https://ajuda.clint.digital/pt-BR/articles/14978921-como-usar-o-gatilho-de-campos-em-automacoes), [art. 14047895](https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos), [art. 6662705](https://ajuda.clint.digital/pt-BR/articles/6662705-como-filtrar-na-pipeline)
15. **Entidade dos campos de data.** Atraso aceita contato, negócio ou organização; gatilho de data só contato ou negócio; a mesma entidade se chama "Empresas" na condição e "Organização" nas atividades. [art. 15460229](https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo), [art. 15436623](https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data), [art. 14047895](https://ajuda.clint.digital/pt-BR/articles/14047895-condicoes-em-automacoes-como-segmentar-seus-fluxos), [art. 5120130](https://ajuda.clint.digital/pt-BR/articles/5120130-como-criar-alterar-e-utilizar-variaveis-nas-atividades)
16. **Prazos de "sem resposta".** Minutos ou horas no nó de WhatsApp; 1 minuto a 30 dias no follow-up promocional; minutos, horas ou dias na IA. Podem ser recursos diferentes. [art. 16107937](https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp), [art. 18621500](https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp), [art. 12044946](https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao)
17. **Webhook de saída: POST ou GET?** A ação da automação só documenta POST; a integração da origem aceita GET ou POST e se desativa após 3 falhas. Confirmar se são mecanismos separados e como a ação de automação trata falha. [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer), [art. 6495685](https://ajuda.clint.digital/pt-BR/articles/6495685-como-integrar-a-clint-com-outras-plataformas-via-webhook)
18. **Remoção de modelo usado em automação.** Artigo de 2025: **Excluir e Suspender** suspende os fluxos na hora. Artigo de 2026: a Clint avisa quais fluxos serão impactados e a exclusão é irreversível. [art. 12885024](https://ajuda.clint.digital/pt-BR/articles/12885024-como-remover-um-modelo-de-mensagem-de-whatsapp-oficial-na-clint), [art. 15503467](https://ajuda.clint.digital/pt-BR/articles/15503467-como-gerenciar-seus-modelos-de-mensagem-diretamente-na-clint-sem-precisar-acessar-o-gerenciador-da-meta)
19. **Insights.** A visão geral cita "quem iniciou, concluiu ou abandonou o fluxo"; o artigo detalhado não traz essa métrica. [art. 12844101](https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral), [art. 12601916](https://ajuda.clint.digital/pt-BR/articles/12601916-insights-em-automacoes)
20. **Mensagem de voz.** O texto manda escolher "Não limitar período" justamente para limitar o horário (lógica invertida). [art. 12771974](https://ajuda.clint.digital/pt-BR/articles/12771974-como-incluir-envio-de-mensagem-de-voz-em-fluxos-de-automacao)
21. **SMS com 1060 caracteres.** Valor atípico, possível erro de digitação. [art. 12770254](https://ajuda.clint.digital/pt-BR/articles/12770254-como-incluir-envio-de-sms-sms-flash-em-fluxos-de-automacao)
22. **Caminhos de menu.** "Menu superior", "menu lateral", "módulo de Negócios"; "Adicionar gatilho", "+ Novo gatilho" e "Gatilho". Parte é diferença entre a versão anterior e a nova (seção 1.2). [art. 15345388](https://ajuda.clint.digital/pt-BR/articles/15345388-como-usar-gatilho-de-tempo-na-etapa), [art. 15502817](https://ajuda.clint.digital/pt-BR/articles/15502817-automacao-nova-condicao-possui-nao-possui-negocio), [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint)

**Pontos a confirmar em conta de teste**

23. Lista completa de gatilhos por família na nova versão, incluindo o rótulo do gatilho de silêncio do lead e as categorias Atividades e Campanha. [art. 12893406](https://ajuda.clint.digital/pt-BR/articles/12893406-gatilhos-em-automacoes-veja-como-configurar-acoes-que-iniciam-um-fluxo), [art. 18621500](https://ajuda.clint.digital/pt-BR/articles/18621500-a-clint-e-um-crm-com-ia-que-faz-follow-up-automatico-e-nao-deixa-o-lead-esfriar-no-whatsapp)
24. Comportamento de **Iniciar outra automação** (o fluxo de origem continua? o contexto passa?) e do **Randomizador** (percentuais, quantos ramos). [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint)
25. Existência de ações de criar atividade, enviar e-mail, notificar usuário interno, remover tag e trocar dono do negócio. [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint), [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer)
26. Como o nó de WhatsApp ramifica por botão de modelo clicado (Confirmar, Remarcar, Cancelar) e como funciona **Salvar dados** e o seu prazo de expiração. [art. 16107937](https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp), [art. 18548537](https://ajuda.clint.digital/pt-BR/articles/18548537-a-clint-e-um-crm-com-ia-que-confirma-consultas-e-automatiza-agendamentos-e-atendimento-da-clinica-pelo-whatsapp)
27. Ação **Enviar webhook**: payload, cabeçalhos, autenticação, timeout, retentativas e registro de falha. [art. 11970306](https://ajuda.clint.digital/pt-BR/articles/11970306-acoes-em-automacoes-veja-tudo-o-que-e-possivel-fazer)
28. Reentrada: o mesmo contato pode estar duas vezes no mesmo fluxo? O gatilho dispara de novo enquanto ele espera num atraso? Uma ação da própria automação (Mover para etapa, Salvar campos) dispara outros fluxos? Há proteção contra laço? [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint)
29. A regra "o último fluxo iniciado prevalece" vale só para IA no mesmo dispositivo ou para qualquer envio? Vale no Instagram? O fluxo estacionado pode ser retomado? [art. 12044946](https://ajuda.clint.digital/pt-BR/articles/12044946-como-incluir-conversacao-por-ia-no-seu-fluxo-de-automacao)
30. Desativar uma automação descarta ou mantém quem está esperando num atraso? E a suspensão por saldo? [art. 12844101](https://ajuda.clint.digital/pt-BR/articles/12844101-modulo-de-automacoes-visao-geral), [art. 12884043](https://ajuda.clint.digital/pt-BR/articles/12884043-o-que-acontece-com-suas-automacoes-quando-o-saldo-da-carteira-clint-esta-negativo)
31. Gatilho baseado em data: registros que já tinham a data antes da publicação entram no agendamento? O que acontece com data já passada ou com offset que cai no passado? [art. 15436623](https://ajuda.clint.digital/pt-BR/articles/15436623-como-usar-gatilho-baseado-em-data)
32. Gatilho de campo: dispara no primeiro preenchimento ou só em alteração de um valor existente? Dispara quando a própria automação grava o campo? [art. 14978921](https://ajuda.clint.digital/pt-BR/articles/14978921-como-usar-o-gatilho-de-campos-em-automacoes)
33. Tempo na etapa: o relógio reinicia se o negócio sai e volta à etapa? [art. 15345388](https://ajuda.clint.digital/pt-BR/articles/15345388-como-usar-gatilho-de-tempo-na-etapa)
34. Operadores de cada condição de negócio (Data de criação, Tempo na etapa) e semântica entre grupos de condições (E ou OU). [art. 15182869](https://ajuda.clint.digital/pt-BR/articles/15182869-como-usar-a-condicao-de-negocio-em-automacoes)
35. Onde fica o "histórico da automação" e se existe log por contato e por execução. [art. 15263583](https://ajuda.clint.digital/pt-BR/articles/15263583-como-utilizar-a-acao-enviar-conversao-para-meta-ads-nas-automacoes-da-clint)
36. Versionamento: dá para ver diferenças ou restaurar versão? O que acontece com contato parado num bloco apagado? [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint)
37. Voz fora do **Período de Envio**: espera ou descarta? [art. 12771974](https://ajuda.clint.digital/pt-BR/articles/12771974-como-incluir-envio-de-mensagem-de-voz-em-fluxos-de-automacao)
38. Limites de quantidade: fluxos por conta (o site fala em 10 no BASIC), blocos por fluxo, execuções por minuto. [site, /planos](https://www.useclint.com/planos)
39. Nome exato da permissão necessária para criar automação. [art. 13892138](https://ajuda.clint.digital/pt-BR/articles/13892138-como-criar-um-novo-fluxo-de-automacao-na-clint)
40. Onde se escolhe hoje o modelo de IA e a criatividade, já que na nova versão o comportamento do agente fica na tela Agentes. [art. 17604347](https://ajuda.clint.digital/pt-BR/articles/17604347-qual-e-a-diferenca-entre-a-versao-anterior-e-a-nova-versao-da-clint), [art. 13455783](https://ajuda.clint.digital/pt-BR/articles/13455783-modelos-de-ia-e-temperatura-para-suas-automacoes-na-clint)
41. Se a cobrança de IA hoje é por mensagem ou por sessão, e se o teto de gasto do agente também pausa o fluxo de automação. [art. 12069761](https://ajuda.clint.digital/pt-BR/articles/12069761-como-funciona-a-cobranca-de-interacoes-de-ia), [art. 18669172](https://ajuda.clint.digital/pt-BR/articles/18669172-a-clint-e-um-crm-com-ia-que-substitui-o-chatbot-do-whatsapp-por-agente-de-ia)
42. Valor máximo do prazo **Se o contato não responder** e do **Atraso** **Esperar um tempo**. [art. 16107937](https://ajuda.clint.digital/pt-BR/articles/16107937-como-tratar-mensagens-nao-entregues-pela-meta-e-contatos-sem-resposta-nas-automacoes-de-whatsapp), [art. 15460229](https://ajuda.clint.digital/pt-BR/articles/15460229-atrasos-em-automacoes-como-pausar-seu-fluxo-no-momento-certo)
