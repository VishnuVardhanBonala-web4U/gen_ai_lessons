# Lesson 06 — Structured Output with Pydantic ⭐

> **Goal:** Get **validated JSON** from the LLM, as Pydantic objects your backend can use directly.
> **Type:** 💻 Practice
> **Time:** ~1.5 hours
> **Before:** Lesson 05 is done.
> **This is the most important lesson in Phase 02.**

---

## 1. The problem

Your backend wants **data**:

```json
{ "name": "Jane Doe", "email": "jane@co.com", "skills": ["Python", "FastAPI"] }
```

But by default the LLM writes **text**:

```
Sure! Here are the details:
- Name: Jane Doe
- Email: jane@co.com
...
```

Your code can't reliably `json.loads()` that.

---

## 2. Old ways (and why they break) ❌

You'll see these in older tutorials. Know them, but don't use them:

| Old way | Problem |
|---------|---------|
| "Please reply in JSON" + `json.loads()` | Sometimes adds text before/after the JSON, ```` ``` ```` fences, or a missing comma ➜ `JSONDecodeError` in production |
| Regex to find `{...}` in the text | Fragile, breaks on nested objects |
| **Prefill** (starting the assistant's answer with `{`) | Returns an **error** on current Claude models. Not supported anymore |
| Retry until it parses | Slow, costs more, still not guaranteed |

---

## 3. The modern way: structured output ✅

You give the API a **schema** (the exact shape you want). The API **guarantees** the answer matches it.

With the Python SDK you just use a **Pydantic model**, the same thing you already use for FastAPI request bodies:

```
Pydantic model ──► SDK turns it into a JSON schema ──► API forces the output to match
                                                            │
your code ◄── a real Pydantic object (validated) ◄──────────┘
```

**Full-stack analogy:** it's like a FastAPI `response_model`, but for the **LLM's** response.

---

## 4. Your first structured output

Create `code/l06_structured.py`:

```python
from dotenv import load_dotenv
load_dotenv()

import anthropic
from pydantic import BaseModel

client = anthropic.Anthropic()


class Candidate(BaseModel):
    name: str
    email: str
    years_experience: int
    skills: list[str]


response = client.messages.parse(
    model="claude-opus-5-5",
    max_tokens=4096,
    messages=[{
        "role": "user",
        "content": "Extract the candidate details: Jane Doe, jane@co.com, "
                   "5 years building Python and FastAPI backends, some React.",
    }],
    output_format=Candidate,
)

candidate = response.parsed_output          # ← a real Candidate object!

print(type(candidate))                      # <class '__main__.Candidate'>
print(candidate.name)                       # Jane Doe
print(candidate.years_experience + 1)       # 6  ← it's a real int, you can do math
print(candidate.skills)                     # ['Python', 'FastAPI', 'React']
print(candidate.model_dump_json(indent=2))  # as JSON, ready for an API response or DB
```

Run (from inside the `code` folder):

```powershell
python l06_structured.py
```

| Code | Meaning |
|------|---------|
| `class Candidate(BaseModel)` | The **shape** you want, as a Pydantic model |
| `client.messages.parse(...)` | Like `messages.create`, but it also parses and validates the output |
| `output_format=Candidate` | "The answer must match this model" |
| `response.parsed_output` | The validated `Candidate` object |

---

## 5. Always check that you got a result

Sometimes there's no valid object, for example if the answer was cut off (`max_tokens`) or the model declined (`refusal`). Always check:

```python
def extract_candidate(text: str) -> Candidate | None:
    response = client.messages.parse(
        model="claude-opus-5-5",
        max_tokens=4096,
        messages=[{"role": "user", "content": f"Extract the candidate details:\n<text>\n{text}\n</text>"}],
        output_format=Candidate,
    )
    if response.stop_reason != "end_turn" or response.parsed_output is None:
        print(f"⚠️ No valid result (stop_reason={response.stop_reason})")
        return None
    return response.parsed_output
```

---

## 6. Richer schemas

Pydantic features you can use in your models:

### a) Nested models and lists

```python
class Job(BaseModel):
    company: str
    title: str
    years: int

class Resume(BaseModel):
    name: str
    skills: list[str]
    jobs: list[Job]          # ← a list of nested objects
```

### b) Fixed choices with `Literal` (like an enum)

```python
from typing import Literal

class Ticket(BaseModel):
    category: Literal["billing", "technical", "delivery", "other"]
    priority: Literal["low", "medium", "high"]
```

The model **must** pick one of those values. No more "Billing" vs "billing issue" vs "payments" chaos. 🎉

### c) Values that may be missing: `X | None`

```python
class Contact(BaseModel):
    name: str
    email: str | None       # the model returns null if there's no email in the text
    phone: str | None
```

This is how you avoid **made-up values**: give the model a way to say "not found".

### d) Descriptions to guide the model

```python
from pydantic import Field

class Product(BaseModel):
    name: str = Field(description="Product name exactly as written in the text")
    price_inr: float = Field(description="Price in Indian rupees, as a number without the ₹ symbol")
    in_stock: bool
```

Descriptions are part of the **prompt**. Use them to explain any field that could be unclear.

### Full example

```python
from typing import Literal
from pydantic import BaseModel, Field


class Job(BaseModel):
    company: str
    title: str
    start_year: int
    end_year: int | None = Field(description="null if this is the current job")


class Resume(BaseModel):
    name: str
    email: str | None
    seniority: Literal["junior", "mid", "senior", "lead"]
    skills: list[str] = Field(description="Technical skills only, e.g. Python, Docker")
    jobs: list[Job]


resume_text = """
Ravi Kumar — ravi.k@example.com
Senior Backend Engineer at PayFast (2021–present): built payment APIs in FastAPI, Postgres, Redis.
Software Engineer at ShopKart (2018–2021): Django, Celery, AWS.
Skills: Python, FastAPI, Django, PostgreSQL, Docker, AWS. Also good at mentoring.
"""

response = client.messages.parse(
    model="claude-opus-5-5",
    max_tokens=4096,
    system="You extract resume data. Only use facts from the resume. Never invent values.",
    messages=[{"role": "user", "content": f"<resume>\n{resume_text}\n</resume>"}],
    output_format=Resume,
)

resume = response.parsed_output
print(resume.model_dump_json(indent=2))
for job in resume.jobs:
    status = "current" if job.end_year is None else f"until {job.end_year}"
    print(f"- {job.title} at {job.company} ({status})")
```

> 💡 Keep schemas **simple and clear**. Put business rules (like "years must be 0–50") in your own Python code after you get the object, not only in the schema.

---

## 7. Raw JSON schema (without Pydantic)

Sometimes you have a JSON schema already (e.g. from another service), or you're not in Python. Then use `output_config` on the normal `messages.create`:

```python
import json

response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=4096,
    messages=[{"role": "user", "content": "Extract: John Smith (john@example.com) wants the Enterprise plan."}],
    output_config={
        "format": {
            "type": "json_schema",
            "schema": {
                "type": "object",
                "properties": {
                    "name": {"type": "string"},
                    "email": {"type": "string"},
                    "plan": {"type": "string"},
                },
                "required": ["name", "email", "plan"],
                "additionalProperties": False,
            },
        }
    },
)

text = "".join(b.text for b in response.content if b.type == "text")
data = json.loads(text)          # guaranteed to be valid JSON matching the schema
print(data["plan"])
```

| Schema part | Meaning |
|-------------|---------|
| `"type": "object"` | The answer is a JSON object |
| `properties` | The allowed fields and their types |
| `required` | Fields that must be there |
| `"additionalProperties": False` | No extra fields allowed (needed for structured output) |

**Pydantic (`messages.parse`) is easier in Python.** Use the raw schema only when you need it.

---

## 8. Using it in FastAPI

Structured output fits FastAPI perfectly: one Pydantic model for the LLM **and** for your API response.

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from typing import Literal

app = FastAPI()

class TicketIn(BaseModel):
    text: str

class TicketAnalysis(BaseModel):
    category: Literal["billing", "technical", "delivery", "other"]
    priority: Literal["low", "medium", "high"]
    summary: str

@app.post("/tickets/analyze", response_model=TicketAnalysis)
def analyze(ticket: TicketIn):
    response = client.messages.parse(
        model="claude-opus-5-5",
        max_tokens=2048,
        system="You triage customer support tickets for an online store.",
        messages=[{"role": "user", "content": f"<ticket>\n{ticket.text}\n</ticket>"}],
        output_format=TicketAnalysis,
    )
    if response.parsed_output is None:
        raise HTTPException(status_code=502, detail="Could not analyze the ticket")
    return response.parsed_output
```

> ℹ️ This is a normal `def` endpoint (not `async def`), because it uses the normal (sync) client. FastAPI runs `def` endpoints in a thread pool, so they don't block other requests.

---

## 🧪 Exercises

1. **Run the first example**, then print `type(candidate.years_experience)`. Is it really an `int`?
2. **Missing data.** Give the `Contact` model a text with **no** email. Is `email` `None`? Now change `email: str | None` to `email: str` and run again. What does the model put there? (This shows why `| None` prevents made-up values.)
3. **Literal power.** Build the `Ticket` model and classify these: "Card charged twice!!", "App crashes on login", "Parcel lost", "Love your app". Are all categories exactly one of the allowed words?
4. **Resume parse.** Run the full `Resume` example. Then add a field `languages_spoken: list[str]` and a resume line "Speaks English, Hindi and Telugu".
5. **Raw schema.** Rewrite the `Ticket` model as a raw JSON schema with `output_config`, and parse it with `json.loads`.
6. **FastAPI.** Put the `/tickets/analyze` endpoint in a file `l06_api.py` (add the `load_dotenv`, imports and `client` at the top). Run `uvicorn l06_api:app --reload` from the `code` folder and test it at `http://127.0.0.1:8000/docs`.

---

## ❓ Quiz

**Q1. Why is "please reply in JSON" + `json.loads()` risky?**
<details><summary>Answer</summary>The model may add extra text, code fences or small syntax errors, so parsing can fail in production. Structured output guarantees the shape.</details>

**Q2. What does `client.messages.parse(..., output_format=Model)` return?**
<details><summary>Answer</summary>A response whose `parsed_output` is a validated instance of your Pydantic model.</details>

**Q3. How do you stop the model from inventing a value that's not in the text?**
<details><summary>Answer</summary>Make the field nullable (`str | None`) so the model can return null, and say "never invent values" in the system prompt.</details>

**Q4. When would you use `Literal[...]`?**
<details><summary>Answer</summary>When a field must be one of a fixed set of values, like a category or priority.</details>

**Q5. Can you use prefill (`{` at the start of the assistant message) to force JSON?**
<details><summary>Answer</summary>No. Prefill returns an error on current Claude models. Use structured output.</details>

**Q6. Why can `parsed_output` be `None`?**
<details><summary>Answer</summary>For example if the answer was cut off (stop_reason `max_tokens`) or the model declined (`refusal`). Always check before using it.</details>

---

## ✅ Lesson complete when you can

- [ ] Get a Pydantic object from the LLM with `messages.parse`
- [ ] Use nested models, lists, `Literal` and `X | None`
- [ ] Add `Field(description=...)` to guide the model
- [ ] Use a raw JSON schema with `output_config`
- [ ] Return LLM structured output from a FastAPI endpoint
- [ ] Explain why old methods (prefill, "reply in JSON") are not used

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 05](05-prompt-templates-and-management.md) · ➡️ Next: [Lesson 07 — Common LLM Tasks](07-common-llm-tasks.md)
