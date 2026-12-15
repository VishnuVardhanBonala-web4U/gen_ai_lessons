# Lesson 03 — How Vector Search Works

> **Goal:** Understand, in simple words, how a vector DB finds the closest vectors fast, and the different ways to measure "closeness".
> **Type:** 📖 Concept + 💻 small practice
> **Time:** ~45 minutes
> **Before:** Lessons 01–02.

---

## 1. The question every search asks

> "Which stored vectors are **closest** to my query vector?"

This is called **nearest neighbour search**. "Find the top 5" is called **k-nearest neighbours (kNN)**, with k = 5.

```
               🟦 "refund policy"
     🟦 "money back"        ⭐ QUERY: "I want my money back"
               🟦 "return an item"

                                          🟥 "reset password"
   🟥 "delivery times"                              🟥 "change email"
```

The 🟦 points are near the ⭐, so they're the answers.

---

## 2. Two ways to search

| | **Exact search (kNN)** | **Approximate search (ANN)** |
|--|----------------------|------------------------------|
| How | Compare with **every** vector | Use an **index** to check only a few promising vectors |
| Accuracy | 100% correct | ~95–99% correct (sometimes misses a true neighbour) |
| Speed | Slow at large scale | Very fast, even with millions |
| Used by | Phase 04 code, small data | Vector databases ⭐ |

**ANN** = **A**pproximate **N**earest **N**eighbour.

### Wait, "approximate" search? Is that OK?

Yes! Think about it:
- Your embeddings are already "approximate meaning".
- If the true #4 result and the true #6 result swap places, the user won't notice.
- In exchange, search goes from **seconds** to **milliseconds**.

**Full-stack analogy:** like a CDN cache. It's sometimes a tiny bit stale, but it's so much faster that it's worth it.

---

## 3. HNSW: the most popular vector index (simple explanation) 🛣️

**HNSW** = **H**ierarchical **N**avigable **S**mall **W**orld. Scary name, simple idea.

### The "highway map" analogy

Imagine travelling from your home to a friend's house in another city:
1. You take the **highway** first (few roads, big jumps) ➜ you get to the right **region** fast.
2. Then **main roads** ➜ the right **area**.
3. Then **small streets** ➜ the exact **house**.

You never check every street in the country. You **zoom in** level by level.

HNSW builds the same thing for vectors:

```
Level 2 (highway)    ●─────────────────●──────────────────●          few vectors, long links
                     │                 │                  │
Level 1 (main roads) ●──────●──────────●──────●───────────●          more vectors
                     │      │          │      │           │
Level 0 (streets)    ●─●─●─●─●─●─●─●─●─●─●─●─●─●─●─●─●─●─●─●          ALL vectors, short links
```

**Search:**
1. Start at the top level. Jump to whichever neighbour is closest to the query.
2. When you can't get closer, go down one level.
3. Repeat until level 0. The closest points found there are your answer.

Result: only a **few hundred** comparisons instead of **millions**. ⚡

### HNSW settings you'll see

| Setting | Meaning | Higher value = |
|---------|---------|----------------|
| `m` | How many links each point has | More accurate, more memory |
| `ef_construction` | How carefully the index is built | Better index, slower to build |
| `ef_search` | How many candidates to check during a search | More accurate, slower search |

> 💡 The defaults are fine for learning. You only tune these when you have millions of vectors and measure a problem.

### Other index types (just know the names)

| Index | Idea |
|-------|------|
| **IVFFlat** | Group vectors into clusters, then search only the closest clusters |
| **Flat** | No index: brute force (exact) |
| **PQ** (product quantization) | Compress vectors to save memory |

---

## 4. Recall vs speed (the trade-off)

**Recall** = "out of the true top 10, how many did the ANN search find?"

```
True top 10:  A B C D E F G H I J
ANN found:    A B C D E F G H I K      ➜ recall = 9/10 = 90%
```

| More accurate (higher recall) | Faster |
|------------------------------|--------|
| Higher `ef_search`, higher `m` | Lower `ef_search`, lower `m` |

For most apps, **recall of 95%+ is great**.

---

## 5. Measuring closeness: 3 distance metrics ⭐

How do we measure "how close" two vectors are? There are 3 common ways.

### a) Cosine (the most common for text) 📐

Measures the **angle** between two vectors (the direction), not their length.

| Name | Range | Meaning |
|------|-------|---------|
| **Cosine similarity** | -1 to 1 | 1 = same direction (same meaning) |
| **Cosine distance** = 1 − similarity | 0 to 2 | 0 = same meaning |

⚠️ **Watch out:** databases usually return a **distance** (smaller = closer), but Phase 04 used **similarity** (bigger = closer).

```
similarity = 1 - cosine_distance
```

### b) Dot product (inner product) ✖️

Multiply the numbers pairwise and add them up.
- Bigger = more similar.
- **If the vectors are normalized (length 1), the dot product equals cosine similarity**, and it's faster to compute.

### c) Euclidean distance (L2) 📏

The straight-line distance between two points (school geometry: √((x₁−x₂)² + …)).
- Smaller = closer.
- For normalized vectors, it gives the **same ranking** as cosine.

### Which one should I use?

| Situation | Use |
|-----------|-----|
| Text embeddings (sentence-transformers, most APIs) | **Cosine** ⭐ (safe default) |
| Vectors already normalized and you want speed | Dot product |
| The model's documentation says L2 | L2 |

> 💡 **Rule:** use the metric the embedding model was trained for. For `all-MiniLM-L6-v2`, that's **cosine**.

### The names in each tool

| Metric | ChromaDB `space` | pgvector operator | pgvector index ops |
|--------|------------------|-------------------|--------------------|
| Cosine distance | `"cosine"` | `<=>` | `vector_cosine_ops` |
| Inner product | `"ip"` | `<#>` (returns the **negative** inner product) | `vector_ip_ops` |
| L2 distance | `"l2"` (Chroma's default!) | `<->` | `vector_l2_ops` |

You'll use these in Lessons 04–07.

---

## 💻 Practice: compute the 3 metrics yourself

Create `05-vector-databases/code/l03_distances.py`:

```python
import numpy as np
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")

texts = ["I want my money back", "How can I get a refund?", "How do I reset my password?"]
vectors = model.encode(texts)          # NOT normalized yet
query, refund, password = vectors

def cosine_similarity(a, b):
    return float(np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b)))

def cosine_distance(a, b):
    return 1 - cosine_similarity(a, b)

def dot_product(a, b):
    return float(np.dot(a, b))

def l2_distance(a, b):
    return float(np.linalg.norm(a - b))

print("Vector length (norm) of query:", round(float(np.linalg.norm(query)), 3))
print()
for name, other in [("refund", refund), ("password", password)]:
    print(f"query vs {name}:")
    print(f"  cosine similarity : {cosine_similarity(query, other):.3f}   (bigger = closer)")
    print(f"  cosine distance   : {cosine_distance(query, other):.3f}   (smaller = closer)")
    print(f"  dot product       : {dot_product(query, other):.3f}   (bigger = closer)")
    print(f"  L2 distance       : {l2_distance(query, other):.3f}   (smaller = closer)")
```

Run:

```powershell
python 05-vector-databases/code/l03_distances.py
```

👀 Check: do **all 4** numbers agree that "refund" is closer than "password"?

---

## 🧪 Exercises

1. **Run `l03_distances.py`** and write the numbers in *My notes*.
2. **Normalize.** Change `model.encode(texts)` to `model.encode(texts, normalize_embeddings=True)`. Now compare `dot_product` with `cosine_similarity`. What do you notice? (They should be equal!)
3. **Convert.** A database returns a cosine **distance** of `0.18`. What is the cosine **similarity**? Is this a good match?
4. **Recall.** The true top 5 is `[A, B, C, D, E]` and the ANN search returned `[A, C, B, F, E]`. What is the recall?
5. **Highway map.** Explain HNSW to a friend using your own analogy (a library? a city? a company org chart?).

---

## ❓ Quiz

**Q1. What does ANN stand for, and why do vector DBs use it?**
<details><summary>Answer</summary>Approximate Nearest Neighbour. It's much faster than exact search, and the small loss in accuracy is usually not noticeable.</details>

**Q2. Explain HNSW in one sentence.**
<details><summary>Answer</summary>A layered graph of vectors where search starts on a sparse "highway" level and zooms down level by level to the closest vectors, checking only a few of them.</details>

**Q3. Cosine distance is 0.1. Is that close or far?**
<details><summary>Answer</summary>Close. Distance near 0 = very similar (similarity = 1 − 0.1 = 0.9).</details>

**Q4. When are dot product and cosine similarity the same?**
<details><summary>Answer</summary>When the vectors are normalized (length 1).</details>

**Q5. What is ChromaDB's default distance metric, and what should you use for text?**
<details><summary>Answer</summary>The default is L2. For text embeddings, set it to cosine (Lesson 04 shows how).</details>

**Q6. What does `<=>` mean in pgvector?**
<details><summary>Answer</summary>Cosine distance.</details>

<details><summary>Exercise answers</summary>

3) Similarity = 1 − 0.18 = 0.82, a good match.

4) A, B, C and E are found; D is missing ➜ recall = 4/5 = 80%.
</details>

---

## ✅ Lesson complete when you can

- [ ] Explain exact search vs ANN, and why ANN is OK
- [ ] Explain HNSW with the highway map analogy
- [ ] Explain recall and the recall-vs-speed trade-off
- [ ] Explain cosine, dot product and L2, and which to use for text
- [ ] Convert between cosine distance and similarity

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 02](02-what-gets-stored.md) · ➡️ Next: [Lesson 04 — ChromaDB Basics](04-chromadb-basics.md)
