# Lesson 07 — Choosing an Embedding Model

> **Goal:** Understand what makes embedding models different, so you can pick the right one: dimensions, max length, normalization, languages, local vs API.
> **Type:** 📖 Concept + 💻 practice
> **Time:** ~45 minutes
> **Before:** Lessons 01–06 are done.

---

## 1. There are MANY embedding models

`all-MiniLM-L6-v2` is just one model: small, fast and good for learning.
There are hundreds of others. They differ in:

| Property | What it means | Why you care |
|----------|---------------|--------------|
| **Dimensions** | How many numbers per vector (384, 768, 1024, 1536…) | More = more detail, but more storage and slower search |
| **Max input length** | The longest text it reads (in tokens) | Longer text gets **cut off** silently |
| **Languages** | English only, or many languages | Matters for Hindi, Telugu, Hinglish users |
| **Quality** | How well it captures meaning | Better search results |
| **Size / speed** | MB on disk, speed on your CPU | Small = fast on a laptop |
| **Where it runs** | Locally (free) or via an API (paid) | Cost, privacy, ops work |

---

## 2. Dimensions

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")
print(model.get_sentence_embedding_dimension())    # 384
```

**Storage math** (each number is a 4-byte float):

```
1 vector of 384 dims   = 384 × 4 bytes  ≈ 1.5 KB
1,000,000 vectors      ≈ 1.5 GB
1 vector of 1536 dims  = 1536 × 4 bytes ≈ 6 KB
1,000,000 vectors      ≈ 6 GB
```

More dimensions isn't automatically better. Pick by **testing quality on your own data**.

---

## 3. Max input length: the silent cut-off ⚠️ important

Every embedding model has a **maximum input length**:

```python
print(model.max_seq_length)    # 256 tokens for all-MiniLM-L6-v2
```

If your text is longer, the model **only reads the beginning** and **ignores the rest**. No error, no warning. 😱

```
A 3-page document (2,000 tokens)
┌──────────────────┬────────────────────────────────────────────────┐
│ first 256 tokens │ ......... the rest is IGNORED ................ │
│ ✅ embedded      │ ❌ never seen by the model                     │
└──────────────────┴────────────────────────────────────────────────┘
```

**This is exactly why "chunking" exists** (Phase 06 RAG): we split long documents into small pieces, and each piece is embedded separately, so nothing is lost.

### Prove it

```python
from sentence_transformers import SentenceTransformer, util

model = SentenceTransformer("all-MiniLM-L6-v2")

filler = "This paragraph talks about general company history and office locations. " * 40
important = "The refund window is 30 days from the date of delivery."

long_doc_end = filler + important          # important info at the END
long_doc_start = important + " " + filler  # important info at the START

query = "How many days do I have to get a refund?"
q, end, start = model.encode([query, long_doc_end, long_doc_start])

print("Info at START:", round(util.cos_sim(q, start).item(), 3))
print("Info at END:  ", round(util.cos_sim(q, end).item(), 3))
```

👀 The "info at END" score is much lower: the model never saw the refund sentence!

---

## 4. The same-model rule ⭐ never break this

**Documents and queries MUST be embedded with the SAME model.**

Each model makes its own "map of meaning" (Lesson 03). A vector from model A means nothing on model B's map.

```python
from sentence_transformers import SentenceTransformer, util

model_a = SentenceTransformer("all-MiniLM-L6-v2")        # 384 dims
model_b = SentenceTransformer("all-mpnet-base-v2")       # 768 dims

doc = model_a.encode("How can I get a refund?")
query = model_b.encode("I want my money back")

util.cos_sim(doc, query)    # ❌ ERROR: shapes (384,) and (768,) don't match
```

Even worse: if two models had the **same** number of dimensions, there would be **no error**, just **garbage results**. 😱

**Real-world consequence:** if you ever **change** your embedding model, you must **re-embed all your documents**. Plan for this (store the model name next to your vectors!).

---

## 5. Normalization: `normalize_embeddings=True`

Remember Lesson 04: normalized vectors (length 1) make **cosine = dot product**.

```python
vectors = model.encode(["hello", "world"], normalize_embeddings=True)

import numpy as np
print(np.linalg.norm(vectors[0]))   # 1.0
```

Why use it:
- Dot product is faster than cosine, and many vector DBs prefer it.
- Scores are consistent and easy to compare.

**Good habit:** always use `normalize_embeddings=True`, and use it the **same way** for documents and queries.

---

## 6. Multilingual models (Hindi, Telugu, Hinglish…)

`all-MiniLM-L6-v2` is trained mostly on **English**. For other languages, use a **multilingual** model:

```python
from sentence_transformers import SentenceTransformer, util

multi = SentenceTransformer("paraphrase-multilingual-MiniLM-L12-v2")   # 384 dims, 50+ languages

texts = [
    "Where is my order?",            # English
    "मेरा ऑर्डर कहाँ है?",              # Hindi
    "నా ఆర్డర్ ఎక్కడ ఉంది?",           # Telugu
    "How do I reset my password?",   # English, different topic
]
vectors = multi.encode(texts, normalize_embeddings=True)

print("English vs Hindi:   ", round(util.cos_sim(vectors[0], vectors[1]).item(), 3))
print("English vs Telugu:  ", round(util.cos_sim(vectors[0], vectors[2]).item(), 3))
print("English vs password:", round(util.cos_sim(vectors[0], vectors[3]).item(), 3))
```

🔥 **Cross-language search:** a Hindi question can find an English FAQ, because they share the same "map of meaning".

Run the same texts with `all-MiniLM-L6-v2` and compare. The English-only model usually scores Hindi/Telugu much worse.

---

## 7. Local models vs API models

| | Local (sentence-transformers) | API (Voyage AI, OpenAI, Cohere, …) |
|--|------------------------------|-------------------------------------|
| Cost | Free (your CPU/GPU) | Pay per token (usually cheap) |
| Setup | `pip install`, model download | API key, HTTP calls |
| Quality | Good (great for learning) | Often higher quality, longer inputs |
| Privacy | Data never leaves your machine | Data goes to the provider |
| Speed at scale | Limited by your hardware | Scales on their servers |
| Ops work | You run it | They run it |

Some popular API providers:

| Provider | Notes |
|----------|-------|
| **Voyage AI** | Strong retrieval models, recommended in Anthropic's docs for use with Claude |
| **OpenAI** | `text-embedding-3-small` / `text-embedding-3-large` |
| **Cohere** | `embed` models, strong multilingual options |
| **Google** | Gemini embedding models |

> ℹ️ **Claude doesn't have an embeddings API.** That's normal: real apps often use one provider for embeddings and another for the chat LLM. The **concepts are identical**. Only the function that makes the vector changes.

---

## 8. How to choose (a simple decision guide)

```
Learning / prototype?                         ➜ all-MiniLM-L6-v2 (local, fast, free)
Users write in Hindi / Telugu / mixed?        ➜ a multilingual model
Better quality, still local?                  ➜ a bigger model (e.g. all-mpnet-base-v2, 768 dims)
Production, large scale, best quality?        ➜ an API provider (test 2–3 on YOUR data)
Strict privacy (data can't leave the server)? ➜ local model on your own server
```

**Golden rule:** don't trust leaderboards blindly. Build a small test set (like the threshold test in Lesson 06) and **measure** on **your** data.

> 📊 The **MTEB leaderboard** (on Hugging Face) compares many embedding models. It's a good starting point for a shortlist, not the final answer.

---

## 💻 Practice: compare models

Create `04-embeddings/code/l07_models.py`:

```python
import time
from sentence_transformers import SentenceTransformer, util

faqs = [
    "How can I get a refund?",
    "How do I reset my password?",
    "What are your delivery times?",
    "How can I track my order?",
]
queries = ["I want my money back", "I forgot my login", "when will my parcel arrive"]

for name in ["all-MiniLM-L6-v2", "all-mpnet-base-v2", "paraphrase-multilingual-MiniLM-L12-v2"]:
    model = SentenceTransformer(name)
    start = time.perf_counter()
    faq_vecs = model.encode(faqs, normalize_embeddings=True)
    query_vecs = model.encode(queries, normalize_embeddings=True)
    seconds = time.perf_counter() - start

    print(f"\n=== {name} | dims={model.get_sentence_embedding_dimension()} "
          f"| max_len={model.max_seq_length} | {seconds:.2f}s ===")
    scores = util.cos_sim(query_vecs, faq_vecs)
    for i, q in enumerate(queries):
        best = scores[i].argmax().item()
        print(f"  {q:30} ➜ {faqs[best]}  ({scores[i][best].item():.3f})")
```

> ⏬ The first run downloads 2 more models (`all-mpnet-base-v2` is ~420 MB). Be patient.

---

## 🧪 Exercises

1. **Run `l07_models.py`.** For each model, write down the dimensions, max length, speed, and whether all 3 queries found the right FAQ.
2. **Cut-off test.** Run the section 3 code. Then move the important sentence to the **middle**. What score do you get?
3. **Same-model rule.** Run the section 4 code and read the error. Then explain in *My notes* why "no error" would be even worse.
4. **Multilingual.** Run section 6 with **both** `all-MiniLM-L6-v2` and the multilingual model. Put the scores side by side.
5. **Hinglish.** Try "Mera order kahan hai?" with both models. Which handles it better?
6. **Decide.** You're building a support bot for an Indian e-commerce company. Users write in English, Hindi and Hinglish, and data must stay on your servers. Which model type would you pick, and why?

---

## ❓ Quiz

**Q1. What happens if your text is longer than `max_seq_length`?**
<details><summary>Answer</summary>The extra text is silently cut off. Only the beginning is embedded. That's why we chunk long documents.</details>

**Q2. What is the same-model rule?**
<details><summary>Answer</summary>Documents and queries must be embedded with the same model. Vectors from different models are not comparable.</details>

**Q3. You switch to a new embedding model. What must you do?**
<details><summary>Answer</summary>Re-embed ALL your stored documents with the new model.</details>

**Q4. Why use `normalize_embeddings=True`?**
<details><summary>Answer</summary>Normalized vectors have length 1, so cosine similarity equals the dot product: faster and consistent. Use it for both documents and queries.</details>

**Q5. Does Claude have an embeddings API?**
<details><summary>Answer</summary>No. Use a local model (sentence-transformers) or another provider (e.g. Voyage AI) for embeddings, and Claude for generating text.</details>

**Q6. How much storage do 1 million 384-dim vectors need (roughly)?**
<details><summary>Answer</summary>About 1.5 GB (384 × 4 bytes × 1,000,000).</details>

---

## ✅ Lesson complete when you can

- [ ] Explain dimensions and the storage math
- [ ] Explain the max-length cut-off and why chunking exists
- [ ] Explain the same-model rule and what happens when you change models
- [ ] Use `normalize_embeddings=True`
- [ ] Choose between local, multilingual and API models for a given app

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 06](06-semantic-search-by-hand.md) · ➡️ Next: [Lesson 08 — Practical Patterns](08-practical-patterns.md)
