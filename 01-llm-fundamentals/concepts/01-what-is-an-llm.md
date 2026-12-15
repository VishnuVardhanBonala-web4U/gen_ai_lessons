# Lesson 01 — What is an LLM?

> **Goal:** Understand what an LLM really is, what it can do, and what it cannot do.
> **Type:** 📖 Concept (no code yet)
> **Time:** ~30 minutes

---

## 1. The one-line definition

**An LLM (Large Language Model) is a program that predicts the next piece of text.**

That's really it. Everything else (chatting, coding, translating, summarizing) comes from this one skill.

---

## 2. You already use a tiny version of this every day

Your phone keyboard suggests the next word:

```
You type:   "I am going to the"
Phone says:  [market] [office] [gym]
```

An LLM does the same thing, but:
- it is trained on a **huge** amount of text (books, websites, code, documentation…)
- it is **much** bigger (billions of internal numbers called **parameters**)
- so its predictions are **much** smarter

```
Input:  "The capital of France is"
LLM:    " Paris"          ← most likely next piece of text
```

---

## 3. How does it write a full answer? (the generation loop)

It predicts **one piece at a time**, adds that piece to the text, then predicts again.

```
Step 1:  "What is Python?"                                     ➜ predicts "Python"
Step 2:  "What is Python? Python"                              ➜ predicts " is"
Step 3:  "What is Python? Python is"                           ➜ predicts " a"
Step 4:  "What is Python? Python is a"                         ➜ predicts " programming"
Step 5:  "What is Python? Python is a programming"             ➜ predicts " language"
...      continues until it predicts "I'm done" (a stop signal)
```

That's why:
- answers appear **word by word** in chat apps (this is called **streaming**, Lesson 08)
- longer answers take **longer** and cost **more**

> 💡 These "pieces" are called **tokens**. You'll learn them in Lesson 02.

---

## 4. How did it learn? (simple version)

**Phase A: Pre-training** — the model reads trillions of words and practises "guess the next word" billions of times.
After this it knows grammar, facts, coding patterns and reasoning patterns.

**Phase B: Fine-tuning / alignment** — people teach it to be a **helpful assistant**: follow instructions, answer questions, refuse harmful requests, and admit when it isn't sure.

You don't need to train models. As an app developer, you **use** already-trained models through an API.

```
  Model companies (Anthropic, OpenAI, Google…)     YOU (app developer)
  ─────────────────────────────────────────        ─────────────────────
  Collect data ➜ Train ➜ Align ➜ Host as API  ───► Call the API from FastAPI
```

---

## 5. Why can ONE model do so many different tasks?

Because almost every text task can be written as "continue this text":

| Task | How it looks to the LLM |
|------|------------------------|
| Translate | "Translate to Hindi: Good morning ➜ …" |
| Summarize | "Here is an article… Summary: …" |
| Code | "Write a FastAPI endpoint that… ```python …" |
| Classify | "Is this review positive or negative? Review: … Answer: …" |
| Extract | "Get the email from this text: … Email: …" |

One model, many tasks. You control the task with your **prompt** (your input text).

---

## 6. Model vs App vs API (people mix these up!)

| Word | What it is | Example |
|------|-----------|---------|
| **Model** | The trained "brain" | Claude Opus 5.5, Claude Haiku 5.5 |
| **App** | A product for humans to chat with | claude.ai, the Claude mobile app |
| **API** | A way for **your code** to use the model | `POST /v1/messages` |
| **Provider** | The company that runs the model | Anthropic |
| **SDK** | A library that makes calling the API easy | `pip install anthropic` |

As a developer, you use the **API** through the **SDK**.

---

## 7. Think of the LLM API as a stateless REST API ⭐

You already know REST APIs. An LLM API is just like one:

```
POST /v1/messages
{
  "model": "claude-opus-5-5",
  "messages": [{"role": "user", "content": "What is an API?"}]
}

↓ response

{
  "content": [{"type": "text", "text": "An API is a way for programs to talk to each other..."}]
}
```

And it is **stateless**: it does **not** remember your previous requests.

| Normal REST API | LLM API |
|-----------------|---------|
| Server doesn't remember you, unless you send a token or session ID | Model doesn't remember you, so **you send the whole chat history every time** |

This is very important. You'll practise it in Lesson 07.

---

## 8. What an LLM is NOT

| Myth ❌ | Reality ✅ |
|--------|-----------|
| "It searches Google for answers" | No. It answers from what it learned during training (unless you give it a search **tool**, Phase 03). |
| "It is a database of facts" | No. It stores **patterns**, not exact records. It can mix facts up. |
| "It knows today's news" | No. It has a **knowledge cutoff** (the date its training data ends). |
| "It remembers our last chat" | No. The API is stateless. Apps fake memory by re-sending history. |
| "It knows my company's data" | No. You must give it that data (that's **RAG**, Phase 06). |
| "It is always correct" | No. It can **hallucinate** (confidently make things up). |
| "It can run my code / call my DB" | Not by itself. **Tool calling** (Phase 03) lets it *ask* your code to do that. |

---

## 9. The big limitations (and which phase fixes each one)

| Limitation | Meaning | Fixed in |
|------------|---------|----------|
| **Hallucination** | Makes up facts confidently | Phase 06 RAG (give it real sources) |
| **Knowledge cutoff** | Doesn't know recent events | Phase 03 tools (web search), Phase 06 RAG |
| **No memory** | Forgets between requests | Lesson 07 (chat history), Phase 07 (long-term memory) |
| **No access to your systems** | Can't read your DB or call APIs | Phase 03 tool calling, Phase 10 MCP |
| **Limited context** | Can only "see" so much text at once | Lesson 03, Phase 06 RAG |
| **Not 100% predictable** | Same question can give slightly different answers | Phase 02 (good prompts + structured output), Phase 11 (evals) |

You'll fix every one of these during the roadmap. 🎯

---

## 10. Big models vs small models

Providers usually offer a family of sizes:

| Size | Example | Good for | Trade-off |
|------|---------|----------|-----------|
| Large | Claude Opus 5.5 | Hard reasoning, coding, agents | Slower, more expensive |
| Medium | Claude Sonnet 5.5 | Most everyday tasks | Balanced |
| Small | Claude Haiku 5.5 | Simple tasks, classification, high volume | Fastest, cheapest |

**Rule of thumb:** use the smallest model that does the job well. (Your full-stack instinct of "don't over-provision servers" applies here too.)

---

## 11. What happens when you call an LLM (the full picture)

```
Your FastAPI app                 Provider (Anthropic)                     Your FastAPI app
─────────────────                ─────────────────────                    ────────────────
1. Build request        ───►     2. Text ➜ tokens                         
   (model, messages)             3. Model predicts tokens one by one      
                                 4. Tokens ➜ text                ───►     5. Read response
                                 5. Count tokens used (for billing)          (text, stop_reason, usage)
```

---

## 🧪 Exercises (no code)

1. **Explain it to a friend.** Write 3 sentences explaining what an LLM is to a non-tech friend. Write them in the *My notes* section below.
2. **Spot the limitation.** For each situation, name the limitation from section 9:
   - a) A chatbot says your company's refund window is 60 days, but it's really 30.
   - b) You ask "who won yesterday's match?" and it doesn't know.
   - c) You told the bot your name 2 messages ago, but it forgets because the app didn't send the history.
3. **Pick a model size.** Which size (large/medium/small) would you use for:
   - a) Tagging 1 million support tickets as "billing / tech / other"
   - b) An agent that plans and writes a full backend feature
   - c) A normal customer support chatbot

---

## ❓ Quiz

**Q1. What is the ONE core skill of an LLM?**
<details><summary>Answer</summary>Predicting the next piece of text (the next token).</details>

**Q2. Why do chat apps show the answer word by word?**
<details><summary>Answer</summary>Because the model generates one token at a time, and the app shows each token as soon as it's ready (streaming).</details>

**Q3. Does the LLM API remember your previous request?**
<details><summary>Answer</summary>No. It is stateless. Your app must send the whole conversation history with every request.</details>

**Q4. What is a hallucination?**
<details><summary>Answer</summary>When the model confidently says something that is false or made up.</details>

**Q5. What is the difference between claude.ai and the Claude API?**
<details><summary>Answer</summary>claude.ai is an app for humans to chat in. The API is for your code to call the model. They use separate accounts and billing.</details>

**Exercise answers:**
<details><summary>Exercise 2 & 3 answers</summary>

2a) Hallucination (and missing company data, fixed with RAG) · 2b) Knowledge cutoff · 2c) No memory (stateless API)

3a) Small (simple, high volume) · 3b) Large (hard, multi-step) · 3c) Medium (balanced), or small if the answers are simple
</details>

---

## ✅ Lesson complete when you can

- [ ] Explain "next token prediction" in your own words
- [ ] Explain why the LLM API is "stateless"
- [ ] Name 4 limitations of LLMs and which phase fixes each
- [ ] Explain model vs app vs API vs SDK

---

## 📝 My notes

>
>
>

➡️ Next: [Lesson 02 — Tokens](02-tokens.md)
