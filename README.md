# Job Board with AI Candidate Matching

A job board app with two types of users:

- **Company Admins** post jobs, review applications, and move candidates through
  a hiring pipeline (Applied → Shortlisted / Rejected).
- **Candidates** build a profile, browse/filter jobs, apply, and can type a
  plain-English description of the job they want to get a ranked list of
  matching jobs with a score and an explanation for each match.

Built with FastAPI (Python) on the backend and React + TypeScript on the frontend.

## Tech stack

- **Backend:** FastAPI, SQLAlchemy 2.0, Alembic (migrations), SQLite, PyJWT for auth
- **Frontend:** React, TypeScript, Vite, Tailwind CSS, TanStack Query, React Hook Form
- **AI matching:** calls OpenRouter's free LLM tier to parse the search query. If no
  API key is set, it falls back to a simple keyword matcher instead — the app still
  works either way.

## Project structure

```
backend/
  app/
    api/        route handlers
    core/       config, database, auth/security
    matching/   the matching logic (intent parsing, scoring, explanations)
    models/     database tables (SQLAlchemy)
    schemas/    request/response validation (Pydantic)
    services/   business logic used by the routes
  alembic/      database migrations
  scripts/seed.py   fills the database with demo data
  tests/        pytest tests
frontend/
  src/
    components/ reusable UI pieces (buttons, cards, form fields)
    hooks/      data-fetching hooks (TanStack Query)
    lib/        API client + auth context
    pages/      one file per screen, split into candidate/ and admin/
    types/      shared TypeScript types
```

## How matching works

1. The candidate types something like "senior python backend role in Berlin".
2. `extract_intent()` turns that into structured data (role, skills, experience,
   location). This uses an LLM if `OPENROUTER_API_KEY` is set, otherwise a basic
   keyword extractor.
3. `score_job()` scores every open job against that intent + the candidate's saved
   profile, using a simple weighted formula (skills 40%, role 20%, domain 15%,
   experience 10%, location 10%, employment type 5%).
4. Jobs scoring 70+ are "Strong" matches, 50-69 "Good", 30-49 "Fair". Anything below
   30 is not shown as a real match.
5. The explanation text is generated directly from the score breakdown (e.g. "matches
   4 of 6 required skills"), not by an LLM — so it can't say anything that isn't true.

## Data model (short version)

- **User** — email, password, role (admin or candidate)
- **CandidateProfile** — skills, education, projects, preferred location/role
- **Job** — belongs to an admin, has required skills/level/location/status
- **Application** — links a job + candidate, stores a snapshot of the profile at
  the time of applying, one application per candidate per job

## Known limitations

- Auth is basic JWT with no refresh tokens, password reset, or email verification.
- Skill matching is keyword-based (e.g. "JS" won't match "JavaScript" unless both
  words are used).
- No salary field.

---

## Setup

### What you need installed

- Python 3.11+
- Node.js 20+ and npm

No Docker or external database needed — it uses SQLite, which is just a local file.

### 1. Backend

```bash
cd backend
python -m venv .venv
```

Activate it:
```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1
# Mac/Linux
source .venv/bin/activate
```

Install dependencies:
```bash
pip install -e ".[dev]"
```

**Set up your environment file** (this is the part you need to fill in yourself):
```bash
cp .env.example .env      # Mac/Linux
copy .env.example .env    # Windows
```

Then open `backend/.env` and fill in:

| Variable | Required? | What to put |
|---|---|---|
| `JWT_SECRET` | **Yes** | Any long random string, e.g. run `python -c "import secrets; print(secrets.token_hex(32))"` and paste the output |
| `OPENROUTER_API_KEY` | No | Leave blank to use the fallback keyword matcher. Or get a free key at https://openrouter.ai/keys if you want real LLM-based matching |

Everything else in `.env.example` already has a working default — leave it as is.

Create the database:
```bash
alembic upgrade head
```

Add demo data (companies, jobs, candidates, applications):
```bash
python -m scripts.seed
```

Start the backend:
```bash
uvicorn app.main:app --reload --port 8000
```

Check it worked: open http://localhost:8000/docs — you should see the API docs.

### 2. Frontend

Open a second terminal:
```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173 in your browser. No `.env` file is needed for the
frontend — it automatically talks to the backend on `localhost:8000`.

**If `npm run build` fails with "Cannot find native binding"**: this is a known
npm bug with optional dependencies on Windows (npm/cli#4828), not a problem with
this project. Fix it with:
```bash
rm -rf node_modules package-lock.json
npm install
```
If that doesn't fix it, your Node version is likely below 20.19 (check with
`node -v`) — either upgrade Node, or run `npm install @rolldown/binding-win32-x64-msvc`
(Windows) to pull in the missing piece directly.

### Demo login accounts

After running the seed script, you can log in with:

| Role | Email | Password |
|---|---|---|
| Admin | `admin@acmehealth.com` | `password123` |
| Admin | `admin@finflow.com` | `password123` |
| Candidate | `jordan.lee@example.com` | `password123` |
| Candidate | `mei.chen@example.com` | `password123` |

Or click "Register" in the app to create your own account.

### Running the tests

```bash
cd backend
pytest -q
```
