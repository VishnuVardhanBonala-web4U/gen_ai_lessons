# Phase 04 — Embeddings: Lessons

This folder is your **textbook** for Phase 04. Everything is written here, so you never lose progress in a chat.

> **Big idea of this phase:** turn text into numbers that capture **meaning**, so your app can search by meaning instead of by exact words.
> This is the foundation of **RAG** (Phase 06). Don't skip it.

---

## ⛔ Rule: don't skip anything

Every lesson builds on the one before it. Do **every** part of each lesson: read, run the code, do the exercises, take the quiz, write notes.
Only tick a lesson when **everything** on its "✅ Lesson complete when…" list is done.

## Study order

Just follow the numbers: **01 ➜ 02 ➜ 03 ➜ 04 ➜ 05 ➜ 06 ➜ 07 ➜ 08 ➜ 09**.
Setup is Lesson 01, so every code example can run as soon as you reach it.

## How to use these lessons

1. Follow the **study order** above.
2. Each lesson has:
   - 📖 **Concept**: the idea in simple words
   - 💻 **Practice**: code to type and run
   - 🧪 **Exercises**: small tasks to do yourself
   - ❓ **Quiz**: check yourself (answers are hidden; click to open)
   - 📝 **My notes**: an empty space to write your own notes
3. **Type** the code into the `code/` folder (`04-embeddings/code/`). Don't copy-paste. Typing helps you remember.
4. When you finish a lesson, tick its box below (`- [ ]` ➜ `- [x]`).
5. Stuck? Ask me and mention the lesson number, e.g. *"Phase 04, Lesson 06, exercise 2 gives this error…"*.

---

## Lessons

| # | Lesson | Type | Time |
|---|--------|------|------|
| 01 | [Setup: sentence-transformers & numpy](01-setup.md) | 💻 Setup | 20–30 min |
| 02 | [Why Embeddings? (the keyword search problem)](02-why-embeddings.md) | 📖 + 💻 | 30 min |
| 03 | [What is an Embedding?](03-what-is-an-embedding.md) | 📖 Concept | 30 min |
| 04 | [Measuring Similarity](04-measuring-similarity.md) | 📖 + 💻 | 45 min |
| 05 | [Your First Real Embeddings](05-first-embeddings.md) | 💻 Practice | 45 min |
| 06 | [Semantic Search by Hand](06-semantic-search-by-hand.md) | 💻 Practice | 1 hour |
| 07 | [Choosing an Embedding Model](07-choosing-embedding-models.md) | 📖 + 💻 | 45 min |
| 08 | [Practical Patterns](08-practical-patterns.md) | 💻 Practice | 1 hour |
| 09 | [Mini Project: Semantic FAQ Search API](09-mini-project-semantic-faq.md) | 🏗️ Project | 3–4 hours |

---

## My progress (in study order)

- [ ] 01 — Setup
- [ ] 02 — Why Embeddings?
- [ ] 03 — What is an Embedding?
- [ ] 04 — Measuring Similarity
- [ ] 05 — Your First Real Embeddings
- [ ] 06 — Semantic Search by Hand
- [ ] 07 — Choosing an Embedding Model
- [ ] 08 — Practical Patterns
- [ ] 09 — Mini Project: Semantic FAQ Search API

---

## Where your code goes

```
gnai_27/
├── .venv/                        ← same Python environment as Phase 01
├── .env                          ← your API key (only needed for the optional Claude part of Lesson 09)
├── requirements.txt              ← add sentence-transformers + numpy here (Lesson 01)
└── 04-embeddings/
    ├── ROADMAP.md                ← short overview of the phase
    ├── concepts/                 ← 📚 these lessons (you are here)
    └── code/                     ← 💻 YOUR code goes here
        ├── l01_check_setup.py
        ├── l02_keyword_search.py
        ├── l04_similarity_math.py
        ├── l05_first_embeddings.py
        ├── l06_semantic_search.py
        ├── l07_models.py
        ├── l08_patterns.py
        └── faq_app/              ← mini project (Lesson 09)
```

File names start with `lXX_` (the lesson number), so you always know which lesson a file belongs to.

---

## Good news before you start 🎉

- **No API key needed** for Lessons 01–08. The embedding model runs **on your own computer**, for free.
- The model downloads **once** (~90 MB) and then works offline.
- Only the optional part of Lesson 09 uses Claude (your key from Phase 01).
