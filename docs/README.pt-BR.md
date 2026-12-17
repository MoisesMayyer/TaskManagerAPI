<h1 align="center">Gerenciador de Tarefas API</h1>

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

<p align="center">Idioma: <strong>Português (BR)</strong> · <a href="../README.md">English</a></p>

---

API REST **multi-usuário** para tarefas pessoais. Login com JWT (access 30 min, refresh rotativo 7 dias), isolamento por conta (404 em dados alheios), frontend em HTML/CSS/JS puro.

[Demo](https://moisesmayyer.github.io/GerenciadorDeTarefas/) · [API](https://gerenciadordetarefas-eesn.onrender.com) · [Swagger](https://gerenciadordetarefas-eesn.onrender.com/docs)

## Sumário

[Sobre](#sobre-o-projeto) · [Funcionalidades](#funcionalidades) · [Stack](#stack) · [Como rodar](#como-rodar-localmente) · [Deploy](#deploy) · [Como usar](#como-usar) · [Endpoints](#endpoints) · [Regras](#regras-de-negócio) · [Códigos](#códigos-de-status) · [Modelo de dados](#modelo-de-dados) · [Detalhes técnicos](#detalhes-técnicos)

## Sobre o projeto

Crie, conclua, cancele e exclua tarefas pessoais. Cada tarefa tem nome, descrição e status: `pendente`, `concluido` ou `cancelado`.

**Ponto central: multi-usuário.** Cada conta vê apenas os próprios dados. Tentar acessar dados de outra conta → **404**.

## Funcionalidades

- **Contas:** cadastro, login, perfil, troca de senha, desativação, exclusão (remove tarefas em cascade).
- **Login:** senha com **Argon2**, access token JWT 30 min, refresh token 7 dias **rotativo** (muda a cada uso). Logout revoga a sessão.
- **Tarefas:** criar, listar, buscar, atualizar (parcial), cancelar, excluir (lógico), com paginação e busca por descrição.
- **Isolamento:** todo acesso usa `usuario_id` do token, nunca do body.
- **Frontend:** login, sessão no navegador, renovação automática de token, tema claro/escuro, filtros, contadores, perfil em modal.
- **Produção:** migrações Alembic, CORS restrito, rate limiting, CI no GitHub Actions.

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
| Frontend | HTML5, CSS3, JavaScript (módulos ES) |
| Testes | pytest + TestClient sobre PostgreSQL real |
| Deploy | Render (API) + GitHub Pages (frontend) |

## Como rodar localmente

Pré-requisitos: **Docker** com **Docker Compose** e Git.

```bash
git clone https://github.com/MoisesMayyer/GerenciadorDeTarefas.git
cd GerenciadorDeTarefas
docker compose up --build
```

API em **http://localhost:8000** · Swagger em **http://localhost:8000/docs**

Parar: `docker compose down` (dados preservados no volume `dados_postgres`).  
Limpar tudo: `docker compose down -v`.

**Frontend local** (containers rodando):
```bash
python -m http.server 5500 --directory frontend
```
Abra **http://localhost:5500**. Módulos ES precisam de HTTP; `file://` não funciona.

### Variáveis de ambiente (resumo)

| Variável | Padrão | Uso |
|---|---|---|
| `SECRET_KEY` | — | Assinatura JWT (obrigatória) |
| `ALGORITHM` | `HS256` | Algoritmo do token |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `30` | Validade access token |
| `REFRESH_TOKEN_EXPIRE_DAYS` | `7` | Validade refresh token |
| `DATABASE_URL` | — | Conexão PostgreSQL (obrigatória) |
| `TEST_DATABASE_URL` | — | Banco isolado para testes |
| `CORS_ORIGINS` | `https://moisesmayyer.github.io` | Origens permitidas (vírgula) |

> `backend/.env` contém segredos e é ignorado pelo Git. **Nunca faça commit** da `SECRET_KEY`, senha do banco ou `.env` real.

[Detalhes: comandos Alembic, testes, variáveis completas → `detalhes.md`](detalhes.md#comandos-alembic-migrações)

## Deploy

**API — Render**
- Root dir: raiz do repo
- Build: `pip install -r requirements.txt`
- Start: `PYTHONPATH=backend alembic upgrade head && PYTHONPATH=backend uvicorn app.main:app --host 0.0.0.0 --port $PORT`
- Variáveis: iguais ao `backend/.env`

**Frontend — GitHub Pages**
- Publica `frontend/` na branch `main`
- `frontend/js/api.js` aponta para API no Render por padrão
- Override: `window.TASK_API_URL` antes do `main.js` ou `localStorage.gerenciador.apiUrl`

**Banco e CORS**
- PostgreSQL gerenciado (Render, Neon, Supabase) para persistência entre deploys
- Produção: `CORS_ORIGINS=https://moisesmayyer.github.io`
- Local: `docker-compose.yml` libera `http://localhost:5500`

> [!IMPORTANT]
> Plano gratuito do Render dorme a API (**cold start**). Primeira requisição após inatividade pode demorar alguns segundos.

## Como usar

Pelo frontend: abra a demo ou o local e crie conta na tela de cadastro.

Via API (curl):

```bash
# 1. Criar conta
curl -X POST http://localhost:8000/usuarios/ \
  -H "Content-Type: application/json" \
  -d '{"nome": "Ana", "email": "ana@email.com", "senha": "senha123"}'

# 2. Login (form-urlencoded, OAuth2)
curl -X POST http://localhost:8000/auth/login \
  -d "username=ana@email.com&password=senha123"

# 3. Criar tarefa
TOKEN="cole-o-access-token-aqui"
curl -X POST http://localhost:8000/tarefas/nova_tarefa \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"nome": "Estudar FastAPI", "descricao": "rotas, schemas e testes"}'
```

[Exemplos completos: refresh, logout, atualização parcial, cancelar, excluir → `detalhes.md`](detalhes.md#exemplos-completos-de-api-curl)

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/usuarios/` | Criar conta |
| `POST` | `/auth/login` | Login (retorna access + refresh) |
| `POST` | `/auth/refresh` | Rotaciona refresh token |
| `POST` | `/auth/logout` | Revoga refresh token |
| `GET` | `/usuarios/me` | Perfil do usuário logado |
| `PUT` | `/usuarios/me` | Atualizar nome/senha |
| `DELETE` | `/usuarios/me` | Excluir conta (cascade tarefas) |
| `POST` | `/tarefas/nova_tarefa` | Criar tarefa |
| `GET` | `/tarefas/` | Listar (paginado, filtro descrição) |
| `GET` | `/tarefas/{id}` | Buscar por ID |
| `PUT` | `/tarefas/atualizar_tarefa/{id}` | Atualização parcial |
| `PATCH` | `/tarefas/cancelar_tarefa/{id}` | Marcar cancelado |
| `DELETE` | `/tarefas/deletar_tarefa/{id}` | Exclusão lógica (`deletado=true`) |

## Regras de negócio

| Recurso | Regra |
|---|---|
| Usuário | Nome 1–50 chars; e-mail válido, único, lowercase; senha 6–128 chars, não só espaços |
| Usuário | Conta inativa não autentica nem usa tokens existentes |
| Usuário | Só acessa própria conta; outro `id` → `404` |
| Usuário | Excluir conta remove tarefas e refresh tokens (cascade) |
| Tarefa | `nome` e `descricao` obrigatórios; descrição pode ser vazia; status padrão `pendente` |
| Tarefa | `usuario_id` vem do token, nunca do body |
| Tarefa | Listagens e ops por ID filtradas pelo dono; tarefa alheia → `404` |
| Tarefa | `PUT` parcial: campos omitidos/`null` ignorados; limpar descrição → `""` |
| Tarefa | `DELETE` lógico: `deletado=true`, linha permanece, some das consultas |
| Sessão | Access 30 min; refresh 7 dias **rotacionado** a cada uso |

> [!CAUTION]
> Exclusão de conta é definitiva: remove todas as tarefas e sessões. Sem recuperação nem lixeira.

## Códigos de status

| Código | Quando acontece |
|---|---|
| `200` | Operações concluídas em usuários e tarefas |
| `201` | Criação de usuário ou tarefa |
| `204` | Exclusão ou logout (sem corpo) |
| `401` | Token ausente/inválido/expirado; usuário inativo; credenciais incorretas |
| `404` | Registro inexistente ou de outra conta |
| `409` | E-mail já cadastrado |
| `422` | Corpo inválido (validação Pydantic) |
| `429` | Rate limit excedido (padrão: 5 req/min/IP) |

> [!WARNING]
> Limite configurado em `backend/app/limiter.py`.

## Modelo de dados

```text
usuarios (1) ──< tarefas
usuarios (1) ──< refresh_tokens
```

| Tabela | Campos principais |
|---|---|
| `usuarios` | `id`, `nome`, `email` (único, indexado), `senha` (hash Argon2), `ativo` |
| `tarefas` | `id`, `nome`, `descricao`, `status`, `usuario_id`, `deletado` |
| `refresh_tokens` | `id`, `token_hash` (único), `usuario_id`, `expira_em`, `revogado` |

- Relacionamento **1:N**; `status` com `CHECK` nos três valores (`native_enum=False`)
- `usuario_id` `NOT NULL`, indexado, `ON DELETE CASCADE`
- `criado_em` e `atualizado_em` em todas as tabelas via `TimestampMixin` (ainda não expostos na API)
- Migração inicial cria tabelas, índice único de e-mail, índice de `usuario_id`, FKs com cascade

## Detalhes técnicos

Comandos Alembic, variáveis completas, testes, exemplos extensos de curl, estrutura de pastas, decisões arquiteturais (ADR), qualidade, notas de frontend e deploy detalhado:

→ **[`detalhes.md`](detalhes.md)**
