# Lesson 05 — Prompt Templates & Management

> **Goal:** Treat prompts like code: build them from templates, keep them in files, and version them.
> **Type:** 💻 Practice
> **Time:** ~45 minutes
> **Before:** Lesson 04 is done.

---

## 1. Why templates?

In real apps, the prompt is the same each time, but some **parts change**: the user's question, the customer name, the document.

```
"You are a support assistant for {company}.
 Answer the customer's question in under {max_words} words.
 <question>{question}</question>"
```

A **prompt template** = fixed text + **placeholders** that your code fills in.

**Full-stack analogy:** exactly like **HTML templates** (Jinja, JSX) or **email templates**: one layout, different data each time.

---

## 2. Three ways to fill a template in Python

### Way 1: f-strings (you already used these)

```python
question = "Where is my order?"
prompt = f"Answer this question: {question}"
```

✅ Simple · ❌ The template lives inside your code and can't be stored in a separate file.

### Way 2: `str.format()` ⭐ (good for templates stored in files)

```python
TEMPLATE = "You are a support assistant for {company}. Answer: {question}"
prompt = TEMPLATE.format(company="ShopKart", question="Where is my order?")
```

✅ The template can be stored anywhere (a file, a DB) and filled later.

### Way 3: `string.Template` (`$name` style)

```python
from string import Template

TEMPLATE = Template("You are a support assistant for $company. Answer: $question")
prompt = TEMPLATE.substitute(company="ShopKart", question="Where is my order?")
```

✅ Uses `$` instead of `{}`. That's handy when your prompt contains lots of `{ }` (like JSON examples).

---

## 3. ⚠️ The curly-brace trap

With `.format()`, **every** `{` and `}` is treated as a placeholder. If your prompt contains JSON, it breaks:

```python
TEMPLATE = 'Reply like this: {"status": "ok"}. Question: {question}'
TEMPLATE.format(question="hi")     # 💥 KeyError: '"status"'
```

Fix: **double** the braces that are not placeholders:

```python
TEMPLATE = 'Reply like this: {{"status": "ok"}}. Question: {question}'
TEMPLATE.format(question="hi")     # ✅ Reply like this: {"status": "ok"}. Question: hi
```

Or use `string.Template` (Way 3), which uses `$` and ignores `{ }`.

---

## 4. Keep prompts in files

When prompts get long (like the ShopKart system prompt in Lesson 04), keep them **out of your Python code**:

```
code/
├── prompts/
│   ├── support_system_v1.txt
│   ├── support_system_v2.txt
│   └── summarize_v1.txt
└── l05_templates.py
```

Why:
- ✅ Python code stays short and readable
- ✅ Easy to compare versions (`v1` vs `v2`) and see changes in git diffs
- ✅ Non-developers (product managers, support leads) can read and suggest edits
- ✅ The same prompt can be reused in many places

**Full-stack analogy:** like keeping SQL in `.sql` files, or translations in `en.json`, instead of hardcoding them.

---

## 5. Versioning prompts

A prompt change can **break** your app, just like a code change. So:

1. **Never edit a prompt that works in place.** Make `v2` and keep `v1`.
2. **Test `v2` against `v1`** before switching (Lesson 08 shows how).
3. **Log which version** produced each answer, so you can debug later ("this bad answer came from v3").
4. Switch versions with **one setting**.

```python
PROMPT_VERSION = "v2"    # one place to switch
```

---

## 💻 Practice

### Step 1: create the prompt files

Create `code/prompts/summarize_v1.txt`:

```
Summarize the text below.

<text>
{text}
</text>
```

Create `code/prompts/summarize_v2.txt`:

```
Summarize the text below for {audience}.

Rules:
- Exactly {bullets} bullet points
- Each bullet under 15 words
- Start each bullet with a strong verb

<text>
{text}
</text>
```

### Step 2: a prompt loader

Create `code/l05_templates.py`:

```python
from pathlib import Path
from llm import ask

PROMPTS_DIR = Path(__file__).parent / "prompts"


def load_prompt(name: str, version: str) -> str:
    """Read a prompt template file, e.g. load_prompt('summarize', 'v2')."""
    path = PROMPTS_DIR / f"{name}_{version}.txt"
    return path.read_text(encoding="utf-8")


def render(name: str, version: str, **values) -> str:
    """Load a template and fill in the placeholders."""
    template = load_prompt(name, version)
    return template.format(**values)


text = """FastAPI is a modern Python web framework for building APIs. It uses type hints
to validate requests automatically with Pydantic, generates OpenAPI docs for free, and supports
async endpoints. It is one of the fastest Python frameworks and is popular for ML model serving."""

for version in ["v1", "v2"]:
    prompt = render("summarize", version, text=text, audience="a project manager", bullets=3)
    print(f"===== summarize {version} =====")
    print(ask(prompt))
    print()
```

| Code | Why |
|------|-----|
| `Path(__file__).parent / "prompts"` | Finds the folder next to this script, wherever you run it from |
| `encoding="utf-8"` | Important on Windows, so ₹, Hindi text and emojis load correctly |
| `**values` | Pass any placeholders by name |
| `template.format(**values)` | Extra values (like `audience` for v1) are simply ignored by `.format()` |

Run (from inside the `code` folder):

```powershell
python l05_templates.py
```

### Step 3: catch missing placeholders

What if you forget a value?

```python
render("summarize", "v2", text=text)      # 💥 KeyError: 'audience'
```

That's actually **good**. It fails loudly instead of sending a broken prompt. Make the error friendlier:

```python
def render(name: str, version: str, **values) -> str:
    template = load_prompt(name, version)
    try:
        return template.format(**values)
    except KeyError as missing:
        raise ValueError(f"Prompt '{name}_{version}' needs a value for {missing}") from None
```

---

## 6. When projects grow: other tools

You don't need these now, but you'll see them:

| Tool | What it adds |
|------|-------------|
| **Jinja2** templates | `if` / `for` inside prompts (e.g. loop over a list of examples) |
| **LangChain `ChatPromptTemplate`** | Templates for whole message lists (Phase 08) |
| **Prompt management platforms** (LangSmith, Langfuse) | Store, version and test prompts in a web UI (Phase 11) |

The idea is always the same: **template + values = prompt**.

---

## 🧪 Exercises

1. **Run `l05_templates.py`** and compare the v1 and v2 summaries. Which would you ship?
2. **Make a v3** that also takes a `{language}` placeholder ("Write the bullets in {language}"). Run it with Hindi or Telugu.
3. **Move Lesson 04's ShopKart prompt** into `prompts/support_system_v1.txt`. Load it with `load_prompt` and use it as the `system=` value.
4. **Curly-brace trap.** Make a template that shows a JSON example (`{"name": "..."}`) **and** has a `{question}` placeholder. Make it work with `.format()` (double braces) and then with `string.Template`.
5. **Version logging.** Every time you call `ask()` in `l05_templates.py`, print a log line like `[prompt=summarize version=v2 chars=412]`. (In real apps this goes to your logs or DB.)

---

## ❓ Quiz

**Q1. What is a prompt template?**
<details><summary>Answer</summary>Fixed prompt text with placeholders that your code fills in with different data each time.</details>

**Q2. Why does `'{"a": 1} {q}'.format(q="x")` crash, and how do you fix it?**
<details><summary>Answer</summary>`.format()` treats every `{...}` as a placeholder, including the JSON braces. Fix it by doubling the literal braces (`{{"a": 1}}`) or by using `string.Template`.</details>

**Q3. Give 3 reasons to keep prompts in files.**
<details><summary>Answer</summary>Shorter, cleaner code; easy version comparison and git diffs; non-developers can read them; prompts can be reused.</details>

**Q4. Why log the prompt version with each answer?**
<details><summary>Answer</summary>So when a bad answer appears, you know which prompt version produced it and can debug or roll back.</details>

**Q5. Is a crash on a missing placeholder good or bad?**
<details><summary>Answer</summary>Good. It fails loudly instead of silently sending a broken prompt to the model.</details>

---

## ✅ Lesson complete when you can

- [ ] Fill templates with f-strings, `.format()` and `string.Template`
- [ ] Avoid the curly-brace trap
- [ ] Load prompts from files with a `load_prompt` / `render` helper
- [ ] Explain how and why to version prompts
- [ ] Your ShopKart prompt now lives in a `.txt` file

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 04](04-system-prompts-in-depth.md) · ➡️ Next: [Lesson 06 — Structured Output with Pydantic](06-structured-output-with-pydantic.md)
