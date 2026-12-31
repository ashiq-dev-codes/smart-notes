# Smart Notes: spec

The contract for what we build. If a change alters behaviour, update this file first.

## 1. In one line

A notes app: users sign up, write notes and use AI to summarise them. Free plan: 5 AI uses. Pro plan (Stripe, test mode): unlimited.

## 2. Data model

**users**

| Column | Type | Notes |
| --- | --- | --- |
| id | uuid, PK | |
| email | text, unique | stored lowercased |
| password_hash | text | Argon2, never the password itself |
| plan | text | `free` or `pro`, default `free` |
| ai_uses | int | default 0; counts successful AI calls |
| stripe_customer_id | text, nullable | set at the first checkout |
| created_at, updated_at | timestamptz | |

**refresh_tokens**

| Column | Type | Notes |
| --- | --- | --- |
| id | uuid, PK | |
| user_id | uuid, FK → users, on delete cascade | |
| token_hash | text, unique | SHA-256 of the token; the raw token is only in the cookie |
| expires_at | timestamptz | 7 days |
| revoked_at | timestamptz, nullable | set on logout or rotation |

**notes**

| Column | Type | Notes |
| --- | --- | --- |
| id | uuid, PK | |
| user_id | uuid, FK → users, on delete cascade, indexed | owner |
| title | text | 1–200 characters |
| content | text | 0–20,000 characters |
| tags | text[] | up to 10 tags, each 1–30 characters, lowercased |
| summary | text, nullable | the last AI summary |
| created_at, updated_at | timestamptz | |

**stripe_events**

| Column | Type | Notes |
| --- | --- | --- |
| id | text, PK | Stripe's event id, so each event is processed once |
| type | text | |
| processed_at | timestamptz | |

## 3. API

Errors use FastAPI's shape, `{"detail": "..."}`. Validation errors are `422`.

### Auth

| Method | Path | Auth | Does |
| --- | --- | --- | --- |
| POST | `/auth/register` | — | `{email, password}` → `201` + user. Password min 8 chars. Duplicate email → `409` |
| POST | `/auth/login` | — | `{email, password}` → `{access_token}` and sets the refresh cookie. Wrong details → `401` (same message for a wrong email or password). Rate limit: 5/min per IP → `429` |
| POST | `/auth/refresh` | cookie | Rotates the refresh token (revokes the old one, sets a new cookie) → `{access_token}`. Missing, expired or revoked → `401` |
| POST | `/auth/logout` | cookie | Revokes the refresh token and clears the cookie → `204` |
| GET | `/auth/me` | Bearer | → `{id, email, plan, ai_uses_left}` (`null` for Pro) |

Tokens:
- **Access token:** a JWT (HS256), 15 minutes, holding `sub` (user id) and `exp`. Sent as `Authorization: Bearer …`. The frontend keeps it **in memory only**.
- **Refresh token:** a random 32-byte string, 7 days. It goes in an httpOnly cookie named `refresh_token` (`SameSite=Lax`, `Path=/auth`, `Secure` outside local dev); the database stores only its hash.

### Notes (all need Bearer; only your own notes)

| Method | Path | Does |
| --- | --- | --- |
| GET | `/notes?search=&tag=&page=1&page_size=10` | → `{items, total, page, page_size}`. `search` matches the title or content (case-insensitive); `tag` filters by one tag. Newest first. `page_size` max 50 |
| POST | `/notes` | `{title, content, tags}` → `201` + note |
| GET | `/notes/{id}` | → note, or `404` if it's missing or not yours |
| PATCH | `/notes/{id}` | Any of `{title, content, tags}` → note |
| DELETE | `/notes/{id}` | → `204` |

### AI (Bearer; your own notes)

| Method | Path | Does |
| --- | --- | --- |
| POST | `/notes/{id}/summary` | Saves and returns `{summary}`: 2–3 sentences |
| POST | `/notes/{id}/suggest-tags` | → `{tags}`: up to 5 lowercase tags, AI output validated with Pydantic. Not saved; the user picks which to keep |

Rules:
- Free users with `ai_uses >= 5` → `402` with `"AI limit reached. Upgrade to Pro."`
- Only successful calls count.
- Rate limit: 10/min per user → `429`.
- An AI failure or bad output → `502`, with no use counted.

### Billing

| Method | Path | Auth | Does |
| --- | --- | --- | --- |
| POST | `/billing/checkout` | Bearer | Creates a Stripe Checkout Session (subscription, test price) → `{url}`. Already Pro → `409` |
| POST | `/billing/webhook` | Stripe signature | Verifies the signature (bad → `400`) and skips events already in `stripe_events`. `checkout.session.completed` → user `plan = pro`. `customer.subscription.deleted` → `plan = free`. → `200` |

### Other

`GET /health` → `{"status": "ok"}`.

## 4. Security checklist

- Passwords hashed with Argon2; never logged or returned.
- Login gives the same error for a wrong email or a wrong password.
- Access tokens are short-lived; refresh tokens are rotated, revocable and stored hashed.
- CORS allows only `FRONTEND_URL`, with credentials (for the cookie).
- Every notes query filters by `user_id`.
- Input limits per the data model; Pydantic rejects the rest.
- Rate limits on login and AI.
- The Stripe webhook verifies its signature and is idempotent. The plan only changes from the webhook, never from the success page.
- Secrets live only in `.env`. API errors carry no stack traces.

## 5. Frontend

| Route | Who | Shows |
| --- | --- | --- |
| `/` | everyone | Short landing page; logged-in users go to `/notes` |
| `/register`, `/login` | logged out | Forms with field errors and a loading button |
| `/notes` | logged in | Search box, tag filter, paginated list; loading, empty and error (with Retry) states |
| `/notes/new` | logged in | Create form |
| `/notes/[id]` | logged in | View, edit, delete (with a confirm step), Summarise, Suggest tags, AI uses left |
| `/billing` | logged in | Current plan and an "Upgrade to Pro" button |
| `/billing/success`, `/billing/cancel` | logged in | Result pages; success re-fetches `/auth/me` |

How the session works:
- On app load, call `/auth/refresh` to restore the session from the cookie.
- The API client adds the Bearer token. On a `401` it refreshes **once** (later requests wait for the same refresh) and retries; if the refresh fails, it logs out. This works like a Dio QueuedInterceptor.
- A protected layout redirects logged-out users to `/login`.

## 6. Azure on paper (no account)

| Smart Notes part | Azure service |
| --- | --- |
| FastAPI backend (Docker image) | App Service for Containers, or Container Apps |
| Next.js frontend | Static Web Apps, or App Service |
| PostgreSQL | Azure Database for PostgreSQL – Flexible Server |
| AI | Azure OpenAI |
| `.env` values | App Settings; secrets in Key Vault |
| Rate-limit store (production) | Azure Cache for Redis |
| Logs | Application Insights |

The README gets a diagram and the deploy steps in words.

## 7. Tests (backend)

- Register → login → `/auth/me` works; a wrong password → `401`.
- A refreshed token works, and the old refresh token is rejected.
- User B can't read, edit or delete user A's note (`404`).
- A free user's 6th AI call → `402` (with the AI faked in tests).
- A webhook with a bad signature → `400`.
