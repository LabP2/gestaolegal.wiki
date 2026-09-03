O Gestão Legal é composto por duas partes: uma **API** em [Python](https://www.python.org/) com [Flask](https://flask.palletsprojects.com/), e um **frontend** em [SvelteKit](https://kit.svelte.dev/). O banco de dados é o MySQL. Tudo roda em contêineres [Docker](https://www.docker.com/) orquestrados por [Docker Compose](https://docs.docker.com/compose/).

> Esta página vale para a versão 3.0 em diante. Instalações da 2.0 (aplicação Flask única, com páginas em Jinja) seguiam outro procedimento, hoje aposentado.

## Sumário

1. [Requisitos](#user-content-1-requisitos)
2. [Instalação](#user-content-2-instalação)
3. [Variáveis de ambiente](#user-content-3-variáveis-de-ambiente)
4. [Primeiro acesso](#user-content-4-primeiro-acesso)
5. [Envio de e-mail](#user-content-5-envio-de-e-mail)
6. [Operação do dia a dia](#user-content-6-operação-do-dia-a-dia)
7. [Ambiente de desenvolvimento](#user-content-7-ambiente-de-desenvolvimento)
8. [Solução de problemas](#user-content-8-solução-de-problemas)

## 1. Requisitos

- Docker Engine 24 ou superior e o plugin Docker Compose (`docker compose`, com espaço — a versão antiga `docker-compose` não é usada).
- Um servidor Linux. O sistema é testado em Ubuntu Server; outras distribuições funcionam sem adaptação, já que tudo roda em contêiner.
- Para desenvolvimento, também: Python 3.11+ com [uv](https://docs.astral.sh/uv/) e Node.js 18+.

Nada mais precisa ser instalado no servidor: Python, Node e MySQL vêm dentro das imagens.

## 2. Instalação

**1. Clone o repositório**

```bash
git clone https://github.com/gestaolegalufmg/gestaolegal.git
cd gestaolegal
```

**2. Crie o arquivo de configuração**

```bash
cp .env.example .env
```

Edite o `.env` e preencha, no mínimo, `JWT_SECRET_KEY`, `ADMIN_SETUP_TOKEN`, `DB_PASSWORD` e `MYSQL_ROOT_PASSWORD` com valores próprios. A seção 3 explica cada variável.

**3. (Opcional) Ajustes locais**

```bash
cp docker-compose.override.example.yml docker-compose.override.yml
```

O arquivo de override serve para mudar portas, montar volumes de código e ligar serviços auxiliares sem tocar no `docker-compose.yml`. Em desenvolvimento é ele que sobe o [Mailpit](https://mailpit.axllent.org/), que captura os e-mails do sistema.

**4. Suba os contêineres**

```bash
make up          # equivale a: docker compose up -d
```

Sobem quatro serviços:

| Serviço | Papel | Porta no host |
|---|---|---|
| `web` | Frontend SvelteKit servido por nginx | 5001 |
| `api` | API Flask | 5000 |
| `db` | MySQL 8.0 | 3306 |
| `migrate` | Roda as migrações e encerra | — |

O `migrate` executa `alembic upgrade head` assim que o banco fica saudável, e a API só inicia depois que ele termina com sucesso. **Não é preciso rodar migração à mão numa instalação nova.**

**5. Acesse**

- Sistema: <http://localhost:5001>
- API: <http://localhost:5000/api>

Em produção, ponha um proxy reverso (nginx, Caddy, Traefik) à frente, com HTTPS, publicando o `web` e encaminhando `/api` para a API.

## 3. Variáveis de ambiente

Todas ficam no `.env`, na raiz do repositório. O `.env.example` traz o modelo comentado.

**Aplicação**

| Variável | Para que serve |
|---|---|
| `FLASK_ENV` | `production` no servidor, `development` na máquina de quem desenvolve. |
| `COMPANY_NAME` | Nome exibido no cabeçalho do sistema. |
| `CORS_ORIGINS` | Endereços autorizados a chamar a API, separados por vírgula. |
| `PUBLIC_API_URL` | Caminho da API visto pelo navegador (normalmente `/api`). |

**Segurança**

| Variável | Para que serve |
|---|---|
| `JWT_SECRET_KEY` | Assina os tokens de sessão. Trocar invalida todas as sessões abertas. Use um valor longo e aleatório. |
| `ADMIN_SETUP_TOKEN` | Senha de uso único da tela de criação do primeiro administrador. Ver seção 4. |

**Banco de dados**

`DB_USER`, `DB_PASSWORD`, `DB_HOST` (`db` dentro do compose), `DB_NAME` e `MYSQL_ROOT_PASSWORD`.

**E-mail e recuperação de senha**

`MAIL_SERVER`, `MAIL_DEFAULT_SENDER`, `MAILPIT_UI_PORT`, `MAIL_HOSTNAME`, `MAIL_ALLOWED_SENDER_DOMAINS`, `MAIL_RELAYHOST*`, `FRONTEND_URL` e `PASSWORD_RESET_TOKEN_TTL_MINUTES`. Ver seção 5.

## 4. Primeiro acesso

O sistema começa sem nenhum usuário. Para criar o primeiro administrador:

1. Abra <http://localhost:5001/setup-admin>.
2. Informe o token que está em `ADMIN_SETUP_TOKEN` e os dados do administrador.
3. Entre com o e-mail e a senha que acabou de cadastrar.

A tela deixa de funcionar assim que existe um administrador — não dá para criar um segundo por ela. Se a conta de administrador for perdida, o caminho é a recuperação de senha por e-mail (seção 5).

Os demais usuários são cadastrados de dentro do sistema, em **Gestão de Usuários**.

## 5. Envio de e-mail

O sistema envia e-mail em um caso: o link de **recuperação de senha**.

**Em desenvolvimento**, o Mailpit (subido pelo override) recebe tudo e não entrega a ninguém. As mensagens ficam em <http://localhost:8025>, ou na porta que `MAILPIT_UI_PORT` indicar.

**Em produção**, há duas opções:

- *Entrega direta*: o serviço `mail` desta stack (Postfix com OpenDKIM), ativado pelo profile `mail`:

  ```bash
  docker compose --profile mail up -d
  ```

  Exige `MAIL_HOSTNAME` e `MAIL_ALLOWED_SENDER_DOMAINS` preenchidos, mais registros de DNS (A, SPF, DKIM, DMARC e PTR reverso) e a porta 25 de saída liberada pelo provedor.

- *Relay autenticado*: preencha `MAIL_RELAYHOST`, `MAIL_RELAYHOST_USERNAME` e `MAIL_RELAYHOST_PASSWORD`, e o mesmo contêiner passa a repassar as mensagens ao provedor, sem mudança de código.

O passo a passo do DNS, as armadilhas conhecidas e o desenho completo estão em [`docs/email.md`](https://github.com/gestaolegalufmg/gestaolegal/blob/master/docs/email.md), no repositório.

`FRONTEND_URL` precisa apontar para o endereço público do sistema: é ele que monta o link enviado no e-mail.

## 6. Operação do dia a dia

**Ver o estado dos serviços**

```bash
docker compose ps
docker compose logs -f api
```

**Atualizar o sistema**

```bash
git pull
docker compose build
docker compose up -d
```

As migrações do banco rodam sozinhas na subida, pelo serviço `migrate`. Para rodá-las à mão:

```bash
docker compose run --rm migrate
```

**Backup do banco**

```bash
docker compose exec db mysqldump -u root -p"$MYSQL_ROOT_PASSWORD" gestaolegal > backup-$(date +%F).sql
```

Os dados do MySQL ficam no volume `mysql_data`; as chaves DKIM, quando a entrega direta está em uso, no volume `mail_dkim`. **Perder o volume `mail_dkim` obriga a republicar o registro DKIM no DNS.**

## 7. Ambiente de desenvolvimento

O `docker-compose.override.yml` monta o código do repositório dentro dos contêineres e liga o recarregamento automático, além de subir o Mailpit.

Testes da API, na máquina (fora do contêiner):

```bash
uv run pytest tests/api -q      # ou: make test
make test-cov                   # com relatório de cobertura
```

Verificações do frontend, dentro de `web/`:

```bash
npm install
npx svelte-check
npx prettier --check .
```

Migrações novas:

```bash
docker compose exec -e PYTHONPATH=/code api alembic -c migrations/alembic.ini revision -m "descrição"
docker compose exec -e PYTHONPATH=/code api alembic -c migrations/alembic.ini upgrade head
```

## 8. Solução de problemas

**A API não sobe e o log mostra erro de migração.** O serviço `migrate` roda a imagem já construída; depois de trazer código novo, reconstrua (`docker compose build`) antes de subir, senão o Alembic tenta aplicar uma revisão que a imagem antiga não conhece.

**O sistema abre mas nada carrega, com erro de CORS no console do navegador.** Falta o endereço de acesso em `CORS_ORIGINS`.

**"E-mail ou senha incorretos" logo após instalar.** Ainda não existe usuário: passe por `/setup-admin` (seção 4).

**O link de recuperação de senha aponta para o endereço errado.** Ajuste `FRONTEND_URL`.

**O e-mail não chega em produção.** Confira se o profile `mail` está ativo (`docker compose --profile mail ps`), se `MAIL_ALLOWED_SENDER_DOMAINS` inclui o domínio do remetente e o que diz `docs/email.md` sobre DNS.
