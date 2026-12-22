# COD Conversion Assistant (`cod-agent`)

Backend for a WhatsApp assistant that answers order and product enquiries and negotiates Cash-on-Delivery (COD) to prepaid discount conversions, with human-in-the-loop shop approval for every discount[cite: 10, 11].

> **Repository Status:** The source code, training scripts, evaluation datasets, and deployment manifests for `cod-agent` are kept in a **private repository** and are not published in this public overview[cite: 10, 11]. This README documents the architecture, features, and repository layout.

## Overview

Built as a stateful Python backend, `cod-agent` orchestrates multi-turn customer conversations, grounded product/order lookups, and discount offer lifecycles while keeping merchant guardrails intact[cite: 10, 11]. It pairs a local LLM router/assistant workflow with PostgreSQL persistence, vector retrieval, and a human approval queue before any discount is finalized[cite: 10, 11].

## Key Features

- **Conversational Order & Product Q&A:** Handles customer enquiries with read-only tools, customer-safe catalog facts, and reply-language detection/selection[cite: 10].
- **COD-to-Prepaid Negotiation & State Machine:** Tracks COD confirmation and offer lifecycles as explicit states rather than ad-hoc chat branches[cite: 10, 11].
- **Human-in-the-Loop Approval Queue:** Routes discount proposals through a shop approval queue with alerts, shop-key scoping, and approval workflows[cite: 10].
- **Local LLM Routing & Fine-Tuning Pipeline:** Integrates Ollama-served models (such as `qwen2.5:3b` / `qwen2.5:7b` variants and GGUF export) alongside training, inference, and benchmark error-analysis scripts[cite: 10, 11].
- **Containerized Runtime & Dev UI:** Ships with Docker Compose, health checks, database inspection helpers, and browser chat/preview templates (`chat.html`, `index.html`)[cite: 10, 11].

## Tech Stack

- **API & Orchestration:** Python, FastAPI, LangGraph, SQLModel[cite: 10, 11]
- **Database & Retrieval:** PostgreSQL + `pgvector` (plus local SQLite/DB tooling in dev)[cite: 10, 11]
- **LLM & Evaluation:** Ollama (`qwen2.5` family, `Modelfile`, GGUF export), custom training/eval scripts, JSON error benchmarks[cite: 10, 11]
- **Deployment & Testing:** Docker, Docker Compose, pytest test suite[cite: 10, 11]

## Repository Layout (Private)

- `app/` — FastAPI backend, conversation graph, flow/state services, and approval workflows[cite: 10, 11]
- `db/` & `dbview.py` — Schema/migrations and database inspection utilities[cite: 10, 11]
- `training/`, `train.py`, `inference.py`, `export_to_gguf.py` — Model fine-tuning, inference, and GGUF export pipeline[cite: 10, 11]
- `eval.py`, `eval_router.py`, `errors*.json` — Routing and end-to-end evaluation harnesses[cite: 10, 11]
- `scripts/`, `tests/`, `exports/`, `docs/` — Operational scripts, test suite, dataset exports, and design notes[cite: 10, 11]

## Access & Inquiries

Full source code and benchmark artifacts are restricted to the private repository[cite: 10, 11]. For architecture walkthroughs or collaboration inquiries, reach out via [GitHub](https://github.com/wRawaan).
