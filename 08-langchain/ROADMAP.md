# Phase 08 — LangChain

> **Goal:** Use a framework to build what you already built by hand, faster and with less code.
> **Time:** ~1 week
> **Mindset:** you're not learning new concepts. You're learning **LangChain's names** for things you already know.

> ⚠️ LangChain changes fast. If an import fails, check the official docs (python.langchain.com) for the current version.

---

## Step 1 — What is LangChain? (concept)

A Python framework with ready-made building blocks for LLM apps:
- One interface for **many LLM providers** (swap Claude ⇄ others with one line)
- Prompt templates, output parsers, document loaders, text splitters
- Retrievers + vector store integrations (Chroma, pgvector, …)
- Tools and agents

**Analogy:** what FastAPI is to raw HTTP handling, LangChain is to raw LLM API calls.

---

## Step 2 — Map what you know ➜ LangChain (concept) ⭐

| You built (Phases 01–07) | LangChain name |
|--------------------------|----------------|
| `client.messages.create(...)` | `ChatAnthropic(...).invoke()` |
| Prompt string with `.format()` | `ChatPromptTemplate` |
| Pydantic structured output | `.with_structured_output(Model)` |
| `pypdf` loader | `PyPDFLoader` (document loaders) |
| `chunk_text()` | `RecursiveCharacterTextSplitter` |
| Chroma + embeddings | `Chroma` vector store + `HuggingFaceEmbeddings` |
| `collection.query()` | `retriever.invoke()` |
| Tool dict + JSON schema | `@tool` decorator |
| Your agent loop | `create_agent(...)` (and LangGraph, Phase 09) |

---

## Step 3 — Setup + first call (practical)

```bash
pip install langchain langchain-anthropic langchain-community langchain-chroma langchain-huggingface pypdf
```

```python
from langchain_anthropic import ChatAnthropic

llm = ChatAnthropic(model="claude-opus-5-5", max_tokens=2048)
print(llm.invoke("What is LangChain in one sentence?").content)
```

---

## Step 4 — Prompt templates + chains (LCEL) (practical)

LCEL = LangChain Expression Language. You connect pieces with `|`, like a Unix pipe.

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

prompt = ChatPromptTemplate.from_messages([
    ("system", "You explain tech to {audience}."),
    ("user", "Explain {topic} in 3 bullets."),
])

chain = prompt | llm | StrOutputParser()

print(chain.invoke({"audience": "beginners", "topic": "Docker"}))

for piece in chain.stream({"audience": "kids", "topic": "the internet"}):   # streaming for free
    print(piece, end="")
```

---

## Step 5 — Structured output (practical)

```python
from pydantic import BaseModel

class Ticket(BaseModel):
    category: str
    priority: str
    summary: str

classifier = llm.with_structured_output(Ticket)
print(classifier.invoke("My card was charged twice and I need it fixed today!"))
```

---

## Step 6 — RAG in LangChain (practical) ⭐

Rebuild your Phase 06 project:

```python
from langchain_community.document_loaders import PyPDFLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_huggingface import HuggingFaceEmbeddings
from langchain_chroma import Chroma

# Indexing
docs = PyPDFLoader("policy.pdf").load()
chunks = RecursiveCharacterTextSplitter(chunk_size=800, chunk_overlap=150).split_documents(docs)
embeddings = HuggingFaceEmbeddings(model_name="all-MiniLM-L6-v2")
store = Chroma.from_documents(chunks, embeddings, persist_directory="./lc_db")
retriever = store.as_retriever(search_kwargs={"k": 4})

# Querying
rag_prompt = ChatPromptTemplate.from_template(
    "Answer only from the context. If unsure, say you don't know.\n\n"
    "<context>{context}</context>\n\nQuestion: {question}"
)

def format_docs(docs):
    return "\n\n".join(d.page_content for d in docs)

question = "What is the refund policy?"
context = format_docs(retriever.invoke(question))
answer = (rag_prompt | llm | StrOutputParser()).invoke({"context": context, "question": question})
print(answer)
```

🧪 **Compare:** count the lines against your hand-built version. What did LangChain hide from you?

---

## Step 7 — Tools & a simple agent (practical)

```python
from langchain_core.tools import tool

@tool
def get_weather(city: str) -> str:
    """Get the current weather for a city."""
    return f"31°C and sunny in {city}"

llm_with_tools = llm.bind_tools([get_weather])
msg = llm_with_tools.invoke("Weather in Pune?")
print(msg.tool_calls)     # same tool_use idea as Phase 03
```

For full agents, LangChain's `create_agent` runs the loop for you. Under the hood it's built on **LangGraph**, which is the next phase.

---

## Step 8 — When to use LangChain (and when not) (concept)

| Use it ✅ | Skip it ❌ |
|----------|-----------|
| Quickly trying different LLMs / vector DBs | Very simple apps (1–2 LLM calls) |
| Lots of document loaders needed | You need full control and minimal dependencies |
| Team already uses it | Debugging the abstractions costs more time than it saves |

Many production teams mix them: plain SDK calls for the core logic, LangChain for loaders and splitters. That's fine.

---

## 🏗️ Mini Project — RAG v2 with LangChain

1. Rebuild "Chat With Your PDFs" (Phase 06) using LangChain.
2. Keep the **same FastAPI endpoints**, so only the internals change.
3. Add a `provider` setting that lets you switch LLMs by changing one line.
4. Write down: what was easier, and what was harder to debug?

---

## ✅ Done when you can

- [ ] Map each of your hand-built parts to its LangChain equivalent
- [ ] Build a chain with LCEL (`prompt | llm | parser`)
- [ ] Build RAG with loaders, splitters, a vector store and a retriever
- [ ] Explain when you would NOT use LangChain

➡️ Next: [Phase 09 — LangGraph](../09-langgraph/ROADMAP.md)
