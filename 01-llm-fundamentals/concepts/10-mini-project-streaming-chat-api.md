# Lesson 10 — Mini Project: Streaming Chat App 🏗️

> **Goal:** Build a real full-stack chat app: a FastAPI backend that streams LLM answers to a browser UI.
> **Type:** 🏗️ Project
> **Time:** 3–5 hours
> **Uses:** everything from Lessons 01–09.

---

## 1. What you'll build

```
┌──────────── Browser (index.html) ────────────┐        ┌──────── FastAPI (main.py) ────────┐        ┌──── Claude API ────┐
│  Chat UI                                      │        │                                   │        │                    │
│  - keeps the chat history in JS               │  POST  │  POST /chat                       │ stream │                    │
│  - sends the whole history       ─────────────┼───────►│  - validates with Pydantic        ├───────►│  claude-opus-5-5   │
│  - shows the answer as it streams ◄───────────┼────────┤  - streams text back              │◄───────┤                    │
└───────────────────────────────────────────────┘ chunks │  GET /        ➜ serves index.html │        └────────────────────┘
                                                         │  GET /health  ➜ {"status": "ok"}  │
                                                         └───────────────────────────────────┘
```

**Features:**
- ✅ Streaming answers (text appears word by word)
- ✅ Chat memory (the history is kept in the browser and sent each time)
- ✅ System prompt on the server (users can't change it)
- ✅ Input validation with Pydantic
- ✅ Error handling
- ✅ "New chat" button

---

## 2. Folder structure

```
01-llm-fundamentals/code/chat_app/
├── main.py           ← FastAPI backend
└── static/
    └── index.html    ← frontend (plain HTML + JS, no build step)
```

---

## 3. Step 1: the simplest backend (non-streaming first)

Always start simple, then improve. Create `chat_app/main.py`:

```python
from dotenv import load_dotenv
load_dotenv()

import anthropic
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI(title="My First GenAI Chat")
client = anthropic.AsyncAnthropic()

class AskRequest(BaseModel):
    question: str

@app.post("/ask")
async def ask(req: AskRequest):
    response = await client.messages.create(
        model="claude-opus-5-5",
        max_tokens=2048,
        messages=[{"role": "user", "content": req.question}],
    )
    answer = "".join(b.text for b in response.content if b.type == "text")
    return {"answer": answer, "tokens": response.usage.output_tokens}
```

Run it (from the `chat_app` folder, venv active):

```powershell
cd 01-llm-fundamentals/code/chat_app
uvicorn main:app --reload
```

Test it in the browser at **http://127.0.0.1:8000/docs** (FastAPI's Swagger UI). Try `POST /ask`.
✅ It works? Great, now let's make it stream.

---

## 4. Step 2: the streaming backend with chat history

Replace `main.py` with the full version:

```python
from pathlib import Path
from typing import Literal

from dotenv import load_dotenv
load_dotenv()

import anthropic
from fastapi import FastAPI
from fastapi.responses import FileResponse, StreamingResponse
from pydantic import BaseModel, Field

# ---------- config ----------
MODEL = "claude-opus-5-5"
MAX_TOKENS = 4096
SYSTEM_PROMPT = (
    "You are a friendly assistant inside a learning app. "
    "Keep answers clear and short (under 150 words) unless the user asks for more."
)
MAX_HISTORY_MESSAGES = 20          # sliding window (Lesson 07)

app = FastAPI(title="My First GenAI Chat")
client = anthropic.AsyncAnthropic()   # async client for async endpoints (Lesson 08)
STATIC_DIR = Path(__file__).parent / "static"


# ---------- request models ----------
class Message(BaseModel):
    role: Literal["user", "assistant"]                 # only these two are allowed
    content: str = Field(min_length=1, max_length=10_000)

class ChatRequest(BaseModel):
    messages: list[Message] = Field(min_length=1)


# ---------- helpers ----------
def trim_history(messages: list[dict], max_messages: int) -> list[dict]:
    trimmed = messages[-max_messages:]
    while trimmed and trimmed[0]["role"] != "user":
        trimmed = trimmed[1:]
    return trimmed


# ---------- routes ----------
@app.get("/")
async def home():
    return FileResponse(STATIC_DIR / "index.html")

@app.get("/health")
async def health():
    return {"status": "ok"}

@app.post("/chat")
async def chat(req: ChatRequest):
    messages = trim_history([m.model_dump() for m in req.messages], MAX_HISTORY_MESSAGES)

    async def generate():
        try:
            async with client.messages.stream(
                model=MODEL,
                max_tokens=MAX_TOKENS,
                system=SYSTEM_PROMPT,
                messages=messages,
            ) as stream:
                async for text in stream.text_stream:
                    yield text

                final = await stream.get_final_message()
                print(f"[chat] tokens in={final.usage.input_tokens} "
                      f"out={final.usage.output_tokens} stop={final.stop_reason}")
                if final.stop_reason == "max_tokens":
                    yield "\n\n[Answer cut off: it was too long.]"
        except anthropic.RateLimitError:
            yield "\n\n[Too many requests. Please wait a moment and try again.]"
        except anthropic.APIError as e:
            print("[chat] API error:", e)
            yield "\n\n[Sorry, something went wrong. Please try again.]"

    return StreamingResponse(generate(), media_type="text/plain; charset=utf-8")
```

### What's new here

| Part | Why |
|------|-----|
| `Literal["user", "assistant"]` | Users can't send a fake `system` role |
| `Field(max_length=10_000)` | Stops someone from sending a huge message (= huge cost) |
| `SYSTEM_PROMPT` on the server | Users can't change the bot's rules |
| `trim_history` | Keeps cost and context size under control |
| `async def generate()` + `yield` | An async generator: FastAPI sends each `yield` to the browser immediately |
| `StreamingResponse` | Sends a chunked HTTP response |
| `get_final_message()` | Logs the token usage (your cost!) after each answer |
| `try/except` inside `generate` | Errors that happen mid-stream are shown in the chat, instead of breaking the connection silently |

### Test the stream from the terminal

In a **second** terminal (PowerShell):

```powershell
curl.exe -N -X POST http://127.0.0.1:8000/chat `
  -H "Content-Type: application/json" `
  -d '{\"messages\": [{\"role\": \"user\", \"content\": \"Count from 1 to 10 slowly with a word for each\"}]}'
```

`-N` turns off buffering, so you see the text arriving in pieces. (Or just test in Swagger at `/docs`. It shows the full result at the end, not the streaming.)

---

## 5. Step 3: the frontend

Create `chat_app/static/index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>My GenAI Chat</title>
  <style>
    * { box-sizing: border-box; }
    body { font-family: system-ui, sans-serif; margin: 0; background: #f4f4f6; }
    .app { max-width: 760px; margin: 0 auto; height: 100vh; display: flex; flex-direction: column; }
    header { padding: 12px 16px; display: flex; justify-content: space-between; align-items: center; }
    #chat { flex: 1; overflow-y: auto; padding: 16px; }
    .msg { padding: 10px 14px; border-radius: 12px; margin: 8px 0; max-width: 85%; white-space: pre-wrap; line-height: 1.45; }
    .user { background: #2563eb; color: white; margin-left: auto; }
    .assistant { background: white; border: 1px solid #ddd; }
    form { display: flex; gap: 8px; padding: 16px; }
    textarea { flex: 1; padding: 10px; border-radius: 8px; border: 1px solid #ccc; resize: none; font: inherit; }
    button { padding: 10px 16px; border: 0; border-radius: 8px; background: #2563eb; color: white; cursor: pointer; }
    button:disabled { background: #9ca3af; cursor: not-allowed; }
    #newChat { background: #6b7280; }
  </style>
</head>
<body>
  <div class="app">
    <header>
      <strong>🤖 My GenAI Chat</strong>
      <button id="newChat">New chat</button>
    </header>
    <div id="chat"></div>
    <form id="form">
      <textarea id="input" rows="2" placeholder="Type a message... (Enter to send, Shift+Enter for a new line)"></textarea>
      <button id="send" type="submit">Send</button>
    </form>
  </div>

  <script>
    const chatEl = document.getElementById("chat");
    const form = document.getElementById("form");
    const input = document.getElementById("input");
    const sendBtn = document.getElementById("send");

    // The chat memory lives HERE, in the browser (Lesson 07)
    let history = [];

    function addBubble(role, text) {
      const div = document.createElement("div");
      div.className = `msg ${role}`;
      div.textContent = text;            // textContent (not innerHTML) = safe from HTML injection
      chatEl.appendChild(div);
      chatEl.scrollTop = chatEl.scrollHeight;
      return div;
    }

    async function sendMessage(text) {
      history.push({ role: "user", content: text });
      addBubble("user", text);
      const bubble = addBubble("assistant", "…");
      sendBtn.disabled = true;

      let answer = "";
      try {
        const res = await fetch("/chat", {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ messages: history }),
        });
        if (!res.ok) throw new Error(`Server error ${res.status}`);

        // Read the stream piece by piece (Lesson 08, browser side)
        const reader = res.body.getReader();
        const decoder = new TextDecoder();
        while (true) {
          const { done, value } = await reader.read();
          if (done) break;
          answer += decoder.decode(value, { stream: true });
          bubble.textContent = answer;
          chatEl.scrollTop = chatEl.scrollHeight;
        }
        history.push({ role: "assistant", content: answer });
      } catch (err) {
        bubble.textContent = "⚠️ " + err.message;
        history.pop();                   // remove the user message that failed
      } finally {
        sendBtn.disabled = false;
        input.focus();
      }
    }

    form.addEventListener("submit", (e) => {
      e.preventDefault();
      const text = input.value.trim();
      if (!text || sendBtn.disabled) return;
      input.value = "";
      sendMessage(text);
    });

    // Enter = send, Shift+Enter = new line
    input.addEventListener("keydown", (e) => {
      if (e.key === "Enter" && !e.shiftKey) {
        e.preventDefault();
        form.requestSubmit();
      }
    });

    document.getElementById("newChat").addEventListener("click", () => {
      history = [];
      chatEl.innerHTML = "";
      input.focus();
    });
  </script>
</body>
</html>
```

---

## 6. Run it 🚀

```powershell
cd 01-llm-fundamentals/code/chat_app
uvicorn main:app --reload
```

Open **http://127.0.0.1:8000** in your browser.

Test:
1. "Hi, I'm Ravi and I build FastAPI apps." ➜ streams an answer ✅
2. "What's my name and what do I build?" ➜ remembers ✅
3. Click **New chat**, then ask "What's my name?" ➜ forgets ✅ (the history was cleared)
4. Watch the uvicorn terminal: you'll see token usage for each answer ✅

---

## 7. How the pieces connect (read slowly)

```
1. You type "Hi"                      ➜ JS: history = [{user: "Hi"}]
2. JS POSTs the whole history         ➜ FastAPI /chat
3. Pydantic validates the body        ➜ bad role / empty text? ➜ 422 error
4. FastAPI trims history, adds system ➜ calls Claude with stream
5. Claude streams tokens              ➜ FastAPI yields each piece
6. Browser reader.read() gets pieces  ➜ updates the bubble live
7. Stream ends                        ➜ JS: history.push({assistant: answer})
8. Next message sends BOTH turns      ➜ that's the "memory"
```

---

## 8. Bonus challenges (do as many as you like)

| # | Challenge | Skills |
|---|-----------|--------|
| 1 | **Stop button**: cancel a streaming answer with `AbortController` | Frontend streaming |
| 2 | **Model picker**: a dropdown (Haiku / Sonnet / Opus) sent in the request. Validate it on the server with `Literal[...]` | API design, validation |
| 3 | **Cost display**: after each answer, show "tokens: X, cost: $Y". (Hint: add a `GET /last-usage` endpoint, or send the usage as a special last line) | Usage tracking |
| 4 | **Save chats to SQLite**: tables `conversations` and `messages`. Load an old chat by ID | Backend persistence |
| 5 | **Markdown rendering**: show code blocks and bullet lists nicely (e.g. with the `marked` library; sanitize the HTML!) | Frontend |
| 6 | **Rate limit**: max 10 messages per minute per IP | Backend protection |
| 7 | **Personas**: a dropdown of system prompts (Tutor, Code reviewer, Translator), chosen on the **server** by name | Prompt management |
| 8 | **React version**: rebuild the frontend in React / Next.js | Your full-stack skills |

---

## 9. Common problems

| Problem | Fix |
|---------|-----|
| Text appears all at once, not streaming | Make sure you're using `StreamingResponse` with a generator that **yields**, not `return`. Check no proxy or antivirus is buffering. |
| `422 Unprocessable Entity` | The request body doesn't match `ChatRequest`. Check the field names and that the role is `user`/`assistant`. |
| `404` on `/` | `static/index.html` is missing or in the wrong folder |
| `ModuleNotFoundError` | venv not active |
| Key errors | Same as Lesson 05: `.env` must be in the `gnai_27` root |

---

## ✅ Project complete when

- [ ] The browser UI streams answers word by word
- [ ] The bot remembers earlier messages; "New chat" resets it
- [ ] Bad input is rejected with a 422 (try sending `role: "system"` in Swagger)
- [ ] Token usage is logged on the server for every answer
- [ ] You did at least **2 bonus challenges**
- [ ] You can explain the 8 steps in section 7 without looking

---

## 🎓 Phase 01 complete!

You now understand LLMs, tokens, context, messages, the API, chat memory and streaming, and you've built a real full-stack GenAI app. 🎉

**Go back and:**
1. Tick all the lessons in [README.md](README.md)
2. Tick Phase 01 in the root [ROADMAP.md](../../ROADMAP.md)

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 09](09-key-settings-and-terms.md) · ➡️ Next phase: [Phase 02 — Prompt Engineering & Structured Output](../../02-prompt-engineering-and-structured-output/ROADMAP.md)
