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

A primeira coisa a se fazer é instalar o Docker em si.

