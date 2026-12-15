# Lesson 09 — Key Settings & Words to Know

> **Goal:** Know the important request settings and the GenAI words you'll hear every day.
> **Type:** 📖 Concept + 💻 practice
> **Time:** ~45 minutes

---

## Part A — Request settings

### 1. `model`: which brain

| Model ID | Strength | Speed | Price (in / out per MTok) | Use for |
|----------|----------|-------|---------------------------|---------|
| `claude-opus-5-5` | ⭐⭐⭐ | slower | $4 / $20 | Hard reasoning, coding, agents |
| `claude-sonnet-5-5` | ⭐⭐ | medium | $2 / $10 | Most everyday tasks |
| `claude-haiku-5-5` | ⭐ | fastest | $0.10 / $0.50 | Simple tasks, high volume, practice |

💡 Put the model name in **one place** (a constant or setting) so you can switch it easily:

```python
MODEL = "claude-opus-5-5"   # change here only
```

---

### 2. `max_tokens`: the answer length limit

- The **most** tokens the model may use for this answer (thinking + text).
- It's a **limit**, not a target: a short answer stays short.
- Too low ➜ the answer is cut off (`stop_reason == "max_tokens"`), or there's no text at all.

| Situation | Good starting value |
|-----------|--------------------|
| Short classification ("positive" / "negative") | ~1,000 |
| Normal chat answers | 2,000–4,000 |
| Long documents or code (use streaming!) | 16,000+ |

---

### 3. `system`: the rules

Covered in Lesson 04. The single most important setting for quality.

---

### 4. Thinking: the model reasons before answering 🧠

Newer models can **think** (reason step by step internally) before writing the answer. This makes them much better at hard problems: math, logic, planning, code.

On `claude-opus-5-5`:
- Thinking is **always on** and **adaptive**: the model decides how much to think. Easy question ➜ little thinking. Hard question ➜ more thinking.
- Thinking tokens are **billed as output tokens** and count toward `max_tokens`.
- By default you **don't see** the thinking text (the `thinking` block comes back empty).

Want to see a **summary** of its reasoning? Ask for it:

```python
response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=8000,
    thinking={"type": "adaptive", "display": "summarized"},   # show a summary of the thinking
    messages=[{"role": "user", "content":
        "A bat and a ball cost $1.10 in total. The bat costs $1.00 more than the ball. "
        "How much does the ball cost?"}],
)

for block in response.content:
    if block.type == "thinking":
        print("🧠 THINKING SUMMARY:\n", block.thinking, "\n")
    elif block.type == "text":
        print("💬 ANSWER:\n", block.text)
```

---

### 5. `effort`: how hard the model should work ⚙️

`effort` controls **how much** thinking and detail the model puts in. More effort means better answers on hard tasks, but more tokens and time.

```python
response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=8000,
    output_config={"effort": "low"},     # low | medium | high | xhigh | max
    messages=[{"role": "user", "content": "What is 2 + 2?"}],
)
```

| Effort | Use for |
|--------|---------|
| `low` | Simple chat, quick answers, classification (cheapest, fastest) |
| `medium` | The **default** on Opus 5.5. Good for most things |
| `high` | Harder reasoning or coding |
| `xhigh` / `max` | The hardest problems, when quality matters more than cost |

---

### 6. `temperature` (an older setting you'll see in tutorials)

Many tutorials and older APIs use `temperature` (0 = predictable, 1 = creative).
**The current Claude models don't accept it** (the request fails if you send it). To control style, use your **prompt** ("be creative", "answer exactly in this format") and **structured output** (Phase 02).

> Good to know the word, because other providers and older code still use it.

---

### 7. Settings cheat sheet

```python
client.messages.create(
    model="claude-opus-5-5",                 # which model
    max_tokens=4096,                          # answer length limit (thinking + text)
    system="You are ...",                     # rules for the whole chat
    messages=[...],                           # the conversation
    output_config={"effort": "medium"},       # optional: how hard to think
    thinking={"type": "adaptive",             # optional: show a thinking summary
              "display": "summarized"},
)
```

---

## Part B — Words to know 📚

| Word | Simple meaning |
|------|---------------|
| **LLM** | Large Language Model: predicts the next token |
| **Token** | A small piece of text. Unit of cost and limits (Lesson 02) |
| **Prompt** | Everything you send to the model |
| **Completion / Response** | What the model sends back |
| **Context window** | Max tokens the model can see at once (Lesson 03) |
| **System prompt** | Developer rules for the conversation |
| **Inference** | Running the model to get an answer ("inference cost" = API cost) |
| **Latency** | How long a response takes |
| **TTFT** | Time to first token (Lesson 08) |
| **Streaming** | Sending the answer in pieces as it's generated |
| **Hallucination** | Confidently making something up |
| **Knowledge cutoff** | The date the training data ends |
| **Parameters** | The model's internal learned numbers ("a 70B model" = 70 billion parameters) |
| **Training / Pre-training** | How the model learned from huge amounts of text |
| **Fine-tuning** | Extra training on special data (rarely needed for app developers) |
| **Open vs closed models** | Open = you can download and run it (Llama, Qwen). Closed = API only (Claude, GPT) |
| **Rate limit** | Max requests or tokens per minute your account can use (429 error) |
| **Multimodal** | Can handle images, PDFs and audio, not just text |
| **Thinking / Reasoning** | The model's internal step-by-step work before answering |
| **Grounding** | Basing answers on real sources (RAG, Phase 06) |
| **Embedding** | Text turned into numbers that capture meaning (Phase 04) |
| **RAG** | Retrieval-Augmented Generation: search your docs, then answer (Phase 06) |
| **Tool calling** | The model asks your code to run a function (Phase 03) |
| **Agent** | LLM + tools + a loop that decides its own steps (Phase 07) |
| **MCP** | Model Context Protocol: a standard plug for AI tools (Phase 10) |
| **Eval** | A test set for checking LLM output quality (Phase 11) |

---

## 🧪 Exercises

1. **Thinking summary.** Run the bat-and-ball example. Read the thinking summary. Did it catch the trick? (The answer is $0.05, not $0.10.)
2. **Effort comparison.** Ask the same tricky question with `effort` = `low`, `medium` and `high`. For each one, record:
   - output tokens (`response.usage.output_tokens`)
   - time taken
   - whether the answer is correct

   Put the results in a table in *My notes*.
3. **Effort for easy tasks.** Ask "What is the capital of Japan?" with `low` vs `high`. Is there any quality difference? What about the token difference?
4. **Glossary test.** Cover the right column of the Part B table and explain 10 words out loud.
5. **Temperature error.** Add `temperature=0.5` to a request. Read the error message. (Then remove it!)

---

## ❓ Quiz

**Q1. Do thinking tokens cost money?**
<details><summary>Answer</summary>Yes. They're billed as output tokens and count toward max_tokens, even if you don't see the thinking text.</details>

**Q2. Which `effort` would you pick for classifying 100,000 support tickets?**
<details><summary>Answer</summary>`low` (simple task, high volume), maybe on a smaller model like Haiku too.</details>

**Q3. A tutorial uses `temperature=0`. What do you do with current Claude models?**
<details><summary>Answer</summary>Remove it. Control the output with clear prompts and structured output instead.</details>

**Q4. What's the difference between an open and a closed model?**
<details><summary>Answer</summary>Open models can be downloaded and run on your own machines. Closed models are only available through the provider's API.</details>

**Q5. What does "grounding" mean?**
<details><summary>Answer</summary>Making the model base its answer on real, provided sources (like retrieved documents) instead of only its memory.</details>

---

## ✅ Lesson complete when you can

- [ ] Pick a model and explain why
- [ ] Set `max_tokens` sensibly
- [ ] Explain thinking and `effort`, and when to raise or lower effort
- [ ] Explain why `temperature` isn't used with current Claude models
- [ ] Explain at least 15 words from the glossary

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 08](08-streaming.md) · ➡️ Next: [Lesson 10 — Mini Project](10-mini-project-streaming-chat-api.md)
