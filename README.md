# OpsMind AI — OAI-001

Initialize the Python project and expose a FastAPI health endpoint.

## Project structure

```text
opsmindai/
  backend/
    app/
      __init__.py
      main.py          # FastAPI application: GET /health
    tests/
      __init__.py
      test_health.py   # TestClient tests for /health and an unknown route
  requirements.txt
  pytest.ini
  README.md
```

## Prerequisites

- Python 3 installed and available as `python3`
- `curl` (optional, for manual verification)

## Setup

Run all commands from the project root (`/home/peter/Desktop/opsmindai`).

### 1. Create the virtual environment

```bash
python3 -m venv .venv
```

### 2. Activate the virtual environment

On Linux / macOS:

```bash
source .venv/bin/activate
```

On Windows (PowerShell):

```powershell
.venv\Scripts\Activate.ps1
```

Check that the shell is using the virtual environment:

```bash
which python
python --version
```

`which python` should point to `.venv/bin/python`.

### 3. Install dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

Installed packages for this ticket:

- `fastapi` — HTTP framework
- `uvicorn[standard]` — ASGI server that runs the app locally
- `pytest` — test runner
- `httpx` — HTTP client used by FastAPI's `TestClient`

## Run the API

With the virtual environment activated, from the project root:

```bash
uvicorn backend.app.main:app --reload
```

- `backend.app.main` is the Python module `backend/app/main.py`
- `:app` is the FastAPI instance created inside that file
- `--reload` restarts the server when code changes; do not use it in production

The server starts on `http://127.0.0.1:8000` by default.

## Run the tests

```bash
pytest -q
```

Expected result: `2 passed`.

The tests check:

- `GET /health` returns HTTP 200 and `{"status": "ok"}`
- `GET /does-not-exist` returns HTTP 404

## Manual verification

Start the server, then in another terminal:

```bash
curl -i http://127.0.0.1:8000/health
```

Expected: HTTP 200 with body:

```json
{"status":"ok"}
```

Check an unknown route:

```bash
curl -i http://127.0.0.1:8000/nao-existe
```

Expected: HTTP 404.

You can also open the interactive API docs at `http://127.0.0.1:8000/docs`.

## Deactivate the virtual environment

When you are done:

```bash
deactivate
```

## Notes

- Do not commit `.venv/`, `__pycache__/`, `.pytest_cache/` or `.env` files. They are ignored in `.gitignore`.
- No secrets or private data are needed for this ticket.
