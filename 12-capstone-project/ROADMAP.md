# Phase 12 — Capstone Project

> **Goal:** Build one complete, deployed, full-stack GenAI product that uses everything you learned.
> **Time:** 2–3 weeks
> **This is your portfolio piece.** It shows employers you can build GenAI apps end to end.

---

## Step 1 — Pick ONE idea

| Idea | Uses |
|------|------|
| **AI Knowledge Base for a team**: upload docs, chat with them, an agent creates tasks | RAG, agents, tools, MCP |
| **AI Job Assistant**: parse a resume, match it to jobs, write a cover letter, track applications | Structured output, RAG, workflows |
| **AI Customer Support Desk**: answers from docs, refunds need human approval, escalates to humans | RAG, LangGraph, human-in-the-loop |
| **AI Code Reviewer**: reviews GitHub PRs, comments, learns team rules | Tools, MCP (GitHub), agents |
| **Your own idea** from your work or domain | Best choice if you have one! |

---

## Step 2 — Required features (checklist)

Your project must include:

- [ ] **LLM calls with streaming** to a real frontend (Phase 01)
- [ ] **Structured output** with Pydantic somewhere (Phase 02)
- [ ] **Tool calling** with at least 2 real tools (Phase 03)
- [ ] **RAG** over real documents, with sources shown in the UI (Phases 04–06)
- [ ] **An agent or workflow** built with LangGraph, with at least one human-approval step (Phases 07–09)
- [ ] **An MCP server** exposing at least one of your tools (Phase 10)
- [ ] **Evals + tracing + cost logging** (Phase 11)
- [ ] **Auth + per-user data isolation**
- [ ] **Deployed** with a public URL + a README with an architecture diagram

---

## Step 3 — Build order (don't build everything at once)

1. **Week 1** — Backend skeleton (FastAPI, auth, DB), document upload, RAG working end to end with a basic UI.
2. **Week 2** — Tools + LangGraph agent + human approval + streaming UI.
3. **Week 3** — MCP server, evals, tracing, caching, Docker, deploy, README, demo video.

Ship a working version at the end of **each** week.

---

## Step 4 — Suggested folder structure

```
capstone/
├── backend/
│   ├── app/
│   │   ├── api/          # FastAPI routes
│   │   ├── llm/          # client wrapper, prompts/
│   │   ├── rag/          # loaders, chunking, retriever
│   │   ├── agents/       # LangGraph graphs
│   │   ├── tools/        # tool functions
│   │   └── db/           # models, pgvector
│   ├── mcp_server/
│   ├── evals/
│   └── workers/
├── frontend/
├── docker-compose.yml
└── README.md
```

---

## Step 5 — Present it

- 2-minute demo video
- README: problem ➜ architecture diagram ➜ tech choices (and **why**) ➜ eval results ➜ what you'd do next
- A short post or blog about what you learned. That's great for interviews.

---

## ✅ Done when

- [ ] All boxes in Step 2 are ticked
- [ ] A stranger can open the URL and use it
- [ ] You can explain every design decision in an interview

🎉 **Congratulations, you're a GenAI engineer.**

Next directions (optional, based on interest): multimodal (images, audio), fine-tuning, voice agents, local or open-source models, advanced multi-agent systems.
