# Phase 03 — Tool Calling (Function Calling)

> **Goal:** Let the LLM use **your** Python functions: call APIs, query the DB, do math.
> **Time:** ~1 week
> **Key idea:** the LLM **does not run** your code. It **asks** you to run it. You run it and send back the result.

> 📚 **Full lessons (study from these):** [concepts/README.md](concepts/README.md). Ten detailed lessons with code, exercises, quizzes and a notes space.
> This file is only the short overview.

---

## Step 1 — Why tools? (concept)

LLMs alone can't:
- know today's weather ❌
- read your database ❌
- do exact math reliably ❌
- send an email ❌

With tools they can, because **your code** does the work.

**Full-stack analogy:** you're giving the LLM a list of **API endpoints** (name + description + input schema).
The LLM decides which one to "call" and with what JSON body.

---

## Step 2 — The flow (concept) ⭐ memorize this

```
1. You  ➜ LLM : "What's the weather in Hyderabad?" + list of tools
2. LLM  ➜ You : "Please call get_weather(city='Hyderabad')"   (stop_reason = "tool_use")
3. You        : run get_weather("Hyderabad") ➜ "31°C, sunny"
4. You  ➜ LLM : here is the tool result: "31°C, sunny"
5. LLM  ➜ You : "It's 31°C and sunny in Hyderabad today."      (stop_reason = "end_turn")
```

---

## Step 3 — Define a tool (practical)

A tool = **name + description + JSON schema** for the inputs.

```python
tools = [
    {
        "name": "get_weather",
        "description": "Get the current weather for a city. Use this when the user asks about weather.",
        "input_schema": {
            "type": "object",
            "properties": {
                "city": {"type": "string", "description": "City name, e.g. Hyderabad"}
            },
            "required": ["city"],
        },
    }
]
```

💡 The **description is a prompt**. A clear description means the model picks the right tool.

---

## Step 4 — One tool call, by hand (practical)

```python
import anthropic

client = anthropic.Anthropic()

def get_weather(city: str) -> str:
    return f"31°C and sunny in {city}"     # fake for now; call a real API later

messages = [{"role": "user", "content": "What's the weather in Hyderabad?"}]

# 1) Ask the model
response = client.messages.create(
    model="claude-opus-5-5", max_tokens=2048, tools=tools, messages=messages
)
print(response.stop_reason)   # "tool_use"

# 2) Find the tool request and run it
tool_use = next(b for b in response.content if b.type == "tool_use")
print(tool_use.name, tool_use.input)        # get_weather {'city': 'Hyderabad'}
result = get_weather(**tool_use.input)

# 3) Send the result back
messages.append({"role": "assistant", "content": response.content})
messages.append({"role": "user", "content": [
    {"type": "tool_result", "tool_use_id": tool_use.id, "content": result}
]})

final = client.messages.create(
    model="claude-opus-5-5", max_tokens=2048, tools=tools, messages=messages
)
print("".join(b.text for b in final.content if b.type == "text"))
```

---

## Step 5 — The tool loop (practical) ⭐

Real questions need **several** tool calls ("compare the weather in Delhi and Mumbai"). So we loop:

```python
TOOLS_MAP = {"get_weather": get_weather, "add": lambda a, b: str(a + b)}

def run(user_input: str) -> str:
    messages = [{"role": "user", "content": user_input}]
    while True:
        response = client.messages.create(
            model="claude-opus-5-5", max_tokens=4096, tools=tools, messages=messages
        )
        if response.stop_reason != "tool_use":
            return "".join(b.text for b in response.content if b.type == "text")

        messages.append({"role": "assistant", "content": response.content})
        results = []
        for block in response.content:
            if block.type == "tool_use":
                try:
                    output = TOOLS_MAP[block.name](**block.input)
                    results.append({"type": "tool_result", "tool_use_id": block.id, "content": output})
                except Exception as e:
                    results.append({"type": "tool_result", "tool_use_id": block.id,
                                    "content": f"Error: {e}", "is_error": True})
        messages.append({"role": "user", "content": results})   # ALL results in ONE message
```

Notice:
- The model can ask for **several tools at once** (parallel calls). Send all results back in **one** message.
- If a tool fails, send the error back (`is_error: True`). The model can often recover.

🎉 This loop is already a tiny **AI agent**. You'll go deeper in Phase 07.

---

## Step 6 — Good tool design (concept)

| Do ✅ | Don't ❌ |
|------|---------|
| Clear names: `search_orders` | Vague names: `do_stuff` |
| Descriptions that say **when** to use the tool | Empty descriptions |
| Few, focused tools | 50 overlapping tools |
| Return short, useful text/JSON | Return a 10,000-line dump |
| Validate inputs before running | Trust the input blindly |

⚠️ **Safety:** tools that write, delete, pay or send need checks. Add a human confirmation step for risky actions.

---

## Step 7 — Shortcut: SDK tool runner (optional)

Once you understand the loop, the SDK can run it for you (`client.beta.messages.tool_runner` with the `@beta_tool` decorator).
Learn the manual loop **first**. Use the shortcut later.

---

## 🏗️ Mini Project — Personal Assistant API

`POST /assistant` with these tools:
1. `get_weather(city)` — call a real free weather API.
2. `calculate(expression)` — safe math (don't use `eval` on raw input!).
3. `get_todos()` / `add_todo(text)` — read and write a SQLite table.

Test: *"Add 'buy milk' to my todos, then tell me the weather in Chennai and what's 18% of 2450."*

---

## ✅ Done when you can

- [ ] Draw the 5-step tool calling flow from memory
- [ ] Define a tool with a JSON schema
- [ ] Write the tool loop yourself
- [ ] Handle parallel tool calls and tool errors

➡️ Next: [Phase 04 — Embeddings](../04-embeddings/ROADMAP.md)
