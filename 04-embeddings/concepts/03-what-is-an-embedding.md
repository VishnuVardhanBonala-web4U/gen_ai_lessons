# Lesson 03 — What is an Embedding?

> **Goal:** Understand what an embedding really is, using a simple 2-D "map of meaning".
> **Type:** 📖 Concept
> **Time:** ~30 minutes
> **Before:** Lesson 02 is done.

---

## 1. The one-line definition

**An embedding is a list of numbers (a vector) that represents the meaning of a piece of text.**

```
"I love dogs"  ➜  [0.12, -0.45, 0.88, 0.03, ..., -0.21]     (384 numbers)
```

- **Similar meaning** ➜ **similar numbers**
- **Different meaning** ➜ **different numbers**

---

## 2. What is a vector? (no scary math)

A **vector** is just a **list of numbers**.

```python
location = [17.38, 78.48]            # a 2-number vector (Hyderabad's latitude & longitude)
rgb_color = [255, 128, 0]            # a 3-number vector (orange)
embedding = [0.12, -0.45, ..., 0.33] # a 384-number vector (meaning of a sentence)
```

You already use vectors all the time. GPS coordinates are a vector, and so is an RGB color.

Each number is one **dimension**. So:
- a GPS location has **2 dimensions**
- an RGB color has **3 dimensions**
- an `all-MiniLM-L6-v2` embedding has **384 dimensions**

---

## 3. The "map of meaning" ⭐ the key idea

Imagine a map where every sentence gets a **location**, and the location is chosen so that **similar meanings are close together**.

Let's make a toy map with just **2 dimensions**:
- ➡️ **x-axis:** how much it's about **animals** (0 = not at all, 1 = totally)
- ⬆️ **y-axis:** how much it's about **food** (0 = not at all, 1 = totally)

| Text | Animals (x) | Food (y) | Vector |
|------|------------|----------|--------|
| "I love dogs" | 0.9 | 0.1 | `[0.9, 0.1]` |
| "Puppies are cute" | 0.85 | 0.05 | `[0.85, 0.05]` |
| "Pizza is delicious" | 0.05 | 0.95 | `[0.05, 0.95]` |
| "I ate a burger" | 0.1 | 0.9 | `[0.1, 0.9]` |
| "My cat eats fish" | 0.7 | 0.6 | `[0.7, 0.6]` |

Draw it:

```
Food ⬆
 1.0 |  🍕 Pizza is delicious
     |  🍔 I ate a burger
     |
 0.6 |                         🐱 My cat eats fish
     |
     |
 0.1 |                              🐶 I love dogs
 0.0 |                              🐶 Puppies are cute
     +──────────────────────────────────────────────➡ Animals
       0.0                                  1.0
```

See it?
- The two **dog** sentences are **close** together (bottom right).
- The two **food** sentences are **close** together (top left).
- "My cat eats fish" is **in between**: it's about animals **and** food.

**That's exactly what an embedding does**, just with many more dimensions.

---

## 4. Real embeddings: 384 dimensions, not 2

Our toy map has 2 human-readable axes ("animals", "food").
Real embeddings are different:

| Toy map | Real embedding |
|---------|---------------|
| 2 dimensions | 384, 768, 1024 or more dimensions |
| You chose the axes ("animals", "food") | The model **learned** the axes during training |
| Each axis has a clear meaning | Single axes are **not** human-readable. Meaning is spread across all of them |
| Drawn on paper | Impossible to draw, but the math works the same |

**Important:** you can't look at number #57 and say "this is the animal number". Only the **whole list together** has meaning. Don't try to read individual numbers.

But the **rule** stays the same: **close vectors = similar meaning**.

---

## 5. How does the model learn this?

Simple version:

1. The model is shown millions of **pairs** of sentences.
2. Pairs with the **same meaning** ("How do I get a refund?" / "I want my money back") are pushed **close** together.
3. Pairs with **different meanings** are pushed **far** apart.
4. After lots of training, the model can place **any new sentence** at a sensible spot on the map.

You don't train it. You just **use** it (`model.encode(...)`), like you used the LLM API in Phase 01.

---

## 6. Embedding model vs chat LLM (don't mix them up)

| | Chat LLM (Phase 01) | Embedding model (this phase) |
|--|--------------------|------------------------------|
| Input | Text | Text |
| Output | **New text** (an answer) | **Numbers** (a vector) |
| Example | Claude Opus 5.5 | all-MiniLM-L6-v2 |
| Size | Huge | Small (ours is ~90 MB) |
| Where it runs | Provider's servers (API) | Can run on your laptop |
| Cost | Per token | Free locally (or very cheap via API) |
| Used for | Answering, writing, reasoning | Searching, comparing, grouping |

In RAG (Phase 06) you'll use **both** together:
- the **embedding model** finds the right documents 🔎
- the **chat LLM** writes the answer ✍️

---

## 7. What can be embedded?

| Thing | Example |
|-------|---------|
| A word | "dog" |
| A sentence | "I love dogs" |
| A paragraph | A product description |
| A whole document | A short article (if it fits the model's length limit, see Lesson 07) |
| Other things (special models) | Images, audio, code |

In this roadmap we mostly embed **sentences and paragraphs** (chunks of documents).

---

## 8. Two important facts

**Fact 1: the same model gives the same vector for the same text.**
"I love dogs" ➜ always the same 384 numbers (with the same model). It's deterministic, unlike LLM text answers.

**Fact 2: different models give completely different vectors.**
Model A's map and model B's map are **different maps**. You can't compare a vector from model A with a vector from model B. (More in Lesson 07: the **same-model rule**.)

---

## 🧪 Exercises (no code)

1. **Toy map.** Place these 4 sentences on the animals/food map (give each an `[x, y]` vector):
   - "Elephants are huge"
   - "Mango ice cream is my favourite"
   - "The cow gives milk"
   - "My laptop is slow"

   Which one is far from **everything**? Why?
2. **Add a dimension.** Add a 3rd axis: "technology". Now give "My laptop is slow" a 3-number vector. Does it make more sense now?
3. **Explain it.** In *My notes*, explain "embedding" to a friend in 3 sentences, using the map idea.
4. **Think:** why can't we just use 2 or 3 dimensions for real embeddings?

---

## ❓ Quiz

**Q1. What is an embedding?**
<details><summary>Answer</summary>A list of numbers (a vector) that represents the meaning of a text. Similar meanings get similar numbers.</details>

**Q2. What does "384 dimensions" mean?**
<details><summary>Answer</summary>Each embedding is a list of 384 numbers.</details>

**Q3. Can you read the meaning of one single number in a real embedding?**
<details><summary>Answer</summary>No. The meaning is spread across all the numbers together. Only the whole vector is meaningful.</details>

**Q4. What's the main difference between a chat LLM and an embedding model?**
<details><summary>Answer</summary>A chat LLM outputs new text. An embedding model outputs a vector of numbers for comparing meaning.</details>

**Q5. Can you compare a vector from model A with a vector from model B?**
<details><summary>Answer</summary>No. Each model has its own "map", so vectors from different models are not comparable.</details>

<details><summary>Exercise answers</summary>

1) Roughly: elephants `[0.9, 0.0]`, mango ice cream `[0.0, 0.95]`, cow gives milk `[0.8, 0.5]`, laptop `[0.0, 0.0]`. The laptop is far from everything because it's about neither animals nor food. Our 2 axes can't describe it.

2) With a "technology" axis: laptop ≈ `[0.0, 0.0, 0.95]`. Now it has its own place on the map.

4) Real language has thousands of topics and shades of meaning (tone, tense, negation, domain…). Two or three axes can't hold all of that. Hundreds of dimensions can.
</details>

---

## ✅ Lesson complete when you can

- [ ] Explain what a vector is (with a GPS example)
- [ ] Explain the "map of meaning" idea
- [ ] Explain why real embeddings have hundreds of dimensions
- [ ] Explain the difference between an embedding model and a chat LLM

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 02](02-why-embeddings.md) · ➡️ Next: [Lesson 04 — Measuring Similarity](04-measuring-similarity.md)
