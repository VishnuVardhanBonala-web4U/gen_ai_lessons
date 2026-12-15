# Lesson 01 — Setup: sentence-transformers & numpy

> **Goal:** Install the tools for this phase and download your first embedding model.
> **Type:** 💻 Setup
> **Time:** 20–30 minutes
> **Before:** Phase 01 is done (you have `.venv`, `requirements.txt` and `.env` in the `gnai_27` root).

---

## 1. What we're adding

| Package | What it is | Why we need it |
|---------|-----------|----------------|
| `sentence-transformers` | A Python library that runs embedding models on your computer | Turns text ➜ numbers (embeddings) |
| `numpy` | The standard library for working with lists of numbers (arrays) | Doing math on embeddings |

`sentence-transformers` also installs **PyTorch** (`torch`), the engine that runs the model. That's a big download (a few hundred MB), so be patient.

**Full-stack analogy:** `sentence-transformers` is like an ORM. PyTorch is the database engine underneath. You talk to the nice library, and it talks to the engine.

---

## 2. Install

Open a terminal in VS Code. Make sure you're in the `gnai_27` root and the venv is active (your prompt starts with `(.venv)`):

```powershell
.venv\Scripts\Activate.ps1
```

Add these 2 lines to `requirements.txt`:

```
sentence-transformers
numpy
```

Your `requirements.txt` now looks like:

```
anthropic
python-dotenv
fastapi
uvicorn
sentence-transformers
numpy
```

Install:

```powershell
pip install -r requirements.txt
```

☕ This can take a few minutes (PyTorch is big).

---

## 3. ⚠️ If the install fails on Python 3.14

You have **Python 3.14**, which is very new. Big libraries like PyTorch sometimes need time to support the newest Python.

If `pip install` fails with errors about `torch`, "no matching distribution" or "failed building wheel", do this:

**Step 1: check that Python 3.12 is installed**

```powershell
py -0
```

This lists every Python version on your computer. If you don't see `3.12`, install it from **python.org** (Windows installer, 3.12.x) and tick **"Add to PATH"**.

**Step 2: make a second venv with Python 3.12**

```powershell
py -3.12 -m venv .venv312
.venv312\Scripts\Activate.ps1
pip install -r requirements.txt
```

**Step 3: use `.venv312` for this phase**

- Activate it with `.venv312\Scripts\Activate.ps1`
- In VS Code: `Ctrl+Shift+P` ➜ **Python: Select Interpreter** ➜ pick `.venv312`
- Add `.venv312/` to your `.gitignore`

> 💡 Many real projects pin a slightly older Python for exactly this reason: big ML libraries move slowly.

If the normal install worked, ignore this section. ✅

---

## 4. Download & test the model

Create `04-embeddings/code/l01_check_setup.py`:

```python
import numpy as np
import sentence_transformers
from sentence_transformers import SentenceTransformer

print("numpy version:", np.__version__)
print("sentence-transformers version:", sentence_transformers.__version__)

print("\nLoading model (the first time it downloads ~90 MB)...")
model = SentenceTransformer("all-MiniLM-L6-v2")

print("✅ Model loaded!")
print("Embedding size (dimensions):", model.get_sentence_embedding_dimension())
print("Max input length (tokens):", model.max_seq_length)

vector = model.encode("Hello embeddings!")
print("\nFirst 5 numbers of the embedding:", vector[:5])
print("Shape:", vector.shape)
```

Run it from the `gnai_27` root:

```powershell
python 04-embeddings/code/l01_check_setup.py
```

Expected output (your numbers will be similar, not identical):

```
numpy version: 2.x.x
sentence-transformers version: x.x.x

Loading model (the first time it downloads ~90 MB)...
✅ Model loaded!
Embedding size (dimensions): 384
Max input length (tokens): 256

First 5 numbers of the embedding: [-0.04  0.02  0.07 -0.01  0.05]
Shape: (384,)
```

🎉 You just created your first embedding: 384 numbers that represent the meaning of "Hello embeddings!".

---

## 5. Where did the model go?

The model is saved in the **Hugging Face cache** on your computer:

```
C:\Users\<your-name>\.cache\huggingface\hub\
```

- **Hugging Face** is like "GitHub for AI models". `sentence-transformers` downloads models from there.
- After the first download, the model loads from this folder, so it **works offline**.
- Each model is a separate download. A bigger model means a bigger download.

---

## 6. Line by line

| Code | What it does |
|------|-------------|
| `from sentence_transformers import SentenceTransformer` | Imports the main class |
| `SentenceTransformer("all-MiniLM-L6-v2")` | Loads the model (downloads it the first time). Load it **once** and reuse it, like a DB connection. |
| `model.get_sentence_embedding_dimension()` | How many numbers each embedding has (384) |
| `model.max_seq_length` | The longest text (in tokens) the model reads. Longer text gets **cut off**. More on this in Lesson 07. |
| `model.encode("...")` | Turns text into an embedding (a numpy array) |
| `vector.shape` | `(384,)` means a list of 384 numbers |

---

## 7. Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `ModuleNotFoundError: No module named 'sentence_transformers'` | venv not active, or not installed | Activate the venv, then `pip install -r requirements.txt` |
| Install fails on `torch` | Python 3.14 too new for that torch version | Section 3: use a Python 3.12 venv |
| Download hangs or fails | Network / firewall / proxy | Try again, try another network, or ask your IT team whether `huggingface.co` is blocked |
| `OSError: ... does not appear to have a file named ...` | Download was interrupted | Delete the model's folder from the cache (section 5) and run again |
| Very slow first run | Downloading + loading | Normal. Later runs are much faster. |

---

## 🧪 Exercises

1. Run `l01_check_setup.py` until you see `✅ Model loaded!`.
2. Open the cache folder from section 5 in File Explorer. Find the `all-MiniLM-L6-v2` folder. How big is it?
3. Run the script a **second** time and compare the speed. Why is it faster?
4. Turn off your Wi-Fi and run it again. Does it still work? Why?
5. Write the versions of `numpy` and `sentence-transformers` in *My notes*.

---

## ❓ Quiz

**Q1. Do you need an API key to create embeddings in this phase?**
<details><summary>Answer</summary>No. The model runs locally on your computer, for free.</details>

**Q2. How many numbers are in one embedding from `all-MiniLM-L6-v2`?**
<details><summary>Answer</summary>384.</details>

**Q3. Why should you load the model once and reuse it?**
<details><summary>Answer</summary>Loading takes time and memory. Loading it once and reusing it is like keeping a DB connection pool instead of reconnecting for every query.</details>

**Q4. Why is the second run faster?**
<details><summary>Answer</summary>The model was already downloaded into the Hugging Face cache, so it only loads from disk.</details>

---

## ✅ Lesson complete when

- [ ] `sentence-transformers` and `numpy` are in `requirements.txt` and installed
- [ ] `l01_check_setup.py` prints `✅ Model loaded!` and shape `(384,)`
- [ ] You know where the model cache is
- [ ] (Only if needed) you have a working `.venv312`

---

## 📝 My notes

>
>
>

⬅️ Back to: [Lessons index](README.md) · ➡️ Next: [Lesson 02 — Why Embeddings?](02-why-embeddings.md)
