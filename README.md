# ⚡ PalyamIQ EnterpriseOps

### AI-native ERP Intelligence Layer for Odoo 19 CE

**Live risk scoring · Autonomous remediation triggers · Production-grade observability**

[![Status](https://img.shields.io/badge/Status-Research%20Prototype-blue)](https://palyamiq.com)
[![Odoo](https://img.shields.io/badge/Odoo-19%20CE-875A7B)](https://www.odoo.com)
[![Brand](https://img.shields.io/badge/Brand-PalyamIQ-black)](https://palyamiq.com)

---

## 🎯 What This Is

A **production-pattern POC** that demonstrates how to augment **Odoo 19 Community Edition** with an external **AI Intelligence Layer** — without modifying Odoo core.

It layers on:
- 🔮 Real-time operations risk scoring
- 🤖 AI-assisted diagnostics & remediation triggers
- 📊 Supplier risk intelligence
- 📈 Full API observability (Prometheus + Grafana)

> **Design principle:** Odoo remains untouched. All intelligence lives in the backend layer, connected via Odoo's standard ORM/JSON-RPC read patterns.

---

## 📋 Requirements Addressed

| Business Pain Point | How This POC Solves It |
|---------------------|------------------------|
| **ERP lacks predictive risk visibility** | AI Operations Hub calculates SLA breach risk scores per operation (POs, Shipments, MOs, Invoices, Tickets) |
| **Stuck workflows drain revenue** | Auto-Remediate trigger simulates autonomous escalation from *Stuck / Bottleneck* → *Running* with AI reasoning |
| **Supplier risk is reactive** | Procurement Intelligence scores suppliers on delivery %, quality, price, and geopolitical/financial risk |
| **Zero observability on ERP integrations** | Every backend call is instrumented with Prometheus metrics and visualized in Grafana |
| **Ops teams need NL access** | AI Copilot accepts plain-English questions about inventory, operations, and supplier health |

---

## 🔌 Inputs

| Source | Data | Role |
|--------|------|------|
| **Odoo 19 CE** | Purchase Orders, Shipments, Manufacturing Orders, Invoices, Support Tickets | Transactional backbone |
| **Backend (Intelligence)** | Computed risk scores, anomaly flags, SLA predictions | Intelligence & API layer |
| **Ops Command Center** | Real-time polling every 15s | Web-based command center for Ops Managers |
| **User Queries** | Natural language (e.g., *"Why are inventory shortages happening?"*) | Routed through mock-LLM pipeline |
| **Prometheus Scraping** | `http_requests_total`, process metrics | Observability ingestion |

---

## 🏗️ Architecture

Odoo 19 CE ──▶ Backend (Intelligence) ──┬──▶ Ops Command Center ──▶ Ops Manager
                                      │
                                      └──▶ Prometheus ──▶ Grafana

---

## 📸 Screenshots

### 01 — AI Operations Hub (Odoo 19 CE)
Live operations table with SLA risk scores, anomaly flags, and priority tiers.

<div align="center">
  <img src="docs/screenshot-01-odoo-operations-hub.png" width="90%" />
</div>

---

### 02 — React Command Center
Real-time dashboard: stat cards, workflow distribution chart, live operations stream, and operational action triggers.

<div align="center">
  <img src="docs/screenshot-02-react-dashboard.png" width="90%" />
</div>

---

### 03 — Backend Swagger — Live Operations API
Swagger UI proving the API is live and returning real JSON from the intelligence layer.

<div align="center">
  <img src="docs/screenshot-03-fastapi-swagger.png" width="90%" />
</div>

---

### 04 — Prometheus Target Health
Backend actively scraped and **UP**. Prometheus self-monitoring **UP**.

> ⚠️ *Odoo 19 CE does not expose a native `/metrics` endpoint, so the Odoo target shows DOWN. Observability is correctly implemented at the backend intelligence layer.*

<div align="center">
  <img src="docs/screenshot-04-prometheus-targets.png" width="90%" />
</div>

---

### 05 — Grafana Metrics Dashboard
`PalyamIQ EnterpriseOps Metrics` dashboard visualizing `http_requests_total` with endpoint-level breakdown.

<div align="center">
  <img src="docs/screenshot-05-grafana-metrics.png" width="90%" />
</div>

---

### 06 — Procurement Intelligence
Supplier risk card showing performance metrics, AI Risk Score (87%), and actionable AI recommendation.

<div align="center">
  <img src="docs/screenshot-06-odoo-remediate.png" width="90%" />
</div>

---

### 07 — AI Copilot
Natural language query (*"Why are inventory shortages happening?"*) with structured ERP intelligence response.

<div align="center">
  <img src="docs/screenshot-07-ai-copilot.png" width="90%" />
</div>

---

## ⚠️ Honest Disclaimers

<details>
<summary><b>Click to expand — what is real vs. simulated in this POC</b></summary>

| Topic | Truth |
|-------|-------|
| **LLM / AI** | The AI Copilot uses a **mock-LLM pipeline** for cost control. Responses are rule-based and deterministic, not from a live OpenAI/Claude API. Intentional for a zero-cost, reproducible demo. |
| **Odoo 19 CE Limitations** | Odoo Community Edition does not ship with a Prometheus `/metrics` endpoint. The POC does not hack Odoo to add one; observability is architected at the backend boundary instead. |
| **Auto-Remediate** | The "Auto-Remediate" button triggers a status state change + AI reasoning text. It does not actually modify upstream supplier contracts or logistics systems in this prototype. |
| **Data Freshness** | The React frontend polls every 15 seconds. This is a POC refresh rate; production would use WebSockets or server-sent events. |

</details>

---

## ✅ What This Proves

1. **Odoo 19 CE can be augmented, not replaced.** An external intelligence layer adds AI risk scoring without touching Odoo core.
2. **Full-stack observability is achievable.** Prometheus + Grafana on a backend gives Datadog-level metrics without vendor lock-in.
3. **ERP + AI Copilot is a viable product pattern.** Natural language access to operations data reduces analyst friction.

---

<div align="center">

**Built by [Mallikarjuna Kasu](https://github.com/Mallikarjuna-kasu)**  
[PalyamIQ](https://palyamiq.com) — Independent Technical Portfolio  
© 2026 PalyamIQ

</div>