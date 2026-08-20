# DataAgent Pro — Autonomous Data Analyst

A chat-based data analysis tool. Upload a CSV, ask questions in plain English ("show top 7 customers by sales"), and a team of AI agents plans, writes, runs, and validates code to answer you — with charts and a written report — instead of a single LLM call guessing the answer.

## Why this exists

Most "AI + your data" tools ask an LLM to write SQL/Python and trust the output blindly. This ject doesn't trust the LLM to also do the math:

- The LLM only **writes** the query.
- A deterministic engine (**DuckDB** / **Pandas**) actually **executes** it.
- A separate **validation** step checks whether the result really answers the question before it's shown to the user.
- If something's wrong, the system automatically **retries with feedback** about what went wrong, up to a hard retry limit, then degrades gracefully into a report explaining what failed.

## Architecture

**Stack:** React + TypeScript (frontend) · FastAPI (backend) · LangGraph (agent orchestration) · DuckDB (in-memory analytical DB) · PostgreSQL (conversation state) · Plotly (charts) · optional MCP (Model Context Protocol) tool layer.

### Agent workflow (LangGraph state machine)

| Node | Role |
|---|---|
| **Supervisor** | Central router. Uses deterministic keyword routing for obvious cases ("top", "group by" → SQL) and LLM-based routing for ambiguous/follow-up questions. Also resolves follow-ups like "show only the top 5" into standalone questions. |
| **Schema Profiler** | Runs once per dataset; inspects columns/types/samples for downstream agents. |
| **Planner** | LLM call that turns question + schema into a structured plan (steps, SQL vs Python, expected output type). Biased toward SQL over Python since DuckDB is faster/safer for filtering and aggregation. |
| **Code Generator → Sandbox Executor** | Generates SQL/Python from the plan and executes it. SQL runs directly in DuckDB. Python runs in an isolated subprocess with a stripped environment, a timeout, and an AST-based static analyzer that whitelists safe modules and blocks `eval`/`exec`/`__import__`. |
| **Validator** | Deterministic checks first (empty result, missing columns), then an LLM semantic check (correct aggregation, correct sort direction, no duplicate-join artifacts, actually answers the question). |
| **Reflection** | On failure, routes back to planner (logic redesign) or code generator (syntax fix), carrying failure context forward. After the retry limit, degrades gracefully to a report instead of crashing. |
| **Visualization Generator/Executor/Reflection** | Same generate → execute → validate/retry pattern, for producing a Plotly chart. |
| **Report Agent** | Final LLM step — writes a narrative/executive summary around already-computed, grounded numbers. It explains the result, it doesn't invent it. |

Conversation state, retry history, generated code, and results persist via LangGraph's **Postgres checkpointer** — this is how follow-up questions work without re-uploading the dataset.

### API surface (FastAPI, `backend/main.py`)

| Endpoint | Purpose |
|---|---|
| `POST /upload` | CSV ingestion — normalizes encoding, registers in DuckDB, creates a Postgres session record |
| `POST /analyze` | Runs the LangGraph workflow for a question |
| `GET /execution/{session_id}/trace` | Pipeline step-by-step trace for a session |
| `GET /history/{session_id}` | Past queries/analyses for a session |
| `GET /report/{execution_id}/pdf` | Download a generated PDF report |
| `GET /metrics` | Dashboard execution metrics (latency, retry rate, success rate) |

## Known limitations

- **CSV-only input.** `.xlsx` and other formats are rejected at upload (`Only CSV files are accepted`). Converting to CSV first is the workaround; adding native `.xlsx` support (via `pandas.read_excel`) is a natural next feature.
- Python sandboxing uses subprocess isolation rather than full containers.
- MCP communication is local stdio only, not networked.
- Broad, open-ended questions (e.g. "tell me about X column") can occasionally produce SQL that mixes aggregates and raw columns without a `GROUP BY`, tripping the SQL quality validator. More specific questions ("what is the average of X", "show summary statistics for X") work reliably.

## Setup

### 1. Start PostgreSQL

```
docker-compose up -d
```

This spins up a `postgres:16-alpine` container. **If port 5432 is already in use on your machine** (common if you have a native Postgres install from another tool), remap it in `docker-compose.yml`:

```yaml
ports:
  - "5433:5432"
```

and match the port in `.env`'s `DATABASE_URL` accordingly. Check what's bound to a port on Windows with `netstat -ano | findstr :5432`.

If you ever see `password authentication failed` after changing credentials, the Postgres data volume was likely initialized earlier with different credentials — Postgres only applies `POSTGRES_PASSWORD` on first init. Reset with:

```
docker-compose down -v
docker-compose up -d
```

### 2. Configure `.env`

Copy `.env.example` to `.env` in the repo root and fill in:

```
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/autonomous_data_analyst
GROQ_API_KEY=your_key_here
GOOGLE_API_KEY=your_key_here
GEMINI_FALLBACK_MODEL=gemini-2.5-flash
```

- Get a free Groq key at [console.groq.com](https://console.groq.com/keys)
- Get a free Gemini key at [aistudio.google.com/apikey](https://aistudio.google.com/apikey) — the key should start with `AIza`

**Model names drift over time as providers deprecate old ones.** If you get `model_not_found` (404) errors, check the current valid model list for your provider — as of this setup, Groq required the fully namespaced ID `openai/gpt-oss-120b` rather than a bare model name.

### 3. Install backend dependencies

From the **repo root** (not `backend/`):

```
pip install -r requirements.txt
```

### 4. Run the backend

From the **repo root** (imports use `backend.main:app`, so running from inside `backend/` will fail with `ModuleNotFoundError: No module named 'backend'`):

```
uvicorn backend.main:app --reload
```

### 5. Run the frontend

```
cd frontend
npm install
npm run dev
```

Open the printed local URL (typically `http://localhost:5173`), upload a CSV, and ask a question.

## Tech notes for future me

- Deterministic routing keywords live in `backend/agents/nodes/supervisor.py` — a good, low-risk place to add a new capability trigger.
- SQL correctness rules (e.g. GROUP BY enforcement) live in `backend/services/sql/sql_quality_validator.py`.
- Python sandbox safety rules live in `backend/services/python/python_quality_validator.py`.
- PDF report generation is in `backend/services/pdf_generator.py`.
