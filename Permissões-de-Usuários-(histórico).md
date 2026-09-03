> ⚠️ **Página histórica.** Descreve as permissões da versão 2.0 do sistema e
> **não vale mais**. A referência atual é
> [Permissões de Usuários](https://github.com/gestaolegalufmg/gestaolegal/wiki/Permissões-de-Usuários).
> Mantida só para consulta de como o sistema funcionava antes da 3.0.

**Cadastrar Usuários**

| Ação                                                                       | Administrador | Orientador            | Colaborador de projeto (Secretaria) | Estagiário de Direito                                  | Colaborador Externo   | Professor |
|----------------------------------------------------------------------------|---------------|-----------------------|-------------------------------------|--------------------------------------------------------|-----------------------|-----------|
| Criar usuário                                                              | S          | N              | N                            | N                                               | N              | S      |
| Editar usuário                                                             | S          | N              | N                            | N                                               | N              | S      |
| Excluir usuário                                                            | S          | N              | N                            | N                                               | N              | N  |

**Plantão - marcação e presença**

| Ação                                                                       | Administrador | Orientador            | Colaborador de projeto (Secretaria) | Estagiário de Direito                                  | Colaborador Externo   | Professor |
|----------------------------------------------------------------------------|---------------|-----------------------|-------------------------------------|--------------------------------------------------------|-----------------------|-----------|
| Indicar dias nos quais haverá plantão                                      | S          | N              | S                                | N                                               | N              | N  |
| Indicar dia a partir do qual N mais alterar a tabela do plantão     | S          | N              | S                                | N                                               | N              | N  |
| Selecionar dias para fazer plantão                                         | S          | S                  | S                                | S                                                   | S                  | S      |
| Alterar dias para fazer plantão (dentro do prazo para alteração)           | S          | S                  | S                                | S                                                   | S                  | S      |
| Alterar dias para fazer plantão (fora do prazo para alteração)             | S          | N              | S                                | N                                               | N              | N  |
| Registrar presença no plantão                                              | S          | S                  | S                                | S                                                   | S                  | S      |
| Confirmar presença no plantão                                              | S          | N              | S                                | N                                               | N              | S      |
| Alterar presença no plantão                                                | N      | N              | N                            | N                                               | N              | N  |


**Plantão - atendimento inicial**

| Ação                                                                       | Administrador | Orientador            | Colaborador de projeto (Secretaria) | Estagiário de Direito                                  | Colaborador Externo   | Professor |
|----------------------------------------------------------------------------|---------------|-----------------------|-------------------------------------|--------------------------------------------------------|-----------------------|-----------|
| Fazer cadastro inicial do atendido                                         | S          | N              | S                                | S                                                   | N              | N  |
| Complementar cadastro inicial do atendido (tornar o atendido em assistido) | S          | N              | N                            | S                                                   | N              | N  |
| Editar cadastro do atendido                                                | S          | N              | S                                | S                                                   | N              | S      |
| Editar cadastro do assistido                                               | S          | N              | S                                | S (aos assistidos vinculados a casos do estagiário) | N              | S      |
| Excluir cadastro do atendido                                               | S          | N              | N                            | N                                               | N              | S      |
| Excluir cadastro do assistido                                              | S          | N              | N                            | N                                               | N              | S      |

**Plantão - Orientação Jurídica**

| Ação                                                                       | Administrador | Orientador            | Colaborador de projeto (Secretaria) | Estagiário de Direito                                  | Colaborador Externo   | Professor |
|----------------------------------------------------------------------------|---------------|-----------------------|-------------------------------------|--------------------------------------------------------|-----------------------|-----------|
| Criar orientação jurídica                                                  | S          | N              | N                            | S                                                   | N              | N  |
| Associar orientação jurídica a atendido                                    | S          | N              | N                            | S                                                   | N              | S      |
| Editar orientação jurídica                                                 | S          | N              | N                            | N                                               | N              | S      |
| Excluir orientação jurídica                                                | S          | N              | N                            | N                                               | N              | N  |

**Plantão - Direcionamento para outra assistência judiciária**

| Ação                                                                       | Administrador | Orientador            | Colaborador de projeto (Secretaria) | Estagiário de Direito                                  | Colaborador Externo   | Professor |
|----------------------------------------------------------------------------|---------------|-----------------------|-------------------------------------|--------------------------------------------------------|-----------------------|-----------|
| Fazer cadastro da assistência judiciária                                   | S          | N              | S                                | N                                               | S                  | S      |
| Alterar cadastro da assistência judiciária                                 | S          | N              | S                                | N                                               | S                  | S      |
| Excluir cadastro da assistência judiciária                                 | S          | N              | S                                | N                                               | N              | S      |

**Plantão - Roteiros**

| Ação                                                                       | Administrador | Orientador            | Colaborador de projeto (Secretaria) | Estagiário de Direito                                  | Colaborador Externo   | Professor |
|----------------------------------------------------------------------------|---------------|-----------------------|-------------------------------------|--------------------------------------------------------|-----------------------|-----------|
| Criar roteiros                                                             | S          | N              | N                            | N                                               | S                  | S      |
| Editar roteiros                                                            | S          | N              | N                            | N                                               | S                  | S      |
| Excluir roteiros                                                           | S          | N              | N                            | N                                               | S                  | S      |

**Plantão - anotação de casos**

| Ação                                                                       | Administrador | Orientador            | Colaborador de projeto (Secretaria) | Estagiário de Direito                                  | Colaborador Externo   | Professor |
|----------------------------------------------------------------------------|---------------|-----------------------|-------------------------------------|--------------------------------------------------------|-----------------------|-----------|
| Criar caso                                                              | S          | N              | N                            | S                                                   | N              | S      |
| Associar caso a assistido                                                  | S          | S                  | N                            | S                                                   | N              | S      |
| Associar caso a orientador                                                 | S          | S                  | N                            | N                                               | N              | S      |
| Associar caso a estagiário                                                 | S          | S                  | N                            | N                                               | N              | S      |
| Associar caso a colaborador externo                                        | S          | S                  | N                            | N                                               | N                  | S      |
| Associar caso a área                                                       | S          | S                  | N                            | S                                                   | N                 | S      |
| Alterar a área do caso                                                     | S          | S                  | N                            | N                                               | N              | S      |
| Editar caso (relatório)                                                    | S          | S                  | N                            | N                                               | N              | S      |
| Excluir caso                                                               | S          | N              | N                            | N                                               | N              | N  |

**Análise dos casos**

| Ação                                                                       | Administrador | Orientador            | Colaborador de projeto (Secretaria) | Estagiário de Direito                                  | Colaborador Externo   | Professor |
|----------------------------------------------------------------------------|---------------|-----------------------|-------------------------------------|--------------------------------------------------------|-----------------------|-----------|
| Deferir caso                                                               | S          | N              | N                            | N                                               | N              | S      |
| Indeferir caso                                                             | S          | N              | N                            | N                                               | N              | S      |

**Condução dos casos**

| Ação                                                                       | Administrador | Orientador            | Colaborador de projeto (Secretaria) | Estagiário de Direito                                  | Colaborador Externo   | Professor |
|----------------------------------------------------------------------------|---------------|-----------------------|-------------------------------------|--------------------------------------------------------|-----------------------|-----------|
| Criar lembrete                                                             | S          | S                  | N                            | S                                                   | S                  | N  |
| Editar lembrete                                                            | S          | S                  | N                            | S                                                   | S                  | N  |
| Excluir lembrete                                                           | S          | S (só o que criou) | N                            | S (só o que criou)                                  | S (só o que criou) | N  |
| Criar evento                                                               | S          | S                  | N                            | S                                                   | S                  | N  |
| Editar evento                                                              | S          | S                  | N                            | S                                                   | S                  | N  |
| Excluir evento                                                             | S          | S (só o que criou) | N                            | S (só o que criou)                                  | S (só o que criou) | N  |
| Criar processo                                                             | S          | S                  | N                            | S                                                   | S                  | N  |
| Editar processo judicial                                                   | S          | S                  | N                            | S                                                   | S                  | N  |
| Excluir processo judicial                                                  | S          | S (só o que criou) | N                            | S (só o que criou)                                  | S (só o que criou) | N  |

**Status dos casos**

| Ação                                                                       | Administrador | Orientador            | Colaborador de projeto (Secretaria) | Estagiário de Direito                                  | Colaborador Externo   | Professor |
|----------------------------------------------------------------------------|---------------|-----------------------|-------------------------------------|--------------------------------------------------------|-----------------------|-----------|
| Tornar o caso ativo (ver deferir o caso)                                   | S          | N              | N                            | N                                               | N              | S      |
| Tornar o caso indeferido (ver indeferir o caso)                            | S          | N              | N                            | N                                               | N              | S      |
| Tornar o caso arquivado                                                    | S          | S                  | N                            | N                                               | N              | S      |
| Tornar o caso solucionado                                                  | S          | S                  | N                            | N                                               | N              | S      |


**Relatórios**  

| Ação                                                                       | Administrador | Orientador            | Colaborador de projeto (Secretaria) | Estagiário de Direito                                  | Colaborador Externo   | Professor |
|----------------------------------------------------------------------------|---------------|-----------------------|-------------------------------------|--------------------------------------------------------|-----------------------|-----------|
| Gerar relatórios                                                           | S          | N              | N                            | N                                               | S                  | S      |
| **Arquivos**
| Criar arquivo                                                              | S          | N              | S                                | N                                               | S                  | S      |
| Editar arquivo                                                             | S          | N              | S                                | N                                               | S                  | S      |
| Excluir arquivo                                                            | S          | N              | S                                | N                                               | N              | S      |

Obs.: Ne incluiu quais usuários Sm visualizar cada tipo de  informação pois todas as informações devem ser de visualização livre para todos os tipos de usuário. 