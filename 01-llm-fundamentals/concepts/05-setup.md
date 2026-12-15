# Lesson 05 — Setup: Python, venv, API Key

> **Goal:** Get your computer ready to call an LLM from Python.
> **Type:** 💻 Setup
> **Time:** 30–45 minutes
> **Do this once.** Every later phase reuses this setup.

---

## 1. What we're setting up

```
gnai_27/
├── .venv/            ← Python virtual environment (shared by ALL phases)
├── .env              ← your secret API key
├── .gitignore        ← stops secrets from going to git
├── requirements.txt  ← list of packages
└── 01-llm-fundamentals/code/test_key.py   ← checks that everything works
```

**Why one venv for all phases?** Simpler. You activate it once and every phase's code works.

---

## 2. Check Python

Open a terminal in VS Code (**Terminal ➜ New Terminal**). It opens in the `gnai_27` folder.

```powershell
python --version
```

You need **Python 3.10 or newer**. ✅ You have 3.14.

---

## 3. Create & activate the virtual environment

From the `gnai_27` root folder:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

✅ Success: your prompt now starts with `(.venv)`.

### ⚠️ Error: "running scripts is disabled on this system"

PowerShell blocks scripts by default. Run this **once**, then try activating again:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

> Using Command Prompt (cmd) instead? Activate with `.venv\Scripts\activate.bat`.

### VS Code tip
Press `Ctrl+Shift+P` ➜ **Python: Select Interpreter** ➜ choose the one in `.venv`.
New VS Code terminals will then activate it automatically.

---

## 4. Install packages

Create `requirements.txt` in the `gnai_27` root:

```
anthropic
python-dotenv
fastapi
uvicorn
```

Install:

```powershell
pip install -r requirements.txt
```

| Package | Why |
|---------|-----|
| `anthropic` | The official Claude SDK (calls the API for you) |
| `python-dotenv` | Loads your API key from the `.env` file |
| `fastapi`, `uvicorn` | For the mini project (Lesson 10) |

> 💡 Every time you add a package later, add it to `requirements.txt`. It's the same habit as `package.json` in Node.

---

## 5. Get your API key

Follow **Steps 3–4** of [API_KEY_SETUP.md](../../API_KEY_SETUP.md):
1. Create a Claude Console account at **https://platform.claude.com**
2. Add a few dollars of credits (**Billing**)
3. Create a key at **https://platform.claude.com/settings/keys**
4. Copy it (it starts with `sk-ant-…` and is shown only once)

---

## 6. Store the key in `.env`

Create a file named `.env` in the `gnai_27` root:

```
ANTHROPIC_API_KEY=sk-ant-paste-your-key-here
```

Rules:
- No quotes, no spaces around `=`.
- **Never** share this file, paste it in chat, or put it in screenshots.

### How does the code find it?

```python
from dotenv import load_dotenv
load_dotenv()        # finds .env (it searches the script's folder, then parent folders) and loads it

import anthropic
client = anthropic.Anthropic()   # reads ANTHROPIC_API_KEY from the environment automatically
```

Because `load_dotenv()` searches parent folders, **one** `.env` in the root works for code in every phase folder. 🎉

---

## 7. Create `.gitignore`

Create `.gitignore` in the `gnai_27` root:

```
# secrets
.env

# python
.venv/
__pycache__/
*.pyc

# local databases (later phases)
chroma_data/
rag_db/
lc_db/
*.sqlite3
```

Even if you're not using git yet, create it now. One day you'll run `git init` and forget. 😉

---

## 8. Test everything ✅

Create `01-llm-fundamentals/code/test_key.py`:

```python
from dotenv import load_dotenv
load_dotenv()

import anthropic

client = anthropic.Anthropic()

# Test 1 (free): is the key accepted?
models = [m.id for m in client.models.list()]
print("✅ Test 1 passed: key works. Some models:", models[:3])

# Test 2 (costs a tiny fraction of a cent): do I have credits?
response = client.messages.create(
    model="claude-haiku-5-5",          # cheapest model, just for testing
    max_tokens=1024,
    messages=[{"role": "user", "content": "Say hi in 3 words."}],
)
answer = "".join(b.text for b in response.content if b.type == "text")
print("✅ Test 2 passed: credits work. Reply:", answer)
```

Run from the `gnai_27` root, with the venv active:

```powershell
python 01-llm-fundamentals/code/test_key.py
```

Expected output (something like):

```
✅ Test 1 passed: key works. Some models: ['claude-...', 'claude-...', 'claude-...']
✅ Test 2 passed: credits work. Reply: Hi there, friend!
```

---

## 9. Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `ModuleNotFoundError: No module named 'anthropic'` | venv not active, or packages not installed | Activate `.venv`, then run `pip install -r requirements.txt` |
| `Could not resolve authentication method` | Key not found | Check that `.env` is in the `gnai_27` root, the name is exactly `ANTHROPIC_API_KEY`, and `load_dotenv()` comes **before** `anthropic.Anthropic()` |
| `AuthenticationError` / 401 | Wrong or deleted key | Copy the key again, or create a new one |
| `Your credit balance is too low` | No credits | Console ➜ Billing ➜ add credits |
| `RateLimitError` / 429 | Too many requests | Wait a minute and try again |
| `running scripts is disabled` | PowerShell policy | See section 3 |
| `Python was not found; run without arguments to install from the Microsoft Store` | Windows has a fake `python` shortcut that opens the Store | Use `py` instead (e.g. `py -m venv .venv`). Once the venv is active, `python` works. Or turn off the shortcut: Settings ➜ Apps ➜ Advanced app settings ➜ App execution aliases ➜ switch off `python.exe` |
| `.env` doesn't seem to load | File saved as `.env.txt` by Windows | In VS Code's file explorer, make sure the name is exactly `.env` |

---

## 🧪 Exercises

1. Run `test_key.py` until both ✅ lines print.
2. Run `pip list` and find `anthropic`. Which version do you have? Write it in *My notes*.
3. Temporarily change your key in `.env` (add an `x` at the end) and run the test again. Read the error message, then fix the key. (Learning what errors look like helps a lot later!)
4. Setup done. Now start [Lesson 01](01-what-is-an-llm.md) and go in order, running every code example as you reach it.

---

## ✅ Lesson complete when

- [ ] `.venv` exists and activates
- [ ] `requirements.txt` exists and the packages are installed
- [ ] `.env` holds your key, and `.gitignore` lists `.env`
- [ ] `test_key.py` prints both ✅ lines
- [ ] You ran `pip list` and noted the `anthropic` version

---

## 📝 My notes

>
>
>

➡️ Next: [Lesson 01 — What is an LLM?](01-what-is-an-llm.md) (study order: 05 ➜ 01 ➜ 02 ➜ 03 ➜ 04 ➜ 06 …)
