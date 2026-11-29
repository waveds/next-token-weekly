# Week 02 · Talking to models

**Issue 02 · 7 Dec 2026**

## 1. Read the issue

**Read online:** https://waveds.github.io/next-token-weekly/week-02-talking-to-models/NextToken_Week02.html

Or open [`NextToken_Week02.html`](NextToken_Week02.html) from a downloaded copy of the repo. It has 16 chapters:

Anatomy of a prompt · Prompt patterns (with a prompt builder) · Chain of thought and reasoning models · Prompt injection and failure modes · Structured output (JSON mode, schemas) · Function calling · Embeddings deep dive · Keyword vs semantic search (interactive) · How vector search is fast (HNSW, IVF, PQ) · Vector databases and hybrid search · Measuring search quality · Six real-world case studies · 20 interview questions · 10-question quiz · The project · Glossary and cheat sheet

## 2. Do the project: AskTel

NovaTel, a fictional Indian mobile operator, has 40 help-centre FAQs, and customers rarely use the same words. Build and **measure** keyword, semantic and hybrid search, then add an AI answer layer with JSON output and function calling.

| Step | What | Concept from the issue |
|---|---|---|
| 1 | Load FAQs and 80 labelled test queries | Ch 11 |
| 2 | Zero-shot vs few-shot intent classification | Ch 02, 05 |
| 3 | Keyword search: TF-IDF and BM25 | Ch 08 |
| 4 | Semantic search with embeddings | Ch 07 |
| 5 | Recall@1, recall@3, MRR, breakdown by query style | Ch 11 |
| 6 | Hybrid search with Reciprocal Rank Fusion | Ch 10 |
| 7 | ChromaDB with a metadata filter (optional) | Ch 10 |
| 8 | Structured JSON answers with a human-handoff flag | Ch 05 |
| 9 | Function calling for live account data | Ch 06 |

### Run it

From the repo root (after the one-time setup in the main README):

```
cd week-02-talking-to-models
jupyter notebook AskTel_Week2.ipynb
```

Then **Run → Run All Cells**. As in Week 1, the notebook uses OpenAI if your key works, otherwise the free Gemini API, otherwise a rule-based fallback. Steps 1 and 3 to 7 need no API key at all.

Optional for step 7: `pip install chromadb`.

### Data

| File | Rows | Columns |
|---|---|---|
| `data/faqs.csv` | 40 | faq_id, category, question, answer |
| `data/test_queries.csv` | 80 | query, faq_id (correct answer), style |

Query styles: `paraphrase` (40), `keyword` (21), `hinglish` (11), `code` (8, e.g. plan codes and error codes). Compare methods by style to see where each one wins.

### Troubleshooting

| Message | Fix |
|---|---|
| `Embedding: char n-gram TF-IDF fallback` | `pip install sentence-transformers` to get real semantic search |
| `429` / `RESOURCE_EXHAUSTED` | Free-tier limit. The notebook retries; or add `GEMINI_RPM=5` to `.env` |
| Tool calls fail on Gemini | Set `GEMINI_MODEL=gemini-2.5-flash` (or the current Flash model) in `.env` |
| `Provider: RULES` with a key set | Check the file is named `.env` (not `.env.txt`) and is in the repo root |

## 3. Deliverables

- [ ] Notebook runs top to bottom
- [ ] Zero-shot vs few-shot accuracy table with a note on what improved
- [ ] Results table and chart: TF-IDF, BM25, semantic, hybrid
- [ ] Recall@1 by query style, with an explanation of the pattern
- [ ] Five failed queries: why each failed and a fix
- [ ] Three JSON answers, including one with `needs_human: true`
- [ ] One-paragraph recommendation to the head of digital care

## 4. Put it on your resume

Replace the brackets with **your own numbers**:

> **AskTel: Semantic FAQ Search and AI Answer Layer for Telecom Support** · Python, sentence-transformers, BM25, ChromaDB, Gemini/OpenAI API, JSON Schema, function calling
> - Built and benchmarked keyword (TF-IDF, BM25), semantic (embeddings) and hybrid (RRF) search over a telecom help centre; hybrid raised recall@1 from **[X]%** to **[Y]%** and MRR from **[a]** to **[b]** on an 80-query test set.
> - Improved LLM intent classification from **[P]%** (zero-shot) to **[Q]%** (few-shot) with enum-constrained JSON output.
> - Designed a grounded answer layer returning JSON with source citations and a human-handoff flag, plus function calling for live account data.
