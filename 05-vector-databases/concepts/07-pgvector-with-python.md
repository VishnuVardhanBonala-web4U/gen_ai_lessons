# Lesson 07 — pgvector with Python

> **Goal:** Store and search real embeddings in Postgres from Python, and wrap it all in a clean repository class.
> **Type:** 💻 Practice
> **Time:** 1–1.5 hours
> **Before:** Lesson 06 (the `pgv` container is running and the `notes` table exists).

---

## 1. Install the packages

Add to `requirements.txt` in the `gnai_27` root:

```
psycopg[binary]
pgvector
```

Install (from the `gnai_27` root, venv active):

```powershell
pip install -r requirements.txt
```

| Package | Why |
|---------|-----|
| `psycopg[binary]` | **psycopg 3**, the modern Postgres driver for Python (`[binary]` = no compiler needed on Windows) |
| `pgvector` | Teaches psycopg how to send and receive `vector` values (numpy arrays ⇄ `vector`) |

---

## 2. Put the connection string in `.env`

Add a line to your root `.env` file (next to your API key):

```
DATABASE_URL=postgresql://postgres:pass@localhost:5432/postgres
```

Format: `postgresql://USER:PASSWORD@HOST:PORT/DATABASE`
(If you used port 5433 in Lesson 06, write `5433`.)

> 🔒 Same rule as the API key: connection strings are secrets. They stay in `.env`, never in code.

---

## 3. Connect + register the vector type

```python
import os
from dotenv import load_dotenv
load_dotenv()

import psycopg
from pgvector.psycopg import register_vector

conn = psycopg.connect(os.environ["DATABASE_URL"], autocommit=True)
conn.execute("CREATE EXTENSION IF NOT EXISTS vector")   # must exist BEFORE register_vector
register_vector(conn)                                   # now numpy arrays ⇄ vector columns work
```

| Line | Meaning |
|------|---------|
| `psycopg.connect(..., autocommit=True)` | Open a connection. `autocommit=True` = every statement is saved right away (simple for learning) |
| `CREATE EXTENSION IF NOT EXISTS vector` | Make sure pgvector is enabled |
| `register_vector(conn)` | Register the `vector` type on this connection. It needs the extension to already exist, which is why it comes **after** the line above |

> ⚠️ Call `register_vector(conn)` on **every** new connection.

---

## 4. Make sure the table and index exist

Run this once (safe to run many times thanks to `IF NOT EXISTS`):

```python
conn.execute("""
    CREATE TABLE IF NOT EXISTS notes (
        id          SERIAL PRIMARY KEY,
        user_id     TEXT NOT NULL,
        topic       TEXT,
        content     TEXT NOT NULL,
        created_at  TIMESTAMPTZ DEFAULT now(),
        embedding   vector(384) NOT NULL
    )
""")
conn.execute("CREATE INDEX IF NOT EXISTS notes_embedding_idx ON notes USING hnsw (embedding vector_cosine_ops)")
conn.execute("CREATE INDEX IF NOT EXISTS notes_user_idx ON notes (user_id)")
```

> 💡 The normal B-tree index on `user_id` helps filtering. Vector index + normal index, side by side. That's the power of Postgres.

---

## 5. INSERT embeddings

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")

def embed(text: str):
    return model.encode(text, normalize_embeddings=True)    # numpy array, 384 floats

text = "FastAPI uses Pydantic for request validation"
row = conn.execute(
    "INSERT INTO notes (user_id, topic, content, embedding) VALUES (%s, %s, %s, %s) RETURNING id",
    ("u1", "backend", text, embed(text)),
).fetchone()
print("New note id:", row[0])
```

| Part | Meaning |
|------|---------|
| `%s` | A **placeholder**. psycopg safely fills in the values (protects from SQL injection) |
| `embed(text)` | A numpy array. Thanks to `register_vector`, psycopg sends it as a `vector` |
| `RETURNING id` | Postgres gives back the new row's id |

> ⚠️ **Never** build SQL with f-strings and user input: `f"... WHERE user_id = '{user_id}'"` ❌. Always use placeholders. (Same rule as in your normal backend.)

### Insert many at once

```python
notes_data = [
    ("u1", "frontend", "React useEffect runs after the component renders"),
    ("u1", "database", "Postgres supports JSONB columns for flexible data"),
    ("u2", "devops",   "Docker containers package an app with its dependencies"),
    ("u2", "backend",  "Celery runs background jobs with a message broker"),
]

with conn.cursor() as cur:
    cur.executemany(
        "INSERT INTO notes (user_id, topic, content, embedding) VALUES (%s, %s, %s, %s)",
        [(u, t, c, embed(c)) for u, t, c in notes_data],
    )
```

> 💡 For big batches, embed all texts at once with `model.encode(list_of_texts, normalize_embeddings=True)`. It's much faster than one by one.

---

## 6. SEARCH: similarity + filters

Use **named** placeholders (`%(name)s`) when the same value appears twice:

```python
def search(user_id: str, question: str, k: int = 3):
    return conn.execute(
        """
        SELECT id, topic, content, 1 - (embedding <=> %(q)s) AS similarity
        FROM notes
        WHERE user_id = %(user_id)s
        ORDER BY embedding <=> %(q)s
        LIMIT %(k)s
        """,
        {"q": embed(question), "user_id": user_id, "k": k},
    ).fetchall()

for note_id, topic, content, similarity in search("u1", "how do I validate input?"):
    print(f"{similarity:.2f} | {topic:9} | {content}")
```

👀 User `u1` only sees **their own** notes. Try `search("u2", ...)`.

### Reading a vector back

```python
emb = conn.execute("SELECT embedding FROM notes LIMIT 1").fetchone()[0]
print(type(emb), emb.shape)    # numpy array, (384,)
```

---

## 7. UPDATE and DELETE

```python
# UPDATE: new text ➜ new embedding (always!)
new_text = "FastAPI validates request bodies with Pydantic models"
conn.execute(
    "UPDATE notes SET content = %s, embedding = %s WHERE id = %s AND user_id = %s",
    (new_text, embed(new_text), 1, "u1"),
)

# DELETE: check the owner too
cur = conn.execute("DELETE FROM notes WHERE id = %s AND user_id = %s", (2, "u1"))
print("Deleted rows:", cur.rowcount)
```

> 🔒 Notice `AND user_id = %s` in UPDATE and DELETE. A user must never be able to change or delete another user's note just by guessing an id.

---

## 8. Clean code: a repository class ⭐

In real backends you don't scatter SQL everywhere. You use a **repository**: one class that hides all the database details.

Create `05-vector-databases/code/l07_repository.py`:

```python
import os
from dataclasses import dataclass

from dotenv import load_dotenv
load_dotenv()

import psycopg
from pgvector.psycopg import register_vector
from sentence_transformers import SentenceTransformer


@dataclass
class NoteHit:
    id: int
    topic: str | None
    content: str
    similarity: float


class NoteRepository:
    def __init__(self, database_url: str, model: SentenceTransformer):
        self.model = model
        self.conn = psycopg.connect(database_url, autocommit=True)
        self.conn.execute("CREATE EXTENSION IF NOT EXISTS vector")
        register_vector(self.conn)
        self._create_schema()

    def _create_schema(self) -> None:
        self.conn.execute("""
            CREATE TABLE IF NOT EXISTS notes (
                id SERIAL PRIMARY KEY,
                user_id TEXT NOT NULL,
                topic TEXT,
                content TEXT NOT NULL,
                created_at TIMESTAMPTZ DEFAULT now(),
                embedding vector(384) NOT NULL
            )
        """)
        self.conn.execute("CREATE INDEX IF NOT EXISTS notes_embedding_idx ON notes USING hnsw (embedding vector_cosine_ops)")
        self.conn.execute("CREATE INDEX IF NOT EXISTS notes_user_idx ON notes (user_id)")

    def _embed(self, text: str):
        return self.model.encode(text, normalize_embeddings=True)

    def add(self, user_id: str, content: str, topic: str | None = None) -> int:
        row = self.conn.execute(
            "INSERT INTO notes (user_id, topic, content, embedding) VALUES (%s, %s, %s, %s) RETURNING id",
            (user_id, topic, content, self._embed(content)),
        ).fetchone()
        return row[0]

    def search(self, user_id: str, question: str, k: int = 5, topic: str | None = None) -> list[NoteHit]:
        sql = "SELECT id, topic, content, 1 - (embedding <=> %(q)s) FROM notes WHERE user_id = %(user_id)s"
        params = {"q": self._embed(question), "user_id": user_id, "k": k}
        if topic is not None:
            sql += " AND topic = %(topic)s"          # fixed SQL text + a placeholder = still safe
            params["topic"] = topic
        sql += " ORDER BY embedding <=> %(q)s LIMIT %(k)s"
        rows = self.conn.execute(sql, params).fetchall()
        return [NoteHit(id=r[0], topic=r[1], content=r[2], similarity=round(float(r[3]), 3)) for r in rows]

    def update(self, user_id: str, note_id: int, content: str) -> bool:
        cur = self.conn.execute(
            "UPDATE notes SET content = %s, embedding = %s WHERE id = %s AND user_id = %s",
            (content, self._embed(content), note_id, user_id),
        )
        return cur.rowcount == 1

    def delete(self, user_id: str, note_id: int) -> bool:
        cur = self.conn.execute("DELETE FROM notes WHERE id = %s AND user_id = %s", (note_id, user_id))
        return cur.rowcount == 1


if __name__ == "__main__":
    repo = NoteRepository(os.environ["DATABASE_URL"], SentenceTransformer("all-MiniLM-L6-v2"))

    new_id = repo.add("u9", "Uvicorn is an ASGI server for running FastAPI apps", topic="backend")
    repo.add("u9", "Tailwind CSS is a utility-first CSS framework", topic="frontend")
    print("Added note", new_id)

    for hit in repo.search("u9", "how do I run my API server?"):
        print(hit)

    print("Backend only:", repo.search("u9", "styling", topic="backend"))
    print("Deleted:", repo.delete("u9", new_id))
```

Run:

```powershell
python 05-vector-databases/code/l07_repository.py
```

### Why a repository?

| Benefit | Explanation |
|---------|-------------|
| 🧹 Clean | Your API code says `repo.search(...)`, not 15 lines of SQL |
| 🔒 Safe | The `user_id` filter is written **once**, inside the repository, so you can't forget it |
| 🔁 Swappable | Another class with the same methods could use Chroma instead (Lesson 09!) |
| 🧪 Testable | Easy to replace with a fake in tests |

---

## 9. Connections in a real web app (preview)

One connection is fine for scripts. A FastAPI app with many users should use a **connection pool** (`psycopg_pool`), just like you'd use pooling with SQLAlchemy. Call `register_vector` for each connection the pool opens (the pool's `configure=` option does this). We keep one connection in Lesson 09 to stay simple.

---

## 💻 Practice summary

Create these files in `05-vector-databases/code/`:
1. `l07_pgvector.py`: sections 3–7 step by step (connect, insert, search, update, delete), with prints after each step.
2. `l07_repository.py`: the repository from section 8.

---

## 🧪 Exercises

1. **Run both scripts.** Then check the data in `psql`: `SELECT id, user_id, topic, content FROM notes;`
2. **Bulk + speed.** Insert 200 notes (generate texts like `f"Note number {i} about {topic}"`, or use real sentences). Time embedding one by one vs `model.encode(list)` all at once.
3. **Topic filter.** Call `repo.search(user, question, topic="frontend")`. Check that the results only contain frontend notes.
4. **Security test.** As user `u1`, try `repo.delete("u1", <an id that belongs to u2>)`. It should return `False`.
5. **SQL injection test.** Call `repo.search("u1' OR '1'='1", "anything")`. Do you get other users' notes? (You shouldn't, because placeholders keep the value as plain data.)
6. **Add `get()`.** Add `get(user_id, note_id)` to the repository, returning the note or `None`.
7. **Threshold.** Add a `min_similarity` parameter to `search()` and filter out weak matches.

---

## ❓ Quiz

**Q1. What does `register_vector(conn)` do, and when must you call it?**
<details><summary>Answer</summary>It lets psycopg convert numpy arrays ⇄ the Postgres `vector` type. Call it on every new connection, after the `vector` extension exists.</details>

**Q2. Why use `%s` placeholders instead of f-strings?**
<details><summary>Answer</summary>Placeholders let the driver send values separately from the SQL, which prevents SQL injection.</details>

**Q3. Why include `AND user_id = %s` in UPDATE and DELETE?**
<details><summary>Answer</summary>So a user can only change or delete their own notes, even if they guess another note's id.</details>

**Q4. What's a repository, and why is it useful here?**
<details><summary>Answer</summary>A class that hides all the DB code behind simple methods (add, search, update, delete). It keeps the API code clean, puts the user_id filter in one place, and lets you swap the backend (pgvector ⇄ Chroma).</details>

**Q5. Where does the connection string live?**
<details><summary>Answer</summary>In `.env` as `DATABASE_URL`, loaded with `load_dotenv()` and read with `os.environ`.</details>

---

## ✅ Lesson complete when you can

- [ ] Connect to Postgres from Python and register the vector type
- [ ] Insert numpy embeddings (one at a time and in bulk)
- [ ] Run a filtered similarity search with named placeholders
- [ ] Update and delete safely (with the owner check)
- [ ] Build and explain the `NoteRepository` class

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 06](06-pgvector-setup.md) · ➡️ Next: [Lesson 08 — Real-World Concerns](08-real-world-concerns.md)
