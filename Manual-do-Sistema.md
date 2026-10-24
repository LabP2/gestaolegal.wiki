Manual de uso do Gestão Legal, atualizado para a **versão 3.0** em 07/09/2026. As capturas foram feitas em 03/09/2026 e podem não mostrar os controles acrescentados depois; as instruções abaixo incluem as mudanças até 07/09/2026. Se algo estiver diferente na sua instalação, [avise](https://github.com/gestaolegalufmg/gestaolegal/wiki/Como-reportar-erros-ou-sugerir-melhorias).

Quem pode fazer cada coisa está em [Permissões de Usuários](https://github.com/gestaolegalufmg/gestaolegal/wiki/Permissões-de-Usuários). Quando uma ação for restrita a alguns papéis, o manual avisa.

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

## 1. Primeiros passos

### 1.1 Entrar no sistema

Informe o e-mail cadastrado e a senha. Se a instalação for nova e ainda não existir nenhum usuário, veja o [Manual de Instalação](https://github.com/gestaolegalufmg/gestaolegal/wiki/Manual-de-Instalação#user-content-4-primeiro-acesso).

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

### 1.4 Unidade ativa

As capturas desta seção foram feitas na interface local em 24/10/2026, com dados fictícios para ilustrar o exemplo.

Confira a unidade no cabeçalho antes de consultar ou cadastrar. Quem tem acesso a mais de uma pode trocá-la no seletor; quem tem apenas uma vê sua sigla. O administrador também precisa estar vinculado à unidade e trabalha com uma por vez.

![Seletor de unidade no canto superior direito, com Belo Horizonte e Nova Lima disponíveis](images/unidades-seletor-bh-nl.png)

*Abra o seletor no canto superior direito para escolher a unidade em que vai trabalhar.*

**Uma conta para as duas unidades.** Cada pessoa tem uma única conta, com o mesmo e-mail de acesso e a mesma senha, e pode estar vinculada a Belo Horizonte (BH), Nova Lima (NL) ou ambas. O administrador define esses vínculos em **Gestão de Usuários**, no campo **Unidades** do cadastro ou da edição. Quem atua nas duas pode alternar entre elas sem sair do sistema nem fazer outro login.

**O perfil é o mesmo nas duas unidades.** O papel do usuário — estagiário, professor, orientador, colaborador ou administrador — define suas permissões e pertence à conta. O vínculo com a unidade define onde ele pode trabalhar. Atualmente, uma mesma conta não pode ter um papel em BH e outro em Nova Lima; trocar a unidade ativa não altera seu papel.

![Cadastro ilustrativo de Ana com a função Estagiário de Direito e as unidades Belo Horizonte e Nova Lima selecionadas](images/unidades-cadastro-estagiaria.png)

*Na tela do administrador, Ana tem uma única função e vínculo com as duas unidades no mesmo cadastro.*

Atendidos, casos, orientações, assistências judiciárias, fila, escalas, presenças e relatórios seguem a unidade ativa. Arquivos gerais e links de roteiro são compartilhados; notificações pertencem ao destinatário. Um caso pode manter vínculo com um atendido cadastrado em outra unidade.

Ao trocar de unidade nos detalhes ou na edição de um caso ou atendido, o sistema retorna à lista correspondente. Na consulta ou configuração de uma escala, retorna à lista de escalas. A fila é recarregada com os atendimentos da unidade escolhida.

**Exemplo prático — estagiária que atua em BH e Nova Lima:**

1. Ana tem uma conta com o papel **Estagiário de Direito**, vinculada pelo administrador a **BH** e **Nova Lima**.
2. Ao trabalhar em BH, seleciona **BH** no cabeçalho antes de consultar casos, marcar plantões ou registrar presença. Essas atividades ficam no contexto de BH.
3. Quando for trabalhar em Nova Lima, usa a mesma conta e seleciona **Nova Lima**. Passa a consultar os casos e as escalas dessa unidade e registra sua presença nela, mantendo o papel de estagiária.
4. As escalas e as presenças são separadas: uma inscrição ou presença em BH não vale automaticamente para Nova Lima. Ana deve conferir a unidade ativa antes de cada operação.

![Ana permanece na mesma conta após escolher Nova Lima, com a sigla NL no cabeçalho](images/unidades-estagiaria-nova-lima.png)

*Depois da troca, o cabeçalho mostra NL e a conta de Ana continua a mesma. A lista está vazia porque esta captura usa dados fictícios.*

Se Ana estivesse vinculada somente a BH, não teria a opção de acessar Nova Lima. Para atuar lá, precisaria pedir ao administrador que acrescentasse esse vínculo ao seu cadastro existente.

### 1.5 Busca geral

O campo no alto de qualquer tela procura ao mesmo tempo em atendidos, casos, orientações jurídicas e usuários. Os resultados de atendidos, casos e orientações respeitam a unidade ativa; a busca de usuários é geral e não aplica o filtro de unidade. Use as setas para escolher e Enter para abrir.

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

### 2.2 Consultar e editar

A lista permite buscar por nome, filtrar entre atendidos e assistidos e incluir os inativos. Os ícones à direita de cada linha, na ordem: **ver**, **editar**, **tornar assistido** e **excluir** (esta última só para administradores).

![Lista de atendidos e assistidos](images/atendidos-lista.png)

A tela de detalhe reúne os dados cadastrais, o endereço, os casos e as orientações jurídicas da pessoa.

![Detalhe do atendido](images/atendido-detalhe.png)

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
3. Indique os responsáveis usando os seletores com busca por nome. **Orientador** oferece orientadores e professores; **Estagiário**, estagiários de Direito; **Colaborador**, colaboradores de projeto e externos. **Usuário responsável** usa a lista geral de opções;
4. Clique em salvar.

![Cadastro de caso](images/caso-novo.png)

Ao cadastrar, o sistema avisa por notificação quem foi indicado como responsável.

### 6.2 Consultar

A lista mostra os casos da unidade ativa. **Número do caso** busca o número exato; o campo **Buscar descrição ou nome...** faz a busca textual. Também há filtros por área, **Apenas meus casos**, **Cadastrados por mim** e **Incluir inativos**. O atalho **Meus Casos**, no menu e na tela inicial, já abre a lista filtrada.

![Lista de casos](images/casos-lista.png)

### 6.3 A tela do caso

Mostra a unidade do caso e reúne em um lugar só: dados e responsáveis, descrição, clientes, auditoria (quem criou e quem alterou), processos, arquivos, eventos, lembretes e histórico.

![Tela do caso](images/caso-detalhe.png)

### 6.4 Editar, deferir e excluir

**Editar** muda dados, responsáveis e clientes. A **situação do deferimento** — aguardando deferimento, ativo, indeferido, arquivado, solucionado — é alterada nessa mesma tela.

![Edição de caso](images/caso-editar.png)

**Excluir** um caso é ação de administrador, e desativa o registro em vez de apagá-lo: ele deixa de aparecer nas listas, a não ser que **Incluir inativos** esteja marcado.

### 6.5 Processos e arquivos

- **Novo Processo** registra número, espécie, vara, link, valores da causa e observações do processo judicial ligado ao caso. O número é tratado como texto, preservando zeros à esquerda e pontuação (até 25 caracteres). Os valores inicial e atual aceitam centavos, por exemplo **1.234,56**. A edição carrega os dados existentes; um número já cadastrado é recusado com a mensagem **Já existe um processo cadastrado com esse número.** Excluir processo é ação de administrador.
- **Upload**, no cartão Arquivos, anexa um PDF de até 10 MB. Cada anexo pode ser baixado, **substituído** (o ícone do meio) ou removido.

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

***

## 8. Lembretes e histórico

**Lembretes** são tarefas ligadas ao caso, atribuídas a alguém com data de aviso. Clique em **Novo Lembrete** na tela do caso, descreva a tarefa, escolha a data e o responsável. Quem foi indicado recebe uma notificação.

![Novo lembrete](images/lembrete-novo.png)

**Histórico** é o registro automático do que aconteceu com o caso — criação, alterações e deferimento —, com autor e data. Não é editável.

***

## 9. Notificações

O sino no alto da tela e o item **Notificações** no menu levam à lista de avisos: casos em que você foi incluído, eventos novos, lembretes atribuídos a você e a abertura do plantão.

![Lista de notificações](images/notificacoes.png)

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

***

## 13. Usuários

Toda a gestão de usuários é exclusiva do administrador; os demais papéis não veem o menu.

### 13.1 Cadastrar

1. **Gestão de Usuários › Novo Usuário**;
2. Preencha os dados de acesso (nome, e-mail e função), os dados pessoais, o endereço, as informações acadêmicas e de bolsa e o certificado de atuação na DAJ, quando houver;
3. Selecione as **Unidades** em que a pessoa atua e clique em **Criar Usuário**.

![Cadastro de usuário](images/usuario-novo.png)

**O formulário não pede senha**, e a pessoa recém-cadastrada ainda não consegue entrar. Escolha um destes caminhos logo depois de criar o cadastro:

- abra a tela do usuário, clique em **Alterar Senha** e defina uma senha, que você informa a ela; ou
- peça que ela use o **Esqueci minha senha** da tela de entrada, com o e-mail cadastrado, e escolha a própria senha.

O segundo caminho é preferível: a senha nunca passa por terceiros.

### 13.2 Consultar e editar

A lista mostra nome, e-mail, papel, situação e data de entrada, com filtro por papel, **Só da minha unidade** e a opção de incluir inativos. Por padrão, o administrador vê usuários de todas as unidades, inclusive os que ainda precisa vincular. Na edição, ajuste o campo **Unidades**.

![Lista de usuários](images/usuarios-lista.png)

A tela do usuário reúne os dados cadastrais e dá acesso à edição e à troca de senha.

![Detalhe do usuário](images/usuario-detalhe.png)

### 13.3 Desativar

Desativar substitui a exclusão: a pessoa deixa de entrar no sistema e some das listas de seleção, mas o que ela registrou continua no lugar, com o nome preservado.

### 13.4 Senhas

Cada pessoa troca a própria senha em **Meu Perfil › Alterar Senha**, informando a senha atual. O administrador troca a senha de qualquer usuário pela tela do usuário, sem precisar da senha em vigor. Quem esqueceu a senha resolve sozinho pelo **Esqueci minha senha** (seção 1.2).

![Alteração de senha](images/alterar-senha.png)

### 13.5 Meu perfil

O menu do seu nome, no rodapé da barra lateral, leva a **Meu Perfil** — com dados pessoais, endereço, dados cadastrais, bolsa e agenda de atendimento — e é também por onde se sai do sistema. Da tela do perfil partem os botões **Editar** e **Alterar Senha**. O link **Termos de uso**, logo acima do seu nome, abre os termos, a política de privacidade e o aviso de cookies.

## 14. Unidades

Somente o administrador acessa **Unidades** no menu lateral. **Nova unidade** pede nome e sigla. Na edição, a opção **Unidade ativa** permite desativar sem apagar os registros.

A lista administrativa inclui as inativas. Use **Reativar** para marcá-las como ativas novamente. Unidades inativas deixam de aparecer no seletor. Os vínculos são preservados; para retirar o vínculo de uma pessoa, ajuste seu cadastro. O vínculo das pessoas é definido em **Gestão de Usuários**, no campo **Unidades** do cadastro ou da edição.
