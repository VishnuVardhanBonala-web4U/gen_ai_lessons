# Lesson 04 — One Tool Call, by Hand

> **Goal:** Do one complete tool call yourself, step by step, and see every message with your own eyes.
> **Type:** 💻 Practice
> **Time:** ~1 hour
> **Before:** Lessons 01–03.

---

## 1. The plan

We'll follow the 5 steps from Lesson 02 **slowly**, printing everything:

```
Step 1: ask the LLM (question + tools)
Step 2: read its tool request         ➜ print it
Step 3: run the tool ourselves        ➜ print the result
Step 4: send the result back
Step 5: read the final answer         ➜ print it
```

We use a **fake** weather function for now (it returns made-up data). Real APIs come in Lesson 08. Fake first means you focus on the **flow**, not on HTTP errors.

---

## 2. The code

Create `03-tool-calling/code/l04_one_tool_call.py` and **type** it:

```python
import json
from dotenv import load_dotenv
load_dotenv()

import anthropic

client = anthropic.Anthropic()
MODEL = "claude-opus-5-5"

# ---------- the tool (fake for now) ----------
def get_weather(city: str) -> str:
    fake_data = {
        "hyderabad": "31°C, sunny",
        "mumbai": "27°C, heavy rain",
        "delhi": "18°C, foggy",
    }
    return fake_data.get(city.lower(), f"No weather data for {city}")

# ---------- the tool definition ----------
tools = [
    {
        "name": "get_weather",
        "description": "Get the current weather for a city. Use it when the user asks about weather.",
        "input_schema": {
            "type": "object",
            "properties": {
                "city": {"type": "string", "description": "City name, e.g. 'Hyderabad'"},
            },
            "required": ["city"],
        },
    }
]

messages = [{"role": "user", "content": "Should I take an umbrella in Mumbai today?"}]

# ---------- STEP 1: ask the LLM ----------
print("STEP 1: sending question + tools...")
response = client.messages.create(
    model=MODEL, max_tokens=4096, tools=tools, messages=messages,
)

# ---------- STEP 2: read the tool request ----------
print("\nSTEP 2: stop_reason =", response.stop_reason)
for block in response.content:
    print("   block:", block.type)

tool_use = next(b for b in response.content if b.type == "tool_use")
print("   tool name :", tool_use.name)
print("   tool input:", json.dumps(tool_use.input))
print("   tool id   :", tool_use.id)

# ---------- STEP 3: run the tool ----------
result = get_weather(**tool_use.input)
print("\nSTEP 3: tool result =", result)

# ---------- STEP 4: send the result back ----------
messages.append({"role": "assistant", "content": response.content})   # full content!
messages.append({
    "role": "user",
    "content": [
        {"type": "tool_result", "tool_use_id": tool_use.id, "content": result}
    ],
})
print("\nSTEP 4: sending result back...")

final = client.messages.create(
    model=MODEL, max_tokens=4096, tools=tools, messages=messages,
)

# ---------- STEP 5: the final answer ----------
print("\nSTEP 5: stop_reason =", final.stop_reason)
answer = "".join(b.text for b in final.content if b.type == "text")
print("FINAL ANSWER:", answer)
```

Run it:

```powershell
python 03-tool-calling/code/l04_one_tool_call.py
```

Expected output (wording will differ):

```
STEP 1: sending question + tools...

STEP 2: stop_reason = tool_use
   block: thinking
   block: tool_use
   tool name : get_weather
   tool input: {"city": "Mumbai"}
   tool id   : toolu_01...

STEP 3: tool result = 27°C, heavy rain

STEP 4: sending result back...

STEP 5: stop_reason = end_turn
FINAL ANSWER: Yes, take an umbrella! It's 27°C with heavy rain in Mumbai right now.
```

🎉 **You just made an LLM use your Python function!**

---

## 3. Line by line (the important parts)

| Code | What it does |
|------|-------------|
| `tools=tools` | Tells the LLM which tools exist. Send it on **every** call in the conversation. |
| `response.stop_reason` | `"tool_use"` means the LLM wants a tool |
| `next(b for b in response.content if b.type == "tool_use")` | Finds the first `tool_use` block (there may be thinking or text blocks before it) |
| `tool_use.input` | The arguments as a dict, e.g. `{"city": "Mumbai"}` |
| `get_weather(**tool_use.input)` | Calls your function with those arguments |
| `{"role": "assistant", "content": response.content}` | Saves the LLM's **full** reply (thinking + tool_use) to the history |
| `"tool_use_id": tool_use.id` | Links your result to the request |
| Second `client.messages.create(...)` | The LLM now sees the result and writes the final answer |

---

## 4. Look at the full history

Add this at the end of your file to see the whole conversation:

```python
print("\n========== FULL HISTORY ==========")
for i, m in enumerate(messages):
    if isinstance(m["content"], str):
        print(f"{i}. {m['role']}: {m['content']}")
    else:
        types = [b["type"] if isinstance(b, dict) else b.type for b in m["content"]]
        print(f"{i}. {m['role']}: blocks {types}")
```

Output:

```
0. user: Should I take an umbrella in Mumbai today?
1. assistant: blocks ['thinking', 'tool_use']
2. user: blocks ['tool_result']
```

This is exactly the shape from Lesson 02, section 8.

---

## 5. What if the LLM doesn't call the tool?

Ask: *"What is the capital of France?"* Now `stop_reason` will be `"end_turn"`, and

```python
next(b for b in response.content if b.type == "tool_use")
```

will **crash** with `StopIteration`, because there's no `tool_use` block!

Safe version:

```python
if response.stop_reason == "tool_use":
    tool_use = next(b for b in response.content if b.type == "tool_use")
    ...   # steps 3-5
else:
    answer = "".join(b.text for b in response.content if b.type == "text")
    print("No tool needed:", answer)
```

You'll handle this properly with a **loop** in Lesson 05.

---

## 6. Experiment: does the LLM trust your tool?

Change the fake data for Mumbai to `"45°C, snowing"` (impossible!) and run again.
👀 What does the LLM say? Often it reports the tool result but notices it looks strange.
**Lesson:** the LLM mostly trusts tool results, so your tools must return **correct** data.

---

## 🧪 Exercises

1. **Run `l04_one_tool_call.py`** and match every printed line to one of the 5 steps.
2. **No tool needed.** Ask "What is the capital of France?" and add the safe `if/else` from section 5.
3. **City not found.** Ask about "Chennai" (not in the fake data). What does the LLM say when the tool returns "No weather data for Chennai"?
4. **Your own tool.** Add a second tool, `get_time(city)`, that returns a fake time. Ask "What time is it in Delhi?" Which tool does it pick? (Use `if tool_use.name == "get_weather": ... elif ...` to run the right function.)
5. **Print the raw response.** Add `print(response.model_dump_json(indent=2))` after Step 1 and read the `tool_use` block in JSON form.
6. **Break it on purpose.** Change `tool_use_id` to `"wrong_id"` and run. Read the error message (it's a `BadRequestError`). Then fix it.

---

## ❓ Quiz

**Q1. Why do we use a fake weather function first?**
<details><summary>Answer</summary>To focus on the tool calling flow without worrying about real API calls, network errors or keys.</details>

**Q2. Why can `next(b for b in response.content if b.type == "tool_use")` crash?**
<details><summary>Answer</summary>If the LLM didn't call a tool (stop_reason "end_turn"), there's no tool_use block, so `next()` raises StopIteration. Check stop_reason first.</details>

**Q3. Do you send `tools=` again on the second call?**
<details><summary>Answer</summary>Yes. Send the same tools on every call in the conversation.</details>

**Q4. What does `get_weather(**tool_use.input)` do?**
<details><summary>Answer</summary>It unpacks the input dict into keyword arguments, e.g. get_weather(city="Mumbai").</details>

**Q5. What error do you get with a wrong `tool_use_id`?**
<details><summary>Answer</summary>A 400 BadRequestError: the API can't match the tool_result to a tool_use block.</details>

---

## ✅ Lesson complete when you can

- [ ] Write a single tool call (all 5 steps) from memory
- [ ] Find the `tool_use` block safely
- [ ] Build the assistant + tool_result messages correctly
- [ ] Handle the "no tool needed" case
- [ ] Run the right function when there are 2 tools

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 03](03-defining-tools.md) · ➡️ Next: [Lesson 05 — The Tool Loop](05-the-tool-loop.md)
