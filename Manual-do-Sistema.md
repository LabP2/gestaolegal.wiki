Manual de uso do Gestão Legal, atualizado para a **versão 3.5.462** em 06/12/2026. As capturas das seções 1 a 14 foram refeitas em 06/12/2026, em alta resolução, num ambiente local com dados fictícios. As capturas das seções 15 e 16, e as que ilustram o DJEN nas demais seções, são de 20/11/2026, também com dados fictícios. Se algo estiver diferente na sua instalação, [avise](https://github.com/LabP2/gestaolegal/wiki/Como-reportar-erros-ou-sugerir-melhorias).

Quem pode fazer cada coisa está em [Permissões de Usuários](https://github.com/LabP2/gestaolegal/wiki/Permissões-de-Usuários). Quando uma ação for restrita a alguns papéis, o manual avisa.

| # | Sumário |
|---|---|
| 1 | [Primeiros passos](#user-content-1-primeiros-passos) |
| 2 | [Atendidos e assistidos](#user-content-2-atendidos-e-assistidos) |
| 3 | [Fila de atendimento](#user-content-3-fila-de-atendimento) |
| 4 | [Orientações jurídicas](#user-content-4-orientações-jurídicas) |
| 5 | [Assistências judiciárias](#user-content-5-assistências-judiciárias) |
| 6 | [Casos](#user-content-6-casos) |
| 7 | [Eventos](#user-content-7-eventos) |
| 8 | [Lembretes e histórico](#user-content-8-lembretes-e-histórico) |
| 9 | [Notificações](#user-content-9-notificações) |
| 10 | [Plantão](#user-content-10-plantão) |
| 11 | [Arquivos](#user-content-11-arquivos) |
| 12 | [Relatórios](#user-content-12-relatórios) |
| 13 | [Usuários](#user-content-13-usuários) |
| 14 | [Unidades](#user-content-14-unidades) |
| 15 | [Processos e partes sem triagem](#user-content-15-processos-e-partes-sem-triagem) |
| 16 | [DJEN — Diário de Justiça Eletrônico Nacional](#user-content-16-djen) |

## 1. Primeiros passos

### 1.1 Entrar no sistema

Informe o e-mail cadastrado e a senha. Se a instalação for nova e ainda não existir nenhum usuário, veja o [Manual de Instalação](https://github.com/LabP2/gestaolegal/wiki/Manual-de-Instalação#user-content-4-primeiro-acesso).

![Tela de entrada](images/login.png)

### 1.2 Esqueci minha senha

1. Na tela de entrada, clique em **Esqueci minha senha**;
2. Informe o e-mail cadastrado e clique em **Enviar link de redefinição**;
3. Abra o e-mail que chegou e clique no endereço indicado;
4. Escolha a senha nova (mínimo de 8 caracteres) e confirme.

![Pedido de recuperação de senha](images/esqueci-a-senha.png)

O link **vale por uma hora e serve uma única vez**. Depois disso, ou se ele já tiver sido usado, peça outro. A mensagem de confirmação é sempre a mesma, exista ou não uma conta com aquele e-mail — é assim de propósito, para que ninguém descubra quem tem cadastro.

![Escolha da senha nova](images/redefinir-senha.png)

### 1.3 A tela inicial

A tela inicial reúne atalhos para as áreas do sistema. Cada pessoa vê só os atalhos que o seu papel acessa, e **Notificações** mostra quantos avisos ainda não foram lidos.

![Tela inicial](images/home.png)

### 1.4 NPJ e unidade ativa

O cabeçalho mostra, à esquerda do seletor de unidade, a sigla e o nome do núcleo de prática jurídica (NPJ) a que a sua conta pertence — na DAJ, **DAJ · Divisão de Assistência Judiciária**. O NPJ vem da própria conta: não há nada a escolher no login, e você só vê os dados do seu NPJ. Os textos que antes diziam "DAJ" de forma fixa passam a usar a sigla do seu NPJ.

![Cabeçalho com a sigla e o nome do NPJ, o seletor de unidade e o sino de notificações](images/npj-cabecalho.png)

Confira a unidade no cabeçalho antes de consultar ou cadastrar. Quem tem acesso a mais de uma pode trocá-la no seletor; quem tem apenas uma vê sua sigla. O administrador também precisa estar vinculado à unidade para trabalhar nela.

![Seletor de unidade no canto superior direito, com Todas as unidades, Belo Horizonte e Nova Lima](images/unidades-seletor-bh-nl.png)

*Abra o seletor no canto superior direito para escolher a unidade em que vai trabalhar.*

**Todas as unidades.** Quem tem vínculo com mais de uma unidade ativa vê também a opção **Todas as unidades**, que serve **só para consulta**: casos, atendidos, orientações, assistências, processos, relatórios e dashboard aparecem juntos, e as listas de casos e de atendidos ganham a coluna **Unidade**. Uma faixa no alto lembra que, para cadastrar ou alterar, é preciso escolher uma unidade; os botões de gravação ficam desativados. As telas que dependem de uma unidade (cadastros, plantão, escala, presença, fila e DJEN) pedem a escolha e depois voltam à tela pedida. A exceção é a **Gestão de Usuários**, que funciona nesse modo porque o cadastro do usuário pertence ao NPJ, e não a uma unidade. Unidades inativas ficam de fora.

![Lista de casos em Todas as unidades, com a coluna Unidade e a faixa de só consulta](images/todas-unidades-casos.png)

**Uma conta para as duas unidades.** Cada pessoa tem uma única conta, com o mesmo e-mail de acesso e a mesma senha, e pode estar vinculada a Belo Horizonte (BH), Nova Lima (NL) ou ambas. O administrador define esses vínculos em **Gestão de Usuários**, no campo **Unidades** do cadastro ou da edição. Quem atua nas duas pode alternar entre elas sem sair do sistema nem fazer outro login.

**O perfil é o mesmo nas duas unidades.** O papel do usuário — estagiário, professor, orientador, colaborador ou administrador — define suas permissões e pertence à conta. O vínculo com a unidade define onde ele pode trabalhar. Atualmente, uma mesma conta não pode ter um papel em BH e outro em Nova Lima; trocar a unidade ativa não altera seu papel.

![Cadastro de um estagiário com a função Estagiário de Direito e as unidades Belo Horizonte e Nova Lima selecionadas](images/unidades-cadastro-estagiaria.png)

*Na tela do administrador, a pessoa tem uma única função e vínculo com as duas unidades no mesmo cadastro.*

Atendidos, casos, orientações, assistências judiciárias, fila, escalas, presenças e relatórios seguem a unidade ativa. Arquivos gerais e links de roteiro são compartilhados; notificações pertencem ao destinatário. Um caso pode manter vínculo com um atendido cadastrado em outra unidade.

Ao trocar de unidade nos detalhes ou na edição de um caso ou atendido, o sistema retorna à lista correspondente. Na consulta ou configuração de uma escala, retorna à lista de escalas. A fila é recarregada com os atendimentos da unidade escolhida.

**Exemplo prático — estagiária que atua em BH e Nova Lima:**

1. Ana tem uma conta com o papel **Estagiário de Direito**, vinculada pelo administrador a **BH** e **Nova Lima**.
2. Ao trabalhar em BH, seleciona **BH** no cabeçalho antes de consultar casos, marcar plantões ou registrar presença. Essas atividades ficam no contexto de BH.
3. Quando for trabalhar em Nova Lima, usa a mesma conta e seleciona **Nova Lima**. Passa a consultar os casos e as escalas dessa unidade e registra sua presença nela, mantendo o papel de estagiária.
4. As escalas e as presenças são separadas: uma inscrição ou presença em BH não vale automaticamente para Nova Lima. Ana deve conferir a unidade ativa antes de cada operação.

![A mesma conta após escolher Nova Lima, com a sigla NL no cabeçalho e os casos dessa unidade](images/unidades-estagiaria-nova-lima.png)

*Depois da troca, o cabeçalho mostra NL, a conta continua a mesma e a lista passa a mostrar os casos de Nova Lima.*

Se Ana estivesse vinculada somente a BH, não teria a opção de acessar Nova Lima. Para atuar lá, precisaria pedir ao administrador que acrescentasse esse vínculo ao seu cadastro existente.

### 1.5 Busca geral

O campo no alto de qualquer tela procura ao mesmo tempo em atendidos, casos, orientações jurídicas e usuários. Os resultados de atendidos, casos e orientações respeitam a unidade ativa; a busca de usuários é geral e não aplica o filtro de unidade. A busca ignora acentos e aceita CPF com ou sem pontuação. Use as setas para escolher e Enter para abrir.

![Busca geral](images/busca-geral.png)

***

## 2. Atendidos e assistidos

**Atendido** é quem procura a DAJ. **Assistido** é o atendido cujo questionário socioeconômico foi preenchido e que passou a ser acompanhado.

### 2.1 Cadastrar um atendido

1. No menu lateral, **Plantão › Atendidos e Assistidos**;
2. Clique em **Novo Atendido**;
3. Preencha os dados. O CEP preenche endereço, bairro e cidade sozinho;
4. Se a pessoa representar uma pessoa jurídica constituída, responda **sim** em "PJ constituída" e informe o CNPJ; se quem procurou não for o representante legal, preencha também os dados dele;
5. Clique em **Cadastrar**.

![Cadastro de atendido](images/atendido-novo.png)

**CPF.** O sistema confere os dígitos do CPF (do atendido e do representante legal) e recusa um CPF inválido. Se já existir, na mesma unidade, outro cadastro com o mesmo CPF, o aviso **Já existe um cadastro com este CPF nesta unidade** traz o botão **Abrir cadastro**, que abre o registro existente em outra aba; o que você já preencheu continua na tela. O mesmo CPF pode existir em outra unidade, e o atendido pode ficar sem CPF. Cadastros antigos com CPF inválido ou repetido continuam editáveis: a conferência só acontece quando o CPF é informado ou trocado. O **RG** é opcional.

![Aviso de CPF repetido com o botão Abrir cadastro](images/atendido-cpf-repetido.png)

### 2.2 Consultar e editar

A lista permite buscar por nome ou CPF (com ou sem pontuação), filtrar entre atendidos e assistidos e incluir os inativos. Os ícones à direita de cada linha, na ordem: **ver**, **editar**, **tornar assistido** e **excluir** (esta última só para administradores).

![Lista de atendidos e assistidos](images/atendidos-lista.png)

A tela de detalhe reúne os dados cadastrais, o endereço, os casos e as orientações jurídicas da pessoa.

![Detalhe do atendido](images/atendido-detalhe.png)

Quando o DJEN está habilitado para o NPJ, a tela de detalhe também traz o cartão **Nomes para o DJEN**: outras formas como a pessoa aparece nas publicações (sigla, grafia antiga, nome abreviado). Essas variações entram na busca por parte do DJEN e no filtro **Nome da parte** da lista de processos. Administrador, professor, orientador e colaborador de projeto podem incluir e remover variações.

Atendidos cadastrados pelo atalho de processo sem caso aparecem com o selo **Sem triagem** (seção 15.3).

![Ficha de uma parte sem triagem, com o selo Sem triagem e o cartão Nomes para o DJEN](images/atendido-nomes-djen.png)

### 2.3 Tornar um atendido em assistido

1. Na lista, clique no ícone **Tornar Assistido** na linha da pessoa;
2. Preencha o questionário socioeconômico: escolaridade, renda, moradia, benefícios, veículos, gastos com saúde e demais campos;
3. Clique em **Tornar Assistido**.

![Questionário socioeconômico](images/tornar-assistido.png)

***

## 3. Fila de atendimento

A fila organiza quem chega no dia do plantão da unidade ativa. É obrigatório selecionar um atendido; o sistema registra automaticamente a data de entrada. A senha é gerada pelo sistema conforme o tipo escolhido.

1. **Plantão › Fila de atendimento**;
2. Clique em **Incluir na Fila de Atendimento**; busque e escolha o atendido — se ainda não houver cadastro, faça-o antes (seção 2.1);

   ![Seleção do atendido](images/fila-incluir.png)

3. Escolha o tipo de senha e, se for o caso, marque **Há atendimento da psicologia**:
   - **Normal** — público em geral;
   - **Prioridade** — idosos até 80 anos, pessoas com deficiência, gestantes, lactantes, pessoas com crianças de colo e obesos;
   - **Super Prioridade** — idosos acima de 80 anos.

   O sistema mostra a prévia da senha antes de confirmar. Clique em **Cadastrar e Incluir na Fila**.

   ![Escolha do tipo de senha](images/fila-senha.png)

4. Conforme o atendimento acontece, use as ações da linha para **chamar** ou **tirar da fila**;
5. Quem já foi atendido ou cancelado fica em **Atendidos e cancelados**, que começa recolhido.

A fila mostra sempre o dia de hoje, com as super prioridades primeiro e, em caso de empate, quem chegou antes. As cores das linhas seguem a legenda no alto da tela.

![Fila de atendimento](images/fila-atendimento.png)

***

## 4. Orientações jurídicas

### 4.1 Cadastrar

1. **Plantão › Orientações Jurídicas**;
2. Clique em **Nova Orientação Jurídica**;
3. Escolha a área do direito e a sub-área e descreva a orientação prestada;
4. Em **Atendidos Associados**, clique em **Adicionar Atendidos** e escolha quem recebeu a orientação — não há tela separada para isso, como havia na versão 2.0;
5. Clique em **Criar Orientação Jurídica**.

![Nova orientação jurídica](images/orientacao-nova.png)

### 4.2 Consultar, editar e encaminhar

A lista filtra por área do direito e permite incluir as inativas.

![Lista de orientações jurídicas](images/orientacoes-lista.png)

Na tela de detalhe ficam os dados da orientação e os encaminhamentos feitos: o botão **Encaminhar** liga a orientação a uma assistência judiciária.

![Detalhe da orientação jurídica](images/orientacao-detalhe.png)

A autoria é registrada com o usuário autenticado que cadastra a orientação. Excluir uma orientação é ação de administrador.

***

## 5. Assistências judiciárias

São as instituições parceiras para onde a DAJ encaminha quem não pode atender.

1. **Plantão › Assistências Judiciárias**;
2. **Nova Assistência Judiciária** para cadastrar: nome, endereço, região, telefone, e-mail e as áreas do direito atendidas;
3. A lista filtra por área e por região.

![Lista de assistências judiciárias](images/assistencias-lista.png)

![Cadastro de assistência judiciária](images/assistencia-nova.png)

O encaminhamento de uma orientação jurídica para uma assistência judiciária é feito na tela da orientação (seção 4.2).

***

## 6. Casos

### 6.1 Cadastrar um caso

1. No menu lateral, **Casos › Cadastrar Novo Caso**;
2. Escolha a área do direito, descreva o caso e informe os clientes (atendidos já cadastrados);
3. Indique os responsáveis usando os seletores com busca por nome. **Orientador** oferece orientadores e professores; **Estagiário**, estagiários de Direito; **Colaborador**, colaboradores de projeto e externos. Na edição do caso há ainda o campo **Usuário responsável**, com a lista geral de usuários;
4. Clique em salvar.

![Cadastro de caso](images/caso-novo.png)

Ao cadastrar, o sistema avisa por notificação quem foi indicado como responsável. Depois de salvar, o aviso traz o número do caso criado e a tela dele é aberta; não é preciso salvar de novo.

### 6.2 Consultar

A lista mostra os casos da unidade ativa. **Número do caso** busca o número exato; **Descrição, parte envolvida ou estagiário** faz a busca textual, inclusive pelo nome do estagiário; **Estagiário** filtra por uma pessoa, com busca por nome; **Deferimento** filtra pela situação. Também há **Apenas meus casos**, **Cadastrados por mim** e **Incluir inativos**. O atalho **Meus Casos**, no menu e na tela inicial, já abre a lista filtrada.

![Lista de casos](images/casos-lista.png)

### 6.3 A tela do caso

Mostra a unidade do caso e reúne em um lugar só: dados e responsáveis (orientador, estagiário e colaborador), descrição, clientes, auditoria (quem criou e quem alterou), processos, arquivos, eventos, lembretes e histórico.

![Tela do caso](images/caso-detalhe.png)

### 6.4 Editar, deferir e excluir

**Editar** muda dados, responsáveis e clientes. A **situação do deferimento** — aguardando deferimento, ativo, indeferido, arquivado, solucionado — é alterada nessa mesma tela.

![Edição de caso](images/caso-editar.png)

**Excluir** um caso é ação de administrador, e desativa o registro em vez de apagá-lo: ele deixa de aparecer nas listas, a não ser que **Incluir inativos** esteja marcado.

**Indeferir vários casos de uma vez** é ação de administrador, com uma unidade escolhida no topo:

1. Na lista de casos, marque a caixa à esquerda de cada caso. Casos já indeferidos não têm caixa. **Marcar todos desta página** e **Limpar** ficam na barra que aparece acima da tabela, junto com a contagem de selecionados;
2. Clique em **Indeferir selecionados**;
3. Escreva a **justificativa**, que é obrigatória e vale para todos os casos marcados, e confirme em **Indeferir**.

![Casos marcados na lista, com a barra de seleção e o botão Indeferir selecionados](images/casos-indeferir-selecao.png)

![Confirmação do indeferimento em lote, com a justificativa](images/casos-indeferir-modal.png)

Cada caso passa a **Indeferido**, com a justificativa e um registro no histórico. É tudo ou nada: se algum caso marcado não puder ser alterado, nenhum é. A seleção é desfeita ao mudar a busca, os filtros, a página ou a unidade.

### 6.5 Processos e arquivos

- **Novo Processo** registra número, espécie, vara, link, valores da causa e observações do processo judicial ligado ao caso. O número pode ser digitado com ou sem pontuação; com os 20 dígitos do padrão CNJ, aparece nas listas e nos detalhes como NNNNNNN-DD.AAAA.J.TR.OOOO. O **link** precisa começar com `http://` ou `https://`. Os valores inicial e atual aceitam centavos, por exemplo **1.234,56**. A edição carrega os dados existentes; um número já cadastrado é recusado com a mensagem **Já existe um processo cadastrado com esse número.** Excluir processo é ação de administrador.
- O processo também aparece em **Processos** no menu lateral (seção 15). Com o DJEN habilitado, um processo de caso com número CNJ entra automaticamente no monitoramento, e as publicações dele viram eventos do caso (seção 7.4).
- **Upload**, no cartão Arquivos, anexa um PDF de até 10 MB. Todos os papéis veem e baixam os anexos. Podem anexar: administrador, orientador, professor, estagiário de Direito e colaborador externo. **Substituir** (o ícone do meio) e remover são ações de administrador, orientador e professor, e apagam o arquivo anterior em definitivo. Os botões só aparecem para quem tem a permissão; o mesmo vale para a seção **Arquivos** do cadastro do caso.

### 6.6 Links de roteiro

**Casos › Links de Roteiro** guarda, para cada área do direito, o endereço do documento que orienta a condução dos casos daquela área. Editar é ação de administrador, orientador e colaborador externo.

![Links de roteiro](images/links-roteiro.png)

***

## 7. Eventos

Eventos registram o que acontece no caso: audiências, contatos, documentos, reuniões e outros.

### 7.1 Criar

1. Na tela do caso, clique em **Novo Evento**;
2. Escolha o tipo, descreva o ocorrido, informe a data e o responsável;
3. Se quiser, selecione um ou mais arquivos em **Anexos**. São aceitos PDF, PNG, JPG/JPEG, DOC/DOCX, ODT, RTF e TXT;
4. Clique em **Criar Evento**.

![Novo evento](images/evento-novo.png)

Cada evento criado gera notificação para os envolvidos no caso.

### 7.2 Consultar, filtrar e editar

A tabela de eventos fica na tela do caso, com o seletor **Todos os tipos** para filtrar por tipo. O ícone de olho abre o evento; a partir dele é possível editar e **Adicionar anexos**. Os novos arquivos são acrescentados sem substituir os anteriores. Cada anexo tem download próprio; administrador e autor do evento podem removê-lo individualmente.

Quando aparece **Arquivo indisponível no acervo original**, o registro do anexo foi preservado, mas o arquivo não estava disponível na origem da importação; o botão de download fica desabilitado.

### 7.3 Excluir

O ícone de lixeira remove o evento. **Podem excluir o administrador e quem criou o evento** — para os demais, o sistema recusa a operação. Os anexos são removidos junto.

### 7.4 Eventos vindos do DJEN

Quando uma publicação do DJEN é vinculada a um processo de caso, o sistema cria um evento com a origem **DJEN**. O tipo, a data, a descrição e o caso desse evento vêm da publicação e ficam travados na edição; o ícone de jornal na linha abre a publicação. O seletor **Todas as origens** filtra os eventos manuais ou os do DJEN. Se a publicação for cancelada no DJEN, o selo indica o cancelamento.

![Tabela de eventos do caso com um evento de origem DJEN e o filtro de origem](images/caso-eventos-djen.png)

***

## 8. Lembretes e histórico

**Lembretes** são tarefas ligadas ao caso, atribuídas a alguém com data de aviso. Clique em **Novo Lembrete** na tela do caso, descreva a tarefa, escolha a data e o responsável. Quem foi indicado recebe uma notificação.

![Novo lembrete](images/lembrete-novo.png)

**Histórico** é o registro automático do que aconteceu com o caso — criação, alterações e deferimento —, com autor e data. Não é editável.

***

## 9. Notificações

O sino no alto da tela e o item **Notificações** no menu levam à lista de avisos: casos em que você foi incluído, eventos novos, lembretes atribuídos a você, a abertura do plantão e, com o DJEN habilitado, as publicações novas ou canceladas nos casos de que você participa.

![Lista de notificações](images/notificacoes.png)

Os avisos do DJEN têm o selo **djen** e o título **Nova publicação no DJEN no caso N**. A equipe do caso recebe um aviso por caso a cada captura, com o trecho inicial da publicação.

![Notificações de publicações do DJEN para o estagiário do caso](images/notificacoes-djen.png)

- O **envelope fechado e o fundo destacado** marcam as não lidas; o envelope aberto, as já lidas. Abrir o aviso o marca como lido.
- **Abrir** leva ao caso, ao evento ou à escala do plantão, conforme o aviso.
- **Marcar todas como lidas** limpa a marcação de tudo o que está na visão atual.
- O ícone de caixa **arquiva** o aviso: ele sai da lista sem ser apagado.
- **Arquivar lidas** arquiva de uma vez tudo o que já foi lido.
- Os três botões — **Ativas**, **Arquivadas** e **Todas** — trocam a visão. A lista abre em Ativas, escondendo as arquivadas.

![Notificações arquivadas](images/notificacoes-arquivadas.png)

***

## 10. Plantão

### 10.1 Escala

**Plantão › Escalas de Plantão** lista as escalas da unidade ativa, com nome, prazo de inscrição (horário de Brasília), dias e situação: **Inscrições futuras**, **Inscrições abertas**, **Inscrições encerradas**, **Cancelada** ou **Legado — somente consulta**. Use o ícone de olho (**Ver escala**) para abrir o calendário.

![Lista de escalas de plantão](images/plantao-escalas.png)

Na escala escolhida, o calendário mostra o mês. Os dias com contorno **verde** estão abertos e têm vaga; os de contorno **vermelho** já se esgotaram. Clique no dia desejado — o painel do lado mostra quem já está escalado e quantas vagas restam —, escolha a marcação em **Dia do plantão** (1º ou 2º) e clique em **Selecionar data**. Os dias que você marcou aparecem em **Seus dias de plantão**, de onde também podem ser desmarcados.

![Escala do plantão](images/plantao-escala.png)

As inscrições próprias podem ser alteradas dentro do prazo; administrador e colaborador de projeto também podem ajustar suas próprias inscrições fora dele. O fim das inscrições mantém a escala disponível para consulta e conferência de presença. Limites de dias por pessoa e vagas são contados por escala.

### 10.2 Criar, configurar e cancelar escalas

Ação de administrador e colaborador de projeto:

1. Na lista **Escalas de Plantão**, clique em **Nova escala**;
2. Preencha **Nome da escala**, selecione ao menos um dia de atendimento e informe **Início das inscrições** e **Fim das inscrições**, no horário de Brasília;
3. Salve e confirme. A nova escala não substitui as anteriores.

Use o ícone de lápis (**Configurar escala**) para alterar uma escala existente. Não é possível retirar um dia que tenha inscrições ativas. A configuração gera notificações de abertura para orientadores e estagiários vinculados à unidade.

O ícone **Cancelar escala** pede confirmação. Cancelar bloqueia inscrições e edição, preserva os dias, as inscrições e o histórico e retira a escala das pendências e do relatório de plantões válidos. Os registros efetivos de entrada e saída são preservados.

Escalas canceladas e agrupamentos de **legado** são apenas para consulta. Para abrir inscrições após a atualização de uma instalação antiga, crie uma nova escala.

![Configuração da abertura do plantão](images/configurar-abertura.png)

### 10.3 Registrar presença

**Plantão › Registro de Presença** registra a sua entrada e, ao fim do dia, a saída. A data é sempre a de hoje e o horário vem preenchido, podendo ser ajustado antes de **Registrar**.

![Registro de presença](images/registro-presenca.png)

### 10.4 Confirmar presença

Ação de administrador, colaborador de projeto e professor. Em **Confirmar Presença**, escolha a data e confirme, para cada pessoa, a presença registrada e o plantão marcado, apontando **divergência** ou **ausência** quando for o caso. Clique em **Salvar**.

![Confirmação de presença](images/confirmar-presenca.png)

***

## 11. Arquivos

Documentos e modelos compartilhados por toda a equipe, entre unidades — regimentos, planilhas, formulários. Os downloads exigem autenticação; anexos e arquivos gerais não são publicados por endereços estáticos.

- **Arquivos › Ver Arquivos** lista o que existe, com título, descrição, autor e data. Qualquer pessoa autenticada consulta e baixa.
- **Cadastrar Arquivo** envia um documento novo, com título e descrição. Podem cadastrar e editar: administrador, professor, colaborador de projeto e colaborador externo.

  ![Cadastro de arquivo](images/arquivo-novo.png)
- Excluir é permitido a administrador, professor e colaborador de projeto.

![Lista de arquivos](images/arquivos-lista.png)

***

## 12. Relatórios

Disponíveis para administrador, orientador e colaborador externo, em **Relatórios**. São quatro:

1. **Casos por Orientação Jurídica**;
2. **Casos por Situação** (a situação do deferimento);
3. **Casos Cadastrados por Área**;
4. **Horário de chegada e saída dos usuários** — junta os registros de presença e os plantões marcados no período, para os usuários escolhidos.

Os resultados respeitam a unidade ativa. Informe a data inicial e a final, escolha as áreas do direito (deixar em branco traz todas) e clique em **Gerar Relatório**. O resultado aparece na tela e pode ser baixado em **CSV**.

![Relatórios](images/relatorios.png)

### 12.1 Dashboard

**Dashboard**, no menu lateral, é de administrador, professor e orientador. Mostra a **carga por estagiário**: os casos em andamento de cada um na unidade ativa, separados em ativos e aguardando deferimento. Traz também os totais de casos e de orientações no período, os usuários ativos na unidade e a divisão de casos e orientações por área. Os filtros são o período, a área do direito, o orientador e o estagiário. Clicar no nome de um estagiário abre a lista de casos em andamento dele, e **Ver tabela**, abaixo de cada gráfico, mostra os mesmos números em tabela.

![Dashboard com a carga por estagiário e os gráficos por área](images/dashboard.png)

***

## 13. Usuários

Toda a gestão de usuários é exclusiva do administrador; os demais papéis não veem o menu. Como o cadastro pertence ao NPJ e é compartilhado entre as unidades, a gestão de usuários também funciona com **Todas as unidades** selecionado.

### 13.1 Cadastrar

1. **Gestão de Usuários › Novo Usuário**;
2. Preencha os dados de acesso (nome, e-mail e função), os dados pessoais, o endereço, as informações acadêmicas e de bolsa e o certificado de atuação na DAJ, quando houver;
3. Selecione as **Unidades** em que a pessoa atua e clique em **Criar Usuário**.

![Cadastro de usuário](images/usuario-novo.png)

O **CPF** é obrigatório, tem os dígitos conferidos e não pode repetir o de outro usuário do mesmo NPJ; nesse caso, o aviso traz **Abrir cadastro**, que leva ao usuário existente. O **RG** é opcional, e **É bolsista?** já vem em **Não**. Quando falta ou está errado algum dado, um único aviso lista os campos — por exemplo, **Corrija os campos: CPF** —, o primeiro deles recebe o foco e cada um fica marcado em vermelho com a explicação. Isso vale também para cadastros antigos sem CPF: para salvar qualquer alteração neles, é preciso informar um CPF válido.

![Aviso Corrija os campos: CPF, com o campo destacado em vermelho](images/usuario-campos-invalidos.png)

**O formulário não pede senha**, e a pessoa recém-cadastrada ainda não consegue entrar. Escolha um destes caminhos logo depois de criar o cadastro:

- abra a tela do usuário, clique em **Alterar Senha** e defina uma senha, que você informa a ela; ou
- peça que ela use o **Esqueci minha senha** da tela de entrada, com o e-mail cadastrado, e escolha a própria senha.

O segundo caminho é preferível: a senha nunca passa por terceiros.

### 13.2 Consultar e editar

A lista mostra nome, e-mail, função, situação (com o interruptor que ativa e desativa) e data de entrada, com filtro por função, **Só da minha unidade** e a opção de incluir inativos. Por padrão, o administrador vê usuários de todas as unidades, inclusive os que ainda precisa vincular. Na edição, ajuste o campo **Unidades**.

![Lista de usuários](images/usuarios-lista.png)

A tela do usuário reúne os dados cadastrais e dá acesso à edição e à troca de senha. O botão **Alterar Senha** também aparece na tela de edição.

![Detalhe do usuário](images/usuario-detalhe.png)

### 13.3 Desativar

Desativar substitui a exclusão: a pessoa deixa de entrar no sistema e some das listas de seleção, mas o que ela registrou continua no lugar, com o nome preservado. A conta desativada perde o acesso imediatamente, mesmo que esteja em uso.

Na lista de usuários, clique no interruptor da coluna **Status**. A confirmação pergunta **Deseja registrar a data de desligamento?**, com a data de hoje sugerida; troque a data se o desligamento foi em outro dia, ou apague-a para não registrar. Clique em **Desativar**. A data aparece na tela do usuário.

![Confirmação de desativação, com a data de desligamento](images/usuario-desativar.png)

Para **reativar**, marque **Incluir inativos**, clique de novo no interruptor e confirme. A reativação apaga a data de desligamento.

### 13.4 Senhas

Cada pessoa troca a própria senha em **Meu Perfil › Alterar Senha**, informando a senha atual. No próprio perfil, a pessoa não altera os campos administrativos, como função e unidades. O administrador troca a senha de qualquer usuário pela tela do usuário, sem precisar da senha em vigor. Quem esqueceu a senha resolve sozinho pelo **Esqueci minha senha** (seção 1.2).

![Alteração de senha](images/alterar-senha.png)

### 13.5 Meu perfil

O menu do seu nome, no rodapé da barra lateral, leva a **Meu Perfil** — com dados pessoais, endereço, dados cadastrais, bolsa e agenda de atendimento — e é também por onde se sai do sistema. Da tela do perfil partem os botões **Editar** e **Alterar Senha**. O link **Termos de uso**, logo acima do seu nome, abre os termos, a política de privacidade e o aviso de cookies. O último item do menu lateral, **Sobre**, mostra a versão do sistema e informa que o Gestão Legal é software livre, sob a licença GNU AGPL 3.0, com o código em [github.com/LabP2/gestaolegal](https://github.com/LabP2/gestaolegal), e um produto do [LabP2](https://labp2.direito.ufmg.br/) da Faculdade de Direito da UFMG.

## 14. Unidades

Somente o administrador acessa **Unidades** no menu lateral. **Nova unidade** pede nome e sigla. Na edição, a opção **Unidade ativa** permite desativar sem apagar os registros.

![Lista de unidades](images/unidades-lista.png)

A lista administrativa inclui as inativas. Use **Reativar** para marcá-las como ativas novamente. Unidades inativas deixam de aparecer no seletor e ficam fora de **Todas as unidades**. Os vínculos são preservados; para retirar o vínculo de uma pessoa, ajuste seu cadastro. O vínculo das pessoas é definido em **Gestão de Usuários**, no campo **Unidades** do cadastro ou da edição.

***

## 15. Processos e partes sem triagem

As capturas desta seção e da seção 16 foram feitas em 20/11/2026, em ambiente de demonstração, com nomes, números de processo e publicações fictícios, e ainda não foram refeitas em alta resolução.

### 15.1 Lista de processos

**Processos › Lista de processos** reúne os processos da unidade ativa: os ligados a casos e os acompanhados **sem caso**. Os filtros são **Nome da parte** (aceita também as variações cadastradas em Nomes para o DJEN), **Número** (com ou sem máscara), período de **Distribuição**, **Status** (ativos ou inativos) e **Caso** (com e sem caso, só com caso, só sem caso). A coluna **DJEN** mostra quantas publicações estão vinculadas ao processo. Nas ações, o olho abre o processo e a pasta abre o caso, quando houver.

![Lista de processos com processos de caso e sem caso](images/processos-lista.png)

### 15.2 Processo sem caso

Serve para acompanhar processos sem abrir caso nem fazer triagem — por exemplo, os da Procuradoria ou de uma entidade parceira. Podem cadastrar: administrador, professor, orientador e colaborador de projeto.

1. **Processos › Novo processo sem caso**;
2. Preencha os dados do processo (espécie, número, vara, valores, datas e observações), como no processo de caso (seção 6.5);
3. Em **Partes**, inclua pelo menos uma parte: **Selecionar Atendidos** busca quem já está cadastrado, e **Cadastrar parte sem triagem** cria a parte na hora (seção 15.3). O **polo** de cada parte é opcional: polo ativo, polo passivo ou outro;
4. Clique em **Criar Processo**.

![Partes do novo processo sem caso, com uma parte sem triagem no polo passivo](images/processo-novo-partes.png)

Com número CNJ e o DJEN habilitado, o sistema busca o histórico de publicações do processo e passa a monitorá-lo.

A tela do processo mostra o selo **Sem caso**, as partes com polo e selo, e o cartão **Publicações no DJEN**, com a data da última consulta e o botão **Buscar todas as publicações**, que consulta todo o histórico disponível no DJEN, sem filtro de período nem de tribunal, preservando o que já foi recebido. Os botões do alto permitem **Vincular a caso** (informe o número do caso ou busque pela descrição), **Inativar** e **Editar**. Inativar tira o processo da lista de ativos; as publicações continuam vinculadas.

![Tela do processo sem caso, com partes e publicações do DJEN](images/processo-sem-caso-detalhe.png)

### 15.3 Parte sem triagem

É um cadastro simplificado, para partes que não passam pela triagem socioeconômica: órgão público, empresa, parte contrária. Pede só o **nome**, e opcionalmente **CPF**, **CNPJ** e **observações**. A parte fica marcada como **Sem triagem**, conta como assistida para fins de processo e pode ser completada depois pela edição do atendido.

![Diálogo Cadastrar parte sem triagem](images/processo-parte-sem-triagem.png)

***

## 16. DJEN

O Gestão Legal captura as publicações do **Diário de Justiça Eletrônico Nacional (DJEN)** por OAB, por nome da parte e por número do processo, guarda todas no acervo do NPJ e vincula aos processos cadastrados. O menu **DJEN** só aparece quando a integração está habilitada para o seu NPJ. Os dados seguem a unidade ativa.

| Tela | Quem acessa |
|---|---|
| **DJEN › Publicações** | Todos os papéis. Administrador, professor e orientador veem todo o acervo e trabalham as publicações; colaborador de projeto vê as publicações já vinculadas a casos da unidade; estagiário e colaborador externo veem só as dos casos de que participam. |
| **DJEN › Monitoramento** | Administrador, professor e orientador. |
| **DJEN › Acervo para treino (experimental)** | Administrador, professor e orientador. |

No menu, os itens aparecem nessa ordem: **Publicações**, **Monitoramento** e, por último, **Acervo para treino (experimental)**.

### 16.1 Monitoramento

**DJEN › Monitoramento** organiza o que o sistema acompanha, em quatro abas: **OAB**, **Nome da Parte**, **Número do Processo** e **Logs de varredura**. O botão **?**, ao lado do título, abre um resumo de como cada tipo consulta o DJEN.

![Ajuda do monitoramento, aberta pelo botão de interrogação](images/djen-monitoramento-ajuda.png)

**Rotina automática.** Roda todos os dias às **04h**, **10h** e **16h**, no horário de Brasília, e percorre todos os itens ativos de todas as abas. **Processos** são consultados pelo número, com o **histórico completo** a cada rodada: a rotina traz também as publicações anteriores ao cadastro e percebe cancelamentos antigos. **OAB** e **nome da parte** usam janela de datas: os últimos **7 dias** às 04h e os últimos **3 dias** às 10h e 16h. Se um desses itens ficar sem sucesso por mais tempo, a rotina recupera o período desde o último sucesso. As buscas preservam as decisões já tomadas: uma publicação importada ou descartada não volta a ficar pendente. Quando a rotina está desligada no ambiente (o que acontece em ambientes de teste), a tela avisa que **o monitoramento automático está desligado** e as buscas manuais continuam disponíveis.

**O que cada tipo consulta:**

- **OAB** e **número do processo** consultam **todos os tribunais**. Na busca manual, o seletor **Tribunais** pode restringir a consulta; sem tribunal marcado, busca em todos.
- **Nome da parte** consulta **só os tribunais selecionados**, e escolher **pelo menos um tribunal é obrigatório** para monitorar. **Cada tribunal gera uma consulta separada**: marcar TJMG e TRF6 faz duas consultas, que aparecem como duas linhas nos logs. Isso evita trazer homônimos do país inteiro. Se o mesmo nome for monitorado mais de uma vez com tribunais diferentes, a rotina consulta a união desses tribunais.

**Abas OAB e Número do Processo.** Informe a OAB no formato número/UF (por exemplo, **123456/MG**) ou o número CNJ. **Unidade ativa**, **Período** (até 30 dias) e **Tribunais** (até 10) valem para a busca manual. Os botões:

- **Adicionar ao monitoramento** — inclui o item na rotina automática;
- **Buscar agora** — consulta o período e os tribunais do formulário e salva o que encontrar;
- **Buscar todas as publicações** (só na aba de processo) — consulta todo o histórico do processo, em todos os tribunais, sem usar o período;
- **Buscar todos** — consulta, com os mesmos filtros, todos os itens ativos da aba.

![Aba OAB do monitoramento, com duas OABs monitoradas](images/djen-monitoramento-oab.png)

Em **Itens monitorados**, cada linha mostra a unidade, se está ativa ou pausada, os tribunais e a data do último sucesso. **Buscar agora** consulta só aquele item; **Pausar**/**Retomar** suspende ou volta a incluir o item na rotina; **Remover** tira o item do monitoramento. Pausar ou remover **mantém as publicações** já recebidas.

Na aba de processo, os processos de casos com número CNJ entram sozinhos, com a marca **Cadastro automático**. O número precisa estar no **padrão CNJ, com 20 dígitos** (NNNNNNN-DD.AAAA.J.TR.OOOO). Processo com número incompleto ou em outro formato **não é monitorado**, e o cartão **Publicações no DJEN** da tela do processo avisa isso. Corrigido o número, o processo entra no monitoramento e a rodada seguinte traz o histórico completo. O número do processo é um link para a tela dele quando há processo cadastrado na unidade.

![Aba Número do Processo, com processos incluídos automaticamente](images/djen-monitoramento-processo.png)

**Aba Nome da Parte.** Digite o nome e clique em **Adicionar** (até 5 nomes por busca), ou use **Selecionar Atendidos** para trazer o nome e as variações de atendidos cadastrados. Selecione os tribunais e clique em **Adicionar nomes ao monitoramento**. Sem tribunal, o sistema recusa com o aviso **Selecione ao menos um tribunal para monitorar este nome. Todos vale apenas para a busca manual.**

![Aba Nome da Parte com o aviso de tribunal obrigatório](images/djen-monitoramento-parte.png)

**Buscar agora**, nessa aba, é a busca manual: aceita **Todos (busca manual)** nos tribunais e mostra o resultado logo abaixo, com cada publicação, o tribunal, o tipo, as partes e um trecho do texto. Os selos indicam se o processo **não está cadastrado**, se é **processo de caso** ou **sem caso** e se a publicação **já está na tela operacional**. Para trabalhar o resultado:

1. Marque as publicações (**Marcar todas as que ainda não foram importadas** ou **Marcar as desta página**);
2. Se houver processo que ainda não existe no sistema, escolha em **Parte dos processos novos** o atendido que será a parte. A lista oferece os atendidos trazidos por **Selecionar Atendidos**; os processos novos são criados sem caso;
3. Clique em **Importar selecionadas**, que vincula ao processo existente ou cria o processo sem caso e marca a publicação como relevante; ou em **Descartar publicações**.

Tudo o que a busca encontra fica salvo no acervo, mesmo sem importar; dá para trabalhar depois em **DJEN › Publicações**. Se o DJEN tiver mais resultados que o limite, a tela pede para reduzir o período.

![Resultado da busca manual por nome da parte](images/djen-busca-parte-resultado.png)

**Logs de varredura.** Cada consulta, manual ou automática, vira uma linha com horário de Brasília, tipo, modo de execução, situação (**aguardando**, **executando**, **ok**, **parcial**, **erro** ou **interrompida**) e o total de publicações encontradas e novas. Clique na linha para ver a unidade, a execução, o fim, a duração, os parâmetros usados (período, tribunal, valor) e a mensagem de erro, quando houver. Filtre por período, situação, tipo, execução e unidade e clique em **Filtrar / atualizar**. O histórico é mantido por 90 dias.

![Logs de varredura, com uma consulta por nome expandida mostrando o tribunal consultado](images/djen-monitoramento-logs.png)

**Execuções da rotina.** O botão **Ver execuções**, no canto superior direito do Monitoramento, abre **Execuções do monitoramento**: uma linha para cada rodada da rotina automática (04h, 10h e 16h), da mais recente para a mais antiga. Os logs de varredura mostram consulta por consulta; esta tela agrupa as consultas pela rodada que as fez.

![Botão Ver execuções no cabeçalho do Monitoramento](images/djen-execucoes-link.png)

Cada linha mostra a situação, o horário de início (Brasília), o número da execução, a duração, a janela usada para OAB e nome da parte (7 ou 3 dias; processos são sempre consultados pelo histórico completo), as publicações novas, atualizadas e vinculadas e um resumo das consultas, por exemplo **7 consultas, todas OK** ou **7 consultas · 1 com falha ou incompletas**. As execuções são **paginadas de 30 em 30**, com **Anterior** e **Próxima**, e podem ser filtradas por período e situação em **Filtrar / atualizar**. O histórico é mantido por 90 dias.

![Lista de execuções do monitoramento](images/djen-execucoes-lista.png)

As situações:

- **OK** — todas as consultas da execução deram certo;
- **Parcial** — parte das consultas falhou ou ficou incompleta, e as demais deram certo;
- **Erro** — todas as consultas falharam.

Também podem aparecer **Executando**, enquanto a rodada está em curso, e **Interrompida**, quando ela parou antes do fim.

**Ver as consultas de uma execução.** Clique na linha para expandi-la. As consultas são carregadas nesse momento, numa tabela com o item consultado (OAB, processo ou nome da parte com o tribunal), o período, a unidade, a situação, as publicações encontradas e novas e a duração. Quando a execução tem muitas consultas, o botão **Carregar mais** traz as seguintes, de 30 em 30. A consulta que falhou aparece com a situação **Erro** e o motivo logo abaixo do item; para o administrador, a mensagem consolidada da execução aparece em destaque acima da tabela.

![Execução parcial expandida, com a mensagem de erro e a tabela de consultas](images/djen-execucao-parcial.png)

**O que acontece com uma falha.** Não é preciso refazer nada: na rodada seguinte, a rotina consulta de novo o item que falhou, a partir do último dia em que ele foi consultado com sucesso, e não só a janela daquela rodada. Assim, nenhuma publicação do período da falha se perde. Se a falha persistir, use **Buscar agora** no item ou procure o administrador.

**Quem vê o quê.** A tela é de administrador, professor e orientador. Uma execução cobre todas as unidades do NPJ. Quem não é administrador vê só as consultas das próprias unidades e não vê a mensagem consolidada, que pode citar itens de outras unidades; se nenhuma consulta da execução for de uma unidade sua, a linha expandida informa **Nenhuma consulta desta execução nas suas unidades**.

### 16.2 Publicações

**DJEN › Publicações** é a tela de trabalho do acervo. Para administrador, professor e orientador, os filtros são **Nome da parte**, **Variações do nome** (separadas por ponto e vírgula ou uma por linha, até 20), **Polo da parte**, **Número do processo**, **OAB**, **Origem da consulta** (nome da parte, OAB ou número do processo), **Tribunais**, período e **Situação** (**Não analisado**, **Importado** ou **Descartado**). Em **Filtros avançados** ficam o contexto de classificação e a sugestão do modelo. Os filtros se aplicam sozinhos e ficam no endereço da página.

A tabela mostra data e tribunal, processo (com link quando já vinculado), partes, o **atendido sugerido** — encontrado pelo nome completo ou por uma variação cadastrada — e a situação.

![Publicações do DJEN, com filtros, ações em lote e tabela](images/djen-publicacoes.png)

**Importar uma publicação.** Clique na seta da linha (**Revisar**) para ler o trecho e conferir a **Parte para importar**. Ajuste com **Escolher outro atendido**, se for o caso, e clique em **Confirmar parte e importar**. O ícone ao lado do olho faz o mesmo. A importação vincula a publicação ao processo existente ou cria um processo sem caso com a parte escolhida. Se o processo for de um caso, a publicação vira evento do caso e a equipe recebe notificação.

![Linha expandida com a parte sugerida e o botão Confirmar parte e importar](images/djen-publicacoes-importar-linha.png)

**Ações em lote.** Marque as publicações, ou use **Selecionar todas** para pegar todo o resultado do filtro, e escolha:

- **Exportar selecionadas** — baixa uma planilha CSV;
- **Importar** — abre a confirmação, onde você escolhe entre as selecionadas e todas do filtro e vê quantas estão aptas e quantas ficaram de fora (já importadas ou com a parte por revisar);
- **Descartar** — marca como descartadas; elas continuam no acervo.

Em **Avaliar contextos ao importar ou descartar**, é possível aplicar a mesma avaliação aos contextos de classificação marcados (seção 16.3). Avaliações manuais anteriores são preservadas.

![Confirmação de importação em lote](images/djen-importar-lote.png)

**Ler uma publicação.** O olho abre o texto integral, os destinatários por polo, os advogados, os links para o documento no tribunal e para a certidão do DJEN (PDF) e o **Histórico da classificação**. Os botões levam ao caso, ao processo e à **operação** da publicação, onde a coordenação pode **Vincular a processo** (informando o número do caso e escolhendo o processo) ou **Descartar** uma publicação pendente.

![Detalhe de uma publicação importada](images/djen-publicacao-detalhe.png)

**Para os demais papéis.** Colaborador de projeto, estagiário e colaborador externo veem uma lista simplificada, só com publicações já vinculadas a casos, com busca por texto, filtros e atalhos para a publicação e para o caso. Um aviso no alto informa quando a rotina ainda não rodou para o NPJ ou está há mais de dois dias úteis sem sincronizar. O administrador vê, nesse aviso, o botão **Rodar agora**.

![Lista de publicações vista pelo estagiário, só com as dos seus casos](images/djen-publicacoes-estagiario.png)

### 16.3 Acervo para treino (experimental) e contextos de classificação

> O Acervo para treino é **experimental**: o uso no dia a dia do NPJ ainda não é recomendado. Para acompanhar, importar e descartar publicações, use **DJEN › Publicações** (seção 16.2).

**DJEN › Acervo para treino (experimental)** serve para classificar a relevância das publicações **sem criar vínculos** com processos ou casos. A classificação é feita dentro de um **contexto**: um recorte do acervo com um objetivo, como "publicações em que a associação X é parte e que exigem providência". Três informações convivem e são independentes:

- a **situação operacional** — se a publicação foi importada, vinculada ou descartada no trabalho do NPJ;
- a **avaliação no contexto** — se ela é relevante, irrelevante ou ainda não analisada para aquele contexto;
- a **sugestão do modelo** — palpite do classificador experimental, que nunca é decisão.

Uma publicação pode, por exemplo, estar descartada na operação e ainda não avaliada num contexto.

**Criar um contexto.**

1. Preencha, em **Critérios do contexto**, os filtros que definem o recorte: nome da parte e variações, polo, número do processo, OAB, origem da consulta, tribunais e período;
2. Clique em **Criar contexto**, dê um **nome** e descreva o objetivo;
3. Clique em **Salvar contexto**.

Os **Filtros de revisão** (situação operacional, avaliação, sugestão do modelo) não entram nos critérios. Sem critérios, o contexto abrange todo o acervo da unidade. Publicações novas compatíveis entram sozinhas; datas preenchidas fixam o período. Salvar não classifica nada nem inicia treinamento.

![Criação de um contexto a partir dos critérios preenchidos](images/djen-criar-contexto.png)

Com o contexto escolhido em **Contexto de classificação**, o painel mostra a descrição, os critérios, a contagem de relevantes, irrelevantes e não analisadas e o histórico de treinamentos. **Editar contexto** permite revisar os critérios, com prévia do impacto, ou excluir o contexto; excluir apaga só o contexto e as avaliações dele, sem tocar em publicações, processos, casos ou outros contextos.

![Painel do contexto selecionado](images/djen-contexto-painel.png)

**Classificar.** Cada cartão traz o texto integral, as partes por polo, a situação operacional, a avaliação no contexto e os botões **Relevante** e **Irrelevante**; a borda fica verde para relevante, cinza para irrelevante e vermelha para não analisada. **Detalhes e histórico**, no rodapé do cartão, mostra os dados da captura e as avaliações anteriores. Para classificar várias de uma vez, marque os cartões e use **Classificar selecionadas**.

Ao entrar num contexto, a fila abre em **Avaliação neste contexto: Não analisado**: o cartão classificado sai da fila. Com **Todas**, ele permanece na tela com a cor nova. Logo após classificar, o aviso no alto oferece **Desfazer** por alguns segundos, que restaura a avaliação anterior.

![Cartões classificados no contexto, com bordas verdes para as relevantes](images/djen-classificacao-cards.png)

![Aviso com a opção Desfazer logo após classificar como irrelevante](images/djen-classificacao-desfazer.png)

**Treinar o modelo experimental.** O botão **Treinar modelo experimental** fica disponível quando o contexto tem pelo menos 200 exemplos utilizáveis, 50 de cada classe, de pelo menos 10 processos distintos. O treinamento roda em segundo plano; o painel mostra etapas, log, exemplos usados, divisão das bases e métricas (precisão, revocação, F1 e matriz de confusão). O modelo apenas **sugere** relevante ou irrelevante — a sugestão aparece no filtro **Sugestão do modelo** — e não importa nem descarta nada.
