# Hunch

Hunch is a conversational food-ordering web app for the Jalandhar–Phagwara–LPU area. You tell it what you want to eat by text or voice, and a streamed AI agent searches the catalogue, applies your dietary rules in code, updates your cart, and prepares checkout with server-verified totals.

![Hunch architecture](docs/hunch-architecture-hd.png)

## What It Does Today

- **Streamed conversational ordering (`POST /api/chat`)**: Uses Server-Sent Events (SSE) to stream an acknowledgement, live tool-step progress, the assistant's reply text, and at most one structured UI card (`dishes`, `restaurants`, `menu`, `checkout`, `order`, or `none`) with tappable follow-up choices.
- **Deterministic state and safety**: Identity, onboarding, cart, checkout, payment sync, and order status are plain Django code with no LLM involved. Diet, allergies, veg days, one-kitchen-per-cart, and server-side order totals are enforced inside search and cart logic rather than the prompt. The agent can prepare checkout, but only the user can pay, cancel, or rate an order.
- **Hybrid food search (`pgvector` + `pg_trgm`)**: Combines rules filtering, trigram name matching, mood/trait mapping, and 512-dimension Gemini embeddings (`gemini-embedding-001`) ranked by user fit, open status, distance, and active offers.
- **Instant Today card (`GET /api/home`)**: Computes meal-time greetings, suggested prompts, and a top pick or live order status without calling the LLM.
- **Voice input**: Browser streaming speech recognition (Web Speech API) with silence detection and auto-send, plus a backend transcription endpoint (`POST /api/voice/transcribe`) that tries Google Cloud Speech-to-Text (`en-IN`, `hi-IN`, `pa-Guru-IN`) and falls back to Gemini (`gemini-3.5-flash-lite`).
- **Profile and memory**: Structured rules (`diet`, `allergies`, `veg_days`, `spice`, `budget`, saved addresses) live on the user record. Stated preferences (up to 20 taste notes) are stored separately and can be added or deleted individually or cleared at once.
- **Payments and clock-driven order status**: Supports **online payment** via Dodo Payments hosted checkout (one pay-what-you-want INR product whose amount is set server-side) and **cash on delivery (COD)**. Unpaid orders sync directly with Dodo on read (rate-limited to every 3 seconds per order) so confirmation works even without webhooks, and `POST /api/webhooks/dodo` provides a verified webhook path. Order stages progress by clock time rather than background workers.
- **Optional authentication**: Guests work out of the box via `X-Guest-Id`. Setting `AUTH_REQUIRED=1` requires Supabase email + 6-digit OTP sign-in (`Authorization: Bearer <token>`) before payment, migrating the guest's cart and thread into the signed-in account.
- **Landing page, app modes, and component playground**:
  - `/` serves the marketing landing page with an interactive overview and architecture diagram.
  - `/?app=1` (or `/app`) opens the live app when `VITE_API_URL` is configured, or the offline demo with a Dev panel (`?dev` in production builds, `/?stage=<id>` to jump to a scenario) when `VITE_API_URL` is empty.
  - `/playground` displays the UI design tokens and component library.

## How a Turn Works

Each turn in `backend/agent/loop.py` starts fresh from the database with no cross-turn model chaining:

1. Loads the fixed rules (`backend/agent/prompt.py`), current context (time, location, rules, taste notes, cart, orders, missing details), and the last 14 thread entries (including app events like cart updates and payments).
2. Streams plain-text acknowledgement before running tools, emitting live step labels and results as tools execute (up to 5 rounds).
3. Ends with a single `reply` call containing `say` text and one `show` card. Unknown IDs or empty-cart checkouts are rejected and sent back to the model to fix before reaching the client.
4. Persists the turn on the server thread (`backend/agent/thread.py`) keyed by `turn_id` so retried requests replay the saved response instead of running twice. Each turn sends a heartbeat every 10 seconds and logs usage/timing in `AgentRun`.

**Agent tools** (`backend/agent/tools.py`): `search_food`, `find_restaurants`, `get_menu`, `get_history`, `update_cart`, `save_profile`, `set_location`, `remember`, `order_status`, `reply`.

## Tech Stack

- **Backend**: Django 6.1 (ASGI via Uvicorn), PostgreSQL (`psycopg` 3) with `pgvector` and `pg_trgm`, `django-cors-headers`, `httpx`
- **AI & Voice**: Google GenAI SDK (`gemini-3.5-flash-lite` for chat and transcription fallback, `gemini-embedding-001` at 512 dimensions for search), Google Cloud Speech-to-Text v1
- **Payments & Auth**: Dodo Payments (`dodopayments` SDK), Supabase (PostgreSQL host + optional email OTP auth)
- **Frontend**: React 19, TypeScript, Vite 8, Tailwind CSS 4, Motion 14, Phosphor Icons, `@supabase/supabase-js`, Vitest, Oxlint
- **Deployment Config**: Docker (`backend/Dockerfile` for Cloud Run / Uvicorn with 2 workers) and Vercel SPA rewrite (`frontend/vercel.json`)

## Repository Structure

```text
.
├── backend/
│   ├── accounts/          # Guests, Supabase auth middleware, onboarding, addresses, taste notes
│   ├── agent/             # Turn loop, SSE chat view, prompt, tools, thread, Today home, voice STT
│   ├── catalog/           # Areas, kitchens, dishes, offers, seed command, embeddings, hybrid search
│   ├── hunch/             # Django settings, ASGI entrypoint, root API routing
│   ├── orders/            # Cart, checkout, order lifecycle, Dodo Payments sync & webhook
│   ├── scripts/talk.py    # CLI helper to run live agent turns from the terminal
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── public/            # Favicon and architecture diagram asset
│   ├── scripts/           # Optional script to download dish photos locally
│   ├── src/
│   │   ├── chat/          # Demo conversation state hook
│   │   ├── components/    # UI primitives, chat cards, Hunch orb/canvas, landing & layout components
│   │   ├── data/          # Offline demo kitchens, dishes, scenarios, photos manifest
│   │   ├── design/        # Palette, sky, and motion tokens
│   │   ├── dev/           # Dev panel for demo scenarios
│   │   ├── domain/        # Offline demo rules, ranking, copy, and unit tests
│   │   ├── landing/       # Landing page sections and motion helpers
│   │   ├── lib/           # Voice input, audio recorder, feedback, class helpers, tests
│   │   ├── live/          # Live API client, SSE hook, onboarding, live home screen
│   │   └── pages/         # Landing, Home (demo), Playground
│   ├── package.json
│   └── vercel.json
├── docs/                  # Design specs, design language HTML, and architecture diagram
└── gemini_cli.py          # Standalone interactive CLI snippet for Gemini Interactions API
```

## Local Setup

### Backend

Requires Python 3.13+ and PostgreSQL with `pgvector` and `pg_trgm` enabled (or a Supabase project).

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Fill DATABASE_URL, GEMINI_API_KEY, and DODO_PAYMENTS_API_KEY (and DODO_PRODUCT_ID)
python manage.py migrate
python manage.py seed --embed   # Seeds 14 areas, 34 kitchens, 357 dishes, ~1,600 reviews, 71 offers
uvicorn hunch.asgi:application --port 8000
```

### Frontend

Requires Node.js and npm.

```bash
cd frontend
npm install
cp .env.example .env.local
# Set VITE_API_URL=http://localhost:8000/api for live mode, or leave empty for offline demo mode
npm run dev
```

Open `http://localhost:5173` for the landing page, `http://localhost:5173/?app=1` for the app, or `http://localhost:5173/playground` for the component library.

## Environment Variables

### Backend (`backend/.env`)

| Variable | Purpose |
| --- | --- |
| `DEBUG` | `1` for local development, `0` in production |
| `DJANGO_SECRET_KEY` | Django secret key |
| `ALLOWED_HOSTS` | Comma-separated allowed hostnames |
| `CORS_ORIGINS` | Comma-separated allowed browser origins |
| `DATABASE_URL` | PostgreSQL connection URL (Supabase pooler ports automatically use transaction mode `6543`) |
| `GEMINI_API_KEY` | Google Gemini API key (`GOOGLE_API_KEY` is also accepted) |
| `GEMINI_MODEL` | Chat model (default: `gemini-3.5-flash-lite`) |
| `GEMINI_EMBED_MODEL` | Embedding model (default: `gemini-embedding-001`) |
| `GEMINI_TRANSCRIBE_MODEL` | Audio transcription fallback model (default: `gemini-3.5-flash-lite`) |
| `DODO_PAYMENTS_API_KEY` | Dodo Payments API key |
| `DODO_ENV` | Dodo environment (default: `test_mode`) |
| `DODO_PRODUCT_ID` | Pay-what-you-want INR product ID used for checkout sessions |
| `DODO_WEBHOOK_SECRET` | Secret used to verify `POST /api/webhooks/dodo` |
| `FRONTEND_URL` | Base URL for Dodo checkout return links (`/?app=1&order=<id>`) |
| `SUPABASE_URL` | Supabase project URL (used when verifying OTP tokens) |
| `SUPABASE_ANON_KEY` | Supabase publishable key |
| `AUTH_REQUIRED` | `1` to require Supabase email-OTP sign-in before payment (`0` default) |
| `DEV_AUTH` | `1` to allow `X-Dev-Email` sign-in bypass when `DEBUG=1` (always off when `DEBUG=0`) |

### Frontend (`frontend/.env.local`)

| Variable | Purpose |
| --- | --- |
| `VITE_API_URL` | Backend API base URL (e.g. `http://localhost:8000/api`); leave empty for offline demo mode |
| `VITE_SUPABASE_URL` | Supabase project URL for email-OTP sign-in |
| `VITE_SUPABASE_ANON_KEY` | Supabase publishable key |

## API Endpoints

All endpoints are mounted under `/api/`. Authenticated endpoints accept `X-Guest-Id` or `Authorization: Bearer <supabase-token>` (plus `X-Dev-Email` when `DEBUG=1` and `DEV_AUTH=1`).

| Area | Endpoint | Method(s) | Purpose |
| --- | --- | --- | --- |
| Agent | `/api/chat` | `POST` | Stream one agent turn over SSE (supports `turn_id` idempotency) |
| Agent | `/api/home` | `GET` | Today card, greeting, prompts, pick, cart, and active order |
| Agent | `/api/conversation/reset` | `POST` | Reset the current conversation thread |
| Agent | `/api/voice/transcribe` | `POST` | Transcribe uploaded audio (Google Cloud STT with Gemini fallback) |
| Catalog | `/api/search` | `GET` | Direct hybrid search for kitchens and dishes (`?q=`) |
| Catalog | `/api/restaurants/<slug>` | `GET` | Full filtered menu for a kitchen |
| Accounts | `/api/me` | `GET`, `PATCH` | Read or update user profile and preferences |
| Accounts | `/api/onboarding` | `POST` | Complete onboarding without calling the LLM |
| Accounts | `/api/areas` | `GET` | List delivery areas |
| Accounts | `/api/addresses` | `POST` | Add a saved delivery address |
| Accounts | `/api/addresses/<id>` | `DELETE` | Delete a saved address |
| Accounts | `/api/notes` | `POST` | Add a taste note |
| Accounts | `/api/notes/<id>` | `DELETE` | Delete a taste note |
| Accounts | `/api/notes/forget` | `POST` | Clear all taste notes |
| Orders | `/api/cart` | `GET`, `POST` | Read cart, set/add dish quantities, or clear cart |
| Orders | `/api/checkout` | `POST` | Create/prepare checkout card from the cart (`online` or `cod`) |
| Orders | `/api/orders/<uuid>` | `GET` | Read order details (syncs unpaid online orders with Dodo) |
| Orders | `/api/orders/<uuid>/pay` | `POST` | Start/reuse Dodo checkout session, or place a COD order |
| Orders | `/api/orders/<uuid>/cancel` | `POST` | Cancel an eligible order |
| Orders | `/api/orders/<uuid>/rate` | `POST` | Rate a delivered order |
| Orders | `/api/webhooks/dodo` | `POST` | Verified Dodo Payments webhook handler |

## Tests and Scripts

```bash
# Backend unit tests (rules, cart, offers, payment sync, live cards, scripted agent turn loop — no API tokens used)
cd backend && python manage.py test orders agent

# Backend live conversation CLI (uses live Gemini API tokens)
cd backend && python scripts/talk.py --guest g1 --setup "Ved,phg-gt-road" "spicy momos under 150"

# Frontend tests, typecheck, lint, and build
cd frontend
npm test
npm run typecheck
npm run lint
npm run build
```

## Notes

- **Database**: Production uses Supabase (`ap-south-1`) with Row-Level Security enabled; Django connects directly using its database role.
- **Deployment**: `backend/Dockerfile` runs `uvicorn hunch.asgi:application` for Cloud Run (`asia-south1`). `frontend/vercel.json` configures SPA rewrites for Vercel.
- **Further Docs**: See [backend/README.md](backend/README.md), [frontend/README.md](frontend/README.md), [docs/design/HOME_SPEC.md](docs/design/HOME_SPEC.md), and [docs/design/HUNCH_DESIGN.md](docs/design/HUNCH_DESIGN.md).
