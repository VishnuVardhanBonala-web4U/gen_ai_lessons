# Lesson 09 — Mini Project: Smart Notes API 🏗️

> **Goal:** Build a FastAPI "smart notes" backend with semantic search, per-user isolation, and **two switchable storage backends** (ChromaDB and pgvector) behind one interface.
> **Type:** 🏗️ Project
> **Time:** 4–6 hours
> **Uses:** everything from Lessons 01–08 (and Phase 04 embeddings).

---

## 1. What you'll build

```
                         ┌───────────── FastAPI (main.py) ─────────────┐
 Client (Swagger/curl)   │  POST   /notes                ➜ save a note │
 header: X-User-Id ─────►│  GET    /notes/search?q=&tag= ➜ search      │
                         │  DELETE /notes/{id}           ➜ delete      │
                         └──────────────────┬──────────────────────────┘
                                            │  repo.add / repo.search / repo.delete
                                            ▼
                               ┌──── NoteRepository (interface) ────┐
                               │                                    │
                 VECTOR_BACKEND=chroma                 VECTOR_BACKEND=pgvector
                               ▼                                    ▼
                    ChromaNoteRepository                 PgVectorNoteRepository
                    (chroma_data folder)                 (Postgres in Docker)
```

**Features:**
- ✅ Save notes with a tag (`work`, `learning`, `personal`, …)
- ✅ Search by **meaning**, with an optional tag filter
- ✅ Every user sees **only their own** notes (`X-User-Id` header)
- ✅ Delete only your own notes
- ✅ Switch Chroma ⇄ pgvector with **one setting**, without changing the API code

> ℹ️ We use a simple `X-User-Id` header instead of real login, to stay focused on vectors. In a real app the user id comes from your auth (JWT/session). Phase 11 covers this.

---

## 2. Folder structure

```
05-vector-databases/code/smart_notes/
├── embedder.py        ← loads the model once; embed()
├── models.py          ← Pydantic request/response models
├── repositories.py    ← NoteRepository interface + Chroma + pgvector implementations
├── main.py            ← FastAPI app + routes
└── chroma_data/       ← created automatically when using Chroma
```

---

## 3. `embedder.py`

```python
from sentence_transformers import SentenceTransformer

MODEL_NAME = "all-MiniLM-L6-v2"
DIMENSIONS = 384

_model = SentenceTransformer(MODEL_NAME)      # loaded ONCE when the app starts (slow to load)


def embed(text: str):
    """Return a normalized numpy vector (384 floats) for one text."""
    return _model.encode(text, normalize_embeddings=True)
```

> 💡 Loading the model takes a few seconds, so we do it **once** at startup, never per request (like creating a DB pool once).

---

## 4. `models.py`

```python
from datetime import datetime

from pydantic import BaseModel, Field


class NoteIn(BaseModel):
    text: str = Field(min_length=1, max_length=5_000)
    tag: str = Field(default="general", min_length=1, max_length=30)


class Note(BaseModel):
    id: str
    text: str
    tag: str
    created_at: datetime


class SearchHit(BaseModel):
    note: Note
    similarity: float
```

---

## 5. `repositories.py` ⭐ (the heart of the project)

```python
import time
import uuid
from datetime import datetime, timezone
from pathlib import Path
from typing import Protocol

import chromadb
import psycopg
from pgvector.psycopg import register_vector

from embedder import DIMENSIONS, embed
from models import Note, SearchHit


# ---------- the interface ----------
class NoteRepository(Protocol):
    def add(self, user_id: str, text: str, tag: str) -> Note: ...
    def search(self, user_id: str, query: str, tag: str | None, k: int) -> list[SearchHit]: ...
    def delete(self, user_id: str, note_id: str) -> bool: ...


# ---------- implementation 1: ChromaDB ----------
class ChromaNoteRepository:
    def __init__(self, path: Path):
        client = chromadb.PersistentClient(path=str(path))
        self.col = client.get_or_create_collection(
            name="smart_notes",
            configuration={"hnsw": {"space": "cosine"}},
        )

    def add(self, user_id: str, text: str, tag: str) -> Note:
        note_id = str(uuid.uuid4())
        created_ts = int(time.time())
        self.col.add(
            ids=[note_id],
            documents=[text],
            embeddings=[embed(text).tolist()],
            metadatas=[{"user_id": user_id, "tag": tag, "created_at": created_ts}],
        )
        return Note(id=note_id, text=text, tag=tag,
                    created_at=datetime.fromtimestamp(created_ts, tz=timezone.utc))

    def search(self, user_id: str, query: str, tag: str | None, k: int) -> list[SearchHit]:
        where = {"user_id": user_id}                                    # 🔒 always filter by user
        if tag is not None:
            where = {"$and": [{"user_id": user_id}, {"tag": tag}]}
        r = self.col.query(
            query_embeddings=[embed(query).tolist()],
            n_results=k,
            where=where,
            include=["documents", "metadatas", "distances"],
        )
        hits = []
        for note_id, doc, meta, dist in zip(r["ids"][0], r["documents"][0], r["metadatas"][0], r["distances"][0]):
            note = Note(id=note_id, text=doc, tag=meta["tag"],
                        created_at=datetime.fromtimestamp(meta["created_at"], tz=timezone.utc))
            hits.append(SearchHit(note=note, similarity=round(1 - dist, 3)))
        return hits

    def delete(self, user_id: str, note_id: str) -> bool:
        found = self.col.get(ids=[note_id], where={"user_id": user_id})  # 🔒 owner check
        if not found["ids"]:
            return False
        self.col.delete(ids=[note_id])
        return True


# ---------- implementation 2: pgvector ----------
class PgVectorNoteRepository:
    def __init__(self, database_url: str):
        self.conn = psycopg.connect(database_url, autocommit=True)
        self.conn.execute("CREATE EXTENSION IF NOT EXISTS vector")
        register_vector(self.conn)
        self.conn.execute(f"""
            CREATE TABLE IF NOT EXISTS smart_notes (
                id          UUID PRIMARY KEY,
                user_id     TEXT NOT NULL,
                text        TEXT NOT NULL,
                tag         TEXT NOT NULL,
                created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
                embedding   vector({DIMENSIONS}) NOT NULL
            )
        """)   # f-string is OK here: DIMENSIONS is our own constant, not user input
        self.conn.execute("CREATE INDEX IF NOT EXISTS smart_notes_emb_idx ON smart_notes USING hnsw (embedding vector_cosine_ops)")
        self.conn.execute("CREATE INDEX IF NOT EXISTS smart_notes_user_idx ON smart_notes (user_id)")

    def add(self, user_id: str, text: str, tag: str) -> Note:
        row = self.conn.execute(
            """INSERT INTO smart_notes (id, user_id, text, tag, embedding)
               VALUES (%s, %s, %s, %s, %s)
               RETURNING id, text, tag, created_at""",
            (uuid.uuid4(), user_id, text, tag, embed(text)),
        ).fetchone()
        return Note(id=str(row[0]), text=row[1], tag=row[2], created_at=row[3])

    def search(self, user_id: str, query: str, tag: str | None, k: int) -> list[SearchHit]:
        sql = """SELECT id, text, tag, created_at, 1 - (embedding <=> %(q)s)
                 FROM smart_notes
                 WHERE user_id = %(user_id)s"""                          # 🔒 always filter by user
        params = {"q": embed(query), "user_id": user_id, "k": k}
        if tag is not None:
            sql += " AND tag = %(tag)s"
            params["tag"] = tag
        sql += " ORDER BY embedding <=> %(q)s LIMIT %(k)s"
        rows = self.conn.execute(sql, params).fetchall()
        return [
            SearchHit(note=Note(id=str(r[0]), text=r[1], tag=r[2], created_at=r[3]),
                      similarity=round(float(r[4]), 3))
            for r in rows
        ]

    def delete(self, user_id: str, note_id: str) -> bool:
        try:
            note_uuid = uuid.UUID(note_id)
        except ValueError:
            return False                                                 # not a valid id
        cur = self.conn.execute("DELETE FROM smart_notes WHERE id = %s AND user_id = %s",
                                (note_uuid, user_id))                    # 🔒 owner check
        return cur.rowcount == 1
```

### What to notice

| Thing | Why it matters |
|-------|---------------|
| `NoteRepository(Protocol)` | The **contract**: any class with `add`, `search` and `delete` (with these signatures) counts as a repository |
| Two classes, **same methods** | The API doesn't care which one it gets |
| `user_id` filter in **both** search methods | Security lives in the repository, so the routes can't forget it |
| Owner check in **both** deletes | Nobody can delete other users' notes |
| UUID ids in both | The same id format whichever backend you use |

---

## 6. `main.py`

```python
import os
from pathlib import Path

from dotenv import load_dotenv
load_dotenv()                     # finds the .env in the gnai_27 root

from fastapi import Depends, FastAPI, Header, HTTPException, Query

from models import Note, NoteIn, SearchHit
from repositories import ChromaNoteRepository, NoteRepository, PgVectorNoteRepository


def build_repository() -> NoteRepository:
    backend = os.getenv("VECTOR_BACKEND", "chroma").lower()
    if backend == "chroma":
        return ChromaNoteRepository(Path(__file__).parent / "chroma_data")
    if backend == "pgvector":
        return PgVectorNoteRepository(os.environ["DATABASE_URL"])
    raise RuntimeError(f"Unknown VECTOR_BACKEND: {backend!r} (use 'chroma' or 'pgvector')")


repo = build_repository()
app = FastAPI(title="Smart Notes")


def current_user(x_user_id: str = Header(min_length=1, max_length=64)) -> str:
    """Simplified auth: the user id comes from the X-User-Id header."""
    return x_user_id


@app.get("/health")
def health():
    return {"status": "ok", "backend": os.getenv("VECTOR_BACKEND", "chroma")}


@app.post("/notes", response_model=Note, status_code=201)
def create_note(body: NoteIn, user_id: str = Depends(current_user)):
    return repo.add(user_id=user_id, text=body.text, tag=body.tag)


@app.get("/notes/search", response_model=list[SearchHit])
def search_notes(
    q: str = Query(min_length=1, max_length=500),
    tag: str | None = None,
    k: int = Query(default=5, ge=1, le=20),
    min_similarity: float = Query(default=0.0, ge=0.0, le=1.0),
    user_id: str = Depends(current_user),
):
    hits = repo.search(user_id=user_id, query=q, tag=tag, k=k)
    return [h for h in hits if h.similarity >= min_similarity]


@app.delete("/notes/{note_id}", status_code=204)
def delete_note(note_id: str, user_id: str = Depends(current_user)):
    if not repo.delete(user_id=user_id, note_id=note_id):
        raise HTTPException(status_code=404, detail="Note not found")
```

| Part | Why |
|------|-----|
| `build_repository()` | Picks the backend from the `VECTOR_BACKEND` setting. This is the **only** place that knows which DB is used |
| `Depends(current_user)` | Every route gets the user id the same way (later: swap in real JWT auth here) |
| `Header(...)` for `x_user_id` | FastAPI reads the `X-User-Id` header automatically |
| `def` (not `async def`) | The embedding model and psycopg are **blocking**. FastAPI runs normal `def` routes in a thread pool, so the server stays responsive |
| 404 on delete | Same response for "doesn't exist" and "not yours", so we don't reveal which ids exist |

---

## 7. Run it with Chroma 🚀

```powershell
cd 05-vector-databases/code/smart_notes
uvicorn main:app --reload
```

Open **http://127.0.0.1:8000/docs** (Swagger). Each endpoint has an `x-user-id` field. Fill it in!

### Test plan (do every step)

1. `POST /notes` as `ravi`: `{"text": "FastAPI dependency injection uses Depends", "tag": "learning"}`
2. Add 5+ more notes as `ravi` with different tags (`work`, `learning`, `personal`).
3. Add 2 notes as `priya`.
4. `GET /notes/search?q=how to inject dependencies` as `ravi` ➜ the FastAPI note is first ✅
5. Same search with `tag=personal` ➜ only personal notes ✅
6. Search as `priya` for one of Ravi's exact sentences ➜ **none of Ravi's notes** ✅ 🔒
7. `DELETE /notes/{id}` as `priya`, using one of **Ravi's** ids ➜ **404** ✅ 🔒
8. `DELETE` the same id as `ravi` ➜ **204** ✅

From PowerShell with curl:

```powershell
curl.exe -X POST http://127.0.0.1:8000/notes `
  -H "Content-Type: application/json" -H "X-User-Id: ravi" `
  -d '{\"text\": \"Redis is great for caching\", \"tag\": \"learning\"}'

curl.exe "http://127.0.0.1:8000/notes/search?q=cache&k=3" -H "X-User-Id: ravi"
```

---

## 8. Switch to pgvector (zero API changes!) 🔁

1. Make sure the `pgv` container is running: `docker ps` (if not: `docker start pgv`).
2. Make sure `.env` has `DATABASE_URL` (Lesson 07).
3. Stop uvicorn (`Ctrl+C`) and start it with the other backend:

```powershell
$env:VECTOR_BACKEND = "pgvector"
uvicorn main:app --reload
```

(Or add `VECTOR_BACKEND=pgvector` to your `.env`.)

4. `GET /health` ➜ `"backend": "pgvector"` ✅
5. Run the **same test plan** from section 7. Everything should work the same.
6. Look at the data in SQL:
   ```powershell
   docker exec -it pgv psql -U postgres -c "SELECT user_id, tag, text FROM smart_notes;"
   ```

🎉 **You just swapped the database without touching a single route.** That's the repository pattern paying off.

> ℹ️ The two backends don't share data: notes saved in Chroma aren't in Postgres. That's expected. Bonus challenge 4 is a migration script.

---

## 9. Bonus challenges

| # | Challenge | Skills |
|---|-----------|--------|
| 1 | `GET /notes` (list my notes, newest first) and `GET /notes/{id}` | CRUD, owner checks |
| 2 | `PUT /notes/{id}`: update the text and tag (re-embed!) | Keeping vectors in sync |
| 3 | **Hybrid search** for the pgvector backend (full-text + vector + RRF, Lesson 08) | Hybrid search |
| 4 | **Migration script**: copy all notes from Chroma to pgvector (re-use the stored text; re-embed or copy the vectors) | Data migration |
| 5 | `POST /notes/bulk`: add many notes, embedding them all in **one** `model.encode(list)` call | Performance |
| 6 | **Tests** with `pytest` + FastAPI `TestClient`: a leak test (user B can't find user A's notes), for **both** backends | Testing, security |
| 7 | A small HTML page: a search box and results with similarity bars | Frontend |
| 8 | Docker Compose: `api` + `postgres(pgvector)` services | DevOps |

---

## 10. Common problems

| Problem | Fix |
|---------|-----|
| `ModuleNotFoundError: embedder` | Run uvicorn **from inside** `smart_notes/` (`cd` there first) |
| `422` "field required: x-user-id" | Add the `X-User-Id` header (in Swagger, fill the `x-user-id` field) |
| `KeyError: 'DATABASE_URL'` | Add it to the root `.env` (Lesson 07) |
| `connection refused` (pgvector) | `docker start pgv`; check the port (5432 or 5433) |
| Chroma error about `configuration` | Old Chroma version. See Lesson 04's version note (`metadata={"hnsw:space": "cosine"}`) |
| Chroma error with a multi-key `where` | Use `$and` (Lesson 05) |
| `expected 384 dimensions` | The model and the table don't match. Same model everywhere! |
| The first request is slow | The model loads at startup. Wait for "Application startup complete" |

---

## ✅ Project complete when

- [ ] All 3 endpoints work with **Chroma**
- [ ] All 3 endpoints work with **pgvector**, switched only by `VECTOR_BACKEND`
- [ ] The leak test passes on both (user B never sees user A's notes)
- [ ] Deleting another user's note returns 404 on both
- [ ] Tag filtering works
- [ ] You did at least **2 bonus challenges**
- [ ] You can explain why the repository pattern made switching databases easy

---

## 🎓 Phase 05 complete!

You now know why vector databases exist, how vector search works (ANN, HNSW, distance metrics), and how to use **ChromaDB** and **pgvector**: CRUD, filters, hybrid search and multi-tenant security, all behind a clean repository. 🎉

You're ready for **RAG**: putting search (Phases 04 + 05) together with the LLM (Phases 01 + 02).

**Go back and:**
1. Tick all the lessons in [README.md](README.md)
2. Tick Phase 05 in the root [ROADMAP.md](../../ROADMAP.md)

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 08](08-real-world-concerns.md) · ➡️ Next phase: [Phase 06 — RAG](../../06-rag/ROADMAP.md)
