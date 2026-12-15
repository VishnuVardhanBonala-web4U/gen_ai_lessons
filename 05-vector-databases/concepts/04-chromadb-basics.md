# Lesson 04 — ChromaDB Basics (Setup + CRUD)

> **Goal:** Install ChromaDB and do full CRUD (Create, Read, Update, Delete) with your own embeddings.
> **Type:** 💻 Setup + Practice
> **Time:** ~1 hour
> **Before:** Lessons 01–03.

---

## 1. What is ChromaDB?

**ChromaDB** (Chroma) is an open-source vector database that is very easy to start with:
- `pip install chromadb` and you're ready. No server, no Docker.
- It runs **inside your Python process** (like SQLite) and saves to a folder.
- It can also run as a separate server later, when you need one.

**Full-stack analogy:** Chroma is the **SQLite of vector databases**. Perfect for learning and prototypes.

| Chroma word | SQL word |
|-------------|----------|
| client | database connection |
| collection | table |
| record (id + embedding + document + metadata) | row |
| `add` / `get` / `update` / `delete` | `INSERT` / `SELECT` / `UPDATE` / `DELETE` |
| `query` | `SELECT … ORDER BY similarity LIMIT k` |

---

## 2. Install

Add `chromadb` to `requirements.txt` in the `gnai_27` root (`sentence-transformers` is already there from Phase 04):

```
anthropic
python-dotenv
fastapi
uvicorn
sentence-transformers
chromadb
```

Install (from the `gnai_27` root, venv active):

```powershell
pip install -r requirements.txt
```

Check:

```powershell
python -c "import chromadb; print(chromadb.__version__)"
```

Write the version in *My notes*.

### ⚠️ If the install fails on Python 3.14

Some packages need time to support the newest Python version. If `pip install chromadb` fails with build errors:
1. Install Python 3.12 from python.org (it can live next to 3.14).
2. Create a separate venv for this phase:
   ```powershell
   py -3.12 -m venv .venv312
   .venv312\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
3. Use `.venv312` for Phase 05 and later phases.

### Add the data folder to `.gitignore`

Chroma saves its files in a folder. Make sure your root `.gitignore` has:

```
chroma_data/
```

---

## 3. Create a client and a collection

```python
from pathlib import Path
import chromadb

DATA_DIR = Path(__file__).parent / "chroma_data"     # saved next to this script

client = chromadb.PersistentClient(path=str(DATA_DIR))

notes = client.get_or_create_collection(
    name="notes",
    configuration={"hnsw": {"space": "cosine"}},     # use cosine distance (the default is L2)
)
```

| Code | Meaning |
|------|---------|
| `PersistentClient(path=...)` | Open (or create) a Chroma database saved in that folder |
| `get_or_create_collection` | Like `CREATE TABLE IF NOT EXISTS`: returns the collection, creating it if needed |
| `configuration={"hnsw": {"space": "cosine"}}` | Tells the HNSW index to use **cosine** distance (Lesson 03) |

> ⚠️ **Version note:** this `configuration=` style is for **Chroma 1.x**. Older Chroma versions used `metadata={"hnsw:space": "cosine"}` instead. If you get an error about `configuration`, check your Chroma version and the docs at docs.trychroma.com.

> ℹ️ The distance metric is fixed when the collection is **created**. To change it, delete the collection and create it again.

Other client types (just know them):

| Client | Use |
|--------|-----|
| `chromadb.PersistentClient(path=...)` | Saves to disk ⭐ (we use this) |
| `chromadb.EphemeralClient()` | In memory only, gone when the script stops (good for tests) |
| `chromadb.HttpClient(host=..., port=...)` | Connects to a Chroma **server** (for production) |

---

## 4. Embeddings: yours or Chroma's?

Chroma can create embeddings **for you**: if you `add` documents without embeddings, it uses a built-in default embedding function (a small model, all-MiniLM-L6-v2, run with ONNX).

**In this course we pass our own embeddings** from `sentence-transformers`, because:
- ✅ You see and control exactly which model is used (the same-model rule!)
- ✅ The same code works with any vector DB (pgvector in Lesson 07)
- ✅ Later you can switch to any embedding model or API

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")

def embed(texts: list[str]) -> list[list[float]]:
    return model.encode(texts, normalize_embeddings=True).tolist()   # Chroma wants plain lists
```

> ⚠️ Once you pass your own embeddings, **always** pass them (in `add`, `update`, `upsert` and `query`). If you forget, Chroma silently uses its default function, and your vectors may not match.

---

## 5. CREATE: `add`

```python
texts = [
    "FastAPI uses Pydantic for request validation",
    "React useEffect runs after the component renders",
    "Postgres supports JSONB columns for flexible data",
    "Docker containers package an app with its dependencies",
]

notes.add(
    ids=["n1", "n2", "n3", "n4"],
    documents=texts,
    embeddings=embed(texts),
    metadatas=[
        {"topic": "backend",  "year": 2024},
        {"topic": "frontend", "year": 2025},
        {"topic": "database", "year": 2026},
        {"topic": "devops",   "year": 2026},
    ],
)
print("Count:", notes.count())     # 4
```

Rules:
- All lists must be the **same length** and in the **same order**.
- `ids` must be **strings** and **unique**. Adding an id that already exists does **not** overwrite it (use `upsert` for that).
- Metadata values must be **simple**: `str`, `int`, `float`, `bool`.

---

## 6. READ: `get` (by id or by metadata, no similarity)

`get` is like `SELECT … WHERE …`. It doesn't rank by meaning.

```python
# by ids
result = notes.get(ids=["n1", "n3"])
print(result["ids"])          # ['n1', 'n3']
print(result["documents"])    # the texts
print(result["metadatas"])    # the metadata dicts

# by metadata filter
result = notes.get(where={"topic": "devops"})
print(result["documents"])

# peek at the first few records
print(notes.peek(limit=2)["ids"])
```

> 💡 `get` returns **flat** lists: `result["documents"] = ["...", "..."]`. In Lesson 05 you'll see that `query` returns **nested** lists. Don't mix them up!

---

## 7. UPDATE: `update` and `upsert`

```python
# update: the id MUST already exist
new_text = "FastAPI uses Pydantic models to validate request bodies and query params"
notes.update(
    ids=["n1"],
    documents=[new_text],
    embeddings=embed([new_text]),           # ⚠️ new text ➜ ALWAYS a new embedding
    metadatas=[{"topic": "backend", "year": 2026}],
)

# upsert: update if the id exists, insert if it doesn't (like INSERT ... ON CONFLICT DO UPDATE)
text5 = "Redis is an in-memory key-value store, great for caching"
notes.upsert(
    ids=["n5"],
    documents=[text5],
    embeddings=embed([text5]),
    metadatas=[{"topic": "database", "year": 2026}],
)
print("Count:", notes.count())    # 5
```

⚠️ **The #1 update mistake:** changing the text but keeping the **old** embedding. Then search finds the record by its **old** meaning. Text changed ➜ re-embed.

---

## 8. DELETE: `delete`

```python
notes.delete(ids=["n2"])                     # by id
notes.delete(where={"topic": "devops"})      # by metadata (like DELETE ... WHERE)
print("Count:", notes.count())
```

Delete a whole collection (like `DROP TABLE`):

```python
client.delete_collection("notes")
```

List collections:

```python
print(client.list_collections())
```

---

## 💻 Practice: full CRUD script

Create `05-vector-databases/code/l04_chroma_crud.py` and **type** everything from sections 3–8 into one script, in this order:

1. Create the client + collection
2. `embed()` helper
3. `add` 4 notes ➜ print the count
4. `get` by id and by `where` ➜ print the results
5. `update` n1 and `upsert` n5 ➜ print the count and `get(ids=["n1"])`
6. `delete` n2 ➜ print the count

Run:

```powershell
python 05-vector-databases/code/l04_chroma_crud.py
```

Then run it a **second time**. 🤔 What happens to `add` for ids that already exist? (Chroma may print a warning and skip them.) This shows the data was **saved to disk**.

> 💡 To start fresh while learning, add `client.delete_collection("notes")` (inside a `try/except`) at the top, or delete the `chroma_data` folder.

Look inside `05-vector-databases/code/chroma_data/`: that's your database on disk (a SQLite file + index files).

---

## 🧪 Exercises

1. **Run `l04_chroma_crud.py` twice.** Write in *My notes* what happened on the second run.
2. **Persistence proof.** Write a second script, `l04_read_only.py`, that only opens the client and prints `notes.count()` and `notes.get()["documents"]`. Your data is still there!
3. **Your own data.** Add 10 notes about things you know (FastAPI, React, SQL…) with `topic` and `year` metadata.
4. **Update mistake.** Update one note's text **without** a new embedding (remove the `embeddings=` line) and think: what would search find now? (Then fix it.)
5. **Bulk delete.** Delete all notes with `year` 2024 using `where={"year": 2024}`.
6. **Ephemeral.** Change `PersistentClient` to `EphemeralClient()` and run twice. What's different?

---

## ❓ Quiz

**Q1. What's the SQL analogy for a Chroma collection?**
<details><summary>Answer</summary>A table.</details>

**Q2. What's the difference between `update` and `upsert`?**
<details><summary>Answer</summary>`update` changes existing records only (the id must exist). `upsert` updates if the id exists, or inserts if it doesn't.</details>

**Q3. You change a note's text. What else MUST you change?**
<details><summary>Answer</summary>Its embedding. Re-embed the new text, otherwise search uses the old meaning.</details>

**Q4. Why do we pass our own embeddings instead of using Chroma's default?**
<details><summary>Answer</summary>To control exactly which model is used (the same-model rule), to keep the code portable to other vector DBs, and to make switching models easy.</details>

**Q5. How do you make a collection use cosine distance in Chroma 1.x?**
<details><summary>Answer</summary>`client.get_or_create_collection(name=..., configuration={"hnsw": {"space": "cosine"}})`. (Older versions: `metadata={"hnsw:space": "cosine"}`.)</details>

**Q6. Does `get` rank results by similarity?**
<details><summary>Answer</summary>No. `get` fetches by id or filter, like SELECT WHERE. Similarity search is `query` (Lesson 05).</details>

---

## ✅ Lesson complete when you can

- [ ] Install Chroma and create a persistent client + a cosine collection
- [ ] `add`, `get`, `update`, `upsert`, `delete` and `count` from memory
- [ ] Explain why a text update needs a new embedding
- [ ] Show that the data survives a script restart

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 03](03-how-vector-search-works.md) · ➡️ Next: [Lesson 05 — ChromaDB Search & Filters](05-chromadb-search-and-filters.md)
