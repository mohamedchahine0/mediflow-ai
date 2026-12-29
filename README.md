# MediFlow AI

**Health-insurance claims triage with a human in the loop.** MediFlow reads a claim dossier, checks it against the contract, proposes a reimbursement with its evidence, and sends every doubtful case to an employee.

[![CI](https://github.com/mohamedchahine0/mediflow-ai/actions/workflows/mediflow-validation.yml/badge.svg)](https://github.com/mohamedchahine0/mediflow-ai/actions/workflows/mediflow-validation.yml)

> Hackathon prototype on **synthetic data only**. It never pays anything and never makes a medical decision.

![MediFlow dashboard](docs/images/dashboard.png)

## What it does

- **Document intake:** text-layer PDFs, plus OCR (Tesseract) for scanned pages, with page-level evidence.
- **Deterministic decision engine:** document checks, duplicate detection, integer arithmetic for money, and an independent verification step.
- **Orchestration:** an optional LangGraph workflow (verification → calculation → evidence → critic → human review).
- **Contract retrieval:** BM25 + character TF-IDF with reciprocal rank fusion; optional dense embeddings.
- **Guarded local LLM:** Qwen2.5 through Ollama only *selects* clause IDs; Python renders the exact contract text.
- **Optional GraphRAG:** Neo4j contract graph, with an explicit fallback when it is unavailable.
- **Review workspace:** Next.js dashboard, FastAPI backend, SQLite dossier registry with append-only reviews.

![Decision desk](docs/images/decision.png)

## Architecture

```mermaid
flowchart LR
    A[PDF or scan] --> B[Extraction and OCR]
    B --> C[Verification]
    C -->|complete| D[Calculation]
    D --> E[Evidence retrieval]
    E --> F[Independent critic]
    F --> G[Human review]
    C -->|missing or doubtful| G
```

## Quick start

Requirements: Python 3.12+, Node.js 20.9+. For OCR, install [Tesseract](https://github.com/tesseract-ocr/tesseract).

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .\.venv\Scripts\Activate.ps1
pip install -r requirements-api.txt -r requirements-ocr.txt -r requirements-intelligence.txt
python -m uvicorn api.main:app --host 127.0.0.1 --port 8000
```

In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open <http://localhost:3000> and click **Lancer la démo rapide** (the interface is in French). API docs are at <http://127.0.0.1:8000/docs>.

## Tests and evaluation

```bash
python -m pytest -q            # unit and integration tests
python -m agents.benchmark     # decision scenarios
python -m evaluation.evaluate  # retrieval metrics
```

| Check | Result on synthetic data |
| --- | --- |
| Automated tests | 61 passing |
| Labelled decision scenarios | 8 / 8 correct |
| Synthetic batch | 1,000 / 1,000 expected proposals |
| Retrieval, 20 development questions | Recall@2 1.00, MRR 0.95 |

These figures come from a small, hand-written development set. They are not a production validation.

## Project layout

| Folder | Content |
| --- | --- |
| `agents/` | Verification, calculation, critic, orchestration |
| `api/` | FastAPI routes and dossier store |
| `documents/` | PDF parsing, OCR, demo specimens |
| `rag/` | Retrieval, knowledge graph, local LLM guardrail |
| `evaluation/` | Retrieval and generation metrics |
| `frontend/` | Next.js dashboard |
| `docs/` | Setup guides and hackathon notes |

Guides: [local LLM](docs/QWEN.md) · [LangGraph and Neo4j](docs/INTELLIGENCE.md) · [OCR workstation](docs/WORKSTATION.md) · [stable demo](docs/STABLE_DEMO.md)

## Limitations

One fictional medicine policy for one year. No handwriting recognition, authentication, real health data or payment. A production system would need security, privacy and independent evaluation work.

## Team

Built during a hackathon by [mohamedchahine0](https://github.com/mohamedchahine0) with teammates ghaith147 and ghostino8888.
