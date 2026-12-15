# Lesson 08 — Practical Patterns

> **Goal:** Learn the everyday patterns for embeddings in real apps: batch encoding, caching vectors to disk, finding duplicates, grouping similar texts, and "similar items".
> **Type:** 💻 Practice
> **Time:** ~1 hour
> **Before:** Lessons 01–07 are done.

---

## Pattern 1 — Batch encoding (fast)

### ❌ Slow: one at a time

```python
vectors = [model.encode(text) for text in texts]     # one call per text
```

### ✅ Fast: the whole list at once

```python
vectors = model.encode(texts, batch_size=64, show_progress_bar=True)
```

| Parameter | Meaning |
|-----------|---------|
| `batch_size=64` | How many texts the model processes together (the default is 32). Bigger = faster, but uses more memory. |
| `show_progress_bar=True` | Shows a progress bar for big lists |

**Full-stack analogy:** it's like a bulk `INSERT` of 1,000 rows instead of 1,000 single `INSERT`s.

### Measure it yourself

Create `04-embeddings/code/l08_patterns.py`:

```python
import time
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")
texts = [f"This is sample sentence number {i} about online shopping." for i in range(500)]

start = time.perf_counter()
one_by_one = [model.encode(t) for t in texts]
print(f"One by one: {time.perf_counter() - start:.2f}s")

start = time.perf_counter()
batched = model.encode(texts, batch_size=64)
print(f"Batched:    {time.perf_counter() - start:.2f}s")
```

👀 Batching is usually **several times faster**.

---

## Pattern 2 — Cache vectors to disk (embed once, reuse forever) ⭐

Embedding 10,000 documents every time your app starts is a waste. Embeddings are **deterministic** (Lesson 05), so:
1. Embed once
2. Save the vectors to a file
3. Next time, **load** them in milliseconds

```python
import hashlib
import json
from pathlib import Path

import numpy as np
from sentence_transformers import SentenceTransformer

MODEL_NAME = "all-MiniLM-L6-v2"
CACHE_DIR = Path(__file__).parent / "embedding_cache"
CACHE_DIR.mkdir(exist_ok=True)

model = SentenceTransformer(MODEL_NAME)

def cache_key(texts: list[str], model_name: str) -> str:
    """A fingerprint of (model + texts). If either changes, the key changes."""
    raw = json.dumps({"model": model_name, "texts": texts}, ensure_ascii=False)
    return hashlib.sha256(raw.encode("utf-8")).hexdigest()[:16]

def embed_with_cache(texts: list[str]) -> np.ndarray:
    path = CACHE_DIR / f"{cache_key(texts, MODEL_NAME)}.npy"
    if path.exists():
        print("⚡ Loaded from cache:", path.name)
        return np.load(path)
    print("🐢 Embedding (not cached yet)...")
    vectors = model.encode(texts, normalize_embeddings=True, batch_size=64)
    np.save(path, vectors)
    return vectors

faqs = ["How can I get a refund?", "How do I reset my password?", "What are your delivery times?"]
v1 = embed_with_cache(faqs)   # 🐢 the first time
v2 = embed_with_cache(faqs)   # ⚡ the second time
```

| Code | Meaning |
|------|---------|
| `hashlib.sha256(...)` | Makes a unique "fingerprint" of the model name + texts |
| Model name in the key | **Same-model rule** (Lesson 07): a new model must never reuse old vectors |
| `np.save(path, vectors)` | Saves the numpy array to a `.npy` file |
| `np.load(path)` | Loads it back, exactly the same |

> Add `embedding_cache/` to `.gitignore`. Cached files can always be re-created.

> 💡 This is a "poor man's vector database". In Phase 05, a real vector DB stores vectors **and** text **and** metadata, and searches fast. Same idea, more power.

---

## Pattern 3 — Find duplicates 🔁

Support teams get the same question many times, in different words. Embeddings find them.

```python
from sentence_transformers import SentenceTransformer, util

model = SentenceTransformer("all-MiniLM-L6-v2")

tickets = [
    "My payment failed but money was deducted",
    "Amount debited from my account but order not placed",
    "How do I change my delivery address?",
    "I want to update the shipping address for my order",
    "The app crashes when I open my cart",
    "Cart page closes the app immediately",
    "Do you sell gift cards?",
]

pairs = util.paraphrase_mining(model, tickets)     # every pair, sorted by score (highest first)

print("Likely duplicates:")
for score, i, j in pairs:
    if score >= 0.6:                               # tune this threshold!
        print(f"  {score:.2f}  |  {tickets[i]}  ⟷  {tickets[j]}")
```

`util.paraphrase_mining` compares **every pair** and returns `[score, i, j]` lists, highest score first.

**Real uses:** merge duplicate tickets, de-duplicate product listings, find copied content.

---

## Pattern 4 — Group similar texts (clustering) 🗂️

You have 1,000 customer reviews. What are people talking about? Group them by meaning:

```python
from sentence_transformers import SentenceTransformer, util

model = SentenceTransformer("all-MiniLM-L6-v2")

reviews = [
    "Delivery was super fast!", "Got my parcel in 2 days", "Shipping was quick",
    "The product quality is bad", "Item broke after one use", "Poor quality material",
    "Customer support was helpful", "Support team solved my issue", "Great help from the agent",
    "Price is too high", "Too expensive for what it is",
]

embeddings = model.encode(reviews, convert_to_tensor=True, normalize_embeddings=True)
groups = util.community_detection(embeddings, threshold=0.5, min_community_size=2)

for n, group in enumerate(groups, start=1):
    print(f"\n📁 Group {n}:")
    for idx in group:
        print("   -", reviews[idx])
```

| Parameter | Meaning |
|-----------|---------|
| `threshold=0.5` | How similar texts must be to land in the same group |
| `min_community_size=2` | Ignore "groups" with only 1 text |

👀 You should see groups like "delivery", "quality", "support" and "price". Nobody labelled them by hand! 🎉

> Next step (later): send each group to Claude and ask *"Give this group of reviews a short topic name"*. Embeddings + LLM together = automatic topic reports.

---

## Pattern 5 — "Similar items" recommendations 🛍️

"Customers who viewed this also liked…" is just **semantic search where the query is an item**:

```python
products = [
    "Wireless Bluetooth earbuds with noise cancellation",
    "Over-ear headphones with deep bass",
    "Stainless steel water bottle 1L",
    "Insulated coffee mug for travel",
    "USB-C fast charging cable",
    "Portable power bank 20000mAh",
]
vectors = model.encode(products, normalize_embeddings=True)

def similar_products(index: int, k: int = 2) -> list[str]:
    scores = util.cos_sim(vectors[index], vectors)[0]
    scores[index] = -1                          # don't recommend the same product
    best = scores.argsort(descending=True)[:k]
    return [products[i] for i in best.tolist()]

print("Similar to:", products[0])
for p in similar_products(0):
    print("   ➜", p)
```

---

## Performance & cost tips 💡

| Tip | Why |
|-----|-----|
| Load the model **once** (at app startup) | Loading takes seconds and hundreds of MB of RAM |
| **Batch** your encodes | Several times faster |
| **Cache** document vectors | Embed once, reuse forever |
| Embed documents **offline**, queries **online** | Only 1 short encode per user request |
| Always `normalize_embeddings=True` | Faster dot-product search, consistent scores |
| Store the **model name** with your vectors | So you know when to re-embed (same-model rule) |
| CPU is fine for learning | A GPU makes big batches much faster, but it's optional |
| Millions of vectors? Use a **vector DB** | Brute force gets slow and memory-heavy (Phase 05) |

---

## 🧪 Exercises

1. **Batching.** Run the Pattern 1 timing test. Write both times in *My notes*. Try `batch_size=8` and `batch_size=128` too.
2. **Caching.** Build `embed_with_cache`. Run it twice and see 🐢 then ⚡. Then add one FAQ to the list and run again. What happens, and why?
3. **Duplicates.** Add 5 more tickets (2 of them duplicates in different words). Does `paraphrase_mining` find them? What threshold works best?
4. **Clustering.** Write 15 reviews about a food-delivery app and cluster them. Try `threshold` values 0.4, 0.5 and 0.6. Which gives the best groups?
5. **Recommendations.** Add 6 more products and test `similar_products` for 3 different items. Are the recommendations sensible?
6. **Challenge.** Combine Pattern 2 with the interactive search from Lesson 06 (section 7): load cached FAQ vectors and run a search loop that starts instantly.

---

## ❓ Quiz

**Q1. Why is batch encoding faster?**
<details><summary>Answer</summary>The model processes many texts together in one go, which uses the hardware much more efficiently than one call per text (like bulk INSERT vs single INSERTs).</details>

**Q2. Why is it safe to cache embeddings?**
<details><summary>Answer</summary>Embeddings are deterministic: the same text + the same model always gives the same vector.</details>

**Q3. Why include the model name in the cache key?**
<details><summary>Answer</summary>Because of the same-model rule. If you change the model, the old vectors are invalid and must not be reused.</details>

**Q4. What does `util.paraphrase_mining` return?**
<details><summary>Answer</summary>A list of [score, i, j] for pairs of texts, sorted from most to least similar.</details>

**Q5. How is "similar products" related to semantic search?**
<details><summary>Answer</summary>It's the same thing, except the "query" is an existing item's embedding instead of a user's question.</details>

---

## ✅ Lesson complete when you can

- [ ] Batch-encode and explain why it's faster
- [ ] Cache embeddings to disk and load them back
- [ ] Find duplicate texts with `paraphrase_mining`
- [ ] Group texts with `community_detection`
- [ ] Build a "similar items" function

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 07](07-choosing-embedding-models.md) · ➡️ Next: [Lesson 09 — Mini Project](09-mini-project-semantic-faq.md)
