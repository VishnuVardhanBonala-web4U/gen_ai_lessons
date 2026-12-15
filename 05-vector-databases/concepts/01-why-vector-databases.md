# Lesson 01 — Why Vector Databases?

> **Goal:** Understand why we need a special database for embeddings, and what it gives us.
> **Type:** 📖 Concept + 💻 small practice
> **Time:** ~45 minutes
> **Before:** Phase 04 is complete (you can create embeddings and compare them).

---

## 1. Where we are

In Phase 04 you built semantic search like this:

```python
faq_vectors = model.encode(faqs)                       # embed all FAQs
query_vector = model.encode("I want my money back")    # embed the question
scores = util.cos_sim(query_vector, faq_vectors)[0]    # compare with EVERY FAQ
best = scores.argmax()                                 # pick the best
```

This works great for **30 FAQs**. But what about real apps?

| App | How many vectors? |
|-----|------------------|
| FAQ bot | 100 |
| Company docs (RAG) | 100,000 chunks |
| Support ticket history | 5,000,000 |
| E-commerce product search | 50,000,000 |

---

## 2. Problem 1: comparing with EVERY vector is slow

The Phase 04 way is called **brute force** (or "exact search"): compare the question with **every** stored vector.

```
1,000 vectors       ➜ 1,000 comparisons        ➜ fast ✅
1,000,000 vectors   ➜ 1,000,000 comparisons    ➜ slow ❌ (on every search!)
```

**Full-stack analogy:** this is like a SQL query on a table **without an index**: a full table scan.

```sql
SELECT * FROM users WHERE email = 'ravi@x.com';   -- no index = scan every row 🐢
```

You'd never run that on a big table. You'd add an index.
**A vector database adds an index for vectors.** 🚀

---

## 3. Problem 2: vectors live in RAM and disappear

In Phase 04, the vectors were in a Python variable:
- When the script stops ➜ they're **gone**.
- Next start ➜ you must **re-embed everything** (slow and, with paid embedding APIs, costly).
- They must all fit in **RAM**.

A vector database **saves** them to disk, like any database.

---

## 4. Problem 3: no filters, no extra data

Real searches need more than "closest meaning":

- "Find similar tickets **from this customer only**"
- "Search docs **in the billing category**"
- "Find notes **created this week**"
- "Search only documents **this user is allowed to see**" ⚠️ security!

With a plain Python list, you'd write all of this yourself.
A vector database stores **metadata** next to each vector and lets you **filter**.

---

## 5. So what is a vector database?

**A vector database is a database that stores vectors and can quickly find the vectors closest to a given vector.**

What it gives you:

| Feature | Meaning |
|---------|---------|
| 💾 **Storage** | Saves vectors + original text + metadata to disk |
| ⚡ **Fast similarity search** | A special index finds the nearest vectors in milliseconds, even with millions of them |
| 🔍 **Filters** | `where category = "billing"` combined with similarity |
| ✏️ **CRUD** | Add, get, update, delete, just like any database |
| 📈 **Scale** | Handles millions or billions of vectors |

**Full-stack analogy:**

| Normal database | Vector database |
|-----------------|-----------------|
| B-tree index ➜ finds `id = 42` fast | Vector index (HNSW) ➜ finds "the 5 closest meanings" fast |
| `WHERE price < 100` | `WHERE category = 'billing'` + "closest to this vector" |
| `ORDER BY created_at` | `ORDER BY distance to query vector` |
| Returns exact matches | Returns **most similar** matches |

> 💡 It's not magic. It's "a database with a new kind of index". You already know databases, so this phase will feel familiar.

---

## 6. Two kinds of vector databases

| Kind | Examples | Idea |
|------|----------|------|
| **Vector support added to a database you already know** | **pgvector** (Postgres), MongoDB Atlas Vector Search, Elasticsearch | Keep vectors **next to your normal data** |
| **Dedicated vector databases** | **ChromaDB**, Qdrant, Weaviate, Milvus, Pinecone | Built only for vectors |

In this phase you'll learn:
- **ChromaDB**: the simplest, perfect for learning and prototypes (Lessons 04–05)
- **pgvector**: Postgres + vectors, great for production full-stack apps (Lessons 06–07)

---

## 7. Where the vector DB sits in a GenAI app

```
                     ┌─────────────── INDEXING (once) ───────────────┐
  Documents ──► chunk ──► embed ──► store in VECTOR DB (vector + text + metadata)
                                              │
                     ┌──────────── SEARCHING (every question) ───────┘
  Question  ──► embed ──► VECTOR DB: "top 5 closest, where user_id = 42"
                                              │
                                              ▼
                          top 5 text chunks ──► LLM ──► answer   (Phase 06: RAG)
```

The vector DB is the **memory / knowledge store** of your GenAI app.

---

## 💻 Practice: feel the brute-force problem

Let's measure how brute force slows down as the data grows. We use **random** vectors (no model needed) because we only care about speed here.

Create `05-vector-databases/code/l01_brute_force.py`:

```python
import time
import numpy as np

DIM = 384   # same size as all-MiniLM-L6-v2 vectors

def normalize(v: np.ndarray) -> np.ndarray:
    return v / np.linalg.norm(v, axis=-1, keepdims=True)

for n in [1_000, 10_000, 100_000, 1_000_000]:
    # fake "stored" vectors (normalized, like real embeddings)
    stored = normalize(np.random.rand(n, DIM).astype(np.float32))
    query = normalize(np.random.rand(DIM).astype(np.float32))

    start = time.perf_counter()
    scores = stored @ query                 # cosine similarity with EVERY vector (dot product of normalized vectors)
    top5 = np.argsort(-scores)[:5]          # sort ALL scores, take the best 5
    ms = (time.perf_counter() - start) * 1000

    print(f"{n:>9,} vectors | search: {ms:8.1f} ms | memory: {stored.nbytes / 1_000_000:7.1f} MB")
```

Run (from the `gnai_27` root, venv active):

```powershell
python 05-vector-databases/code/l01_brute_force.py
```

👀 Look at two things:
1. **Search time** grows with the number of vectors.
2. **Memory**: 1 million × 384 numbers × 4 bytes ≈ **1.5 GB** of RAM, just for the vectors!

> ⚠️ The 1,000,000 row needs about 1.5 GB of free RAM. If your computer struggles, remove it from the list.

> ℹ️ numpy is very fast, so brute force on 100K vectors may still feel OK. But imagine 1,000 users searching at the same time, each one scanning everything. A vector index avoids scanning everything at all.

---

## 🧪 Exercises

1. **Run `l01_brute_force.py`.** Write the search time and memory for each size in *My notes*.
2. **Estimate.** If 10 million vectors take ~10× the time of 1 million, how long would one search take? What if 100 users search at the same time?
3. **Think of filters.** Write down 3 filters you'd need for a "chat with your company docs" app. (Hint: who is asking? which department? how old is the doc?)
4. **Analogy.** In your own words, explain to a friend why "a vector database is a database with a new kind of index".
5. **Your past projects.** Think of one app you built before. Where could "search by meaning" make it better? (e.g. search products by description, find similar support tickets…)

---

## ❓ Quiz

**Q1. What is "brute force" vector search?**
<details><summary>Answer</summary>Comparing the query vector with every stored vector, one by one. It's exact but gets slow with lots of data (like a full table scan in SQL).</details>

**Q2. Name 3 problems with keeping vectors in a Python list.**
<details><summary>Answer</summary>(1) Slow search at scale (compares with everything), (2) data is lost when the script stops, so you must re-embed, (3) no metadata or filters (e.g. per-user, per-category).</details>

**Q3. What's the vector-world equivalent of a B-tree index?**
<details><summary>Answer</summary>A vector index such as HNSW. It finds the nearest vectors quickly without comparing against all of them.</details>

**Q4. What's the difference between pgvector and ChromaDB?**
<details><summary>Answer</summary>pgvector adds vector search to Postgres (a database you already use). ChromaDB is a dedicated vector database, very easy to start with.</details>

**Q5. About how much RAM do 1 million 384-dimension float32 vectors need?**
<details><summary>Answer</summary>1,000,000 × 384 × 4 bytes ≈ 1.5 GB.</details>

---

## ✅ Lesson complete when you can

- [ ] Explain why brute force doesn't scale, using the SQL full-table-scan analogy
- [ ] List what a vector DB gives you (storage, fast search, filters, CRUD, scale)
- [ ] Explain where the vector DB sits in a GenAI app
- [ ] Run `l01_brute_force.py` and explain the numbers

---

## 📝 My notes

>
>
>

➡️ Next: [Lesson 02 — What Gets Stored](02-what-gets-stored.md)
