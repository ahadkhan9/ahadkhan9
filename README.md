# Ahad Khan

**AI Engineer @ Capgemini** in Bengaluru. I build multi-agent workflows, MCP tool servers, and hybrid RAG backends on GCP and Azure. B.Tech IT, GL Bajaj Institute.

## Current Project

- **[Noah](https://noah.ahad.works)** — invite-gated AI interview coach and study studio. FastAPI backend split into 9 bounded contexts (pure dataclass domain models, transactional outbox, `import-linter` / `pyright` / Ruff checks), `DeepAgents` + `LangGraph` resumable SSE runs with `Last-Event-ID` replay, `DuckDB` dataset querying, generated PDF/DOCX/PPTX/XLSX artifacts (`Typst`, `python-docx`, `python-pptx`, `openpyxl`) with a separate LibreOffice/Poppler preview runner, and a `Next.js 16` frontend on Cloud Run (`asia-southeast1`), Firestore Native, GCS, and OpenTofu.

## Open Source & Research

- **[MiA-RAG](https://github.com/ahadkhan9/MiA-RAG)** — local reproduction of Mindscape-Aware RAG ([arXiv:2512.17220](https://arxiv.org/abs/2512.17220)) using `INT4`-quantized `LoRA` embeddings (`MiA-Emb-8B`), `Qwen2.5-14B` via `Ollama`, and 3-channel `ChromaDB + BM25 + RRF` retrieval (+25% on NarrativeQA).
- **[first-principles-guide](https://github.com/ahadkhan9/first-principles-guide)** & **[first-principles-handbook](https://github.com/ahadkhan9/first-principles-handbook)** — zero-dependency agent skill and 26-guide curriculum spec for single-file HTML technical guides with static SVG diagrams.
- **[docsmelt](https://github.com/ahadkhan9/docsmelt)** ([docsmelt.vercel.app](https://docsmelt.vercel.app)) — client-side document-to-Markdown converter running in-browser via WebAssembly with no server uploads.
- **[ai-agents-in-depth-graph](https://github.com/ahadkhan9/ai-agents-in-depth-graph)** — interactive knowledge graph of 1,175 concepts and 1,545 typed relationships across agentic architectures.
- **[workspace-mirror-skill](https://github.com/ahadkhan9/workspace-mirror-skill)** — local SQLite/JSONL session mirror and offline HTML viewer for Google Antigravity IDE.
- **[document-intelligence-rag](https://github.com/ahadkhan9/document-intelligence-rag)** & **[hf-models](https://github.com/ahadkhan9/hf-models)** — Azure AI Search hybrid retrieval reference pipeline and quantized GGUF weights.

## Core Stack

`Python · FastAPI · Next.js 16 · Google ADK · DeepAgents · LangGraph · AutoGen · MCP · DuckDB · PostgreSQL (pgvector) · Vertex AI Search · Azure AI Search · Firestore · Cloud Run · GCP · Azure · OpenTofu / Terraform · Docker · DeepEval / RAGAS · OpenTelemetry`

## Links

[ahad.works](https://www.ahad.works) · [noah.ahad.works](https://noah.ahad.works) · [LinkedIn](https://www.linkedin.com/in/ahadkhan9) · ahadkhan5547@gmail.com
