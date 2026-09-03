Esta página descreve **o que cada papel pode fazer no sistema**, conferida contra o código da versão 3.0 em 03/09/2026. É a referência oficial: quando a documentação e o sistema divergirem, vale o que está aqui, e a divergência deve ser [reportada](https://github.com/gestaolegalufmg/gestaolegal/wiki/Como-reportar-erros-ou-sugerir-melhorias).

> A descrição anterior, que refletia a versão 2.0, está preservada em [Permissões de Usuários (histórico)](https://github.com/gestaolegalufmg/gestaolegal/wiki/Permissões-de-Usuários-(histórico)).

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

- **Todo usuário ativo enxerga e edita casos, atendidos, assistidos, orientações jurídicas, assistências judiciárias, eventos, processos, lembretes, histórico, fila de atendimento e arquivos gerais.** O sistema é de uso compartilhado por uma equipe pequena; as restrições são poucas e estão listadas abaixo.
- **Excluir é quase sempre exclusivo do administrador.** Os demais papéis criam e editam, mas não apagam.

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

### Casos, eventos, processos e lembretes

| Ação | Adm. | Orient. | Colab. projeto | Estag. Direito | Colab. externo | Prof. |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| Ver e buscar casos | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Cadastrar caso | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Editar caso | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Deferir / indeferir caso | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Excluir caso | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Criar e editar evento | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Excluir evento | ✅ | somente os que criou | somente os que criou | somente os que criou | somente os que criou | somente os que criou |
| Criar e editar processo | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Excluir processo | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| Anexar e substituir arquivo do caso | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Criar lembretes e registrar histórico | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Editar os links de roteiro | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ |

### Plantão e atendimento

| Ação | Adm. | Orient. | Colab. projeto | Estag. Direito | Colab. externo | Prof. |
|---|:--:|:--:|:--:|:--:|:--:|:--:|
| Ver a escala do plantão | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Marcar e desmarcar o próprio plantão | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Configurar a abertura do plantão | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ |
| Registrar a própria entrada e saída | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Confirmar presença dos colaboradores | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ |
| Operar a fila de atendimento | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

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
- **Notificações de abertura do plantão** chegam a orientadores e estagiários de Direito; as demais vão a quem tem relação direta com o caso.
- **Usuários desativados** não entram no sistema nem aparecem nas listas de seleção, independentemente do papel.
- **Primeiro administrador**: criado uma única vez pela tela `/setup-admin`, com o token do servidor. Depois que existe um administrador, a tela para de funcionar.

## Onde isso é decidido no código

As restrições ficam no decorator `@authorized` de cada rota da API (`gestaolegal/controllers/`); o menu lateral e a tela inicial escondem o que o papel não acessa, mas quem barra de fato é o backend. Alterar uma permissão significa mudar o decorator da rota — e, para a interface não oferecer um caminho que termina em recusa, também a lista de papéis correspondente em `web/src/lib/components/app-sidebar.svelte`.
