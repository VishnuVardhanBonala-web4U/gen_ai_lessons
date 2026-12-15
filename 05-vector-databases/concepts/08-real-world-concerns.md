# Lesson 08 — Real-World Concerns

> **Goal:** Learn what changes when a vector DB is used in a **real** product: security, hybrid search, keeping data in sync, choosing a DB, backups and performance.
> **Type:** 📖 Concept + 💻 practice
> **Time:** ~1 hour
> **Before:** Lessons 01–07.

---

## Part 1 — Multi-tenancy: never leak data between users 🔒

**Multi-tenant** = many users or companies share the same app and database.
**The #1 rule:** a user must **never** get search results from someone else's data.

This is even more dangerous in GenAI, because in Phase 06 the search results go straight into the LLM prompt. A missing filter means the AI **reads another customer's data out loud**. 😱

### How to do it right

| Approach | How | Good for |
|----------|-----|----------|
| **Filter on every query** ⭐ | Store `user_id` / `org_id` in metadata or a column; **every** search has `WHERE org_id = …` | Most apps |
| **One collection/table per tenant** | `docs_acme`, `docs_globex` | A small number of big customers, strong separation |
| **Postgres Row-Level Security (RLS)** | The database itself enforces "you only see your rows" | Extra safety with pgvector |

### Golden rules

1. Put the tenant filter **inside the repository** (Lesson 07), so the API code can't forget it.
2. Take `user_id` from the **logged-in session / token**, never from the request body or query string.
3. Check the owner on **get, update and delete** too, not just on search.
4. **Write a test:** user A searches for user B's exact text and must get **zero** results.

---

## Part 2 — Hybrid search: meaning + keywords 🔀

Vector search is great at **meaning**, but weak at **exact words**:

| Query | Vector search | Keyword search |
|-------|---------------|----------------|
| "how do I get my money back" | ✅ finds "refund policy" | ❌ no word match |
| "error ERR_CONN_502" | ❌ may return random "error" docs | ✅ exact match |
| "invoice INV-2026-0042" | ❌ | ✅ |
| "Ravi Kumar's ticket" | ⚠️ names are hard | ✅ |

**Hybrid search = run both, then combine the results.** You get the best of both.

```
              ┌──► vector search   (meaning)   ──► ranked list A ──┐
Question ─────┤                                                     ├──► merge (RRF) ──► final top-k
              └──► keyword search  (exact words) ─► ranked list B ──┘
```

### Keyword search in Postgres: full-text search

Postgres has built-in full-text search. Add a generated column + a GIN index:

```sql
ALTER TABLE notes
  ADD COLUMN content_tsv tsvector
  GENERATED ALWAYS AS (to_tsvector('english', content)) STORED;

CREATE INDEX notes_content_tsv_idx ON notes USING gin (content_tsv);

-- keyword search, ranked
SELECT id, content, ts_rank(content_tsv, plainto_tsquery('english', 'docker containers')) AS rank
FROM notes
WHERE user_id = 'u1'
  AND content_tsv @@ plainto_tsquery('english', 'docker containers')
ORDER BY rank DESC
LIMIT 20;
```

| Part | Meaning |
|------|---------|
| `to_tsvector('english', content)` | Splits the text into searchable words ("containers" ➜ "contain") |
| `GENERATED ALWAYS AS (...) STORED` | Postgres keeps this column updated automatically |
| `gin` index | Fast word lookup (like the index at the back of a book) |
| `plainto_tsquery` | Turns the user's words into a search query |
| `@@` | "matches" |
| `ts_rank` | How well it matches |

### Merging the two lists: RRF (Reciprocal Rank Fusion)

The scores aren't comparable (cosine similarity vs ts_rank), so we merge by **rank position** instead:

```
RRF score = Σ  1 / (60 + rank)        (summed over each list the item appears in)
```

Items near the top of **both** lists win.

```python
def rrf_merge(*ranked_id_lists: list[int], k: int = 60) -> list[int]:
    scores: dict[int, float] = {}
    for ranked in ranked_id_lists:
        for rank, item_id in enumerate(ranked, start=1):
            scores[item_id] = scores.get(item_id, 0.0) + 1 / (k + rank)
    return sorted(scores, key=scores.get, reverse=True)

vector_ids  = [7, 3, 9, 1]      # from the vector search
keyword_ids = [3, 12, 7]        # from the keyword search
print(rrf_merge(vector_ids, keyword_ids))   # 3 and 7 come first (they're in both lists)
```

> 💡 Chroma has `where_document={"$contains": ...}` for simple keyword filtering. Dedicated vector DBs (Qdrant, Weaviate…) also offer built-in hybrid search.

---

## Part 3 — Keeping vectors in sync with your data 🔄

Your vectors are a **copy** of your data's meaning. Copies get out of date.

| Event | What you must do |
|-------|-----------------|
| Text is **edited** | Re-embed and update the vector (same row or record) |
| Document is **deleted** | Delete **all** its vectors / chunks (meaningful ids or a `source` field help!) |
| Document is **re-uploaded** | Delete the old chunks, then add the new ones |
| You **change the embedding model** | Re-embed **everything** into a new collection or column, then switch over |

### Tricks that help

1. **Store a content hash** (e.g. SHA-256 of the text) in metadata. If the hash didn't change, skip re-embedding (saves time and money).
   ```python
   import hashlib
   content_hash = hashlib.sha256(text.encode("utf-8")).hexdigest()
   ```
2. **Store the model name** (`"embedding_model": "all-MiniLM-L6-v2"`) with each record, so you always know which model made it.
3. **pgvector advantage:** the text and the vector are in the **same row**, so one transaction updates both. With a separate vector DB, you must keep two systems in sync (and handle failures in between).
4. For heavy work (re-embedding thousands of docs), use a **background job** (Celery, RQ, ARQ…), not the API request.

---

## Part 4 — The dimension must match the model 📐

| Model | Dimensions |
|-------|-----------|
| all-MiniLM-L6-v2 | 384 |
| Other models / APIs | 768, 1024, 1536, 3072 … |

- pgvector: `vector(384)` rejects other lengths (good, it's a safety net).
- Chroma: a collection takes its dimension from the first vector added; later vectors must match.
- Changing models = new collection/column + re-embed everything.

> ℹ️ pgvector's HNSW index supports up to **2,000** dimensions for the normal `vector` type. Most models are below that.

---

## Part 5 — Performance & index build time ⚡

| Tip | Why |
|-----|-----|
| **Bulk load first, build the HNSW index after** | Inserting into an existing HNSW index is slower than building it once at the end |
| **Embed in batches** (`model.encode(list)`) | Much faster than one by one |
| **Keep `k` small** (3–10) | Fewer results = faster, and less text for the LLM later |
| **Index the filter columns too** (`user_id`, `org_id`) | Fast filtering |
| **HNSW uses RAM** | Millions of vectors need a server with enough memory |
| **Measure before tuning** | The defaults are fine until you have real data and a real problem |

---

## Part 6 — Backups 💾

| DB | Backup |
|----|--------|
| **pgvector** | Normal Postgres backups (`pg_dump`, managed-service snapshots). Vectors are just another column ✅ |
| **Chroma (local)** | Stop the app, copy the `chroma_data` folder |
| **Managed vector DBs** | Provider snapshots / export |

> 💡 You can always **rebuild** vectors from the original text by re-embedding. So the original text + metadata is the **most** important thing to back up.

---

## Part 7 — Choosing a vector database 🧭

| DB | Type | Best for | Watch out for |
|----|------|----------|---------------|
| **ChromaDB** | Embedded / server, open source | Learning, prototypes, small apps | Fewer production features |
| **pgvector** ⭐ | Postgres extension | Full-stack apps already on Postgres; up to millions of vectors | Very large scale needs tuning |
| **Qdrant** | Dedicated, open source + cloud | Fast filtering, hybrid search, large scale | Another service to run |
| **Weaviate** | Dedicated, open source + cloud | Built-in hybrid search and modules | Another service to run |
| **Milvus** | Dedicated, open source + cloud | Huge scale (billions) | More complex to operate |
| **Pinecone** | Fully managed cloud only | No infrastructure work at all | Cost, vendor lock-in |

### Simple decision guide

```
Learning / prototype?                     ➜ ChromaDB
Already using Postgres? (most of you)     ➜ pgvector ⭐
Need huge scale or advanced vector features? ➜ Qdrant / Weaviate / Milvus
Don't want to run anything yourself?      ➜ Pinecone (or managed Qdrant / Weaviate)
```

> 💡 With a **repository** (Lesson 07), switching databases later is not scary. Only one class changes. You'll prove this in Lesson 09.

---

## 💻 Practice: hybrid search in Postgres

Create `05-vector-databases/code/l08_hybrid.py`:

1. Connect + `register_vector` (Lesson 07).
2. Add the `content_tsv` generated column and the GIN index (use `ADD COLUMN IF NOT EXISTS` and `CREATE INDEX IF NOT EXISTS` so you can re-run the script).
3. Insert 10+ notes for user `u1`. Include a few with exact codes, like `"Fix for error ERR_CONN_502 is to restart the gateway"`.
4. Write `vector_search(user_id, q, k=20) -> list[int]` (returns ids).
5. Write `keyword_search(user_id, q, k=20) -> list[int]` (returns ids, using the full-text SQL above).
6. Merge them with `rrf_merge` and print the top 5 notes.
7. Compare: search `"ERR_CONN_502"` with vector only, keyword only, and hybrid.

Starter for step 2:

```python
conn.execute("""
    ALTER TABLE notes ADD COLUMN IF NOT EXISTS content_tsv tsvector
    GENERATED ALWAYS AS (to_tsvector('english', content)) STORED
""")
conn.execute("CREATE INDEX IF NOT EXISTS notes_content_tsv_idx ON notes USING gin (content_tsv)")
```

---

## 🧪 Exercises

1. **Build `l08_hybrid.py`** and write the 3 result lists for `"ERR_CONN_502"` in *My notes*. Which method wins?
2. **Meaning query.** Search `"my gateway keeps failing"` the same 3 ways. Which method wins now?
3. **Leak test.** Insert a note for `u2` with a unique sentence. As `u1`, search for that exact sentence with vector, keyword and hybrid search. You must get **zero** `u2` results.
4. **Content hash.** Add a `content_hash` column. In `update`, skip re-embedding when the hash is unchanged.
5. **Decide.** For each app, which vector DB would you choose and why?
   - a) A weekend hackathon demo
   - b) Your company's SaaS app that already runs on Postgres
   - c) A startup that needs 500 million product vectors with heavy filtering

---

## ❓ Quiz

**Q1. Why is a missing tenant filter even worse in GenAI apps?**
<details><summary>Answer</summary>Because search results are fed into the LLM, which may then show another customer's private data in its answer.</details>

**Q2. Where should `user_id` come from?**
<details><summary>Answer</summary>From the authenticated session or token on the server, never from user-controlled input like the request body.</details>

**Q3. When does keyword search beat vector search?**
<details><summary>Answer</summary>For exact terms: error codes, IDs, invoice numbers, product SKUs, names.</details>

**Q4. What does RRF do?**
<details><summary>Answer</summary>It merges several ranked lists using rank positions (score = Σ 1/(60 + rank)), so items ranked high in several lists come first. The raw scores don't need to be comparable.</details>

**Q5. You switch embedding models. What must happen to the stored vectors?**
<details><summary>Answer</summary>Re-embed everything with the new model (into a new collection or column), then switch the app over.</details>

**Q6. What's the most important thing to back up, and why?**
<details><summary>Answer</summary>The original text and metadata, because the vectors can always be rebuilt from them by re-embedding.</details>

---

## ✅ Lesson complete when you can

- [ ] Explain the multi-tenancy golden rules
- [ ] Build hybrid search (Postgres full-text + vector) and merge with RRF
- [ ] Explain how to keep vectors in sync (edit, delete, re-upload, model change)
- [ ] Pick a vector DB for a given situation and explain why

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 07](07-pgvector-with-python.md) · ➡️ Next: [Lesson 09 — Mini Project: Smart Notes API](09-mini-project-smart-notes.md)
