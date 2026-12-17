<h1 align="center">Technical Details — Gerenciador de Tarefas</h1>

<p align="center">Language: <strong>English</strong> · <a href="detalhes.md">Português (BR)</a></p>

---

## Table of Contents

[Alembic commands](#alembic-commands-migrations) · [Full environment variables](#full-environment-variables) · [Tests](#tests) · [Full API examples](#full-api-examples-curl) · [Project structure](#project-structure) · [Technical decisions](#technical-decisions-lightweight-adr) · [Quality](#quality) · [Frontend note](#frontend-note) · [Deploy details](#deploy--details)

---

## Alembic commands (migrations)

| Command | Description |
|---------|-------------|
| `PYTHONPATH=backend alembic upgrade head` | Applies pending migrations |
| `PYTHONPATH=backend alembic current` | Shows the applied revision |
| `PYTHONPATH=backend alembic history` | Lists the history |
| `PYTHONPATH=backend alembic revision --autogenerate -m "descricao"` | Creates a new revision from the models |
| `PYTHONPATH=backend alembic downgrade -1` | Rolls back the last migration |

**Reset the local database:**
```sql
DROP SCHEMA public CASCADE; CREATE SCHEMA public;
```
Then: `PYTHONPATH=backend alembic upgrade head`

---

## Full environment variables

| Variable | Default | Required? | Usage |
|----------|---------|-----------|-------|
| `SECRET_KEY` | — | Yes | JWT signing |
| `ALGORITHM` | `HS256` | No | Token algorithm |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | No | Access token lifetime |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `7` | No | Refresh token lifetime |
| `DATABASE_URL` | — | Yes | PostgreSQL connection |
| `TEST_DATABASE_URL` | — | No | Isolated database for tests |
| `CORS_ORIGINS` | `https://moisesmayyer.github.io` | No | Allowed origins (comma-separated) |

> `backend/.env` holds secrets and is ignored by Git. Never commit the `SECRET_KEY`, the database password, or a real `.env`.

---

## Tests

The suite uses a **real PostgreSQL** and recreates the schema on every test.

```bash
# 1. Create the test database (once)
psql -U postgres -c "CREATE DATABASE test_gerenciador_tarefas;"

# 2. Install dev dependencies
pip install -r requirements-dev.txt

# 3. Run
cd backend && pytest
```

The `conftest.py` builds `test_gerenciador_tarefas` from `DATABASE_URL`, accepts `TEST_DATABASE_URL`, and only runs if the database name starts with `test_`.

---

## Full API examples (curl)

### Basic flow
```bash
# 1. Create account
curl -X POST http://localhost:8000/usuarios/ \
  -H "Content-Type: application/json" \
  -d '{"nome": "Ana", "email": "ana@email.com", "senha": "senha123"}'

# 2. Login (form-urlencoded, OAuth2 standard)
curl -X POST http://localhost:8000/auth/login \
  -d "username=ana@email.com&password=senha123"

# 3. Create task
TOKEN="paste-the-access-token-here"
curl -X POST http://localhost:8000/tarefas/nova_tarefa \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"nome": "Estudar FastAPI", "descricao": "rotas, schemas e testes"}'
```

### Refresh, logout, update, cancel, delete
```bash
# Refresh (rotation: the used refresh token is revoked)
curl -X POST http://localhost:8000/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "paste-the-refresh-token"}'

# Logout: revokes the refresh token (204, idempotent)
curl -i -X POST http://localhost:8000/auth/logout \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "paste-the-refresh-token"}'

# Partial update (PUT ignores omitted or null fields)
curl -X PUT http://localhost:8000/tarefas/atualizar_tarefa/1 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"status": "concluido"}'

# Cancel
curl -X PATCH http://localhost:8000/tarefas/cancelar_tarefa/1 \
  -H "Authorization: Bearer $TOKEN"

# Delete (soft: deletado = true)
curl -i -X DELETE http://localhost:8000/tarefas/deletar_tarefa/1 \
  -H "Authorization: Bearer $TOKEN"
```

### Local frontend
Keep the containers running and, in another terminal:
```bash
python -m http.server 5500 --directory frontend
```
Open **http://localhost:5500**. ES modules require HTTP; `file://` does not work. Local API at `http://localhost:8000`.

---

## Project structure

```text
GerenciadorDeTarefas/
├── alembic/versions/          # schema revisions
├── backend/
│   ├── app/
│   │   ├── database/          # engine, session, Base, models, TimestampMixin
│   │   ├── routers/           # auth.py, tarefas.py, usuarios.py
│   │   ├── schemas/           # Pydantic schemas
│   │   ├── config.py          # .env settings
│   │   ├── depends.py         # get_db and JWT verification
│   │   ├── limiter.py         # rate limiting (slowapi)
│   │   ├── security.py        # Argon2, JWT, refresh token
│   │   └── main.py            # app, CORS, limiter, routers
│   ├── .env.example           # variable template
│   └── tests/routes/          # auth, system, tasks, users
├── frontend/                  # published on GitHub Pages
│   ├── css/style.css
│   ├── js/                    # api, auth, main, perfil, task-model, tasks, theme, ui
│   └── index.html
├── .github/workflows/python-package.yml
├── alembic.ini
├── requirements.txt
└── requirements-dev.txt
```

---

## Technical decisions (lightweight ADR)

| Topic | Decision | Rationale |
|-------|----------|-----------|
| Password hashing | Argon2 via `pwdlib` | `passlib` depends on `crypt` (removed in Python 3.13); `pwdlib` keeps Argon2 without that issue |
| JWT | `PyJWT` (import `jwt`) | The `jwt` package on PyPI is a different project |
| Serialization | `response_model` on the routes | Without it, FastAPI serializes the whole ORM object and may leak the password hash |
| Authorization | Filter by `usuario_id` in the query + `404` | Does not reveal the existence of another user's record; `403` would leak information |
| Update | `exclude_unset` + `exclude_none` | Partial: only sent fields ≠ `null` are applied |
| Task deletion | Soft (`deletado = true`) | Row remains in the database, disappears from queries; allows auditing |
| Cascade | ORM + FK `ON DELETE CASCADE` | ORM deletes tasks with the user; the FK covers deletes outside the ORM |
| Migrations | Versioned Alembic | Schema is born from migrations; `upgrade head` on deploy start; tests recreate tables per case |
| CORS | Restricted, `allow_credentials=False` | Login uses a Bearer token, not a cookie; only the published origin is accepted in prod |

---

## Quality

- **Backend:** `pytest` + `TestClient` on a real PostgreSQL — auth, users, tasks, isolation, cascade, soft delete, error codes.
- **CI:** GitHub Actions runs the suite on PostgreSQL 16 + Python 3.14 on every push/PR to `main`.
- **Frontend:** Tested manually in headless mode (20 scenarios) and resolutions from 1440×900 to 360×1600.
- **JS syntax (local):**
  ```bash
  node --experimental-default-type=module --check frontend/js/*.js
  ```

---

## Frontend note

> Built with AI assistance. The project's focus is the backend; the interface is only a demo.

---

## Deploy — details

### API (Render)
- **Root directory:** repo root
- **Build:** `pip install -r requirements.txt`
- **Start:** `PYTHONPATH=backend alembic upgrade head && PYTHONPATH=backend uvicorn app.main:app --host 0.0.0.0 --port $PORT`
- **Variables:** same as `backend/.env`
- `PYTHONPATH=backend` appears in both commands: `env.py` imports `app.config` and Uvicorn imports `app.main`

### Frontend (GitHub Pages)
- Published from `frontend/` on the `main` branch
- `frontend/js/api.js` points to the Render API by default
- For another API: set `window.TASK_API_URL` before `main.js` or store `gerenciador.apiUrl` in `localStorage`

### Database and CORS
- Use a managed PostgreSQL (Render, Neon, Supabase) for persistence across deploys
- Production: `CORS_ORIGINS=https://moisesmayyer.github.io`
- `docker-compose.yml` configures CORS for `http://localhost:5500` (local frontend)

> **Cold start:** Render's free tier sleeps the API. The first request after inactivity may take a few seconds.
