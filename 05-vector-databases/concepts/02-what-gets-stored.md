# Lesson 02 — What Gets Stored

> **Goal:** Understand what one "record" in a vector database looks like, and why each part matters.
> **Type:** 📖 Concept
> **Time:** ~30 minutes
> **Before:** Lesson 01.

---

## 1. One record = 4 parts

Every item you store in a vector database usually has these 4 parts:

```json
{
  "id": "policy-pdf-p4-c2",
  "embedding": [0.12, -0.45, 0.88, "... 384 numbers ..."],
  "document": "Refunds are processed within 5 business days after we receive the item.",
  "metadata": {
    "source": "policy.pdf",
    "page": 4,
    "category": "billing",
    "user_id": "org-17",
    "created_at": 1765400000
  }
}
```

| Part | What it is | SQL analogy |
|------|-----------|-------------|
| **id** | Unique name of the record | Primary key |
| **embedding** | The vector (meaning as numbers) | The new indexed column |
| **document** | The original text | A `TEXT` column |
| **metadata** | Extra facts about the record (key ➜ value) | Other columns (`category`, `user_id`, …) |

---

## 2. Part 1: `id`

- Must be **unique** in the collection or table.
- You use it to **get**, **update** and **delete** a record.

**Good id patterns:**

| Pattern | Example | When |
|---------|---------|------|
| UUID | `"7f3c2a9e-..."` | Notes, messages, anything created by users |
| Meaningful | `"policy.pdf-p4-c2"` (file + page + chunk) | Document chunks (Phase 06). Easy to find and delete all chunks of one file |
| DB id | `"note-1042"` | When the main data also lives in a normal DB table |

> 💡 **Tip:** meaningful ids help a lot later. When `policy.pdf` changes, you can delete all ids that start with `policy.pdf-` and re-add the new chunks.

---

## 3. Part 2: `embedding` (the vector)

- Made by your **embedding model** (Phase 04): `model.encode(text)`
- Its **length** (dimensions) is fixed by the model: `all-MiniLM-L6-v2` ➜ **384** numbers.
- **All** vectors in one collection must have the **same** dimensions.
- The search runs on this part.

⚠️ **The same-model rule (from Phase 04):** the stored vectors and the query vector must come from the **same** model. If you change the model, you must **re-embed everything**.

---

## 4. Part 3: `document` (the original text)

Why store the text, if we have the vector?

Because **you can't turn a vector back into text**. The vector is for **searching**. The text is for **using**:
- Show it to the user ("here's the matching note")
- Send it to the LLM as context (Phase 06 RAG)

```
search with vector ──► find id "policy-pdf-p4-c2" ──► read its document text ──► give it to the LLM
```

> 💡 Some apps store the text only in their main DB (Postgres) and keep just `id + vector` in the vector DB. Then they look up the text by id. Both ways are fine. For learning, store the text in the vector DB.

---

## 5. Part 4: `metadata` ⭐ (beginners forget this)

Metadata = extra key ➜ value facts about each record:

```python
{"source": "policy.pdf", "page": 4, "category": "billing", "user_id": "u42", "year": 2026}
```

### Why metadata matters

| Use | Example |
|-----|---------|
| 🔍 **Filtering** | "search only `category = billing`" |
| 🔒 **Security** | "search only records where `user_id = <current user>`" (never show other users' data!) |
| 📚 **Showing sources** | "Answer from **policy.pdf, page 4**" (users trust answers with sources) |
| 🧹 **Cleanup** | "delete everything where `source = old_policy.pdf`" |
| 📅 **Freshness** | "only documents from 2026" |

### What to put in metadata

✅ **Good:** things you'll **filter by** or **show**: `user_id`, `org_id`, `source`, `page`, `category`, `tag`, `language`, `created_at` (as a number)

❌ **Avoid:** huge values (the full text belongs in `document`), secrets, deeply nested objects

> ℹ️ Most vector DBs (including Chroma) accept only **simple** metadata values: `str`, `int`, `float`, `bool`. Store dates as a number (Unix timestamp) so you can filter with "greater than".

---

## 6. Collections (or tables)

Records are grouped:

| Vector DB | Group name | Like… |
|-----------|-----------|-------|
| ChromaDB | **collection** | a table |
| pgvector | **table** | a table 😄 |
| Qdrant / Milvus | collection | a table |
| Pinecone | index + namespace | a table + a partition |

Usually you make one collection per **kind of data**: `notes`, `docs`, `products`.

---

## 7. Design example: a "chat with company docs" app

**Collection:** `company_docs`

| Field | Example value | Why |
|-------|--------------|-----|
| id | `"hr-handbook.pdf-p12-c3"` | Find and delete chunks of one file |
| embedding | 384 numbers | Search |
| document | "Employees get 24 days of paid leave per year…" | Send to the LLM |
| metadata.source | `"hr-handbook.pdf"` | Show the source |
| metadata.page | `12` | Show the page |
| metadata.department | `"hr"` | Filter by department |
| metadata.org_id | `"acme"` | **Security**: each company sees only its own docs |
| metadata.uploaded_at | `1765400000` | "Only recent docs" |

---

## 🧪 Exercises (design on paper; no code in this lesson)

1. **Design a record** for a **support ticket search** app ("find similar past tickets"). Write the id pattern, what goes in `document`, and at least 5 metadata fields. Put it in *My notes*.
2. **Design a record** for **product search** in an online shop. Which text would you embed: title only? title + description? Why?
3. **Security check.** In exercise 1, which metadata field stops company A from seeing company B's tickets?
4. **Cleanup.** A user deletes `contract.pdf`. Using the id pattern from section 7, how would you find all its chunks?
5. **Think:** why can't we just store the vector and throw away the text?

---

## ❓ Quiz

**Q1. What are the 4 parts of a vector DB record?**
<details><summary>Answer</summary>id, embedding (vector), document (original text), metadata (extra key/value facts).</details>

**Q2. Why do we store the original text if we have the vector?**
<details><summary>Answer</summary>A vector can't be turned back into text. The vector is for searching; the text is what you show the user or send to the LLM.</details>

**Q3. Give 3 uses of metadata.**
<details><summary>Answer</summary>Filtering (category), security (user_id/org_id), showing sources (file + page). Also cleanup (delete by source) and freshness (date filters).</details>

**Q4. You switch from a 384-dim model to a 1024-dim model. What must you do?**
<details><summary>Answer</summary>Re-embed all documents with the new model, into a collection or column that holds 1024-dim vectors. Old and new vectors can't be mixed.</details>

**Q5. How should you store a date in metadata so you can filter "after 1 Jan 2026"?**
<details><summary>Answer</summary>As a number (for example a Unix timestamp), so you can use greater-than / less-than filters.</details>

---

## ✅ Lesson complete when you can

- [ ] Name the 4 parts of a record and explain each one
- [ ] Explain why metadata is important (filters, security, sources, cleanup)
- [ ] Design a record for a new app on paper
- [ ] Explain the same-model rule

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 01](01-why-vector-databases.md) · ➡️ Next: [Lesson 03 — How Vector Search Works](03-how-vector-search-works.md)
