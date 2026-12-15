# Lesson 08 — Testing & Improving Prompts

> **Goal:** Stop guessing whether a prompt is "better". **Measure** it with a small test set, like unit tests for prompts.
> **Type:** 💻 Practice
> **Time:** ~1 hour
> **Before:** Lesson 07 is done.

---

## 1. The problem: "it looks good" is not a test

You change a prompt, try 2 examples, and they look fine. You ship it. Then a case you didn't try breaks. 😬

LLM output:
- varies a little between runs
- can get **better** on some inputs and **worse** on others after a change

So you need what you'd need for any code: **tests**.

In GenAI these tests are called **evals** (evaluations).

---

## 2. What is an eval?

**An eval = a list of test inputs + the expected results + a score.**

```
test cases          run prompt         compare           score
──────────          ──────────         ───────           ─────
input 1, expected   ➜ output 1    ➜   ✅ match
input 2, expected   ➜ output 2    ➜   ❌ wrong          8 / 10 = 80%
...                                                     
```

**Full-stack analogy:** it's a **pytest suite** for your prompt. Change the prompt ➜ run the suite ➜ see the score.

---

## 3. Three ways to grade

| Grading | How | Good for |
|---------|-----|----------|
| **Exact / code checks** | `output.category == expected`, "contains X", valid range | Classification, extraction, formats ⭐ start here |
| **LLM-as-judge** | Another LLM call grades the answer (e.g. 1–5) using a rubric | Summaries, tone, helpfulness |
| **Human review** | You read and grade | The gold standard; also used to check the LLM judge |

Structured output (Lesson 06) makes code checks easy, because fields like `category` are exact values.

---

## 4. Building a good test set

| Tip | Why |
|-----|-----|
| Start with **10–20** cases | Enough to see problems, cheap to run |
| Include **easy, normal and tricky** cases | The tricky ones are where prompts fail |
| Include **edge cases**: empty, very long, other languages, rude, off-topic | Real users send all of these |
| Write the expected answer **before** running | So you aren't biased by what the model says |
| Add every **real bug** you find as a new test case | Like a regression test |

---

## 💻 Practice: eval for the ticket classifier

We'll compare **prompt v1** (minimal) with **prompt v2** (with clear rules) on the same test set.

Create `code/l08_eval.py`:

```python
import json
import time
from typing import Literal

from dotenv import load_dotenv
load_dotenv()

import anthropic
from pydantic import BaseModel

client = anthropic.Anthropic()
MODEL = "claude-opus-5-5"

Category = Literal["billing", "technical", "delivery", "account", "other"]


class TicketClass(BaseModel):
    category: Category


# ---------- the two prompt versions ----------
PROMPTS = {
    "v1": "Classify the support ticket.",
    "v2": """You classify support tickets for ShopKart, an online electronics store.

Categories:
- billing: payments, charges, refunds, invoices, coupons
- technical: app or website errors, crashes, login problems, bugs
- delivery: shipping, late or lost parcels, tracking, wrong address
- account: profile, email or phone changes, password reset, deleting an account
- other: anything else

Rules:
- If a ticket mentions both money and delivery, choose billing only if the customer is asking about money (refund, charge). Otherwise choose delivery.
- A forgotten password is account, not technical.""",
}

# ---------- test set: (ticket, expected category) ----------
TEST_CASES = [
    ("I was charged twice for my order.", "billing"),
    ("The app crashes when I open my cart.", "technical"),
    ("My parcel is 5 days late.", "delivery"),
    ("How do I change my registered email?", "account"),
    ("Do you have a store in Hyderabad?", "other"),
    ("I forgot my password and can't log in.", "account"),
    ("My parcel never arrived, I want my money back.", "billing"),
    ("My parcel never arrived, where is it?", "delivery"),
    ("Coupon SAVE10 isn't working at checkout.", "billing"),
    ("Website shows error 500 when paying.", "technical"),
    ("Please delete my account and all my data.", "account"),
    ("Can you deliver to a different address than the one on my order?", "delivery"),
]


def classify(system: str, ticket: str) -> str:
    response = client.messages.parse(
        model=MODEL,
        max_tokens=2048,
        system=system,
        messages=[{"role": "user", "content": f"<ticket>\n{ticket}\n</ticket>"}],
        output_format=TicketClass,
    )
    if response.parsed_output is None:
        return f"ERROR({response.stop_reason})"
    return response.parsed_output.category


def run_eval(version: str) -> dict:
    system = PROMPTS[version]
    passed, failures = 0, []
    start = time.perf_counter()
    for ticket, expected in TEST_CASES:
        got = classify(system, ticket)
        if got == expected:
            passed += 1
        else:
            failures.append({"ticket": ticket, "expected": expected, "got": got})
    return {
        "version": version,
        "score": f"{passed}/{len(TEST_CASES)}",
        "accuracy": round(passed / len(TEST_CASES) * 100, 1),
        "seconds": round(time.perf_counter() - start, 1),
        "failures": failures,
    }


if __name__ == "__main__":
    results = [run_eval(v) for v in PROMPTS]

    for r in results:
        print(f"\n===== prompt {r['version']}: {r['score']} ({r['accuracy']}%) in {r['seconds']}s =====")
        for f in r["failures"]:
            print(f"  ❌ {f['ticket']!r}  expected={f['expected']}  got={f['got']}")

    with open("eval_results.json", "w", encoding="utf-8") as fh:
        json.dump(results, fh, indent=2, ensure_ascii=False)
    print("\nSaved to eval_results.json")
```

Run (from inside the `code` folder):

```powershell
python l08_eval.py
```

👀 Look at the **failures**, not only the score. Each failure tells you what to fix in the prompt.

---

## 5. The improvement loop

```
1. Run the eval                ➜ v2 scores 10/12
2. Read the 2 failures         ➜ both are "money + delivery" tickets
3. Make ONE change             ➜ add a clearer rule or a few-shot example for that case (v3)
4. Run the eval again          ➜ v3 scores 12/12 ✅ and nothing else broke
5. Add new tricky cases        ➜ repeat
```

Rules of the loop:
- **Change one thing at a time.** Otherwise you don't know what helped.
- **Re-run the whole set.** A fix for one case can break another.
- **Keep old versions** (Lesson 05) so you can compare and roll back.

---

## 6. Consistency check

The same prompt can give different answers on different runs. Test that too:

```python
from collections import Counter

ticket = "My parcel never arrived, I want my money back."
answers = [classify(PROMPTS["v2"], ticket) for _ in range(5)]
print(Counter(answers))     # e.g. Counter({'billing': 5}) ✅ consistent
```

If you see `Counter({'billing': 3, 'delivery': 2})`, the prompt isn't clear enough for that case.

---

## 7. Preview: LLM-as-judge

For outputs that have no single "correct" answer (summaries, emails), let another LLM call grade them using a **rubric**:

```python
class Grade(BaseModel):
    score: int          # 1 to 5
    reason: str


def judge_summary(original: str, summary: str) -> Grade:
    rubric = """Grade the summary from 1 to 5:
5 = all key facts, no wrong facts, clear and short
3 = misses some key facts OR is too long
1 = has wrong facts or misses the main point"""
    response = client.messages.parse(
        model=MODEL,
        max_tokens=2048,
        system="You are a strict grader of summaries.",
        messages=[{"role": "user", "content":
            f"{rubric}\n\n<original>\n{original}\n</original>\n\n<summary>\n{summary}\n</summary>"}],
        output_format=Grade,
    )
    return response.parsed_output
```

⚠️ An LLM judge can be wrong too. Check a sample of its grades by hand. You'll go deeper into evals in Phase 11.

---

## 🧪 Exercises

1. **Run `l08_eval.py`.** Write both scores and the failures in *My notes*.
2. **Make a v3.** Fix the failures of v2 with ONE change (a rule or a few-shot example). Add it to `PROMPTS` and re-run. Did the score improve? Did anything break?
3. **Add 6 new test cases**, including: a ticket in Hindi, a very angry ticket in CAPS, an empty-looking ticket (`"???"`), a ticket that fits two categories, and an off-topic one ("Who will win the IPL?").
4. **Consistency.** Run the consistency check on your 3 trickiest tickets, 5 times each.
5. **LLM judge.** Use `judge_summary` to grade 3 summaries from Lesson 07: one good, one too long, and one where you **manually** put a wrong fact. Does the judge catch the wrong fact?
6. **Make it a real test.** Write `test_classifier.py` with pytest that fails if accuracy is below 90%:
   ```python
   from l08_eval import run_eval

   def test_v2_accuracy():
       assert run_eval("v2")["accuracy"] >= 90
   ```
   (Run with `pip install pytest` then `pytest test_classifier.py -s`. Add `pytest` to `requirements.txt`. Note: this test calls the real API and costs a little each run.)

---

## ❓ Quiz

**Q1. What is an eval?**
<details><summary>Answer</summary>A set of test inputs with expected results, plus a way to score the outputs: unit tests for prompts.</details>

**Q2. Why change only one thing at a time when improving a prompt?**
<details><summary>Answer</summary>So you know which change caused the improvement (or the new failure).</details>

**Q3. Why write expected answers before running the model?**
<details><summary>Answer</summary>To avoid being biased by the model's answer: you decide what "correct" means first.</details>

**Q4. When do you use LLM-as-judge instead of a code check?**
<details><summary>Answer</summary>When there's no single exact correct answer, e.g. summary quality, tone or helpfulness.</details>

**Q5. You found a real bug in production. What do you do with the eval?**
<details><summary>Answer</summary>Add that input as a new test case (a regression test), fix the prompt, and re-run the whole eval.</details>

---

## ✅ Lesson complete when you can

- [ ] Build a test set with easy, normal, tricky and edge cases
- [ ] Run an eval and compare two prompt versions by score
- [ ] Use failures to make a better prompt (v3)
- [ ] Check consistency over repeated runs
- [ ] Explain code checks vs LLM-as-judge vs human review

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 07](07-common-llm-tasks.md) · ➡️ Next: [Lesson 09 — Prompt Security](09-prompt-security.md)
