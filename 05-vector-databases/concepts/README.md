# Phase 05 — Vector Databases: Lessons

This folder is your **textbook** for Phase 05. Everything is written here, so you never lose progress in a chat.

**Before you start:** Phase 04 (Embeddings) is complete. You can turn text into vectors with `sentence-transformers` and compare them with cosine similarity.

---

## ⛔ Rule: don't skip anything

Every lesson builds on the one before it. Do **every** part of each lesson: read, run the code, do the exercises, take the quiz, write notes.
Only tick a lesson when **everything** on its "✅ Lesson complete when…" list is done.

## Study order

Go **01 ➜ 02 ➜ 03 ➜ 04 ➜ 05 ➜ 06 ➜ 07 ➜ 08 ➜ 09**, fully, in order.

The setup steps are already in the right place:
- **Lesson 04** installs ChromaDB, before you use it in Lessons 04–05.
- **Lesson 06** installs Docker + Postgres with pgvector, before you use it from Python in Lesson 07.

---

## How to use these lessons

1. Follow the **study order** above.
2. Each lesson has:
   - 📖 **Concept**: the idea in simple words
   - 💻 **Practice**: code to type and run
   - 🧪 **Exercises**: small tasks to do yourself
   - ❓ **Quiz**: check yourself (answers are hidden; click to open)
   - 📝 **My notes**: an empty space to write your own notes
3. **Type** the code into the `code/` folder (`05-vector-databases/code/`). Don't copy-paste.
4. Run every command from the **`gnai_27` root folder**, with the venv active (`.venv\Scripts\Activate.ps1`).
5. When you finish a lesson, tick its box below (`- [ ]` ➜ `- [x]`).
6. Stuck? Ask me and mention the lesson number, e.g. *"Phase 05, Lesson 07, exercise 2 gives this error…"*.

---

## Lessons

| # | Lesson | Type | Time |
|---|--------|------|------|
| 01 | [Why Vector Databases?](01-why-vector-databases.md) | 📖 + 💻 | 45 min |
| 02 | [What Gets Stored](02-what-gets-stored.md) | 📖 Concept | 30 min |
| 03 | [How Vector Search Works](03-how-vector-search-works.md) | 📖 + 💻 | 45 min |
| 04 | [ChromaDB Basics (CRUD)](04-chromadb-basics.md) | 💻 Setup + Practice | 1 hour |
| 05 | [ChromaDB Search & Filters](05-chromadb-search-and-filters.md) | 💻 Practice | 1 hour |
| 06 | [pgvector Setup (Docker + SQL)](06-pgvector-setup.md) | 💻 Setup + Practice | 1–1.5 hours |
| 07 | [pgvector with Python](07-pgvector-with-python.md) | 💻 Practice | 1–1.5 hours |
| 08 | [Real-World Concerns](08-real-world-concerns.md) | 📖 + 💻 | 1 hour |
| 09 | [Mini Project: Smart Notes API](09-mini-project-smart-notes.md) | 🏗️ Project | 4–6 hours |

---

## My progress (in study order)

- [ ] 01 — Why Vector Databases?
- [ ] 02 — What Gets Stored
- [ ] 03 — How Vector Search Works
- [ ] 04 — ChromaDB Basics
- [ ] 05 — ChromaDB Search & Filters
- [ ] 06 — pgvector Setup
- [ ] 07 — pgvector with Python
- [ ] 08 — Real-World Concerns
- [ ] 09 — Mini Project: Smart Notes API

---

## Where your code goes

```
gnai_27/
├── .venv/                       ← same Python environment as all phases
├── .env                         ← API key + DATABASE_URL (Lesson 07)
├── requirements.txt             ← add chromadb, psycopg[binary], pgvector here
└── 05-vector-databases/
    ├── ROADMAP.md               ← short overview of the phase
    ├── concepts/                ← 📚 these lessons (you are here)
    └── code/                    ← 💻 YOUR code goes here
        ├── l01_brute_force.py
        ├── l03_distances.py
        ├── l04_chroma_crud.py
        ├── l05_chroma_search.py
        ├── l06_queries.sql
        ├── l07_pgvector.py
        ├── l07_repository.py
        ├── l08_hybrid.py
        ├── chroma_data/         ← Chroma saves its files here (in .gitignore)
        └── smart_notes/         ← mini project (Lesson 09)
```

File names start with `lXX_` (the lesson number), so you always know which lesson a file belongs to.
