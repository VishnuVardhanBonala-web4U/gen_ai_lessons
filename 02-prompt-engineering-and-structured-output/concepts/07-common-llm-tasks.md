# Lesson 07 — Common LLM Tasks

> **Goal:** Build the 5 tasks that make up most real "AI features", each as a clean Python function that returns a Pydantic model.
> **Type:** 💻 Practice
> **Time:** ~1.5 hours
> **Before:** Lesson 06 is done.

---

## 1. The 5 everyday tasks

Most GenAI features in real products are one of these:

| # | Task | Input ➜ Output | Real product example |
|---|------|----------------|----------------------|
| 1 | **Classification** | text ➜ one category | Route support tickets to the right team |
| 2 | **Extraction** | messy text ➜ structured fields | Read invoices, resumes, order emails |
| 3 | **Summarization** | long text ➜ short version | Meeting notes, article TL;DR |
| 4 | **Rewriting** | text ➜ improved text | Polite emails, simpler wording, translation |
| 5 | **Sentiment** | text ➜ feeling + score | Review dashboards, angry-customer alerts |

Each one = **good prompt (Lessons 02–05)** + **Pydantic output (Lesson 06)**.

---

## 2. The pattern for every task

```python
def task_name(input_text: str) -> OutputModel:
    response = client.messages.parse(
        model=MODEL,
        max_tokens=...,
        system="Role + rules for this task",
        messages=[{"role": "user", "content": f"<input>\n{input_text}\n</input>"}],
        output_format=OutputModel,
    )
    if response.parsed_output is None:
        raise ValueError(f"No result (stop_reason={response.stop_reason})")
    return response.parsed_output
```

**Full-stack analogy:** each task is like a **service function** in your backend: typed input ➜ typed output. The rest of your app doesn't care that an LLM is inside.

---

## 💻 Practice: build all 5

Create `code/l07_tasks.py`. Type it section by section, and run after each section.

### Setup

```python
from typing import Literal

from dotenv import load_dotenv
load_dotenv()

import anthropic
from pydantic import BaseModel, Field

client = anthropic.Anthropic()
MODEL = "claude-opus-5-5"


def run_task(system: str, user_content: str, output_format, max_tokens: int = 4096):
    """Shared helper: one structured-output call with a result check."""
    response = client.messages.parse(
        model=MODEL,
        max_tokens=max_tokens,
        system=system,
        messages=[{"role": "user", "content": user_content}],
        output_format=output_format,
    )
    if response.parsed_output is None:
        raise ValueError(f"No result (stop_reason={response.stop_reason})")
    return response.parsed_output
```

---

### Task 1: Classification

```python
class TicketClass(BaseModel):
    category: Literal["billing", "technical", "delivery", "account", "other"]
    priority: Literal["low", "medium", "high"]
    reason: str = Field(description="One short sentence explaining the choice")


def classify_ticket(text: str) -> TicketClass:
    system = """You triage support tickets for ShopKart, an online electronics store.
Priority rules:
- high: money lost, account locked, or the customer is very angry
- medium: the customer is blocked but nothing is lost
- low: questions and requests"""
    return run_task(system, f"<ticket>\n{text}\n</ticket>", TicketClass)


print(classify_ticket("I was charged twice for order #881 and nobody replies to my emails!!"))
```

---

### Task 2: Extraction

```python
class InvoiceItem(BaseModel):
    description: str
    quantity: int
    unit_price: float


class Invoice(BaseModel):
    vendor: str
    invoice_number: str | None
    date: str | None = Field(description="Date in YYYY-MM-DD format, or null if missing")
    items: list[InvoiceItem]
    total: float


def extract_invoice(text: str) -> Invoice:
    system = "You extract invoice data. Use only facts from the invoice. Never invent values; use null if missing."
    return run_task(system, f"<invoice>\n{text}\n</invoice>", Invoice)


invoice_text = """
TechSupplies Pvt Ltd — Invoice INV-2026-0042 — 3 Dec 2026
2 x USB-C cable @ 299.00
1 x Wireless mouse @ 849.00
Total: 1447.00
"""
invoice = extract_invoice(invoice_text)
print(invoice.model_dump_json(indent=2))

# Your own check: does the math add up? (Never blindly trust extracted numbers.)
calculated = sum(i.quantity * i.unit_price for i in invoice.items)
print("Total matches items:", abs(calculated - invoice.total) < 0.01)
```

---

### Task 3: Summarization

```python
class Summary(BaseModel):
    title: str = Field(description="A short title, max 8 words")
    bullets: list[str] = Field(description="3 to 5 key points, each under 20 words")
    tldr: str = Field(description="One sentence summary")


def summarize(text: str, audience: str = "a busy manager") -> Summary:
    system = f"You summarize documents for {audience}. Be accurate and keep only the most important points."
    return run_task(system, f"<document>\n{text}\n</document>", Summary)


article = """Our team migrated the payments service from a single large server to Kubernetes.
The work took six weeks. Deploys went from 40 minutes to 5 minutes, and we can now scale
automatically during sales. We had one 15-minute outage during the switch. Next, we will move
the orders service, which is bigger and will take about two months."""
s = summarize(article)
print(s.title)
for b in s.bullets:
    print(" -", b)
print("TL;DR:", s.tldr)
```

---

### Task 4: Rewriting

```python
class Rewrite(BaseModel):
    subject: str
    body: str
    changes_made: list[str] = Field(description="Short list of what you changed and why")


def rewrite_email(draft: str, goal: str) -> Rewrite:
    system = "You rewrite emails. Keep every fact, date and amount exactly the same."
    content = f"Goal: {goal}\n\n<draft>\n{draft}\n</draft>"
    return run_task(system, content, Rewrite)


draft = "hey, ur refund of 2500 is delayed cause bank issue. will come by 12 dec. sorry"
r = rewrite_email(draft, goal="Make it polite and professional for a customer, under 80 words")
print("Subject:", r.subject)
print(r.body)
print("Changes:", r.changes_made)
```

---

### Task 5: Sentiment

```python
class Sentiment(BaseModel):
    sentiment: Literal["positive", "negative", "neutral", "mixed"]
    score: int = Field(description="From -5 (very negative) to +5 (very positive)")
    topics: list[str] = Field(description="What the review talks about, e.g. delivery, price, quality")
    needs_follow_up: bool = Field(description="True if support should contact this customer")


def analyze_review(text: str) -> Sentiment:
    system = "You analyze product reviews for an online store."
    return run_task(system, f"<review>\n{text}\n</review>", Sentiment)


reviews = [
    "Amazing headphones, great bass, delivered a day early!",
    "Quality is ok but it took 3 weeks to arrive and the box was damaged.",
    "Worst purchase ever. Stopped working in 2 days. Want my money back.",
]
for review in reviews:
    result = analyze_review(review)
    if not -5 <= result.score <= 5:          # your own business-rule check
        print("⚠️ score out of range:", result.score)
    print(f"{result.sentiment:8} {result.score:+d}  follow-up={result.needs_follow_up}  {result.topics}")
```

Run (from inside the `code` folder):

```powershell
python l07_tasks.py
```

---

## 3. Tips that apply to all tasks

| Tip | Why |
|-----|-----|
| Use `Literal` for categories | Your code can safely `if result.category == "billing"` |
| Allow `None` for optional fields | Prevents made-up values |
| Add a `reason` / `changes_made` field | Helps debugging, and the model's choices get more careful |
| Validate business rules in Python | Check totals, ranges, dates. Never blindly trust numbers |
| Put input in XML tags | Separates data from instructions (Lesson 09 security) |
| One function per task | Easy to test (Lesson 08) and reuse (Lesson 10) |

---

## 🧪 Exercises

1. **Run all 5 tasks.** Write in *My notes* one thing that surprised you for each.
2. **Classification test.** Classify 8 tickets of your own, including tricky ones ("Charged for a parcel that never arrived"). Are the priorities sensible?
3. **Extraction with missing data.** Remove the invoice number and date from the invoice text. Are they `None`?
4. **Bad math.** Change the invoice total to `1500.00`. Does your "Total matches items" check catch it?
5. **Summarize for 2 audiences.** Call `summarize(article, audience="a 10-year-old")` and `audience="a senior engineer"`. Compare.
6. **Rewrite in another language.** Rewrite the email with the goal "Polite, professional, and in Hindi". Did all the facts (2500, 12 Dec) stay the same?
7. **New task: language detection.** Build a 6th function `detect_language(text)` returning `{language: str, confidence: Literal["low","medium","high"]}`. Test it on English, Hindi, Telugu and a mixed "Hinglish" sentence.

---

## ❓ Quiz

**Q1. Name the 5 common LLM tasks.**
<details><summary>Answer</summary>Classification, extraction, summarization, rewriting, sentiment analysis.</details>

**Q2. Why add a `reason` field to a classification?**
<details><summary>Answer</summary>It makes debugging easier (you see why it chose), and the model makes more careful choices when it has to explain them.</details>

**Q3. The LLM extracted `total: 1500` but the items add up to 1447. Whose job is it to catch this?**
<details><summary>Answer</summary>Your code's. Always validate important numbers and business rules in Python after extraction.</details>

**Q4. Why wrap each task in its own function?**
<details><summary>Answer</summary>Typed input ➜ typed output, like a service function: easy to test, reuse and swap the model or prompt later.</details>

**Q5. When rewriting, which instruction protects you from changed facts?**
<details><summary>Answer</summary>"Keep every fact, date and amount exactly the same." (And you can check important values with code.)</details>

---

## ✅ Lesson complete when you can

- [ ] Build classification, extraction, summarization, rewriting and sentiment functions
- [ ] Each one returns a Pydantic model
- [ ] Validate extracted numbers with your own Python checks
- [ ] Build a new task (language detection) on your own

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 06](06-structured-output-with-pydantic.md) · ➡️ Next: [Lesson 08 — Testing & Improving Prompts](08-testing-and-improving-prompts.md)
