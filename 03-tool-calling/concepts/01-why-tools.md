# Lesson 01 — Why Tools?

> **Goal:** Understand what an LLM cannot do alone, and how "tools" fix that.
> **Type:** 📖 Concept (no code yet)
> **Time:** ~30 minutes
> **Before:** Phases 01 and 02 are complete.

---

## 1. What an LLM can and cannot do alone

From Phase 01 you know: an LLM only **predicts text**. It has no hands. It cannot touch the outside world.

| Task | Can the LLM do it alone? | Why |
|------|--------------------------|-----|
| Explain what an API is | ✅ Yes | It learned this during training |
| Write Python code | ✅ Yes | It learned coding patterns |
| Tell today's weather in Hyderabad | ❌ No | Weather changes every hour. The model only knows its training data. |
| Read your Postgres database | ❌ No | It has no connection to your systems |
| Calculate `18.5% of 98,437.25` exactly | ⚠️ Not reliably | It predicts digits like text, so it can make small mistakes |
| Send an email / create an order | ❌ No | It can only write text, not perform actions |
| Know your user's order status | ❌ No | That's private data in your DB |

---

## 2. The idea: give the LLM "tools"

A **tool** is a normal Python function **you** write, for example:

```python
def get_weather(city: str) -> str: ...
def get_order_status(order_id: str) -> str: ...
def send_email(to: str, subject: str, body: str) -> str: ...
```

You tell the LLM: *"These tools exist. Here is what each one does and what inputs it needs."*

When the LLM needs one, it **asks you** to run it.
**You** run the function and send the result back.
Then the LLM uses the result to write its answer.

> ⭐ **Key idea:** the LLM **never runs your code**. It only **requests** a tool call with some inputs. Your code decides whether to run it.

---

## 3. Full-stack analogy: tools are API endpoints for the LLM

You already know this pattern:

| Web world | Tool calling world |
|-----------|-------------------|
| Your backend exposes endpoints: `GET /weather?city=...` | You expose tools: `get_weather(city)` |
| An OpenAPI/Swagger doc describes each endpoint | A **tool definition** describes each tool (name + description + JSON schema) |
| The frontend decides which endpoint to call, with which JSON body | The **LLM** decides which tool to call, with which JSON input |
| The backend runs the handler and returns JSON | **Your code** runs the function and returns the result |

So: **tool calling = the LLM acting like a frontend client that calls your "endpoints".**

---

## 4. Other names for the same thing

You'll see all of these in tutorials and docs. They mean the same idea:

- **Tool calling** (Anthropic's term: "tool use")
- **Function calling**
- **Tools / functions / actions**

---

## 5. A real example, step by step (no code)

User asks: *"Should I take an umbrella in Mumbai today?"*

```
1. Your app sends:   the question + a list of tools: [get_weather]
2. LLM thinks:       "I need the current weather for Mumbai. I'll use get_weather."
3. LLM replies:      "Please call get_weather with {"city": "Mumbai"}"     ← a REQUEST, not an answer
4. Your code runs:   get_weather("Mumbai")  ➜  "27°C, heavy rain"
5. Your app sends:   the tool result back to the LLM
6. LLM answers:      "Yes! It's raining heavily in Mumbai right now. Take an umbrella. ☔"
```

The LLM did the **thinking and talking**. Your code did the **doing**.

---

## 6. What tools make possible

| Category | Example tools | Example app |
|----------|--------------|-------------|
| **Live data** | weather, stock prices, exchange rates, web search | "What's the USD to INR rate now?" |
| **Your database** | `get_order`, `search_products`, `get_user_profile` | Customer support bot |
| **Exact computation** | calculator, date math, unit conversion | Finance assistant |
| **Actions** | `create_ticket`, `send_email`, `book_meeting` | Office assistant |
| **Other AI** | search your documents (RAG, Phase 06) | "Chat with your docs" |

This is the base of **AI agents** (Phase 07): an agent is an LLM that calls tools in a loop until a task is done.

---

## 7. Why not just put the data in the prompt?

Good question! Sometimes you can. But:

| Put data in the prompt | Use a tool |
|-----------------------|-----------|
| You must know **in advance** what data is needed | The LLM decides **what** it needs, **when** it needs it |
| You'd have to send the whole DB (impossible, see Phase 01 Lesson 03, context window) | It fetches only the needed record |
| Can't perform actions | Can perform actions (send, create, update) |

---

## 8. The risks (preview)

Tools are powerful, so they need care:

- A tool that **deletes** or **pays** must not run just because the LLM asked. ➜ **Human approval** (Lesson 07).
- The LLM may send **wrong or strange inputs**. ➜ **Validate inputs** (Lesson 07).
- A tool may **fail** (API down). ➜ **Send the error back** so the LLM can recover (Lesson 06).

---

## 🧪 Exercises (no code)

1. **Can it or can't it?** For each, write "LLM alone" or "needs a tool", and the tool name you'd create:
   - a) "Summarize this paragraph: …"
   - b) "How many unread emails do I have?"
   - c) "What is 15% GST on ₹48,999?"
   - d) "Write a poem about Hyderabad biryani"
   - e) "Cancel my order #A123"
2. **Design tools for a food delivery app.** List 5 tools with a name and a one-line description each (e.g. `search_restaurants(city, cuisine)`: find restaurants…).
3. **Danger check.** From your 5 tools, which ones are **read-only** (safe) and which ones **change data** (need care)?
4. **Draw it.** In *My notes*, draw the 6-step flow from section 5 for the question "What's the status of my order #A123?".

---

## ❓ Quiz

**Q1. Does the LLM run your tool functions?**
<details><summary>Answer</summary>No. The LLM only requests a tool call (name + inputs). Your code runs the function and sends the result back.</details>

**Q2. What is the web-development analogy for a tool?**
<details><summary>Answer</summary>An API endpoint. The tool definition is like OpenAPI docs, and the LLM acts like a client deciding which endpoint to call with which JSON.</details>

**Q3. Why use a calculator tool when the LLM can do math?**
<details><summary>Answer</summary>The LLM predicts digits like text, so it can make small mistakes. A calculator tool gives exact results.</details>

**Q4. Name 3 risks of tools.**
<details><summary>Answer</summary>Dangerous actions without approval, wrong or unexpected inputs, and tools that fail or time out.</details>

**Q5. Why not just put all the data in the prompt?**
<details><summary>Answer</summary>You often don't know in advance what data is needed, the data may be far too big for the context window, and a prompt can't perform actions.</details>

<details><summary>Exercise 1 answers</summary>

a) LLM alone · b) Tool: `get_unread_email_count()` · c) Tool: `calculate(expression)` (exact math) · d) LLM alone · e) Tool: `cancel_order(order_id)`, a dangerous action, so add human confirmation
</details>

---

## ✅ Lesson complete when you can

- [ ] Explain in your own words why LLMs need tools
- [ ] Explain "the LLM requests, your code runs"
- [ ] Use the API-endpoint analogy to explain tool calling
- [ ] Name 4 categories of tools with examples
- [ ] Name 3 risks of tools

---

## 📝 My notes

>
>
>

➡️ Next: [Lesson 02 — The Tool Calling Flow](02-the-tool-calling-flow.md)
