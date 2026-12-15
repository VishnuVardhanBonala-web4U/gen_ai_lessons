# Lesson 06 — pgvector Setup (Docker + SQL)

> **Goal:** Run Postgres with the pgvector extension in Docker, and do vector search in plain SQL.
> **Type:** 💻 Setup + Practice
> **Time:** 1–1.5 hours
> **Before:** Lessons 01–05.

---

## 1. Why pgvector? (the full-stack developer's favourite)

**pgvector** is an extension that adds a `vector` column type and vector search to **PostgreSQL**.

Why full-stack developers love it:
- ✅ **One database** for everything: users, orders **and** embeddings
- ✅ **SQL** you already know: `JOIN`, `WHERE`, transactions, backups
- ✅ **No new service** to run, monitor and pay for
- ✅ Vectors and normal data stay **in sync** (one transaction)
- ✅ Available on most hosted Postgres (AWS RDS, Supabase, Neon, Azure, Google Cloud SQL…)

```sql
-- a normal table, with one extra vector column
CREATE TABLE notes (
  id         SERIAL PRIMARY KEY,
  user_id    TEXT,
  content    TEXT,
  embedding  vector(384)     -- ← the new part
);
```

---

## 2. Install Docker Desktop (Windows)

We run Postgres + pgvector in **Docker**, so you don't install Postgres on Windows directly.

1. Download **Docker Desktop** from docker.com and install it.
   (Or in PowerShell: `winget install Docker.DockerDesktop`.)
2. If it asks to enable **WSL 2**, say yes and restart.
3. Start Docker Desktop and wait until it says **"Engine running"**.
4. Check in PowerShell:

```powershell
docker --version
docker run hello-world
```

✅ If you see "Hello from Docker!", you're ready.

---

## 3. Start Postgres with pgvector

```powershell
docker run -d --name pgv `
  -e POSTGRES_PASSWORD=pass `
  -p 5432:5432 `
  -v pgv_data:/var/lib/postgresql/data `
  pgvector/pgvector:pg16
```

| Part | Meaning |
|------|---------|
| `docker run -d` | Start a container in the background |
| `--name pgv` | Give it the name `pgv` |
| `-e POSTGRES_PASSWORD=pass` | Password for the `postgres` user (learning only!) |
| `-p 5432:5432` | Make Postgres reachable at `localhost:5432` |
| `-v pgv_data:/var/lib/postgresql/data` | Store the data in a Docker **volume**, so it survives if the container is removed |
| `pgvector/pgvector:pg16` | The official image: Postgres 16 with pgvector already included |

Check it's running:

```powershell
docker ps
```

You should see `pgv` with status `Up`.

### Useful Docker commands

| Command | What it does |
|---------|-------------|
| `docker ps` | List running containers |
| `docker stop pgv` | Stop Postgres |
| `docker start pgv` | Start it again (e.g. after a reboot) |
| `docker logs pgv` | See the Postgres logs (for errors) |
| `docker rm -f pgv` | Delete the container (the data stays in the `pgv_data` volume) |

### ⚠️ Port 5432 already in use?

If you already have Postgres installed on Windows, use another port:

```powershell
docker run -d --name pgv -e POSTGRES_PASSWORD=pass -p 5433:5432 -v pgv_data:/var/lib/postgresql/data pgvector/pgvector:pg16
```

Then use port **5433** everywhere in this phase.

---

## 4. Open a SQL shell

```powershell
docker exec -it pgv psql -U postgres
```

You're now inside `psql` (prompt: `postgres=#`).

| psql command | Meaning |
|--------------|---------|
| `\dt` | List tables |
| `\d notes` | Describe the `notes` table |
| `\dx` | List installed extensions |
| `\q` | Quit |

> 💡 Prefer a GUI? DBeaver, pgAdmin, or a VS Code Postgres extension all work. Connect to `localhost:5432`, user `postgres`, password `pass`.

---

## 5. Enable the extension

```sql
CREATE EXTENSION IF NOT EXISTS vector;
\dx
```

You should see `vector` in the list. ✅ (Do this once per database.)

---

## 6. Learn with tiny 3-number vectors first

Real vectors have 384 numbers, which is hard to read. Let's use **3** numbers to **see** what's happening:

```sql
CREATE TABLE toy (
  id        SERIAL PRIMARY KEY,
  name      TEXT,
  embedding vector(3)
);

INSERT INTO toy (name, embedding) VALUES
  ('cat',    '[0.9, 0.1, 0.0]'),
  ('kitten', '[0.85, 0.15, 0.05]'),
  ('dog',    '[0.7, 0.3, 0.1]'),
  ('car',    '[0.0, 0.1, 0.95]');

SELECT * FROM toy;
```

Vectors are written as text: `'[0.9, 0.1, 0.0]'`.

---

## 7. The distance operators ⭐

| Operator | Distance | Smaller = closer? |
|----------|----------|-------------------|
| `<->` | L2 (Euclidean) distance | ✅ |
| `<=>` | **Cosine distance** ⭐ (use this for text) | ✅ |
| `<#>` | **Negative** inner product | ✅ (it's negative so that "smaller = closer" still works) |

```sql
-- the 3 distances from 'cat'-like query to each row
SELECT name,
       embedding <-> '[0.9, 0.1, 0.0]' AS l2_distance,
       embedding <=> '[0.9, 0.1, 0.0]' AS cosine_distance,
       embedding <#> '[0.9, 0.1, 0.0]' AS neg_inner_product
FROM toy;
```

### Top-k similarity search = `ORDER BY distance LIMIT k`

```sql
SELECT name,
       1 - (embedding <=> '[0.9, 0.1, 0.0]') AS similarity
FROM toy
ORDER BY embedding <=> '[0.9, 0.1, 0.0]'
LIMIT 2;
```

Expected: `cat` and `kitten` first. 🐱

> 💡 That's the whole idea: **similarity search in Postgres is just `ORDER BY embedding <=> query LIMIT k`.**

---

## 8. The real table (384 dimensions)

```sql
CREATE TABLE notes (
  id          SERIAL PRIMARY KEY,
  user_id     TEXT NOT NULL,
  topic       TEXT,
  content     TEXT NOT NULL,
  created_at  TIMESTAMPTZ DEFAULT now(),
  embedding   vector(384) NOT NULL          -- must match the model's dimensions!
);
```

⚠️ `vector(384)` means **exactly** 384 numbers. Inserting a vector with a different length gives an error. This protects you from mixing models. 👍

You'll insert real embeddings from Python in Lesson 07.

---

## 9. The HNSW index (make it fast)

Without an index, Postgres compares with **every** row (exact search = a full scan).
Add an HNSW index (Lesson 03) for fast approximate search:

```sql
CREATE INDEX ON notes USING hnsw (embedding vector_cosine_ops);
```

| Part | Meaning |
|------|---------|
| `USING hnsw` | Use the HNSW index type |
| `vector_cosine_ops` | Build it for **cosine** distance (the `<=>` operator) |

⚠️ **The operator and the index must match:**

| Query uses | Index needs |
|------------|-------------|
| `<=>` (cosine) | `vector_cosine_ops` |
| `<->` (L2) | `vector_l2_ops` |
| `<#>` (inner product) | `vector_ip_ops` |

If they don't match, Postgres **won't use** the index, and searches are slow.

### Optional tuning

```sql
-- build options (bigger = more accurate, slower build, more memory)
CREATE INDEX ON notes USING hnsw (embedding vector_cosine_ops) WITH (m = 16, ef_construction = 64);

-- search option for the current session (bigger = more accurate, slower)
SET hnsw.ef_search = 100;
```

The defaults are fine for learning.

> ℹ️ pgvector also has an **IVFFlat** index. HNSW is usually the better default: good speed and recall, and no training step.

---

## 10. Vector search + SQL filters 🎯

This is where pgvector shines: you can combine everything you know about SQL.

```sql
-- top 5 notes for ONE user, only backend topics, from 2026
SELECT id, content, 1 - (embedding <=> $1) AS similarity
FROM notes
WHERE user_id = 'u42'
  AND topic = 'backend'
  AND created_at >= '2026-01-01'
ORDER BY embedding <=> $1
LIMIT 5;
```

(`$1` is the query vector. In Lesson 07 Python fills it in for you.)

Joins work too:

```sql
SELECT n.content, u.name
FROM notes n
JOIN users u ON u.id = n.user_id
ORDER BY n.embedding <=> $1
LIMIT 5;
```

### Check if the index is used: `EXPLAIN`

```sql
EXPLAIN SELECT id FROM toy ORDER BY embedding <=> '[0.9, 0.1, 0.0]' LIMIT 2;
```

Look for `Index Scan using ..._hnsw`. On a **tiny** table, Postgres often decides a full scan is faster, and that's normal. The index matters with thousands of rows or more.

---

## 💻 Practice: save your SQL

Create `05-vector-databases/code/l06_queries.sql` and put **every** SQL statement from this lesson in it, with a comment above each one explaining what it does. This file becomes your **pgvector cheat sheet**.

> ℹ️ Statements that use `$1` are **templates** (Python fills in `$1` in Lesson 07). Keep them in the file as comments; they won't run in `psql` as they are.

Run statements by pasting them into `psql`, or from PowerShell:

```powershell
Get-Content 05-vector-databases/code/l06_queries.sql | docker exec -i pgv psql -U postgres
```

---

## 🧪 Exercises

1. **Setup.** Get `docker ps` showing `pgv`, and `\dx` showing `vector`. ✅
2. **Toy search.** Add 3 more rows to `toy` ('tiger', 'truck', 'puppy') with vectors you invent. Search for something close to 'car'. Does 'truck' come first?
3. **Compare operators.** Run the 3-distances query. Do `<->`, `<=>` and `<#>` give the same **order**?
4. **Dimension error.** Try `INSERT INTO toy (name, embedding) VALUES ('bad', '[1, 2]');`. Read the error message.
5. **Index.** Create an HNSW index on `toy` with `vector_cosine_ops`, then run `EXPLAIN` on a search. Is the index used? Why or why not?
6. **Restart test.** `docker stop pgv`, then `docker start pgv`. Is your `toy` data still there?
7. **Cheat sheet.** Finish `l06_queries.sql` with comments.

---

## ❓ Quiz

**Q1. What does pgvector add to Postgres?**
<details><summary>Answer</summary>A `vector` column type, distance operators (`<->`, `<=>`, `<#>`) and vector indexes (HNSW, IVFFlat).</details>

**Q2. Which operator do you use for cosine distance?**
<details><summary>Answer</summary>`<=>`</details>

**Q3. Write a similarity search for the top 3 rows in SQL.**
<details><summary>Answer</summary>`SELECT ... FROM notes ORDER BY embedding <=> $1 LIMIT 3;`</details>

**Q4. Your queries use `<=>` but the index was built with `vector_l2_ops`. What happens?**
<details><summary>Answer</summary>The index isn't used (wrong operator class), so Postgres scans every row. Rebuild the index with `vector_cosine_ops`.</details>

**Q5. Why does `<#>` return the NEGATIVE inner product?**
<details><summary>Answer</summary>So that "smaller = closer" works with `ORDER BY ... ASC`, the same as the other distance operators.</details>

**Q6. Why is the `-v pgv_data:...` option useful?**
<details><summary>Answer</summary>It stores the database files in a Docker volume, so the data survives even if the container is deleted and recreated.</details>

---

## ✅ Lesson complete when you can

- [ ] Run Postgres + pgvector in Docker and open `psql`
- [ ] Create a table with a `vector(n)` column
- [ ] Use `<=>`, `<->` and `<#>`, and explain the difference
- [ ] Write a top-k similarity query with WHERE filters
- [ ] Create an HNSW index with the matching operator class

---

## 📝 My notes

>
>
>

⬅️ Previous: [Lesson 05](05-chromadb-search-and-filters.md) · ➡️ Next: [Lesson 07 — pgvector with Python](07-pgvector-with-python.md)
