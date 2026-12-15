# Lesson 05 — ChromaDB Search & Filters

> **Goal:** Do similarity search in Chroma, read the results correctly, and combine search with filters.
> **Type:** 💻 Practice
> **Time:** ~1 hour
> **Before:** Lesson 04 (Chroma is installed and you know CRUD).

---

## 1. `query`: the similarity search

```python
results = notes.query(
    query_embeddings=embed(["how do I validate API input?"]),
    n_results=3,
)
```

| Parameter | Meaning | SQL analogy |
|-----------|---------|-------------|
| `query_embeddings` | A **list** of query vectors (one or more questions) | "closest to this" |
| `n_results` | How many results per query (the **top-k**) | `LIMIT 3` |
| `where` | Metadata filter | `WHERE topic = 'backend'` |
| `where_document` | Filter on the text itself | `WHERE text LIKE '%FastAPI%'` |
| `include` | Which fields to return | `SELECT documents, distances` |

> ⚠️ Use `query_embeddings` with **your** `embed()` function, not `query_texts`. `query_texts` would use Chroma's default embedding function (Lesson 04, section 4).

---

## 2. The result shape: lists of lists ⭐ (common confusion)

`query` accepts **many** queries at once, so every field is a **list per query**:

```python
{
  "ids":       [["n1", "n5", "n3"]],                         # ← outer list = queries, inner = results
  "documents": [["FastAPI uses Pydantic...", "Redis is...", "Postgres..."]],
  "metadatas": [[{"topic": "backend", ...}, {...}, {...}]],
  "distances": [[0.31, 0.78, 0.82]],                         # smaller = closer (cosine distance)
  ...
}
```

So for **one** query, always take `[0]`:

```python
ids       = results["ids"][0]
documents = results["documents"][0]
metadatas = results["metadatas"][0]
distances = results["distances"][0]

for doc, meta, dist in zip(documents, metadatas, distances):
    similarity = 1 - dist                                    # cosine distance ➜ similarity (Lesson 03)
    print(f"{similarity:.2f} | {meta['topic']:9} | {doc}")
```

Results are already **sorted**: the closest first.

| | `get` (Lesson 04) | `query` (this lesson) |
|--|-------------------|----------------------|
| Purpose | Fetch by id / filter | Find the most similar |
| Ranking | None | Sorted by distance |
| Shape | Flat lists `["a", "b"]` | Nested lists `[["a", "b"]]` |
| Distances | No | Yes |

---

## 3. A clean helper function

Wrap the messy shape once, then use clean results everywhere:

```python
def search(collection, question: str, k: int = 3, where: dict | None = None) -> list[dict]:
    results = collection.query(
        query_embeddings=embed([question]),
        n_results=k,
        where=where,
        include=["documents", "metadatas", "distances"],
    )
    return [
        {"id": i, "text": d, "metadata": m, "similarity": round(1 - dist, 3)}
        for i, d, m, dist in zip(
            results["ids"][0], results["documents"][0],
            results["metadatas"][0], results["distances"][0],
        )
    ]

for hit in search(notes, "storing data in a database"):
    print(hit)
```

> 💡 This is like a **repository** method in your backend: hide the database details and return clean objects. You'll build a full repository in Lesson 09.

---

## 4. `include`: choose which fields come back

```python
include=["documents", "metadatas", "distances"]    # the usual choice
include=["documents", "metadatas", "distances", "embeddings"]  # also return the vectors (big! only for debugging)
```

`ids` are **always** returned. Don't request `embeddings` unless you need them: 384 numbers per result is a lot of data.

---

## 5. Metadata filters: `where` ⭐

### Simple equality

```python
search(notes, "data storage", where={"topic": "database"})
```

`{"topic": "database"}` is short for `{"topic": {"$eq": "database"}}`.

### All the operators

| Operator | Meaning | Example |
|----------|---------|---------|
| `$eq` | equal | `{"topic": {"$eq": "backend"}}` |
| `$ne` | not equal | `{"topic": {"$ne": "frontend"}}` |
| `$gt` | greater than | `{"year": {"$gt": 2024}}` |
| `$gte` | greater or equal | `{"year": {"$gte": 2025}}` |
| `$lt` | less than | `{"year": {"$lt": 2026}}` |
| `$lte` | less or equal | `{"year": {"$lte": 2025}}` |
| `$in` | in a list | `{"topic": {"$in": ["backend", "database"]}}` |
| `$nin` | not in a list | `{"topic": {"$nin": ["frontend"]}}` |

### Combining: `$and` / `$or`

```python
# backend OR database notes from 2025 onwards
where = {
    "$and": [
        {"topic": {"$in": ["backend", "database"]}},
        {"year": {"$gte": 2025}},
    ]
}
search(notes, "data", where=where)

# frontend OR devops
where = {"$or": [{"topic": "frontend"}, {"topic": "devops"}]}
```

> ⚠️ **Chroma gotcha:** for more than one condition, you **must** use `$and`. A dict with two keys at the top level, like `{"topic": "backend", "year": 2026}`, gives an error.

**SQL comparison:**

| SQL | Chroma `where` |
|-----|----------------|
| `WHERE topic = 'backend'` | `{"topic": "backend"}` |
| `WHERE year >= 2025` | `{"year": {"$gte": 2025}}` |
| `WHERE topic IN ('a','b')` | `{"topic": {"$in": ["a", "b"]}}` |
| `WHERE topic = 'a' AND year > 2024` | `{"$and": [{"topic": "a"}, {"year": {"$gt": 2024}}]}` |
| `WHERE topic = 'a' OR topic = 'b'` | `{"$or": [{"topic": "a"}, {"topic": "b"}]}` |

---

## 6. Text filters: `where_document`

Filter on the **document text** itself (a plain substring match, not by meaning):

```python
notes.query(
    query_embeddings=embed(["web frameworks"]),
    n_results=3,
    where_document={"$contains": "FastAPI"},       # only docs whose text contains "FastAPI"
)

notes.query(
    query_embeddings=embed(["web frameworks"]),
    n_results=3,
    where_document={"$not_contains": "React"},     # exclude docs mentioning React
)
```

You can use `where` and `where_document` **together**.

---

## 7. How filters + similarity work together

```
All records ──► apply where / where_document filters ──► similarity search on what's left ──► top-k
```

The filter narrows the candidates, then the closest matches are returned **from those**.

⚠️ If the filter leaves fewer records than `n_results`, you just get fewer results. That's not an error.

---

## 8. Similarity thresholds: "no good match"

The top result is always **something**, even if it's unrelated! Protect your app with a threshold:

```python
MIN_SIMILARITY = 0.4

hits = [h for h in search(notes, "best biryani recipe") if h["similarity"] >= MIN_SIMILARITY]
if not hits:
    print("No good match found.")
```

The best threshold depends on your model and data. **Test** it: try good and bad questions, look at the scores, and pick a cut-off.

---

## 💻 Practice: search playground

Create `05-vector-databases/code/l05_chroma_search.py`:

1. Create a **fresh** collection `notes_search` (delete it first if it exists) with cosine distance.
2. Add **at least 15 notes** across 4 topics (`backend`, `frontend`, `database`, `devops`) and years 2024–2026.
3. Add the `search()` helper from section 3.
4. Run these searches and print the results:
   - "how to validate user input" (no filter)
   - "how to validate user input" with `where={"topic": "frontend"}`
   - "storing data" with `$and`: topic in [database, backend] and year ≥ 2025
   - "containers" with `where_document={"$contains": "Docker"}`
   - "best biryani recipe" with the threshold check

Starter for a fresh collection:

```python
try:
    client.delete_collection("notes_search")
except Exception:
    pass   # it didn't exist yet

col = client.create_collection(name="notes_search", configuration={"hnsw": {"space": "cosine"}})
```

Run:

```powershell
python 05-vector-databases/code/l05_chroma_search.py
```

---

## 🧪 Exercises

1. **Build and run `l05_chroma_search.py`.** Write the top result and its similarity for each search in *My notes*.
2. **Many queries at once.** Pass **2** questions in one `query` call (`embed(["q1", "q2"])`). Print `len(results["ids"])`. Why is it 2?
3. **Threshold tuning.** Try 5 related questions and 5 unrelated ones ("weather in Goa", "cricket score"…). What similarity cut-off separates them?
4. **The two-key error.** Try `where={"topic": "backend", "year": 2026}`. Read the error. Fix it with `$and`.
5. **Interactive search.** Make a loop: `input()` a question and an optional topic, then print the top 3 with similarities.
6. **Think:** your app has notes from 1,000 users. Which `where` filter must **every** search have? (Lesson 08 goes deeper.)

---

## ❓ Quiz

**Q1. Why is `results["documents"]` a list of lists?**
<details><summary>Answer</summary>Because `query` can take several query vectors at once. The outer list has one entry per query; the inner list holds that query's results.</details>

**Q2. Chroma returns distance 0.25 (cosine). What's the similarity?**
<details><summary>Answer</summary>1 − 0.25 = 0.75.</details>

**Q3. Write a `where` for: topic is "backend" AND year is less than 2026.**
<details><summary>Answer</summary>`{"$and": [{"topic": "backend"}, {"year": {"$lt": 2026}}]}`</details>

**Q4. What's the difference between `where` and `where_document`?**
<details><summary>Answer</summary>`where` filters on metadata fields. `where_document` filters on the document text (e.g. `$contains`).</details>

**Q5. Why use a similarity threshold?**
<details><summary>Answer</summary>The search always returns the "closest" items, even if they're unrelated. A threshold lets you say "no good match" instead of showing wrong results.</details>

**Q6. Why use `query_embeddings` instead of `query_texts`?**
<details><summary>Answer</summary>`query_texts` uses Chroma's built-in embedding function. We store vectors from our own model, so we must embed the query with the same model (the same-model rule).</details>

---

## ✅ Lesson complete when you can

- [ ] Run a similarity search with `query` and read the nested results
- [ ] Convert distances to similarities
- [ ] Use `where` with all the operators, plus `$and` / `$or`
- [ ] Use `where_document` with `$contains`
- [ ] Add a similarity threshold for "no good match"

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 04](04-chromadb-basics.md) · ➡️ Next: [Lesson 06 — pgvector Setup](06-pgvector-setup.md)
