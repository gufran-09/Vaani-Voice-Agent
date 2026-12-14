# Vaani Voice Agent

A Next.js App Router application for AI-powered voice and text ordering, live kitchen operations, and telephony webhook handling for cafes and hospitality venues.

---

## 1. Project Overview

Vaani Voice Agent enables guests to place food and beverage orders through a browser voice/chat interface or a Twilio/SIP-compatible phone webhook, while kitchen and cafe staff manage incoming tickets and menu stock in real time.

The system combines:
- **Frontend & BFF**: Next.js 13 (`13.5.1`) App Router with React 18, Tailwind CSS, Radix UI primitives, Framer Motion, and Three.js.
- **Database**: PostgreSQL (configured for Amazon RDS via `pg`) storing organizations, properties, menus, orders, calls, notifications, and audit logs.
- **AI & Speech Pipeline**:
  - **STT**: Local Python `faster-whisper` microservice (`scripts/whisper_service.py`) proxied through `POST /api/agent/transcribe`, with client-hint fallback when offline.
  - **LLM & Tool Calling**: Local Ollama (`lib/agent/ollama.ts`, default `qwen3.5:4b-q4_K_M`) with optional Amazon Bedrock fallback (`lib/agent/bedrock.ts`, default `amazon.nova-pro-v1:0` when `USE_BEDROCK=true`).
  - **TTS**: Optional local TTS proxy (`LOCAL_TTS_URL`) via `POST /api/agent/synthesize`, falling back to the browser `window.speechSynthesis` API (`lib/agent/tts.ts`).
- **Authentication**: Amazon Cognito (`USER_PASSWORD_AUTH`) with HMAC-SHA256 JWT `httpOnly` cookies (`lib/jwt.ts`, `lib/server-auth.ts`) and a PostgreSQL/local fallback in `app/api/auth/route.ts`.

---

## 2. Key Features

### Implemented
- **Landing Experience & Interactive Voice Demo**: Scroll-driven cup storytelling (`components/landing/cinematic-cup-experience.tsx`), ambient Three.js canvas (`components/landing/floating-food-canvas.tsx`), and an interactive voice ordering modal (`components/landing/cafe-call-modal.tsx`).
- **AI Voice & Chat Order Agent**: Multi-turn ordering (`POST /api/agent/chat`, `lib/agent/orchestrator.ts`, `lib/agent/tools.ts`) with PostgreSQL menu lookup, spoken-alias matching, draft order state, queue-aware prep-time ETA (`lib/agent/prep-time.ts`), and atomic order commits.
- **Speech-to-Text (STT) Proxy**: Audio upload and base64 transcription via `POST /api/agent/transcribe` forwarding to `scripts/whisper_service.py`.
- **Text-to-Speech (TTS) Proxy**: Optional local TTS proxy via `POST /api/agent/synthesize` with automatic browser `window.speechSynthesis` fallback.
- **Live Kitchen Display System (KDS)**: Real-time kitchen ticket board (`/app/live-operations`, `GET/PATCH /api/kitchen/orders`) supporting status progression (`received` -> `preparing` -> `ready` -> `completed`) and stock-out toggling (`POST /api/kitchen/stock-toggle`, `lib/agent/replanner.ts`).
- **Telephony Webhook Gateway**: TwiML-compatible inbound call (`POST /api/telephony/inbound`) and speech turn (`POST /api/telephony/turn`) endpoints.
- **Compatibility Data API**: Centralized database gateway (`POST /api/data`, `lib/api.ts`) enforcing an explicit table allowlist and organization/property membership checks.
- **Hospitality Knowledge Base**: Seven Markdown policy and menu documents in `knowledge/` loaded into compact system prompts by `lib/agent/knowledge.ts`.

### Simulated
- **SMS Notifications**: `MockSmsProvider` (`lib/sms.ts`) validates and normalizes Indian `+91` mobile numbers and persists notification records to the `notifications` table with `status: 'simulated'` and label `'SIMULATED — NOT SENT'`. No external SMS gateway is called.

### Partially Implemented / Static Demo UI
- **Secondary Dashboard Views**: While `/app`, `/app/ai-receptionist`, `/app/live-operations`, `/app/integrations`, and `/app/team` execute live API/database calls, several secondary pages under `app/app/` (`analytics`, `audit-logs`, `calls`, `guest-requests`, `inventory`, `knowledge-base`, `menus`, `orders`, `properties`, `reservations`, `settings`, `subscription`) currently render static or demo UI without `/api/data` queries.
- **Telephony Turn Callback URL**: `app/api/telephony/turn/route.ts` forwards speech turns to `http://localhost:3000/api/agent/chat` (hardcoded localhost target).

---

## 3. Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Framework | Next.js `13.5.1` (App Router), React `18.2.0`, TypeScript `5.2.2` | Full-stack web UI and server-side API routes |
| Styling & UI | Tailwind CSS `3.3.3`, Radix UI, Lucide React, Framer Motion, Three.js | Component primitives, animations, and 3D landing canvas |
| Database | PostgreSQL (`pg` `8.23.1`) | Persistent storage for menus, orders, calls, profiles, and notifications |
| Auth | `@aws-sdk/client-cognito-identity-provider`, `jsonwebtoken`, `bcryptjs` | Cognito authentication and HMAC JWT cookie sessions |
| LLM | Ollama HTTP API (`qwen3.5:4b-q4_K_M`), `@aws-sdk/client-bedrock-runtime` | Conversational ordering and tool execution |
| Speech (STT) | Python Flask + `faster-whisper` (`large-v3-turbo`) | Local speech-to-text transcription microservice |
| Speech (TTS) | Optional `LOCAL_TTS_URL` / Browser `window.speechSynthesis` | Spoken agent responses |
| Deployment | `@netlify/plugin-nextjs` (`netlify.toml`) | Next.js build and Netlify adapter |

---

## 4. System Architecture

```mermaid
flowchart TB
    Browser["Browser UI (Next.js Client)"]
    Twilio["Twilio / SIP Telephony"]

    subgraph NextJS["Next.js App Router (Node.js Runtime)"]
        AuthAPI["/api/auth"]
        DataAPI["/api/data"]
        ChatAPI["/api/agent/chat"]
        TranscribeAPI["/api/agent/transcribe"]
        SynthesizeAPI["/api/agent/synthesize"]
        KitchenAPI["/api/kitchen/orders & stock-toggle"]
        TelephonyAPI["/api/telephony/inbound & turn"]
    end

    subgraph LocalServices["Local AI Services (Optional / Dev)"]
        Whisper["Whisper STT Service (scripts/whisper_service.py :5001)"]
        Ollama["Ollama LLM (:11434)"]
        LocalTTS["Local TTS Engine (LOCAL_TTS_URL)"]
    end

    subgraph AWS["AWS Services"]
        RDS[("Amazon RDS PostgreSQL")]
        Cognito["Amazon Cognito"]
        Bedrock["Amazon Bedrock (Optional)"]
    end

    Browser --> AuthAPI & DataAPI & ChatAPI & TranscribeAPI & SynthesizeAPI & KitchenAPI
    Twilio --> TelephonyAPI
    TelephonyAPI --> ChatAPI

    AuthAPI --> Cognito & RDS
    DataAPI --> RDS
    KitchenAPI --> RDS
    ChatAPI --> RDS
    ChatAPI --> Ollama
    ChatAPI -. "if USE_BEDROCK=true" .-> Bedrock
    TranscribeAPI --> Whisper
    SynthesizeAPI -. "if LOCAL_TTS_URL set" .-> LocalTTS
```

### Data Flow Summary
1. **Browser -> Backend**: Client components never connect directly to PostgreSQL. `lib/api.ts` translates query-builder calls into `POST /api/data` and `POST /api/auth` requests.
2. **Voice Turn**: The browser records audio -> `POST /api/agent/transcribe` -> `scripts/whisper_service.py` returns text -> `POST /api/agent/chat` queries PostgreSQL menu items, invokes Ollama (or Bedrock), updates draft/confirmed orders in PostgreSQL, queues a simulated SMS in `notifications`, and returns the spoken reply -> `lib/agent/tts.ts` speaks the reply.
3. **Kitchen Operations**: `/app/live-operations` polls `/api/kitchen/orders` for active tickets (`received`, `preparing`, `ready`, `confirmed`) and updates statuses or triggers stock-out replanning via `/api/kitchen/stock-toggle`.

---

## 5. Project Directory Structure

```text
Vaani-Voice-Agent/
├── app/
│   ├── api/
│   │   ├── agent/
│   │   │   ├── chat/route.ts          # Primary AI ordering & tool-execution endpoint
│   │   │   ├── synthesize/route.ts    # Optional local TTS proxy / browser fallback status
│   │   │   └── transcribe/route.ts    # Audio upload proxy to local Whisper service
│   │   ├── auth/route.ts              # Cognito + JWT cookie authentication handler
│   │   ├── data/route.ts              # Allowlisted PostgreSQL CRUD API for client queries
│   │   ├── kitchen/
│   │   │   ├── orders/route.ts        # Active KDS order listing & status updates
│   │   │   └── stock-toggle/route.ts  # Menu availability toggle & open-order replanner
│   │   └── telephony/
│   │       ├── inbound/route.ts       # Twilio/SIP inbound TwiML greeting webhook
│   │       └── turn/route.ts          # Twilio/SIP speech gather turn handler
│   ├── app/                           # Authenticated workspace routes (KDS, AI Receptionist, etc.)
│   ├── contact/, onboarding/, pricing/, sign-in/, sign-up/
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx                       # Public landing page
├── components/
│   ├── landing/                       # Landing page sections, Three.js canvas, CafeCallModal
│   ├── ui/                            # Radix-based UI primitives
│   ├── app-provider.tsx               # Organization/property workspace context
│   ├── app-sidebar.tsx / app-topbar.tsx
│   ├── auth-provider.tsx              # Client auth session context
│   └── voice-call-modal.tsx           # In-app voice testing modal
├── db/
│   ├── schema.sql                     # PostgreSQL schema (18 tables + indexes)
│   └── seed-cafe.sql                  # SQL seed for cafe categories & 28 menu items
├── docs/
│   └── rds-cognito.md                 # RDS PostgreSQL & Cognito setup notes
├── knowledge/                         # 7 hospitality Markdown docs for agent prompts
├── lib/
│   ├── agent/
│   │   ├── bedrock.ts                 # Amazon Bedrock Converse API wrapper
│   │   ├── knowledge.ts               # Markdown loader for /knowledge prompts
│   │   ├── llm-provider.ts            # Unified Ollama / Bedrock provider abstraction
│   │   ├── ollama.ts                  # Local Ollama /api/chat tool-calling client
│   │   ├── orchestrator.ts            # Multi-turn agent loop & session history
│   │   ├── prep-time.ts               # Station-backlog-aware kitchen ETA calculator
│   │   ├── replanner.ts               # Stock-out detection across open orders
│   │   ├── tools.ts                   # Draft/confirmed order tools & DB queries
│   │   └── tts.ts                     # Client-side TTS helper
│   ├── api.ts                         # Client compatibility wrapper calling /api/data & /api/auth
│   ├── jwt.ts                         # HMAC JWT sign/verify helpers
│   ├── menu-data.ts                   # Static menu fallback/display data
│   ├── server-auth.ts                 # Server cookie & Cognito client helpers
│   ├── server-db.ts                   # PostgreSQL connection pool & transaction helper
│   ├── sms.ts                         # MockSmsProvider & +91 phone validation
│   └── types.ts                       # TypeScript Database table definitions
├── public/images/                     # Cafe assets, cup animation frames, food photos
├── scripts/
│   ├── whisper_service.py             # Flask + faster-whisper local STT server
│   ├── seed-menu.ts                   # TypeScript menu seeder
│   ├── audit-db.ts                    # Database schema/row audit script
│   └── test-*.ts                      # Manual verification scripts (DB, LLM, E2E)
├── .env.example                       # Environment variable template
├── netlify.toml                       # Netlify build & Next.js plugin config
├── next.config.js
├── package.json
└── tsconfig.json
```

---

## 6. Prerequisites

- **Node.js**: v20+ recommended (matches `@types/node` `20.6.2` in `package.json`) and `npm`.
- **PostgreSQL**: PostgreSQL instance or Amazon RDS for PostgreSQL, plus `psql` CLI for schema initialization.
- **Python 3** *(optional, for local STT)*: Python 3.10+ with `faster-whisper`, `flask`, `flask-cors` (CUDA/cuDNN optional; falls back to CPU `int8`).
- **Ollama** *(optional, for local LLM)*: Local Ollama daemon with `qwen3.5:4b-q4_K_M` (or custom `OLLAMA_MODEL`).
- **AWS Account** *(optional)*: Required only if using Amazon Cognito authentication or Amazon Bedrock (`USE_BEDROCK=true`).

---

## 7. Installation and Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd Vaani-Voice-Agent
   ```

2. **Install Node.js dependencies**
   ```bash
   npm install
   ```
   *(Uses `package-lock.json`.)*

3. **Configure environment variables**
   ```bash
   cp .env.example .env.local
   ```
   Edit `.env.local` with your database, auth, and AI configuration (see Section 8).

4. **Initialize the database**
   ```bash
   psql "$DATABASE_URL" -f db/schema.sql
   ```
   Optionally seed the cafe menu (see Section 11).

5. **Optional: Set up local Whisper STT**
   ```bash
   pip install faster-whisper flask flask-cors
   ```

---

## 8. Environment Variables

All environment variables are **server-side only** (no `NEXT_PUBLIC_` variables are used in the codebase).

### Next.js Application Variables

| Variable | Purpose | Required | Example |
|---|---|---|---|
| `DATABASE_URL` | PostgreSQL / Amazon RDS connection string | Yes | `postgresql://vaani_app:change-me@localhost:5432/vaani` |
| `DATABASE_SSL` | Set to `false` to disable SSL for local Postgres; defaults to SSL enabled | No | `false` |
| `VAANI_PROPERTY_ID` | Default property UUID for voice agent and KDS queries | Recommended | `62e1b115-9382-40f8-853a-0a773735d034` |
| `JWT_SECRET` | HMAC secret for signing session JWTs (falls back to hardcoded dev string if unset) | Recommended | `replace-with-strong-random-secret` |
| `AWS_REGION` | AWS region for Cognito and Bedrock availability checks | If using AWS | `us-east-1` |
| `COGNITO_USER_POOL_ID` | Amazon Cognito User Pool ID | If using Cognito | `us-east-1_example` |
| `COGNITO_CLIENT_ID` | Amazon Cognito App Client ID (`USER_PASSWORD_AUTH` enabled) | If using Cognito | `exampleclientid` |
| `AWS_PROFILE` | AWS CLI/SDK credential profile name (referenced in `.env.example`) | No | `default` |
| `OLLAMA_BASE_URL` | Base URL for local Ollama server | No | `http://localhost:11434` |
| `OLLAMA_MODEL` | Ollama model tag for tool-calling and replies | No | `qwen3.5:4b-q4_K_M` |
| `USE_BEDROCK` | Set to `true` to enable Amazon Bedrock fallback when Ollama is offline | No | `false` |
| `BEDROCK_MODEL_ID` | Amazon Bedrock model ID | If `USE_BEDROCK=true` | `amazon.nova-pro-v1:0` |
| `BEDROCK_REGION` | AWS region for Bedrock Runtime client | If `USE_BEDROCK=true` | `us-east-1` |
| `WHISPER_URL` | URL of the local Whisper STT service | No | `http://127.0.0.1:5001` |
| `LOCAL_TTS_URL` | URL of an optional local TTS service (`/synthesize`, `/health`) | No | `http://localhost:5002` |
| `NODE_ENV` | Controls `secure` flag on auth cookies (`production` enables `secure`) | Auto-set | `development` |

### Local Whisper Service Variables (`scripts/whisper_service.py`)

| Variable | Purpose | Required | Example |
|---|---|---|---|
| `WHISPER_MODEL` | `faster-whisper` model name | No | `large-v3-turbo` |
| `WHISPER_DEVICE` | Inference device (`cuda` or `cpu`) | No | `cuda` |
| `WHISPER_COMPUTE_TYPE` | Precision (`float16` for CUDA, `int8` for CPU) | No | `float16` |
| `WHISPER_PORT` | Port for the Flask STT server | No | `5001` |

---

## 9. Running the Application Locally

Start the services in separate terminals:

1. **Next.js Development Server**
   ```bash
   npm run dev
   ```
   Available at `http://localhost:3000`.

2. **Local Whisper STT Service (optional)**
   ```bash
   python scripts/whisper_service.py
   ```
   Runs on `http://127.0.0.1:5001` by default.

3. **Local Ollama Daemon (optional)**
   ```bash
   ollama serve
   ollama pull qwen3.5:4b-q4_K_M
   ```

---

## 10. Build and Production Instructions

```bash
npm run build
npm run start
```

> **Note**: `next.config.js` configures `eslint: { ignoreDuringBuilds: true }` and `images: { unoptimized: true }`. Run `npm run typecheck` and `npm run lint` manually before building.

---

## 11. Database Setup and Migrations

No migration framework (such as Prisma or Drizzle) is used. The schema is managed via raw SQL files in `db/`:

1. **Apply schema** (`18` tables including `organizations`, `properties`, `memberships`, `menu_categories`, `menu_items`, `orders`, `order_items`, `calls`, `notifications`, `audit_logs`, etc.):
   ```bash
   psql "$DATABASE_URL" -f db/schema.sql
   ```
2. **Seed menu data**:
   - Via SQL (`db/seed-cafe.sql`):
     ```bash
     psql "$DATABASE_URL" -f db/seed-cafe.sql
     ```
   - Or via TypeScript (`scripts/seed-menu.ts`, requires `tsx`):
     ```bash
     npx tsx scripts/seed-menu.ts
     ```
3. **Audit database state**:
   ```bash
   npx tsx scripts/audit-db.ts
   ```

---

## 12. API Documentation

| Endpoint | Methods | Purpose |
|---|---|---|
| `/api/auth` | `POST` | Handles `session`, `sign-in`, `sign-up`, and `sign-out` via Cognito / DB fallback and sets `httpOnly` JWT cookies. |
| `/api/data` | `POST` | Executes allowlisted `select`, `insert`, `update`, and `delete` operations on PostgreSQL tables with membership checks. |
| `/api/agent/chat` | `POST` | Processes user transcripts, runs menu lookup / draft order / confirmation tools, and returns AI host replies. |
| `/api/agent/transcribe` | `GET`, `POST` | `GET` checks Whisper health; `POST` forwards `multipart/form-data` or base64 JSON audio (max 10 MB) to `WHISPER_URL/transcribe`. |
| `/api/agent/synthesize` | `GET`, `POST` | Proxies TTS requests to `LOCAL_TTS_URL` if configured, or signals browser `window.speechSynthesis` fallback. |
| `/api/kitchen/orders` | `GET`, `PATCH` | `GET` fetches active orders, notifications, and stock items; `PATCH` transitions order status. |
| `/api/kitchen/stock-toggle` | `POST` | Marks a menu item unavailable/available and returns affected open orders (`lib/agent/replanner.ts`). |
| `/api/telephony/inbound` | `GET`, `POST` | `POST` returns TwiML `<Response>` greeting and `<Gather>` pointing to `/api/telephony/turn`. |
| `/api/telephony/turn` | `POST` | Receives Twilio `SpeechResult`, calls `/api/agent/chat`, and returns TwiML `<Say>` / `<Gather>` / `<Hangup>`. |

---

## 13. Authentication and Authorization

- **Auth Flow (`app/api/auth/route.ts`)**:
  - When `COGNITO_USER_POOL_ID` and `COGNITO_CLIENT_ID` are set, sign-up and sign-in call Amazon Cognito (`SignUpCommand`, `AdminConfirmSignUpCommand`, `InitiateAuthCommand` with `USER_PASSWORD_AUTH`, `GetUserCommand`).
  - If Cognito is unavailable or not configured, sign-in falls back to querying `profiles` by email or creating a local demo user, then issues an HMAC-signed JWT (`lib/jwt.ts`) stored in `vaani_access_token` and `vaani_token` `httpOnly` cookies (7-day expiry).
- **Authorization (`app/api/data/route.ts`)**:
  - Requires a valid JWT cookie or Cognito access token.
  - Restricts queries to an explicit `TABLES` allowlist and validates SQL identifiers with `/^[a-z_][a-z0-9_]*$/`.
  - Validates organization and property `memberships` before allowing inserts.

---

## 14. Testing

There is no automated test runner (e.g., Jest, Vitest, or Playwright) configured in `package.json`. Verification scripts are provided in `scripts/` and can be executed with `npx tsx`:

- `npx tsx scripts/test-member2-llm.ts` — Verifies `/knowledge` Markdown documents and `lib/agent/knowledge.ts` prompt assembly.
- `npx tsx scripts/test-db-tools.ts` — Tests PostgreSQL menu search, draft orders, and tool handlers.
- `npx tsx scripts/test-db-audit.ts` — Verifies table counts, property isolation, and pagination.
- `npx tsx scripts/test-e2e-voice-sms.ts` — Verifies `+91` phone normalization, atomic order commit, and `MockSmsProvider` persistence.
- `npx tsx scripts/test-agent.ts` — End-to-end test against `/api/agent/chat` (requires running dev server).

---

## 15. Code Quality and Linting

Defined in `package.json`:

```bash
npm run lint
npm run typecheck
```

Configuration files: `.eslintrc.json` and `tsconfig.json` (`strict: true`).

---

## 16. Deployment Guide

- **Netlify (`netlify.toml`)**:
  - Build command: `npx next build`
  - Publish directory: `.next`
  - Plugin: `@netlify/plugin-nextjs`
- **AWS Infrastructure (`docs/rds-cognito.md`)**:
  - Provision Amazon RDS for PostgreSQL and an Amazon Cognito User Pool in the same region.
  - Configure all server-side environment variables (`DATABASE_URL`, `DATABASE_SSL=true`, `COGNITO_*`, `JWT_SECRET`, etc.) in the hosting provider's environment settings.
  - Note: Local services (`scripts/whisper_service.py` and Ollama) are not hosted by Netlify. In cloud deployments without `WHISPER_URL` or Ollama reachable, `/api/agent/transcribe` relies on client hints and `/api/agent/chat` requires `USE_BEDROCK=true` (or falls back to its built-in response pools).

---

## 17. Security Considerations

- **Secret Management**: Never commit `.env.local`. Keep `DATABASE_URL`, `JWT_SECRET`, and AWS credentials server-side.
- **JWT Fallback Secret**: `lib/jwt.ts` falls back to a hardcoded development string if `JWT_SECRET` is unset—always set a strong `JWT_SECRET` in deployed environments.
- **Database SSL**: `lib/server-db.ts` enables SSL (`rejectUnauthorized: false`) unless `DATABASE_SSL=false`.
- **Auth Fallback**: `app/api/auth/route.ts` includes a local demo/judge fallback on sign-in when Cognito/DB lookup does not match—review and disable this fallback before exposing the app to untrusted public traffic.
- **Windows DLL Paths in Whisper Script**: `scripts/whisper_service.py` contains machine-specific CUDA/cuDNN path checks (`C:\Users\owais\...`); update or remove these if deploying on another host.

---

## 18. Troubleshooting

- **Whisper STT unreachable**: Ensure `python scripts/whisper_service.py` is running on port `5001` or set `WHISPER_URL`. When offline, `/api/agent/transcribe` returns `503` unless a `hint` is provided.
- **Ollama offline**: Ensure `ollama serve` is running and `OLLAMA_MODEL` is pulled, or set `USE_BEDROCK=true` with valid AWS credentials and `AWS_REGION`.
- **Local PostgreSQL SSL error**: Set `DATABASE_SSL=false` in `.env.local` if your local Postgres server does not support SSL.
- **Telephony turn fails on non-3000 port**: `app/api/telephony/turn/route.ts` calls `http://localhost:3000/api/agent/chat`; ensure the Next.js server is listening on port `3000` or update that route for your deployment host.

---

## 19. Contributing Guidelines

1. Create a feature branch from the default branch.
2. Ensure `npm run typecheck` and `npm run lint` pass before opening a pull request.
3. Do not commit `.env.local`, database dumps, or temporary files from `scratch/`.

---

## 20. License

License is not specified in `package.json` or the repository root *(requires confirmation from the repository owner)*.

---

## 21. Author / Maintainer

Maintainer details are not specified in `package.json` *(requires confirmation from the repository owner)*.
