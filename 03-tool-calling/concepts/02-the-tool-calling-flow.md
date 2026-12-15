# Lesson 02 — The Tool Calling Flow

> **Goal:** Know exactly what messages go back and forth during a tool call. Memorize the 5 steps.
> **Type:** 📖 Concept (code shapes, nothing to run yet)
> **Time:** ~45 minutes
> **Before:** Lesson 01.

---

## 1. The 5 steps ⭐ memorize this

```
 ┌─────────┐                                                    ┌─────────┐
 │ YOUR APP│                                                    │   LLM   │
 └────┬────┘                                                    └────┬────┘
      │ 1. messages: [user question]  +  tools: [definitions]        │
      │ ───────────────────────────────────────────────────────────► │
      │                                                              │
      │ 2. response: tool_use block {name, input}                    │
      │    stop_reason = "tool_use"                                  │
      │ ◄─────────────────────────────────────────────────────────── │
      │                                                              │
      │ 3. YOU run the function:  get_weather("Hyderabad")           │
      │    ➜ "31°C, sunny"                                           │
      │                                                              │
      │ 4. messages: [user question, assistant tool_use,             │
      │               user tool_result]  +  tools                    │
      │ ───────────────────────────────────────────────────────────► │
      │                                                              │
      │ 5. response: text "It's 31°C and sunny in Hyderabad."        │
      │    stop_reason = "end_turn"                                  │
      │ ◄─────────────────────────────────────────────────────────── │
```

In words:
1. **You ➜ LLM:** the question + the list of available tools
2. **LLM ➜ You:** "please call this tool with these inputs" (`stop_reason == "tool_use"`)
3. **You:** run the real function
4. **You ➜ LLM:** the whole conversation so far + the tool's result
5. **LLM ➜ You:** the final answer, using the result (`stop_reason == "end_turn"`)

> ⚠️ Remember: the API is **stateless** (Phase 01). In step 4 you must send the **whole history** again: the question, the LLM's tool request, and the result.

---

## 2. Step 1: the request (question + tools)

```python
client.messages.create(
    model="claude-opus-5-5",
    max_tokens=4096,
    tools=[                                          # ← NEW: the tool definitions
        {
            "name": "get_weather",
            "description": "Get the current weather for a city.",
            "input_schema": {
                "type": "object",
                "properties": {"city": {"type": "string"}},
                "required": ["city"],
            },
        }
    ],
    messages=[{"role": "user", "content": "What's the weather in Hyderabad?"}],
)
```

The only new thing is `tools=[...]`. You'll learn to write definitions in Lesson 03.

---

## 3. Step 2: the LLM's tool request (`tool_use` block)

The response `content` now contains a **`tool_use`** block. It may also contain a short `text` block before it ("Let me check the weather…") and a `thinking` block.

```python
response.stop_reason   # "tool_use"   ← this tells you: "a tool call is waiting"

response.content = [
    ThinkingBlock(type="thinking", ...),                     # maybe (often empty by default)
    TextBlock(type="text", text="Let me check that."),       # maybe
    ToolUseBlock(
        type="tool_use",
        id="toolu_01A2B3C4...",                              # ⭐ unique ID for this call
        name="get_weather",                                  # which tool
        input={"city": "Hyderabad"},                         # the inputs, already a Python dict
    ),
]
```

| Field | Meaning |
|-------|---------|
| `type` | Always `"tool_use"` for a tool request |
| `id` | Unique ID. You must send it back with the result so the LLM knows which call the result belongs to |
| `name` | Which tool to run |
| `input` | The arguments, as a Python **dict** (already parsed JSON) |

---

## 4. Step 3: you run the function

```python
tool_use = next(b for b in response.content if b.type == "tool_use")
result = get_weather(**tool_use.input)       # get_weather(city="Hyderabad")
```

`**tool_use.input` unpacks the dict into keyword arguments, so `{"city": "Hyderabad"}` becomes `city="Hyderabad"`.

---

## 5. Step 4: send the result back (`tool_result` block)

You add **two** messages to the history:

```python
messages = [
    # (1) the original question
    {"role": "user", "content": "What's the weather in Hyderabad?"},

    # (2) the LLM's response, EXACTLY as you got it (thinking + text + tool_use blocks)
    {"role": "assistant", "content": response.content},

    # (3) the tool result, inside a USER message
    {"role": "user", "content": [
        {
            "type": "tool_result",
            "tool_use_id": tool_use.id,          # ⭐ must match the tool_use block's id
            "content": "31°C, sunny",            # the result as a string
        }
    ]},
]
```

Important rules:

| Rule | Why |
|------|-----|
| Add the assistant message with the **full** `response.content` (not just the text) | The LLM must see its own tool request (and its thinking blocks) to understand the result. Don't edit or remove blocks. |
| The tool result goes in a **`user`** message | Results come from "your side", like the user speaking |
| `tool_use_id` must equal `tool_use.id` | Links the result to the request (like a request ID in logs) |
| `content` is a string (you can also send JSON as a string) | The LLM reads it as text |

---

## 6. Step 5: the final answer

You call `client.messages.create(...)` again with the **same tools** and the **new messages**.

```python
response.stop_reason   # "end_turn"
answer = "".join(b.text for b in response.content if b.type == "text")
# "It's 31°C and sunny in Hyderabad right now — a good day to be outside!"
```

---

## 7. What if the LLM doesn't need a tool?

If you ask *"What is Python?"* with the weather tool available, the LLM just answers normally:

```python
response.stop_reason   # "end_turn"   ← no tool needed
```

So your code must always check `stop_reason`:

| `stop_reason` | What to do |
|---------------|-----------|
| `"tool_use"` | Run the requested tool(s), send the results back, call the LLM again |
| `"end_turn"` | Done. Show the answer. |
| `"max_tokens"` | Cut off. Raise `max_tokens`. |
| `"refusal"` | Declined. Show a friendly message. |
| `"pause_turn"` | A long server-side step paused. Send the conversation back to continue (Lesson 05) |

---

## 8. The whole conversation, as JSON

This is what the history looks like after one complete tool round trip:

```json
[
  {"role": "user", "content": "What's the weather in Hyderabad?"},
  {"role": "assistant", "content": [
      {"type": "text", "text": "Let me check that."},
      {"type": "tool_use", "id": "toolu_01A2", "name": "get_weather", "input": {"city": "Hyderabad"}}
  ]},
  {"role": "user", "content": [
      {"type": "tool_result", "tool_use_id": "toolu_01A2", "content": "31°C, sunny"}
  ]},
  {"role": "assistant", "content": [
      {"type": "text", "text": "It's 31°C and sunny in Hyderabad right now."}
  ]}
]
```

Read it slowly. It's just the normal user/assistant turn-taking from Phase 01, with special **blocks** inside.

---

## 🧪 Exercises

1. **Write the 5 steps from memory** in *My notes*, without looking.
2. **Fill in the history.** The user asks "What's 25 × 48?" and you have a `calculate(expression)` tool. Write the full `messages` JSON (like section 8) for the whole round trip. Use a made-up id like `toolu_XYZ`.
3. **Spot the bug.** What's wrong with each of these?
   - a) `{"role": "assistant", "content": [{"type": "tool_result", ...}]}`
   - b) `{"type": "tool_result", "tool_use_id": "abc", "content": "..."}` when the tool_use id was `toolu_01A2`
   - c) Appending only `{"role": "assistant", "content": "Let me check that."}` (just the text) before the tool result
4. **Two calls.** Imagine the user asks "Weather in Delhi and Mumbai?". How many `tool_use` blocks might the LLM return? (You'll learn the answer properly in Lesson 06.)

---

## ❓ Quiz

**Q1. Which `stop_reason` means "a tool call is waiting"?**
<details><summary>Answer</summary>"tool_use"</details>

**Q2. In which role do you send the tool result?**
<details><summary>Answer</summary>"user", as a content block with type "tool_result".</details>

**Q3. Why must `tool_use_id` match?**
<details><summary>Answer</summary>So the LLM knows which tool request this result answers (especially when there are several calls).</details>

**Q4. What do you put in the assistant message before the tool result?**
<details><summary>Answer</summary>The full `response.content` exactly as received (thinking, text and tool_use blocks), not just the text.</details>

**Q5. What type is `tool_use.input`?**
<details><summary>Answer</summary>A Python dict (already parsed). Use it directly, e.g. `get_weather(**tool_use.input)`.</details>

<details><summary>Exercise 3 answers</summary>

a) tool_result must be inside a **user** message, not assistant · b) the id doesn't match; it must be `toolu_01A2` · c) the tool_use block is missing, so the LLM can't link the result to a request (the API will reject it)
</details>

---

## ✅ Lesson complete when you can

- [ ] Draw the 5-step flow from memory
- [ ] Explain the fields of a `tool_use` block
- [ ] Write a correct `tool_result` message
- [ ] Explain why the full `response.content` goes into the history
- [ ] Explain what to do for each `stop_reason`

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 01](01-why-tools.md) · ➡️ Next: [Lesson 03 — Defining Tools](03-defining-tools.md)
