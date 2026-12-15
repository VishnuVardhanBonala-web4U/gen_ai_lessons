# Lesson 05 — The Tool Loop

> **Goal:** Handle questions that need **several** tool calls, by running a loop until the LLM is done.
> **Type:** 💻 Practice
> **Time:** ~1 hour
> **Before:** Lesson 04.

---

## 1. The problem: one call isn't always enough

*"What's the weather in Delhi? If it's below 20°C, convert the temperature to Fahrenheit."*

The LLM must:
1. call `get_weather("Delhi")` ➜ "18°C, foggy"
2. **then** decide: 18 < 20, so call `calculate("18 * 9 / 5 + 32")` ➜ "64.4"
3. **then** answer

It can't know step 2 until it sees the result of step 1. So we need to go **back and forth** as many times as needed.

---

## 2. The solution: a loop ⭐

```
         ┌──────────────────────────────────────────────┐
         ▼                                              │
   call the LLM                                         │
         │                                              │
   stop_reason == "tool_use"?  ── yes ──► run tool(s) ──┘
         │                               add results to history
         no
         │
         ▼
   return the final answer
```

In words: **keep calling the LLM, and running the tools it asks for, until it stops asking.**

> 🎉 This little loop is the heart of every **AI agent** (Phase 07). Agents are mostly this loop plus good tools and a good system prompt.

---

## 3. The code

Create `03-tool-calling/code/l05_tool_loop.py`:

```python
import json
from dotenv import load_dotenv
load_dotenv()

import anthropic

client = anthropic.Anthropic()
MODEL = "claude-opus-5-5"
MAX_STEPS = 10          # safety limit: never loop forever

# ---------- tools (fake data for now) ----------
def get_weather(city: str) -> str:
    fake = {"hyderabad": "31°C, sunny", "mumbai": "27°C, heavy rain", "delhi": "18°C, foggy"}
    return fake.get(city.lower(), f"No weather data for {city}")

def calculate(expression: str) -> str:
    # ⚠️ TEMPORARY: only allows digits and + - * / ( ) . and spaces.
    # Lesson 08 replaces this with a proper safe calculator.
    allowed = set("0123456789+-*/(). ")
    if not set(expression) <= allowed:
        return "Error: only numbers and + - * / ( ) are allowed"
    return str(eval(expression))

TOOL_FUNCTIONS = {           # name ➜ Python function (like a router table)
    "get_weather": get_weather,
    "calculate": calculate,
}

tools = [
    {
        "name": "get_weather",
        "description": "Get the current weather for a city (temperature in °C and conditions).",
        "input_schema": {
            "type": "object",
            "properties": {"city": {"type": "string", "description": "City name"}},
            "required": ["city"],
        },
    },
    {
        "name": "calculate",
        "description": "Evaluate an arithmetic expression exactly. Use it for ANY math instead of calculating yourself.",
        "input_schema": {
            "type": "object",
            "properties": {"expression": {"type": "string", "description": "e.g. '18 * 9 / 5 + 32'"}},
            "required": ["expression"],
        },
    },
]

# ---------- the loop ----------
def run(user_input: str) -> str:
    messages = [{"role": "user", "content": user_input}]

    for step in range(1, MAX_STEPS + 1):
        response = client.messages.create(
            model=MODEL, max_tokens=4096, tools=tools, messages=messages,
        )
        print(f"\n[step {step}] stop_reason = {response.stop_reason}")

        # 1. Always save the LLM's full reply to the history
        messages.append({"role": "assistant", "content": response.content})

        # 2. Long server-side step paused ➜ just call again to continue
        if response.stop_reason == "pause_turn":
            continue

        # 3. No tool requested ➜ we're done
        if response.stop_reason != "tool_use":
            return "".join(b.text for b in response.content if b.type == "text")

        # 4. Run every requested tool, collect the results
        tool_results = []
        for block in response.content:
            if block.type == "tool_use":
                func = TOOL_FUNCTIONS[block.name]
                output = func(**block.input)
                print(f"   🔧 {block.name}({json.dumps(block.input)}) ➜ {output}")
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": output,
                })

        # 5. Send all results back in ONE user message, then loop again
        messages.append({"role": "user", "content": tool_results})

    return "⚠️ Stopped: too many steps."


if __name__ == "__main__":
    question = ("What's the weather in Delhi? If it's below 20°C, "
                "convert the temperature to Fahrenheit.")
    print("\nFINAL ANSWER:", run(question))
```

Run:

```powershell
python 03-tool-calling/code/l05_tool_loop.py
```

Expected (something like):

```
[step 1] stop_reason = tool_use
   🔧 get_weather({"city": "Delhi"}) ➜ 18°C, foggy

[step 2] stop_reason = tool_use
   🔧 calculate({"expression": "18 * 9 / 5 + 32"}) ➜ 64.4

[step 3] stop_reason = end_turn

FINAL ANSWER: It's 18°C (64.4°F) and foggy in Delhi.
```

---

## 4. Line by line (the loop)

| Code | Why |
|------|-----|
| `for step in range(1, MAX_STEPS + 1)` | A **safety limit**. A bug or a confused model can't make it loop forever (and burn money). |
| `messages.append({"role": "assistant", "content": response.content})` | Save the **full** reply every time, unchanged (thinking, text and tool_use blocks). |
| `if response.stop_reason == "pause_turn": continue` | Rare: a long server-side step paused. Sending the conversation again continues it. |
| `if response.stop_reason != "tool_use": return ...` | `end_turn` (or `max_tokens` / `refusal`) means stop and return the text. |
| `TOOL_FUNCTIONS[block.name]` | A **dispatch table**: tool name ➜ function. Like a router mapping URL ➜ handler. |
| `for block in response.content: if block.type == "tool_use"` | The LLM may request **more than one** tool at once (Lesson 06). Handle them all. |
| `messages.append({"role": "user", "content": tool_results})` | All results go in **one** user message. |

---

## 5. The dispatch table pattern

Instead of a long `if/elif`:

```python
# ❌ grows forever
if block.name == "get_weather":
    output = get_weather(**block.input)
elif block.name == "calculate":
    output = calculate(**block.input)
elif ...
```

use a dict:

```python
# ✅ clean, like a URL router
TOOL_FUNCTIONS = {"get_weather": get_weather, "calculate": calculate}
output = TOOL_FUNCTIONS[block.name](**block.input)
```

Adding a tool = add the function + add one line to the dict + add its definition. That's it.

---

## 6. Why the safety limit matters

Imagine a tool that always returns "Error, try again". The LLM may keep retrying. Without `MAX_STEPS`:
- the loop runs forever
- every step costs tokens 💸
- your API request never returns

**Always** put a limit on loops that call an LLM. In production, you also add a **time limit** and a **token budget** (Phase 11).

---

## 7. Watch the history grow

Every step adds 2 messages (assistant + tool results), and the **whole** history is sent each step. So:
- more steps = more input tokens = more cost
- that's another reason to keep tool results **short** (Lesson 07)

Add this inside the loop to see it:

```python
print(f"   history: {len(messages)} messages, input tokens: {response.usage.input_tokens}")
```

---

## 🧪 Exercises

1. **Run it** and match each printed step to the loop diagram in section 2.
2. **Multi-step question.** Ask: *"Which is warmer right now, Hyderabad or Delhi, and by how many degrees?"* How many steps and tool calls happen?
3. **Token growth.** Add the print from section 7. How do the input tokens change from step 1 to the last step?
4. **Hit the limit.** Set `MAX_STEPS = 1` and ask the Delhi question. What happens? Why? Then set it back.
5. **New tool.** Add `get_time(city)` (fake data) to the functions, the dispatch table and the tool definitions. Ask: *"What's the time and weather in Mumbai?"*
6. **Chat + tools.** Make a `while True:` chat (like Phase 01 Lesson 07) where each user message goes through `run()`. Hint: keep `messages` **outside** `run()` so the history survives between questions.

---

## ❓ Quiz

**Q1. When does the loop stop?**
<details><summary>Answer</summary>When stop_reason is not "tool_use" (e.g. "end_turn"), or when MAX_STEPS is reached.</details>

**Q2. Why do we need MAX_STEPS?**
<details><summary>Answer</summary>To make sure the loop can never run forever, burning tokens and never returning.</details>

**Q3. What is a dispatch table?**
<details><summary>Answer</summary>A dict that maps tool names to Python functions, so you can call `TOOL_FUNCTIONS[name](**input)` instead of a long if/elif chain.</details>

**Q4. What do you do on `pause_turn`?**
<details><summary>Answer</summary>Append the assistant content to the history and call the LLM again to let it continue.</details>

**Q5. Why does every step get more expensive?**
<details><summary>Answer</summary>The whole history (including all previous tool calls and results) is sent again on each step, so input tokens keep growing.</details>

---

## ✅ Lesson complete when you can

- [ ] Draw the loop diagram from memory
- [ ] Write the tool loop from memory, with a step limit
- [ ] Use a dispatch table
- [ ] Explain why the history grows and costs more each step
- [ ] Add a new tool in 3 small changes

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 04](04-one-tool-call-by-hand.md) · ➡️ Next: [Lesson 06 — Parallel Calls & Errors](06-parallel-calls-and-errors.md)
