# Lesson 09 — Shortcut: the SDK Tool Runner

> **Goal:** Learn the SDK helper that writes the tool loop for you, and know when to use it vs your own loop.
> **Type:** 💻 Practice
> **Time:** ~45 minutes
> **Before:** Lesson 08. (You must understand the manual loop first. This lesson only makes sense after it.)

---

## 1. What is the tool runner?

In Lessons 05–08 you wrote the loop yourself:

```
call LLM ➜ tool_use? ➜ run tools ➜ add results ➜ call again ➜ ... ➜ end_turn
```

The Anthropic Python SDK has a helper that does this loop **for you**: the **tool runner**.

| You write | The SDK does |
|-----------|-------------|
| Normal Python functions with type hints + docstrings | Builds the tool definitions (JSON schema) from them |
| One `tool_runner(...)` call | Calls the LLM, runs your functions, sends the results back, loops until done |

**Full-stack analogy:** the manual loop is like writing raw HTTP handling. The tool runner is like FastAPI: decorators + type hints, and the framework does the plumbing.

> ⚠️ The tool runner is a **beta** feature (it lives under `client.beta`). The way it works may change in future SDK versions.

---

## 2. Step 1: turn functions into tools with `@beta_tool`

```python
from anthropic import beta_tool

@beta_tool
def get_weather(city: str) -> str:
    """Get the current weather for a city.

    Args:
        city: City name in English, e.g. 'Hyderabad'.
    """
    return f"31°C and sunny in {city}"
```

The decorator reads:
- the **function name** ➜ tool `name`
- the **docstring** (first part) ➜ tool `description`
- the **type hints** (`city: str`) ➜ `input_schema`
- the **`Args:` section** ➜ the description of each input

So the **docstring is now your prompt**. Write it as carefully as a tool description (Lesson 03).

---

## 3. Step 2: run the loop with `tool_runner`

```python
runner = client.beta.messages.tool_runner(
    model="claude-opus-5-5",
    max_tokens=4096,
    tools=[get_weather],                    # ← pass the decorated FUNCTIONS
    messages=[{"role": "user", "content": "What's the weather in Hyderabad?"}],
)

for message in runner:                      # one message per LLM call in the loop
    for block in message.content:
        if block.type == "tool_use":
            print("🔧", block.name, block.input)
        elif block.type == "text":
            print("💬", block.text)
```

- Each loop iteration gives you **one** response from the LLM (a `BetaMessage`).
- Between iterations, the SDK runs your tool functions and sends the results back.
- The loop ends by itself when the LLM stops asking for tools.

If you only want the **final** answer:

```python
final = runner.until_done()
print("".join(b.text for b in final.content if b.type == "text"))
```

---

## 💻 Practice: your Lesson 08 tools with the runner

Create `03-tool-calling/code/l09_tool_runner.py`:

```python
from dotenv import load_dotenv
load_dotenv()

import anthropic
from anthropic import beta_tool

import l08_real_tools as real          # reuse your real, tested functions

client = anthropic.Anthropic()

# ---------- wrap the real functions as runner tools ----------
@beta_tool
def get_weather(city: str) -> str:
    """Get the CURRENT weather (temperature in °C and wind speed) for a city, using live data.

    Args:
        city: City name in English, e.g. 'Hyderabad'.
    """
    try:
        return real.get_weather(city)
    except Exception as e:
        return f"Error: {e}"

@beta_tool
def calculate(expression: str) -> str:
    """Evaluate an arithmetic expression exactly. Use it for ANY calculation.

    Args:
        expression: A math expression using + - * / // % ** and parentheses, e.g. '(2450 * 18) / 100'.
    """
    try:
        return real.calculate(expression)
    except Exception as e:
        return f"Error: {e}"

@beta_tool
def add_todo(text: str) -> str:
    """Add an item to the user's todo list.

    Args:
        text: The task, e.g. 'buy milk'.
    """
    try:
        return real.add_todo(text)
    except Exception as e:
        return f"Error: {e}"

@beta_tool
def list_todos() -> str:
    """List the user's todos with their IDs and done status."""
    return real.list_todos()

# ---------- run ----------
runner = client.beta.messages.tool_runner(
    model="claude-opus-5-5",
    max_tokens=4096,
    system="You are a helpful assistant. Always use the calculate tool for arithmetic.",
    tools=[get_weather, calculate, add_todo, list_todos],
    messages=[{"role": "user", "content":
               "What's the weather in Pune? Also add 'carry umbrella' to my todos if it's below 25°C, "
               "and tell me what 15% of 3,999 is."}],
)

step = 0
for message in runner:
    step += 1
    print(f"\n[step {step}] stop_reason = {message.stop_reason}")
    for block in message.content:
        if block.type == "tool_use":
            print(f"   🔧 {block.name}({block.input})")
        elif block.type == "text" and block.text.strip():
            print(f"   💬 {block.text}")
```

Run (from the `gnai_27` root):

```powershell
python 03-tool-calling/code/l09_tool_runner.py
```

👀 Compare the length of this file with `l08_agent.py`. No dispatch table, no `tool_result` dicts, no loop to write.

### Why the `try/except` inside each tool?

Catching errors inside the tool and returning a clear `"Error: ..."` string means the LLM always gets a **helpful** message it can react to (as in Lesson 06), whatever the runner does with raw exceptions. Simple and predictable.

### Human approval with the runner

Put the approval check **inside** the tool function:

```python
@beta_tool
def delete_todo(todo_id: int) -> str:
    """Delete a todo by its numeric ID.

    Args:
        todo_id: The todo's ID (see list_todos).
    """
    if input(f"⚠️ Allow deleting todo #{todo_id}? (y/n): ").strip().lower() != "y":
        return "The user DECLINED this action. Do not retry it."
    ...
```

---

## 4. Manual loop vs tool runner: when to use which?

| Situation | Use |
|-----------|-----|
| Learning how tool calling works | **Manual loop** (you did this ✅) |
| A quick script or prototype with a few tools | **Tool runner** |
| You need full control: custom logging per step, special error handling, saving every step to a DB, streaming each step to a UI | **Manual loop** (or the runner, if its hooks are enough) |
| You don't want to depend on a beta API | **Manual loop** |
| Later: big multi-step agents with state, approval steps and persistence | **LangGraph** (Phase 09) |

Both are correct. Professionals know **both**, and pick based on the situation.

---

## 🧪 Exercises

1. **Run `l09_tool_runner.py`.** Count the steps. Compare the output to your manual loop with the same question.
2. **Only the final answer.** Change the end of the file to use `runner.until_done()` and print only the final text.
3. **Docstrings matter.** Change the docstring of `calculate` to just `"Math."`. Ask a math question. Does the LLM still use it reliably? Put the good docstring back.
4. **Add `complete_todo`** as a runner tool (wrap `real.complete_todo`). Then ask "mark todo 1 as done".
5. **Approval.** Add the `delete_todo` example with the approval gate and test both `y` and `n`.
6. **Write in My notes:** 3 differences between the manual loop and the runner.

---

## ❓ Quiz

**Q1. What does `@beta_tool` use to build the tool definition?**
<details><summary>Answer</summary>The function name (tool name), the docstring (description), the type hints (input schema) and the Args section (input descriptions).</details>

**Q2. What does one iteration of `for message in runner` give you?**
<details><summary>Answer</summary>One response from the LLM. The SDK runs tools and sends results between iterations.</details>

**Q3. How do you get only the final message?**
<details><summary>Answer</summary>`runner.until_done()`</details>

**Q4. Is the tool runner stable or beta?**
<details><summary>Answer</summary>Beta (it's under client.beta), so its interface may change in future SDK versions.</details>

**Q5. Where do you add human approval when using the runner?**
<details><summary>Answer</summary>Inside the tool function: ask for approval, and return a "user declined" message if refused.</details>

---

## ✅ Lesson complete when you can

- [ ] Turn a function into a tool with `@beta_tool`
- [ ] Run a multi-tool conversation with `tool_runner`
- [ ] Get the final answer with `until_done()`
- [ ] Explain when to use the manual loop vs the runner

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 08](08-real-tools.md) · ➡️ Next: [Lesson 10 — Mini Project](10-mini-project-personal-assistant.md)
