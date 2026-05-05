# backend

Tiny FastAPI service exposing a random-number endpoint.

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

Then hit `http://127.0.0.1:8000/` or `http://127.0.0.1:8000/random`.

## Environment

- `ALLOWED_ORIGINS` — comma-separated CORS origins (defaults to `*`).
- `PORT` — bound automatically on Railway.
