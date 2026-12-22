# COD Conversion Assistant (`cod-agent`)

Backend for a WhatsApp assistant that answers order and product enquiries and negotiates Cash-on-Delivery (COD) to prepaid discount conversions, with human-in-the-loop shop approval for every discount

> **Repository Status:** The source code, training scripts, evaluation datasets, and deployment manifests for `cod-agent` are kept in a **private repository** and are not published in this public overview. This README documents the architecture, features, and repository layout.

## Overview

Built as a stateful Python backend, `cod-agent` orchestrates multi-turn customer conversations, grounded product/order lookups, and discount offer lifecycles while keeping merchant guardrails intact. It pairs a local LLM router/assistant workflow with PostgreSQL persistence, vector retrieval, and a human approval queue before any discount is finalized.

## Key Features

- **Conversational Order & Product Q&A:** Handles customer enquiries with read-only tools, customer-safe catalog facts, and reply-language detection/selection.
- **COD-to-Prepaid Negotiation & State Machine:** Tracks COD confirmation and offer lifecycles as explicit states rather than ad-hoc chat branches.
- **Human-in-the-Loop Approval Queue:** Routes discount proposals through a shop approval queue with alerts, shop-key scoping, and approval workflows.
- **Local LLM Routing & Fine-Tuning Pipeline:** Integrates Ollama-served models (such as `qwen2.5:3b` / `qwen2.5:7b` variants and GGUF export) alongside training, inference, and benchmark error-analysis scripts.
- **Containerized Runtime & Dev UI:** Ships with Docker Compose, health checks, database inspection helpers, and browser chat/preview templates (`chat.html`, `index.html`).

## Tech Stack

- **API & Orchestration:** Python, FastAPI, LangGraph, SQLModel
- **Database & Retrieval:** PostgreSQL + `pgvector` (plus local SQLite/DB tooling in dev)
- **LLM & Evaluation:** Ollama (`qwen2.5` family, `Modelfile`, GGUF export), custom training/eval scripts, JSON error benchmarks
- **Deployment & Testing:** Docker, Docker Compose, pytest test suite

## Repository Layout (Private)

- `app/` — FastAPI backend, conversation graph, flow/state services, and approval workflows
- `db/` & `dbview.py` — Schema/migrations and database inspection utilities
- `training/`, `train.py`, `inference.py`, `export_to_gguf.py` — Model fine-tuning, inference, and GGUF export pipeline
- `eval.py`, `eval_router.py`, `errors*.json` — Routing and end-to-end evaluation harnesses
- `scripts/`, `tests/`, `exports/`, `docs/` — Operational scripts, test suite, dataset exports, and design notes

## Access & Inquiries

Full source code and benchmark artifacts are restricted to the private repository[cite: 10, 11]. For architecture walkthroughs or collaboration inquiries, reach out via [GitHub](https://github.com/wRawaan).
