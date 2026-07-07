<div align="center">
  <img src="./assets/hero.svg" width="100%" alt="Vatsal Sharma — Backend & AI Systems" />
</div>

<br/>

I build backend and AI-systems software, and I only put projects here that I can defend line by line in a live walkthrough.

**Currently:** building [Veridect](https://github.com/VATSALSHARMA1511/Veridect), a real-time document contradiction detector — hybrid search over `check_claim`, deployed on Railway, NVIDIA's `nv-embedqa-e5-v5` replacing default embeddings.

[Portfolio](https://vatsalsharma.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/sharmavatsal/) · [Vatsalsharma1511@gmail.com](mailto:Vatsalsharma1511@gmail.com)

<br/>

## Featured

### OpsPilot — department-scoped IT helpdesk

A ticketing system that replaced the informal WhatsApp-and-email routing most small IT teams default to. The interesting part wasn't the CRUD — it was rebuilding the permission model from a flat ticket list into a `target_department_id`-scoped architecture, where visibility, assignment, and review are all boundary-checked server-side, not just hidden in the UI.

Two decisions worth noting:

- **AI is non-blocking by design.** Ticket classification runs through Groq's `llama-3.3-70b-versatile`, but a model outage never blocks ticket creation — the AI fields just stay null. This got tested for real when `llama3-70b-8192` was deprecated mid-project; caught it through unbuffered Render logs, not a dashboard alert.
- **The state machine is enforced server-side**, not just mirrored in the frontend for UX. Invalid status transitions are rejected in `ticket_service.py` regardless of what the client sends.

`FastAPI · PostgreSQL (pgvector) · Redis · React · Docker · Render + Vercel`

**[Live](https://opspilot-sand.vercel.app) · [API docs](https://opspilot-pfrc.onrender.com/docs) · [Source](https://github.com/VATSALSHARMA1511/opspilot)**

<br/>

### DEADZONE — a systems project wearing a game as its interface

Built to avoid the usual "student game = loop + sprites" trap. The gameplay is a top-down survival shooter; underneath it is a deployed FastAPI + PostgreSQL backend, JWT auth, a Gaussian-blur death heatmap (matplotlib/scipy over live `(x, y, wave)` coordinates), and an AI wave director that reads your last 5 runs out of a local ChromaDB store before deciding what the next wave throws at you.

`Pygame · FastAPI · PostgreSQL · ChromaDB · Groq · Railway`

**[Play](https://deadzone-production-4446.up.railway.app) · [Analytics](https://deadzone-production-4446.up.railway.app/analytics) · [Source](https://github.com/VATSALSHARMA1511/dead_Zone)**

<br/>

### Vertex — adaptive DSA tutor built on Bayesian Knowledge Tracing

Every DSA practice tool treats all 40 topics as equally urgent. Vertex doesn't — it tracks a mastery probability per concept using the same BKT model behind Khan Academy and Duolingo, decays it if you haven't touched a topic in a few days, and gates harder concepts behind prerequisite mastery thresholds. Wrong-answer explanations are grounded in your own uploaded notes via RAG before falling back to general CS knowledge.

`FastAPI · SQLite · ChromaDB · Groq · React`

**[Source](https://github.com/VATSALSHARMA1511/Vertex-DSA-AI)**

<br/>

## Stack

```
Backend      FastAPI · Python · Node.js
Data         PostgreSQL · Redis · SQLite · ChromaDB
AI / ML      RAG pipelines · sentence-transformers · Groq · BKT
Frontend     React · Vite · Tailwind CSS
Infra        Docker · Railway · Render · Vercel · GitHub Actions
```

<br/>

## Currently

- Wiring hybrid search into Veridect's `check_claim` pipeline
- Preparing for placement cycles at product-focused teams — backend and AI systems roles

<br/>

<div align="center">
  <sub>Vatsal Sharma · VIT Vellore</sub>
</div>
