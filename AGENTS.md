# OpsMind AI

FastAPI + Python monolith. Work one Notion ticket at a time.

## Commands (from repo root, venv active)
- source .venv/bin/activate
- uvicorn backend.app.main:app --reload
- pytest -q

## Conventions
- Commits: <type>(<scope>): <description>
  Types: feat, fix, docs, test, refactor, chore, ci.
  Scopes: api, repo, docs. Imperative, short, no trailing period.
- Single git repository at root. No nested repos.
- Do not edit .venv/, __pycache__/ or .pytest_cache/.
- Never commit .env, tokens or private data. Commit only .env.example placeholders.
- After changes: pytest -q must pass; /health returns 200; unknown route returns 404.