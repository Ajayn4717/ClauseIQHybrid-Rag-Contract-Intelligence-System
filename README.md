# ClauseIQHybrid-Rag-Contract-Intelligence-System
RAG-based contract analysis notebook using PyPDFLoader, FAISS + BM25 hybrid retrieval, CrossEncoder reranking, and Gemini for clause Q&amp;A, comparison, risk flags, and reports.

# ClauseIQ — RAG-Based Contract Analysis System

A Google Colab notebook pipeline for analyzing multi-document contract PDFs using hybrid retrieval (BM25 + FAISS), cross-encoder reranking, and Gemini-backed grounded Q&A, alongside clause checklists, heuristic risk flags, side-by-side comparisons, and downloadable Markdown reports.

## Ingestion & Indexing
* **Corpus & Parsing:** Loads contract PDFs (including ZIP extraction support) via `PyPDFLoader`, preserving `source` and `page_number` metadata (10 PDFs / 23 pages in the sample run).
* **Cleaning & Chunking:** Normalizes whitespace and splits documents with `RecursiveCharacterTextSplitter` (`chunk_size=1000`, `chunk_overlap=150`, yielding 58 chunks).
* **Embeddings & Vector Store:** Generates normalized 384-dimensional vectors using `sentence-transformers/all-MiniLM-L6-v2` and persists a FAISS index (`contract_faiss_index`).

## Retrieval & Reranking
* **Hybrid Retriever:** Combines `BM25Retriever` (`k=8`) and FAISS vector search (`k=8`) via `EnsembleRetriever` (with a weighted Reciprocal Rank Fusion fallback) at weights `[0.4, 0.6]'.
* **Cross-Encoder Reranking:** Scores candidate passages with `cross-encoder/ms-marco-MiniLM-L-6-v2` and selects the top-N context for generation.

## Analysis, Reporting & Guardrails
* **Grounded Q&A:** Formats cited `[Evidence ...]` blocks and prompts Gemini (`gemini-3.5-flash-lite`) to separate direct wording from interpretation, abstain on missing facts, and include a non-legal-advice disclaimer.
* **Screening & Comparison:** Runs keyword checklists across 8 clause categories, regex heuristic flags (e.g., auto-renewal and unilateral termination wording), side-by-side contract tables, and manual retrieval checks.
* **Export:** Generates `<contract>_analysis_report.md` and triggers a Colab download.
