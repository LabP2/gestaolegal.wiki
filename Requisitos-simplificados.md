# A - Geral
## A.1 - Login
![](https://user-images.githubusercontent.com/55855370/73139437-b9602700-404c-11ea-9d22-7e6f3e5c21da.PNG)
Descrição:
Há cinco papéis/funções/personagens principais que farão login no sistema. Quanto mais alto na lista, mais funcionalidades o personagem pode acessar no sistema. O administrador poderá alterar o nível de personagem do usuário de acordo com um dos papéis (Obs: desconsiderar editor de permissões pessoal do último documento).
- Administrador
- Orientador
- Colaborador de projeto
- Estagiário de Direito
- Colaborador Externo
- Professor

## A.2 - Funcionalidades

![](https://user-images.githubusercontent.com/55855370/74002899-6725dc80-494f-11ea-8f1b-1bd2002ebfef.PNG)

Descrição:

Ao realizar Login no sistema o usuário terá acesso às funcionalidades do sistema que estão desbloqueadas de acordo com seu tipo de perfil:

- Casos (Casos cadastrados no sistema todo)
- Meus casos (Casos vinculados a aquele usuário específico)
- Notificações*
- Plantão (Funcionalidades do item B.1.)
- Relatórios (Funcionalidade do item C.1.)
- Arquivos (Funcionalidade do item C.4.)
- Barra de busca livre no sistema, que permitirá as seguintes buscas:
* Nome de pessoa (inclui assistidos e os demais usuários)
* Número do caso 

*É essencial que o usuário receba uma notificação quando **(i)** um novo caso for vinculado a ele e **(ii)** for necessário que o Estagiário de Direito escolha seus dias de plantão na escala mensal (item C.2.)

# B - Funcionalidades específicas
## B.1 - Atendimento no plantão da DAJ

###  B.1.1 - Busca por nome ou CPF do atendido

![](https://user-images.githubusercontent.com/55855370/73027656-a06c3180-3e12-11ea-9072-9c3a60dc58f7.png)

Descrição:

1 - O Estagiário da Secretaria antes de começar a Triagem do Atendido que chega no plantão verifica no sistema através do CPF ou Nome se aquela pessoa já esteve presente alguma vez anteriormente no Plantão.

2 - Se a pessoa já é registrada no sistema não é necessário realizar novo cadastro das informações básicas que já foram preenchidas na 1ª vez. Assim, o Estagiário da Secretaria passa a próxima etapa de descrição básica do motivo da visita do atendido.

3 - Se o Atendido não possui cadastro no sistema, ou seja, nunca veio ao Plantão de atendimento, o Estagiário da Secretaria deverá cadastrar ele como um novo "Atendido" no sistema. Se, eventualmente, o caso for cadastrado e deferido para o acompanhamento jurídico da DAJ o **"Atendido" passará a ser "Assistido"**.

4 - Se necessário, durante o registro do atendimento jurídico o Estagiário de Direito também poderá cadastrar **mais de um atendido** para vincular a algum relatório. (Por exemplo: ação de alimentos na qual a DAJ irá patrocinar **dois** filhos em face de seu genitor).

### B.1.2 -  Cadastro de Novo Atendido

![](https://user-images.githubusercontent.com/55855370/70489131-8f24cb00-1ad9-11ea-9cff-33860eb2cf02.jpeg)

Descrição:

1 - No caso de um atendido que nunca compareceu ao plantão da DAJ, o estagiário da Secretaria na Triagem irá anotar as informações básicas de contato da pessoa.

2 - A pessoa irá receber uma senha de atendimento e irá aguardar ser atendida pelo Estagiário de Direito.

## B.1.3 - “Registro de atendimento”

![](https://user-images.githubusercontent.com/55855370/70489067-613f8680-1ad9-11ea-8a8d-558f7f3d3c5a.jpeg)

Descrição:

O Estagiário de Direito irá recepcionar o atendido. Depois, irá verificar se a situação da pessoa recebida se enquadra como (i) orientação jurídica ou (ii) um possível caso que deve ser cadastrado.

1- Orientação Jurídica - Quando a DAJ NÃO for atuar no caso, é apenas para registro simples daquele atendimento. Essa descrição ficará vinculada à pessoa (atendido) no sistema. Se, eventualmente, essa pessoa retornar à DAJ em algum dia será possível visualizar o registro das visitas anteriores.

2- Cadastrar Caso - Se a DAJ for atuar juridicamente no caso. A esse novo caso registrado será atribuído um número (por ordem cronológica dos cadastros realizados). O caso de número X ficará vinculado à uma ou mais pessoas (atendidos do plantão, que, quando o caso for deferido pela reunião semanal, irão tornar-se assistidos).


### B.1.4 - Cadastrar Caso - Continuação

![](https://user-images.githubusercontent.com/55855370/70489240-ea56bd80-1ad9-11ea-941e-2e7ec054c561.jpeg)

Descrição:

1 - Se for um caso no qual a DAJ pode atuar juridicamente o Estagiário de Direito irá cadastrar as informações pertinentes de maneira detalhada com a possibilidade de Roteiros específicos para cadastro do caso de acordo com a área do Direito.

### B.1.5. Roteiros para cadastro de casos

![](https://user-images.githubusercontent.com/55855373/70485747-9c888800-1ace-11ea-913d-caf7c5819d46.png)]
![](https://user-images.githubusercontent.com/55855370/70493834-d31ecc80-1ae7-11ea-83f0-b6be75d2cf96.PNG)
![](https://user-images.githubusercontent.com/55855370/70493957-4a546080-1ae8-11ea-9b06-522c689d1170.PNG)

Descrição:

1- Estagiário de direito identifica qual a área do caso (civil, penal, administrativo, tributário, previdenciário, trabalhista).
2 - Estagiário de direito identifica o questionário aplicável ao caso: (ex. direito civil tem roteiros de curatela, tutela/guarda, e outros).
3 - Ao identificar o questionário aplicável, as perguntas relativas àquele questionário aparecerão na tela. Obs. Deve haver uma opção: "não há questionário". Nessa hipótese, nenhuma pergunta parecerá na tela, somente o espaço para redação livre mencionado no tópico 4.
Ao final do preenchimento das perguntas relativas ao questionário, haverá um espaço para redação livre pelo estagiário de direito, para inclusão de outros elementos que ele entenda importantes.

## B.1.6. - Encaminhamento para outras assistências judiciárias
![](https://user-images.githubusercontent.com/55855370/73027741-c09bf080-3e12-11ea-819f-4aad431f4eb2.png)

Descrição:

1 - Caso a DAJ não possa atuar juridicamente no caso do Atendido, há a possibilidade de encaminhá-lo para outras assistência judiciárias de outras Faculdades de Direito.

2 - O Estagiário de Direito escolherá a área jurídica do caso.

3 - O Estagiário de Direito selecionará a região de residência do atendido(a) para indicar a Assistência Judiciária mais próxima de sua residência.

4 - O sistema irá disponibilizar as Assistências Judiciárias que têm disponibilidade para receber o caso e que atuam naquela área jurídica.

5 - A ideia é que mensalmente os Estagiários da Secretaria atualizem o sistema de acordo com o status de cadastramento de casos das outras Assistências Judiciárias. Deste modo, só apareceriam em "Assistências Judiciárias Disponíveis" aquelas que os Estagiários da Secretaria, no determinado mês, apontaram como disponíveis para cadastrar e atuar em novos casos.

6 - Após escolher a área do caso e região da cidade, será possível selecionar a Assistência Judiciária pelo nome para mostrar seu telefone e endereço. O Estagiário de Direito indicará verbalmente para o atendido as informações onde poderá buscar assistência.

## B.2 - Casos em execução na DAJ

Semanalmente, a DAJ seleciona os casos que poderão ser acolhidos pela instituição para serem processados na justiça. O processo ocorre da seguinte forma:
1. Se o caso foi anotado no Plantão, ele irá ser discutido na reunião semanal.
2. Se a reunião semanal acolher o caso, ele se transformará num caso ATIVO.
3. Se a reunião semanal não acolher o caso, ele se transformará num caso INDEFERIDO.
4. Uma vez ATIVO, um Estagiário de Direito e um Orientador (personagens) serão atribuídos ao caso para acompanhá-lo durante o processo.

### B.2.1. "Ativação/Indeferimento de um caso"

Dentre os usuários da DAJ, os professores tem autorização para alterar o status do caso, transformando-o em "Ativo" ou "Indeferido", a depender do posicionamento da reunião semanal. 
1. Ao selecionar a opção "Deferir", o caso torna-se Ativo, e será acompanhado pela DAJ. 
2. Ao selecionar a opção "Indeferir", o caso torna-se "Indeferido", e não será acompanhado pela DAJ. É importante, todavia, que ele permaneça no sistema. A seleção da opção "Indeferir" deve abrir a tela "Relatório de Indeferimento", a ser preenchida pelo usuário com autorização para alterar o status do caso, numa caixa de texto livre. 

A tela "Relatório de Indeferimento" não precisa aparecer no caso de o usuário selecionar "Deferir". 

![image](https://user-images.githubusercontent.com/55855373/73318413-13f9ae80-4218-11ea-80e6-f1a037bb4c65.png)

## B.2.2. Telas de Rolagem dos casos

A aba "Casos" abrirá as seguintes opções:

### a) "Exibir todos os casos cadastrados no sistema". (ADICIONAL)

![](https://user-images.githubusercontent.com/55855370/73308824-dab54480-41ff-11ea-8937-a584946820ad.png)

Descrição:

1 - Lista de todos os casos registrados no sistema.

2 - Haverá um mecanismo de busca por status do caso. Portanto, será possível filtrar dentre todos os casos aqueles que estão:

- Ativos (Caso em andamento)
- Aguardando deferimento (Aguarda reunião semanal)
- Indeferido (Não foi acolhido na reunião semanal) 
- Arquivados (Caso não solucionado)
- Solucionado (Caso solucionado/resolvido)

### b) "Meus casos" (ADICIONAL)

![](https://user-images.githubusercontent.com/55855370/73310193-88295780-4202-11ea-8576-f6cdbf47950d.png)

Descrição:

1 - Casos aos quais o colaborador da DAJ está ou já foi vinculado. 
Dentro dos "meus casos" haverá as seguintes opções de exibição:

i. meus casos ativos

ii. meus casos arquivados

iii. casos cadastrados por mim no plantão

Cada uma dessas opções de exibição reunirá o número de casos de cada tipo: ex. "Meus casos ativos (41)".

## B.3. Tela individual do caso (com dados e ações)

![image](https://user-images.githubusercontent.com/55855373/74062198-7dbe4900-49cc-11ea-9a82-272c4737c3b2.png)

Descrição:

1 - A tela do "Caso" inclui:

- Dados do cadastro do caso (Numero do caso, nome do assistido, Orientador, Estagiário de Direito cadastrado, Números dos Processos Judiciais vinculados e última movimentação)

- Ações, que inclui:
1. Editar Dados cadastro do caso; 
2. Editar Orientador e Estagiário de Direito (OBS: **essa opção é restrita ao Administrador**)
3. Adicionar um novo lembrete ao caso (o usuário será notificado em suas notificações)
4. Visualizar **Relatório do Caso** (esse botão permite ao usuário visualizar o relatório que foi preenchido no plantão quando do atendimento do atendido)
5. Adicionar um novo evento ao caso (ligação, reunião com o assistido, protocolo de petição, diligência ao fórum, audiência, conciliação, redistribuição do caso, arquivamento, encerramento do caso e outros)
* É possível anexar arquivos junto com evento (ex: ata de audiência).
* Os eventos são CRONOLÓGICOS, isto é, são gravados de acordo com a ordem em que foram criados
Local para registrar o número e classe dos processos judiciais que estão relacionados ao caso.

# C - Administrativo
## C.1 - Gerar Relatório
![](https://user-images.githubusercontent.com/55855370/70493750-82a76f00-1ae7-11ea-8c99-100c9cc4406b.PNG)
Descrição:
O usuário poderá gerar os seguintes relatórios
1. Horário de chegada e saída dos estagiários (por mês/por nome)
2. N° de casos Orientação jurídica (por período/por área do direito)
(NOVOS ABAIXO)
3. N° de casos cadastrados (por período/por área do direito)
4. N° de casos arquivados/ solucionados / ativos (por período/por área do direito)

## C.2 - Planilha do Cronograma mensal de Plantão  

![](https://user-images.githubusercontent.com/55855370/73040724-83972480-3e39-11ea-8e89-4bc9a8b820dc.png)

Descrição:

1 - Toda última semana do mês o sistema enviará um e-mail para os Estagiários de Direito e Orientadores escolherem seus dias de Plantão.

2 - O sistema abrirá um calendário para cada usuário escolher os dias.

3 - Orientadores deverão participar de 1 dia de Plantão no mês não podendo haver mais de 2 escalados por dia.

4 - Estagiários de Direito deverão participar de no mínimo 2 Plantões no mês, não podendo haver menos de 3 ou mais que 6 escalados por dia.

5 - Para os Estagiários de Direito é desejável que o sistema permita, inicialmente, o registro de 3 por dia. Quando houver, no mínimo, 3 Estagiários de Direito escalados em cada dia do plantão, o sistema permitirá que outros escolham esses dias que já tenham 3 pessoas escaladas.

6 - O usuário poderá optar que o sistema envie um e-mail para ele um dia antes do Plantão lembrando que no dia seguinte ele está escalado para o Plantão.

## C.3 - “Registro de presença no plantão”

![](https://user-images.githubusercontent.com/55855370/70489642-20e10800-1adb-11ea-8109-ad824c3649f5.jpeg)
![](https://user-images.githubusercontent.com/55855370/70494074-b1721500-1ae8-11ea-81e8-ff98a9234e09.jpeg)

Descrição:

1 - Ao chegar no Plantão de Atendimento o Estagiário de Direito deverá entrar no sistema e registrar o horário de sua chegada.

2 - Da mesma maneira devem proceder o Estagiário da Secretaria e o Orientador que estiver escalado para aquele dia de Plantão.

3 - Ao final do Plantão, os atendentes (estagiários de direito e de secretaria e orientadores) devem registrar no sistema seu horário de saída.

4 - Ao final do Plantão, o Estagiário da Secretaria deverá confirmar no sistema se os horários de chegada e saída declarados pelo Estagiário de Direito e Orientador correspondem à realidade.

## C.4 Arquivos importantes

Nesta tela estarão reunidos arquivos contendo .pdf e .docx padrões a serem utilizados no acompanhamento dos casos da DAJ.
