# Phase 11 — Production GenAI

> **Goal:** Turn demos into products that are **tested, observable, affordable and safe**.
> **Time:** 1–2 weeks
> **Why this phase was added:** a demo works once. A product needs to work 10,000 times a day, and this is where your full-stack experience helps most.

---

## Step 1 — Evals: testing LLM apps (concept + practice) ⭐ most important

LLM output changes, so normal `assert x == y` tests aren't enough. You need **evals**.

**An eval =** a list of test inputs + a way to score the outputs.

```python
test_cases = [
    {"question": "What is the refund window?", "must_contain": "30 days"},
    {"question": "Do you ship to Mars?",       "must_contain": "don't know"},
]

passed = 0
for case in test_cases:
    answer = ask(case["question"])                  # your RAG function from Phase 06
    if case["must_contain"].lower() in answer.lower():
        passed += 1
print(f"Score: {passed}/{len(test_cases)}")
```

| Grading method | When to use |
|----------------|-------------|
| **Code checks** (contains, regex, valid JSON) | Format, exact facts, fast and free |
| **LLM-as-judge** (another LLM scores the answer) | Tone, helpfulness, faithfulness |
| **Human review** | Gold standard, used to check the judge |

Rule: **every prompt or model change ➜ re-run evals.** Treat them like your CI test suite.

---

## Step 2 — Observability & tracing (concept + practice)

You need to see every LLM call: input, output, tokens, latency, cost, errors.

- Log `response.usage` (input/output tokens) and timing for **every** call.
- Use a tracing tool: **LangSmith**, **Langfuse** (open source), or **OpenTelemetry**.
- For agents, trace **each step** (which tool, which input, how long).

🧪 **Practice:** add Langfuse or LangSmith to your RAG app and find your slowest step.

---

## Step 3 — Cost control (concept) ⭐

| Lever | How |
|-------|-----|
| **Right model for the job** | Smaller, cheaper models for simple tasks (classification), bigger ones for hard reasoning |
| **Prompt caching** | Reuse a long, unchanging system prompt or documents cheaply across calls |
| **Shorter context** | Lower RAG top-k, trim chat history, summarize old messages |
| **Limit output** | Sensible `max_tokens`, ask for concise answers |
| **Batch API** | For non-urgent bulk jobs (cheaper, async) |
| **Response caching** | Cache identical questions in Redis (you know this one!) |

Track **cost per user / per feature**, not just your total bill.

---

## Step 4 — Latency (concept)

- **Stream** everything user-facing (Phase 01).
- Run independent LLM calls **in parallel** (`asyncio.gather` with the async client).
- Show progress in agent UIs ("Searching docs…").
- Measure **time to first token**: that's what users feel.

---

## Step 5 — Reliability (concept + practice)

- **Retries & timeouts**: the SDK retries temporary errors itself. Set sensible timeouts.
- **Rate limits (429)**: queue requests and back off.
- **Check `stop_reason`** every time:
  - `max_tokens` ➜ the answer was cut off
  - `refusal` ➜ the model declined; show a friendly message (some providers also support automatic fallback to another model)
  - `tool_use` ➜ the model is waiting for a tool result
- **Validate outputs** with Pydantic before trusting them.
- **Fallbacks**: if the LLM fails, show a graceful error instead of a 500.

---

## Step 6 — Security & guardrails (concept) ⭐

| Threat | Defense |
|--------|---------|
| Prompt injection (user or documents) | Separate data from instructions (XML tags), limit what tools can do |
| Data leaking between users | Filter RAG by `user_id`, never share conversation state |
| PII in logs | Mask emails, phones and IDs before logging |
| Dangerous tool actions | Least-privilege tools, human approval, audit logs |
| Abuse / spam | Auth, rate limiting per user, input length limits |
| Harmful output | Output checks / moderation for public apps |

---

## Step 7 — Deployment architecture (concept)

```
Frontend (React/Next) ──SSE/WebSocket──► FastAPI ──► LLM API
                                           │
                     ┌─────────────────────┼──────────────────────┐
                Postgres+pgvector       Redis (cache,        Worker queue (Celery/RQ/ARQ)
                (data + vectors)        rate limits)         for indexing & long agent runs
                                           │
                                 Tracing (Langfuse/LangSmith)
```

- Put long jobs (indexing PDFs, long agent runs) in **background workers**, not request handlers.
- Keep secrets in env vars / a secret manager.
- Dockerize ➜ deploy (Render, Railway, Fly.io, AWS, GCP, Azure).
- Version your prompts and track which version produced which answer.

---

## 🏗️ Mini Project — Production-ize your RAG app

Take "Chat With Your PDFs" (Phase 06/08) and add:
1. An eval set of 20 questions + a script that prints a score.
2. Tracing (Langfuse or LangSmith).
3. Token and cost logging per request.
4. Redis cache for repeated questions.
5. Per-user rate limiting.
6. Background worker for PDF indexing.
7. Docker Compose: api + worker + postgres(pgvector) + redis.

---

## ✅ Done when you can

- [ ] Write an eval set and run it after every change
- [ ] Trace and debug a slow or wrong answer
- [ ] Name 4 ways to cut LLM cost
- [ ] Handle `max_tokens`, `refusal` and rate-limit cases
- [ ] Explain 3 security risks specific to GenAI apps

➡️ Next: [Phase 12 — Capstone Project](../12-capstone-project/ROADMAP.md)
