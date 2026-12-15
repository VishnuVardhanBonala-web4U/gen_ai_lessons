# Lesson 06 — Parallel Calls & Errors

> **Goal:** Handle several tool calls at once correctly, and handle tool failures so the LLM can recover.
> **Type:** 💻 Practice
> **Time:** ~1 hour
> **Before:** Lesson 05.

---

## Part A — Parallel tool calls

### 1. What are parallel calls?

Question: *"What's the weather in Delhi, Mumbai and Hyderabad?"*

The 3 cities don't depend on each other. So the LLM can ask for **all 3 at once**, in **one** response:

```python
response.stop_reason   # "tool_use"
response.content = [
    ThinkingBlock(...),
    ToolUseBlock(id="toolu_A", name="get_weather", input={"city": "Delhi"}),
    ToolUseBlock(id="toolu_B", name="get_weather", input={"city": "Mumbai"}),
    ToolUseBlock(id="toolu_C", name="get_weather", input={"city": "Hyderabad"}),
]
```

This is faster and cheaper than 3 separate round trips.

**Full-stack analogy:** like the frontend firing 3 independent `fetch()` calls with `Promise.all` instead of one after another.

---

### 2. The golden rule ⭐

**Send ALL results back in ONE user message.**

```python
# ✅ CORRECT: one user message, 3 tool_result blocks
messages.append({"role": "user", "content": [
    {"type": "tool_result", "tool_use_id": "toolu_A", "content": "18°C, foggy"},
    {"type": "tool_result", "tool_use_id": "toolu_B", "content": "27°C, heavy rain"},
    {"type": "tool_result", "tool_use_id": "toolu_C", "content": "31°C, sunny"},
]})
```

```python
# ❌ WRONG: 3 separate user messages
messages.append({"role": "user", "content": [{"type": "tool_result", "tool_use_id": "toolu_A", ...}]})
messages.append({"role": "user", "content": [{"type": "tool_result", "tool_use_id": "toolu_B", ...}]})
messages.append({"role": "user", "content": [{"type": "tool_result", "tool_use_id": "toolu_C", ...}]})
```

Why does it matter?
- **Every** `tool_use` needs a matching `tool_result` in the **next** user message.
- Splitting them up **silently** teaches the model to stop making parallel calls, so your app gets slower. There's no error to warn you, so build the right habit from day one.

Good news: the loop from Lesson 05 already does this correctly (it collects everything into `tool_results` first). ✅

---

### 3. Running the tools truly in parallel (optional speed-up)

Your loop runs the 3 functions **one after another**. If each is a slow HTTP call (1 second), that's 3 seconds.
You can run them **at the same time** with a thread pool:

```python
from concurrent.futures import ThreadPoolExecutor

def run_one(block) -> dict:
    output = TOOL_FUNCTIONS[block.name](**block.input)
    return {"type": "tool_result", "tool_use_id": block.id, "content": output}

tool_blocks = [b for b in response.content if b.type == "tool_use"]
with ThreadPoolExecutor() as pool:
    tool_results = list(pool.map(run_one, tool_blocks))     # keeps the same order

messages.append({"role": "user", "content": tool_results})
```

(In async FastAPI code you'd use `asyncio.gather` instead. Same idea.)

---

## Part B — When tools fail

### 4. Tools fail in real life

- The weather API is down 🌩️
- The city doesn't exist
- The DB query times out
- The LLM sent a bad input (e.g. `"expression": "hello"`)
- A bug in your function raises an exception

If your loop crashes, the user gets a 500 error. ❌
Better: **tell the LLM about the error.** It can often fix it: try another input, ask the user, or explain the problem.

---

### 5. `is_error: True` ⭐

Send the error as a normal `tool_result`, with `is_error: True`:

```python
{
    "type": "tool_result",
    "tool_use_id": block.id,
    "content": "Error: city 'Hydrabad' not found. Check the spelling.",
    "is_error": True,
}
```

The LLM then sees the problem and can react. For example, it may retry with `"Hyderabad"` (correct spelling) or ask the user.

**Never drop a failed call.** Every `tool_use` must get a `tool_result`, success or error. If one is missing, the API rejects your next request.

---

### 6. The loop with error handling

Create `03-tool-calling/code/l06_parallel_and_errors.py`. Start from your `l05_tool_loop.py` and change the tool-running part:

```python
import json
from dotenv import load_dotenv
load_dotenv()

import anthropic

client = anthropic.Anthropic()
MODEL = "claude-opus-5-5"
MAX_STEPS = 10

# ---------- tools ----------
WEATHER = {"hyderabad": "31°C, sunny", "mumbai": "27°C, heavy rain", "delhi": "18°C, foggy"}

def get_weather(city: str) -> str:
    key = city.lower().strip()
    if key not in WEATHER:
        # raise an exception, like a real API would
        raise ValueError(f"City '{city}' not found. Known cities: {', '.join(WEATHER)}")
    return WEATHER[key]

TOOL_FUNCTIONS = {"get_weather": get_weather}

tools = [{
    "name": "get_weather",
    "description": "Get the current weather for a city. If a city is not found, check the spelling and try again.",
    "input_schema": {
        "type": "object",
        "properties": {"city": {"type": "string", "description": "City name"}},
        "required": ["city"],
    },
}]

# ---------- run ONE tool safely ----------
def run_tool(block) -> dict:
    """Run one tool_use block. Always return a tool_result, even on failure."""
    func = TOOL_FUNCTIONS.get(block.name)
    if func is None:
        return {"type": "tool_result", "tool_use_id": block.id,
                "content": f"Error: unknown tool '{block.name}'", "is_error": True}
    try:
        output = func(**block.input)
        print(f"   ✅ {block.name}({json.dumps(block.input)}) ➜ {output}")
        return {"type": "tool_result", "tool_use_id": block.id, "content": str(output)}
    except Exception as e:
        print(f"   ❌ {block.name}({json.dumps(block.input)}) ➜ {e}")
        return {"type": "tool_result", "tool_use_id": block.id,
                "content": f"Error: {e}", "is_error": True}

# ---------- the loop ----------
def run(user_input: str) -> str:
    messages = [{"role": "user", "content": user_input}]
    for step in range(1, MAX_STEPS + 1):
        response = client.messages.create(model=MODEL, max_tokens=4096, tools=tools, messages=messages)
        tool_blocks = [b for b in response.content if b.type == "tool_use"]
        print(f"\n[step {step}] stop_reason = {response.stop_reason}, tool calls = {len(tool_blocks)}")

        messages.append({"role": "assistant", "content": response.content})
        if response.stop_reason == "pause_turn":
            continue
        if response.stop_reason != "tool_use":
            return "".join(b.text for b in response.content if b.type == "text")

        tool_results = [run_tool(b) for b in tool_blocks]          # one result per call
        messages.append({"role": "user", "content": tool_results})  # ALL in ONE message
    return "⚠️ Stopped: too many steps."


if __name__ == "__main__":
    print("\nFINAL:", run("Compare the weather in Delhi, Mumbai and Hydrabad."))   # note the typo!
```

Run:

```powershell
python 03-tool-calling/code/l06_parallel_and_errors.py
```

Expected (something like):

```
[step 1] stop_reason = tool_use, tool calls = 3
   ✅ get_weather({"city": "Delhi"}) ➜ 18°C, foggy
   ✅ get_weather({"city": "Mumbai"}) ➜ 27°C, heavy rain
   ❌ get_weather({"city": "Hydrabad"}) ➜ City 'Hydrabad' not found. Known cities: hyderabad, mumbai, delhi

[step 2] stop_reason = tool_use, tool calls = 1
   ✅ get_weather({"city": "Hyderabad"}) ➜ 31°C, sunny

[step 3] stop_reason = end_turn, tool calls = 0

FINAL: Delhi is the coldest at 18°C and foggy, Mumbai is 27°C with heavy rain, and Hyderabad is the warmest at 31°C and sunny.
```

👀 The LLM **fixed the typo by itself** after seeing the error. That's the power of `is_error`.

---

### 7. Writing good error messages

The error text is read by the **LLM**, so make it helpful (like a good API error response):

| ❌ Unhelpful | ✅ Helpful |
|-------------|-----------|
| `"Error"` | `"Error: city 'Hydrabad' not found. Check the spelling."` |
| `"KeyError: 'x'"` | `"Error: unknown field 'x'. Allowed fields: name, email."` |
| `"Timeout"` | `"Error: weather service timed out. Try again once; if it fails again, tell the user the service is unavailable."` |

⚠️ Never put secrets (API keys, passwords, internal server paths) in error messages. The LLM may repeat them to the user.

---

## 🧪 Exercises

1. **Run the file.** Did the LLM make parallel calls? Did it fix the typo?
2. **Break the golden rule.** Temporarily send each result in its own user message. It may still seem to work, because the API joins back-to-back user messages together. That's the danger: nothing fails loudly, but over time the model learns to make fewer parallel calls and your app gets slower. Fix it back to one message.
3. **Drop a result.** Temporarily skip the result for failed calls (don't append it). What error do you get? Why?
4. **Unknown tool.** Ask a question that makes the LLM want a tool you don't have, e.g. "What time is it in Delhi?" Does it try to call one? (Usually it just says it can't. Your `unknown tool` branch is a safety net.)
5. **Thread pool.** Add `time.sleep(1)` inside `get_weather` to simulate a slow API. Time the run with 3 cities. Then use the `ThreadPoolExecutor` version from section 3 and time it again.
6. **Give up gracefully.** Make `get_weather` always raise "Service unavailable". Does the LLM retry forever? (`MAX_STEPS` protects you.) What does it finally tell the user?

---

## ❓ Quiz

**Q1. The LLM requests 3 tools in one response. How many user messages do you send back?**
<details><summary>Answer</summary>One user message containing 3 tool_result blocks.</details>

**Q2. What does `is_error: True` do?**
<details><summary>Answer</summary>It tells the LLM that the tool failed, so it can recover: retry with a different input, ask the user, or explain the problem.</details>

**Q3. Can you skip sending a result for a failed tool call?**
<details><summary>Answer</summary>No. Every tool_use must have a matching tool_result in the next user message, or the API rejects the request.</details>

**Q4. Why should error messages be descriptive?**
<details><summary>Answer</summary>The LLM reads them. A clear message ("city not found, check spelling") lets it fix the problem itself.</details>

**Q5. What should never be in an error message?**
<details><summary>Answer</summary>Secrets or internal details like API keys, passwords and server paths. The LLM might show them to the user.</details>

---

## ✅ Lesson complete when you can

- [ ] Explain parallel tool calls and the "one message" golden rule
- [ ] Return errors with `is_error: True` instead of crashing
- [ ] Write a `run_tool()` that always returns a tool_result
- [ ] Write helpful error messages for the LLM
- [ ] (Optional) run tool calls concurrently with a thread pool

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 05](05-the-tool-loop.md) · ➡️ Next: [Lesson 07 — Tool Choice & Safety](07-tool-choice-and-safety.md)
