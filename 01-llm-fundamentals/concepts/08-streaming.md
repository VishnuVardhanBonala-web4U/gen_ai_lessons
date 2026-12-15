# Lesson 08 — Streaming

> **Goal:** Show the answer word by word as it's generated, the way ChatGPT and Claude do.
> **Type:** 💻 Practice
> **Time:** ~1 hour

---

## 1. Why streaming?

Without streaming:
```
User clicks "Send" ... waits ... waits ... waits (10 seconds) ... whole answer appears at once
```

With streaming:
```
User clicks "Send" ... 0.5s ... "Python" ... "is a" ... "programming" ... "language" ...
```

The **total** time is about the same, but the user sees text almost **immediately**. It **feels** much faster.

**Key metric: time to first token (TTFT)**, meaning how long until the first word shows up. Users notice TTFT more than total time.

---

## 2. How it works

Normal request = **one** big HTTP response at the end.
Streaming request = the server sends **many small chunks** (events) as tokens are generated.

```
Your code                          API
─────────                          ───
POST /v1/messages (stream)  ───►
                            ◄───   event: message_start
                            ◄───   event: content_block_delta  "Python"
                            ◄───   event: content_block_delta  " is"
                            ◄───   event: content_block_delta  " a"
                            ◄───   ...
                            ◄───   event: message_delta  (stop_reason, usage)
                            ◄───   event: message_stop
```

**Full-stack analogy:** it's like Server-Sent Events (SSE) or a chunked HTTP response. Under the hood, it *is* SSE.

---

## 3. Basic streaming

Create `01-llm-fundamentals/code/l08_stream.py`:

```python
from dotenv import load_dotenv
load_dotenv()

import anthropic

client = anthropic.Anthropic()

with client.messages.stream(
    model="claude-opus-5-5",
    max_tokens=4096,
    messages=[{"role": "user", "content": "Explain REST vs GraphQL in 5 bullet points."}],
) as stream:
    for text in stream.text_stream:          # yields text pieces as they arrive
        print(text, end="", flush=True)      # end="" ➜ no new line; flush ➜ show immediately

print()  # final new line
```

Run it and **watch** the text appear piece by piece. 👀

| Code | Meaning |
|------|---------|
| `client.messages.stream(...)` | Same parameters as `create()`, but streams |
| `with ... as stream:` | Opens the stream and closes it properly at the end |
| `stream.text_stream` | Gives you only the **text** pieces (it skips thinking and other events) |
| `print(..., end="", flush=True)` | Prints without new lines and shows each piece right away |

---

## 4. Get the full message after streaming

You often need `stop_reason` and `usage` (for cost) after streaming finishes:

```python
with client.messages.stream(
    model="claude-opus-5-5",
    max_tokens=4096,
    messages=[{"role": "user", "content": "Write a haiku about Python."}],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)

    final = stream.get_final_message()     # the complete message, same shape as create()

print("\n\nstop_reason:", final.stop_reason)
print("tokens:", final.usage.input_tokens, "in /", final.usage.output_tokens, "out")
```

---

## 5. Measure time to first token

Create `l08_ttft.py`:

```python
import time
from dotenv import load_dotenv
load_dotenv()

import anthropic

client = anthropic.Anthropic()
question = "Explain how HTTPS works in about 150 words."

# --- without streaming ---
start = time.perf_counter()
client.messages.create(
    model="claude-opus-5-5", max_tokens=4096,
    messages=[{"role": "user", "content": question}],
)
print(f"No streaming: first text after {time.perf_counter() - start:.1f}s (all at once)")

# --- with streaming ---
start = time.perf_counter()
first_token_time = None
with client.messages.stream(
    model="claude-opus-5-5", max_tokens=4096,
    messages=[{"role": "user", "content": question}],
) as stream:
    for text in stream.text_stream:
        if first_token_time is None:
            first_token_time = time.perf_counter() - start
total = time.perf_counter() - start
print(f"Streaming:    first text after {first_token_time:.1f}s, finished after {total:.1f}s")
```

👀 Compare the two "first text after" numbers. That's why every chat UI streams.

---

## 6. Look at the raw events (optional, to understand)

```python
with client.messages.stream(
    model="claude-opus-5-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Say hello in 5 words."}],
) as stream:
    for event in stream:
        print(event.type)
```

You'll see event types like `message_start`, `content_block_start`, `content_block_delta`, `content_block_stop`, `message_delta` and `message_stop` (plus a few helper events the SDK adds, such as `text`).
You rarely need these. `text_stream` is enough for most apps. But now you know what's underneath.

---

## 7. Streaming chatbot (Lesson 07 + streaming)

Upgrade your chatbot. Create `l08_stream_chat.py`:

```python
from dotenv import load_dotenv
load_dotenv()

import anthropic

client = anthropic.Anthropic()
history: list[dict] = []

while True:
    user_text = input("\nYou: ").strip()
    if user_text.lower() == "quit":
        break
    history.append({"role": "user", "content": user_text})

    print("AI: ", end="", flush=True)
    answer = ""
    with client.messages.stream(
        model="claude-opus-5-5",
        max_tokens=4096,
        system="You are a friendly assistant.",
        messages=history,
    ) as stream:
        for text in stream.text_stream:
            print(text, end="", flush=True)
            answer += text                  # collect the pieces into the full answer

    history.append({"role": "assistant", "content": answer})
    print()
```

Notice: we **collect** the pieces into `answer` so we can save the full text in history.

---

## 8. Async streaming (for FastAPI)

FastAPI is async, so in web apps you'll use the **async client**:

```python
import asyncio
from dotenv import load_dotenv
load_dotenv()

import anthropic

client = anthropic.AsyncAnthropic()      # ← async version

async def main():
    async with client.messages.stream(   # ← async with
        model="claude-opus-5-5",
        max_tokens=4096,
        messages=[{"role": "user", "content": "Tell me a fun fact about space."}],
    ) as stream:
        async for text in stream.text_stream:   # ← async for
            print(text, end="", flush=True)
    print()

asyncio.run(main())
```

The same code, with `async`/`await` versions. You'll use this in the mini project (Lesson 10).

---

## 9. When to stream / when not to

| Stream ✅ | Don't need to stream ❌ |
|----------|------------------------|
| Chat UIs, anything a human watches | Background jobs (summarizing 1,000 docs overnight) |
| Long answers | Short classification ("positive"/"negative") |
| Long-running requests (streaming also avoids HTTP timeouts on very long outputs) | When you need the full JSON before doing anything (Phase 02) |

---

## 🧪 Exercises

1. **Run `l08_stream.py`.** Then ask for a long answer ("Write a 500-word story") and watch it stream.
2. **TTFT.** Run `l08_ttft.py` and write both numbers in *My notes*.
3. **Usage after streaming.** Add `get_final_message()` to `l08_stream_chat.py` and print tokens and cost after each answer.
4. **Speed test.** Stream the same question with `claude-haiku-5-5` and `claude-opus-5-5`. Which has the faster TTFT?
5. **Typing effect.** For fun, add `time.sleep(0.02)` after each printed piece in the terminal. (Never do this in real apps!)
6. **Async.** Run the async example from section 8. Then make it ask 3 different questions **at the same time** with `asyncio.gather`. (Hint: write an `async def ask_stream(q)` function and collect the text instead of printing it.)

---

## ❓ Quiz

**Q1. Does streaming make the total answer time shorter?**
<details><summary>Answer</summary>Not really. The total time is about the same. It makes the time to first token much shorter, so the app *feels* faster.</details>

**Q2. What does `stream.text_stream` give you?**
<details><summary>Answer</summary>Only the text pieces of the answer, as they arrive.</details>

**Q3. How do you get `usage` and `stop_reason` when streaming?**
<details><summary>Answer</summary>Call `stream.get_final_message()` at the end, inside the `with` block.</details>

**Q4. In a streaming chatbot, why do we collect the pieces into `answer`?**
<details><summary>Answer</summary>To save the full answer text into the history for the next turn.</details>

**Q5. Which client do you use inside FastAPI's async endpoints?**
<details><summary>Answer</summary>`anthropic.AsyncAnthropic()`, with `async with` and `async for`.</details>

---

## ✅ Lesson complete when you can

- [ ] Stream an answer to the terminal
- [ ] Get usage and stop_reason after streaming
- [ ] Explain time to first token (TTFT)
- [ ] Build a streaming chatbot with memory
- [ ] Use the async client

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 07](07-multi-turn-chat.md) · ➡️ Next: [Lesson 09 — Key Settings & Words to Know](09-key-settings-and-terms.md)
