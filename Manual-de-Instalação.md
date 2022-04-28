O Gestão Legal foi desenvolvido principalmente em [Python](https://www.python.org/) e [Flask](https://flask.palletsprojects.com/en/2.0.x/).

Utiliza como banco de dados o MySQL.

Para deployment do sistema, foram desenvolvidos conteiners em [Docker](https://www.docker.com/) e [Docker Compose](https://docs.docker.com/compose/).

## Instruções para instalação do servidor sistema.

O Gestão Legal deve ser instalado num servidor Linux, preferencialmente [Ubuntu Server](https://ubuntu.com/download/server) ou [CentOS](https://www.centos.org/), ambientes nos quais ele já foi testado.

Neste manual iremos cobrir a instalação em Ubuntu Server. Um usuário moderadamente experiente poderá facilmente adaptar o processo para CentOS ou para outras distribuições Linux.

Como o sistema se utiliza de conteiners Docker para deployment, ele pode ser executado em outros sistemas operacionais. Entretanto, nunca nos utilizamos de outros ambientes em teste ou em produção. O Gestão Legal é também um sistema livre, razão pela qual achamos justificável cobrir o processo de instalação em sistemas também livres de modo a baratear o acesso. No futuro, caso surja interesse e demanda da comunidade, poderão ser feitas instruções e eventuais adaptações para deployment em Windows Server ou MacOS.

### Instruções para instalação no Ubuntu Server

#### Instalação do ambiente de produção

A maneira mais simples (e recomendada) de deployment da aplicação é por meio de conteineres Docker.

A primeira coisa a se fazer é instalar o Docker e o Docker Compose. Para tanto, na raiz do repositório você pode encontrar o script:

```
install_docker_docker_compose.sh
```

Antes de executá-lo, certifique-se de que o arquivo está com permissão para execução

```
$ chmod +x install_docker_docker_compose.sh
```

Para executá-lo você deve ter permissões de super usuário (sudo):

```
$ sudo ./install_docker_docker_compose.sh
```

O script irá adicionar os repositórios do docker e realizar sua instalação. Em seguida, irá baixar o docker compose e também realizar a instalação.

Para testar se a instalação foi bem sucedida, teste na linha de comando:

```
$ docker --version
> Docker version 20.10.8, build 3967b7d
$ docker-compose --version
> docker-compose version 1.29.2, build 5becea4c
```

Existem alguns arquivos que controlam o deployment com docker:

```
docker-compose.yml
docker-compose.prod.yml
docker-compose.override.yml
```

Esses arquivos permitem a criação dos conteiners da aplicação (app_gl), do banco de dados (db_gl) e do [Adminer](https://www.adminer.org/), que é um gerenciador de bancos de dados online em PHP, que permite acesso ao banco da aplicação.

Também é fornecido um arquivo [Make](https://www.gnu.org/software/make/) para conveniência, que executa de maneira mais simples os necessários comandos do docker-compose:

```
$ make run
```
Executa em modo de desenvolvimento ([Flask - Configuration Handling](https://flask.palletsprojects.com/en/2.0.x/config/)) com flask_env=development.

O comando de execução é flask run.

```
$ make run_production
```
Executa em modo de produção, com flask_env=production.

O comando de execução é com o [Gunicorn](https://gunicorn.org/).

```
$ make stop
```
Para todos os conteiners.

## Criando o banco de dados

```
$ docker exec -ti app_gl bash
```


```
$ flask db init
$ flask db migrate
$ flask db upgrade
```
Atenção:
* Deleção da pasta de migrations pode ser necessária
* Deleção de registro na tabela alembic_version pode ser necessária

```
ERROR: for db_gl  Cannot start service db_gl: invalid mount config for type "bind": bind source path does not exist: /opt/docker_volumes/mysql_data
```

## Criando o usuário administrador
Este comando também deve ser executado a partir do conteiner.

```
$ flask create-admin [nome] [email] [senha]
```

