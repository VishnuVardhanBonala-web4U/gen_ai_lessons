# Phase 10 — MCP (Model Context Protocol)

> **Goal:** Build tools **once** and plug them into **any** AI app (Claude Desktop, Claude Code, IDEs, your own agents).
> **Time:** ~1 week
> **One-line definition:** MCP is the **USB-C port for AI tools**: one standard plug for everything.

---

## Step 1 — The problem MCP solves (concept)

In Phase 03 you wrote tools **inside** your app. Now imagine:
- 5 AI apps × 10 tools = 50 custom integrations 😩

With MCP:
- Write the tool once as an **MCP server** ➜ any **MCP client** can use it ✅

**Full-stack analogy:** MCP is to AI tools what **REST/OpenAPI** is to web services, a shared contract.

---

## Step 2 — The architecture (concept) ⭐

```
┌───────────────── HOST (the AI app: Claude Desktop, IDE, your agent) ─────────────────┐
│   MCP Client  ◄──────────── MCP protocol (JSON-RPC) ────────────►  MCP Server         │
└──────────────────────────────────────────────────────────────────────────────────────┘
                                                                        │
                                                          your DB / API / files / GitHub
```

| Part | Role |
|------|------|
| **Host** | The app the user talks to |
| **Client** | Lives inside the host, talks to one server |
| **Server** | Your program that offers capabilities |

---

## Step 3 — What a server can offer (concept)

| Primitive | What it is | Example |
|-----------|-----------|---------|
| **Tools** | Functions the model can **call** | `create_ticket`, `query_db` |
| **Resources** | Data the app can **read** | files, DB rows, docs |
| **Prompts** | Reusable prompt templates | "review this PR" |

Tools are the most used. Start with them.

---

## Step 4 — Transports (concept)

| Transport | How | Use for |
|-----------|-----|---------|
| **stdio** | The host starts your server as a local process | Local tools (Claude Desktop, IDEs) |
| **Streamable HTTP** | Your server runs as a web service | Remote/shared servers, deploy like any API |

Since you know FastAPI, the HTTP transport will feel familiar.

---

## Step 5 — Build your first MCP server (practical) ⭐

```bash
pip install "mcp[cli]"
```

`notes_server.py`

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("notes")

NOTES: list[str] = []

@mcp.tool()
def add_note(text: str) -> str:
    """Save a note for the user."""
    NOTES.append(text)
    return f"Saved. You have {len(NOTES)} notes."

@mcp.tool()
def list_notes() -> list[str]:
    """Return all saved notes."""
    return NOTES

@mcp.resource("notes://all")
def all_notes() -> str:
    """All notes as plain text."""
    return "\n".join(NOTES)

if __name__ == "__main__":
    mcp.run()          # stdio by default
```

Notice: it looks just like FastAPI. Decorators, type hints and docstrings become the tool schema automatically.

---

## Step 6 — Test it (practical)

1. **MCP Inspector** (a visual tester, like Postman for MCP):
   ```bash
   mcp dev notes_server.py
   ```
2. **Connect it to a real host**, e.g. Claude Desktop or Claude Code. Add your server to the host's MCP config, then ask *"add a note: buy milk"*.

---

## Step 7 — Use MCP from your own agent (concept + practice)

Your Python agent can be an MCP **client** too:
- connect to the server ➜ list its tools ➜ pass them to the LLM ➜ when the LLM calls one, forward the call to the server.
- The `mcp` package has a client (`ClientSession`), and LangChain/LangGraph have MCP adapters (`langchain-mcp-adapters`).
- The Anthropic SDK also has helpers to convert MCP tools for Claude.

This is how you reuse public MCP servers (GitHub, Slack, Postgres, filesystem…) in your agents without writing integrations.

---

## Step 8 — Security (concept) ⭐

| Risk | Defense |
|------|---------|
| Tool does something destructive | Read-only by default, require confirmation for writes |
| Untrusted third-party servers | Only install servers you trust, and read their code |
| Secrets leaking | Keep credentials in env vars on the server side, never in prompts |
| Remote servers | Use auth (OAuth), HTTPS, and per-user permissions |
| Prompt injection via tool output | Treat tool results as data, not instructions |

---

## 🏗️ Mini Project — "My Dev Tools" MCP Server

Build an MCP server with:
1. `search_docs(query)` — uses your Phase 06 RAG index.
2. `list_tasks()` / `create_task(title)` — backed by SQLite or Postgres.
3. A resource exposing your project README.
4. Test with MCP Inspector, then connect to Claude Desktop or Claude Code.
5. Bonus: run it over Streamable HTTP and deploy it.

---

## ✅ Done when you can

- [ ] Explain host vs client vs server
- [ ] Explain tools vs resources vs prompts
- [ ] Build an MCP server and test it in the Inspector
- [ ] Connect it to a real AI app
- [ ] List 3 MCP security risks

➡️ Next: [Phase 11 — Production GenAI](../11-production-genai/ROADMAP.md)
