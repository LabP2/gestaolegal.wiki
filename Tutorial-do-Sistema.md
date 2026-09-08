Tutoriais passo a passo das operações mais frequentes, atualizados para a **versão 3.0** em 07/09/2026. Para a visão geral de cada módulo, veja o [Manual do Sistema](https://github.com/gestaolegalufmg/gestaolegal/wiki/Manual-do-Sistema).

> As capturas são de 03/09/2026; os passos abaixo incorporam os controles posteriores de unidades.

| # | Tutorial |
|---|---|
| 1 | [Cadastro de usuário](#user-content-1-cadastro-de-usuário) |
| 2 | [Cadastro de atendido durante o plantão](#user-content-2-cadastro-de-atendido-durante-o-plantão) |
| 3 | [Recuperação da própria senha](#user-content-3-recuperação-da-própria-senha) |

## 1. Cadastro de usuário

### 1.1 Definição

Cadastrar um usuário é registrar quem trabalha na DAJ — orientadores, estagiários, colaboradores e professores — para que a pessoa entre no sistema e possa ser indicada como responsável por casos, plantões e lembretes.

**Só o administrador cadastra usuários.** Os demais papéis não veem o menu **Gestão de Usuários**.

### 1.2 Procedimentos

**1.2.1** Entre no sistema e clique em **Gestão de Usuários**, o primeiro item da barra lateral. A lista mostra quem já está cadastrado, com filtro por papel, **Só da minha unidade** e a opção **Incluir inativos**. Sem marcar **Só da minha unidade**, a lista administrativa abrange todas as unidades.

![Lista de usuários](images/usuarios-lista.png)

**1.2.2** Clique em **Novo Usuário**.

**1.2.3** Preencha o formulário. Os campos obrigatórios estão marcados; os demais podem ser completados depois, pela edição.

- **Unidades**: selecione as unidades em que a pessoa atua; esse vínculo define as opções de navegação, inclusive para administradores;
- **Dados de acesso**: nome completo, e-mail (é com ele que a pessoa entra) e função no sistema;
- **Dados pessoais**: nome, nascimento, CPF, RG, profissão, OAB quando houver, telefone e celular;
- **Endereço**: informe o CEP e o sistema preenche logradouro, bairro, cidade e estado;
- **Dados acadêmicos e de bolsa**: matrícula, se é bolsista, tipo de bolsa e período;
- **Agenda de atendimento**: horário, suplente e férias, quando se aplicar;
- **Certificado de atuação na DAJ**, quando for o caso.

![Cadastro de usuário](images/usuario-novo.png)

**1.2.4** Clique em **Criar Usuário**. A confirmação aparece no canto da tela e a pessoa passa a constar na lista.

**1.2.5** Dê à pessoa uma forma de entrar. O formulário não pede senha, e o cadastro nasce sem senha utilizável. Ou você abre a tela do usuário, clica em **Alterar Senha** e define uma, que informa a ela; ou — melhor — pede que ela use o **Esqueci minha senha** da tela de entrada, informando o e-mail cadastrado, e escolha a própria senha (tutorial 3).

### 1.3 Observações

- Se algum campo obrigatório ficar em branco, ou o CPF for inválido, o próprio formulário aponta o erro embaixo do campo e o cadastro não é enviado.
- O e-mail não pode se repetir: cada pessoa tem um cadastro só.
- Quem deixa a DAJ deve ser **desativado**, nunca excluído — assim o histórico de casos e plantões continua com o nome dela.
- Se a pessoa esquecer a senha depois, não é preciso incomodar o administrador: o **Esqueci minha senha** da tela de entrada resolve (tutorial 3).

## 2. Cadastro de atendido durante o plantão

### 2.1 Definição

Cadastrar um atendido é registrar quem procura a DAJ, com os dados pessoais e as informações da triagem. É o primeiro passo do plantão: sem cadastro, a pessoa não entra na fila nem pode receber orientação jurídica ou caso.

Qualquer pessoa com acesso ao sistema pode cadastrar um atendido.

### 2.2 Procedimentos

**2.2.1** Confira primeiro a unidade ativa no cabeçalho. Na barra lateral, abra **Plantão** e clique em **Atendidos e Assistidos**. Antes de cadastrar, **busque pelo nome ou pelo CPF**: quem já veio antes costuma estar cadastrado.

![Lista de atendidos e assistidos](images/atendidos-lista.png)

**2.2.2** Clique em **Novo Atendido**.

**2.2.3** Preencha o formulário:

- **Dados pessoais**: nome, data de nascimento, CPF, estado civil, telefone, celular e e-mail;
- **Endereço**: informe o CEP e confira o preenchimento automático;
- **Triagem**: como conheceu a DAJ, se procurou outro local antes e qual, e as observações do atendimento;
- **Pessoa jurídica**: responda se há PJ constituída. Em caso afirmativo, informe o CNPJ e, se quem procurou não for o representante legal, os dados dele. Se não houver PJ, indique se pretende constituir uma.

![Cadastro de atendido](images/atendido-novo.png)

**2.2.4** Clique em **Cadastrar**. O sistema abre a tela do atendido recém-criado.

**2.2.5** De volta à lista, inclua a pessoa na fila do dia: **Plantão › Fila de atendimento › Incluir na Fila de Atendimento**, busque e selecione o atendido cadastrado, escolha o tipo de senha e confirme. A data de entrada é registrada pelo sistema, e a fila pertence à unidade ativa.

### 2.3 Observações

- **Atendido** é quem procura a DAJ; **assistido** é quem, após o questionário socioeconômico, passa a ser acompanhado. O questionário é preenchido depois, pelo ícone **Tornar Assistido** na lista.
- Cadastro e fila são operações separadas: cadastrar não põe a pessoa na fila.
- Antes de criar um cadastro novo, procure pelo CPF. Cadastros repetidos separam o histórico de uma mesma pessoa em dois lugares.

## 3. Recuperação da própria senha

### 3.1 Definição

Quem esqueceu a senha redefine sozinho, por e-mail, sem depender do administrador.

### 3.2 Procedimentos

**3.2.1** Na tela de entrada, clique em **Esqueci minha senha**.

![Tela de entrada](images/login.png)

**3.2.2** Informe o e-mail cadastrado no sistema e clique em **Enviar link de redefinição**.

![Pedido de recuperação](images/esqueci-a-senha.png)

**3.2.3** Abra a caixa de entrada desse e-mail e clique no endereço da mensagem "Recuperação de senha Gestão Legal".

**3.2.4** Escolha a senha nova, digite-a de novo para confirmar e clique em **Redefinir senha**. O sistema leva você de volta à tela de entrada, onde já é possível entrar com a senha nova.

![Escolha da senha nova](images/redefinir-senha.png)

### 3.3 Observações

- O link **vale por uma hora e serve uma única vez**. Se expirar, ou se já tiver sido usado, peça outro pelo mesmo caminho.
- A senha precisa ter no mínimo 8 caracteres, e as duas digitadas têm de coincidir.
- A mensagem na tela é sempre a mesma, exista ou não conta com aquele e-mail. Se nada chegar, confira se digitou o endereço certo, olhe a caixa de spam e, persistindo, procure o administrador.
- Se o pedido for repetido muitas vezes seguidas, o sistema para de enviar por alguns minutos. Espere e tente de novo.
