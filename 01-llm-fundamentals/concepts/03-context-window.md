# Lesson 03 — Context Window

> **Goal:** Understand the context window (the model's "working memory") and why it shapes how we build GenAI apps.
> **Type:** 📖 Concept + 💻 small practice
> **Time:** ~30 minutes

---

## 1. What is the context window?

The **context window** is the **maximum number of tokens the model can look at in one request**.

**Analogy:** it is the model's **RAM**.
- Whatever is inside the context window, the model can "see" and use.
- Whatever is outside it, the model doesn't know about.

---

## 2. What fills the context window?

Everything in one request counts:

```
┌──────────────────── CONTEXT WINDOW (e.g. 1,000,000 tokens) ────────────────────┐
│ System prompt          "You are a support assistant for ShopKart..."           │
│ Tool definitions       (Phase 03)                                              │
│ Chat history           user / assistant / user / assistant ...                 │
│ Documents              (pasted text, PDFs, RAG chunks in Phase 06)             │
│ Current question       "Where is my order?"                                    │
│ ─────────────────────────────────────────────────────────────────────────────  │
│ The model's answer     (output tokens also need room!)                         │
└────────────────────────────────────────────────────────────────────────────────┘
```

**Input + output must fit together.**

---

## 3. How big are context windows?

| Model | Context window | Max output per answer |
|-------|---------------|----------------------|
| Claude Opus 5.5 | 1,000,000 tokens | 128,000 tokens |
| Claude Sonnet 5.5 | 1,000,000 tokens | 128,000 tokens |
| Claude Haiku 5.5 | 1,000,000 tokens | 128,000 tokens |

1,000,000 tokens ≈ 750,000 words ≈ about 2,500 pages. That's huge!

> Older models (and many other providers) have smaller windows, e.g. 128K or 200K tokens. Always check the model you use.

---

## 4. "If it's so big, why not send everything?" ⭐ important

Just because you *can* fill the window doesn't mean you *should*:

| Problem | Why |
|---------|-----|
| 💰 **Cost** | You pay for **every** input token, on **every** request. 500K tokens × $4/MTok = **$2 per question** on Opus 5.5. |
| ⏱️ **Speed** | More input = slower response. |
| 🎯 **Quality** | Too much irrelevant text can distract the model. Focused context gives better answers. |
| 🔁 **Repeats** | In a chat, the history is re-sent each turn, so the cost grows with every message. |

That's why **RAG** (Phase 06) exists: instead of sending 2,000 pages, you search and send only the **5 most relevant paragraphs**.

```
Without RAG:  send whole knowledge base (500K tokens) every question  ➜ slow + expensive
With RAG:     search ➜ send top 5 chunks (3K tokens) every question   ➜ fast + cheap + focused
```

---

## 5. What happens when you go over the limit?

- If input + `max_tokens` is too big for the window, the API returns an **error** (HTTP 400) instead of an answer.
- In long chats, the history keeps growing. Eventually you must **trim** or **summarize** old messages.

Common strategies (you'll use them later):

| Strategy | Idea | Where |
|----------|------|-------|
| **Sliding window** | Keep only the last N messages | Lesson 07 |
| **Summarize old messages** | Replace old history with a short summary | Phase 07 |
| **RAG** | Retrieve only the relevant pieces | Phase 06 |
| **Prompt caching** | Make repeated, unchanging parts cheaper | Phase 11 |

---

## 6. Input limit vs output limit (don't confuse them)

| Limit | What it controls | Who sets it |
|-------|------------------|-------------|
| **Context window** | Total tokens the model can handle (input + output) | Fixed by the model |
| **Max output** | Most tokens the model can write in one answer (128K for Opus 5.5) | Fixed by the model |
| **`max_tokens`** | Most tokens **you allow** for this answer | **You**, in each request |

> ℹ️ Newer Claude models can **think** before answering (Lesson 09). That thinking also uses output tokens and counts toward `max_tokens`. So don't set `max_tokens` too low, or the answer can get cut off.

---

## 💻 Practice: ask the API about each model's limits

> Uses your Lesson 05 setup (venv + API key). Run from the `gnai_27` root with the venv active.

The **Models API** tells you each model's limits. It's free and doesn't run the model.

Create `01-llm-fundamentals/code/l03_models.py`:

```python
from dotenv import load_dotenv
load_dotenv()

import anthropic

client = anthropic.Anthropic()

print(f"{'MODEL ID':30} {'CONTEXT (input)':>16} {'MAX OUTPUT':>12}")
for model in client.models.list():
    print(f"{model.id:30} {model.max_input_tokens:>16,} {model.max_tokens:>12,}")
```

Run:

```powershell
python 01-llm-fundamentals/code/l03_models.py
```

---

## 🧪 Exercises

1. **Run `l03_models.py`.** Which models are available to you? Write down the 3 you'll use most.
2. **Chat growth.** Each chat turn adds about 200 tokens (question + answer). Your system prompt is 1,000 tokens.
   - How many input tokens are sent on turn 1? On turn 10? On turn 50?
   - Write a small Python loop that prints the input tokens for turns 1–50.
3. **Cost of "send everything".** Your company docs are 300,000 tokens. Users ask 500 questions a day.
   - Daily input cost on Opus 5.5 if you send all docs with every question?
   - Daily input cost if RAG sends only 3,000 tokens per question?
4. **Think:** why is "the model forgot what I said at the start of a very long chat" sometimes the *app's* fault, not the model's?

---

## ❓ Quiz

**Q1. What is the context window, in one sentence?**
<details><summary>Answer</summary>The maximum number of tokens (input + output) the model can handle in one request: its working memory.</details>

**Q2. Name 3 reasons not to fill the whole context window.**
<details><summary>Answer</summary>Cost (pay per token, every request), speed (more input = slower), and quality (irrelevant text distracts the model).</details>

**Q3. What's the difference between the context window and `max_tokens`?**
<details><summary>Answer</summary>The context window is the model's fixed total limit. `max_tokens` is the limit you set on how long this one answer may be.</details>

**Q4. Which phase solves "my documents are too big to send"?**
<details><summary>Answer</summary>Phase 06 (RAG): retrieve only the relevant parts.</details>

<details><summary>Exercise answers</summary>

2) Turn n sends ≈ 1,000 + 200 × n tokens (all the previous history plus the new question). Turn 1 ≈ 1,200 · turn 10 ≈ 3,000 · turn 50 ≈ 11,000.

```python
for turn in range(1, 51):
    print(turn, 1000 + 200 * turn)
```

3) Send everything: 300,000 × 500 = 150M tokens ➜ 150 × $4 = **$600/day**. With RAG: 3,000 × 500 = 1.5M ➜ 1.5 × $4 = **$6/day**. 100× cheaper.

4) The app may have trimmed old messages to save tokens, so the model never received them.
</details>

---

## ✅ Lesson complete when you can

- [ ] Explain the context window using the RAM analogy
- [ ] List what fills the context window
- [ ] Explain why RAG exists, using cost math
- [ ] Explain context window vs max output vs `max_tokens`

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 02](02-tokens.md) · ➡️ Next: [Lesson 04 — Messages & Roles](04-messages-and-roles.md)
