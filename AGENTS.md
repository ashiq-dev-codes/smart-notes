# Agent Instructions

Source of truth for any coding agent (Claude Code, Cursor, Codex) in this repo. Read it before touching code, then [docs/spec.md](docs/spec.md) (what we build) and [docs/todos.md](docs/todos.md) (where we are).

## What this is

**Smart Notes** is a small learning project with the parts every real project has: login, security, CRUD, an AI feature and Stripe payments. Users sign up, write notes and use AI to summarise them. Free users get 5 AI uses; Pro users (paid through Stripe test mode) get unlimited uses.

It exists so the stack of my new job (**React, FastAPI, Microsoft Azure**) feels familiar. I know Flutter, React Native and Laravel well; I'm new to Next.js and Azure, and newish to FastAPI.

## This is a learning project: teach, don't do

- **I write the code.** The goal is understanding, so a step you finish for me is a step I didn't learn.
- **Find where we are:** `docs/todos.md` is the plan and the tracker. Start at the first unchecked step, and tick boxes as steps finish. Don't rely on chat history.
- **Follow each step's marker:** 🤖 = you write it and explain it; 🤝 = I try first and you fill the gaps; ✍️ = I write it and you review it.
- **On 🤝 and ✍️ steps, don't write the solution.** Explain the idea, then give one small piece at a time with hints. Review what I wrote, and say what's wrong and why.
- **Don't edit my files unless I ask.** If I say "write it", write that piece, then explain it line by line.
- **Teach with comparisons** to Flutter, Laravel, Firebase and Supabase. Keep explanations short and simple.
- **Git:** commit or push only when I ask.

## Hard rules

- **No cloud sign-ups that need a card.** Everything runs locally and free. Stripe runs in **test mode** only. Azure is learned on paper (see the spec), not with a trial account.
- **No secrets in code or git.** Secrets live in `.env` (gitignored). `.env.example` lists every key with fake values.

## Stack

| Part | Choice |
| --- | --- |
| Frontend | Next.js (App Router, TypeScript, Tailwind), TanStack Query for server data, npm |
| Backend | FastAPI, Python 3.12+ via uv, Pydantic, pydantic-settings |
| Database | PostgreSQL 17 in Docker, SQLAlchemy 2.0 (sync) + Alembic |
| Auth | Our own: Argon2 password hashing (pwdlib), JWT access token (PyJWT), refresh token in an httpOnly cookie |
| AI | Ollama (free, local) or OpenAI, behind one small service, so switching is a config change |
| Payments | Stripe Checkout + webhooks, test mode, Stripe CLI for local webhooks |
| Tests | pytest (backend) |

## Architecture: clean architecture, feature-first

The same shape I use in my own projects: the **zero_40_flutter** feature structure (`domain` / `data` / `presentation`) and the **Laravel module** pattern (Services → Repositories behind interfaces). Every feature owns all of its code; delete its folder and the feature is gone.

Data flows one way. Each layer only knows the one below it, through an interface:

```text
Backend:   Router → Service → Repository (interface) ← RepositoryImpl → SQLAlchemy model → Postgres
Frontend:  Page → hook (TanStack Query) → Repository (interface) ← RepositoryImpl → api-client → FastAPI
```

### Backend (FastAPI)

```text
backend/app/
├── main.py                         # creates the app, CORS, error handlers, includes each feature's router
├── core/                           # shared plumbing only, no feature logic
│   ├── config.py                   # Settings (pydantic-settings): the only place that reads env vars
│   ├── database.py                 # engine, session, Base, get_db
│   ├── security.py                 # password hashing, JWT create/decode
│   ├── rate_limit.py               # small in-memory limiter
│   └── exceptions.py               # NotFoundError, ConflictError…, mapped to HTTP codes in main.py
└── features/
    └── notes/                      # auth/, ai/ and billing/ follow the same shape
        ├── domain/                 # pure Python: no FastAPI, no SQLAlchemy
        │   ├── entities/note.py                    # Note dataclass
        │   └── repositories/note_repository.py     # NoteRepository (abstract)
        ├── data/
        │   ├── models/note_model.py                # SQLAlchemy table
        │   └── repositories/note_repository_impl.py
        ├── application/
        │   └── services/note_service.py            # business rules; depends on NoteRepository only
        ├── presentation/
        │   ├── routers/note_router.py              # HTTP only: parse, call the service, return a schema
        │   └── schemas/                            # Pydantic request/response models
        └── dependencies.py         # wiring: builds the service with its repository (like notes_injection.dart)
```

### Frontend (Next.js)

```text
frontend/src/
├── app/                            # routes only: each page.tsx renders a feature page, nothing else
├── core/
│   ├── config/config.ts            # the only file that reads process.env
│   ├── api/api-client.ts           # fetch wrapper: base URL, Bearer token, refresh once on 401
│   └── providers/                  # QueryClientProvider, AuthProvider
├── features/
│   └── notes/                      # auth/ and billing/ follow the same shape
│       ├── domain/
│       │   ├── entities/note.ts                    # Note type
│       │   └── repositories/notes-repository.ts    # NotesRepository interface
│       ├── data/
│       │   ├── dto/note-dto.ts                     # API JSON shape + toNote() mapper
│       │   └── repositories/notes-repository-impl.ts
│       ├── presentation/
│       │   ├── hooks/              # useNotes, useCreateNote… (TanStack Query: the "cubit" for server data)
│       │   ├── pages/              # NotesListPage, NoteDetailPage
│       │   └── components/         # NoteCard, NoteForm…
│       └── notes-injection.ts      # creates the repository instance the hooks use
└── shared/                         # reusable UI and helpers: components/ui, utils, constants
```

| Layer | Job | Knows about |
| --- | --- | --- |
| **domain** | Entities and repository interfaces | Nothing else: no framework, no database, no HTTP |
| **data** | Talks to the outside: Postgres, the API, Stripe, the AI | domain |
| **application** (backend) / **hooks** (frontend) | Business rules and use cases | domain interfaces only |
| **presentation** | HTTP routes or UI, kept thin | application / hooks |

Rules:

- **One direction:** presentation → application → domain ← data. Nothing imports "upwards".
- **Depend on interfaces at the boundary.** Services take a `NoteRepository`, never the SQLAlchemy implementation. Tests pass a fake with the same methods.
- **Wiring lives in one file per feature** (`dependencies.py`, `*-injection.ts`).
- **One service per feature**, like the Laravel modules. No separate class per use case, and no empty layers: a feature only gets the folders it needs (`ai` has no table, so no `models/`).
- **Features don't import each other's data layer.** Use the other feature's service.
- **Every user-owned query filters by `user_id`.** Another user's note is a `404`, never a `403`, so we don't reveal it exists.

## Configuration

One settings module per app: `backend/app/core/config.py` (pydantic-settings, reads `.env`, fails at startup if a key is missing) and `frontend/src/core/config/config.ts` (the only file that reads `process.env`). Nothing else reads env vars.

## Dependencies

Use the framework first. Add a package only when it does something hard to get right. Before adding one, say in a line what it does that we can't write in under 30 clear lines. The rate limiter is ours (in memory). In production it would move to Redis, and the README says so.

## Code style

- Small, obvious functions with clear names. Private helpers start with `_`.
- Type hints everywhere in Python; no `any` in TypeScript.
- Validate at the edges only: HTTP input, the database, Stripe, AI output.
- Each file starts with a one-line description of its job. Inline comments explain *why*, not *what*.

## Commands

```bash
docker compose up -d db                                   # start Postgres
cd backend && uv run fastapi dev app/main.py              # API on http://localhost:8000 (docs: /docs)
cd backend && uv run alembic upgrade head                 # apply migrations
cd backend && uv run pytest                               # tests
cd frontend && npm run dev                                # app on http://localhost:3000
stripe listen --forward-to localhost:8000/billing/webhook # local Stripe webhooks
```
