# Text-to-SQL with RAG

> Natural language interface to databases — ask a question in plain English, get SQL back, see results.

---

## What This Project Does

Users type a question like _"Who are the top 5 customers by revenue?"_ and the system:
1. Retrieves the relevant database tables using semantic search
2. Generates the correct SQL query using a local LLM
3. Executes the query and returns results
4. Auto-corrects if the SQL fails

No cloud APIs. No data leaving your machine. Fully local.

---

## Problem Statement

Non-technical stakeholders need data but cannot write SQL. This system bridges that gap using a RAG pipeline with a locally-running LLM — no API costs, no privacy concerns.

---

## Core Concepts

| Concept | Description |
|---|---|
| **Embeddings** | Converting schema metadata into vector representations |
| **Vector Search** | Semantic similarity search to find relevant tables |
| **RAG Pipeline** | Retrieve schema context, augment the prompt, generate SQL |
| **Prompt Engineering** | Structuring schema + question for optimal SQL output |
| **Agentic Self-Correction** | LLM detects and fixes its own SQL errors in a retry loop |
| **Evaluation** | Measuring execution accuracy across test queries |

---

## Architecture

```
User Question
     |
[Schema Retriever]
  - Embeds question using sentence-transformers
  - Queries ChromaDB for top-K relevant tables/columns
     |
[SQL Generator]
  - Builds prompt: retrieved schema + user question
  - Calls Qwen2.5-Coder 14B via Ollama (runs locally)
  - Parses SQL from LLM response
     |
[SQL Executor]
  - Runs SQL against SQLite (Chinook dataset)
  - Catches and surfaces execution errors
     |
[Self-Correction Loop]
  - On failure: sends SQL + error back to LLM
  - LLM rewrites corrected SQL
  - Max 3 retries
     |
Results + SQL displayed in Streamlit UI
```

---

## Tech Stack

| Component | Tool | Reason |
|---|---|---|
| LLM | Qwen2.5-Coder 14B | Best SQL generation in small model range |
| LLM Runtime | Ollama | Simple local model serving on Apple Silicon |
| Embeddings | sentence-transformers | Free, runs fully on-device |
| Vector DB | ChromaDB | Lightweight, no external service needed |
| Database | SQLite + Chinook | Realistic 11-table schema, zero setup |
| UI | Streamlit | Fast to build, great for demos |

---

## Dataset

**Chinook Database** — an open-source sample database simulating a music store. Contains 11 tables: `customers`, `invoices`, `invoice_items`, `tracks`, `albums`, `artists`, `media_types`, `genres`, `playlists`, `playlist_track`, `employees`.

Covers real-world query patterns: multi-table joins, aggregations, subqueries, date filtering.

---

## Why RAG Instead of Stuffing the Full Schema?

For small schemas (Chinook = 11 tables) the full schema fits in a prompt. RAG is applied here to simulate **production-scale databases** with 100+ tables where the full schema exceeds the LLM context window. This is the real-world pattern used in industry.

The retriever selects only the tables relevant to the question — reducing noise and improving SQL accuracy.

---

## Evaluation

- 30 hand-crafted test questions with known correct results
- Metric: **Execution Accuracy** — did the generated SQL return the correct rows?
- Failure patterns logged and used to iterate on prompt engineering

---

## 7-Day Build Plan

| Day | Focus | Goal |
|---|---|---|
| 1 | Setup + Schema extraction | Extract and print all tables/columns from Chinook DB |
| 2 | Embeddings + ChromaDB | Question → retrieves top-3 relevant tables |
| 3 | Prompt engineering + SQL generation | Question → SQL output via local LLM |
| 4 | SQL execution + self-correction | End-to-end pipeline with auto-retry on failure |
| 5 | Evaluation suite | Accuracy score across 30 test questions |
| 6 | Streamlit UI | Full working demo with schema + SQL + results |
| 7 | Polish + README + demo | Resume-ready project |

---

## Status

> **Currently in planning phase.** Build starts after mentor review.

---

## Local Setup

> _Will be updated as the project is built incrementally._

---

## Author

Built as a personal project targeting SDE2 roles — demonstrating RAG pipeline design, local LLM deployment, and evaluation-driven development.
