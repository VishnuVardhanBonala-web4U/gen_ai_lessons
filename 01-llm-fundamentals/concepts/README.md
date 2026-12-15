# Phase 01 — LLM Fundamentals: Lessons

This folder is your **textbook** for Phase 01. Everything is written here, so you never lose progress in a chat.

---

## ⛔ Rule: don't skip anything

Every lesson builds on the one before it. Do **every** part of each lesson: read, run the code, do the exercises, take the quiz, write notes.
Only tick a lesson when **everything** on its "✅ Lesson complete when…" list is done.

## Study order

1. **Lesson 05 (Setup) first**, so every code example can run as you read.
2. Then **01 ➜ 02 ➜ 03 ➜ 04 ➜ 06 ➜ 07 ➜ 08 ➜ 09 ➜ 10**, fully, in order.

## How to use these lessons

1. Follow the **study order** above.
2. Each lesson has:
   - 📖 **Concept**: the idea in simple words
   - 💻 **Practice**: code to type and run
   - 🧪 **Exercises**: small tasks to do yourself
   - ❓ **Quiz**: check yourself (answers are hidden; click to open)
   - 📝 **My notes**: an empty space to write your own notes
3. **Type** the code into the `code/` folder (`01-llm-fundamentals/code/`). Don't copy-paste. Typing helps you remember.
4. When you finish a lesson, tick its box below (`- [ ]` ➜ `- [x]`).
5. Stuck? Ask me and mention the lesson number, e.g. *"Lesson 06, exercise 3 gives this error…"*.

---

## Lessons

| # | Lesson | Type | Time |
|---|--------|------|------|
| 01 | [What is an LLM?](01-what-is-an-llm.md) | 📖 Concept | 30 min |
| 02 | [Tokens](02-tokens.md) | 📖 + 💻 | 45 min |
| 03 | [Context Window](03-context-window.md) | 📖 + 💻 | 30 min |
| 04 | [Messages, Roles & the Response](04-messages-and-roles.md) | 📖 + 💻 | 45 min |
| 05 | [Setup: Python, venv, API key](05-setup.md) | 💻 Setup | 30–45 min |
| 06 | [Your First LLM Call](06-first-llm-call.md) | 💻 Practice | 1 hour |
| 07 | [Multi-turn Chat (Memory)](07-multi-turn-chat.md) | 💻 Practice | 1 hour |
| 08 | [Streaming](08-streaming.md) | 💻 Practice | 1 hour |
| 09 | [Key Settings & Words to Know](09-key-settings-and-terms.md) | 📖 + 💻 | 45 min |
| 10 | [Mini Project: Streaming Chat App](10-mini-project-streaming-chat-api.md) | 🏗️ Project | 3–5 hours |

> 💡 Lessons 01–04 are mostly reading, with small code examples. Lesson 05 sets up your computer, which is why it comes first. From Lesson 06 on, you write code every day.

---

## My progress (in study order)

- [ ] 05 — Setup
- [ ] 01 — What is an LLM?
- [ ] 02 — Tokens
- [ ] 03 — Context Window
- [ ] 04 — Messages, Roles & the Response
- [ ] 06 — Your First LLM Call
- [ ] 07 — Multi-turn Chat
- [ ] 08 — Streaming
- [ ] 09 — Key Settings & Words to Know
- [ ] 10 — Mini Project: Streaming Chat App

---

## Where your code goes

```
gnai_27/
├── .venv/                       ← one Python environment for ALL phases (made in Lesson 05)
├── .env                         ← your API key (never commit!)
├── .gitignore
└── 01-llm-fundamentals/
    ├── ROADMAP.md               ← short overview of the phase
    ├── concepts/                ← 📚 these lessons (you are here)
    └── code/                    ← 💻 YOUR code goes here
        ├── test_key.py
        ├── l02_count_tokens.py
        ├── l06_hello_llm.py
        ├── l07_chat.py
        ├── l08_stream.py
        └── chat_app/            ← mini project (Lesson 10)
```

File names start with `lXX_` (the lesson number), so you always know which lesson a file belongs to.
