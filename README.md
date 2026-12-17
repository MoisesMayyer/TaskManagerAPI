# Gerenciador de Tarefas API

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.143-009688?logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.1-D71F00)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-2.14-E92063)
![Alembic](https://img.shields.io/badge/Alembic-1.20-6BA81E)
![JWT](https://img.shields.io/badge/JWT-HS256-000000?logo=jsonwebtokens&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![pytest](https://img.shields.io/badge/pytest-testado-0A9EDC?logo=pytest&logoColor=white)
![CI](https://github.com/MoisesMayyer/GerenciadorDeTarefas/actions/workflows/python-package.yml/badge.svg?branch=main)
![Render](https://img.shields.io/badge/Render-46E3B7?logo=render&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?logo=githubpages&logoColor=white)

API REST **multi-usuário** para tarefas pessoais. Tem login com JWT, cada conta acessa apenas as próprias tarefas e o frontend é feito em HTML, CSS e JavaScript puro.

[Demo](https://moisesmayyer.github.io/GerenciadorDeTarefas/) · [API](https://gerenciadordetarefas-eesn.onrender.com) · [Swagger](https://gerenciadordetarefas-eesn.onrender.com/docs)

> [!NOTE]
> Projeto de estudo e portfólio. Começou como um CRUD em FastAPI e cresceu para um sistema com contas, refresh token rotativo, migrações versionadas, testes de integração e deploy.

## Sumário

[Sobre](#sobre-o-projeto) · [Funcionalidades](#funcionalidades) · [Stack](#stack) · [Como rodar](#como-rodar) · [Deploy](#deploy) · [Como usar](#como-usar) · [Endpoints](#endpoints) · [Regras](#regras-de-negócio) · [Códigos](#códigos-de-status) · [Modelo de dados](#modelo-de-dados) · [Frontend](#frontend) · [Decisões](#decisões-técnicas) · [Qualidade](#qualidade) · [O que falta](#o-que-falta)

## Sobre o projeto

Com o sistema, você cria, conclui, cancela e exclui tarefas pessoais. Cada tarefa tem nome, descrição e um status: `pendente`, `concluido` ou `cancelado`.

O ponto central é o **multi-usuário**: cada conta vê apenas os próprios dados. Se tentar acessar algo de outra conta, a API responde **404**.

```mermaid
flowchart LR
    B["Navegador"] -->|"HTTPS"| F["Frontend<br/>GitHub Pages"]
    B -->|"HTTPS + Bearer JWT nas rotas protegidas"| A["API FastAPI<br/>Render"]
    A -->|"SQLAlchemy + psycopg"| P[("PostgreSQL")]
    M["Alembic"] -.->|"migrações no deploy"| P
```

**O que o projeto cobre hoje:** autenticação, gestão de conta e CRUD de tarefas. Ficam de fora recursos como prioridade, prazo, etiquetas, compartilhamento e painel de administração.

## Funcionalidades

- **Contas:** cadastro, login, perfil, troca de senha, desativação e exclusão (que também apaga as tarefas).
- **Login:** senha protegida com **Argon2**, access token JWT de 30 minutos e refresh token de 7 dias que muda a cada uso. O logout revoga a sessão.
- **Tarefas:** criar, listar, buscar, atualizar, cancelar e excluir, com status, busca por descrição e paginação no servidor.
- **Isolamento:** toda consulta usa o `usuario_id` que vem do token, nunca do corpo da requisição.
- **Frontend:** login, sessão salva no navegador, renovação automática quando o token expira, tema claro/escuro, filtros, contadores e perfil em modal.
- **Produção:** migrações com Alembic, CORS restrito, limite de requisições e CI no GitHub Actions.

## Stack

| Camada | Tecnologia |
|---|---|
| Linguagem | Python 3.11+ (CI em 3.14) |
| Framework | FastAPI 0.143 + Uvicorn |
| ORM / banco | SQLAlchemy 2.1 + PostgreSQL (psycopg 3) |
| Ambiente local | Docker Compose + PostgreSQL 17 |
| Validação | Pydantic 2.14 + pydantic-settings |
| Migrações | Alembic 1.20 |
| Autenticação | PyJWT (HS256), pwdlib (Argon2), slowapi |
| Frontend | HTML5, CSS3 e JavaScript (módulos ES) |
| Testes | pytest + TestClient sobre PostgreSQL real |
| Deploy | Render (API) + GitHub Pages (frontend) |

## Como rodar localmente

Para executar a API e o PostgreSQL localmente, você precisa de **Docker** com **Docker Compose** e Git. O Compose inicia o banco e a API; as migrações são aplicadas automaticamente na inicialização do container da API.

```bash
git clone https://github.com/MoisesMayyer/GerenciadorDeTarefas.git
cd GerenciadorDeTarefas
docker compose up --build
```

Após a inicialização, a API fica disponível em **http://localhost:8000** e a documentação em **http://localhost:8000/docs**. Para encerrar os containers:

```bash
docker compose down
```

Os dados do PostgreSQL ficam no volume `dados_postgres` e são preservados ao executar `docker compose down`. Para apagar também o banco local e seus dados, use `docker compose down -v`.

<details>
<summary>Variáveis de ambiente e comandos do Alembic</summary>

| Variável | Padrão | Uso |
|---|---|---|
| `SECRET_KEY` | — | Assinatura do JWT (obrigatória) |
| `ALGORITHM` | `HS256` | Algoritmo do token |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | Validade do access token |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `7` | Validade do refresh token |
| `DATABASE_URL` | — | Conexão PostgreSQL (obrigatória) |
| `TEST_DATABASE_URL` | — | Banco isolado para testes (opcional) |
| `CORS_ORIGINS` | `https://moisesmayyer.github.io` | Origens permitidas, separadas por vírgula |

```bash
PYTHONPATH=backend alembic upgrade head                              # aplica as migrações pendentes
PYTHONPATH=backend alembic current                                   # revisão aplicada
PYTHONPATH=backend alembic history                                   # histórico
PYTHONPATH=backend alembic revision --autogenerate -m "descricao"    # nova revisão a partir dos models
PYTHONPATH=backend alembic downgrade -1                              # desfaz a última
```

Para zerar o banco local: `DROP SCHEMA public CASCADE; CREATE SCHEMA public;` e rode `PYTHONPATH=backend alembic upgrade head` de novo.

</details>

> [!WARNING]
> `backend/.env` contém segredos e é ignorado pelo Git. Nunca faça commit da `SECRET_KEY`, da senha do banco ou de um `.env` real.

### Testes

A suíte usa **PostgreSQL real** e recria o schema a cada teste. Crie o banco uma vez:

```bash
psql -U postgres -c "CREATE DATABASE test_gerenciador_tarefas;"
pip install -r requirements-dev.txt
cd backend && pytest
```

O `conftest.py` monta `test_gerenciador_tarefas` a partir de `DATABASE_URL`, aceita `TEST_DATABASE_URL` e só roda se o nome do banco começar com `test_`.

## Deploy

**API — Render**

- **Root directory:** raiz do repositório.
- **Build:** `pip install -r requirements.txt`
- **Start:** `PYTHONPATH=backend alembic upgrade head && PYTHONPATH=backend uvicorn app.main:app --host 0.0.0.0 --port $PORT`
- **Variáveis:** as mesmas do `backend/.env`.

Ao iniciar, o comando aplica as migrações antes de subir a API. O `PYTHONPATH=backend` precisa aparecer nos dois comandos: o `env.py` importa `app.config` e o Uvicorn importa `app.main`.

**Frontend — GitHub Pages**

- Publicado a partir de `frontend/` na branch `main`.
- `frontend/js/api.js` aponta por padrão para a API no Render.
- Para outra API, defina `window.TASK_API_URL` antes do `main.js` ou grave `gerenciador.apiUrl` no `localStorage`.

**Banco e CORS**

- Use um PostgreSQL gerenciado (Render, Neon ou Supabase) para os dados continuarem lá entre deploys.
- Em produção, mantenha apenas a origem publicada:

```env
CORS_ORIGINS=https://moisesmayyer.github.io
```

O `docker-compose.yml` configura CORS para `http://localhost:5500`, endereço usado pelo frontend local.

> [!IMPORTANT]
> O plano gratuito do Render coloca a API para dormir. A primeira requisição depois de um tempo parada pode levar alguns segundos (**cold start**).

## Como usar

Se o frontend estiver aberto, crie uma conta pela tela de cadastro — ele já entra em seguida. Para testar a API direto:

```bash
# 1. Criar conta
curl -X POST http://localhost:8000/usuarios/ \
  -H "Content-Type: application/json" \
  -d '{"nome": "Ana", "email": "ana@email.com", "senha": "senha123"}'

# 2. Login (form-urlencoded, padrão OAuth2)
curl -X POST http://localhost:8000/auth/login \
  -d "username=ana@email.com&password=senha123"

# 3. Guardar o access token e criar uma tarefa
TOKEN="cole-o-access-token-aqui"
curl -X POST http://localhost:8000/tarefas/nova_tarefa \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"nome": "Estudar FastAPI", "descricao": "rotas, schemas e testes"}'
```

<details>
<summary>Exemplos de refresh, logout, atualização, cancelamento e exclusão</summary>

```bash
# Renova o par; o refresh usado é revogado (rotação)
curl -X POST http://localhost:8000/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "cole-o-refresh-token"}'

# Logout: revoga o refresh token (204, idempotente)
curl -i -X POST http://localhost:8000/auth/logout \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "cole-o-refresh-token"}'

# Atualização parcial: envie só o que deseja mudar
curl -X PUT http://localhost:8000/tarefas/atualizar_tarefa/1 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"status": "concluido"}'

# Cancelamento e exclusão
curl -X PATCH http://localhost:8000/tarefas/cancelar_tarefa/1 \
  -H "Authorization: Bearer $TOKEN"

curl -i -X DELETE http://localhost:8000/tarefas/deletar_tarefa/1 \
  -H "Authorization: Bearer $TOKEN"
```

</details>

Para usar o frontend localmente, mantenha os containers em execução e, em outro terminal, abra os arquivos:

```bash
python -m http.server 5500 --directory frontend
```

Abra **http://localhost:5500**. Módulos ES precisam de HTTP; abrir com `file://` não funciona. A API local fica em `http://localhost:8000`.

## Regras de negócio

| Recurso | Regra |
|---|---|
| Usuário | Nome de 1 a 50 caracteres; e-mail válido, único e em minúsculas; senha de 6 a 128 caracteres, não só espaços |
| Usuário | Conta inativa não autentica nem usa tokens existentes |
| Usuário | Cada conta só pode ler, editar, desativar ou excluir a própria conta; outro `id` responde `404` |
| Usuário | Excluir a conta remove tarefas e refresh tokens em cascade |
| Tarefa | `nome` e `descricao` são obrigatórios; a descrição pode ser vazia; status padrão `pendente` |
| Tarefa | O `usuario_id` vem sempre do token, nunca do corpo |
| Tarefa | Listagens e operações por ID são filtradas pelo dono; tarefa alheia responde `404` |
| Tarefa | `PUT` é parcial: campos omitidos ou `null` são ignorados; para limpar a descrição, envie `""` |
| Tarefa | `DELETE` é lógico (`deletado = true`); a linha permanece no banco e some de todas as consultas |
| Sessão | Access token expira em 30 min; refresh em 7 dias e é rotacionado a cada uso |

> [!CAUTION]
> A exclusão da conta é definitiva e remove todas as tarefas e sessões. A API não oferece recuperação nem lixeira.

## Códigos de status

| Código | Quando acontece |
|---|---|
| `200` | Operações concluídas em usuários e tarefas |
| `201` | Criação de usuário ou tarefa |
| `204` | Exclusão ou logout, sem corpo |
| `401` | Token ausente, inválido ou expirado; usuário inativo; credenciais incorretas |
| `404` | Registro inexistente ou pertencente a outra conta |
| `409` | E-mail já cadastrado |
| `422` | Corpo inválido (validação do Pydantic) |
| `429` | Rate limit excedido |

> [!WARNING]
> O limite padrão do projeto é **5 requisições por minuto por IP**, configurado em `backend/app/limiter.py`.

## Modelo de dados

```text
usuarios (1) ──< tarefas
usuarios (1) ──< refresh_tokens
```

| Tabela | Campos principais |
|---|---|
| `usuarios` | `id`, `nome`, `email` (único e indexado), `senha` (hash Argon2), `ativo` |
| `tarefas` | `id`, `nome`, `descricao`, `status`, `usuario_id`, `deletado` |
| `refresh_tokens` | `id`, `token_hash` (único), `usuario_id`, `expira_em`, `revogado` |

- O relacionamento é **1:N**; o `status` usa `CHECK` com os três valores (`native_enum=False`).
- `usuario_id` é `NOT NULL`, indexado e usa `ON DELETE CASCADE`.
- `criado_em` e `atualizado_em` existem em todas as tabelas via `TimestampMixin`, mas ainda não aparecem nas respostas da API.
- A migração inicial cria as tabelas, o índice único de e-mail, o índice de `usuario_id` e as FKs com cascade.

## Estrutura do projeto

```text
GerenciadorDeTarefas/
├── alembic/versions/          # revisões de schema
├── backend/
│   ├── app/
│   │   ├── database/          # engine, sessão, Base, models e TimestampMixin
│   │   ├── routers/           # auth.py, tarefas.py e usuarios.py
│   │   ├── schemas/           # schemas Pydantic
│   │   ├── config.py          # settings do .env
│   │   ├── depends.py         # get_db e verificação do JWT
│   │   ├── limiter.py         # rate limiting (slowapi)
│   │   ├── security.py        # Argon2, JWT e refresh token
│   │   └── main.py            # app, CORS, limiter e routers
│   ├── .env.example           # modelo das variáveis de ambiente
│   └── tests/routes/          # auth, sistema, tarefas e usuários
├── frontend/                  # frontend publicado no GitHub Pages
│   ├── css/style.css
│   ├── js/                    # api, auth, main, perfil, task-model, tasks, theme, ui
│   └── index.html
├── .github/workflows/python-package.yml
├── alembic.ini
├── requirements.txt
└── requirements-dev.txt
```

## Frontend

> [!NOTE]
> O frontend foi feito com ajuda de inteligência artificial. Como o foco do projeto é o backend, a interface serve apenas como demonstração.

## Decisões técnicas

**Argon2 via `pwdlib`.** O `passlib` depende do módulo `crypt`, que saiu do Python 3.13; o `pwdlib` mantém o Argon2 sem esse problema.

**PyJWT, não o pacote `jwt`.** O pacote `jwt` do PyPI é outro projeto. O correto aqui é o `PyJWT`, importado como `jwt`.

**`response_model` nas rotas.** Sem ele, o FastAPI serializa o objeto SQLAlchemy inteiro e pode vazar o hash da senha.

**Filtro por dono na query, com `404`.** O filtro fica na consulta. Responder `404` em vez de `403` não entrega se existe registro em outra conta.

**Atualização parcial com `exclude_unset` e `exclude_none`.** A atualização aplica só os campos enviados e diferentes de `null`, sem sobrescrever dados.

**Exclusão lógica de tarefas.** O `DELETE` só marca `deletado = true`. A linha continua no banco e some de todas as consultas.

**Cascade no ORM e no banco.** O ORM apaga as tarefas junto com o usuário; a FK com `ON DELETE CASCADE` cobre exclusões feitas fora do ORM.

**Alembic para versionar o schema.** O schema nasce das migrações e é atualizado com `PYTHONPATH=backend alembic upgrade head`, inclusive no start do deploy. Nos testes, o `conftest.py` recria as tabelas a cada caso para manter o isolamento.

**CORS restrito e `allow_credentials=False`.** O login usa Bearer token, não cookie, por isso `allow_credentials=False`. Por padrão, só a origem publicada é aceita.

## Qualidade

- **Backend:** `pytest` + `TestClient` em PostgreSQL real, cobrindo auth, usuários, tarefas, isolamento por dono, cascade, exclusão lógica e códigos de erro.
- **CI:** o workflow roda a suíte em PostgreSQL 16 e Python 3.14 a cada push ou pull request na `main`.
- **Frontend:** testado manualmente em navegador headless (20 cenários) e em telas de 1440×900 a 360×1600.
- **Sintaxe dos módulos JS** (verificação local):

```bash
node --experimental-default-type=module --check frontend/js/*.js
```

## Status do projeto

O projeto está no ar: API no Render, frontend no GitHub Pages e CRUD com JWT sobre PostgreSQL. Auth, usuários e tarefas têm testes automatizados, o schema é versionado com Alembic e o CI está configurado. Por enquanto, não há novas mudanças planejadas.
