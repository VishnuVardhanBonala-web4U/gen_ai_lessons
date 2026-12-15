# Lesson 03 — Prompt Techniques

> **Goal:** Learn the 6 classic prompt techniques that you'll see in every GenAI tutorial and use in every app.
> **Type:** 📖 Concept + 💻 practice
> **Time:** ~1 hour
> **Before:** Lesson 02 is done.

---

## The 6 techniques

| # | Technique | Idea in one line |
|---|-----------|------------------|
| 1 | **Zero-shot** | Just ask, with no examples |
| 2 | **Few-shot** | Show a few examples first |
| 3 | **Role prompting** | Tell the model who it is |
| 4 | **XML tags** | Wrap data and parts of the prompt in tags |
| 5 | **Step by step** | Ask it to reason before answering |
| 6 | **Prompt chaining** | Split a big task into several smaller prompts |

---

## Technique 1 — Zero-shot

**Zero-shot** = you ask directly, with **zero** examples.

```
Classify this review as positive, negative or neutral.
Review: "The app keeps crashing when I upload photos."
```

✅ Use it when: the task is common and simple (translation, summary, simple classification).
❌ Not enough when: you need a special format, style or rule the model can't guess.

**Always try zero-shot first.** Add more only if needed. (Like the "simplest solution first" rule in coding.)

---

## Technique 2 — Few-shot

**Few-shot** = show **a few** examples (input ➜ output) before the real input.

```
Classify each support ticket into one category: billing, technical, delivery, other.

<examples>
Ticket: "I was charged twice this month."            ➜ billing
Ticket: "The app crashes when I open my cart."       ➜ technical
Ticket: "My parcel shows delivered but I don't have it." ➜ delivery
</examples>

Ticket: "Can I change the email on my account?" ➜
```

Why it works: the model sees the **pattern** (the format and the decision rules) and copies it.

Tips:
- **2–5** examples are usually enough.
- Cover the **different cases** (one example per category is a good start).
- Include a **tricky** example if there's a common mistake.
- Put the examples in `<examples>` tags so they don't mix with the real input.

> ℹ️ "One-shot" = one example. "Few-shot" = a few examples. "Zero-shot" = no examples.

---

## Technique 3 — Role prompting

Tell the model **who it is**. This changes its vocabulary, depth and focus.

```python
system = "You are a senior backend engineer who reviews code for security issues. Be direct."
```

| Role | Typical effect |
|------|---------------|
| "You are a senior code reviewer" | Finds deeper issues, uses technical words |
| "You are a patient teacher for beginners" | Simple words, more explanation |
| "You are a lawyer reviewing a contract" | Careful, formal, focuses on risks |

The role usually goes in the **system prompt** (more in Lesson 04).

> 💡 A role alone isn't magic. "You are an expert" + a vague task is still a vague prompt. A role works best **combined** with the 5 rules.

---

## Technique 4 — XML tags ⭐ (very useful)

When a prompt has several parts (instructions, a document, examples, a question), wrap each part in **tags**:

```
Answer the question using only the contract below.

<contract>
...3 pages of contract text...
</contract>

<question>
What is the notice period?
</question>
```

Why tags help:
- ✅ The model clearly sees **where data starts and ends**
- ✅ Instructions don't get mixed with data
- ✅ You can refer to parts by name: "using the text in `<contract>`"
- ✅ It helps a lot with **security** (Lesson 09): text inside `<user_input>` is data, not instructions

Tag names are **not special keywords**. Use any clear names: `<document>`, `<email>`, `<resume>`, `<examples>`, `<rules>`.

**Full-stack analogy:** it's like separating HTML structure with tags, or keeping SQL **parameters** separate from the SQL query.

---

## Technique 5 — Step by step (reasoning)

For hard problems (math, logic, planning, debugging), the model does better when it **reasons first**.

```
A shop sells pens at ₹12 each, or ₹100 for a pack of 10.
I need 23 pens. What's the cheapest way to buy them?
Think it through step by step, then give the final answer on the last line as: "Answer: ₹<amount>".
```

What you should know:
- Current Claude models already **think internally** before answering (you saw "thinking" in Phase 01, Lesson 09). So simple "think step by step" phrases matter less than they used to.
- It's still useful to ask for **visible** reasoning when you want to **check** the logic, or show the steps to a user.
- Asking for a fixed **final answer line** ("Answer: …") makes it easy for your code to find the result.

---

## Technique 6 — Prompt chaining (preview)

Big tasks work better as **several small prompts**, where each output feeds the next.

```
Prompt 1: "Extract the key facts from this meeting transcript"        ➜ facts
Prompt 2: "Write a summary email from these facts: <facts>…</facts>"  ➜ draft email
Prompt 3: "Check this email for wrong facts compared to <facts>"     ➜ final email
```

Why:
- each prompt is **simple** ➜ better quality
- you can **test and debug** each step separately
- you can use **different models** per step (a cheap one for easy steps)

**Full-stack analogy:** small functions that each do one thing, instead of one 500-line function.

You'll go deeper into chaining and other workflow patterns in Phase 07.

---

## 💻 Practice

Create `code/l03_techniques.py`:

```python
from llm import ask

ticket = "Can I change the email on my account?"

# 1. Zero-shot
zero_shot = f"""Classify this support ticket into one category: billing, technical, delivery, other.
Reply with only the category word.

Ticket: "{ticket}" """

# 2. Few-shot
few_shot = f"""Classify each support ticket into one category: billing, technical, delivery, other.
Reply with only the category word.

<examples>
Ticket: "I was charged twice this month." ➜ billing
Ticket: "The app crashes when I open my cart." ➜ technical
Ticket: "My parcel shows delivered but I don't have it." ➜ delivery
Ticket: "How do I update my profile photo?" ➜ other
</examples>

Ticket: "{ticket}" ➜"""

print("Zero-shot:", ask(zero_shot))
print("Few-shot: ", ask(few_shot))

# 3. Role prompting
code_snippet = 'query = f"SELECT * FROM users WHERE email = \'{email}\'"'
for role in [
    "You are a helpful assistant.",
    "You are a senior security engineer. Be direct and brief.",
]:
    print(f"\n--- Role: {role} ---")
    print(ask(f"Review this Python line:\n<code>\n{code_snippet}\n</code>", system=role))

# 5. Step by step with a final answer line
puzzle = """A shop sells pens at ₹12 each, or ₹100 for a pack of 10.
I need 23 pens. What's the cheapest way to buy them?
Think it through step by step, then give the final answer on the last line as: "Answer: ₹<amount>"."""
result = ask(puzzle)
print("\n--- Step by step ---\n", result)

final_line = [line for line in result.splitlines() if line.startswith("Answer:")]
print("\nYour code found:", final_line[-1] if final_line else "no answer line found")

# 6. Prompt chaining
notes = "meeting: launch moved to 15 March. Ravi owns testing. budget +10%. next meeting friday"
facts = ask(f"Extract the key facts from these meeting notes as a short bullet list:\n<notes>\n{notes}\n</notes>")
email = ask(f"Write a short, friendly email to the team with these facts:\n<facts>\n{facts}\n</facts>")
print("\n--- Chain step 1 (facts) ---\n", facts)
print("\n--- Chain step 2 (email) ---\n", email)
```

Run (from inside the `code` folder):

```powershell
python l03_techniques.py
```

---

## 🧪 Exercises

1. **Zero vs few.** Create 6 tricky tickets (e.g. "I was charged for a parcel that never came": billing or delivery?). Classify them with zero-shot and few-shot. Which one is more consistent?
2. **Edge case example.** Add a tricky example to the few-shot list that teaches your rule for the billing-vs-delivery case. Does it fix the answers?
3. **XML tags.** Write a prompt that answers questions about a short "company policy" you write yourself. Put the policy in `<policy>` tags and the question in `<question>` tags. Ask something the policy doesn't cover. What happens? Add the rule "If the policy doesn't say, reply: Not in policy."
4. **Roles.** Ask "Explain what an index in a database is" with 3 different roles (beginner teacher, senior DBA, 10-year-old's parent). Compare the length and the words.
5. **Chain of 3.** Extend the chaining example with a third step: "Check the email against the facts and list anything wrong or missing." Did step 3 find anything?

---

## ❓ Quiz

**Q1. What's the difference between zero-shot and few-shot?**
<details><summary>Answer</summary>Zero-shot asks directly with no examples. Few-shot shows a few input ➜ output examples first, so the model copies the pattern.</details>

**Q2. Name 3 reasons to use XML tags.**
<details><summary>Answer</summary>They clearly separate data from instructions, let you refer to parts by name, and help defend against prompt injection (text in tags is treated as data).</details>

**Q3. Why ask for a fixed final answer line like "Answer: ₹…"?**
<details><summary>Answer</summary>So your code can reliably find and extract the result from a longer answer.</details>

**Q4. Why split a big task into a chain of prompts?**
<details><summary>Answer</summary>Each prompt is simpler, so quality is better; each step can be tested and debugged separately; and you can use a different model for each step.</details>

**Q5. Which technique should you try first?**
<details><summary>Answer</summary>Zero-shot (the simplest). Add examples, roles or chaining only if needed.</details>

---

## ✅ Lesson complete when you can

- [ ] Explain all 6 techniques with an example of each
- [ ] Write a few-shot prompt with examples in `<examples>` tags
- [ ] Use XML tags to separate data from instructions
- [ ] Extract a final answer line from a step-by-step answer with code
- [ ] Build a 2-step prompt chain

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 02](02-five-rules-of-good-prompts.md) · ➡️ Next: [Lesson 04 — System Prompts in Depth](04-system-prompts-in-depth.md)
