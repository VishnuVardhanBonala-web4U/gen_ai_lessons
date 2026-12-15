# Phase 07 — AI Agents (from scratch)

> **Goal:** Understand and build an agent in **plain Python** before using any framework.
> **Time:** 1–2 weeks
> **Why before LangChain/LangGraph?** Those frameworks are tools for building agents. Once you've built one by hand, they'll be easy to understand.

---

## Step 1 — What is an agent? (concept)

```
Chatbot   = LLM answers once.
Workflow  = YOUR code decides the steps:      step1 ➜ step2 ➜ step3
Agent     = the LLM decides the steps:        think ➜ act (tool) ➜ observe ➜ repeat until done
```

**Agent = LLM + Tools + Loop + Memory**

You actually built a mini agent in Phase 03 (the tool loop). Now we make it smarter.

**Analogy:** a workflow is a fixed recipe. An agent is a chef who looks at what's in the fridge and decides what to do next.

---

## Step 2 — When to use (and NOT use) an agent (concept) ⭐

Agents are slower, cost more and are less predictable. Use one only when:

| Question | If "no" ➜ use a workflow instead |
|----------|----------------------------------|
| Are the steps hard to know in advance? | |
| Is the task valuable enough to justify the cost? | |
| Can the LLM actually do this kind of task well? | |
| Can mistakes be caught and undone? | |

Most production "AI features" are **workflows** (fixed steps + LLM calls). Use agents when you need flexibility.

---

## Step 3 — Workflow patterns first (concept + practice)

Learn these simple patterns. They solve most problems:

| Pattern | Idea | Example |
|---------|------|---------|
| **Prompt chaining** | Output of step 1 ➜ input of step 2 | Outline ➜ draft ➜ polish |
| **Routing** | Classify, then send to the right handler | Ticket ➜ billing / tech / sales |
| **Parallelization** | Run several LLM calls at once, then combine | Review code for security + style + bugs |
| **Orchestrator–workers** | One LLM plans, others do the parts | Split a research task |
| **Evaluator–optimizer** | One LLM writes, another critiques, loop | Write ➜ review ➜ fix |

🧪 **Practice:** build "routing" with plain Python: `classify()` returns a category, then `if/elif` calls the right prompt.

---

## Step 4 — The agent loop (practical) ⭐

```python
import anthropic, json
client = anthropic.Anthropic()

SYSTEM = """You are a research assistant.
Use the tools to find information. Think about what you still need before each step.
When you have enough information, give a final answer with sources."""

def run_agent(goal: str, tools: list, tool_funcs: dict, max_steps: int = 10) -> str:
    messages = [{"role": "user", "content": goal}]

    for step in range(max_steps):                    # safety limit!
        response = client.messages.create(
            model="claude-opus-5-5", max_tokens=8000,
            system=SYSTEM, tools=tools, messages=messages,
        )
        messages.append({"role": "assistant", "content": response.content})

        if response.stop_reason != "tool_use":      # agent says it's done
            return "".join(b.text for b in response.content if b.type == "text")

        results = []
        for block in response.content:
            if block.type == "tool_use":
                print(f"🔧 step {step}: {block.name}({json.dumps(block.input)})")   # log it!
                output = tool_funcs[block.name](**block.input)
                results.append({"type": "tool_result", "tool_use_id": block.id, "content": str(output)})
        messages.append({"role": "user", "content": results})

    return "Stopped: too many steps."
```

Same loop as Phase 03, plus: a **system prompt with a goal**, a **step limit**, and **logging**.

---

## Step 5 — Memory (concept + practice)

| Type | What it is | How to build it |
|------|-----------|-----------------|
| **Short-term** | The current conversation | The `messages` list |
| **Long-term** | Facts across sessions ("user prefers Python") | Save to a DB / vector DB, load at start |
| **Working notes** | Agent's scratchpad for long tasks | A `save_note` / `read_notes` tool |

🧪 **Practice:** give your agent `remember(fact)` and `recall(query)` tools backed by ChromaDB (Phase 05).

---

## Step 6 — Planning & reflection (concept + practice)

- **ReAct** (Reason + Act): think ➜ call a tool ➜ look at the result ➜ think again. Your loop already does this.
- **Plan-then-execute**: first ask for a numbered plan, then run each step.
- **Reflection**: after the answer, ask "check your answer for mistakes" and let it fix them.

---

## Step 7 — Agent safety & control (concept) ⭐

| Risk | Control |
|------|---------|
| Infinite loops / runaway cost | `max_steps`, token budget, timeouts |
| Dangerous actions (delete, pay, email) | **Human approval** before running them |
| Prompt injection from web pages or docs | Treat tool results as data, limit tool permissions |
| Hard to debug | Log every step (tool name, input, output) |

---

## Step 8 — Multi-agent (concept, preview)

Several specialised agents working together (researcher ➜ writer ➜ reviewer).
Only use this when a single agent struggles. We'll build it with LangGraph in Phase 09.

---

## 🏗️ Mini Project — Research Agent (no frameworks)

Tools:
1. `web_search(query)` — use any search API, or fake it with a local JSON file at first.
2. `read_url(url)` — fetch a page and return its text (trimmed).
3. `save_note(text)` / `read_notes()`.

Goal: *"Compare FastAPI vs Django for a startup and write a 1-page recommendation with sources."*
Print every step so you can **watch** the agent think and act.

---

## ✅ Done when you can

- [ ] Explain the difference between chatbot, workflow and agent
- [ ] Decide when **not** to use an agent
- [ ] Build an agent loop with tools, memory and a step limit
- [ ] Name 3 agent risks and how to control them

➡️ Next: [Phase 08 — LangChain](../08-langchain/ROADMAP.md)
