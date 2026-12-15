# Lesson 03 — Defining Tools

> **Goal:** Write clear tool definitions (name, description, input schema) that make the LLM pick the right tool with the right inputs.
> **Type:** 📖 Concept + 💻 practice
> **Time:** ~45 minutes
> **Before:** Lesson 02.

---

## 1. A tool definition has 3 parts

```python
{
    "name": "get_weather",                                       # 1. NAME
    "description": "Get the current weather for a city. "       # 2. DESCRIPTION
                   "Use this when the user asks about weather, "
                   "temperature, rain or wind.",
    "input_schema": {                                            # 3. INPUT SCHEMA (JSON Schema)
        "type": "object",
        "properties": {
            "city": {
                "type": "string",
                "description": "City name, e.g. 'Hyderabad' or 'New York'",
            },
        },
        "required": ["city"],
    },
}
```

**Full-stack analogy:** this is an **OpenAPI operation** for the LLM:
- `name` = the endpoint
- `description` = the docs
- `input_schema` = the request body schema

---

## 2. Part 1: the name

| ✅ Good | ❌ Bad | Why |
|--------|-------|-----|
| `get_weather` | `weather` | A verb tells you it's an action |
| `search_orders` | `do_stuff` | Specific beats vague |
| `create_support_ticket` | `ticket` | Clear what happens |
| `get_user_profile` | `getUserProfileDataFromDBv2` | Short and readable |

Rules: letters, numbers, `_` and `-` only. Use `snake_case`, like Python functions.

---

## 3. Part 2: the description ⭐ most important

**The description is a prompt.** The LLM reads it to decide **when** to use the tool and **how**.

A good description says:
1. **What** the tool does
2. **When** to use it (and when **not** to)
3. **What** it returns
4. Any **limits** (e.g. "only works for cities, not countries")

| ❌ Bad description | ✅ Good description |
|-------------------|--------------------|
| "Weather tool" | "Get the CURRENT weather (temperature in °C and wind speed) for a city. Use it when the user asks about current weather, temperature, rain or wind. It doesn't give forecasts for future days." |
| "Gets orders" | "Look up a customer's order by its order ID (format: 'A' followed by 3–6 digits, e.g. 'A1234'). Returns status, items and delivery date. Use it when the user asks about a specific order." |
| "Math" | "Evaluate an arithmetic expression exactly. Supports + - * / ** % and parentheses. Use it for ANY calculation instead of doing math yourself." |

> 💡 If the LLM picks the wrong tool or sends bad inputs, **fix the description first.** That fixes most problems.

---

## 4. Part 3: the input schema (JSON Schema)

`input_schema` uses **JSON Schema**, the same format behind FastAPI/Pydantic models and OpenAPI.

### Common types

```python
"properties": {
    "city":      {"type": "string",  "description": "City name"},
    "days":      {"type": "integer", "description": "Number of days, 1-7"},
    "price":     {"type": "number",  "description": "Price in INR"},
    "urgent":    {"type": "boolean", "description": "True if the user says it's urgent"},
    "unit":      {"type": "string",  "enum": ["celsius", "fahrenheit"]},     # only these values
    "tags":      {"type": "array",   "items": {"type": "string"}},           # list of strings
    "address":   {                                                            # nested object
        "type": "object",
        "properties": {
            "street": {"type": "string"},
            "pincode": {"type": "string"},
        },
        "required": ["street", "pincode"],
    },
}
```

| Schema feature | Use it for |
|---------------|-----------|
| `"required": [...]` | Inputs the tool can't work without |
| `"enum": [...]` | A fixed list of allowed values (much better than "type 'celsius' or 'fahrenheit'" in text) |
| `"description"` on each property | Explain format, examples and units |
| Optional fields (not in `required`) | Inputs with a sensible default in your function |

---

## 5. `strict: True`: guaranteed valid inputs ⭐

Normally the LLM *almost always* sends valid inputs. With **strict mode**, the API **guarantees** the input matches your schema exactly:

```python
{
    "name": "book_table",
    "description": "Book a restaurant table.",
    "strict": True,                                   # ← turn on strict mode
    "input_schema": {
        "type": "object",
        "properties": {
            "restaurant": {"type": "string"},
            "people": {"type": "integer", "enum": [1, 2, 3, 4, 5, 6]},
            "time": {"type": "string", "description": "24h time, e.g. '19:30'"},
        },
        "required": ["restaurant", "people", "time"],
        "additionalProperties": False,                # ← REQUIRED for strict mode
    },
}
```

Rules for strict mode:
- Put `"strict": True` at the **top level** of the tool (next to `name`).
- The schema must have `"additionalProperties": False` (and nested objects too).
- List the fields in `"required"`.

| Without strict | With strict |
|----------------|-------------|
| Inputs are *usually* right | Inputs **always** match the schema |
| You must handle missing or wrong-type fields | Types and required fields are guaranteed |

> Strict mode checks the **shape** (types, required fields, enums). It doesn't check **meaning**. For example, `"time": "banana"` is still a valid string. You still validate business rules yourself (Lesson 07).

---

## 6. Tip: generate the schema from a Pydantic model

You know Pydantic from FastAPI. It can write the JSON Schema for you:

```python
from pydantic import BaseModel, Field

class GetWeatherInput(BaseModel):
    city: str = Field(description="City name, e.g. 'Hyderabad'")

print(GetWeatherInput.model_json_schema())
# {'properties': {'city': {'description': "City name, e.g. 'Hyderabad'", 'title': 'City', 'type': 'string'}},
#  'required': ['city'], 'title': 'GetWeatherInput', 'type': 'object'}
```

So you can write:

```python
weather_tool = {
    "name": "get_weather",
    "description": "Get the current weather for a city.",
    "input_schema": GetWeatherInput.model_json_schema(),
}
```

And later **validate** the LLM's input with the same model: `GetWeatherInput(**tool_use.input)` (Lesson 07).

---

## 💻 Practice: write tool definitions

Create `03-tool-calling/code/l03_tool_definitions.py`. This file has **no API call**. You're just building definitions and printing them, to get comfortable with the format.

```python
import json
from pydantic import BaseModel, Field

# --- Tool 1: hand-written schema ---
get_weather_tool = {
    "name": "get_weather",
    "description": (
        "Get the CURRENT weather (temperature in °C and wind speed) for a city. "
        "Use it when the user asks about current weather, temperature, rain or wind."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "city": {"type": "string", "description": "City name, e.g. 'Hyderabad'"},
        },
        "required": ["city"],
    },
}

# --- Tool 2: strict mode ---
calculate_tool = {
    "name": "calculate",
    "description": (
        "Evaluate an arithmetic expression exactly. Supports + - * / ** % and parentheses. "
        "Use it for ANY calculation instead of doing math yourself."
    ),
    "strict": True,
    "input_schema": {
        "type": "object",
        "properties": {
            "expression": {"type": "string", "description": "e.g. '(2450 * 18) / 100'"},
        },
        "required": ["expression"],
        "additionalProperties": False,
    },
}

# --- Tool 3: schema generated from Pydantic ---
class AddTodoInput(BaseModel):
    text: str = Field(description="The todo item, e.g. 'buy milk'")
    priority: str = Field(default="normal", description="One of: low, normal, high")

add_todo_tool = {
    "name": "add_todo",
    "description": "Add an item to the user's todo list. Use it when the user asks to remember or add a task.",
    "input_schema": AddTodoInput.model_json_schema(),
}

TOOLS = [get_weather_tool, calculate_tool, add_todo_tool]

for tool in TOOLS:
    print(json.dumps(tool, indent=2, ensure_ascii=False))
    print("-" * 50)
```

Run:

```powershell
python 03-tool-calling/code/l03_tool_definitions.py
```

👀 Look at the schema Pydantic generated for `add_todo`. Notice that `priority` is **not** in `required`, because it has a default.

---

## 🧪 Exercises

1. **Run the file** and read every printed definition.
2. **Use an enum.** Change `priority` in `AddTodoInput` to `Literal["low", "normal", "high"]` (from `typing`). Print the schema again. What changed?
3. **Write 3 tools for a food delivery app** (reuse your ideas from Lesson 01): `search_restaurants`, `get_order_status`, `cancel_order`. Write good descriptions (what / when / returns / limits) and schemas with enums where useful.
4. **Make one strict.** Turn `get_order_status` into a strict tool. Remember `additionalProperties: False`.
5. **Rewrite bad descriptions.** Improve these: `"search"`, `"user info"`, `"sends message"`.

---

## ❓ Quiz

**Q1. What are the 3 parts of a tool definition?**
<details><summary>Answer</summary>name, description, input_schema.</details>

**Q2. Which part matters most for the LLM picking the right tool?**
<details><summary>Answer</summary>The description. It is a prompt that tells the LLM what the tool does and when to use it.</details>

**Q3. What 2 things does strict mode need?**
<details><summary>Answer</summary>`"strict": True` at the top level of the tool, and `"additionalProperties": False` in the schema (with the fields listed in `required`).</details>

**Q4. Does strict mode guarantee the input makes sense?**
<details><summary>Answer</summary>No. It guarantees the shape (types, required fields, enums), not the meaning. You still validate business rules.</details>

**Q5. How can Pydantic help with tools?**
<details><summary>Answer</summary>`Model.model_json_schema()` generates the input_schema, and `Model(**tool_use.input)` validates the LLM's input.</details>

---

## ✅ Lesson complete when you can

- [ ] Write a tool definition from memory
- [ ] Write a description that says what / when / returns / limits
- [ ] Use types, enums, arrays and required fields in a schema
- [ ] Turn on strict mode correctly
- [ ] Generate a schema from a Pydantic model

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 02](02-the-tool-calling-flow.md) · ➡️ Next: [Lesson 04 — One Tool Call, by Hand](04-one-tool-call-by-hand.md)
