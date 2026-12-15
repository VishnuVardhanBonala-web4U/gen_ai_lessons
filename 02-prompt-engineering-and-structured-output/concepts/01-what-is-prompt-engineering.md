# Lesson 01 — What is Prompt Engineering?

> **Goal:** Understand what a prompt is, why the same model gives great or bad answers depending on the prompt, and set up a small helper you'll use in every lesson.
> **Type:** 📖 Concept + 💻 small practice
> **Time:** ~30 minutes
> **Before:** Phase 01 is complete (your venv and `.env` work).

---

## 1. What is a prompt?

A **prompt** is **everything** you send to the model:
- the **system prompt** (rules)
- the **messages** (the conversation, including the user's question)
- any **data** you include (a document, an email, a resume…)
- any **examples** you show

```
┌─────────────────── THE PROMPT ───────────────────┐
│ system:   "You are a support assistant..."        │
│ messages: user: "Summarize this email: <email>…"  │
│           (examples, data, the question)          │
└───────────────────────────────────────────────────┘
                        │
                        ▼
                   LLM answer
```

**Prompt engineering** = writing that input **clearly**, so the model gives the answer you actually want.

It is not magic and not secret tricks. It is mostly **clear communication**.

---

## 2. The big idea: better input ➜ better output

The model only knows **what you tell it**. It can't read your mind.

| You think… | You write… | The model gets… |
|-----------|------------|-----------------|
| "Summarize this for my manager, 3 bullets, no tech words" | "Summarize this" | Only "summarize this" ➜ guesses the length, style and audience |

**Analogy:** writing a prompt is like writing a **ticket for a new teammate** who is very smart but knows nothing about your project.

| Bad ticket ❌ | Good ticket ✅ |
|--------------|---------------|
| "Fix the login" | "Login fails with a 500 error when the email has uppercase letters. Expected: login works for any case. Files: `auth/service.py`. Please add a test." |

The smart teammate can do great work, but **only** if the ticket is clear. Same with the LLM.

---

## 3. Why developers need prompt engineering

In Phase 01 you chatted with the model. In real apps, **your code** writes the prompts, and your code needs **reliable** results:

| Chat use | App use |
|----------|---------|
| A human reads the answer and asks again if it's bad | Code uses the answer directly. A bad answer = a bug |
| Any format is fine | Exact format needed (JSON, a category name, a number) |
| Run once | Run 10,000 times a day, so it must work **every** time |

So in apps, prompts are **code**. They need to be:
- ✅ clear
- ✅ tested (Lesson 08)
- ✅ versioned (Lesson 05)
- ✅ safe (Lesson 09)

---

## 4. What prompt engineering can and can't fix

| Can fix ✅ | Can't fix ❌ |
|-----------|-------------|
| Wrong format, length or tone | The model doesn't know your private data (➜ RAG, Phase 06) |
| Vague or off-topic answers | The model can't access live data (➜ tools, Phase 03) |
| Inconsistent output | A task far beyond the model's ability (➜ use a stronger model or split the task) |
| Missing steps in reasoning | |

---

## 5. The prompt engineering loop

You almost never write the perfect prompt on the first try. You **iterate**, like debugging:

```
   ┌────────────► 1. Write the prompt
   │                     │
   │              2. Run it on several test inputs
   │                     │
   │              3. Look at the outputs: what's wrong?
   │                     │
   └──────────── 4. Improve the prompt (one change at a time)
```

You'll make this loop **automatic** in Lesson 08 (testing prompts).

---

## 💻 Practice 1: create a small helper

You'll call the LLM in every lesson. Instead of repeating the same code, make a tiny helper module.

Create `02-prompt-engineering-and-structured-output/code/llm.py`:

```python
from dotenv import load_dotenv
load_dotenv()

import anthropic

client = anthropic.Anthropic()
MODEL = "claude-opus-5-5"


def ask(prompt: str, system: str | None = None, max_tokens: int = 4096) -> str:
    """Send one user message and return the answer text."""
    params = {
        "model": MODEL,
        "max_tokens": max_tokens,
        "messages": [{"role": "user", "content": prompt}],
    }
    if system:
        params["system"] = system

    response = client.messages.create(**params)

    if response.stop_reason == "max_tokens":
        print("⚠️ Warning: answer was cut off (max_tokens reached)")
    if response.stop_reason == "refusal":
        return "[The model declined this request.]"
    return "".join(b.text for b in response.content if b.type == "text")
```

| Code | Why |
|------|-----|
| `client = anthropic.Anthropic()` | Created **once** when the module is imported, then reused |
| `MODEL = ...` | One place to change the model for all lessons |
| `params = {...}` then `**params` | Only adds `system` when you give one |
| `stop_reason` checks | Good habit from Phase 01: always check why the answer ended |

Other files in the `code/` folder can now do:

```python
from llm import ask
print(ask("Hello!"))
```

> ℹ️ Run your scripts **from inside the `code` folder** so `from llm import ask` works:
> ```powershell
> cd 02-prompt-engineering-and-structured-output/code
> python l01_vague_vs_clear.py
> ```
> `load_dotenv()` still finds the `.env` in the `gnai_27` root, because it searches parent folders.

---

## 💻 Practice 2: vague vs clear

Create `code/l01_vague_vs_clear.py`:

```python
from llm import ask

article = """
Our company moved its main database from MySQL to PostgreSQL last month.
The migration took 3 weeks. We had 2 hours of downtime on the final night.
Query speed improved by 40% on average. Two old reports broke and were fixed in 2 days.
Next quarter we plan to add read replicas to handle more traffic.
"""

vague = f"Summarize this: {article}"

clear = f"""Summarize the update below for a non-technical manager.

Rules:
- Exactly 3 bullet points
- Each bullet under 15 words
- No technical words like "replica" or "query"
- Last bullet should be about what happens next

<update>
{article}
</update>"""

print("===== VAGUE PROMPT =====")
print(ask(vague))
print("\n===== CLEAR PROMPT =====")
print(ask(clear))
```

Run it and compare. 👀 Which answer could you paste straight into an email to your manager?

---

## 🧪 Exercises

1. **Run `l01_vague_vs_clear.py` twice.** Does the vague prompt give a different length or style each time? Does the clear one stay more consistent?
2. **Rewrite a bad ticket.** Write a clear prompt for: "write a product description for headphones". Add the audience, the length, the tone and the features to mention. Run both versions.
3. **Your own example.** Think of a task from your full-stack work (e.g. "write a commit message from this diff", "explain this error to a junior"). Write a vague prompt and a clear prompt, run both, and write the difference in *My notes*.
4. **Can or can't?** For each problem, decide whether a better prompt can fix it or not:
   - a) The answer is too long
   - b) The bot doesn't know your company's holiday policy
   - c) The bot answers in English but users want Hindi
   - d) The bot doesn't know today's stock price

---

## ❓ Quiz

**Q1. What is a prompt?**
<details><summary>Answer</summary>Everything you send to the model: system prompt, messages, data and examples.</details>

**Q2. Why does prompt quality matter more in apps than in chat?**
<details><summary>Answer</summary>In apps, code uses the answer directly, often thousands of times, so it must be reliable and in an exact format. In chat, a human can just ask again.</details>

**Q3. Give the "new teammate" analogy in one sentence.**
<details><summary>Answer</summary>The model is like a very smart new teammate who knows nothing about your project, so it can only do great work if your instructions (the ticket) are clear and complete.</details>

**Q4. Can a better prompt make the model know your private company data?**
<details><summary>Answer</summary>No. You must give it the data, for example with RAG (Phase 06).</details>

<details><summary>Exercise 4 answers</summary>

a) Prompt ✅ (say the length) · b) Can't ❌ (needs the data: RAG) · c) Prompt ✅ ("Answer in Hindi") · d) Can't ❌ (needs live data: a tool)
</details>

---

## ✅ Lesson complete when you can

- [ ] Explain what a prompt is and what prompt engineering means
- [ ] Explain why prompts in apps are like code
- [ ] Name what prompts can and can't fix
- [ ] Your `code/llm.py` helper works
- [ ] You ran the vague vs clear comparison and saw the difference

---

## 📝 My notes

>
>
>

➡️ Next: [Lesson 02 — The 5 Rules of Good Prompts](02-five-rules-of-good-prompts.md)
