# Phase 03 — Tool Calling: Lessons

This folder is your **textbook** for Phase 03. Everything is written here, so you never lose progress in a chat.

> **Before this phase:** Phase 01 is complete (setup works, you can call an LLM, chat and stream) and Phase 02 is complete (prompts + structured output).

---

## ⛔ Rule: don't skip anything

Every lesson builds on the one before it. Do **every** part of each lesson: read, run the code, do the exercises, take the quiz, write notes.
Only tick a lesson when **everything** on its "✅ Lesson complete when…" list is done.

## Study order

**01 ➜ 02 ➜ 03 ➜ 04 ➜ 05 ➜ 06 ➜ 07 ➜ 08 ➜ 09 ➜ 10**, fully, in order.

(Your setup from Phase 01 Lesson 05 is reused. Lesson 08 adds one new package, `httpx`. The lesson tells you exactly when.)

## How to use these lessons

1. Follow the **study order** above.
2. Each lesson has:
   - 📖 **Concept**: the idea in simple words
   - 💻 **Practice**: code to type and run
   - 🧪 **Exercises**: small tasks to do yourself
   - ❓ **Quiz**: check yourself (answers are hidden; click to open)
   - 📝 **My notes**: an empty space to write your own notes
3. **Type** the code into the `code/` folder (`03-tool-calling/code/`). Don't copy-paste.
4. Run everything from the `gnai_27` root with the venv active, e.g. `python 03-tool-calling/code/l04_one_tool_call.py`.
5. When you finish a lesson, tick its box below (`- [ ]` ➜ `- [x]`).
6. Stuck? Ask me and mention the lesson number, e.g. *"Phase 03, Lesson 05, exercise 2 gives this error…"*.

---

## Lessons

| # | Lesson | Type | Time |
|---|--------|------|------|
| 01 | [Why Tools?](01-why-tools.md) | 📖 Concept | 30 min |
| 02 | [The Tool Calling Flow](02-the-tool-calling-flow.md) | 📖 Concept | 45 min |
| 03 | [Defining Tools](03-defining-tools.md) | 📖 + 💻 | 45 min |
| 04 | [One Tool Call, by Hand](04-one-tool-call-by-hand.md) | 💻 Practice | 1 hour |
| 05 | [The Tool Loop](05-the-tool-loop.md) | 💻 Practice | 1 hour |
| 06 | [Parallel Calls & Errors](06-parallel-calls-and-errors.md) | 💻 Practice | 1 hour |
| 07 | [Tool Choice & Safety](07-tool-choice-and-safety.md) | 📖 + 💻 | 1 hour |
| 08 | [Real Tools: Weather API, Calculator, SQLite](08-real-tools.md) | 💻 Practice | 1.5 hours |
| 09 | [Shortcut: the SDK Tool Runner](09-sdk-tool-runner.md) | 💻 Practice | 45 min |
| 10 | [Mini Project: Personal Assistant API](10-mini-project-personal-assistant.md) | 🏗️ Project | 3–5 hours |

---

## My progress (in study order)

- [ ] 01 — Why Tools?
- [ ] 02 — The Tool Calling Flow
- [ ] 03 — Defining Tools
- [ ] 04 — One Tool Call, by Hand
- [ ] 05 — The Tool Loop
- [ ] 06 — Parallel Calls & Errors
- [ ] 07 — Tool Choice & Safety
- [ ] 08 — Real Tools
- [ ] 09 — SDK Tool Runner
- [ ] 10 — Mini Project: Personal Assistant API

---

## Where your code goes

```
gnai_27/
├── .venv/   .env   .gitignore   requirements.txt      ← from Phase 01 (reused)
└── 03-tool-calling/
    ├── ROADMAP.md               ← short overview of the phase
    ├── concepts/                ← 📚 these lessons (you are here)
    └── code/                    ← 💻 YOUR code goes here
        ├── l03_tool_definitions.py
        ├── l04_one_tool_call.py
        ├── l05_tool_loop.py
        ├── l06_parallel_and_errors.py
        ├── l07_safety.py
        ├── l08_real_tools.py    ← reusable real tools (weather, calculator, todos)
        ├── l08_test_tools.py
        ├── l08_agent.py
        ├── l09_tool_runner.py
        └── assistant_app/       ← mini project (Lesson 10)
```

File names start with `lXX_` (the lesson number), so you always know which lesson a file belongs to.
