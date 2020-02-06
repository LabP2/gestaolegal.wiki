# A - Geral
## A.1 - Login
![](https://user-images.githubusercontent.com/55855370/73139437-b9602700-404c-11ea-9d22-7e6f3e5c21da.PNG)
Descrição:
Há quatro papéis/funções/personagens principais que farão login no sistema. Quanto mais alto na lista, mais funcionalidade o personagem pode acessar no sistema. (Obs: desconsiderar editor de permissões pessoal do último documento).
- Administrador
- Orientador
- Estagiário de Plantão
- Estagiário de Direito
- Estagiário Externo

## A.2 - Funcionalidades

![](https://user-images.githubusercontent.com/55855370/73315407-ca589600-420e-11ea-9426-c936a8e86fa9.png)
Descrição:
Ao realizar Login no sistema o usuário terá acesso às funcionalidades do sistema que estão desbloqueadas de acordo com seu personagem:
1-
2-
3-
4-
5-
6- outros

# B - Funcionalidades específicas
## B.1 - Atendido no plantão da DAJ

###  B.1.1 - Busca por nome ou CPF do atendido

![](https://user-images.githubusercontent.com/55855370/73027656-a06c3180-3e12-11ea-9072-9c3a60dc58f7.png)

Descrição:

1 - O Estagiário da Secretaria antes de começar a Triagem do Atendido que chega no plantão verifica no sistema através do CPF ou Nome se aquela pessoa já esteve presente antes alguma vez no Plantão.

2 - Se a pessoa já é registrada no sistema não é necessário realizar novo cadastro das informações básicas que já foram preenchidas na 1ª vez. O Estagiário da Secretaria apenas descreve de maneira simples o motivo desta nova visita (e vincula essa descrição à pessoa cadastrada no sistema - ADICIONAL).

3 - Se o Atendido não possui cadastro no sistema, ou seja, nunca veio ao Plantão de atendimento, o Estagiário da Secretaria cadastra ele como uma nova pessoa (física ou jurídica) e vincula ele ao tipo "Atendido". Se eventualmente o caso for cadastrado para acompanhamento jurídico da DAJ esse tipo de perfil será alterado de "Atendido" para "Assistido".

4 - Se necessário, durante o atendimento jurídico o Estagiário de Direito também poderá cadastrar novas pessoas (físicas ou jurídicas e atendidos ou assistidos) para vincular ao caso ou à descrição da orientação jurídica.

## B.1.2 - “Registro de atendimento”

![](https://user-images.githubusercontent.com/55855370/70489067-613f8680-1ad9-11ea-8a8d-558f7f3d3c5a.jpeg)

Descrição:

1- Orientação Jurídica - Se a DAJ NÃO for atuar no caso, apenas para registro simples daquele atendimento. Essa descrição ficará vinculada à pessoa (atendido) no sistema.

2- Cadastrar Caso - Se a DAJ for atuar juridicamente no caso. A esse novo caso registrado será atribuído um número (por ordem cronológica dos cadastros realizados). O caso de número X ficará vinculado à uma ou mais pessoas (físicas ou jurídicas, Assistido(s)).

### B.1.2 (A) -  Registro da Orientação Jurídica

![](https://user-images.githubusercontent.com/55855370/70489131-8f24cb00-1ad9-11ea-9cff-33860eb2cf02.jpeg)

Descrição:

1 - Se for uma situação de apenas orientação jurídica o Estagiário de Direito irá complementar a o cadastro do Atendido que o Estagiário da Secretaria já havia realizado no plantão.

2 - Não será necessário informações detalhadas, essa descrição é apenas o registro interno do Plantão da DAJ.

### B.1.2 (B) Cadastro para a atuação da DAJ

![](https://user-images.githubusercontent.com/55855370/70489240-ea56bd80-1ad9-11ea-941e-2e7ec054c561.jpeg)

Descrição:

1 - Se for um caso no qual a DAJ pode atuar juridicamente o Estagiário de Direito irá cadastrar as informações pertinentes de maneira detalhada com a possibilidade de Roteiros específicos para cadastro do caso de acordo com a área do Direito.

### e).3. Roteiros para cadastro de casos

![](https://user-images.githubusercontent.com/55855373/70485747-9c888800-1ace-11ea-913d-caf7c5819d46.png)]
![](https://user-images.githubusercontent.com/55855370/70493834-d31ecc80-1ae7-11ea-83f0-b6be75d2cf96.PNG)
![](https://user-images.githubusercontent.com/55855370/70493957-4a546080-1ae8-11ea-9b06-522c689d1170.PNG)

Descrição:

Estagiário de direito identifica qual a área do caso (civil, penal, administrativo, tributário, previdenciário, trabalhista).
Estagiário de direito identifica o questionário aplicável ao caso: (ex. direito civil tem roteiros de curatela, tutela/guarda, e outros).
Ao identificar o questionário aplicável, as perguntas relativas àquele questionário aparecerão na tela. Obs. Deve haver uma opção: "não há questionário". Nessa hipótese, nenhuma pergunta parecerá na tela, somente o espaço para redação livre mencionado no tópico 4.
Ao final do preenchimento das perguntas relativas ao questionário, haverá um espaço para redação livre pelo estagiário de direito, para inclusão de outros elementos que ele entenda importantes.

## B.2 - Casos em execução na DAJ
# 5. Casos (ADICIONAL)

Semanalmente, a DAJ seleciona os casos que poderão ser acolhidos pela instituição para serem processados na justiça. O processo ocorre da seguinte forma:
1. Se o caso foi anotado no Plantão, ele irá ser discutido na reunião semanal.
2. Se a reunião semanal acolher o caso, ele se transformará num caso ATIVO.
3. Se a reunião semanal não acolher o caso, ele se transformará num caso ARQUIVADO.
4. Uma vez deferido, um Estagiário de Direito e um Orientador (personagens) serão atribuído ao caso para acompanhá-lo durante o processo.
A aba "Casos" abrirá as seguintes opções:

## a) "Exibir todos os casos cadastrados no sistema". (ADICIONAL)

![](https://user-images.githubusercontent.com/55855370/73308824-dab54480-41ff-11ea-8937-a584946820ad.png)

Descrição:

1 - Lista de todos os casos registrados no sistema.

2 - Haverá um mecanismo de busca por status do caso. Portanto, será possível filtrar dentre todos os casos aqueles que estão:

- Ativos
- Aguardando deferimento
- Arquivados
- Sem Estagiário de Direito para acompanhá-lo.
- Sem Orientador para acompanhá-lo

## b) "Meus casos" (ADICIONAL)

![](https://user-images.githubusercontent.com/55855370/73310193-88295780-4202-11ea-8576-f6cdbf47950d.png)

Descrição:

1 - Casos aos quais o colaborador da DAJ está ou já foi vinculado. 
Dentro dos "meus casos" haverá as seguintes opções de exibição:

i. meus casos ativos

ii. meus casos arquivados

iii. casos cadastrados por mim no plantão

### Quando o usuário clicar em um caso para visualizá-lo aparecerá a seguinte tela de Rolagem: (ADICIONAL)

![](https://user-images.githubusercontent.com/55855370/73312359-418a2c00-4207-11ea-806b-853195a3fe41.png)
![](https://user-images.githubusercontent.com/55855370/73312360-418a2c00-4207-11ea-8381-3242ba9a2fad.png)
![](https://user-images.githubusercontent.com/55855373/73122834-01594e00-3f68-11ea-98d1-12c2133d7702.png)

Descrição:

1 - A tela do "Caso" inclui:

- Dados do cadastro do caso (relatório, área do caso, pessoas no caso e suas respectivas posições)

- Ações, que inclui:

![](https://user-images.githubusercontent.com/55855370/73312910-98dccc00-4208-11ea-8691-cf7fa1a6dcc0.png)

- Arquivos relacionados: 

![](https://user-images.githubusercontent.com/55855373/73122879-7cbaff80-3f68-11ea-865e-0bb064ac1fcc.png)

Local para adicionar arquivos pertinentes ao caso.

- Diligências relacionadas:

![](https://user-images.githubusercontent.com/55855373/73122906-be4baa80-3f68-11ea-80f5-eb3bb0ad74eb.png)

Local para o Estagiário e Orientador lançarem a descrição das diligências que forem realizadas (ligação, reunião com o assistido, protocolo de petição, diligência ao fórum, audiência, conciliação, redistribuição do caso, arquivamento, encerramento do caso e outros). 
É possível anexar arquivos junto com diligências (ex: ata de audiência).
Que seja possível alterar a ordem das diligências e selecionar prioridades. 
Que seja possível filtrar as diligências por "tipo de diligências"

- Processos relacionados: 

![](https://user-images.githubusercontent.com/55855373/73122932-f6eb8400-3f68-11ea-862a-8608c86e7920.png)

Local para registrar o número e classe dos processos judiciais que estão relacionados ao caso.

- Providências relacionadas: 

![](https://user-images.githubusercontent.com/55855373/73122956-30bc8a80-3f69-11ea-9dd8-9bf9b99df55b.png)

Local em que o Orientador e o Estagiário de Direito poderão adicionar atividades um para o outro. (Exemplo: Elaborar Petição Inicial (p/ o E.D.); Corrigir Petição Inicial (P/ o Orientador). 
Essas Providências chegarão na caixa de notificações dos colaboradores.

## c) "Editar Casos" (ADICIONAL)

![](https://user-images.githubusercontent.com/55855370/73311143-8cef0b00-4204-11ea-9333-6229bfe90190.PNG)

Descrição:

1 - Essa opção é restrita aos tipos de usuários que possuem permissão para Deferir ou Indeferir casos cadastrados no plantão, ou seja, para permitir os novos caso cadastrados no plantão sejam efetivamente acompanhados pela DAJ.

2 - Os tipos de usuários que tiverem permissão poderão vincular um Estagiário de Direito (e eventualmente um Estagiário da Clínica de Direitos Humanos ou Psicologia) e um Orientador ao caso.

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

## C.2 - Encaminhamento para outras assistências judiciárias
![](https://user-images.githubusercontent.com/55855370/73027741-c09bf080-3e12-11ea-819f-4aad431f4eb2.png)

Descrição:

1 - Caso a DAJ não possa atuar juridicamente no caso do Atendido, há a possibilidade de encaminhá-lo para outras assistência judiciárias de outras Faculdades de Direito.

2 - O Estagiário de Direito escolherá a área jurídica do caso.

3 - O Estagiário de Direito selecionará a região de residência do atendido(a) para indicar a Assistência Judiciária mais próxima de sua residência.

4 - O sistema irá disponibilizar as Assistências Judiciárias que têm disponibilidade para receber o caso e que atuam naquela área jurídica.

5 - A ideia é que mensalmente os Estagiários da Secretaria atualizem o sistema de acordo com o status de cadastramento de casos das outras Assistências Judiciárias. Deste modo, só apareceriam em "Assistências Judiciárias Disponíveis" aquelas que os Estagiários da Secretaria, no determinado mês, apontaram como disponíveis para cadastrar e atuar em novos casos.

6 - Após escolher a área do caso e região da cidade, será possível selecionar a Assistência Judiciária pelo nome para mostrar seu telefone e endereço. O Estagiário de Direito indicará para o atendido onde poderá buscar assistência.

## C.3 - Planilha do Cronograma mensal de Plantão  

![](https://user-images.githubusercontent.com/55855370/73040724-83972480-3e39-11ea-8e89-4bc9a8b820dc.png)

Descrição:

1 - Toda última semana do mês o sistema enviará um e-mail para os Estagiários de Direito e Orientadores escolherem seus dias de Plantão.

2 - O sistema abrirá um calendário para cada usuário escolher os dias.

3 - Orientadores deverão participar de 1 dia de Plantão no mês não podendo haver mais de 2 escalados por dia.

4 - Estagiários de Direito deverão participar de no mínimo 2 Plantões no mês, não podendo haver menos de 3 ou mais que 6 escalados por dia.

5 - Para os Estagiários de Direito é desejável que o sistema permita, inicialmente, o registro de 3 por dia. Quando houver, no mínimo, 3 Estagiários de Direito escalados em cada dia do plantão, o sistema permitirá que outros escolham esses dias que já tenham 3 pessoas escaladas.

6 - O usuário poderá optar que o sistema envie um e-mail para ele um dia antes do Plantão lembrando que no dia seguinte ele está escalado para o Plantão.

## C.4 - “Registro de presença no plantão”

![](https://user-images.githubusercontent.com/55855370/70489642-20e10800-1adb-11ea-8109-ad824c3649f5.jpeg)
![](https://user-images.githubusercontent.com/55855370/70494074-b1721500-1ae8-11ea-81e8-ff98a9234e09.jpeg)

Descrição:

1 - Ao chegar no Plantão de Atendimento o Estagiário de Direito deverá entrar no sistema e registrar o horário de sua chegada.

2 - Da mesma maneira devem proceder o Estagiário da Secretaria e o Orientador que estiver escalado para aquele dia de Plantão.

3 - Ao final do Plantão, os atendentes (estagiários de direito e de secretaria e orientadores) devem registrar no sistema seu horário de saída.

4 - Ao final do Plantão, o Estagiário da Secretaria deverá confirmar no sistema se os horários de chegada e saída declarados pelo Estagiário de Direito e Orientador correspondem à realidade.
