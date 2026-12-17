<h1 align="center">Detalhes Técnicos — Gerenciador de Tarefas</h1>

<p align="center">Idioma: <strong>Português (BR)</strong> · <a href="details.md">English</a></p>

---

## Sumário

[Comandos Alembic](#comandos-alembic-migrações) · [Variáveis de ambiente](#variáveis-de-ambiente-completas) · [Testes](#testes) · [Exemplos completos de API](#exemplos-completos-de-api-curl) · [Estrutura do projeto](#estrutura-do-projeto) · [Decisões técnicas](#decisões-técnicas-adr-leve) · [Qualidade](#qualidade) · [Nota do frontend](#frontend-nota) · [Deploy](#deploy--detalhes)

---

## Comandos Alembic (migrações)

| Comando | Descrição |
|---------|-----------|
| `PYTHONPATH=backend alembic upgrade head` | Aplica migrações pendentes |
| `PYTHONPATH=backend alembic current` | Mostra revisão aplicada |
| `PYTHONPATH=backend alembic history` | Lista histórico |
| `PYTHONPATH=backend alembic revision --autogenerate -m "descricao"` | Cria nova revisão a partir dos models |
| `PYTHONPATH=backend alembic downgrade -1` | Desfaz última migração |

**Zerar banco local:**
```sql
DROP SCHEMA public CASCADE; CREATE SCHEMA public;
```
Depois: `PYTHONPATH=backend alembic upgrade head`

---

## Variáveis de ambiente completas

| Variável | Padrão | Obrigatória? | Uso |
|----------|--------|--------------|-----|
| `SECRET_KEY` | — | Sim | Assinatura JWT |
| `ALGORITHM` | `HS256` | Não | Algoritmo do token |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | Não | Validade access token |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `7` | Não | Validade refresh token |
| `DATABASE_URL` | — | Sim | Conexão PostgreSQL |
| `TEST_DATABASE_URL` | — | Não | Banco isolado para testes |
| `CORS_ORIGINS` | `https://moisesmayyer.github.io` | Não | Origens permitidas (vírgula) |

> `backend/.env` contém segredos e é ignorado pelo Git. Nunca faça commit da `SECRET_KEY`, senha do banco ou `.env` real.

---

## Testes

A suíte usa **PostgreSQL real** e recria o schema a cada teste.

```bash
# 1. Criar banco de teste (uma vez)
psql -U postgres -c "CREATE DATABASE test_gerenciador_tarefas;"

# 2. Instalar dependências de dev
pip install -r requirements-dev.txt

# 3. Rodar
cd backend && pytest
```

O `conftest.py` monta `test_gerenciador_tarefas` a partir de `DATABASE_URL`, aceita `TEST_DATABASE_URL` e só roda se o nome do banco começar com `test_`.

---

## Exemplos completos de API (curl)

### Fluxo básico
```bash
# 1. Criar conta
curl -X POST http://localhost:8000/usuarios/ \
  -H "Content-Type: application/json" \
  -d '{"nome": "Ana", "email": "ana@email.com", "senha": "senha123"}'

# 2. Login (form-urlencoded, padrão OAuth2)
curl -X POST http://localhost:8000/auth/login \
  -d "username=ana@email.com&password=senha123"

# 3. Criar tarefa
TOKEN="cole-o-access-token-aqui"
curl -X POST http://localhost:8000/tarefas/nova_tarefa \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"nome": "Estudar FastAPI", "descricao": "rotas, schemas e testes"}'
```

### Refresh, logout, atualização, cancelamento, exclusão
```bash
# Refresh (rotação: o refresh usado é revogado)
curl -X POST http://localhost:8000/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "cole-o-refresh-token"}'

# Logout: revoga refresh token (204, idempotente)
curl -i -X POST http://localhost:8000/auth/logout \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "cole-o-refresh-token"}'

# Atualização parcial (PUT ignora campos omitidos ou null)
curl -X PUT http://localhost:8000/tarefas/atualizar_tarefa/1 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"status": "concluido"}'

# Cancelar
curl -X PATCH http://localhost:8000/tarefas/cancelar_tarefa/1 \
  -H "Authorization: Bearer $TOKEN"

# Excluir (lógico: deletado = true)
curl -i -X DELETE http://localhost:8000/tarefas/deletar_tarefa/1 \
  -H "Authorization: Bearer $TOKEN"
```

### Frontend local
Mantenha containers rodando e, em outro terminal:
```bash
python -m http.server 5500 --directory frontend
```
Abra **http://localhost:5500**. Módulos ES precisam de HTTP; `file://` não funciona. API local em `http://localhost:8000`.

---

## Estrutura do projeto

```text
GerenciadorDeTarefas/
├── alembic/versions/          # revisões de schema
├── backend/
│   ├── app/
│   │   ├── database/          # engine, sessão, Base, models, TimestampMixin
│   │   ├── routers/           # auth.py, tarefas.py, usuarios.py
│   │   ├── schemas/           # schemas Pydantic
│   │   ├── config.py          # settings do .env
│   │   ├── depends.py         # get_db e verificação do JWT
│   │   ├── limiter.py         # rate limiting (slowapi)
│   │   ├── security.py        # Argon2, JWT, refresh token
│   │   └── main.py            # app, CORS, limiter, routers
│   ├── .env.example           # modelo das variáveis
│   └── tests/routes/          # auth, sistema, tarefas, usuários
├── frontend/                  # publicado no GitHub Pages
│   ├── css/style.css
│   ├── js/                    # api, auth, main, perfil, task-model, tasks, theme, ui
│   └── index.html
├── .github/workflows/python-package.yml
├── alembic.ini
├── requirements.txt
└── requirements-dev.txt
```

---

## Decisões técnicas (ADR leve)

| Tópico | Decisão | Justificativa |
|--------|---------|---------------|
| Hash de senha | Argon2 via `pwdlib` | `passlib` depende de `crypt` (removido no Python 3.13); `pwdlib` mantém Argon2 sem esse problema |
| JWT | `PyJWT` (import `jwt`) | Pacote `jwt` do PyPI é outro projeto |
| Serialização | `response_model` nas rotas | Sem ele, FastAPI serializa o ORM inteiro e pode vazar hash da senha |
| Autorização | Filtro por `usuario_id` na query + `404` | Não entrega existência de registro alheio; `403` vazaria informação |
| Atualização | `exclude_unset` + `exclude_none` | Parcial: só campos enviados ≠ `null` são aplicados |
| Exclusão tarefa | Lógica (`deletado = true`) | Linha permanece no banco, some de consultas; permite auditoria |
| Cascade | ORM + FK `ON DELETE CASCADE` | ORM apaga tarefas com usuário; FK cobre deleções fora do ORM |
| Migrações | Alembic versionado | Schema nasce das migrações; `upgrade head` no start do deploy; testes recriam tabelas por caso |
| CORS | Restrito, `allow_credentials=False` | Login usa Bearer token, não cookie; só origem publicada aceita em prod |

---

## Qualidade

- **Backend:** `pytest` + `TestClient` em PostgreSQL real — auth, usuários, tarefas, isolamento, cascade, exclusão lógica, códigos de erro.
- **CI:** GitHub Actions roda suíte em PostgreSQL 16 + Python 3.14 a cada push/PR na `main`.
- **Frontend:** Testado manualmente em headless (20 cenários) e resoluções 1440×900 a 360×1600.
- **Sintaxe JS (local):**
  ```bash
  node --experimental-default-type=module --check frontend/js/*.js
  ```

---

## Frontend (nota)

> Feito com ajuda de IA. Foco do projeto é backend; a interface serve apenas como demonstração.

---

## Deploy — detalhes

### API (Render)
- **Root directory:** raiz do repo
- **Build:** `pip install -r requirements.txt`
- **Start:** `PYTHONPATH=backend alembic upgrade head && PYTHONPATH=backend uvicorn app.main:app --host 0.0.0.0 --port $PORT`
- **Variáveis:** iguais ao `backend/.env`
- `PYTHONPATH=backend` aparece nos dois comandos: `env.py` importa `app.config` e Uvicorn importa `app.main`

### Frontend (GitHub Pages)
- Publicado a partir de `frontend/` na branch `main`
- `frontend/js/api.js` aponta para API no Render por padrão
- Para outra API: defina `window.TASK_API_URL` antes do `main.js` ou grave `gerenciador.apiUrl` no `localStorage`

### Banco e CORS
- Use PostgreSQL gerenciado (Render, Neon, Supabase) para persistência entre deploys
- Produção: `CORS_ORIGINS=https://moisesmayyer.github.io`
- `docker-compose.yml` configura CORS para `http://localhost:5500` (frontend local)

> **Cold start:** Plano gratuito do Render dorme a API. Primeira requisição após inatividade pode levar alguns segundos.
