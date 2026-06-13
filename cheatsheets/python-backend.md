# Backend & APIs Cheatsheet

The patterns for building Python web services that don't fall over. FastAPI-first (the modern
default), with the async, database, auth, and deployment pieces you actually need.

---

## Project layout that scales

```
myapp/
├── app/
│   ├── main.py          # FastAPI app + router includes
│   ├── api/             # route handlers, grouped by resource
│   │   └── users.py
│   ├── core/            # config, security, settings
│   │   └── config.py
│   ├── models/          # SQLAlchemy / ORM models
│   ├── schemas/         # Pydantic request/response models
│   ├── services/        # business logic (keep it out of routes)
│   └── db.py            # engine + session
├── tests/
├── pyproject.toml
└── .env
```

**Golden rule:** routes stay thin. Validation in `schemas`, logic in `services`, persistence in
`models`. A route should read like a table of contents.

---

## FastAPI essentials

```python
from fastapi import FastAPI, HTTPException, Depends
from pydantic import BaseModel

app = FastAPI(title="My API", version="1.0.0")

class UserIn(BaseModel):
    name: str
    email: str

class UserOut(BaseModel):
    id: int
    name: str
    email: str

@app.post("/users", response_model=UserOut, status_code=201)
def create_user(payload: UserIn):
    # payload is already validated; FastAPI returns 422 on bad input automatically
    return {"id": 1, **payload.model_dump()}

@app.get("/users/{user_id}", response_model=UserOut)
def get_user(user_id: int):
    if user_id != 1:
        raise HTTPException(status_code=404, detail="User not found")
    return {"id": 1, "name": "Ada", "email": "ada@example.com"}
```

Run it:
```bash
uvicorn app.main:app --reload         # dev
uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4   # prod-ish
```

Free interactive docs at `/docs` (Swagger) and `/redoc`.

---

## Dependency injection (the FastAPI superpower)

```python
from fastapi import Depends

def get_db():
    db = SessionLocal()
    try:
        yield db          # injected into the route, cleaned up after
    finally:
        db.close()

@app.get("/items")
def list_items(db=Depends(get_db)):
    return db.query(Item).all()
```

Use `Depends` for DB sessions, auth, pagination params, rate limiters — anything shared.

---

## Async: when and how

Use `async def` when the handler does **I/O** (DB, HTTP calls, queues). Use plain `def` for
CPU-bound or sync-library work — FastAPI runs it in a threadpool so it won't block the loop.

```python
import httpx

@app.get("/proxy")
async def proxy():
    async with httpx.AsyncClient() as client:
        r = await client.get("https://api.example.com/data")
        return r.json()
```

**Cardinal sin:** calling a *blocking* function (e.g. `requests.get`, `time.sleep`) inside an
`async def`. It freezes the entire event loop. Use the async equivalent (`httpx`, `asyncio.sleep`).

```python
import asyncio

# Run independent I/O concurrently
async def fetch_all(urls):
    async with httpx.AsyncClient() as c:
        return await asyncio.gather(*(c.get(u) for u in urls))
```

---

## Database with SQLAlchemy 2.0

```python
from sqlalchemy import create_engine, String
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, sessionmaker

engine = create_engine("postgresql+psycopg://user:pass@localhost/db", pool_pre_ping=True)
SessionLocal = sessionmaker(bind=engine)

class Base(DeclarativeBase): ...

class User(Base):
    __tablename__ = "users"
    id:    Mapped[int] = mapped_column(primary_key=True)
    name:  Mapped[str] = mapped_column(String(100))
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)

Base.metadata.create_all(engine)   # dev only; use Alembic migrations in prod
```

- **Migrations:** use [Alembic](https://alembic.sqlalchemy.org). `alembic revision --autogenerate -m "msg"` then `alembic upgrade head`.
- **Connection pooling:** set `pool_pre_ping=True` to avoid stale-connection errors.
- **Never** build SQL with f-strings — use parameters/ORM to prevent injection.

---

## Auth: JWT in ~20 lines

```python
import jwt          # pip install pyjwt
from datetime import datetime, timedelta, timezone
from fastapi import Depends, HTTPException
from fastapi.security import OAuth2PasswordBearer

SECRET = "load-from-env-never-hardcode"
oauth2 = OAuth2PasswordBearer(tokenUrl="token")

def make_token(user_id: int) -> str:
    payload = {"sub": str(user_id), "exp": datetime.now(timezone.utc) + timedelta(hours=1)}
    return jwt.encode(payload, SECRET, algorithm="HS256")

def current_user(token: str = Depends(oauth2)) -> int:
    try:
        data = jwt.decode(token, SECRET, algorithms=["HS256"])
        return int(data["sub"])
    except jwt.PyJWTError:
        raise HTTPException(status_code=401, detail="Invalid token")
```

Hash passwords with `passlib[bcrypt]` or `argon2` — **never** store plaintext.

---

## Config & secrets (Pydantic Settings)

```python
from pydantic_settings import BaseSettings    # pip install pydantic-settings

class Settings(BaseSettings):
    database_url: str
    secret_key: str
    debug: bool = False
    class Config:
        env_file = ".env"

settings = Settings()   # reads env vars + .env, validates types
```

Keep `.env` out of git (it's in `.gitignore`). In prod, inject real env vars, not a file.

---

## Background jobs

| Need | Use |
|---|---|
| Fire-and-forget after a request | FastAPI `BackgroundTasks` |
| Heavy / retryable / scheduled work | [Celery](https://docs.celeryq.dev) + Redis/RabbitMQ |
| Modern async task queue | [arq](https://github.com/samuelcolvin/arq) or [Dramatiq](https://dramatiq.io) |

```python
from fastapi import BackgroundTasks

@app.post("/signup")
def signup(email: str, bg: BackgroundTasks):
    bg.add_task(send_welcome_email, email)   # runs after response is sent
    return {"ok": True}
```

---

## Error handling & validation

- Let Pydantic reject bad input → automatic `422` with a clear body.
- Raise `HTTPException(status_code, detail)` for expected errors (404, 403…).
- Add a global handler for unexpected ones so you never leak stack traces:

```python
from fastapi import Request
from fastapi.responses import JSONResponse

@app.exception_handler(Exception)
async def unhandled(request: Request, exc: Exception):
    # log exc here
    return JSONResponse(status_code=500, content={"detail": "Internal error"})
```

---

## Testing

```python
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_create_user():
    r = client.post("/users", json={"name": "Ada", "email": "a@b.com"})
    assert r.status_code == 201
    assert r.json()["name"] == "Ada"
```

Run with `pytest`. Use a separate test database; roll back transactions between tests.

---

## Dockerfile (production-ready starting point)

```dockerfile
FROM python:3.12-slim
WORKDIR /code
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app ./app
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

For real traffic, run uvicorn workers behind a reverse proxy (nginx/Caddy/Traefik), or use
`gunicorn -k uvicorn.workers.UvicornWorker`.

---

## Production checklist

- [ ] Secrets from env vars, never in code or git.
- [ ] CORS configured (`fastapi.middleware.cors.CORSMiddleware`) — don't `allow_origins=["*"]` in prod.
- [ ] Structured logging (JSON) + request IDs.
- [ ] Rate limiting (e.g. `slowapi`) on public endpoints.
- [ ] DB migrations via Alembic, not `create_all`.
- [ ] Health check endpoint (`/health`) for load balancers.
- [ ] Timeouts on every outbound HTTP/DB call.
- [ ] Pin dependencies (`requirements.txt` / `uv.lock`).

---

## Beyond FastAPI

- **[Django](https://www.djangoproject.com)** + DRF — batteries-included, great for CRUD-heavy apps and admin.
- **[Flask](https://flask.palletsprojects.com)** — minimal, huge ecosystem, good for small services.
- **[Litestar](https://litestar.dev)** — modern async alternative to FastAPI.
