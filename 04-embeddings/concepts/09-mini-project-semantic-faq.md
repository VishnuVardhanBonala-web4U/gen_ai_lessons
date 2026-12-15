# Lesson 09 — Mini Project: Semantic FAQ Search API 🏗️

> **Goal:** Build a real FastAPI service that searches FAQs **by meaning**, with scores, a "no good match" threshold and, optionally, a Claude-written answer (a first taste of RAG).
> **Type:** 🏗️ Project
> **Time:** 3–4 hours
> **Uses:** everything from Lessons 01–08 (and Phase 01 for the optional Claude part).

---

## 1. What you'll build

```
                        ┌──────────────────── FastAPI (main.py) ─────────────────────┐
                        │                                                            │
   App startup ────────►│ lifespan: load model ➜ load faqs.json ➜ embed questions     │
                        │           (once!)                                          │
                        │                                                            │
   GET /search?q=&k= ──►│ embed query ➜ compare with all FAQ vectors ➜ top-k          │
                        │             ➜ apply threshold ➜ JSON results                │
                        │                                                            │
   POST /ask ──────────►│ best FAQ (if good enough) ➜ Claude writes a friendly answer │──► Claude API
   (optional)           │                                                            │
   GET /health ────────►│ {"status": "ok", "faqs": 30, "model": "..."}               │
                        └────────────────────────────────────────────────────────────┘
```

**Features:**
- ✅ Model loaded and FAQs embedded **once**, at startup (FastAPI `lifespan`)
- ✅ `GET /search` with `q` and `k`, validated by FastAPI
- ✅ Scores in the response
- ✅ "No good match" threshold
- ✅ Pydantic response models (clean Swagger docs)
- ✅ Optional `POST /ask`: Claude answers using **only** the matched FAQ (RAG preview!)

---

## 2. Folder structure

```
04-embeddings/code/faq_app/
├── main.py        ← FastAPI app
└── faqs.json      ← 30 FAQs (question + answer)
```

---

## 3. Step 1: the data (`faqs.json`)

Create `faq_app/faqs.json`. These are 30 FAQs for an imaginary online shop "ShopKart". (Typing all of them is good practice, but you may also write your own FAQs about any topic you like.)

```json
[
  {"id": 1,  "question": "How can I get a refund?", "answer": "You can request a refund within 30 days of delivery from My Orders > Request Refund. Money reaches your account in 5-7 business days."},
  {"id": 2,  "question": "How do I reset my password?", "answer": "Click 'Forgot password' on the login page and follow the link we email you. The link is valid for 30 minutes."},
  {"id": 3,  "question": "What are your delivery times?", "answer": "Metro cities: 2-3 days. Other cities: 4-6 days. Remote areas: up to 10 days."},
  {"id": 4,  "question": "How do I change my email address?", "answer": "Go to Account > Profile > Edit email. We send a verification link to the new address."},
  {"id": 5,  "question": "Do you offer cash on delivery?", "answer": "Yes, cash on delivery is available for orders up to Rs 10,000 in most pin codes."},
  {"id": 6,  "question": "How can I track my order?", "answer": "Open My Orders and click 'Track'. You also get SMS updates at every step."},
  {"id": 7,  "question": "Can I cancel my order after placing it?", "answer": "Yes, you can cancel any time before the order is shipped from My Orders > Cancel."},
  {"id": 8,  "question": "Do you ship internationally?", "answer": "Not yet. We currently deliver only within India."},
  {"id": 9,  "question": "What payment methods do you accept?", "answer": "UPI, credit and debit cards, net banking, wallets and cash on delivery."},
  {"id": 10, "question": "My payment failed but money was deducted. What should I do?", "answer": "Don't worry. Failed payments are automatically refunded to your account within 3-5 business days."},
  {"id": 11, "question": "How do I return a product?", "answer": "Go to My Orders, choose the item and click 'Return'. A pickup is scheduled within 2 days."},
  {"id": 12, "question": "Is there a delivery charge?", "answer": "Delivery is free for orders above Rs 499. Below that, a Rs 40 delivery fee applies."},
  {"id": 13, "question": "How do I change my delivery address?", "answer": "You can change the address before shipping from My Orders > Change Address."},
  {"id": 14, "question": "Do you have a mobile app?", "answer": "Yes, the ShopKart app is available on Android and iOS."},
  {"id": 15, "question": "How do I contact customer support?", "answer": "Chat with us in the app, email support@shopkart.example, or call 1800-000-000 (9am-9pm)."},
  {"id": 16, "question": "Can I exchange a product for a different size?", "answer": "Yes, clothing and shoes can be exchanged for a different size within 15 days."},
  {"id": 17, "question": "How do I apply a coupon code?", "answer": "Enter the coupon in the 'Apply Coupon' box on the checkout page before paying."},
  {"id": 18, "question": "Why was my order cancelled automatically?", "answer": "Orders can be auto-cancelled if payment fails, the address is unserviceable or the item goes out of stock."},
  {"id": 19, "question": "Do you sell gift cards?", "answer": "Yes, digital gift cards from Rs 500 to Rs 10,000 are available in the Gift Cards section."},
  {"id": 20, "question": "How do I delete my account?", "answer": "Go to Account > Settings > Delete account. This is permanent and removes your order history."},
  {"id": 21, "question": "Is my card information safe?", "answer": "Yes. Payments are processed by certified payment partners and we never store your full card number."},
  {"id": 22, "question": "Can I order without creating an account?", "answer": "Yes, you can check out as a guest using your phone number."},
  {"id": 23, "question": "What should I do if I received a damaged item?", "answer": "Report it within 48 hours from My Orders > Report a problem, with a photo. We'll send a replacement or refund."},
  {"id": 24, "question": "Do you offer EMI options?", "answer": "Yes, no-cost EMI is available on many credit cards for orders above Rs 3,000."},
  {"id": 25, "question": "How do I unsubscribe from promotional emails?", "answer": "Click 'Unsubscribe' at the bottom of any promotional email, or change it in Account > Notifications."},
  {"id": 26, "question": "Can I schedule a delivery for a specific date?", "answer": "Scheduled delivery is available for large items like furniture and appliances at checkout."},
  {"id": 27, "question": "Do you have a loyalty or rewards program?", "answer": "Yes, ShopKart Coins: earn 1 coin per Rs 100 spent and use coins for discounts."},
  {"id": 28, "question": "How long is the warranty on electronics?", "answer": "Electronics carry the manufacturer's warranty, usually 1 year. Details are on each product page."},
  {"id": 29, "question": "Can I change the phone number on my account?", "answer": "Yes, from Account > Profile > Phone. You'll need to verify the new number with an OTP."},
  {"id": 30, "question": "Why is cash on delivery not available for my order?", "answer": "COD may be unavailable for high-value orders, some pin codes, or if previous COD orders were refused."}
]
```

---

## 4. Step 2: the search API (`main.py`)

```python
import json
from contextlib import asynccontextmanager
from pathlib import Path

import numpy as np
from fastapi import FastAPI, Query
from pydantic import BaseModel
from sentence_transformers import SentenceTransformer

# ---------- config ----------
BASE_DIR = Path(__file__).parent
MODEL_NAME = "all-MiniLM-L6-v2"
THRESHOLD = 0.45          # tune with your own tests (Lesson 06)

# Filled once at startup, then reused by every request
state: dict = {}


# ---------- startup / shutdown ----------
@asynccontextmanager
async def lifespan(app: FastAPI):
    print("⏳ Loading model and embedding FAQs...")
    model = SentenceTransformer(MODEL_NAME)
    faqs = json.loads((BASE_DIR / "faqs.json").read_text(encoding="utf-8"))
    questions = [faq["question"] for faq in faqs]
    vectors = model.encode(questions, normalize_embeddings=True, batch_size=64)

    state["model"] = model
    state["faqs"] = faqs
    state["vectors"] = vectors            # shape (30, 384)
    print(f"✅ Ready: {len(faqs)} FAQs embedded with {MODEL_NAME}")
    yield                                  # ← the app runs while we're "paused" here
    state.clear()                          # ← runs on shutdown


app = FastAPI(title="Semantic FAQ Search", lifespan=lifespan)


# ---------- response models ----------
class SearchResult(BaseModel):
    id: int
    question: str
    answer: str
    score: float

class SearchResponse(BaseModel):
    query: str
    results: list[SearchResult]
    message: str | None = None


# ---------- core search logic ----------
def semantic_search(query: str, k: int) -> list[SearchResult]:
    query_vector = state["model"].encode(query, normalize_embeddings=True)
    scores = state["vectors"] @ query_vector          # dot product = cosine (normalized!)
    top_indices = np.argsort(scores)[::-1][:k]          # highest scores first

    results = []
    for i in top_indices:
        score = float(scores[i])
        if score < THRESHOLD:
            continue
        faq = state["faqs"][i]
        results.append(SearchResult(id=faq["id"], question=faq["question"],
                                    answer=faq["answer"], score=round(score, 3)))
    return results


# ---------- routes ----------
@app.get("/health")
def health():
    return {"status": "ok", "faqs": len(state.get("faqs", [])), "model": MODEL_NAME}


@app.get("/search", response_model=SearchResponse)
def search(
    q: str = Query(min_length=2, max_length=500, description="The user's question"),
    k: int = Query(default=3, ge=1, le=10, description="How many results"),
):
    results = semantic_search(q, k)
    message = None if results else "No good match found. Try asking differently or contact support."
    return SearchResponse(query=q, results=results, message=message)
```

### What's new here

| Part | Why |
|------|-----|
| `lifespan` | Runs **once** at startup: load model + embed FAQs. Never do this per request! |
| `yield` in `lifespan` | Code before `yield` = startup, code after `yield` = shutdown |
| `state` dict | Holds the model and vectors so every request can reuse them |
| `normalize_embeddings=True` | So we can use a fast dot product (`@`) instead of cosine (Lesson 04) |
| `state["vectors"] @ query_vector` | Matrix × vector = all 30 scores in one line |
| `np.argsort(scores)[::-1][:k]` | Top-k positions, highest first (Lesson 06) |
| `Query(min_length=2, ...)` | FastAPI validates the input. Bad values get a 422 automatically |
| `def search(...)` (not `async def`) | `model.encode` is **CPU-heavy**. FastAPI runs normal `def` routes in a thread pool, so one slow encode doesn't freeze the whole server |
| `response_model=SearchResponse` | Clean, documented JSON in Swagger |

---

## 5. Run it 🚀

From the `gnai_27` root (venv active):

```powershell
cd 04-embeddings/code/faq_app
uvicorn main:app --reload
```

Watch the terminal: you'll see `⏳ Loading…` and then `✅ Ready: 30 FAQs embedded…`.

Open **http://127.0.0.1:8000/docs** and try `GET /search`:

| Try `q` = | Expected best match |
|-----------|--------------------|
| `I want my money back` | How can I get a refund? |
| `I forgot my login` | How do I reset my password? |
| `when will my parcel arrive` | What are your delivery times? |
| `money cut but order not placed` | My payment failed but money was deducted… |
| `can I pay in installments` | Do you offer EMI options? |
| `what is the capital of France` | No good match ✅ |

Or from PowerShell:

```powershell
curl.exe "http://127.0.0.1:8000/search?q=I%20want%20my%20money%20back&k=3"
```

---

## 6. Step 3 (optional): `POST /ask` with Claude 🤖 (RAG preview)

Search returns the FAQ, but users prefer a **friendly, direct answer**. Let's have Claude write it **using only the FAQ we found**.

This is a tiny version of **RAG** (Phase 06):
**R**etrieve (semantic search) ➜ **A**ugment (put the FAQ in the prompt) ➜ **G**enerate (Claude answers).

Add to the **top** of `main.py`:

```python
from dotenv import load_dotenv
load_dotenv()                     # loads ANTHROPIC_API_KEY from the gnai_27/.env file

import anthropic
claude = anthropic.Anthropic()
```

Add at the **bottom** of `main.py`:

```python
class AskRequest(BaseModel):
    question: str

class AskResponse(BaseModel):
    question: str
    answer: str
    source: SearchResult | None = None


@app.post("/ask", response_model=AskResponse)
def ask(req: AskRequest):
    results = semantic_search(req.question, k=1)
    if not results:
        return AskResponse(
            question=req.question,
            answer="Sorry, I couldn't find anything about that. Please contact support.",
        )

    best = results[0]
    prompt = f"""Answer the customer's question using ONLY the FAQ below.
If the FAQ does not answer the question, say you're not sure and suggest contacting support.
Be friendly and keep it under 60 words.

<faq>
Q: {best.question}
A: {best.answer}
</faq>

<customer_question>{req.question}</customer_question>"""

    response = claude.messages.create(
        model="claude-opus-5-5",
        max_tokens=1024,
        messages=[{"role": "user", "content": prompt}],
    )
    answer = "".join(b.text for b in response.content if b.type == "text")
    return AskResponse(question=req.question, answer=answer, source=best)
```

Test in Swagger with:

```json
{ "question": "money got deducted but my order didn't go through, help!" }
```

👀 You get a friendly answer **and** the `source` FAQ it came from. That's the core of every "chat with your docs" product. 🔥

> 🔐 Notice: the FAQ text goes inside `<faq>` tags, and the user's text inside `<customer_question>` tags. Keeping data and instructions separate is a good habit (prompt security, Phase 02).

---

## 7. How the pieces connect (read slowly)

```
STARTUP
1. uvicorn starts the app              ➜ lifespan runs
2. Model loads (from the cache)        ➜ faqs.json is read
3. 30 questions ➜ 30 vectors           ➜ kept in memory (state)

EVERY /search REQUEST
4. FastAPI validates q and k           ➜ 422 if bad
5. Query ➜ 1 vector (same model!)      ➜ dot product with 30 vectors
6. Sort ➜ top k ➜ drop scores below threshold
7. Return JSON (or "no good match")

EVERY /ask REQUEST (optional)
8. Best FAQ from search                ➜ put it in the prompt
9. Claude writes the answer            ➜ return answer + source
```

---

## 8. Bonus challenges (do as many as you like)

| # | Challenge | Skills |
|---|-----------|--------|
| 1 | **Cache vectors** with `embed_with_cache` from Lesson 08, so startup is instant | Caching |
| 2 | **Embed question + answer** together, and compare the results with questions only | Retrieval quality |
| 3 | **Multilingual**: switch to `paraphrase-multilingual-MiniLM-L12-v2` and test Hindi/Telugu/Hinglish queries | Model choice |
| 4 | **Eval script**: a `tests.json` with 15 queries + the expected FAQ id. Print "correct: X/15" | Evals (Phase 11 preview) |
| 5 | **Hybrid**: if the query contains a number like an order ID, also do a keyword match | Hybrid search idea |
| 6 | **Admin endpoint**: `POST /faqs` to add an FAQ, embedding only the new one and appending it to the vectors | Incremental indexing |
| 7 | **Similar FAQs**: `GET /faqs/{id}/similar` returns the 3 most similar FAQs | Recommendations (Lesson 08) |
| 8 | **Frontend**: a simple search box that shows results as you type (debounce 300 ms!) | Your full-stack skills |

---

## 9. Common problems

| Problem | Fix |
|---------|-----|
| Startup is slow | Normal the first time (model download). Later it loads from the cache. Bonus 1 makes embedding instant too. |
| `FileNotFoundError: faqs.json` | `faqs.json` must be in the **same folder** as `main.py`. We use `BASE_DIR`, so it works from any working directory. |
| `json.decoder.JSONDecodeError` | A typo in `faqs.json`: a missing comma, or a trailing comma after the last item |
| Every query returns "no good match" | Your threshold is too high. Print the scores and re-tune it (Lesson 06) |
| Wrong FAQ wins | Make FAQ questions clearer, try embedding question + answer (bonus 2), or try a better model |
| `/ask` fails with an auth error | `.env` with `ANTHROPIC_API_KEY` must be in the `gnai_27` root (Phase 01, Lesson 05) |
| Server freezes under load | Make sure `search` is `def`, not `async def` (CPU-heavy encode) |

---

## ✅ Project complete when

- [ ] `faqs.json` has at least 30 FAQs
- [ ] The model loads and FAQs are embedded **once** at startup
- [ ] `GET /search` returns top-k results with scores
- [ ] Unrelated questions return the "no good match" message
- [ ] All 6 test queries in section 5 give the expected result
- [ ] (Optional) `POST /ask` returns a Claude answer with its source FAQ
- [ ] You did at least **2 bonus challenges**
- [ ] You can explain the 9 steps in section 7 without looking

---

## 🎓 Phase 04 complete!

You now understand embeddings, similarity, semantic search, model choice and practical patterns, and you've built a real semantic search API. 🎉

You also found the limits:
- Brute-force search over a Python list doesn't scale to millions of documents.
- Long documents get cut off, so they need chunking.

**Phase 05 (vector databases)** solves the first one. **Phase 06 (RAG)** solves the second.

**Go back and:**
1. Tick all the lessons in [README.md](README.md)
2. Tick Phase 04 in the root [ROADMAP.md](../../ROADMAP.md)

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 08](08-practical-patterns.md) · ➡️ Next phase: [Phase 05 — Vector Databases](../../05-vector-databases/ROADMAP.md)
