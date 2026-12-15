# Phase 01 — LLM Fundamentals

> **Goal:** Understand what an LLM really is, and call one from Python/FastAPI like any other API.
> **Time:** ~1 week
> **After this phase you can:** build a chat endpoint that streams answers to a frontend.

> 📚 **Full lessons (study from these):** [concepts/README.md](concepts/README.md). Ten detailed lessons with code, exercises, quizzes and a notes space.
> This file is only the short overview.

---

## Step 1 — What is an LLM? (concept, 30 min)

An LLM (Large Language Model) is a program that **predicts the next piece of text**.

```
Input:  "The capital of France is"
LLM:    " Paris"   ← most likely next word
```

It repeats that prediction again and again, which is how it writes whole answers.

**Full-stack analogy:** think of it as a **stateless API**. You send a request (text), you get a response (text).
It does **not** remember you between requests. *You* send the history every time.

✅ **Check yourself:** Why does a chatbot "forget" things if you don't send the old messages?

---

## Step 2 — Tokens (concept, 30 min)

LLMs don't read words. They read **tokens** (small chunks of text).

```
"unbelievable"  →  ["un", "believ", "able"]   = 3 tokens
Rough rule: 1 token ≈ 4 characters of English ≈ ¾ of a word
```

Why you care:
- 💰 **Cost** — you pay per token (input + output).
- 📏 **Limits** — every model has a maximum number of tokens it can handle.
- ⏱️ **Speed** — more output tokens = slower answer.

---

## Step 3 — Context window (concept, 20 min)

The **context window** is the maximum number of tokens the model can see at once
(your prompt + chat history + documents + its answer).

**Analogy:** it's the model's RAM. Whatever is not in the context window, the model doesn't know.

This is the reason **RAG** (Phase 06) exists: you can't paste your whole database into the prompt, so you fetch only the relevant parts.

---

## Step 4 — Messages & roles (concept, 20 min)

Chat APIs take a **list of messages**:

| Role | What it is | Example |
|------|-----------|---------|
| `system` | Rules / personality for the model | "You are a helpful Python tutor." |
| `user` | What the human says | "What is a list?" |
| `assistant` | What the model said before | "A list is…" |

---

## Step 5 — Setup (practical, 20 min)

```bash
mkdir code && cd code
python -m venv .venv
.venv\Scripts\activate          # Windows
pip install anthropic python-dotenv fastapi uvicorn
```

API key: follow [API_KEY_SETUP.md](../API_KEY_SETUP.md) (provider, getting the key, `.env` file, test script).
Then start every script with:

```python
from dotenv import load_dotenv
load_dotenv()    # loads ANTHROPIC_API_KEY from .env
```

Never hardcode keys in code. Never commit them to git.

---

## Step 6 — Your first LLM call (practical)

`hello_llm.py`

```python
import anthropic

client = anthropic.Anthropic()   # reads your credentials automatically

response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    system="You are a friendly tutor. Answer in 2 sentences.",
    messages=[
        {"role": "user", "content": "What is an API?"}
    ],
)

for block in response.content:
    if block.type == "text":
        print(block.text)

print("Stop reason:", response.stop_reason)   # end_turn, max_tokens, ...
print("Tokens used:", response.usage.input_tokens, "in /", response.usage.output_tokens, "out")
```

👀 **Look at:** `stop_reason` and `usage`. Those two fields tell you why the answer ended and how much it cost.

---

## Step 7 — Multi-turn chat (practical)

The model is stateless, so **you** keep the history:

```python
history = []

while True:
    user_text = input("You: ")
    history.append({"role": "user", "content": user_text})

    response = client.messages.create(
        model="claude-opus-5-5",
        max_tokens=1024,
        messages=history,
    )
    answer = "".join(b.text for b in response.content if b.type == "text")
    print("AI:", answer)

    history.append({"role": "assistant", "content": answer})
```

🧪 **Try:** tell it your name, then ask "what's my name?". Then delete the `history.append` lines and try again.

---

## Step 8 — Streaming (practical)

Users don't want to wait 10 seconds for a full answer. **Streaming** sends tokens as they're generated (like ChatGPT typing).

```python
with client.messages.stream(
    model="claude-opus-5-5",
    max_tokens=4096,
    messages=[{"role": "user", "content": "Explain REST vs GraphQL"}],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

---

## Step 9 — Key settings to know (concept)

| Setting | Meaning |
|---------|---------|
| `model` | Which model. Bigger models are smarter, smaller ones are cheaper and faster. |
| `max_tokens` | Hard limit on answer length. If it's too low, the answer gets cut off (`stop_reason == "max_tokens"`). |
| `system` | Instructions that apply to the whole conversation. |
| `temperature` | A classic concept: randomness of the output. Many older tutorials use it. Newer Claude models handle this internally and reject the parameter, so control the output with your **prompt** instead. |

Also learn these words (you'll see them everywhere):
- **Hallucination** — the model confidently makes something up. (RAG and tools help fix this.)
- **Knowledge cutoff** — the model doesn't know events after its training date.
- **Inference** — running the model to get an answer.

---

## 🏗️ Mini Project — Streaming Chat API

Build `POST /chat` in FastAPI that:
1. Accepts `{ "messages": [...] }` from the frontend.
2. Streams the answer back using `StreamingResponse`.
3. (Bonus) A simple HTML/React page that shows the text as it streams.

Starter:

```python
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
from pydantic import BaseModel
import anthropic

app = FastAPI()
client = anthropic.Anthropic()

class ChatRequest(BaseModel):
    messages: list[dict]

@app.post("/chat")
def chat(req: ChatRequest):
    def generate():
        with client.messages.stream(
            model="claude-opus-5-5",
            max_tokens=4096,
            messages=req.messages,
        ) as stream:
            for text in stream.text_stream:
                yield text
    return StreamingResponse(generate(), media_type="text/plain")
```

Run: `uvicorn main:app --reload`, then test with Postman or curl.

---

## ✅ Done when you can explain

- [ ] What a token is and why it affects cost
- [ ] What the context window is
- [ ] Why the model "forgets" and how chat history fixes it
- [ ] The difference between `system` and `user` messages
- [ ] How streaming works end to end (LLM ➜ FastAPI ➜ browser)

➡️ Next: [Phase 02 — Prompt Engineering & Structured Output](../02-prompt-engineering-and-structured-output/ROADMAP.md)
