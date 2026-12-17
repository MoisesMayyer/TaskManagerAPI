<h1 align="center">TaskManagerAPI</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-0.143-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/SQLAlchemy-2.1-D71F00" alt="SQLAlchemy">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Pydantic-2.14-E92063" alt="Pydantic">
  <img src="https://img.shields.io/badge/Alembic-1.20-6BA81E" alt="Alembic">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/pytest-testado-0A9EDC?logo=pytest&logoColor=white" alt="pytest">
  <img src="https://img.shields.io/badge/Render-46E3B7?logo=render&logoColor=white" alt="Render">
</p>

<p align="center">Language: <strong>English</strong> · <a href="docs/README.pt-BR.md">Português (BR)</a></p>

---

REST **multi-user** API for personal tasks. JWT login (30-min access token, 7-day rotating refresh), per-account isolation (404 on foreign data), vanilla HTML/CSS/JS frontend.

[Demo](https://moisesmayyer.github.io/GerenciadorDeTarefas/) · [API](https://gerenciadordetarefas-eesn.onrender.com) · [Swagger](https://gerenciadordetarefas-eesn.onrender.com/docs)

## Table of Contents

[Overview](#overview) · [Features](#features) · [Stack](#stack) · [Running locally](#running-locally) · [Deploy](#deploy) · [Usage](#usage) · [Endpoints](#endpoints) · [Business rules](#business-rules) · [Status codes](#status-codes) · [Data model](#data-model) · [Technical details](#technical-details)

## Overview

Create, complete, cancel, and delete personal tasks. Each task has a name, description, and status: `pendente`, `concluido`, or `cancelado`.

**Core focus: multi-user.** Each account only sees its own data. Attempting to access another account's data → **404**.

## Features

- **Accounts:** sign-up, login, profile, password change, deactivation, deletion (removes tasks in cascade).
- **Login:** password hashed with **Argon2**, 30-min JWT access token, 7-day **rotating** refresh token (changes on every use). Logout revokes the session.
- **Tasks:** create, list, search, update (partial), cancel, delete (soft), with pagination and description search.
- **Isolation:** every access uses `usuario_id` from the token, never from the request body.
- **Frontend:** login, browser session, automatic token refresh, light/dark theme, filters, counters, profile modal.
- **Production:** Alembic migrations, restricted CORS, rate limiting, CI on GitHub Actions.

## Stack

| Layer | Technology |
|---|---|
| Language | Python 3.11+ (CI on 3.14) |
| Framework | FastAPI 0.143 + Uvicorn |
| ORM / database | SQLAlchemy 2.1 + PostgreSQL (psycopg 3) |
| Local environment | Docker Compose + PostgreSQL 17 |
| Validation | Pydantic 2.14 + pydantic-settings |
| Migrations | Alembic 1.20 |
| Authentication | PyJWT (HS256), pwdlib (Argon2), slowapi |
| Frontend | HTML5, CSS3, JavaScript (ES modules) |
| Tests | pytest + TestClient on a real PostgreSQL |
| Deploy | Render (API) + GitHub Pages (frontend) |

## Running locally

Prerequisites: **Docker** with **Docker Compose** and Git.

```bash
git clone https://github.com/MoisesMayyer/GerenciadorDeTarefas.git
cd GerenciadorDeTarefas
docker compose up --build
```

API at **http://localhost:8000** · Swagger at **http://localhost:8000/docs**

Stop: `docker compose down` (data preserved in the `dados_postgres` volume).  
Clean everything: `docker compose down -v`.

**Local frontend** (containers running):
```bash
python -m http.server 5500 --directory frontend
```
Open **http://localhost:5500**. ES modules require HTTP; `file://` does not work.

### Environment variables (summary)

| Variable | Default | Usage |
|---|---|---|
| `SECRET_KEY` | — | JWT signing (required) |
| `ALGORITHM` | `HS256` | Token algorithm |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | Access token lifetime |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `7` | Refresh token lifetime |
| `DATABASE_URL` | — | PostgreSQL connection (required) |
| `TEST_DATABASE_URL` | — | Isolated database for tests |
| `CORS_ORIGINS` | `https://moisesmayyer.github.io` | Allowed origins (comma-separated) |

> `backend/.env` holds secrets and is ignored by Git. **Never commit** the `SECRET_KEY`, the database password, or a real `.env`.

[Details: Alembic commands, tests, full variable list → `docs/details.md`](docs/details.md#alembic-commands-migrations)

## Deploy

**API — Render**
- Root dir: repo root
- Build: `pip install -r requirements.txt`
- Start: `PYTHONPATH=backend alembic upgrade head && PYTHONPATH=backend uvicorn app.main:app --host 0.0.0.0 --port $PORT`
- Variables: same as `backend/.env`

**Frontend — GitHub Pages**
- Publishes `frontend/` on the `main` branch
- `frontend/js/api.js` points to the Render API by default
- Override: `window.TASK_API_URL` before `main.js` or `localStorage.gerenciador.apiUrl`

**Database and CORS**
- Managed PostgreSQL (Render, Neon, Supabase) for persistence across deploys
- Production: `CORS_ORIGINS=https://moisesmayyer.github.io`
- Local: `docker-compose.yml` allows `http://localhost:5500`

> [!IMPORTANT]
> Render's free tier sleeps the API (**cold start**). The first request after inactivity may take a few seconds.

## Usage

Through the frontend: open the demo or the local instance and create an account on the sign-up screen.

Via API (curl):

```bash
# 1. Create account
curl -X POST http://localhost:8000/usuarios/ \
  -H "Content-Type: application/json" \
  -d '{"nome": "Ana", "email": "ana@email.com", "senha": "senha123"}'

# 2. Login (form-urlencoded, OAuth2)
curl -X POST http://localhost:8000/auth/login \
  -d "username=ana@email.com&password=senha123"

# 3. Create task
TOKEN="paste-the-access-token-here"
curl -X POST http://localhost:8000/tarefas/nova_tarefa \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"nome": "Estudar FastAPI", "descricao": "rotas, schemas e testes"}'
```

[Full examples: refresh, logout, partial update, cancel, delete → `docs/details.md`](docs/details.md#full-api-examples-curl)

## Endpoints

| Method | Route | Description |
|---|---|---|
| `POST` | `/usuarios/` | Create account |
| `POST` | `/auth/login` | Login (returns access + refresh) |
| `POST` | `/auth/refresh` | Rotate refresh token |
| `POST` | `/auth/logout` | Revoke refresh token |
| `GET` | `/usuarios/me` | Logged-in user profile |
| `PUT` | `/usuarios/me` | Update name/password |
| `DELETE` | `/usuarios/me` | Delete account (cascade tasks) |
| `POST` | `/tarefas/nova_tarefa` | Create task |
| `GET` | `/tarefas/` | List (paginated, description filter) |
| `GET` | `/tarefas/{id}` | Get by ID |
| `PUT` | `/tarefas/atualizar_tarefa/{id}` | Partial update |
| `PATCH` | `/tarefas/cancelar_tarefa/{id}` | Mark as cancelled |
| `DELETE` | `/tarefas/deletar_tarefa/{id}` | Soft delete (`deletado=true`) |

## Business rules

| Resource | Rule |
|---|---|
| User | Name 1–50 chars; valid, unique, lowercase email; password 6–128 chars, not only spaces |
| User | Inactive account cannot authenticate or use existing tokens |
| User | Can only access its own account; another `id` → `404` |
| User | Deleting the account removes tasks and refresh tokens (cascade) |
| Task | `nome` and `descricao` required; description may be empty; default status `pendente` |
| Task | `usuario_id` comes from the token, never from the body |
| Task | Listings and per-ID operations filtered by owner; foreign task → `404` |
| Task | `PUT` is partial: omitted/`null` fields are ignored; clear description → `""` |
| Task | `DELETE` is soft: `deletado=true`, row remains, disappears from queries |
| Session | Access 30 min; refresh 7 days **rotated** on every use |

> [!CAUTION]
> Account deletion is permanent: it removes all tasks and sessions. No recovery or trash bin.

## Status codes

| Code | When it happens |
|---|---|
| `200` | Completed operations on users and tasks |
| `201` | User or task created |
| `204` | Deletion or logout (no body) |
| `401` | Missing/invalid/expired token; inactive user; incorrect credentials |
| `404` | Record does not exist or belongs to another account |
| `409` | Email already registered |
| `422` | Invalid body (Pydantic validation) |
| `429` | Rate limit exceeded (default: 5 req/min/IP) |

> [!WARNING]
> Limit configured in `backend/app/limiter.py`.

## Data model

```text
usuarios (1) ──< tarefas
usuarios (1) ──< refresh_tokens
```

| Table | Main fields |
|---|---|
| `usuarios` | `id`, `nome`, `email` (unique, indexed), `senha` (Argon2 hash), `ativo` |
| `tarefas` | `id`, `nome`, `descricao`, `status`, `usuario_id`, `deletado` |
| `refresh_tokens` | `id`, `token_hash` (unique), `usuario_id`, `expira_em`, `revogado` |

- Relationship is **1:N**; `status` uses `CHECK` with the three values (`native_enum=False`)
- `usuario_id` is `NOT NULL`, indexed, `ON DELETE CASCADE`
- `criado_em` and `atualizado_em` exist in all tables via `TimestampMixin` (not yet exposed in the API)
- Initial migration creates the tables, the unique email index, the `usuario_id` index, and FKs with cascade

## Technical details

Alembic commands, full variable list, tests, extensive curl examples, folder structure, architectural decisions (ADR), quality, frontend notes, and detailed deploy:

→ **[`docs/details.md`](docs/details.md)**
