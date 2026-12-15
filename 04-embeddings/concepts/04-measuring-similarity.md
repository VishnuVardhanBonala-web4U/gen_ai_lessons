# Lesson 04 — Measuring Similarity

> **Goal:** Learn how to measure "how close" two embeddings are: cosine similarity, dot product and euclidean distance.
> **Type:** 📖 Concept + 💻 practice (with tiny vectors, so you can check the math by hand)
> **Time:** ~45 minutes
> **Before:** Lesson 03 is done.

---

## 1. Why we need a "closeness" score

In Lesson 03 you saw that similar meanings sit **close together** on the map.
To **search**, the computer needs a **number** that says how close two vectors are.

```
similarity("refund", "money back") = 0.82   ➜ very similar ✅
similarity("refund", "river bank") = 0.05   ➜ not similar ❌
```

There are 3 common ways to measure this. You'll mostly use the first one.

| Method | Measures | Higher or lower is more similar? |
|--------|----------|----------------------------------|
| **Cosine similarity** ⭐ | The **angle** between two vectors | **Higher** = more similar |
| **Dot product** | Angle **and** length together | **Higher** = more similar |
| **Euclidean distance** | Straight-line **distance** | **Lower** = more similar |

---

## 2. Cosine similarity ⭐ the one you'll use most

**Idea:** look at the **direction** each vector points in, and measure the **angle** between them.

```
        ↗ A                      ↗ A                      ↗ A
       ↗ B                      |                       ↙
                                → B                      B
   small angle             90° angle               opposite
   cosine ≈ 1              cosine = 0              cosine = -1
   "same meaning"          "unrelated"             "opposite direction"
```

| Cosine value | Meaning |
|--------------|---------|
| **1.0** | Pointing the same way (same meaning) |
| **~0.5** | Somewhat related |
| **~0** | Unrelated |
| **-1.0** | Opposite directions (rare with text embeddings) |

**Why direction and not distance?** Because direction captures **what** the text is about. Length can change for reasons that have nothing to do with meaning.

### The formula (just to know, numpy does it for you)

```
cosine(A, B) = (A · B) / (|A| × |B|)

A · B = dot product   = a1×b1 + a2×b2 + ...
|A|   = length of A   = √(a1² + a2² + ...)
```

---

## 3. Let's calculate by hand (with toy 2-D vectors)

Using the toy map from Lesson 03:

```
dog     = [0.9,  0.1 ]    "I love dogs"
puppies = [0.85, 0.05]    "Puppies are cute"
pizza   = [0.05, 0.95]    "Pizza is delicious"
```

### dog vs puppies

```
dot     = 0.9×0.85 + 0.1×0.05  = 0.765 + 0.005 = 0.770
|dog|   = √(0.9² + 0.1²)       = √0.82   ≈ 0.906
|pup|   = √(0.85² + 0.05²)     = √0.725  ≈ 0.851
cosine  = 0.770 / (0.906 × 0.851) ≈ 0.770 / 0.771 ≈ 0.999   ✅ very similar
```

### dog vs pizza

```
dot     = 0.9×0.05 + 0.1×0.95  = 0.045 + 0.095 = 0.140
|pizza| = √(0.05² + 0.95²)     = √0.905  ≈ 0.951
cosine  = 0.140 / (0.906 × 0.951) ≈ 0.140 / 0.861 ≈ 0.16    ❌ not similar
```

The math agrees with our eyes. 🎉

---

## 4. Euclidean distance

**Idea:** the straight-line distance between two points, like measuring with a ruler on the map.

```
distance(A, B) = √((a1-b1)² + (a2-b2)² + ...)
```

```
dog vs puppies:  √((0.9-0.85)² + (0.1-0.05)²) = √(0.0025 + 0.0025) ≈ 0.07   ✅ close
dog vs pizza:    √((0.9-0.05)² + (0.1-0.95)²) = √(0.7225 + 0.7225) ≈ 1.20   ❌ far
```

⚠️ Remember: for distance, **lower = more similar**. That's the opposite of cosine. Easy to mix up!

---

## 5. Dot product

The dot product is the top half of the cosine formula: `A · B`.
It grows with **both** the angle **and** the length of the vectors.

```
dog · puppies = 0.770
dog · pizza   = 0.140
```

On its own, the dot product can be fooled by long vectors. **But** there's a trick… 👇

---

## 6. Normalization: make every vector length 1 ⭐

**Normalizing** a vector means dividing it by its own length, so its new length is exactly **1**.
The direction stays the same. Only the length changes.

```
dog            = [0.9, 0.1]       length 0.906
dog_normalized = [0.9/0.906, 0.1/0.906] = [0.993, 0.110]    length 1.0
```

**Why care?** When all vectors have length 1:

```
cosine(A, B) = (A · B) / (1 × 1) = A · B
```

**Cosine similarity becomes just a dot product**, which is faster to compute. Vector databases (Phase 05) love this.

In sentence-transformers you'll use `model.encode(..., normalize_embeddings=True)` to get normalized vectors directly (Lesson 07).

---

## 💻 Practice: do the math with numpy

Create `04-embeddings/code/l04_similarity_math.py`:

```python
import numpy as np

dog = np.array([0.9, 0.1])
puppies = np.array([0.85, 0.05])
pizza = np.array([0.05, 0.95])

def cosine_similarity(a: np.ndarray, b: np.ndarray) -> float:
    return float(np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b)))

def euclidean_distance(a: np.ndarray, b: np.ndarray) -> float:
    return float(np.linalg.norm(a - b))

def normalize(v: np.ndarray) -> np.ndarray:
    return v / np.linalg.norm(v)

print("=== Cosine similarity (higher = more similar) ===")
print("dog vs puppies:", round(cosine_similarity(dog, puppies), 3))
print("dog vs pizza:  ", round(cosine_similarity(dog, pizza), 3))

print("\n=== Euclidean distance (LOWER = more similar) ===")
print("dog vs puppies:", round(euclidean_distance(dog, puppies), 3))
print("dog vs pizza:  ", round(euclidean_distance(dog, pizza), 3))

print("\n=== Dot product ===")
print("dog · puppies:", round(float(np.dot(dog, puppies)), 3))
print("dog · pizza:  ", round(float(np.dot(dog, pizza)), 3))

print("\n=== Normalization ===")
dog_n = normalize(dog)
puppies_n = normalize(puppies)
print("dog normalized:", dog_n.round(3), "length:", round(float(np.linalg.norm(dog_n)), 3))
print("dot of normalized vectors:", round(float(np.dot(dog_n, puppies_n)), 3))
print("cosine (for comparison):  ", round(cosine_similarity(dog, puppies), 3))
```

Run:

```powershell
python 04-embeddings/code/l04_similarity_math.py
```

Check: do the numbers match the hand calculations in sections 3 and 4? ✅

### Line by line

| Code | Meaning |
|------|---------|
| `np.array([...])` | Makes a numpy vector (fast math on lists of numbers) |
| `np.dot(a, b)` | Dot product: `a1×b1 + a2×b2 + ...` |
| `np.linalg.norm(a)` | Length of the vector: `√(a1² + a2² + ...)` |
| `a - b` | Subtracts element by element: `[a1-b1, a2-b2, ...]` |
| `v / np.linalg.norm(v)` | Normalizes: divides every number by the length |

---

## 7. Cosine vs length: an experiment

```python
a = np.array([1.0, 1.0])
b = np.array([2.0, 2.0])      # same direction, twice as long

print(cosine_similarity(a, b))   # 1.0   ➜ "same meaning"
print(euclidean_distance(a, b))  # 1.414 ➜ "not the same place"
```

Cosine says they're identical (same direction). Euclidean says they're apart (different lengths).
For **meaning**, direction is what matters, which is why **cosine** is the default for text.

---

## 8. Real-world scores (what to expect)

With real text embeddings (`all-MiniLM-L6-v2`), cosine scores usually look like this:

| Pair | Typical cosine |
|------|---------------|
| Same meaning, different words | 0.6 – 0.9 |
| Same topic, different question | 0.3 – 0.6 |
| Unrelated | 0.0 – 0.2 |
| Negative values | Rare, and they mean "very unrelated" |

⚠️ These ranges are **different for every model**. Always test with your own data before choosing a cut-off ("threshold"). You'll do this in Lesson 06.

---

## 🧪 Exercises

1. **Run** `l04_similarity_math.py` and compare it with the hand math.
2. **Add the cat.** Add `cat = [0.7, 0.6]` ("My cat eats fish"). Compute its cosine similarity with dog and with pizza. Which is it closer to? Does that match the map?
3. **Find the most similar.** Put dog, puppies, pizza and cat in a dict. Write a function `most_similar(query_vector, vectors_dict)` that returns the name with the **highest** cosine similarity. Test it with `query = [0.8, 0.2]`.
4. **3-D vectors.** Make 3-number vectors with a "technology" axis (from Lesson 03, exercise 2). Do your functions still work without changes? (They should! numpy handles any length.)
5. **Prove the trick.** Normalize 2 random vectors (`np.random.rand(384)`) and show that their dot product equals their cosine similarity.

---

## ❓ Quiz

**Q1. For cosine similarity, is higher or lower more similar?**
<details><summary>Answer</summary>Higher. 1.0 = same direction (same meaning).</details>

**Q2. For euclidean distance, is higher or lower more similar?**
<details><summary>Answer</summary>Lower. 0 = same point.</details>

**Q3. What does normalizing a vector do?**
<details><summary>Answer</summary>It makes its length exactly 1, keeping the same direction.</details>

**Q4. Why is normalization useful?**
<details><summary>Answer</summary>For normalized vectors, cosine similarity equals the dot product, which is simpler and faster to compute.</details>

**Q5. Is a cosine of 0.7 "good"?**
<details><summary>Answer</summary>It depends on the model. For all-MiniLM-L6-v2 it usually means quite similar, but you must test thresholds on your own data.</details>

<details><summary>Exercise 2 answer</summary>
cat vs dog ≈ 0.83 and cat vs pizza ≈ 0.69. Cat is a bit closer to dog. It sits between the two groups, which matches the map: it's about animals AND food.
</details>

---

## ✅ Lesson complete when you can

- [ ] Explain cosine similarity with the "angle" idea
- [ ] Say which way is "more similar" for cosine vs euclidean
- [ ] Compute cosine similarity with numpy
- [ ] Explain why normalized vectors make cosine = dot product

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 03](03-what-is-an-embedding.md) · ➡️ Next: [Lesson 05 — Your First Real Embeddings](05-first-embeddings.md)
