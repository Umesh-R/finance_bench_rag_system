# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

A RAG assignment: build an assistant that answers financial-analyst questions using **only** the filings in the FinanceBench corpus (10-K, 10-Q, 8-K, earnings releases). The project is at an early stage. Right now it is mostly data exploration in notebooks plus requirements docs. There is no package, build system, test suite or git repo yet (`financebench/` is its own cloned git repo).

## Environment

- Python 3.13 virtualenv at `.venv/` (Windows). Run Python with `.venv/Scripts/python.exe`.
- Installed so far: `pandas`, `langgraph` / `langchain-core`, `ipykernel`. Notebooks install dependencies inline with `%pip install ...`. There is no requirements file.
- `financebench/evaluation_playground.ipynb` is the upstream FinanceBench reference harness. It uses old `langchain` imports, PyMuPDF, Chroma and OpenAI embeddings, and reads API keys from a `.env` file. Use it as reference only. None of its dependencies are installed in `.venv`.

## Data layout (FinanceBench)

- `financebench/pdfs/` holds 368 source PDFs named `{COMPANY}_{PERIOD}_{TYPE}.pdf` (for example `3M_2018_10K`, `AMCOR_2023Q2_10Q`, `AMCOR_2022_8K_dated-2022-04-26`). The filename stem is the `doc_name` key.
- `financebench/data/financebench_open_source.jsonl` holds 150 questions (50 each of `metrics-generated`, `domain-relevant`, `novel-generated`). Each has a gold `answer`, a `justification`, and an `evidence` list of `{evidence_text, evidence_doc_name, evidence_page_num, evidence_text_full_page}`. **`evidence_page_num` is zero-indexed.**
- `financebench/data/financebench_document_information.jsonl` holds per-document metadata (`doc_type`, `doc_period`, `gics_sector`, `doc_link`). Join it to the questions on `doc_name`:
  ```python
  df_questions = pd.read_json("financebench/data/financebench_open_source.jsonl", lines=True)
  df_meta = pd.read_json("financebench/data/financebench_document_information.jsonl", lines=True)
  df_full = pd.merge(df_questions, df_meta, on="doc_name")
  ```
- `financebench/results/` holds the upstream baseline model outputs (GPT-4, Claude 2, and others) for comparison.

## Assignment docs (repo root)

- `Requirements.md` is the Phase 0 requirements spec, written from three stakeholders' points of view, with several TODOs still open. The key constraints any implementation must meet:
  - **R1/R2:** every number gets a citation (document name + page), and the answer shows the quoted source text.
  - **R5:** say "data not available" when the corpus lacks the answer. Test both halves: it refuses when it should and answers when it should.
  - **R6:** calculations show the formula and each cited input.
  - **R7:** handle terse 2–5 word queries.
  - **R9–R11:** cost per query must stay under the $14 ceiling (target still TBD), indexing must be incremental (adding a filing doesn't reprocess the others), and latency should be about 10 s.
- `Sample questions.md` lists representative full-length FinanceBench questions.
- `Test set added questions.md` is the custom evaluation set. It has two sections:
  - **Unanswerable Ones:** questions with fictional companies or periods, or unrelated asks. These test abstention.
  - **Terse Ones (T1–T25):** short queries like `amazon dpo fy2017`, each mapped to a FinanceBench id, its gold answer and its evidence pages. The page numbers here use the dataset's zero-indexed convention. The dev split is the first 100 rows of `df.sample(frac=1, random_state=42)`. Keep that seed when you recreate the split.

## Notebooks

- `rag_assignment_test.ipynb` loads and explores the dataset.
- `random_stuff.ipynb` is a scratch notebook (LangGraph experiments).
