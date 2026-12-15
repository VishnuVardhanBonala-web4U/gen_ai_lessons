# GenAI Roadmap — Full-Stack Dev ➜ GenAI Engineer

> **Who this is for:** You already build full-stack apps (Python + FastAPI). You are new to GenAI.
> **Goal:** Build real GenAI apps (chatbots, RAG, agents, MCP servers) and ship them like any other backend.
> **Rule for every phase:** *Understand the concept ➜ build it by hand ➜ then use a framework.*

This file only lists **what** we learn and in **which order**.
The **how** (steps, code, mini-projects) lives inside each phase folder.

---

## Your roadmap: was it correct?

Your list was a good start. The topics are the right ones. I changed **4 things**:

| # | Change | Why |
|---|--------|-----|
| 1 | ➕ Added **Prompt Engineering & Structured Output** (Phase 2) | Every later phase depends on it. Getting clean JSON back from an LLM is how it plugs into your backend. |
| 2 | 🔀 Moved **AI Agents** *before* LangChain/LangGraph | An agent is just "LLM + tools + a loop". Build that loop yourself first. Then LangGraph makes sense instead of feeling like magic. |
| 3 | ➕ Added **Production GenAI** (Phase 11) | Evals, tracing, cost, security and deployment. This is the gap between a demo and a real product, and where your full-stack skills matter most. |
| 4 | ➕ Added **Capstone Project** (Phase 12) | One full-stack GenAI app that uses everything. This is your portfolio piece. |

What I left **out** on purpose (learn later, only if needed): fine-tuning, training models, deep ML math.
As an app developer, you will rarely need them.

---

## Before you start

👉 **Set up your API key first:** [API_KEY_SETUP.md](API_KEY_SETUP.md). It covers which provider to use, how to get the key, the cost, and how to test it.

---

## The Phases

```
 FOUNDATION            KNOWLEDGE (RAG)           ACTION (AGENTS)            SHIP IT
┌────────────┐      ┌────────────────┐       ┌──────────────────┐      ┌──────────────┐
│ 01 LLM     │      │ 04 Embeddings  │       │ 07 AI Agents     │      │ 11 Production│
│ 02 Prompts │ ───► │ 05 Vector DBs  │ ───►  │ 08 LangChain     │ ───► │ 12 Capstone  │
│ 03 Tools   │      │ 06 RAG         │       │ 09 LangGraph     │      │              │
└────────────┘      └────────────────┘       │ 10 MCP           │      └──────────────┘
                                             └──────────────────┘
```

| Phase | Folder | What you learn (one line) | You build | Time* |
|------|--------|---------------------------|-----------|-------|
| 01 | [01-llm-fundamentals](01-llm-fundamentals/ROADMAP.md) | What an LLM is, tokens, context, calling an LLM API, streaming | A FastAPI chat endpoint with streaming | 1 week |
| 02 | [02-prompt-engineering-and-structured-output](02-prompt-engineering-and-structured-output/ROADMAP.md) | Writing good prompts, getting reliable JSON with Pydantic | A "resume ➜ JSON" extractor API | 1 week |
| 03 | [03-tool-calling](03-tool-calling/ROADMAP.md) | Letting the LLM call your Python functions | A weather + calculator assistant | 1 week |
| 04 | [04-embeddings](04-embeddings/ROADMAP.md) | Turning text into numbers that capture meaning | Semantic search over FAQs | 4–5 days |
| 05 | [05-vector-databases](05-vector-databases/ROADMAP.md) | Storing and searching embeddings fast (Chroma, pgvector) | A searchable notes store | 4–5 days |
| 06 | [06-rag](06-rag/ROADMAP.md) | Making the LLM answer from **your** documents | "Chat with your PDFs" API | 2 weeks |
| 07 | [07-ai-agents](07-ai-agents/ROADMAP.md) | The agent loop, memory, planning, built from scratch | A research agent in plain Python | 1–2 weeks |
| 08 | [08-langchain](08-langchain/ROADMAP.md) | The framework: chains, retrievers, tools | Rebuild your RAG in LangChain | 1 week |
| 09 | [09-langgraph](09-langgraph/ROADMAP.md) | Agents as graphs: state, branching, human approval, multi-agent | A support agent with human approval | 2 weeks |
| 10 | [10-mcp](10-mcp/ROADMAP.md) | The standard way to plug tools into any AI app | Your own MCP server | 1 week |
| 11 | [11-production-genai](11-production-genai/ROADMAP.md) | Evals, tracing, cost, security, deployment | Add evals + tracing to your RAG app | 1–2 weeks |
| 12 | [12-capstone-project](12-capstone-project/ROADMAP.md) | Put it all together | A full-stack GenAI product | 2–3 weeks |

\* At 1–2 hours a day. Go faster or slower as needed; finishing matters more than speed.

---

## How to study each phase

1. Open the phase folder and read its `ROADMAP.md` (short overview), then study the detailed lessons in its `concepts/` folder.
2. Do the steps **in order**. Each step is small.
3. Type the code yourself. Don't copy-paste.
4. Finish the **mini project** at the end before you move on.
5. Put your code in the same folder (e.g. `01-llm-fundamentals/code/`).
6. Tick the box below.

---

## Progress tracker

- [x] 01 — LLM Fundamentals
- [ ] 02 — Prompt Engineering & Structured Output
- [ ] 03 — Tool Calling
- [ ] 04 — Embeddings
- [ ] 05 — Vector Databases
- [ ] 06 — RAG
- [ ] 07 — AI Agents (from scratch)
- [ ] 08 — LangChain
- [ ] 09 — LangGraph
- [ ] 10 — MCP
- [ ] 11 — Production GenAI
- [ ] 12 — Capstone Project

---

## Tools you'll use

| Need | Tool |
|------|------|
| Language / API | Python 3.11+, FastAPI (you know these) |
| LLM | Claude API (`anthropic` Python SDK). The concepts carry over to any provider. |
| Embeddings | `sentence-transformers` (free, runs locally) |
| Vector DB | ChromaDB (learning) ➜ pgvector on Postgres (production) |
| Frameworks | LangChain, LangGraph |
| Tool standard | MCP (Model Context Protocol) |
| Frontend | Whatever you already use (React, Next.js, …) |
