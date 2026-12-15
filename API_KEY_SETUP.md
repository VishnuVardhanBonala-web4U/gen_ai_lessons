# API Key Setup — Which Provider & How to Get a Key

> Do this **once**, before starting [Phase 01](01-llm-fundamentals/ROADMAP.md).
> Time: ~15 minutes.

---

## Step 1 — What is an "LLM provider"? (concept)

An LLM runs on a company's servers. You call it over HTTP, the same way you call Stripe or Twilio.
The company that runs it is the **provider**. To call it you need an **API key** (a password for your code).

| Provider | Models | Website |
|----------|--------|---------|
| **Anthropic** ⭐ used in this roadmap | Claude | platform.claude.com |
| OpenAI | GPT | platform.openai.com |
| Google | Gemini | aistudio.google.com |
| Local / free | Llama, Qwen, etc. via **Ollama** | ollama.com (runs on your PC, no key, needs a good machine) |

**We use Anthropic (Claude)** because all the code in this roadmap uses the `anthropic` Python SDK.
The concepts (tokens, tools, RAG, agents) are the same with every provider. Only the SDK calls change.

> 💡 Phases 04–05 (embeddings, vector DBs) use `sentence-transformers`, which runs on your PC. **No key needed** for those.

---

## Step 2 — Important: the API is NOT the same as the Claude chat app

| | claude.ai (chat app) | Claude API (what we need) |
|--|---------------------|---------------------------|
| What | Website you chat in | HTTP API your code calls |
| Account | claude.ai account | **Claude Console** account (separate) |
| Billing | Monthly subscription | **Pay per use** (prepaid credits) |

So even if you pay for claude.ai, the API needs its own account and credits.
(Some claude.ai plans, such as Max and Team, include monthly API credits that you can claim in claude.ai under **Settings ➜ Billing**.)

---

## Step 3 — Create a Console account & add credits

1. Go to **https://platform.claude.com** and sign up.
2. Create or select an **organization** (just your name is fine).
3. Go to **Billing** and buy a small amount of credits. A few dollars is enough for the first phases.
4. Optional but smart: set a **spend limit** in the Console so you can never overspend.

### How much will learning cost?

You pay per **token** (≈ ¾ of a word), priced per **1 million tokens**:

| Model | Input / 1M tokens | Output / 1M tokens | Use for |
|-------|-------------------|--------------------|---------|
| `claude-opus-5-5` (used in the examples) | $4.00 | $20.00 | Smartest, best results |
| `claude-sonnet-5-5` | $2.00 | $10.00 | Strong and cheaper |
| `claude-haiku-5-5` | $0.10 | $0.50 | Very cheap, great for practice and simple tasks |

A typical practice call uses a few hundred to a few thousand tokens, so it costs a fraction of a cent.
You choose the model by changing the `model="..."` line in the code.

(Prices from Dec 2026. Check the pricing page in the Console for current prices.)

---

## Step 4 — Create your API key

1. Open **https://platform.claude.com/settings/keys**
2. Click **Create Key**, and give it a name like `genai-learning`.
3. **Copy it now.** It starts with `sk-ant-...` and is shown only once.

🔒 **Treat it like a password:**
- ❌ Never paste it into code, chat, screenshots or GitHub.
- ✅ Keep it in a `.env` file that git ignores (next step).
- If it ever leaks: delete it in the Console and create a new one.

---

## Step 5 — Store the key safely in a `.env` file (practical)

In the root of this repo (`gnai_27/`):

**1. Create `.env`**
```
ANTHROPIC_API_KEY=sk-ant-your-key-here
```

**2. Create `.gitignore`** so the key never gets committed:
```
.env
.venv/
__pycache__/
chroma_data/
```

**3. Install the packages**
```bash
pip install anthropic python-dotenv
```

**4. Load it at the top of your scripts**
```python
from dotenv import load_dotenv
load_dotenv()                       # reads .env into environment variables

import anthropic
client = anthropic.Anthropic()      # finds ANTHROPIC_API_KEY automatically
```

You already know this pattern from FastAPI projects. It's the same as any secret like `DATABASE_URL`.

<details>
<summary>Alternative: set it in the terminal instead of .env</summary>

```powershell
# PowerShell (current window only)
$env:ANTHROPIC_API_KEY = "sk-ant-..."

# PowerShell (permanent for your user; open a NEW terminal afterwards)
setx ANTHROPIC_API_KEY "sk-ant-..."
```
```cmd
:: Command Prompt (current window only)
set ANTHROPIC_API_KEY=sk-ant-...
```
</details>

---

## Step 6 — Test that it works (practical)

`test_key.py`

```python
from dotenv import load_dotenv
load_dotenv()

import anthropic
client = anthropic.Anthropic()

# 1) Free check: is the key accepted?
models = [m.id for m in client.models.list()]
print("✅ Key works. Some models:", models[:3])

# 2) Tiny paid check: do I have credits?
response = client.messages.create(
    model="claude-haiku-5-5",       # cheapest model, just for the test
    max_tokens=1024,
    messages=[{"role": "user", "content": "Say hi in 3 words"}],
)
answer = "".join(b.text for b in response.content if b.type == "text")
print("✅ Credits work. Reply:", answer)
```

Run: `python test_key.py`

---

## Step 7 — Common errors

| Error | Meaning | Fix |
|-------|---------|-----|
| `Could not resolve authentication method` | The SDK can't find your key | Check that `.env` exists, that `load_dotenv()` runs **before** creating the client, and the variable name is exactly `ANTHROPIC_API_KEY` |
| `401 authentication_error` / `invalid x-api-key` | Key is wrong or deleted | Copy it again, or create a new key |
| `Your credit balance is too low` | Key is fine but there are no credits | Add credits in the Console under **Billing** |
| `429 rate_limit_error` | Too many requests too fast | Wait a bit; the SDK retries automatically |
| `ModuleNotFoundError: anthropic` | Package not installed in this venv | Activate `.venv` and run `pip install anthropic` |

---

## Optional — Sign in without a key (`ant auth login`)

Anthropic also has a command-line tool, `ant`, that signs you in through the browser, with no key to copy.
The SDK picks it up automatically. On Windows it isn't a one-click install (you need WSL or Go), so **the `.env` key above is the easiest way to start.**

If you ever use it while also using Claude Code: when Claude Code warns that its own `/login` is expiring, run `/login` in Claude Code first. Otherwise Claude Code may switch to this sign-in and bill the Console account.

---

## ✅ Done when

- [ ] You have a Claude Console account with some credits
- [ ] Your key is in `.env`, and `.env` is in `.gitignore`
- [ ] `python test_key.py` prints both ✅ lines

➡️ Now start [Phase 01 — LLM Fundamentals](01-llm-fundamentals/ROADMAP.md)
