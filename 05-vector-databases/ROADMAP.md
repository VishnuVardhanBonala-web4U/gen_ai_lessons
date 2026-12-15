# Phase 05 — Vector Databases

> **Goal:** Store millions of embeddings and find the most similar ones in milliseconds.
> **Time:** 4–5 days
> **Good news:** as a full-stack dev, this is just "a database with a new kind of index".

> 📚 **Full lessons (study from these):** [concepts/README.md](concepts/README.md). Nine detailed lessons with code, exercises, quizzes and a notes space.
> This file is only the short overview.

---

## Step 1 — Why a vector DB? (concept)

In Phase 04 you compared the query against **every** vector in a Python list.
That's fine for 30 FAQs and far too slow for 1 million documents.

A vector DB:
- stores vectors **+ the original text + metadata**
- uses special indexes (ANN, e.g. HNSW) to find **nearest neighbours** fast
- supports **filters** like `where category = "billing"`

**Analogy:** a normal DB index finds `id = 42` fast. A vector index finds "the 5 closest meanings" fast.

---

## Step 2 — What gets stored (concept)

Each record looks like this:

```json
{
  "id": "doc-17-chunk-3",
  "embedding": [0.12, -0.45, ...],
  "document": "Refunds are processed within 5 business days...",
  "metadata": { "source": "policy.pdf", "page": 4, "category": "billing" }
}
```

💡 Metadata matters: it lets you filter results and show **sources** to users.

---

## Step 3 — The landscape (concept)

| DB | Type | Use it when |
|----|------|-------------|
| **ChromaDB** | Local, embedded | Learning and prototypes ⭐ start here |
| **pgvector** | Postgres extension | You already use Postgres ⭐ great for full-stack devs |
| **Qdrant / Weaviate / Milvus** | Dedicated vector DBs | Large scale, advanced features |
| **Pinecone** | Fully managed cloud | You don't want to run infrastructure |

You only need to learn **Chroma** (to learn) and **pgvector** (for production). The rest work the same way.

---

## Step 4 — ChromaDB hands-on (practical)

```bash
pip install chromadb sentence-transformers
```

```python
import chromadb
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")
db = chromadb.PersistentClient(path="./chroma_data")      # saved to disk
notes = db.get_or_create_collection("notes")

texts = [
    "FastAPI uses Pydantic for request validation",
    "React useEffect runs after render",
    "Postgres supports JSONB columns",
]

# CREATE
notes.add(
    ids=["n1", "n2", "n3"],
    documents=texts,
    embeddings=model.encode(texts).tolist(),
    metadatas=[{"topic": "backend"}, {"topic": "frontend"}, {"topic": "database"}],
)

# SEARCH
results = notes.query(
    query_embeddings=model.encode(["how to validate API input"]).tolist(),
    n_results=2,
)
print(results["documents"])

# SEARCH + FILTER
results = notes.query(
    query_embeddings=model.encode(["hooks"]).tolist(),
    n_results=2,
    where={"topic": "frontend"},
)
print(results["documents"])
```

🧪 **Try:** update and delete records (`notes.update(...)`, `notes.delete(ids=[...])`). It's still CRUD!

---

## Step 5 — pgvector hands-on (practical)

Run Postgres with pgvector (Docker is easiest):

```bash
docker run -d --name pgv -e POSTGRES_PASSWORD=pass -p 5432:5432 pgvector/pgvector:pg16
```

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE notes (
  id SERIAL PRIMARY KEY,
  content TEXT,
  topic TEXT,
  embedding vector(384)          -- must match your model's dimensions
);

-- HNSW index for fast similarity search
CREATE INDEX ON notes USING hnsw (embedding vector_cosine_ops);

-- Top 3 most similar (<=> is cosine distance: smaller = closer)
SELECT content, 1 - (embedding <=> '[0.12, -0.45, ...]') AS similarity
FROM notes
WHERE topic = 'backend'
ORDER BY embedding <=> '[0.12, -0.45, ...]'
LIMIT 3;
```

From Python, use `psycopg` + the `pgvector` package. Your normal SQL skills apply: joins, filters and transactions all work.

---

## Step 6 — Key concepts (concept)

| Term | Meaning |
|------|---------|
| **Top-k** | How many results to return (usually 3–10) |
| **Distance metric** | cosine (most common), dot product, euclidean |
| **ANN / HNSW** | Approximate search: extremely fast and *almost* perfectly accurate |
| **Metadata filtering** | Narrow the search (user_id, date, category). Important for multi-user apps! |
| **Hybrid search** | Keyword (BM25) + vector search combined. Often gives the best results. |

⚠️ **Multi-tenant apps:** always filter by `user_id`/`org_id` so users never see each other's data.

---

## 🏗️ Mini Project — Smart Notes API

FastAPI + ChromaDB (bonus: + pgvector):
1. `POST /notes` — save a note (embed + store with tags).
2. `GET /notes/search?q=...&tag=...` — semantic search with an optional tag filter.
3. `DELETE /notes/{id}`.
4. Bonus: switch the storage from Chroma to pgvector **without changing your API** (use a repository pattern).

---

## ✅ Done when you can

- [ ] Explain why a vector DB beats a Python loop
- [ ] Do CRUD + similarity search in Chroma
- [ ] Write a pgvector similarity query in SQL
- [ ] Use metadata filters

➡️ Next: [Phase 06 — RAG](../06-rag/ROADMAP.md)
