Esta página descreve **o que cada papel pode fazer no sistema**, conferida contra o código da versão 3.0 em 07/09/2026. A tabela registra as regras verificadas no código; qualquer divergência observada deve ser [reportada](https://github.com/LabP2/gestaolegal/wiki/Como-reportar-erros-ou-sugerir-melhorias).

> A descrição anterior, que refletia a versão 2.0, está preservada em [Permissões de Usuários (histórico)](https://github.com/LabP2/gestaolegal/wiki/Permissões-de-Usuários-(histórico)).

## Papéis

Cada usuário tem exatamente um papel, escolhido no cadastro:

| Papel | Como aparece no sistema |
|---|---|
| Administrador | `admin` |
| Orientador | `orient` |
| Colaborador de projeto | `colab_proj` |
| Estagiário de Direito | `estag_direito` |
| Colaborador externo | `colab_ext` |
| Professor | `prof` |

Duas observações valem para a tabela inteira:

- **O acesso aos dados de atendimento respeita a unidade ativa e as permissões abaixo.** Todos os papéis, inclusive administrador, selecionam as unidades ativas às quais estão vinculados. Arquivos gerais e links de roteiro são compartilhados entre unidades; notificações pertencem ao destinatário. O histórico automático do caso não é editável.
- **Excluir é quase sempre exclusivo do administrador.** Os demais papéis criam e editam, mas em geral não apagam; as exceções, como os arquivos do caso, estão indicadas na tabela.

## Tabela de permissões

Legenda: ✅ pode, ❌ não pode.

### Usuários

| Ação | Adm. | Orient. | Colab. projeto | Estag. Direito | Colab. externo | Prof. |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| Ver a lista de usuários | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Criar usuário | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Editar usuário | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Desativar usuário | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Editar o próprio perfil | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Alterar a própria senha | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Alterar a senha de outra pessoa | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |

O administrador troca a senha de terceiros sem informar a senha atual. Todos os outros só trocam a própria, e informando a senha em vigor. Quem esqueceu a senha usa o **Esqueci minha senha** da tela de entrada, que não depende de ninguém.

### Unidades

| Ação | Adm. | Orient. | Colab. projeto | Estag. Direito | Colab. externo | Prof. |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| Selecionar unidade ativa | vinculadas | vinculadas | vinculadas | vinculadas | vinculadas | vinculadas |
| Criar, editar, desativar e reativar unidade | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Definir vínculos de usuários com unidades | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |

A lista administrativa de usuários abrange todas as unidades por padrão; **Só da minha unidade** restringe aos vinculados à unidade ativa. Esse filtro não amplia o acesso aos dados de atendimento. A busca geral de usuários também não aplica o filtro de unidade. O seletor oculta unidades inativas. Na API verificada, a validação do cabeçalho confere o vínculo, mas não o estado ativo da unidade; desativá-la não revoga por si só os vínculos existentes.

### Casos, eventos, processos e lembretes

| Ação | Adm. | Orient. | Colab. projeto | Estag. Direito | Colab. externo | Prof. |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| Ver e buscar casos | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Cadastrar caso | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Editar caso | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Deferir / indeferir caso | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Excluir caso | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Adicionar anexos a evento | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Remover anexo de evento | ✅ | somente dos eventos que criou | somente dos eventos que criou | somente dos eventos que criou | somente dos eventos que criou | somente dos eventos que criou |
| Criar e editar evento | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Excluir evento | ✅ | somente os que criou | somente os que criou | somente os que criou | somente os que criou | somente os que criou |
| Criar e editar processo | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Excluir processo | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Ver e baixar arquivo do caso | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Anexar arquivo ao caso | ✅ | ✅ | ❌ | ✅ | ✅ | ✅ |
| Substituir arquivo do caso | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ |
| Excluir arquivo do caso | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ |
| Criar lembretes e registrar histórico | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Editar os links de roteiro | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ |

As quatro linhas de arquivo do caso foram revistas em 30/11/2026 e valem a partir da versão que incluir a mudança do [#159](https://github.com/LabP2/gestaolegal/issues/159); nas versões anteriores, todos os papéis anexam, substituem e excluem. A data de conferência do início da página continua valendo para as demais linhas.

### Plantão e atendimento

| Ação | Adm. | Orient. | Colab. projeto | Estag. Direito | Colab. externo | Prof. |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| Ver a escala do plantão | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Marcar e desmarcar o próprio plantão | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Criar, configurar e cancelar escala | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ |
| Registrar a própria entrada e saída | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Confirmar presença dos colaboradores | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ |
| Operar a fila de atendimento | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Inscrições próprias seguem o prazo da escala. Administrador e colaborador de projeto podem ajustar as próprias inscrições fora do prazo. Escalas de legado ou canceladas não podem ser editadas nem receber inscrições. Encerrar o prazo não apaga a escala.

### Atendidos, assistidos e orientações

| Ação | Adm. | Orient. | Colab. projeto | Estag. Direito | Colab. externo | Prof. |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| Ver, cadastrar e editar atendido | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Tornar atendido em assistido | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Excluir atendido | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Cadastrar e editar orientação jurídica | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Excluir orientação jurídica | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Cadastrar, editar e encaminhar assistência judiciária | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Excluir assistência judiciária | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |

### Arquivos gerais, relatórios e notificações

| Ação | Adm. | Orient. | Colab. projeto | Estag. Direito | Colab. externo | Prof. |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| Ver e baixar arquivos gerais | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Cadastrar e editar arquivo geral | ✅ | ❌ | ✅ | ❌ | ✅ | ✅ |
| Excluir arquivo geral | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ |
| Gerar relatórios | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ |
| Ver as próprias notificações | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Usar a busca geral | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

Os quatro relatórios (casos cadastrados, casos por status, casos por orientação e horários de chegada e saída) seguem a mesma regra: administrador, orientador e colaborador externo.

## Regras que não dependem do papel

- **Excluir evento**: além do administrador, quem criou o evento pode excluí-lo, seja qual for o papel.
- **Notificações de abertura do plantão** chegam a orientadores e estagiários de Direito vinculados à unidade; as demais vão a quem tem relação direta com o caso.
- **Usuários desativados** não entram no sistema nem aparecem nas listas de seleção, independentemente do papel.
- **Primeiro administrador**: criado uma única vez pela tela `/setup-admin`, com o token do servidor. Depois que existe um administrador, a tela para de funcionar.

## Onde isso é decidido no código

As restrições por papel ficam no decorator `@authorized` de cada rota da API (`gestaolegal/controllers/`); o menu lateral e a tela inicial escondem o que o papel não acessa, mas quem barra de fato é o backend. A unidade ativa é validada por `@authenticated` e aplicada nas consultas; autoria, prazo e situação da escala também são verificados pelos services. Alterar uma permissão por papel significa mudar o decorator da rota — e, para a interface não oferecer um caminho que termina em recusa, também a lista de papéis correspondente em `web/src/lib/components/app-sidebar.svelte`.
