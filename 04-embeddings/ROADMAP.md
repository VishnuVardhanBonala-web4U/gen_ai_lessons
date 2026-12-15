# Phase 04 — Embeddings

> **Goal:** Turn text into numbers that capture **meaning**, so you can search by meaning instead of keywords.
> **Time:** 4–5 days
> **This is the foundation of RAG.** Don't skip it.

> 📚 **Full lessons (study from these):** [concepts/README.md](concepts/README.md). Nine detailed lessons with code, exercises, quizzes and a notes space.
> This file is only the short overview.

---

## Step 1 — The problem (concept)

A SQL `LIKE '%refund%'` search won't find *"How do I get my money back?"*
The words are different, but the **meaning** is the same.

Embeddings solve this.

---

## Step 2 — What is an embedding? (concept)

An embedding is a **list of numbers (a vector)** that represents the meaning of a text.

```
"I love dogs"        → [0.12, -0.45, 0.88, ... ]   (384 numbers)
"I adore puppies"    → [0.11, -0.43, 0.85, ... ]   ← very close!
"Tax filing deadline"→ [-0.70, 0.22, -0.10, ...]   ← far away
```

**Analogy:** every text gets a GPS location on a "map of meaning".
Similar meanings sit near each other on that map.

---

## Step 3 — Similarity (concept)

To compare two embeddings we use **cosine similarity**:

| Score | Meaning |
|-------|---------|
| ~1.0 | Same meaning |
| ~0.5 | Somewhat related |
| ~0 | Unrelated |

You don't need the math. Just know: **higher = more similar**.

---

## Step 4 — Setup (practical)

We'll use a **free, local** model, so there's no API key and no cost:

```bash
pip install sentence-transformers
```

> Note: Claude generates text but doesn't provide an embeddings API. That's normal: apps often mix providers.
> Other embedding options: Voyage AI, OpenAI embeddings, Cohere. The concepts are identical.

---

## Step 5 — Your first embeddings (practical)

```python
from sentence_transformers import SentenceTransformer, util

model = SentenceTransformer("all-MiniLM-L6-v2")   # small and fast, 384 dimensions

sentences = ["I love dogs", "I adore puppies", "Tax filing deadline"]
embeddings = model.encode(sentences)

print(embeddings.shape)   # (3, 384) → 3 sentences, 384 numbers each

print(util.cos_sim(embeddings[0], embeddings[1]))  # high  (dogs vs puppies)
print(util.cos_sim(embeddings[0], embeddings[2]))  # low   (dogs vs taxes)
```

---

## Step 6 — Semantic search, by hand (practical) ⭐

```python
faqs = [
    "How do I reset my password?",
    "How can I get a refund?",
    "What are your delivery times?",
    "How do I change my email address?",
]
faq_vectors = model.encode(faqs)

query = "I want my money back"
query_vector = model.encode(query)

scores = util.cos_sim(query_vector, faq_vectors)[0]
best = scores.argmax().item()
print("Best match:", faqs[best], "score:", round(scores[best].item(), 2))
# → "How can I get a refund?"
```

Notice: the words "refund" and "money back" never overlap, and it still matches. That's the power of embeddings.

---

## Step 7 — Important details (concept)

| Concept | What to know |
|---------|-------------|
| **Dimensions** | Length of the vector (384, 768, 1024…). More dimensions = more detail, more storage. |
| **Same model rule** | Always embed documents **and** queries with the **same model**. Mixing models gives garbage results. |
| **Max input length** | Embedding models have a token limit, so long docs must be split (**chunking**, see Phase 06). |
| **Cost** | Embed documents **once** and store them. Only embed the query at search time. |

---

## 🏗️ Mini Project — Semantic FAQ Search API

1. Load ~30 FAQs (question + answer) from a JSON file.
2. Embed all questions when the app starts.
3. `GET /search?q=...` returns the top 3 matches with scores.
4. Bonus: if the best score is under 0.4, return "No good match found".

---

## ✅ Done when you can explain

- [ ] What an embedding is (in one sentence)
- [ ] Why semantic search beats keyword search
- [ ] What cosine similarity tells you
- [ ] Why you must use the same model for documents and queries

➡️ Next: [Phase 05 — Vector Databases](../05-vector-databases/ROADMAP.md)
