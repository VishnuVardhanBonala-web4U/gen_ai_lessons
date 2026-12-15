# Lesson 04 — Messages, Roles & the Response

> **Goal:** Understand exactly what you **send** to the LLM API and what you **get back**.
> **Type:** 📖 Concept + 💻 small practice
> **Time:** ~45 minutes

---

## 1. The request: 3 main parts

```python
client.messages.create(
    model="claude-opus-5-5",              # 1. WHICH model
    max_tokens=1024,                      #    (limit on the answer length)
    system="You are a Python tutor.",     # 2. RULES for the whole conversation
    messages=[                            # 3. The CONVERSATION
        {"role": "user", "content": "What is a list?"},
    ],
)
```

**Full-stack analogy:** it's a `POST` request with a JSON body. The SDK just builds that JSON for you.

---

## 2. The roles ⭐

| Role | Who | What it's for | Example |
|------|-----|---------------|---------|
| **system** | You (the developer) | Rules, personality, background info for the whole chat | "You are a friendly support agent for ShopKart. Answer in under 80 words." |
| **user** | The human (or your app) | Questions and instructions | "Where is my order #123?" |
| **assistant** | The model | The model's previous answers | "Your order is out for delivery." |

### Important: in the Claude API, `system` is a separate parameter

```python
# ✅ Claude API
client.messages.create(system="You are...", messages=[{"role": "user", ...}])

# ℹ️ Some other providers (and older tutorials) put system inside messages:
# messages=[{"role": "system", "content": "You are..."}, {"role": "user", ...}]
```

Both styles mean the same idea. Just follow the SDK you're using.

---

## 3. The conversation format

`messages` is a **list**, in time order. User and assistant take turns:

```python
messages = [
    {"role": "user",      "content": "Hi, I'm Ravi."},
    {"role": "assistant", "content": "Hi Ravi! How can I help?"},
    {"role": "user",      "content": "What's my name?"},     # ← latest message, last in the list
]
```

Rules:
- ✅ Start with a `user` message.
- ✅ Alternate `user` ➜ `assistant` ➜ `user` …
- ✅ The last message is normally `user` (the thing to answer now).

> 💡 You can also write the assistant messages yourself, as "fake history". This is a trick to show the model examples of how it should reply (few-shot prompting, Phase 02).

---

## 4. The system prompt: your most powerful setting

The system prompt changes **how** the model behaves for the whole chat.

| System prompt | Effect |
|---------------|--------|
| "You are a helpful assistant." | Generic answers |
| "You are a senior Python developer. Be concise. Show code first." | Short, code-heavy answers |
| "You are a tutor for 10-year-olds. Use simple words and fun examples." | Very simple language |
| "You are a support bot for ShopKart. Only answer questions about orders, refunds and delivery. For anything else, politely say you can't help." | Stays on topic |

Good system prompts usually include:
1. **Role**: who the model is
2. **Task**: what it should do
3. **Rules**: tone, length, format, what NOT to do
4. **Context**: background facts it needs (company name, product info…)

---

## 5. `content` can be a string OR a list of blocks

Simple (what you'll use most):

```python
{"role": "user", "content": "What is FastAPI?"}
```

Advanced (a list of **content blocks**):

```python
{"role": "user", "content": [
    {"type": "text", "text": "What is in this image?"},
    {"type": "image", "source": {...}},          # images, PDFs, tool results…
]}
```

You'll use blocks later for images, PDFs and tool results (Phase 03). For now, use strings.

---

## 6. The response: what comes back ⭐

The response is an object. Its main fields:

```
response
├── id            "msg_01AbC..."                   unique ID (good for logging)
├── model         "claude-opus-5-5"                which model answered
├── role          "assistant"
├── content       [ list of BLOCKS ]               ← the answer lives here
├── stop_reason   "end_turn"                       WHY the answer ended
└── usage
    ├── input_tokens    25                          tokens you sent
    └── output_tokens   112                         tokens it wrote (incl. thinking)
```

### `content` is a LIST of blocks, not a plain string ⚠️

The answer can contain different **block types**:

| Block type | What it is | When you see it |
|-----------|-----------|-----------------|
| `text` | The written answer | Almost always |
| `thinking` | The model's internal reasoning step | Newer models think before answering (Lesson 09) |
| `tool_use` | The model asks to call one of your tools | Phase 03 |

That's why you **don't** write `response.content[0].text`: the first block could be a `thinking` block!
Always pick the `text` blocks:

```python
answer = "".join(block.text for block in response.content if block.type == "text")
```

### `stop_reason`: why did it stop?

| Value | Meaning | What to do |
|-------|---------|------------|
| `end_turn` | Finished normally ✅ | Use the answer |
| `max_tokens` | Hit your `max_tokens` limit ✂️ | Answer is cut off. Raise `max_tokens` or ask for shorter answers. |
| `tool_use` | Wants to call a tool 🔧 | Phase 03 |
| `refusal` | Declined the request 🚫 | Show a friendly message |
| `stop_sequence` | Hit a custom stop text you set | Rarely used |
| `pause_turn` | A long server-side step paused | Advanced (later phases) |

**Habit to build:** always check `stop_reason` before trusting the answer.

---

## 💻 Practice: see the raw response

> Uses your Lesson 05 setup (venv + API key). Run from the `gnai_27` root with the venv active.

Create `01-llm-fundamentals/code/l04_inspect_response.py`:

```python
from dotenv import load_dotenv
load_dotenv()

import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    system="You are a helpful tutor. Answer in 2 sentences.",
    messages=[{"role": "user", "content": "What is an HTTP status code?"}],
)

# 1. The whole response as pretty JSON (it's a Pydantic model!)
print(response.model_dump_json(indent=2))

# 2. Each block, one by one
print("\n--- BLOCKS ---")
for i, block in enumerate(response.content):
    print(i, block.type)

# 3. Just the answer text
answer = "".join(b.text for b in response.content if b.type == "text")
print("\n--- ANSWER ---\n", answer)

# 4. Why it stopped + tokens used
print("\nstop_reason:", response.stop_reason)
print("usage:", response.usage.input_tokens, "in /", response.usage.output_tokens, "out")
```

Run:

```powershell
python 01-llm-fundamentals/code/l04_inspect_response.py
```

👀 Look at the printed JSON carefully. Do you see a `thinking` block before the `text` block? (Its text may be empty by default. Lesson 09 explains why.)

---

## 🧪 Exercises

1. **Same question, 3 personalities.** Ask "What is Docker?" with these 3 system prompts and compare:
   - "You are a senior DevOps engineer. Be technical and brief."
   - "Explain like I'm 10 years old."
   - "Answer only with a haiku poem."
2. **Fake history.** Build a `messages` list where the *assistant* turns are written by you, in pirate language. Then ask a new question. Does the model continue in pirate style?
3. **Off-topic guard.** Write a system prompt for a "ShopKart support bot" that only answers about orders and refunds. Then ask it "Write me a poem about cricket". Does it refuse politely? Improve the prompt until it does.
4. **Read the response.** In `l04_inspect_response.py`, what is the `id`? Why would you save it in your logs in a real app?

---

## ❓ Quiz

**Q1. Name the 3 roles and who "speaks" each.**
<details><summary>Answer</summary>system = developer rules · user = the human / your app · assistant = the model.</details>

**Q2. Why is `response.content[0].text` risky?**
<details><summary>Answer</summary>content is a list of blocks. The first block may be a thinking or tool_use block, which has no `.text`. Filter for `block.type == "text"` instead.</details>

**Q3. `stop_reason` is `max_tokens`. What happened?**
<details><summary>Answer</summary>The answer was cut off because it reached your max_tokens limit. Raise the limit or ask for a shorter answer.</details>

**Q4. Where does the system prompt go in the Claude API?**
<details><summary>Answer</summary>In the separate `system=` parameter, not inside the messages list.</details>

**Q5. What are the 4 parts of a good system prompt?**
<details><summary>Answer</summary>Role, task, rules, context.</details>

---

## ✅ Lesson complete when you can

- [ ] Write a request with `model`, `max_tokens`, `system` and `messages` from memory
- [ ] Explain the 3 roles
- [ ] Explain why `content` is a list and how to get the text safely
- [ ] Explain the main `stop_reason` values

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 03](03-context-window.md) · ➡️ Next: [Lesson 06 — Your First LLM Call](06-first-llm-call.md) (setup in Lesson 05 is already done)
