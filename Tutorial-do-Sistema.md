Tutoriais passo a passo das operações mais frequentes, atualizados para a **versão 3.5.1** em 21/11/2026. Para a visão geral de cada módulo, veja o [Manual do Sistema](https://github.com/gestaolegalufmg/gestaolegal/wiki/Manual-do-Sistema).

> As capturas dos tutoriais 1 a 3 são de 03/09/2026; os passos incorporam os controles posteriores de unidades. As dos tutoriais 4 a 6 são de 20/11/2026, feitas em ambiente de demonstração com dados fictícios.

| # | Tutorial |
|---|---|
| 1 | [Cadastro de usuário](#user-content-1-cadastro-de-usuário) |
| 2 | [Cadastro de atendido durante o plantão](#user-content-2-cadastro-de-atendido-durante-o-plantão) |
| 3 | [Recuperação da própria senha](#user-content-3-recuperação-da-própria-senha) |
| 4 | [Monitoramento de publicações no DJEN](#user-content-4-monitoramento-de-publicações-no-djen) |
| 5 | [Triagem e importação de publicações do DJEN](#user-content-5-triagem-e-importação-de-publicações-do-djen) |
| 6 | [Cadastro de processo sem caso](#user-content-6-cadastro-de-processo-sem-caso) |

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

## 4. Monitoramento de publicações no DJEN

### 4.1 Definição

Monitorar é pedir ao sistema que consulte o Diário de Justiça Eletrônico Nacional todos os dias por uma OAB, pelo nome de uma parte ou por um número de processo, e guarde o que encontrar. A rotina roda às **04h**, **10h** e **16h**, horário de Brasília. Processos são consultados pelo histórico completo; OAB e nome da parte, pelos últimos 7 dias (04h) ou 3 dias (10h e 16h).

Só administrador, professor e orientador acessam o monitoramento, e o menu **DJEN** só aparece quando a integração está habilitada para o NPJ.

### 4.2 Procedimentos

**4.2.1** Confira a unidade ativa no cabeçalho: o item monitorado e as publicações dele pertencem a essa unidade. Abra **DJEN › Monitoramento**. Na dúvida, clique no **?** ao lado do título.

![Ajuda do monitoramento](images/djen-monitoramento-ajuda.png)

**4.2.2 Por OAB.** Na aba **OAB**, digite número/UF (por exemplo, **123456/MG**) e clique em **Adicionar ao monitoramento**. A rotina consulta essa OAB em todos os tribunais. Para trazer já as publicações recentes, clique em **Buscar agora**.

![Aba OAB](images/djen-monitoramento-oab.png)

**4.2.3 Por nome da parte.** Na aba **Nome da Parte**, digite o nome e clique em **Adicionar** (ou use **Selecionar Atendidos** para trazer o nome e as variações de um atendido). **Escolha pelo menos um tribunal** em **Tribunais** e clique em **Adicionar nomes ao monitoramento**. Cada tribunal marcado é uma consulta separada, só nele. Sem tribunal, o sistema não deixa monitorar.

![Aviso de tribunal obrigatório para monitorar por nome](images/djen-monitoramento-parte.png)

**4.2.4 Por número do processo.** Na aba **Número do Processo**, informe o número CNJ e clique em **Adicionar ao monitoramento**. Processos de casos com número CNJ já entram sozinhos, com a marca **Cadastro automático**. **Buscar todas as publicações** traz o histórico completo do processo. O número precisa ter os **20 dígitos do padrão CNJ**; com número incompleto, o processo não é monitorado e a tela do processo avisa.

**4.2.5** Para conferir as consultas, abra **Logs de varredura** e clique numa linha: aparecem a situação, a duração, os parâmetros usados e o erro, se houver. Na busca por nome, há uma linha para cada tribunal.

![Logs de varredura](images/djen-monitoramento-logs.png)

**4.2.6** Para acompanhar a rotina automática como um todo, clique em **Ver execuções**, no alto do Monitoramento. Cada linha é uma rodada da rotina, com a situação **OK**, **Parcial** ou **Erro**. Clique numa execução **Parcial** ou **Erro** para ver qual consulta falhou e por quê.

![Execução parcial expandida](images/djen-execucao-parcial.png)

### 4.3 Observações

- **Pausar** suspende o item na rotina; **Remover** tira o item do monitoramento. Nos dois casos, as publicações já recebidas continuam no acervo.
- O período da busca manual vai até 30 dias, com até 10 tribunais. Na rotina automática, OAB e nome da parte usam as janelas de 7 e 3 dias; processos, o histórico completo.
- Prefira o nome completo e os tribunais em que a parte de fato litiga: nomes comuns trazem homônimos.
- Se a tela avisar que o monitoramento automático está desligado, só as buscas manuais funcionam naquele ambiente.
- Uma consulta que falhou na rotina é repetida automaticamente na rodada seguinte, desde o último sucesso daquele item; as publicações do período não se perdem.

## 5. Triagem e importação de publicações do DJEN

### 5.1 Definição

Toda publicação capturada fica no acervo como **Não analisado** até alguém decidir: **importar** (vincular ao processo, ou criar o processo sem caso) ou **descartar**. Importar uma publicação de processo de caso gera evento no caso e avisa a equipe.

Administrador, professor e orientador fazem a triagem. Os demais papéis veem só as publicações já vinculadas.

### 5.2 Procedimentos

**5.2.1** Abra **DJEN › Publicações** e escolha **Situação: Não analisado**. Use os outros filtros para reduzir a lista: nome da parte, número do processo, OAB, tribunal, período.

![Publicações do DJEN](images/djen-publicacoes.png)

**5.2.2** Clique na seta à direita da linha para ler o trecho. Em **Parte para importar**, confira o atendido sugerido; se estiver errado, clique em **Escolher outro atendido**.

**5.2.3** Clique em **Confirmar parte e importar**. A situação passa a **Importado** e aparece o link para o processo.

![Importação de uma publicação com a parte sugerida](images/djen-publicacoes-importar-linha.png)

**5.2.4** Para várias publicações, marque as linhas (ou **Selecionar todas**) e clique em **Importar**. Confira na janela quantas estão aptas e confirme. As que precisam de revisão da parte ficam de fora e devem ser importadas uma a uma.

![Importação em lote](images/djen-importar-lote.png)

**5.2.5** O que não interessa ao NPJ vai para **Descartar**. A publicação continua no acervo, com a situação **Descartado**.

**5.2.6** Para ler o texto integral, os advogados e o histórico, clique no olho da linha.

### 5.3 Observações

- O atendido sugerido vem do nome completo ou de uma variação cadastrada em **Nomes para o DJEN**, na ficha do atendido. Cadastrar as variações (siglas, grafias antigas) melhora as sugestões.
- Importar uma publicação de processo que ainda não existe cria um **processo sem caso**, com a parte escolhida. Depois, pela tela do processo, é possível vinculá-lo a um caso.
- Para avaliar relevância sem importar nem descartar, existe **DJEN › Acervo para treino (experimental)**, com os contextos de classificação (Manual, seção 16.3). Por ser experimental, ainda não é para uso no dia a dia.

## 6. Cadastro de processo sem caso

### 6.1 Definição

Processo sem caso é o processo acompanhado pelo NPJ sem abertura de caso e sem triagem das partes — por exemplo, os processos da Procuradoria. Ele aparece em **Processos** e, com número CNJ, entra no monitoramento do DJEN.

Podem cadastrar: administrador, professor, orientador e colaborador de projeto.

### 6.2 Procedimentos

**6.2.1** Confira a unidade ativa e abra **Processos › Novo processo sem caso**.

**6.2.2** Preencha espécie, número (com ou sem máscara), vara e, se houver, link, valores, datas, identificação e observações.

**6.2.3** Em **Partes**, clique em **Selecionar Atendidos** para escolher quem já tem cadastro. Se a parte não tiver, clique em **Cadastrar parte sem triagem**, informe o nome (CPF, CNPJ e observações são opcionais) e clique em **Cadastrar**.

![Cadastro de parte sem triagem](images/processo-parte-sem-triagem.png)

**6.2.4** Se quiser, indique o polo de cada parte e clique em **Criar Processo**.

![Partes do processo, com a parte sem triagem no polo passivo](images/processo-novo-partes.png)

**6.2.5** Na tela do processo, clique em **Buscar todas as publicações** para trazer de imediato o histórico do DJEN.

![Processo sem caso com a publicação encontrada](images/processo-sem-caso-detalhe.png)

### 6.3 Observações

- Antes de cadastrar a parte sem triagem, busque pelo nome: ela pode já existir como atendido.
- A parte sem triagem fica com o selo **Sem triagem** e pode ser completada depois na ficha do atendido, onde também se cadastram as variações do nome para o DJEN.
- Se o processo passar a ter caso, use **Vincular a caso** na tela do processo.
