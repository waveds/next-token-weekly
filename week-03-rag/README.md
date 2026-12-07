# Week 03 · Giving models a memory (RAG)

**Issue 03 · 14 Dec 2026**

## 1. Read the issue

**Read online:** https://waveds.github.io/next-token-weekly/week-03-rag/NextToken_Week03.html

Or open [`NextToken_Week03.html`](NextToken_Week03.html) from a downloaded copy of the repo. It has 16 chapters:

Why models need a memory (with a with/without-RAG demo) · RAG end to end · Loading and cleaning documents · Chunking (interactive chunker) · Retrieval techniques · Re-ranking · Grounded generation and citations · Evaluating RAG · Why RAG fails, and fixes · Advanced RAG (contextual retrieval, GraphRAG, agentic RAG, long context) · RAG in production · Six real-world case studies · 20 interview questions · 10-question quiz · The project · Glossary and cheat sheet

## 2. Do the project: PolicyPal

Aranya Analytics, a fictional analytics firm in Pune, wants an HR assistant that answers from its employee handbook with section citations, and says clearly when the handbook has no answer.

| Step | What | Concept from the issue |
|---|---|---|
| 1 | Read the PDF page by page (pypdf) | Ch 03 |
| 2 | Clean headers and footers, find numbered sections | Ch 03 |
| 3 | Chunk two ways: fixed-size vs by section | Ch 04 |
| 4 | Index with BM25 and embeddings (ChromaDB optional) | Ch 05, 11 |
| 5 | Retrieval evaluation: hit@1, hit@3, MRR, plus a chunk-size sweep | Ch 08 |
| 6 | Re-ranking with a cross-encoder (optional) | Ch 06 |
| 7 | Grounded answers in JSON with citations or a refusal | Ch 07 |
| 8 | Answer evaluation: correctness, citations, refusals, LLM-judge faithfulness | Ch 08 |
| 9 | Error analysis: retrieval or generation? | Ch 09 |
| 10 | Write-up and resume | |

### Run it

```
cd week-03-rag
jupyter notebook PolicyPal_Week3.ipynb
```

Then **Run → Run All Cells**. New package this week: `pypdf` (already in `requirements.txt`; run `pip install -r requirements.txt` again from the repo root).

Steps 1 to 6 need no API key. Steps 7 and 8 use OpenAI if your key works, otherwise the free Gemini API, otherwise an extractive fallback that returns the best-matching section. With Gemini's free tier, step 7 makes 30 calls at about 8 per minute, so allow around 5 minutes.

### Data

| File | What it is |
|---|---|
| `data/aranya_employee_handbook.pdf` | 6-page handbook, 10 chapters, 36 numbered sections, with page headers and footers to clean |
| `data/eval_questions.csv` | 30 questions with expected answer, key facts, source section and an `answerable` flag (5 are deliberately unanswerable) |

### Troubleshooting

| Message | Fix |
|---|---|
| `No module named 'pypdf'` | `pip install pypdf` |
| `Embedding: char n-gram TF-IDF fallback` | `pip install sentence-transformers`; if it is installed, your network may block Hugging Face downloads, so try a hotspot, home Wi-Fi or Google Colab |
| `Re-ranker skipped` | Same as above: the re-ranker model also downloads from Hugging Face |
| `429` / `RESOURCE_EXHAUSTED` | Free-tier limit. The notebook retries; or add `GEMINI_RPM=5` to `.env` |

## 3. Deliverables

- [ ] Notebook runs top to bottom
- [ ] Chunking comparison table (fixed vs by section × BM25, dense, hybrid)
- [ ] Chunk-size sweep with one sentence on the trade-off
- [ ] Answer scorecard: correctness, citations, refusals (and faithfulness if you used an LLM)
- [ ] Error analysis: each failure tagged retrieval or generation, one fix tested with before/after numbers
- [ ] Five example answers with citations, including two correct refusals
- [ ] Half-page recommendation to the HR head

## 4. Put it on your resume

Replace the brackets with **your own numbers**:

> **PolicyPal: Retrieval-Augmented HR Policy Assistant** · Python, pypdf, sentence-transformers, BM25, cross-encoder re-ranking, ChromaDB, Gemini/OpenAI API, LLM-as-judge
> - Built an end-to-end RAG pipeline over a PDF employee handbook with hybrid retrieval and section-level citations; section-based chunking raised hit@1 from **[X]%** to **[Y]%** versus 60-word fixed chunks on a 30-question golden set.
> - Achieved **[A]%** answer correctness, **[B]%** citation accuracy and **[C]%** refusal accuracy on unanswerable questions, measured with automated checks and an LLM judge.
> - Classified failures as retrieval vs generation errors and reduced errors by **[N]** through **[your fix]**.
