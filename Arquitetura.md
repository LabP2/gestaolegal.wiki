Visão técnica do Gestão Legal 3.0, para quem vai mexer no código. Atualizada em 03/09/2026. Para instalar e operar, veja o [Manual de Instalação](https://github.com/gestaolegalufmg/gestaolegal/wiki/Manual-de-Instalação).

## Panorama

A versão 3.0 separou em dois o que na 2.0 era uma aplicação Flask única com páginas em Jinja:

- uma **API HTTP** em Flask, que fala JSON e não renderiza tela nenhuma;
- um **frontend** em SvelteKit, servido por nginx, que consome essa API.

O navegador conversa com o frontend; o frontend chama a API em `/api`. Os dois vivem em contêineres separados, com MySQL 8 no terceiro.

## API

Python 3.11, Flask 3.1, SQLAlchemy 2 (Core, não o ORM), Pydantic para validar entrada, PyMySQL, Alembic para migrações, gunicorn em produção.

O código está em `gestaolegal/`, em camadas:

| Diretório | Responsabilidade |
|---|---|
| `controllers/` | Blueprints e rotas. Leem a requisição, chamam o service e devolvem a resposta. Sem regra de negócio. |
| `services/` | Regra de negócio, transações e orquestração entre repositórios. |
| `repositories/` | Acesso ao banco, com SQLAlchemy Core. Sem regra de negócio. |
| `models/` | Dataclasses de domínio e modelos Pydantic de entrada. |
| `database/` | Definição das tabelas (`tables.py`, um `MetaData` único) e a conexão. |
| `utils/` | Autenticação JWT, envio de e-mail, tradução de erros HTTP. |
| `common/` | Peças compartilhadas, como o contexto da requisição. |

Convenções que o código segue de ponta a ponta:

- **Autorização** por decorators: `@authenticated` exige sessão; `@authorized("admin", ...)` restringe por papel.
- **Erros** por exceções (`ValidationException`, `NotFoundException`, `ForbiddenException`, …), traduzidas para JSON por um handler central; nada de montar resposta de erro na rota.
- **Respostas** pelo helper `success_response`, com formato uniforme.
- **Transações** com o gerenciador de contexto `transaction()`; o que não é banco — enviar e-mail, por exemplo — fica de fora dela.

Autenticação é por **JWT** (HS256, 12 horas), guardado num cookie pelo cliente. A senha é gravada com bcrypt.

## Frontend

SvelteKit 2 com Svelte 5 (runes), TypeScript, Tailwind, componentes shadcn-svelte sobre bits-ui, formulários com superForms e validação por Zod. O build é estático (`adapter-static`), servido por nginx.

Em `web/src/`:

| Diretório | Responsabilidade |
|---|---|
| `routes/` | Páginas. O grupo `(dashboard)` exige sessão; `login`, `setup-admin`, `esqueci-a-senha` e `redefinir-senha` são públicas. |
| `lib/components/` | Componentes de interface, inclusive os de `ui/` (shadcn). |
| `lib/forms/` | Formulários e seus schemas Zod. |
| `lib/types/` | Tipos do domínio, espelhando o que a API devolve. |
| `lib/constants/` | Listas fixas: papéis, áreas do direito, tipos de evento, situações. |
| `lib/utils/` | Helpers — cliente da API, formatação, permissões de menu, rotas públicas. |

Duas armadilhas que já custaram defeitos e vale conhecer:

- **`+page.ts` só aceita os exports que o SvelteKit conhece** (`load`, `ssr`, `csr`, `prerender`). Um export extra derruba a rota em tempo de execução, e o `svelte-check` não acusa. Helpers vão para `$lib`.
- **No superForms, `onSubmit` roda antes da validação.** Para agir só com o formulário válido, use `onUpdate`.

## Banco de dados

MySQL 8. O esquema é definido em `gestaolegal/database/tables.py` e versionado por **Alembic** (`migrations/versions/`). Toda mudança de esquema é uma revisão nova; o contêiner `migrate` aplica `alembic upgrade head` na subida, antes de a API iniciar.

O esquema é herdado da 2.0, com acréscimos da 3.0. Resquícios sem uso estão registrados em [`docs/known_issues.md`](https://github.com/gestaolegalufmg/gestaolegal/blob/master/docs/known_issues.md).

## Testes

`pytest`, em `tests/api/`, contra a API real com banco de teste. As fixtures de `tests/api/conftest.py` criam usuários de cada papel e cabeçalhos de autenticação prontos, e limpam as tabelas entre os testes.

```bash
uv run pytest tests/api -q     # ou: make test
```

No frontend, `npx svelte-check` (tipos) e `npx prettier --check .` (formatação), dentro de `web/`.

## Documentação técnica no repositório

- [`docs/paridade-v2-v3.md`](https://github.com/gestaolegalufmg/gestaolegal/blob/master/docs/paridade-v2-v3.md) — o que a 2.0 tinha, o que foi remigrado e em que fase.
- [`docs/known_issues.md`](https://github.com/gestaolegalufmg/gestaolegal/blob/master/docs/known_issues.md) — limitações conhecidas, com o caminho de solução de cada uma.
- [`docs/email.md`](https://github.com/gestaolegalufmg/gestaolegal/blob/master/docs/email.md) — desenho do envio de e-mail, DNS e armadilhas.
- [`CONTRIBUTING.md`](https://github.com/gestaolegalufmg/gestaolegal/blob/master/CONTRIBUTING.md) — como contribuir.
