# Lesson 02 — The 5 Rules of Good Prompts

> **Goal:** Learn 5 simple rules that fix most bad prompts.
> **Type:** 📖 Concept + 💻 practice
> **Time:** ~45 minutes
> **Before:** Lesson 01 is done (`code/llm.py` works).

---

## The 5 rules at a glance

| # | Rule | One-line meaning |
|---|------|------------------|
| 1 | **Be specific** | Say exactly what you want |
| 2 | **Give context** | Tell it the background: who, why, for whom |
| 3 | **Say the format** | Describe exactly how the answer should look |
| 4 | **Show examples** | Show one or two good answers |
| 5 | **Explain why** | Give the reason behind each rule |

Let's learn each one with a bad ❌ and good ✅ example.

---

## Rule 1 — Be specific

The model fills every gap with a **guess**. Fewer gaps ➜ fewer guesses.

| ❌ Vague | ✅ Specific |
|---------|------------|
| "Summarize this" | "Summarize this in 3 bullet points, each under 15 words" |
| "Write a function to sort users" | "Write a Python function that sorts a list of `User` dicts by `created_at` (newest first). Use type hints." |
| "Make it better" | "Make the email more polite and shorter (under 100 words). Keep all the dates and amounts." |

**Checklist for "specific":** What exactly? How long? How many? Which language or style? What to keep or avoid?

---

## Rule 2 — Give context

Context = the **background** a human expert would ask about before starting.

| ❌ No context | ✅ With context |
|--------------|----------------|
| "Fix this email" | "This email goes to a customer who was charged twice for one order. They're angry. We've already refunded them. Make the email apologetic and short." |
| "Explain Docker" | "Explain Docker to a frontend developer who knows npm and Node but has never used containers." |

Good context answers:
- **Who** is the audience?
- **Why** is this needed? What's the goal?
- **What** happened before? What facts matter?

**Full-stack analogy:** it's like passing the right **props** to a component. Without them, it renders defaults.

---

## Rule 3 — Say the format

If your code or user needs a certain shape, **describe the shape**.

| ❌ No format | ✅ Format given |
|-------------|----------------|
| "List the bugs in this code" | "List each bug as: `line number – problem – fix`. Numbered list. If there are no bugs, reply exactly: `NO BUGS`." |
| "Give me some product names" | "Give 5 product names. One per line. No numbering, no extra text." |

Format details you can set:
- bullets, numbered list, table, paragraphs
- length (words, sentences, bullets)
- sections with headings
- exact words for special cases ("If unsure, reply `UNKNOWN`")

> ⭐ For **JSON** output, there is a much better way than describing it in words: **structured output** (Lesson 06). Rule 3 is for everything else.

---

## Rule 4 — Show examples

Examples are the **strongest** way to show what you want. The model copies their style, length and format.

❌ Without examples:
```
Write a short, catchy tagline for a coffee shop.
```

✅ With examples:
```
Write a short, catchy tagline for a coffee shop.

Here are taglines in the style I like:
- "Fresh code, fresh coffee." (for a tech café)
- "Your daily dose of calm." (for a quiet tea house)

Now write one for: a 24-hour coffee shop near a university.
```

Tips:
- 2–3 examples are usually enough.
- Make examples **varied**, or the model copies them too closely (same words, same length).
- Examples must be **correct**. The model copies their mistakes too!

(You'll learn this properly as **few-shot prompting** in Lesson 03.)

---

## Rule 5 — Explain why

A rule with a **reason** is followed better and more **sensibly** than a bare rule.

| ❌ Bare rule | ✅ Rule + reason |
|-------------|-----------------|
| "NEVER use technical words." | "Avoid technical words, because the readers are first-time users who are not developers." |
| "Keep it short." | "Keep it under 50 words, because it will be shown in a mobile notification." |
| "Don't use bullet points." | "Write in plain sentences without bullets or markdown, because this text will be read aloud by a voice assistant." |

With the reason, the model can handle **new situations** correctly. For example, it knows *why* there are no bullets (text-to-speech), so it also avoids tables and emojis.

> 💡 Modern models follow instructions very carefully. SHOUTING ("NEVER!!!", "YOU MUST") isn't needed and can make them over-react. A calm, clear rule with a reason works better.

---

## Putting all 5 together

❌ Before:
```
Write a reply to this customer.
```

✅ After:
```
You are replying to a customer of ShopKart, an online electronics store.            ← context

The customer's order arrived 5 days late. We have already given them a ₹200          ← context
coupon (code SORRY200).

Write a reply email that:                                                           ← specific
- apologizes once, sincerely, without blaming the delivery partner
  (because blaming partners looks unprofessional)                                   ← why
- mentions the coupon code
- is under 120 words, because most customers read on their phone                    ← format + why

Format: first a subject line starting with "Subject:", then the email body.         ← format

Example of the tone we like:                                                        ← example
"Hi Priya, we're really sorry your order took longer than promised..."

<customer_message>
I ordered headphones 10 days ago and they just arrived. Very disappointed.
</customer_message>
```

---

## 💻 Practice

Create `code/l02_rules.py`:

```python
from llm import ask

customer_message = "I ordered headphones 10 days ago and they just arrived. Very disappointed."

bad_prompt = f"Write a reply to this customer: {customer_message}"

good_prompt = f"""You are replying to a customer of ShopKart, an online electronics store.

The customer's order arrived 5 days late. We have already given them a ₹200 coupon (code SORRY200).

Write a reply email that:
- apologizes once, sincerely, without blaming the delivery partner (because blaming partners looks unprofessional)
- mentions the coupon code
- is under 120 words, because most customers read on their phone

Format: first a subject line starting with "Subject:", then the email body.

Example of the tone we like:
"Hi Priya, we're really sorry your order took longer than promised..."

<customer_message>
{customer_message}
</customer_message>"""

print("===== BAD =====")
print(ask(bad_prompt))
print("\n===== GOOD =====")
print(ask(good_prompt))
```

Run (from inside the `code` folder):

```powershell
python l02_rules.py
```

---

## 🧪 Exercises

1. **One rule at a time.** Start from `bad_prompt`. Add **only** rule 1 and run it. Then add rule 2 and run it. Continue up to rule 5. Write in *My notes* which rule made the **biggest** difference.
2. **Fix these prompts** using all 5 rules, and run both versions:
   - a) "Write a commit message"
   - b) "Explain this error: `KeyError: 'user_id'`"
   - c) "Give me interview questions"
3. **Rule 5 test.** Ask for a product description with the rule "No bullet points", and then with "No bullet points, because this text will be read aloud by a voice assistant". Does the second one also avoid other things (like emojis, symbols or tables)?
4. **Special case word.** Write a prompt that checks whether a sentence contains a date. It must reply exactly `YES` or `NO`. Test it on 5 sentences. Does it ever add extra words? If so, improve the prompt.

---

## ❓ Quiz

**Q1. List the 5 rules.**
<details><summary>Answer</summary>Be specific · Give context · Say the format · Show examples · Explain why.</details>

**Q2. Why is "explain why" useful?**
<details><summary>Answer</summary>The model understands the goal behind the rule, so it follows it more sensibly and handles new situations the rule didn't mention.</details>

**Q3. Is writing "NEVER EVER do X!!!" a good idea?**
<details><summary>Answer</summary>Usually not. Modern models follow calm, clear instructions well. Shouting can make them over-react. A clear rule plus a reason works better.</details>

**Q4. What's the risk with examples?**
<details><summary>Answer</summary>The model copies them closely, including their mistakes and their exact wording or length. Use 2–3 varied, correct examples.</details>

**Q5. Which questions does good context answer?**
<details><summary>Answer</summary>Who is the audience, why is it needed (the goal), and what happened before (the important facts).</details>

---

## ✅ Lesson complete when you can

- [ ] List and explain the 5 rules from memory
- [ ] Turn a vague prompt into a clear one using all 5 rules
- [ ] Show (with your exercise results) which rule helped most
- [ ] Write a prompt with an exact special-case reply (like `YES`/`NO`)

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 01](01-what-is-prompt-engineering.md) · ➡️ Next: [Lesson 03 — Prompt Techniques](03-prompt-techniques.md)
