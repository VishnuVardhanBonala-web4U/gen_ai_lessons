# Phase 09 — LangGraph

> **Goal:** Build reliable, controllable agents as **graphs**: state, branching, loops, human approval, multi-agent.
> **Time:** ~2 weeks
> **Why after Phase 07?** LangGraph is your Phase 07 agent loop drawn as a flowchart, plus saving, pausing and resuming.

> ⚠️ LangGraph changes fast. If an import fails, check the official docs (langchain-ai.github.io/langgraph).

---

## Step 1 — Why LangGraph? (concept)

Your hand-written agent loop works, but in production you need:
- 💾 **Persistence**: resume a conversation or task after a crash or restart
- ✋ **Human-in-the-loop**: pause, wait for approval, then continue
- 🔀 **Control**: "after step A, always do B; if X, go to C"
- 👥 **Multi-agent**: several agents passing work between them
- 🔍 **Visibility**: see exactly which step ran

LangGraph gives you all of this.

**Analogy:** it's a **state machine** (like Redux or XState) where some states call an LLM.

---

## Step 2 — Core concepts (concept) ⭐

| Concept | Meaning | Full-stack analogy |
|---------|---------|--------------------|
| **State** | Shared data passed through the graph | Redux store / request context |
| **Node** | A Python function: takes state, returns updates | A route handler / middleware |
| **Edge** | Which node runs next | Routing |
| **Conditional edge** | Choose the next node based on state | `if/else` routing |
| **Checkpointer** | Saves state after every step | DB session persistence |
| **Thread** | One saved conversation or run | A session ID |

---

## Step 3 — First graph, no LLM (practical)

```bash
pip install langgraph langchain-anthropic
```

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END

class State(TypedDict):
    text: str
    word_count: int

def clean(state: State):
    return {"text": state["text"].strip().lower()}

def count(state: State):
    return {"word_count": len(state["text"].split())}

graph = StateGraph(State)
graph.add_node("clean", clean)
graph.add_node("count", count)
graph.add_edge(START, "clean")
graph.add_edge("clean", "count")
graph.add_edge("count", END)

app = graph.compile()
print(app.invoke({"text": "  Hello LangGraph World  "}))
```

First understand how state flows. Then add LLMs.

---

## Step 4 — Conditional routing with an LLM (practical)

```python
from langchain_anthropic import ChatAnthropic
llm = ChatAnthropic(model="claude-opus-5-5", max_tokens=1024)

class TicketState(TypedDict):
    message: str
    category: str
    reply: str

def classify(state):
    cat = llm.invoke(f"Reply with one word, billing or tech: {state['message']}").content.strip().lower()
    return {"category": cat}

def billing(state):
    return {"reply": llm.invoke(f"As billing support, reply to: {state['message']}").content}

def tech(state):
    return {"reply": llm.invoke(f"As tech support, reply to: {state['message']}").content}

g = StateGraph(TicketState)
g.add_node("classify", classify)
g.add_node("billing", billing)
g.add_node("tech", tech)
g.add_edge(START, "classify")
g.add_conditional_edges("classify", lambda s: "billing" if "billing" in s["category"] else "tech")
g.add_edge("billing", END)
g.add_edge("tech", END)

app = g.compile()
print(app.invoke({"message": "I was charged twice"})["reply"])
```

---

## Step 5 — Agent as a graph (practical) ⭐

Your Phase 07 loop as a graph:

```
START ➜ [llm] ──has tool calls?──yes──➜ [tools] ──┐
          ▲                                       │
          └───────────────────────────────────────┘
          └──no──➜ END
```

Build it with:
- an `llm` node that calls `llm.bind_tools(tools)`
- a `tools` node (LangGraph has a prebuilt `ToolNode`)
- a conditional edge: tool calls ➜ `tools`, otherwise ➜ `END`
- an edge `tools` ➜ `llm` (the loop)

Use `MessagesState` (built-in state with a `messages` list) to keep it simple.

---

## Step 6 — Memory & persistence (practical)

```python
from langgraph.checkpoint.memory import MemorySaver

app = graph.compile(checkpointer=MemorySaver())
config = {"configurable": {"thread_id": "user-42"}}

app.invoke({"messages": [("user", "Hi, I'm Ravi")]}, config)
app.invoke({"messages": [("user", "What's my name?")]}, config)   # remembers!
```

In production, swap `MemorySaver` for a Postgres or SQLite checkpointer.

---

## Step 7 — Human-in-the-loop (practical) ⭐

Pause before risky actions (refunds, emails, deletes):

- Compile with `interrupt_before=["tools"]` (or use `interrupt()` inside a node).
- The graph **stops** and saves its state.
- Your API shows "Approve refund of ₹2,000?" to a human.
- On approve ➜ resume the same `thread_id`. On reject ➜ update the state and continue.

This maps neatly onto a full-stack flow: `POST /run` ➜ `pending_approval` ➜ `POST /approve/{thread_id}`.

---

## Step 8 — Multi-agent (concept + practice)

Common patterns:
- **Supervisor**: one boss agent routes work to worker agents (researcher, coder, writer).
- **Sequential handoff**: agent A ➜ agent B ➜ agent C.
- **Subgraphs**: each agent is its own graph, used as a node in a bigger graph.

Start with the supervisor pattern and two workers. Add more only if needed.

---

## Step 9 — Streaming & debugging (concept)

- `app.stream(...)` gives you updates **per node**, so you can show "Searching… Writing…" in the UI.
- Draw your graph: `app.get_graph().draw_mermaid()`.
- Use **LangSmith** (or any tracing tool) to see every step. More in Phase 11.

---

## 🏗️ Mini Project — Customer Support Agent

Graph:
1. `classify` ➜ billing / tech / general
2. `rag_answer` for policy questions (reuse Phase 06)
3. `refund_tool` ➜ **requires human approval**
4. Persistent memory per customer (`thread_id = customer_id`)
5. FastAPI endpoints: `POST /chat`, `GET /pending`, `POST /approve/{thread_id}`
6. Stream node progress to the frontend

---

## ✅ Done when you can

- [ ] Explain state, node, edge and checkpointer
- [ ] Build a graph with conditional routing
- [ ] Build a tool-calling agent as a graph
- [ ] Add persistence and human approval
- [ ] Sketch a supervisor multi-agent design

➡️ Next: [Phase 10 — MCP](../10-mcp/ROADMAP.md)
