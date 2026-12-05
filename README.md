# AI & Enterprise Automation Portfolio

A curated collection of production-ready automation workflows, AI agent pipelines, and business integration specs built primarily using **n8n**, **LLM integrations**, and enterprise software APIs.

---

## 🏗️ Architecture & Operational Philosophy

All automation workflows in this repository are built around core enterprise principles:

* **Strict Determinism & Governance:** AI components are strictly isolated to structured data extraction and draft generation. Critical business operations, downstream database writes, and external communications are always governed by explicit rule-based gatekeeping.
* **Human-in-the-Loop (HITL) Validation:** High-stakes workflows incorporate mandatory approval steps via Slack, chat interfaces, or webhooks before external payloads are dispatched or sensitive lookups execute.
* **"One Node, One Task" Isolation:** Modular node design ensures decoupled execution, simplified logging, precise error handling, and robust fault tolerance.
* **Data Privacy & Compliance (GDPR / Minimal Risk):** Data pipelines are designed with data minimization, input/output guardrails, and payload anonymization prior to external API consumption.

---

## 📂 Repository Structure & Projects

Each automation project is organized in its own self-contained folder containing its exported n8n `workflow.json`, architecture screenshots, and formal system specification PDFs.

```text
.
├── account-lookup-with-context/       # Linear CRM enrichment & Slack executive digest
├── agent-manual-loop-workflow/        # Explicit multi-step agent loop with safety caps
├── enquiry-ingestion-automation/      # Multi-channel order ingestion & HITL validation
├── guardrailed-rag-hitl-agent/        # Dual-guardrail RAG assistant with HITL tool gating
├── hybrid-rag-intent-routing-agent/   # Hybrid intent classifier + Qdrant RAG & API router
├── lead-routing-with-gemini/          # Inbound lead extraction, priority scoring & routing
├── ticket-triage/                     # Risk-gated customer support classification & escalation
├── tier-aware-brief-workflow/         # Tier-based account routing & token optimization
└── README.md                          # Main portfolio overview
