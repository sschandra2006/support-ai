# SupportAI — Hosted RAG & Human-in-the-Loop Customer Support Platform

**Full-stack AI customer support platform with RBAC authentication, ChromaDB semantic retrieval, grounded LLM synthesis, a Live Agent Escalation Desk, and a 24-case honest evaluation suite.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?logo=vercel)](https://customersupport-delta-two.vercel.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Backend](https://img.shields.io/badge/Backend-FastAPI-009688.svg?logo=fastapi&logoColor=white)](backend/)
[![Frontend](https://img.shields.io/badge/Frontend-React_%2B_Vite-61DAFB.svg?logo=react&logoColor=black)](frontend/)

> **Try it live:** [customersupport-delta-two.vercel.app](https://customersupport-delta-two.vercel.app) *(Render free-tier backend may take ~30–50s to wake on the first request.)*

---

## Architecture Overview

```mermaid
flowchart TD
    USER["Customer / Specialist Login\n(JWT + PBKDF2 Auth & RBAC)"] --> UI["React Platform UI\n(Chat · Live Agent Desk · Analytics · Honest Evals · Knowledge)"]
    UI --> API["FastAPI Backend\n(CORS + Bearer Auth + RBAC)"]
    API --> ROUTER["Intent Router + Sentiment & Confidence Scorer"]
    ROUTER --> RAG["ChromaDB Vector Store\n(384-dim all-MiniLM-L6-v2)"]
    RAG --> LLM["Gemini 3.5 Flash\n(or thresholded offline grounded fallback)"]
    LLM -->|High Confidence| REPLY["Autonomous Grounded Reply"]
    LLM -->|Low Confidence / Negative Sentiment / Request| HITL["Escalation Ticket -> Live Agent Desk"]
    HITL --> UI
```

---

## Honest Evaluation Results (`24`-Case Multi-Slice Suite)

Measured directly from [`backend/evaluation/latest_report.json`](backend/evaluation/latest_report.json) (`offline_grounded_fallback` mode, `chroma_default` embeddings):

| Metric | Score |
| :--- | :---: |
| **Overall Pass Rate** | **21 / 24 (87.5%)** |
| **Intent Accuracy** | **87.5%** |
| **RAG Top-1 Recall (Unfiltered)** | **94.4%** |
| **RAG Top-4 Recall (Scoped)** | **100.0%** |
| **RAG MRR (Unfiltered)** | **0.958** |
| **Grounding & Refusal Accuracy** | **100.0%** |
| **HITL Escalation Accuracy** | **100.0%** |
| **Average Latency** | **427.8 ms** |

**Per-Slice Breakdown:**

| Slice | Passed | Pass Rate |
| :--- | :---: | :---: |
| Standard queries | 10 / 10 | **100.0%** |
| Out-of-scope refusals | 4 / 4 | **100.0%** |
| Adversarial / prompt injection | 1 / 1 | **100.0%** |
| HITL escalations | 3 / 3 | **100.0%** |
| Hard paraphrases | 3 / 6 | **50.0%** *(tracked honestly for retrieval tuning)* |

Reproduce locally:
```bash
cd backend
python -m evaluation.run
```

---

## Demo Login Credentials

Seeded automatically on startup in `backend/db.py`:

| Role | Email | Password | Access |
| :--- | :--- | :--- | :--- |
| **Customer** | `customer@novamart.demo` | `Customer@123` | Customer Chat, Feedback, Escalation |
| **Support Specialist** | `agent@novamart.demo` | `Specialist@123` | Full Platform (Chat, Live Agent Desk, Analytics, Honest Evals, Knowledge Upload) |
| **Admin** | `admin@novamart.demo` | `Admin@123` | Full Platform |

Customers can also register new accounts via the **Create Customer Account** tab (`POST /api/auth/register`).

---

## Hosting & Deployment Guide

### 1. Backend Deployment (Render / Railway / Docker)
Ready-to-use `backend/Dockerfile` and [`render.yaml`](render.yaml) are included.
1. Create a new Web Service on **Render** using `render.yaml` (or Docker runtime pointing to `backend/Dockerfile`).
2. Configure environment variables:
   - `CORS_ORIGINS=https://<your-vercel-app>.vercel.app`
   - `JWT_SECRET=<strong-random-secret>`
   - `EMBEDDING_PROVIDER=chroma_default`
   - `GEMINI_API_KEY=<your-google-ai-studio-key>` *(set `DEMO_MODE=true` only if no key is provided)*
   - `GEMINI_MODEL=gemini-3.5-flash`
3. On startup, FastAPI automatically ingests `knowledge/*.txt` into ChromaDB if the collection is empty.

### 2. Frontend Deployment (Vercel / Netlify)
`frontend/vercel.json` is configured for Vite SPA routing.
1. Import `frontend/` in **Vercel**.
2. Set `API_URL=https://<your-hosted-backend>.onrender.com`.
3. Deploy and verify `GET https://<backend>/health` and live login.

---

## License

MIT License — see [LICENSE](LICENSE).