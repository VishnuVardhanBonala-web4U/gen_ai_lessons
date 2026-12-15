# Phase 06 — RAG (Retrieval-Augmented Generation)

> **Goal:** Make the LLM answer questions from **your own documents**, accurately and with sources.
> **Time:** ~2 weeks (the most important phase for real-world jobs)
> **Formula:** `RAG = Search (Phases 04+05) + LLM (Phases 01+02)`

---

## Step 1 — Why RAG? (concept)

The LLM doesn't know:
- your company's policies
- your private docs
- anything after its training cutoff

And you can't paste 10,000 pages into the prompt (context window, cost).

**RAG:** find the **few relevant pieces** ➜ put only those in the prompt ➜ let the LLM answer from them.

**Analogy:** an **open-book exam**. The LLM is the student, and RAG hands it the right pages of the book.

---

## Step 2 — The two pipelines (concept) ⭐ memorize this

```
INDEXING (once, offline)                      QUERYING (every question)
──────────────────────────                    ─────────────────────────
Documents (PDF, docs, web)                    User question
     │                                             │
  1. Load  (extract text)                     1. Embed the question
     │                                             │
  2. Chunk (split into pieces)                2. Search the vector DB (top-k chunks)
     │                                             │
  3. Embed (each chunk ➜ vector)              3. Build prompt = question + chunks
     │                                             │
  4. Store (vector DB + metadata)             4. LLM answers (with sources)
```

---

## Step 3 — Loading documents (practical)

```bash
pip install pypdf
```

```python
from pypdf import PdfReader

def load_pdf(path: str) -> list[dict]:
    reader = PdfReader(path)
    return [
        {"text": page.extract_text(), "source": path, "page": i + 1}
        for i, page in enumerate(reader.pages)
    ]
```

---

## Step 4 — Chunking (practical) ⭐ biggest effect on quality

Why chunk? Embeddings work best on focused pieces, and you want to send only the relevant parts.

```python
def chunk_text(text: str, size: int = 800, overlap: int = 150) -> list[str]:
    chunks, start = [], 0
    while start < len(text):
        chunks.append(text[start:start + size])
        start += size - overlap        # overlap keeps context across the cut
    return chunks
```

| Chunk too small | Chunk too big |
|-----------------|---------------|
| Loses context | Mixes topics, so search gets fuzzy |

Start with ~500–1000 characters and ~15% overlap, then **experiment**.
Better strategies (learn later): split by paragraphs or headings, recursive splitting, semantic chunking.

---

## Step 5 — Indexing pipeline (practical)

```python
import chromadb
from sentence_transformers import SentenceTransformer

embedder = SentenceTransformer("all-MiniLM-L6-v2")
collection = chromadb.PersistentClient("./rag_db").get_or_create_collection("docs")

def index_pdf(path: str):
    for page in load_pdf(path):
        for i, chunk in enumerate(chunk_text(page["text"])):
            collection.add(
                ids=[f"{path}-p{page['page']}-c{i}"],
                documents=[chunk],
                embeddings=[embedder.encode(chunk).tolist()],
                metadatas=[{"source": path, "page": page["page"]}],
            )
```

---

## Step 6 — Query pipeline (practical) ⭐

```python
import anthropic
client = anthropic.Anthropic()

def ask(question: str) -> str:
    # 1+2. Retrieve
    hits = collection.query(
        query_embeddings=[embedder.encode(question).tolist()], n_results=4
    )
    context = "\n\n".join(
        f"<chunk source='{m['source']}' page='{m['page']}'>\n{d}\n</chunk>"
        for d, m in zip(hits["documents"][0], hits["metadatas"][0])
    )

    # 3. Augment
    prompt = f"""Answer the question using ONLY the context below.
If the answer is not in the context, say "I don't know based on the documents."
Cite the source and page for each fact.

<context>
{context}
</context>

<question>{question}</question>"""

    # 4. Generate
    response = client.messages.create(
        model="claude-opus-5-5",
        max_tokens=2048,
        messages=[{"role": "user", "content": prompt}],
    )
    return "".join(b.text for b in response.content if b.type == "text")
```

The line *"If the answer is not in the context, say I don't know"* is your main defense against hallucination.

---

## Step 7 — Why RAG fails & how to fix it (concept)

| Problem | Symptom | Fix |
|---------|---------|-----|
| Bad chunking | Answer is half-right | Tune chunk size and overlap, split by structure |
| Wrong chunks retrieved | "I don't know" when the answer exists | Hybrid search (keyword + vector), better embedding model |
| Too many chunks | Off-topic answers, high cost | Lower top-k, add a **reranker** |
| Vague question | Poor search | **Query rewriting**: let the LLM rewrite the question first |
| Stale data | Old answers | Re-index when docs change (track doc hashes) |

---

## Step 8 — Advanced RAG (learn the names now, go deep later)

- **Reranking** — retrieve 20 chunks, have a reranker model pick the best 4.
- **Hybrid search** — combine BM25 keyword search with vector search.
- **Query rewriting / multi-query** — generate several versions of the question.
- **Metadata filtering** — e.g. only search docs the user has access to.
- **Contextual chunks** — add a short summary of the document to each chunk before embedding.
- **Agentic RAG** — the LLM decides *when* and *what* to search, using search as a **tool** (Phase 03 + Phase 07).

---

## Step 9 — Evaluating RAG (concept)

Make a small test set: 20 questions + expected answers. Check:
1. **Retrieval** — did the right chunk show up in the top-k?
2. **Faithfulness** — is the answer supported by the chunks (no made-up facts)?
3. **Relevance** — does the answer actually address the question?

Change one thing at a time (chunk size, top-k, prompt) and re-run. More on this in Phase 11.

---

## 🏗️ Mini Project — "Chat With Your PDFs"

1. `POST /documents` — upload a PDF ➜ load, chunk, embed, store.
2. `POST /ask` — question ➜ answer + list of sources `[{source, page}]`.
3. Stream the answer to the frontend (Phase 01).
4. Show sources as clickable chips in the UI.
5. Bonus: per-user document isolation via a metadata filter.

---

## ✅ Done when you can

- [ ] Draw both RAG pipelines from memory
- [ ] Explain how chunk size affects quality
- [ ] Build RAG end to end **without** a framework
- [ ] Name 3 ways to improve a RAG system that gives bad answers

➡️ Next: [Phase 07 — AI Agents](../07-ai-agents/ROADMAP.md)
