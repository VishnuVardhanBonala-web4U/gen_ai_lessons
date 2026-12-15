# Lesson 06 — Your First LLM Call

> **Goal:** Call an LLM from Python, understand every line, read the response, calculate the cost, and handle errors.
> **Type:** 💻 Practice
> **Time:** ~1 hour
> **Before:** Lessons 05 and 01–04 are done (`test_key.py` works).

---

## 1. The code

Create `01-llm-fundamentals/code/l06_hello_llm.py` and **type** it:

```python
from dotenv import load_dotenv
load_dotenv()

import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=2048,
    system="You are a friendly tutor. Answer in 2 short sentences.",
    messages=[
        {"role": "user", "content": "What is an API?"}
    ],
)

answer = "".join(block.text for block in response.content if block.type == "text")

print("ANSWER:", answer)
print("STOP REASON:", response.stop_reason)
print("TOKENS:", response.usage.input_tokens, "in /", response.usage.output_tokens, "out")
```

Run (from the `gnai_27` root, venv active):

```powershell
python 01-llm-fundamentals/code/l06_hello_llm.py
```

🎉 **Congratulations, you just built your first GenAI program!**

---

## 2. Line by line

| Code | What it does |
|------|-------------|
| `load_dotenv()` | Loads `ANTHROPIC_API_KEY` from `.env` into the environment |
| `anthropic.Anthropic()` | Creates the API client. It finds the key itself. Create it **once** and reuse it (like a DB connection pool). |
| `client.messages.create(...)` | Sends `POST /v1/messages` and waits for the full answer |
| `model=` | Which model to use |
| `max_tokens=` | The most tokens the answer may use (including the model's thinking) |
| `system=` | The rules for this conversation |
| `messages=` | The conversation, here just one user message |
| `response.content` | A **list of blocks**. We keep only the `text` blocks |
| `response.stop_reason` | Why it stopped (`end_turn` = finished normally) |
| `response.usage` | Token counts, which equal 💰 cost |

---

## 3. Add cost tracking

Add the cost function from Lesson 02 and print the cost of every call:

```python
PRICES = {  # $ per million tokens: (input, output)
    "claude-opus-5-5": (4.00, 20.00),
    "claude-sonnet-5-5": (2.00, 10.00),
    "claude-haiku-5-5": (0.10, 0.50),
}

def cost_usd(model: str, usage) -> float:
    in_price, out_price = PRICES[model]
    return usage.input_tokens / 1_000_000 * in_price + usage.output_tokens / 1_000_000 * out_price

print(f"COST: ${cost_usd('claude-opus-5-5', response.usage):.6f}")
```

> 💡 In real apps, log `response.id`, model, tokens and cost for **every** call. Then you can see which feature costs the most. (Phase 11.)

---

## 4. Make it reusable: an `ask()` function

Real code wraps the call in a function. Create `l06_ask.py`:

```python
from dotenv import load_dotenv
load_dotenv()

import anthropic

client = anthropic.Anthropic()

def ask(question: str, system: str = "You are a helpful assistant.",
        model: str = "claude-opus-5-5", max_tokens: int = 2048) -> str:
    response = client.messages.create(
        model=model,
        max_tokens=max_tokens,
        system=system,
        messages=[{"role": "user", "content": question}],
    )
    if response.stop_reason == "max_tokens":
        print("⚠️ Warning: answer was cut off (max_tokens reached)")
    if response.stop_reason == "refusal":
        return "Sorry, I can't help with that request."
    return "".join(b.text for b in response.content if b.type == "text")


if __name__ == "__main__":
    print(ask("Give me 3 tips for writing clean Python code."))
    print("-" * 40)
    print(ask("Translate 'Good morning, how are you?' to Hindi.",
              system="You are a translator. Reply with only the translation."))
```

---

## 5. Handle errors properly

APIs fail sometimes: bad key, no credits, rate limits, network problems.
The SDK raises **typed exceptions**, so catch the specific ones first:

```python
import anthropic

try:
    print(ask("Hello!"))
except anthropic.AuthenticationError:
    print("❌ Bad API key. Check your .env file.")
except anthropic.RateLimitError:
    print("⏳ Too many requests. Wait a bit and retry.")
except anthropic.APIStatusError as e:
    print(f"❌ API error {e.status_code}: {e.message}")
except anthropic.APIConnectionError:
    print("🌐 Network problem. Check your internet connection.")
```

| Exception | HTTP | Meaning |
|-----------|------|---------|
| `AuthenticationError` | 401 | Bad or missing key |
| `PermissionDeniedError` | 403 | Key can't access this |
| `NotFoundError` | 404 | E.g. wrong model name |
| `BadRequestError` | 400 | Something in your request is invalid (read the message!) |
| `RateLimitError` | 429 | Slow down |
| `APIStatusError` | any | Parent of all the HTTP errors above |
| `APIConnectionError` | — | Couldn't reach the server |

> ℹ️ The SDK already **retries** temporary errors (like 429 and 5xx) 2 times by default. You don't need your own retry loop.

---

## 6. Compare models: speed & cost

Create `l06_compare_models.py`:

```python
import time
from dotenv import load_dotenv
load_dotenv()

import anthropic

client = anthropic.Anthropic()
question = "Explain what a REST API is in 3 sentences."

for model in ["claude-haiku-5-5", "claude-sonnet-5-5", "claude-opus-5-5"]:
    start = time.perf_counter()
    response = client.messages.create(
        model=model,
        max_tokens=2048,
        messages=[{"role": "user", "content": question}],
    )
    seconds = time.perf_counter() - start
    answer = "".join(b.text for b in response.content if b.type == "text")
    print(f"\n=== {model} ({seconds:.1f}s, {response.usage.output_tokens} output tokens) ===")
    print(answer)
```

👀 Compare: Which is fastest? Which answer is best? Is the expensive one worth it **for this question**?

---

## 🧪 Exercises

1. **Run** `l06_hello_llm.py` 3 times. Is the answer exactly the same each time? (Probably not! LLM output varies a little.)
2. **Cut it off.** Set `max_tokens=20` and ask "Explain how the internet works". What `stop_reason` do you get? Is there any answer text at all?
   *(Newer models think before they answer, and thinking uses tokens too, so with a tiny limit you may get no text at all. That's why we don't set `max_tokens` too low.)*
3. **Cost tracker.** Add `cost_usd` to `l06_ask.py` and print the cost after each call.
4. **Wrong model name.** Use `model="claude-banana"`. Which exception do you get? Catch it nicely.
5. **Mini tool.** Write a script that asks the user for a topic with `input()` and prints a 5-bullet summary of it, using `ask()`.
6. **Model compare.** Run `l06_compare_models.py` and write in *My notes* which model you'd pick for: (a) a FAQ bot, (b) code review.

---

## ❓ Quiz

**Q1. Why create the client once and reuse it?**
<details><summary>Answer</summary>It holds the HTTP connection pool and config. Creating one per call is wasteful, just like opening a new DB connection for every query.</details>

**Q2. Your answer looks cut off. What do you check first?**
<details><summary>Answer</summary>`response.stop_reason`. If it's `max_tokens`, raise `max_tokens` or ask for a shorter answer.</details>

**Q3. Which exception means a bad API key?**
<details><summary>Answer</summary>`anthropic.AuthenticationError` (HTTP 401).</details>

**Q4. Do you need to write your own retry loop for 429 errors?**
<details><summary>Answer</summary>No. The SDK retries temporary errors automatically (2 retries by default, configurable with `max_retries`).</details>

**Q5. Why might the same prompt give different answers?**
<details><summary>Answer</summary>The model picks tokens with some randomness, so the wording varies a little each time. (Phase 02 shows how to make the output predictable with structured output.)</details>

---

## ✅ Lesson complete when you can

- [ ] Write an LLM call from memory
- [ ] Get the answer text safely from `content`
- [ ] Calculate the cost of a call from `usage`
- [ ] Catch the main API errors
- [ ] Wrap calls in a reusable `ask()` function

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 04](04-messages-and-roles.md) · ➡️ Next: [Lesson 07 — Multi-turn Chat](07-multi-turn-chat.md)
