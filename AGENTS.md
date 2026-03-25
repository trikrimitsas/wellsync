# AGENTS.md

Instructions for **Cursor Cloud agents** and other automated assistants working on this repository. Course context and phase deadlines are in `CLAUDE.md`.

## Architecture overview

WellSync is a three-service app:

| Service | Role | Default port |
|---------|------|--------------|
| PostgreSQL + pgvector | `db` | 5432 |
| FastAPI | `backend` | 8000 |
| React + Vite | `frontend` | 5173 |

Code layout: `backend/`, `frontend/`, `migrations/`, `docs/`. See `README.md` for full setup and `CLAUDE.md` for the academic tech stack.

## Starting services

### Cursor Cloud VM (database + local dev processes)

1. **PostgreSQL**: `sudo docker compose up -d db` (repo root). Image: `pgvector/pgvector:pg16`. Credentials match `.env.example` (`wellsync` / `wellsync123`, DB `wellsync`).
2. **Backend**: from repo root, after venv + `pip install -r backend/requirements.txt`:  
   `python3 -m uvicorn backend.main:app --host 0.0.0.0 --port 8000 --reload`
3. **Frontend**: from `frontend/` after `npm install`:  
   `npm run dev`

### Full stack in Docker (optional)

From repo root: `docker compose up --build` — builds and runs `db`, `backend`, and `frontend`. Health: `curl http://localhost:8000/health`.

## First-time setup checklist

1. Copy `.env` from `.env.example` and adjust if needed (`DATABASE_URL` must point at the running DB).
2. Initialize schema: `python3 -m backend.create_tables`
3. Enable pgvector + `knowledge_chunks` (when RAG is needed):  
   `psql $DATABASE_URL -f migrations/add_knowledge_chunks.sql`
4. Ingest corpus (optional): `python3 -m backend.knowledge.ingest`

## Gotchas

- **Docker daemon**: On the Cloud VM, start manually if needed: `sudo dockerd &>/tmp/dockerd.log &` — wait ~3s before `docker` / `docker compose`.
- **Docker-in-Docker**: `fuse-overlayfs` storage driver and `iptables-legacy`; config at `/etc/docker/daemon.json`.
- **Python**: Use `python3`, not `python`. User installs may land in `~/.local/bin` — ensure `$HOME/.local/bin` is on `PATH`.
- **Vite proxy**: Frontend calls `/api/*`; Vite rewrites to the backend. Target: `VITE_API_TARGET` or default `http://localhost:8000`. In Compose, service DNS uses `http://backend:8000`.
- **`ANTHROPIC_API_KEY`**: Optional for basic runs; required for AI recommendation / agent features that call Anthropic.

## Running tests

```bash
python3 -m pytest backend/tests/ -v
```

## Lint

No dedicated linter config. Backend targets PEP 8. Quick syntax check:

```bash
python3 -m py_compile backend/main.py
```

## Codebase state

**Implemented (high level):** FastAPI bootstrap and health, config/DB, SQLAlchemy models (`User`, `CheckIn`, `Workout`, `Meal`, `AgentOutput`), event primitives (types, queue, gateway), RAG helpers under `backend/knowledge/`, pgvector migration, frontend Vite/React skeleton, Docker Compose.

**Still in progress / planned:** Full API surface (beyond health), auth flows, agent handlers + scheduler integration, ML personalization pipeline, richer frontend UX. Implementation tracking: `docs/STATUS.md`.
