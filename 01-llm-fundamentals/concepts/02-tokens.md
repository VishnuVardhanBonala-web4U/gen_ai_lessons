# Lesson 02 — Tokens

> **Goal:** Understand tokens: what they are, why they matter for **cost**, **limits** and **speed**, and how to count them.
> **Type:** 📖 Concept + 💻 small practice
> **Time:** ~45 minutes
> **Before:** Lesson 05 (Setup) is done, so you can run the code in this lesson.

---

## 1. What is a token?

LLMs don't read letters or words. They read **tokens**: small chunks of text.

A token can be:
- a whole short word: `the`, `cat`, `API`
- part of a long word: `un` + `believ` + `able`
- a space + word: ` hello`
- punctuation or a symbol: `.` `{` `(`
- a number piece: `202` + `6`

**Illustration** (the exact split depends on the model's *tokenizer*, but it looks roughly like this):

```
Text:    "FastAPI is unbelievably fast!"
Tokens:  ["Fast", "API", " is", " un", "belie", "vably", " fast", "!"]
Count:   8 tokens
```

> **Tokenizer** = the part that cuts text into tokens. Each model family has its own tokenizer, so the same text can give a slightly different token count on different models.

---

## 2. Why tokens and not words?

- There are millions of possible words (plus typos, names, code, emojis, other languages).
- With tokens, the model needs a fixed "vocabulary" of tokens, and **any** text can be built from them, like LEGO bricks.

```
"FastAPI"   ➜ "Fast" + "API"           (new word, built from known pieces)
"गुडमॉर्निंग" ➜ several smaller pieces    (other scripts work too)
```

---

## 3. Rules of thumb (English) ⭐ memorize

| Measure | Approximate |
|---------|-------------|
| 1 token | ≈ 4 characters |
| 1 token | ≈ ¾ of a word |
| 100 tokens | ≈ 75 words |
| 1 page of text | ≈ 500–700 tokens |
| 1,000,000 tokens | ≈ 750,000 words ≈ several thick books |

⚠️ **Other languages and code use more tokens.**
Hindi, Telugu, Tamil and other non-Latin scripts usually need **more tokens per word** than English. Code also has many symbols (`{`, `(`, `:`), so it uses more tokens than plain English.
You'll measure this yourself in the practice section.

---

## 4. Why tokens matter: 3 reasons

### Reason 1: 💰 Cost
You pay **per token**, separately for:
- **Input tokens**: everything you send (system prompt + chat history + documents + question)
- **Output tokens**: everything the model writes back (output is more expensive!)

### Reason 2: 📏 Limits
- **Context window**: maximum tokens the model can see at once (Lesson 03)
- **`max_tokens`**: the maximum tokens you allow in the answer (Lesson 06)

### Reason 3: ⏱️ Speed
The model writes output **one token at a time**. So:
- 50 output tokens ➜ fast
- 5,000 output tokens ➜ slow

---

## 5. Pricing & cost math (practical!) ⭐

Prices are per **1 million tokens** (written "per MTok"):

| Model | Input $/MTok | Output $/MTok |
|-------|-------------|---------------|
| `claude-opus-5-5` | $4.00 | $20.00 |
| `claude-sonnet-5-5` | $2.00 | $10.00 |
| `claude-haiku-5-5` | $0.10 | $0.50 |

*(Dec 2026 prices. Always check the Console's pricing page.)*

### The formula

```
cost = (input_tokens  / 1,000,000 × input_price)
     + (output_tokens / 1,000,000 × output_price)
```

### Worked example 1: one chat message on Opus 5.5

You send 500 tokens and get back 300 tokens.

```
input  = 500 / 1,000,000 × $4  = $0.002
output = 300 / 1,000,000 × $20 = $0.006
total  = $0.008    (less than one cent)
```

### Worked example 2: a real app (this is where it adds up)

1,000 users × 20 messages/day × (2,000 input + 400 output tokens) on Opus 5.5:

```
input  per day = 1,000 × 20 × 2,000 = 40,000,000 tokens ➜ 40 × $4  = $160
output per day = 1,000 × 20 × 400   =  8,000,000 tokens ➜  8 × $20 = $160
total per day  = $320   ➜  ~$9,600 per month 😮
```

The same traffic on Haiku 5.5:

```
input  = 40 × $0.10 = $4
output =  8 × $0.50 = $4
total  = $8 per day ➜ ~$240 per month
```

**Lesson:** for high-volume apps, choosing the right model and keeping prompts short matters a lot. (More cost tricks in Phase 11.)

---

## 💻 Practice: count tokens with code

> Uses your Lesson 05 setup (venv + API key). Run every command from the `gnai_27` root with the venv active.

The Claude API has a **token counting** endpoint. It's free to use (it has its own rate limit) and doesn't run the model.

Create `01-llm-fundamentals/code/l02_count_tokens.py`:

```python
from dotenv import load_dotenv
load_dotenv()

import anthropic

client = anthropic.Anthropic()

def count(text: str, model: str = "claude-opus-5-5") -> int:
    result = client.messages.count_tokens(
        model=model,
        messages=[{"role": "user", "content": text}],
    )
    return result.input_tokens

samples = {
    "English short": "Hello, how are you?",
    "English long word": "unbelievably",
    "Hindi": "नमस्ते, आप कैसे हैं?",
    "Telugu": "నమస్కారం, మీరు ఎలా ఉన్నారు?",
    "Python code": "def add(a: int, b: int) -> int:\n    return a + b",
    "JSON": '{"name": "Ravi", "age": 28, "skills": ["python", "fastapi"]}',
}

for label, text in samples.items():
    print(f"{label:20} | chars: {len(text):3} | tokens: {count(text)}")
```

Run it:

```powershell
python 01-llm-fundamentals/code/l02_count_tokens.py
```

> ℹ️ The count includes a few extra tokens for the message wrapper, so even "Hi" will show more than 1 token. Compare the numbers to each other, not to zero.

---

## 🧪 Exercises

1. **Run the script.** Which sample used the most tokens per character? Write the answer in *My notes*.
2. **English vs your language.** Add the same sentence in English and in Hindi or Telugu. How many times more tokens does the non-English one use?
3. **Build a cost calculator.** Add this function and call it with the numbers from Worked example 1:
   ```python
   PRICES = {  # $ per million tokens: (input, output)
       "claude-opus-5-5": (4.00, 20.00),
       "claude-sonnet-5-5": (2.00, 10.00),
       "claude-haiku-5-5": (0.10, 0.50),
   }

   def cost_usd(model: str, input_tokens: int, output_tokens: int) -> float:
       in_price, out_price = PRICES[model]
       return input_tokens / 1_000_000 * in_price + output_tokens / 1_000_000 * out_price

   print(cost_usd("claude-opus-5-5", 500, 300))   # expect 0.008
   ```
   Keep this function. You'll reuse it in Lessons 06 and 07.
4. **Big document.** Paste a long article (around 2 pages) into a `.txt` file, read it in Python and count its tokens. How much would it cost to send it 100 times on Opus 5.5? And on Haiku 5.5?
5. **Think:** your app sends a 3,000-token system prompt with every message. A user sends 50 messages. How many input tokens did the system prompt alone use?

---

## ❓ Quiz

**Q1. Roughly how many tokens is 300 English words?**
<details><summary>Answer</summary>About 400 tokens (300 ÷ 0.75).</details>

**Q2. Which is more expensive per token: input or output?**
<details><summary>Answer</summary>Output. For example, on Opus 5.5 output is $20/MTok vs $4/MTok for input (5× more).</details>

**Q3. Why might a Telugu chatbot cost more than an English one?**
<details><summary>Answer</summary>Non-Latin scripts usually take more tokens for the same meaning, so both input and output token counts are higher.</details>

**Q4. Name 3 reasons tokens matter.**
<details><summary>Answer</summary>Cost (you pay per token), limits (context window and max_tokens are measured in tokens), and speed (output is generated one token at a time).</details>

**Q5 (Exercise 5).**
<details><summary>Answer</summary>3,000 × 50 = 150,000 tokens, just for the repeated system prompt. (Phase 11 shows "prompt caching", which makes repeated prompts much cheaper.)</details>

---

## ✅ Lesson complete when you can

- [ ] Explain what a token is, with an example
- [ ] Use the rules of thumb (1 token ≈ 4 chars ≈ ¾ word)
- [ ] Calculate the cost of a request from token counts
- [ ] Count tokens with `client.messages.count_tokens`

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 01](01-what-is-an-llm.md) · ➡️ Next: [Lesson 03 — Context Window](03-context-window.md)
