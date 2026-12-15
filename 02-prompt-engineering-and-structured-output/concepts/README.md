# Phase 02 — Prompt Engineering & Structured Output: Lessons

This folder is your **textbook** for Phase 02. Everything is written here, so you never lose progress in a chat.

**Why this phase matters:** your backend can't use "a nice paragraph". It needs **clean data** (JSON) that it can save to a database or return from an API. This phase teaches you to:
1. write prompts that give **good, predictable** answers
2. get **validated JSON** back from the LLM, using Pydantic (which you already know from FastAPI)

---

## ⛔ Rule: don't skip anything

Every lesson builds on the one before it. Do **every** part of each lesson: read, run the code, do the exercises, take the quiz, write notes.
Only tick a lesson when **everything** on its "✅ Lesson complete when…" list is done.

## Study order

**01 ➜ 02 ➜ 03 ➜ 04 ➜ 05 ➜ 06 ➜ 07 ➜ 08 ➜ 09 ➜ 10**, fully, in order.

> Your setup from Phase 01 (Lesson 05) is reused: the same `.venv`, `.env` and `requirements.txt` in the `gnai_27` root.
> Before every session: open a terminal in `gnai_27` and activate the venv: `.venv\Scripts\Activate.ps1`

---

## How to use these lessons

1. Follow the **study order** above.
2. Each lesson has:
   - 📖 **Concept**: the idea in simple words
   - 💻 **Practice**: code to type and run
   - 🧪 **Exercises**: small tasks to do yourself
   - ❓ **Quiz**: check yourself (answers are hidden; click to open)
   - 📝 **My notes**: an empty space to write your own notes
3. **Type** the code into the `code/` folder (`02-prompt-engineering-and-structured-output/code/`). Don't copy-paste. Typing helps you remember.
4. When you finish a lesson, tick its box below (`- [ ]` ➜ `- [x]`).
5. Stuck? Ask me and mention the phase and lesson number, e.g. *"Phase 02, Lesson 06, exercise 2 gives this error…"*.

---

## Lessons

| # | Lesson | Type | Time |
|---|--------|------|------|
| 01 | [What is Prompt Engineering?](01-what-is-prompt-engineering.md) | 📖 + 💻 | 30 min |
| 02 | [The 5 Rules of Good Prompts](02-five-rules-of-good-prompts.md) | 📖 + 💻 | 45 min |
| 03 | [Prompt Techniques](03-prompt-techniques.md) | 📖 + 💻 | 1 hour |
| 04 | [System Prompts in Depth](04-system-prompts-in-depth.md) | 📖 + 💻 | 45 min |
| 05 | [Prompt Templates & Management](05-prompt-templates-and-management.md) | 💻 Practice | 45 min |
| 06 | [Structured Output with Pydantic](06-structured-output-with-pydantic.md) ⭐ | 💻 Practice | 1.5 hours |
| 07 | [Common LLM Tasks](07-common-llm-tasks.md) | 💻 Practice | 1.5 hours |
| 08 | [Testing & Improving Prompts](08-testing-and-improving-prompts.md) | 💻 Practice | 1 hour |
| 09 | [Prompt Security](09-prompt-security.md) | 📖 + 💻 | 45 min |
| 10 | [Mini Project: Resume Parser API](10-mini-project-resume-parser.md) | 🏗️ Project | 4–6 hours |

---

## My progress (in study order)

- [ ] 01 — What is Prompt Engineering?
- [ ] 02 — The 5 Rules of Good Prompts
- [ ] 03 — Prompt Techniques
- [ ] 04 — System Prompts in Depth
- [ ] 05 — Prompt Templates & Management
- [ ] 06 — Structured Output with Pydantic
- [ ] 07 — Common LLM Tasks
- [ ] 08 — Testing & Improving Prompts
- [ ] 09 — Prompt Security
- [ ] 10 — Mini Project: Resume Parser API

---

## Where your code goes

```
gnai_27/
├── .venv/                       ← same Python environment as Phase 01
├── .env                         ← same API key
├── requirements.txt             ← add new packages here when a lesson asks
└── 02-prompt-engineering-and-structured-output/
    ├── ROADMAP.md               ← short overview of the phase
    ├── concepts/                ← 📚 these lessons (you are here)
    └── code/                    ← 💻 YOUR code goes here
        ├── llm.py               ← small shared helper (Lesson 01)
        ├── l01_vague_vs_clear.py
        ├── l02_rules.py
        ├── l03_techniques.py
        ├── l04_system_prompts.py
        ├── l05_templates.py
        ├── prompts/             ← prompt files (Lesson 05)
        ├── l06_structured.py
        ├── l07_tasks.py
        ├── l08_eval.py
        ├── l09_injection.py
        └── resume_app/          ← mini project (Lesson 10)
```

File names start with `lXX_` (the lesson number), so you always know which lesson a file belongs to.
