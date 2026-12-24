# Armen Epremian

AI Engineer in Belgrade. I build LLM agents, retrieval systems and the Python backends around them.

| Project | What it shows |
| --- | --- |
| [manual-rag](https://github.com/aremn/manual-rag) | Agentic RAG that cites exact pages of a 558-page aviation manual. Three retrieval strategies benchmarked, the best with 86.4% deduplicated precision and 67.9% recall on 14 labelled questions. |
| [enterprise-agent](https://github.com/aremn/enterprise-agent) | Prize-round finalist in Enterprise RAG Challenge 3. Role-based access and deterministic checks before record updates. |
| [gregtech-mcp-arena](https://github.com/aremn/gregtech-mcp-arena) | Benchmark for Claude agents using only MCP tools. After 19 runs, scoring was redesigned to count verified output, because agents could inflate scores by delaying quest completion. |
| [agent-runs](https://github.com/aremn/agent-runs) | FastAPI and PostgreSQL service for background agent runs. MCP tools, human approval before anything changes, OpenTelemetry traces. A killed worker neither loses a run nor repeats a refund, and planted instructions in files are part of the evaluation. |
| [hybrid-search](https://github.com/aremn/hybrid-search) | Permission-aware search in PostgreSQL: BM25, pgvector and a reranker, measured on two public datasets and served over MCP. |
| [evalgate](https://github.com/aremn/evalgate) | Regression gate for LLM agents, also a GitHub Action. Repeated trials and a statistical test tell a real drop from noise, and an LLM judge has to pass its own test first. |
| [therapy-notes](https://github.com/aremn/therapy-notes) | Windows app used by psychotherapists. Local speech recognition, an hour of audio in about four minutes, and reversible PII redaction before any cloud call, which hides 72 of 78 personal details in invented sessions. |
| [homework-review-agent](https://github.com/aremn/homework-review-agent) | Dockerized Python worker that parses PDF and DOCX homework and grades it with OpenAI. |

Several of these started as client work. The public versions are cleaned: client names, data and documents are removed.

**Stack:** Python, FastAPI, PostgreSQL, Docker, GCP, OpenAI, Gemini, Claude, MCP

[Website](https://aremn.github.io) · [LinkedIn](https://www.linkedin.com/in/armen-epremian) · armen.epremian.dev@gmail.com
