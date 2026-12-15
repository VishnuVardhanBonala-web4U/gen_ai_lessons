# Lesson 05 — Your First Real Embeddings

> **Goal:** Create real embeddings with `all-MiniLM-L6-v2`, compare sentences, and learn what embeddings are good and bad at.
> **Type:** 💻 Practice
> **Time:** ~45 minutes
> **Before:** Lessons 01–04 are done.

---

## 1. From toy vectors to real ones

In Lesson 04 you invented 2-number vectors by hand.
Now the **model** makes 384-number vectors for any text you give it.

```
Your text ──► SentenceTransformer("all-MiniLM-L6-v2") ──► 384 numbers
```

---

## 2. Encode one sentence

Create `04-embeddings/code/l05_first_embeddings.py`:

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("all-MiniLM-L6-v2")    # load once, reuse

vector = model.encode("I love dogs")

print("Type:", type(vector))           # numpy array
print("Shape:", vector.shape)          # (384,)
print("First 8 numbers:", vector[:8].round(3))
```

Run:

```powershell
python 04-embeddings/code/l05_first_embeddings.py
```

👀 The numbers look random. That's normal: remember from Lesson 03 that single numbers have no readable meaning.

---

## 3. Encode many sentences at once

Pass a **list** and you get a **2-D array**, one row per sentence:

```python
sentences = ["I love dogs", "I adore puppies", "Tax filing deadline"]
embeddings = model.encode(sentences)

print(embeddings.shape)   # (3, 384) ➜ 3 sentences × 384 numbers
```

```
            384 columns (dimensions)
          ┌───────────────────────────┐
row 0  ➜  │ "I love dogs"             │
row 1  ➜  │ "I adore puppies"         │
row 2  ➜  │ "Tax filing deadline"     │
          └───────────────────────────┘
```

**Always encode in lists when you have many texts.** It's much faster than one by one (Lesson 08).

---

## 4. Compare sentences with `util.cos_sim`

`sentence-transformers` includes a cosine similarity helper, so you don't need your own function from Lesson 04:

```python
from sentence_transformers import util

print(util.cos_sim(embeddings[0], embeddings[1]))  # dogs vs puppies ➜ high
print(util.cos_sim(embeddings[0], embeddings[2]))  # dogs vs taxes   ➜ low
```

The output is a small **tensor** (PyTorch's version of an array), like `tensor([[0.71]])`.
To get a normal Python number, use `.item()`:

```python
score = util.cos_sim(embeddings[0], embeddings[1]).item()
print(round(score, 3))
```

---

## 5. Compare everything with everything (a similarity matrix)

Pass **all** embeddings on both sides, and you get every pair at once:

```python
from sentence_transformers import SentenceTransformer, util

model = SentenceTransformer("all-MiniLM-L6-v2")

sentences = [
    "How can I get a refund?",
    "I want my money back",
    "How do I reset my password?",
    "I forgot my login details",
    "What time does the shop open?",
]

embeddings = model.encode(sentences)
matrix = util.cos_sim(embeddings, embeddings)     # shape (5, 5)

# print a nice table
print(" " * 34 + "  ".join(f"S{i}" for i in range(len(sentences))))
for i, sentence in enumerate(sentences):
    row = "  ".join(f"{matrix[i][j].item():.2f}" for j in range(len(sentences)))
    print(f"S{i} {sentence[:30]:30} {row}")
```

👀 Look for:
- The diagonal is **1.00** (each sentence compared with itself).
- "refund" ↔ "money back" scores **high**, even with no shared words! 🎉
- "reset my password" ↔ "forgot my login" scores **high**.
- Refund vs password scores **low**.

This is what keyword search (Lesson 02) could never do.

---

## 6. What embeddings are GOOD at ✅

| Strength | Example |
|----------|---------|
| Synonyms | "refund" ≈ "money back" |
| Paraphrases | "When will my parcel arrive?" ≈ "What are your delivery times?" |
| Small typos | "pasword reset" ≈ "password reset" (usually still close) |
| Word order | "dog bites man" vs "man bites dog": both about dogs and men (sometimes TOO similar, see below) |
| Topic | Groups texts about the same subject |

---

## 7. What embeddings are BAD at ⚠️ (important!)

Embeddings capture **topic and general meaning**. They are weaker at **details**:

| Weakness | Example | What happens |
|----------|---------|--------------|
| **Negation** | "I love this phone" vs "I do **not** love this phone" | Often scores **high**: same topic, opposite meaning! |
| **Numbers** | "Order #1234" vs "Order #9876" | Scores high: the model doesn't really "see" the exact number |
| **Exact IDs / codes** | "Error E-404" vs "Error E-500" | Similar scores, so keyword search is better here |
| **Rare names** | Your company's product code names | The model may never have seen them |

**Lesson:** embeddings are great for "find things **about** this", and weaker for "find this **exact** thing".
That's why real systems often combine **keyword + embedding search** ("hybrid search", Phase 05/06).

Try it yourself:

```python
pairs = [
    ("I love this phone", "I do not love this phone"),
    ("Order 1234 is delayed", "Order 9876 is delayed"),
    ("The meeting is on Monday", "The meeting is on Friday"),
]
for a, b in pairs:
    ea, eb = model.encode([a, b])
    print(f"{util.cos_sim(ea, eb).item():.2f}  |  {a}  vs  {b}")
```

---

## 8. Embeddings are deterministic

Run the same sentence twice with the same model and you get the **same** vector:

```python
v1 = model.encode("Hello")
v2 = model.encode("Hello")
print((v1 == v2).all())    # True (or extremely close)
```

This is **unlike** the chat LLM in Phase 01, whose answers varied. It's very useful: you can embed your documents **once**, save the vectors, and reuse them forever (Lesson 08).

---

## 🧪 Exercises

1. **Run the similarity matrix** (section 5). Write the 3 highest pairs (not counting the diagonal) in *My notes*.
2. **Your own sentences.** Add 5 sentences from your own work (e.g. tickets, Jira titles, product names) and print the matrix. Do the high scores make sense?
3. **Weakness test.** Run the section 7 code. Which pair surprised you the most?
4. **Typo test.** Compare "How do I reset my password?" with "how do i resett my pasword". Is it still high?
5. **Hinglish test.** Compare "Where is my order?" with "Mera order kahan hai?". What score do you get? (We'll improve this with a multilingual model in Lesson 07.)
6. **Length test.** Compare a short sentence with a long paragraph about the same topic. Is the score lower than for two short sentences? Write down your guess before running it.

---

## ❓ Quiz

**Q1. What shape does `model.encode(["a", "b", "c"])` return?**
<details><summary>Answer</summary>(3, 384): 3 rows (one per sentence), 384 numbers each.</details>

**Q2. How do you turn `tensor([[0.71]])` into a normal Python float?**
<details><summary>Answer</summary>With `.item()`.</details>

**Q3. Why do "I love this phone" and "I do not love this phone" often score high?**
<details><summary>Answer</summary>Embeddings mostly capture topic. Both sentences are about loving a phone, so the "not" doesn't move the vector very far.</details>

**Q4. Is embedding search good for finding exact order IDs like "#1234"?**
<details><summary>Answer</summary>No. Exact IDs and numbers are a weakness. Use keyword or SQL search for those, or combine both (hybrid search).</details>

**Q5. Why is it useful that embeddings are deterministic?**
<details><summary>Answer</summary>You can embed documents once, store the vectors and reuse them. The same text always gives the same vector with the same model.</details>

---

## ✅ Lesson complete when you can

- [ ] Encode one sentence and a list of sentences, and explain the shapes
- [ ] Compare sentences with `util.cos_sim` and get a float with `.item()`
- [ ] Build and read a similarity matrix
- [ ] Name 3 weaknesses of embeddings

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 04](04-measuring-similarity.md) · ➡️ Next: [Lesson 06 — Semantic Search by Hand](06-semantic-search-by-hand.md)
