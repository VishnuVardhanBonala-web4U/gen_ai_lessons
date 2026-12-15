# Lesson 02 — Why Embeddings? (The Keyword Search Problem)

> **Goal:** Feel the pain of keyword search, so you understand **why** embeddings exist.
> **Type:** 📖 Concept + 💻 small practice
> **Time:** ~30 minutes
> **Before:** Lesson 01 (setup) is done.

---

## 1. How you search today (as a full-stack dev)

You've probably written searches like this many times:

```sql
SELECT * FROM faqs WHERE question LIKE '%refund%';
```

Or with Postgres full-text search:

```sql
SELECT * FROM faqs WHERE to_tsvector(question) @@ to_tsquery('refund');
```

Both are **keyword search**: they find rows that contain the **same words** you typed.

---

## 2. The problem: people don't use your words

Your FAQ says:

> "How can I get a **refund**?"

But users type:

| What the user types | Contains "refund"? | Keyword search finds it? |
|---------------------|-------------------|--------------------------|
| "I want my **money back**" | ❌ | ❌ |
| "Can I **return** this and get paid?" | ❌ | ❌ |
| "**refnd** please" (typo) | ❌ | ❌ |
| "पैसे वापस चाहिए" (Hindi: "I want money back") | ❌ | ❌ |
| "**Refund** policy?" | ✅ | ✅ |

Keyword search only works when the user happens to use **your exact words**.
The **meaning** is the same in all 5 rows. Only the **words** are different.

---

## 3. The opposite problem: same words, different meaning

Keyword search can also find the **wrong** things:

| Text | Has the word "bank" | Meaning |
|------|---------------------|---------|
| "I opened a **bank** account" | ✅ | Money 💰 |
| "We sat on the river **bank**" | ✅ | Riverside 🏞️ |

Search for "bank" (meaning money) and you get both. Keyword search doesn't understand **meaning**.

---

## 4. The old fixes (and why they're painful)

Before embeddings, people tried:

| Fix | How | Problem |
|-----|-----|---------|
| **Synonym lists** | "refund = money back = return = reimbursement" | You must write them all by hand, for every topic and every language 😩 |
| **Stemming** | "refunds", "refunded" ➜ "refund" | Helps with word forms, not with different words |
| **Fuzzy matching** | Allow typos ("refnd" ≈ "refund") | Doesn't help with "money back" |
| **Tags** | Manually tag each FAQ with keywords | Slow, and you always miss some |

None of these really understand **meaning**.

---

## 5. The embedding solution (preview)

**Embeddings** turn every text into a list of numbers that represents its **meaning**.

```
"How can I get a refund?"   ➜ [0.12, -0.45, 0.88, ...]
"I want my money back"      ➜ [0.11, -0.43, 0.85, ...]   ← numbers are CLOSE
"We sat on the river bank"  ➜ [-0.70, 0.22, -0.10, ...]  ← numbers are FAR
```

Then search becomes:
> "Find the FAQ whose numbers are **closest** to the numbers of the user's question."

This is called **semantic search** (search by meaning). You'll build it in Lesson 06.

---

## 6. Where embeddings are used in real apps

| Use case | Example |
|----------|---------|
| **Semantic search** | Search docs, FAQs, products by meaning |
| **RAG** (Phase 06) | Find the right document chunks to give the LLM |
| **Recommendations** | "Similar products", "related articles" |
| **Duplicate detection** | Find the same support ticket posted twice in different words |
| **Clustering** | Group 10,000 customer reviews into topics automatically |
| **Classification** | Route tickets to the right team by meaning |

---

## 💻 Practice: build a keyword search and watch it fail

Create `04-embeddings/code/l02_keyword_search.py`:

```python
faqs = [
    "How can I get a refund?",
    "How do I reset my password?",
    "What are your delivery times?",
    "How do I change my email address?",
    "Do you offer cash on delivery?",
]

def keyword_search(query: str, documents: list[str]) -> list[str]:
    """Return documents that share at least one word with the query."""
    query_words = set(query.lower().replace("?", "").split())
    results = []
    for doc in documents:
        doc_words = set(doc.lower().replace("?", "").split())
        common = query_words & doc_words          # words in both
        if common:
            results.append(f"{doc}   (matched: {common})")
    return results

queries = [
    "refund",
    "I want my money back",
    "I forgot my login",
    "when will my parcel arrive",
    "how do I",
]

for q in queries:
    print(f"\n🔎 Query: {q}")
    found = keyword_search(q, faqs)
    if found:
        for r in found:
            print("   ✅", r)
    else:
        print("   ❌ nothing found")
```

Run:

```powershell
python 04-embeddings/code/l02_keyword_search.py
```

👀 Look at the results:
- "I want my money back" ➜ nothing, but the refund FAQ is the right answer.
- "I forgot my login" ➜ nothing, but the password FAQ is the right answer.
- "how do I" ➜ matches **many** FAQs, just because of common words like "how" and "do". Not useful.

Keep this file. In Lesson 06 you'll run the **same queries** with semantic search and compare. 🔥

---

## 🧪 Exercises

1. **Run the script** and write down which queries failed.
2. **Add 3 of your own queries** that mean the same as an FAQ but use different words. Do they fail?
3. **Stop words.** Common words like "how", "do", "I", "my", "the" cause bad matches. Add a `STOP_WORDS` set and remove those words from the query and the documents before comparing. Does it get better? Does "money back" work now? (No! Removing stop words doesn't add meaning.)
4. **Think:** you run an online shop in India. List 5 different ways customers might ask "where is my order?" (English, Hinglish, typos…). How many synonyms would you need to write by hand?

---

## ❓ Quiz

**Q1. What does keyword search compare?**
<details><summary>Answer</summary>Words: it finds documents that contain the same words as the query.</details>

**Q2. Give an example where keyword search fails to find the right answer.**
<details><summary>Answer</summary>The user types "I want my money back" but the FAQ says "How can I get a refund?". No shared words, same meaning.</details>

**Q3. Give an example where keyword search finds the wrong answer.**
<details><summary>Answer</summary>"bank" matches both "bank account" and "river bank": same word, different meaning.</details>

**Q4. What is semantic search?**
<details><summary>Answer</summary>Search by meaning: compare the embeddings (number lists) of the query and the documents, and return the closest ones.</details>

**Q5. Name 3 uses of embeddings besides search.**
<details><summary>Answer</summary>Any 3 of: RAG, recommendations, duplicate detection, clustering, classification.</details>

---

## ✅ Lesson complete when you can

- [ ] Explain why `LIKE '%refund%'` misses "money back"
- [ ] Give one "same words, different meaning" example
- [ ] Explain semantic search in one sentence
- [ ] `l02_keyword_search.py` runs and you've seen it fail

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 01 — Setup](01-setup.md) · ➡️ Next: [Lesson 03 — What is an Embedding?](03-what-is-an-embedding.md)
