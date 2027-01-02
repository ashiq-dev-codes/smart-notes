# Smart Notes: my 4-day checklist

Go top to bottom. A step is done when it works **and** you can answer the day's "Explain it back" questions in your own words.

**Who writes the code:**
- 🤖 **Claude writes** it, and you ask "why" about anything unclear.
- 🤝 **You try first**, and Claude fills the gaps.
- ✍️ **You write** it, and Claude reviews.

Each step goes: Claude explains the idea → you build → you run it → Claude reviews → you commit (when you say so).

---

## Day 1 (Thu): Setup

**Goal:** Postgres, an empty FastAPI app and an empty Next.js app all running and talking to each other.

- [x] 🤖 Project folder, `AGENTS.md`, `docs/spec.md`, this checklist, `.gitignore`, `README.md`
- [x] ✍️ Install **Docker Desktop** (free for personal use) and open it once
- [ ] 🤝 `compose.yaml`: a Postgres 17 service with a named volume; `docker compose up -d db`
- [ ] 🤝 Backend: `uv init`, then add the packages: `fastapi[standard]`, `sqlalchemy`, `psycopg[binary]`, `alembic`, `pydantic-settings`, `pyjwt`, `pwdlib[argon2]`, `stripe`
- [ ] 🤝 `app/core/config.py` (pydantic-settings) + `.env` + `.env.example`
- [ ] ✍️ `app/main.py`: the app, CORS for `FRONTEND_URL`, `GET /health`
- [ ] 🤝 `app/core/database.py`: engine, session, `Base`, a `get_db` dependency
- [ ] 🤝 Alembic: `alembic init`, then wire it to our settings and `Base`
- [ ] ✍️ Frontend: `npx create-next-app@latest frontend` (TypeScript, Tailwind, App Router, `src/`, ESLint)
- [ ] ✍️ `src/core/config/config.ts` + a home page that calls `/health` and shows "API: ok"

**Done when:** `docker compose ps` shows the db running, `localhost:8000/docs` opens, and `localhost:3000` shows "API: ok".

**Explain it back:**
- Why does `config.py` stop the app at startup when a setting is missing?
- What is CORS, and why does the browser need it but Postman doesn't?

---

## Day 2 (Fri): Backend login + notes

**Goal:** a secure API you can fully test in Swagger.

- [ ] 🤝 `User` and `RefreshToken` models + the first migration
- [ ] ✍️ `core/security.py`: hash/verify password, create/decode the access token
- [ ] 🤝 `POST /auth/register` (409 on duplicate email)
- [ ] 🤝 `POST /auth/login`: returns the access token, sets the refresh cookie
- [ ] ✍️ `get_current_user` dependency + `GET /auth/me`
- [ ] 🤝 `POST /auth/refresh` (rotation) and `POST /auth/logout`
- [ ] ✍️ `core/rate_limit.py`: a small in-memory limiter, used on login
- [ ] ✍️ `Note` model + migration
- [ ] ✍️ Notes CRUD: create, get, update, delete, all filtered by `user_id`
- [ ] 🤝 List notes: search, tag filter, pagination
- [ ] 🤝 Tests: login flow, refresh rotation, user B can't touch user A's note

**Done when:** in Swagger you can register, log in, authorize and run every notes endpoint, and `uv run pytest` passes.

**Explain it back:**
- Why is the access token short-lived but the refresh token long-lived?
- Why do we store only the refresh token's **hash**?
- Why does another user's note return `404` and not `403`?

---

## Day 3 (Sat): Frontend login + notes

**Goal:** the full app working in the browser.

- [ ] 🤝 `core/api/api-client.ts`: base URL, Bearer header, refresh once on `401`, then retry
- [ ] 🤝 Auth context: holds the access token in memory, restores the session on load, logout
- [ ] ✍️ `/register` and `/login` pages with field errors and loading buttons
- [ ] 🤝 Protected layout that redirects to `/login`
- [ ] 🤝 TanStack Query setup (provider + query client)
- [ ] ✍️ `/notes`: list with search, tag filter, pagination; loading, empty and error states
- [ ] ✍️ `/notes/new` and `/notes/[id]`: create, edit, delete (with confirm)

**Done when:** you can sign up, log in, refresh the page and stay logged in, manage notes, and log out.

**Explain it back:**
- Why keep the access token in memory and not in `localStorage`?
- How is TanStack Query like a Cubit for server data, and how is it different?

---

## Day 4 (Sun): AI + payments + finish

**Goal:** the AI features and Pro upgrade working end to end.

- [ ] ✍️ Choose the AI: Ollama (install it and pull a small model) or your OpenAI key; add it to config
- [ ] 🤝 `features/ai`: one small AI client + service
- [ ] ✍️ `POST /notes/{id}/summary`
- [ ] 🤝 `POST /notes/{id}/suggest-tags`: structured output validated with Pydantic
- [ ] ✍️ Free-plan limit (`402`) + AI rate limit + a test with the AI faked
- [ ] ✍️ Frontend: Summarise and Suggest tags buttons, "AI uses left"
- [ ] ✍️ Stripe: sign up with email only (no card), stay in **test mode**, create a "Pro" product + monthly price, put the test keys in `.env`
- [ ] 🤝 `POST /billing/checkout` → Stripe Checkout URL
- [ ] 🤝 `POST /billing/webhook`: signature check + idempotency → `plan = pro` / `free`
- [ ] ✍️ `stripe listen` locally, then pay with test card `4242 4242 4242 4242`
- [ ] ✍️ `/billing`, `/billing/success`, `/billing/cancel` pages
- [ ] ✍️ README: how to run it, the architecture, the Azure mapping (spec §6), what I learned

**Done when:** a free user hits the AI limit, upgrades with the test card, and gets unlimited AI.

**Explain it back:**
- Why does the plan change in the webhook and not on the success page?
- What does the webhook signature protect against?
- Where would each part of Smart Notes live on Azure?

---

## Extra (if there's time, or in your first weeks)

- [ ] 🤝 Dockerfiles for the backend and frontend; run everything with `docker compose up`
- [ ] 🤝 GitHub Actions: run `pytest` and `npm run lint` on every push
- [ ] ✍️ Forgot password (needs an email service; design it on paper first)
