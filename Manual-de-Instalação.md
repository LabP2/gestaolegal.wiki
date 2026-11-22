O Gestão Legal é composto por duas partes: uma **API** em [Python](https://www.python.org/) com [Flask](https://flask.palletsprojects.com/), e um **frontend** em [SvelteKit](https://kit.svelte.dev/). O banco de dados é o MySQL. Tudo roda em contêineres [Docker](https://www.docker.com/) orquestrados por [Docker Compose](https://docs.docker.com/compose/).

> Revisado em 07/09/2026, contra o commit `3b0fba74`. Esta página vale para a versão 3.0 em diante. Instalações da 2.0 (aplicação Flask única, com páginas em Jinja) seguiam outro procedimento, hoje aposentado.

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
- Para desenvolvimento, também: Python 3.11+ com [uv](https://docs.astral.sh/uv/) e Node.js 24, como nas imagens de desenvolvimento e build do frontend.

Nada mais precisa ser instalado no servidor: Python, Node e MySQL vêm dentro das imagens.

## 2. Instalação

**1. Clone o repositório**

```bash
git clone https://github.com/LabP2/gestaolegal.git
cd gestaolegal
```

**2. Crie o arquivo de configuração**

```bash
cp .env.example .env
```

Edite o `.env` e preencha, no mínimo, `JWT_SECRET_KEY`, `ADMIN_SETUP_TOKEN`, `DB_PASSWORD` e `MYSQL_ROOT_PASSWORD` com valores próprios. A seção 3 explica cada variável.

**3. Escolha o arquivo do Compose**

São dois arquivos independentes; não combine os dois e não use `docker-compose.override.yml`, que deixou de existir:

- **Produção e QA:** `docker-compose.yml`, com as imagens publicadas no GHCR. Defina no `.env` a versão (`IMAGE_TAG`), o nome do projeto e volumes externos próprios (`MYSQL_VOLUME_NAME`, `UPLOADS_VOLUME_NAME`). O passo a passo está em [`docs/implantacao.md`](https://github.com/LabP2/gestaolegal/blob/master/docs/implantacao.md) e na seção 6.3.
- **Desenvolvimento:** `docker-compose.dev.yml`, que constrói as imagens a partir do checkout, monta o código nos contêineres com recarregamento automático e sobe o [Mailpit](https://mailpit.axllent.org/), que captura os e-mails do sistema. As portas mudam pelas variáveis `WEB_PORT`, `APP_PORT`, `DB_PORT` e `MAILPIT_UI_PORT`.

**4. Suba os contêineres**

```bash
# Produção ou QA
docker compose -f docker-compose.yml pull
docker compose -f docker-compose.yml up -d

# Desenvolvimento
make up          # equivale a: docker compose -f docker-compose.dev.yml up -d --build
```

Os serviços principais:

| Serviço | Papel | Porta no host |
|---|---|---|
| `web` | Frontend SvelteKit (nginx na implantação; servidor do Vite no desenvolvimento) | 5001 |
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

**Arquivos privados**

`PRIVATE_FILES_ROOT` define a raiz dos anexos; o padrão é `/data/gestaolegal/uploads`. Deve ser um diretório gravável, fora de `gestaolegal/static`, e coincidir com o destino do volume da API. Substitui as configurações antigas `STATIC_ROOT_DIR`, `UPLOADS` e `ARQUIVOS_DIR`. O Compose principal monta `private_uploads` nesse caminho. Arquivos `.env` e uploads são excluídos do contexto de build; a configuração é fornecida em execução.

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

**Em desenvolvimento**, o Mailpit (subido pelo `docker-compose.dev.yml`) recebe tudo e não entrega a ninguém. As mensagens ficam em <http://localhost:8025>, ou na porta que `MAILPIT_UI_PORT` indicar.

**Em produção**, há duas opções:

- *Entrega direta*: o serviço `mail` desta stack (Postfix com OpenDKIM), ativado pelo profile `mail`:

  ```bash
  docker compose --profile mail up -d
  ```

  Exige `MAIL_HOSTNAME` e `MAIL_ALLOWED_SENDER_DOMAINS` preenchidos, mais registros de DNS (A, SPF, DKIM, DMARC e PTR reverso) e a porta 25 de saída liberada pelo provedor.

- *Relay autenticado*: preencha `MAIL_RELAYHOST`, `MAIL_RELAYHOST_USERNAME` e `MAIL_RELAYHOST_PASSWORD`, e o mesmo contêiner passa a repassar as mensagens ao provedor, sem mudança de código.

O passo a passo do DNS, as armadilhas conhecidas e o desenho completo estão em [`docs/email.md`](https://github.com/LabP2/gestaolegal/blob/master/docs/email.md), no repositório.

`FRONTEND_URL` precisa apontar para o endereço público do sistema: é ele que monta o link enviado no e-mail.

## 6. Operação do dia a dia

Os comandos abaixo valem para a implantação (produção e QA), na pasta da instalação, onde o arquivo se chama `docker-compose.yml`. No desenvolvimento, acrescente `-f docker-compose.dev.yml`.

**Ver o estado dos serviços**

```bash
docker compose ps
docker compose logs -f api
```

**Atualizar o sistema**

Faça backup do banco e dos anexos antes de atualizar. Nas instalações com arquivos antigos em diretórios estáticos, prepare também a migração de anexos descrita abaixo; Alembic não copia esses arquivos.

Troque `IMAGE_TAG` no `.env` por uma versão publicada nas duas imagens (API e frontend) e rode:

```bash
docker compose config --quiet
docker compose pull
docker compose up -d
```

No desenvolvimento, `git pull` seguido de `make up`, que reconstrói as imagens.

As migrações do banco rodam sozinhas na subida, pelo serviço `migrate`. Para rodá-las à mão:

```bash
docker compose run --rm migrate
```

**Backup do banco**

```bash
docker compose exec -T db sh -c 'MYSQL_PWD="$MYSQL_ROOT_PASSWORD" mysqldump --single-transaction --no-tablespaces -u root "$MYSQL_DATABASE"' > backup-$(date +%F).sql
```

Inclua também o volume dos anexos (o nome definido em `UPLOADS_VOLUME_NAME`) no backup: o dump SQL contém referências, mas não o conteúdo dos documentos. Pare temporariamente as escritas para obter uma cópia consistente de banco e arquivos, e confira a restauração. Na implantação, banco e anexos ficam em volumes externos, preservados até por `docker compose down -v`; nunca use `docker volume rm` neles.

Os dados do MySQL ficam no volume `mysql_data`; as chaves DKIM, quando a entrega direta está em uso, no volume `mail_dkim`. **Perder o volume `mail_dkim` obriga a republicar o registro DKIM no DNS.**

### 6.1 Migrar anexos de uma instalação antiga

O script [`scripts/migrar_arquivos_privados.py`](https://github.com/LabP2/gestaolegal/blob/master/scripts/migrar_arquivos_privados.py) lê o `.env` do diretório de execução. Prepare os mounts das origens antigas e execute, na ordem:

1. **`inventario`**: informe os mapas `--origem PREFIXO=MOUNT`, `--arquivos-legado` quando houver arquivos gerais da v2 e `--manifesto` fora do repositório. Apenas o manifesto é gravado; confira as referências ausentes ou externas;
2. **`aplicacao`**: com escritas da API suspensas e backup do banco e das origens conferido, informe o mesmo `--manifesto`, a `--raiz-privada` e `--backup-conferido`. O script copia os arquivos, verifica tamanho e SHA-256 e só então atualiza as referências no banco;
3. **`verificacao`**: informe o manifesto e a raiz privada para conferir as referências finais e os arquivos copiados.

Os exemplos completos de argumentos estão no início do script. Adapte os caminhos à instalação e confira os relatórios antes de liberar o uso. O bloqueio de `/static/casos`, `/static/eventos` e `/static/arquivos` é esperado: os downloads passam a ser feitos pela API autenticada.

### 6.2 Unidades e escalas após a atualização

Confira as unidades ativas e os vínculos dos usuários. A estrutura de unidades não importa automaticamente o banco de outra instalação; o procedimento específico está em [`docs/unidades.md`](https://github.com/LabP2/gestaolegal/blob/master/docs/unidades.md) e no script de importação ali indicado.

A migração de escalas preserva os registros antigos em agrupamentos de **legado**, por unidade, somente para consulta. Crie uma **Nova escala** na interface para abrir inscrições. O downgrade é bloqueado quando existem escalas novas; nesse caso, voltar ao modelo anterior exige restauração de backup. Veja [`docs/escalas-plantao.md`](https://github.com/LabP2/gestaolegal/blob/master/docs/escalas-plantao.md).

### 6.3 Servidor de QA

O QA usa o mesmo [`docker-compose.yml`](https://github.com/LabP2/gestaolegal/blob/master/docker-compose.yml) da produção, com imagens do GHCR. Não existe mais um Compose próprio de QA. O que diferencia o ambiente é o `.env`: um `COMPOSE_PROJECT_NAME` e volumes próprios (`MYSQL_VOLUME_NAME`, `UPLOADS_VOLUME_NAME`), e os serviços opcionais ligados por profile:

```dotenv
COMPOSE_PROFILES=mailpit,adminer
MAIL_SERVER=mailpit
MAIL_PORT=1025
MAIL_USE_SSL=false
MAIL_USE_TLS=false
```

Com isso, o Mailpit captura os e-mails sem entregá-los a ninguém, e o Adminer fica disponível. Os dois só são acessíveis pelo host ou por túnel SSH, nas portas 8025 e 8080.

Para atualizar, troque `IMAGE_TAG` no `.env` por uma versão publicada nas duas imagens e rode, na pasta da instalação:

```bash
docker compose -f docker-compose.yml config --quiet
docker compose -f docker-compose.yml pull
docker compose -f docker-compose.yml up -d
```

O serviço `migrate` aplica as migrações e termina com saída 0 antes de a API subir. O banco e os anexos ficam em volumes externos, preservados até por `down -v`; inclua os dois no backup. A transição de uma instalação antiga, com serviços `qa_*`, está descrita em [`docs/implantacao.md`](https://github.com/LabP2/gestaolegal/blob/master/docs/implantacao.md#transição-de-glteste).

## 7. Ambiente de desenvolvimento

O `docker-compose.dev.yml` (`make up`) monta o código do repositório dentro dos contêineres e liga o recarregamento automático, além de subir o Mailpit. Alterações nas dependências exigem rebuild (`make up` já usa `--build`).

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
docker compose -f docker-compose.dev.yml exec -e PYTHONPATH=/code api alembic -c migrations/alembic.ini revision -m "descrição"
docker compose -f docker-compose.dev.yml exec -e PYTHONPATH=/code api alembic -c migrations/alembic.ini upgrade head
```

## 8. Solução de problemas

**A API não sobe e o log mostra erro de migração.** O serviço `migrate` roda a imagem já construída; depois de trazer código novo, reconstrua antes de subir (`make up` no desenvolvimento; na implantação, `pull` da nova `IMAGE_TAG`), senão o Alembic tenta aplicar uma revisão que a imagem antiga não conhece.

**A API recusa `PRIVATE_FILES_ROOT`.** Confira se o diretório existe ou pode ser criado, é gravável e não se sobrepõe à pasta estática. O destino do volume deve coincidir com a configuração.

**Um anexo antigo não pode ser baixado.** Confira se a migração privada foi concluída e se o volume correto está montado; arquivos marcados como indisponíveis na origem precisam ser recuperados do acervo original, quando existir cópia.

**A API informa unidade ativa ausente ou sem acesso.** Confira o seletor e o vínculo do usuário. Integrações devem enviar `X-Unidade-Id` nas rotas que o exigem.

**O sistema abre mas nada carrega, com erro de CORS no console do navegador.** Falta o endereço de acesso em `CORS_ORIGINS`.

**"E-mail ou senha incorretos" logo após instalar.** Ainda não existe usuário: passe por `/setup-admin` (seção 4).

**O link de recuperação de senha aponta para o endereço errado.** Ajuste `FRONTEND_URL`.

**O e-mail não chega em produção.** Confira se o profile `mail` está ativo (`docker compose --profile mail ps`), se `MAIL_ALLOWED_SENDER_DOMAINS` inclui o domínio do remetente e o que diz `docs/email.md` sobre DNS.
