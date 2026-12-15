# Lesson 07 — Multi-turn Chat (Memory)

> **Goal:** Build a real chatbot that "remembers" the conversation, and understand how that memory actually works.
> **Type:** 💻 Practice
> **Time:** ~1 hour

---

## 1. The problem: the model forgets

Remember from Lesson 01: the API is **stateless**.

```
Request 1:  "Hi, I'm Ravi."        ➜  "Nice to meet you, Ravi!"
Request 2:  "What's my name?"      ➜  "I don't know your name."   😕
```

Request 2 has no idea that Request 1 ever happened.

---

## 2. The solution: send the history every time

**You** keep a list of all messages and send the **whole list** on every request:

```
Request 1 sends:  [user: "Hi, I'm Ravi."]
                  ➜ "Nice to meet you, Ravi!"

Request 2 sends:  [user: "Hi, I'm Ravi.",
                   assistant: "Nice to meet you, Ravi!",
                   user: "What's my name?"]
                  ➜ "Your name is Ravi!"   🎉
```

**Full-stack analogy:** it's like a stateless REST API where the client sends the full cart in every request instead of the server storing a session.

That's all "chat memory" is: **your code re-sending the history.**

---

## 3. Build it: terminal chatbot

Create `01-llm-fundamentals/code/l07_chat.py`:

```python
from dotenv import load_dotenv
load_dotenv()

import anthropic

client = anthropic.Anthropic()

MODEL = "claude-opus-5-5"
SYSTEM = "You are a friendly assistant. Keep answers short (under 80 words)."

history: list[dict] = []

print("Chat started! Type 'quit' to exit.\n")

while True:
    user_text = input("You: ").strip()
    if not user_text:
        continue
    if user_text.lower() == "quit":
        break

    # 1. Add the user's message to the history
    history.append({"role": "user", "content": user_text})

    # 2. Send the WHOLE history
    response = client.messages.create(
        model=MODEL,
        max_tokens=2048,
        system=SYSTEM,
        messages=history,
    )
    answer = "".join(b.text for b in response.content if b.type == "text")

    # 3. Add the model's answer to the history
    history.append({"role": "assistant", "content": answer})

    print(f"AI: {answer}")
    print(f"   [turn {len(history)//2} | input tokens: {response.usage.input_tokens}]\n")
```

Run it:

```powershell
python 01-llm-fundamentals/code/l07_chat.py
```

Test it:
```
You: Hi, I'm Ravi and I'm learning GenAI.
You: What's my name and what am I learning?
```

👀 **Watch the `input tokens` number grow every turn.** That's the history being re-sent.

---

## 4. Prove it: break the memory

Comment out step 1 (the user append) and step 3 (the assistant append), and send only the current message:

```python
response = client.messages.create(
    model=MODEL, max_tokens=2048, system=SYSTEM,
    messages=[{"role": "user", "content": user_text}],   # only the current message
)
```

Ask "What's my name?" again. It forgets! Now you **know**, not just believe, how chat memory works. Undo the change afterwards.

---

## 5. The cost problem of long chats

Each turn re-sends **everything** before it:

```
Turn 1:  system + 1 message                     ~   300 tokens
Turn 5:  system + 9 messages                    ~ 1,500 tokens
Turn 20: system + 39 messages                   ~ 6,000 tokens
Turn 100: system + 199 messages                 ~30,000 tokens  (on every request!)
```

Long chats get **slower and more expensive**, and eventually hit the context window limit.

---

## 6. Fix 1: sliding window (keep the last N messages)

The simplest fix: only send the most recent messages.

```python
def trim_history(history: list[dict], max_messages: int = 20) -> list[dict]:
    """Keep only the last `max_messages` messages, starting with a user message."""
    trimmed = history[-max_messages:]
    # the conversation must start with a 'user' message
    while trimmed and trimmed[0]["role"] != "user":
        trimmed = trimmed[1:]
    return trimmed
```

Use it when sending:

```python
response = client.messages.create(
    model=MODEL, max_tokens=2048, system=SYSTEM,
    messages=trim_history(history, max_messages=10),
)
```

| ✅ Pro | ❌ Con |
|--------|--------|
| Simple, and cost stays capped | Forgets old details (e.g. the name from turn 1) |

> Better fixes come later: **summarize** old messages (Phase 07), put important facts in the **system prompt**, or use **long-term memory** in a DB (Phase 07).

---

## 7. Fix 2: save the chat to a file (persistence)

When your script stops, `history` is lost. Let's save it to JSON, like saving to a DB:

```python
import json
from pathlib import Path

CHAT_FILE = Path(__file__).parent / "chat_history.json"

def load_history() -> list[dict]:
    if CHAT_FILE.exists():
        return json.loads(CHAT_FILE.read_text(encoding="utf-8"))
    return []

def save_history(history: list[dict]) -> None:
    CHAT_FILE.write_text(json.dumps(history, indent=2, ensure_ascii=False), encoding="utf-8")
```

- At the start: `history = load_history()`
- After each answer: `save_history(history)`

Now you can stop the script, start it again, and the bot still remembers you. 🎉

> In a real web app you'd store messages in Postgres: a `conversations` table and a `messages` table (`conversation_id`, `role`, `content`, `created_at`). Same idea.

---

## 8. Commands for your chatbot

Add simple commands to make it nicer:

```python
if user_text == "/reset":
    history = []
    save_history(history)
    print("🧹 History cleared.\n")
    continue

if user_text == "/history":
    for m in history:
        print(f"  {m['role']}: {m['content'][:60]}")
    continue
```

---

## 🧪 Exercises

1. **Build `l07_chat.py`** and have a 5-turn conversation. Write down how the input tokens grew.
2. **Break the memory** (section 4) and see it forget. Then fix it again.
3. **Sliding window test.** Use `trim_history(history, max_messages=4)`. Tell it your name, chat for 4 more turns, then ask your name. What happens? Why?
4. **Persistence.** Add `load_history` / `save_history`. Restart the script and ask "What did we talk about?"
5. **Commands.** Add `/reset` and `/history`.
6. **Cost per chat.** Add up `cost_usd(...)` (from Lesson 06) for every turn and print the total when the user types `quit`.
7. **Challenge.** Add `/model haiku` and `/model opus` commands that switch the model mid-chat. Does the new model still "remember"? (Yes! The history is just data.)

---

## ❓ Quiz

**Q1. Where does chat "memory" really live?**
<details><summary>Answer</summary>In your app: the history list (or DB) that your code sends with every request. The model itself remembers nothing.</details>

**Q2. Why does each turn of a chat cost more than the last one?**
<details><summary>Answer</summary>Because the whole history is re-sent each time, so input tokens keep growing.</details>

**Q3. What is the downside of a sliding window?**
<details><summary>Answer</summary>Old messages are dropped, so the bot forgets older details.</details>

**Q4. Why must the trimmed history start with a `user` message?**
<details><summary>Answer</summary>The conversation format expects the first message to be from the user.</details>

**Q5 (Exercise 7). Why does a different model still "remember" the chat?**
<details><summary>Answer</summary>Because memory is just the history you send. Any model that receives the same messages sees the same conversation.</details>

---

## ✅ Lesson complete when you can

- [ ] Explain why the model forgets and how history fixes it
- [ ] Build a terminal chatbot with memory from scratch
- [ ] Trim history with a sliding window
- [ ] Save and load chat history to a file

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 06](06-first-llm-call.md) · ➡️ Next: [Lesson 08 — Streaming](08-streaming.md)
