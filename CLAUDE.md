# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Fork context — read this first

This is **not** vanilla Open WebUI. It is the `paulhare93/open-webui` fork maintained for **chat.angrale.org**. The canonical branch is **`angrale-patches`** — a stable accumulator of patches upstream doesn't have (or rejected), currently rebased on upstream v0.9.6.

**`ANGRALE_PATCHES.md` is the authoritative fork document.** Before touching `backend/open_webui/utils/middleware.py` or `backend/open_webui/utils/mcp/client.py`, read it — those files carry the fork's patch stack (MCP tool calls in non-streaming mode, per-model toolIds resolution, MCPClient.disconnect fix). Every new fork-specific fix must be added there with: what it does, why, upstream ref, and a sunset condition. Fixes go into this branch as commits, never as runtime overrides on the VPS.

Build/deploy: pushing to `angrale-patches` triggers GHA `docker.yaml` (amd64-only `main` variant for this fork) → GHCR image → digest pinned in `angrale-knowledge-base/vps/docker-compose.yml`. The rebase-to-newer-upstream procedure is documented in ANGRALE_PATCHES.md.

## Commands

Backend dev server (Python 3.11–3.12, deps from `backend/requirements.txt`, `uv pip install` preferred):

```bash
cd backend && ./dev.sh        # uvicorn --reload on :8080, CORS open for :5173
```

Frontend dev server (Node 22; first run downloads Pyodide packages into static/pyodide/):

```bash
npm install --force           # --force needed (peer-dep conflicts)
npm run dev                   # vite dev on :5173, talks to backend on :8080
npm run build                 # production SPA build into build/
```

Lint / format / type-check:

```bash
npm run lint                  # eslint --fix + svelte-check + pylint backend/
npm run check                 # svelte-check only (type errors)
npm run format                # prettier (frontend + md/json)
npm run format:backend        # ruff format (line-length 120, single quotes)
```

Tests: `npm run test:frontend` runs vitest, but the repo currently contains **no test files** (it passes via `--passWithNoTests`). There is no backend pytest suite. Fork patches are verified by E2E checks described in ANGRALE_PATCHES.md (MCP tool dispatch, web search citations) plus `python -m py_compile` on changed files.

i18n: after adding `i18n.t('...')` strings, run `npm run i18n:parse` to regenerate `src/lib/i18n/locales/*/translation.json`. CI (`frontend.yaml`) fails if `npm run format` or `i18n:parse` would produce a diff — run both before committing frontend changes.

## Architecture

Two tiers in one repo: a **SvelteKit SPA** (`src/`, adapter-static, output in `build/`) and a **FastAPI backend** (`backend/open_webui/`). In production a single container serves both — the backend mounts the built SPA as static files. In dev they run as two processes communicating cross-origin (REST under `/api/v1/*`, Socket.IO under `/ws/socket.io`).

### Backend (`backend/open_webui/`)

- `main.py` — app assembly: lifespan (Redis, background workers, migrations), middleware stack, ~30 routers mounted under `/api/v1/*` plus `/ollama` and `/openai` proxy routers.
- `routers/` — HTTP endpoints per domain (chats, retrieval, tools, images, audio, …). Each file exposes a module-level `APIRouter`.
- `models/` — per domain: SQLAlchemy table class + Pydantic API model + query methods in one file (e.g. `class Chat(Base)` + `class ChatModel(BaseModel)`).
- `utils/middleware.py` — **the chat completion pipeline and the fork's main patch surface** (~5400 lines). `process_chat_payload()` is the inlet phase: filters → feature handlers (memory, web search, image gen, code interpreter) → tool/MCP resolution → RAG file context. `process_chat_response()` is the outlet phase with separate streaming and non-streaming handlers — the fork patches tool-call execution into the non-streaming handler. `utils/chat.py:generate_chat_completion()` dispatches between them to the provider endpoints.
- `utils/mcp/` — MCP client integration (also fork-patched).
- `retrieval/` — RAG: document loaders, vector DB adapters (Chroma, pgvector, Qdrant, …), embedding/reranking models.
- `socket/main.py` — Socket.IO server: real-time chat events, Yjs collaboration, session pool; Redis manager for multi-instance.
- Config is two-layered: `env.py` parses environment variables; `config.py` defines thousands of `PersistentConfig` values that live as a single JSON blob in the DB `config` table and can be changed at runtime from the admin UI. Env var sets the default; the DB value wins after first persist.
- DB: `internal/db.py` (SQLAlchemy session); Alembic migrations in `migrations/versions/`, applied automatically on startup.

### Frontend (`src/`)

- Svelte 5 is installed but the codebase uses **legacy stores syntax** (`writable`, `$store`, `export let`), not runes — match that style.
- `src/lib/apis/<domain>/index.ts` — fetch-based API clients, one module per backend router, Bearer token from `localStorage.token`. SSE stream parsing lives in `src/lib/apis/streaming/`.
- `src/lib/stores/index.ts` — all global state as writable stores (user, models, settings, socket, UI toggles).
- `src/lib/components/` — `chat/` (core UI; `Chat.svelte` orchestrates message flow and history as `{messages: {id: msg}, currentId}`), `common/` (reusable widgets), `admin/`, `icons/`.
- `src/routes/+layout.svelte` — root bootstrap: auth, Socket.IO connection, i18n, Pyodide worker.
- i18n is i18next; get the instance via `getContext('i18n')`, strings live in `src/lib/i18n/locales/`.
- `npm run dev`/`build` first run `scripts/prepare-pyodide.js`, which downloads Pyodide + Python wheels into `static/pyodide/` for the in-browser code interpreter — slow first run is expected, don't interrupt it.

### Packaging

`pyproject.toml` (hatchling) builds the `open-webui` PyPI package; `hatch_build.py` runs the npm build during wheel creation. The `open-webui serve` CLI entry point starts uvicorn. The `Dockerfile` is a two-stage build: node:22 builds the SPA, python:3.11-slim runs the backend with the SPA copied in.
