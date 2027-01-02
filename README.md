# Goapulse

> **Experience the place. Understand the place. Improve the place.**

PlacePulse (shown as **GOA Pulse** in the app) connects tourists, destination authorities and field workers on one platform. Tourists see how busy an area is and find calmer places. Authorities see where to act and send tasks. Field workers complete them and upload evidence. **Goa** is the pilot destination, and the data model supports more.

It is a hackathon prototype. **The Goa data is simulated demo data**, and the pressure-score weights are assumptions that have not been calibrated.

## How it fits together

1. A tourist reports a problem in **Explore**.
2. The authority sees it in **Command**, with a suggested priority and response, and assigns a task.
3. A field worker picks it up in **Field** and uploads completion evidence.
4. The authority verifies the evidence and can compare pressure before and after.

**Intelligence** runs underneath all of these. It is not a separate screen.

## What's in the app

| Area | Route | Who | What it does |
| --- | --- | --- | --- |
| Home | `/` | Everyone | Search, coast map, current conditions and featured places |
| Explore | `/explore` | Everyone | Place directory with filters and calmer alternatives |
| | `/explore/map` | Everyone | Map with places, pressure zones, parking and facilities |
| | `/explore/places/[id]` | Everyone | Details, pressure breakdown, facilities and "Before you go" |
| | `/explore/planner` | Everyone | Trip planner that routes around crowded areas |
| | `/explore/report` | Everyone | Report an issue, with optional location and photo preview |
| | `/explore/trips` | Everyone | Saved places, itineraries and report status |
| Command | `/command` | Authority, admin | Overview, map, incidents, tasks and analytics |
| Field | `/field` | Field worker | Assigned tasks, status updates and evidence |
| Admin | `/admin` | Admin | Manage access, destinations and operations |
| Sign in / up | `/login`, `/signup` | Everyone | New accounts are always tourist accounts |

`/intelligence` redirects to `/command`. An **Ask anything** assistant is available on every page.

## Quick start (local demo mode, no database)

You need Node.js 22.18 or later.

```powershell
git clone https://github.com/coderAJ22/placepulse.git
cd placepulse
npm install
Copy-Item .env.example .env.local
npm run dev
```

Open <http://localhost:3000>. On macOS or Linux use `cp` instead of `Copy-Item`. On Windows you can also double-click `run.bat`.

Leaving the Supabase values in `.env.local` blank switches on **local demo mode**:

- Data is loaded from `supabase/seed.sql` into memory. Crowd readings drift over time so the screens look alive.
- **Everything you change is lost when the server restarts.**
- It works only with `npm run dev`, and only on `localhost`. A production build needs Supabase.

### Demo accounts

No passwords are stored in the repository. To sign in as staff, set your own in `.env.local` (at least 6 characters) and restart the server:

```ini
LOCAL_ADMIN_EMAIL=admin@example.test
LOCAL_ADMIN_PASSWORD=choose-a-password
LOCAL_AUTHORITY_EMAIL=authority@example.test
LOCAL_AUTHORITY_PASSWORD=choose-a-password
LOCAL_FIELD_EMAIL=field@example.test
LOCAL_FIELD_PASSWORD=choose-a-password
LOCAL_TOURIST_EMAIL=tourist@example.test
LOCAL_TOURIST_PASSWORD=choose-a-password
```

Sessions last 2 hours.

### Older Node 22 versions

Below 22.18, set these first (PowerShell):

```powershell
$env:NODE_OPTIONS = "--experimental-require-module"   # for dev and build
$env:NODE_OPTIONS = "--experimental-strip-types"      # for npm test
```

If PowerShell blocks `npm`, use `npm.cmd` and `npx.cmd`.

## Running with Supabase

1. Create a Supabase project.
2. In the SQL Editor, run the files in `supabase/migrations/` in order (`0001`, `0002`, `0003`). They create the tables, row-level security and storage buckets.
3. Run `supabase/seed.sql` to load the Goa demo rows (marked `is_demo = true`).
4. Put the project URL, anon key and service role key in `.env.local`.
5. Create the staff accounts as described in [`supabase/DEMO_ROLES.md`](./supabase/DEMO_ROLES.md).

## Environment variables

| Variable | Needed for |
| --- | --- |
| `NEXT_PUBLIC_APP_URL` | Sign-in redirects |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase mode |
| `SUPABASE_SERVICE_ROLE_KEY` | Server-only Supabase actions |
| `NEXT_PUBLIC_DEFAULT_DESTINATION` | Optional, defaults to `goa` |
| `NEXT_PUBLIC_OSM_TILE_URL` | Optional map tile override |
| `LOCAL_*_EMAIL`, `LOCAL_*_PASSWORD` | Local demo accounts |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Optional Google sign-in (local demo mode, tourists only) |
| `GEMINI_API_KEY` or `AI_PROVIDER_API_KEY` | Optional assistant AI (Gemini) |
| `GROQ_API_KEY` | Optional assistant AI (Groq), used when no Gemini key is set |

Never commit `.env.local` or any real key.

## Intelligence

Pressure scoring, recommendations, incident classification and briefings are all **fixed rules, not AI**, so every number can be explained.

| Signal | Weight |
| --- | --- |
| Visitors compared with recommended capacity | 40% |
| Active incidents, weighted by severity | 25% |
| Degraded or offline facilities | 20% |
| Traffic congestion | 15% |

Bands: low 0-29, moderate 30-49, elevated 50-69, high 70-84, critical 85+. Weather from Open-Meteo is shown beside the score and never changes it.

It also provides calmer alternatives, a 3-hour outlook, a visitor redirect simulator and before/after comparisons. Details and limits are in [`lib/intelligence/README.md`](./lib/intelligence/README.md).

### The assistant

The only part that can use AI, and only for chat. It answers with Gemini or Groq when a key is set, and otherwise with written answers built from the site's data. It also falls back to those if the AI request fails. It refuses requests for confidential information and limits how many questions can be asked.

## API

Routes are under `app/api/`.

| Group | Routes |
| --- | --- |
| Discovery | `destinations`, `places`, `health` |
| Tourist | `reports`, `itineraries` |
| Intelligence | `intelligence/{briefing, zones, overview, pressure, outlook, redirect, recommendations, classify-incident, chat}` |
| Analytics | `analytics/{pressure-trends, interventions}` |
| Operations | `incidents`, `tasks`, `evidence` |
| Accounts | `auth/*`, `admin` |

The response format is described in [`docs/API_CONTRACTS.md`](./docs/API_CONTRACTS.md), which does not list every newer route yet.

## Tech stack

Next.js 15 (App Router), React 19, TypeScript (strict), Tailwind CSS v4, Supabase (PostgreSQL, Auth, Storage), Leaflet with OpenStreetMap, Recharts, Zod, deployable to Vercel.

## Project layout

```text
app/                  Pages and API routes
components/           UI by area: explore, command, field, admin, intelligence, shared
lib/intelligence/     Scoring, recommendations, briefing and assistant
lib/demo/             In-memory local demo mode
lib/supabase/         Database, auth and storage clients
lib/administration/   Admin portal logic and audit log
supabase/             Migrations and demo seed
tests/                Unit tests
types/                Shared TypeScript types
docs/                 Team rules and references
```

## Checks

```bash
npm run typecheck
npm run lint
npm test
npm run build
```

## Team and documentation

Built by four people, one area each: Explore, Intelligence, Command & Field, and Platform.

- [`docs/PROJECT_RULES.md`](./docs/PROJECT_RULES.md): stack, security, naming and git rules
- [`docs/MODULE_OWNERSHIP.md`](./docs/MODULE_OWNERSHIP.md): who owns which files
- [`docs/DATABASE_SCHEMA.md`](./docs/DATABASE_SCHEMA.md): tables and row-level security
- [`docs/DESIGN_SYSTEM.md`](./docs/DESIGN_SYSTEM.md): design tokens and shared components
- [`DEVELOPMENT_STATUS.md`](./DEVELOPMENT_STATUS.md): early progress tracker (not current)
- [`AGENTS.md`](./AGENTS.md): instructions for AI coding agents
