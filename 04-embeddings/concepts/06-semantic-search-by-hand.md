# Lesson 06 — Semantic Search by Hand

> **Goal:** Build a real semantic search engine in plain Python: top-k results, scores and a "no good match" threshold.
> **Type:** 💻 Practice
> **Time:** ~1 hour
> **Before:** Lessons 01–05 are done.

---

## 1. The plan

Semantic search always has **two steps**:

```
STEP 1: INDEX (once, at startup)              STEP 2: SEARCH (every query)
────────────────────────────────              ────────────────────────────
documents ──► encode ──► store vectors        query ──► encode ──► compare with ALL stored vectors
                                                                    ──► sort by score
                                                                    ──► return top k
```

**Full-stack analogy:**
- Step 1 = building a database **index** (slow, done once)
- Step 2 = running a **query** against that index (fast, done often)

This exact 2-step pattern comes back in vector databases (Phase 05) and RAG (Phase 06). Learn it well here.

---

## 2. Version 1: find the single best match

Create `04-embeddings/code/l06_semantic_search.py`:

```python
from sentence_transformers import SentenceTransformer, util

model = SentenceTransformer("all-MiniLM-L6-v2")

# ---------- STEP 1: INDEX (once) ----------
faqs = [
    "How can I get a refund?",
    "How do I reset my password?",
    "What are your delivery times?",
    "How do I change my email address?",
    "Do you offer cash on delivery?",
    "How can I track my order?",
    "Can I cancel my order after placing it?",
    "Do you ship internationally?",
]
faq_vectors = model.encode(faqs)           # shape (8, 384)

# ---------- STEP 2: SEARCH (each query) ----------
query = "I want my money back"
query_vector = model.encode(query)         # shape (384,)

scores = util.cos_sim(query_vector, faq_vectors)[0]   # 8 scores, one per FAQ
best_index = scores.argmax().item()

print("Query:", query)
print("Best match:", faqs[best_index])
print("Score:", round(scores[best_index].item(), 3))
```

Run:

```powershell
python 04-embeddings/code/l06_semantic_search.py
```

Expected: **"How can I get a refund?"**, with no shared words. 🎉

### Line by line

| Code | Meaning |
|------|---------|
| `faq_vectors = model.encode(faqs)` | Index step: embed every FAQ **once** |
| `query_vector = model.encode(query)` | Embed the user's question with the **same** model |
| `util.cos_sim(query_vector, faq_vectors)` | Compares the query with every FAQ. Shape `(1, 8)` |
| `[0]` | Takes the first (only) row ➜ 8 scores |
| `scores.argmax()` | The **index** of the highest score |
| `.item()` | Converts the tensor to a normal Python number |

---

## 3. Version 2: top-k results

Usually you want the **top 3** (or 5), not just 1. That's called **top-k**.

```python
import torch

def search(query: str, k: int = 3) -> list[tuple[str, float]]:
    query_vector = model.encode(query)
    scores = util.cos_sim(query_vector, faq_vectors)[0]
    top = torch.topk(scores, k=min(k, len(faqs)))     # the k highest scores + their positions
    return [(faqs[i], round(s, 3)) for s, i in zip(top.values.tolist(), top.indices.tolist())]

for faq, score in search("when will my parcel arrive", k=3):
    print(f"{score:.3f}  {faq}")
```

| Code | Meaning |
|------|---------|
| `torch.topk(scores, k=3)` | Returns the 3 highest values **and** their positions |
| `top.values` | The scores, highest first |
| `top.indices` | Which FAQ each score belongs to |
| `min(k, len(faqs))` | Don't ask for more results than there are FAQs |

### Same thing with numpy (if you prefer)

```python
import numpy as np

scores_np = scores.numpy()
top_indices = np.argsort(scores_np)[::-1][:3]     # sort ascending, reverse, take 3
for i in top_indices:
    print(f"{scores_np[i]:.3f}  {faqs[i]}")
```

---

## 4. Version 3: a "no good match" threshold ⭐

What if the user asks something your FAQs don't cover?

```python
search("What is the capital of France?")
```

It **still** returns 3 results, the "least bad" ones, with low scores.
Showing those is confusing for users. So we add a **threshold**: if the best score is too low, say "I don't know".

```python
THRESHOLD = 0.45   # tune this with your own data!

def search_with_threshold(query: str, k: int = 3) -> list[tuple[str, float]]:
    results = search(query, k)
    return [(faq, score) for faq, score in results if score >= THRESHOLD]

results = search_with_threshold("What is the capital of France?")
if not results:
    print("😕 Sorry, no good match found. Try asking differently or contact support.")
```

### How to choose the threshold

There's no magic number. Do this:

1. Write ~10 queries that **should** match (and note the right FAQ for each).
2. Write ~10 queries that **should NOT** match anything.
3. Print the best score for all 20.
4. Pick a threshold **between** the two groups.

```
Should match:      0.81  0.74  0.69  0.62  0.58  0.55 ...
Should NOT match:  0.31  0.28  0.22  0.18  0.12 ...
                              ▲
                    threshold ≈ 0.45 (somewhere in the gap)
```

This is your first **eval** (evaluation), a skill you'll use a lot in Phase 11!

---

## 5. Version 4: the built-in shortcut

`sentence-transformers` has a helper that does top-k search for you:

```python
hits = util.semantic_search(model.encode(["I forgot my login"]), faq_vectors, top_k=3)

for hit in hits[0]:                      # hits[0] = results for the first query
    print(f"{hit['score']:.3f}  {faqs[hit['corpus_id']]}")
```

| Field | Meaning |
|-------|---------|
| `corpus_id` | Position of the document in your list |
| `score` | Cosine similarity |

It's good to know, but **you** now understand what it does inside. 💪

---

## 6. Keyword vs semantic: the big comparison 🔥

Remember `l02_keyword_search.py` from Lesson 02? Let's run the **same queries** both ways.

```python
def keyword_search(query: str, documents: list[str]) -> list[str]:
    query_words = set(query.lower().replace("?", "").split())
    return [d for d in documents if query_words & set(d.lower().replace("?", "").split())]

queries = [
    "refund",
    "I want my money back",
    "I forgot my login",
    "when will my parcel arrive",
    "how do I",
]

for q in queries:
    kw = keyword_search(q, faqs)
    sem = search(q, k=1)[0]
    print(f"\n🔎 {q}")
    print(f"   keyword : {kw[:2] if kw else '❌ nothing'}")
    print(f"   semantic: {sem[0]}  ({sem[1]})")
```

👀 Write the results in *My notes*. This comparison is the whole reason embeddings exist.

---

## 7. Interactive search (try your own questions)

Add a loop at the end of your file:

```python
print("\nAsk anything (type 'quit' to exit)")
while True:
    q = input("\n🔎 ").strip()
    if q.lower() == "quit":
        break
    results = search_with_threshold(q, k=3)
    if not results:
        print("   😕 No good match.")
    for faq, score in results:
        print(f"   {score:.3f}  {faq}")
```

---

## 8. How fast is this?

Comparing one query against N vectors is very fast for small N:

| Number of documents | Brute-force search speed (rough) |
|---------------------|----------------------------------|
| 100 | instant |
| 10,000 | still fast (milliseconds) |
| 1,000,000 | slow, and lots of memory |

For millions of documents, you need a **vector database** with special indexes. That's exactly Phase 05. 🙂

---

## 🧪 Exercises

1. **Run all versions** (1–4) and make sure you understand each line.
2. **Grow the FAQ list** to 20 questions (use real questions from any website's FAQ page).
3. **Threshold eval.** Do the "10 should match + 10 should not match" experiment from section 4. Write your chosen threshold and the reason in *My notes*.
4. **Return answers, not just questions.** Change `faqs` into a list of dicts: `{"question": ..., "answer": ...}`. Embed only the **questions**, but return the **answer** of the best match.
5. **Embed question + answer.** Now embed `question + " " + answer` instead of only the question. Do the results get better or worse? Why might that be?
6. **Big comparison.** Run section 6 and paste the output into *My notes*.

---

## ❓ Quiz

**Q1. What are the 2 steps of semantic search?**
<details><summary>Answer</summary>1) Index: embed all documents once and store the vectors. 2) Search: embed the query, compare it with all the stored vectors, sort, return top k.</details>

**Q2. What does `torch.topk(scores, k=3)` return?**
<details><summary>Answer</summary>The 3 highest scores (`.values`) and their positions (`.indices`).</details>

**Q3. Why do we need a threshold?**
<details><summary>Answer</summary>Search always returns something, even for unrelated questions. A threshold lets the app say "no good match" instead of showing wrong results.</details>

**Q4. How do you choose a threshold?**
<details><summary>Answer</summary>Test with queries that should match and queries that shouldn't, look at the scores, and pick a value in the gap between the two groups.</details>

**Q5. Why does brute-force search get slow with millions of documents?**
<details><summary>Answer</summary>It compares the query with every single vector. That's a lot of math and memory, so vector databases use smarter indexes (Phase 05).</details>

---

## ✅ Lesson complete when you can

- [ ] Build semantic search from scratch (index + search)
- [ ] Return top-k results with scores
- [ ] Choose a threshold using test queries
- [ ] Show a side-by-side keyword vs semantic comparison

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 05](05-first-embeddings.md) · ➡️ Next: [Lesson 07 — Choosing an Embedding Model](07-choosing-embedding-models.md)
