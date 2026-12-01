# SME Marketing Funnel & ROI Auditor

An AI Agent built as a modular **Claude Skill** designed to automate recurring digital marketing performance audits for Small and Medium-sized Enterprises (SMEs). 

Instead of relying on superficial "vanity metrics" (likes, views, followers), this agent processes raw campaign data, calculates core financial and funnel KPIs, pinpoints exact conversion bottlenecks, drafts immediate corrective actions, and enforces a mandatory **human-in-the-loop** control gate before any budget reallocation.

---

## 🎯 The Problem
Most SMEs actively run digital campaigns across social media and search, yet evaluate performance manually or through vanity metrics. Without structured controlling, businesses often continue funding unprofitable ads or misdiagnose whether a leak is caused by poor ad messaging (top-of-funnel) or landing page/pricing friction (bottom-of-funnel).

## ⚙️ How It Works (4-Step Workflow)
When provided with raw campaign metrics (spend, impressions, clicks, likes, orders, revenue), the agent executes a deterministic 4-step audit:

1. **Funnel & Financial Audit Table:** Computes `CTR (%)`, `Conversion Rate (%)`, `CAC (€)`, and `ROI (%)` with explicit formulas, assigns a clear status (`PROFITABLE`, `MARGINAL`, or `UNPROFITABLE - PAUSE`), and isolates vanity metrics.
2. **Bottleneck Diagnosis:** Pinpoints where the customer journey leaks across **Awareness → Consideration → Decision** using the thresholds defined in `references/benchmarks.md`.
3. **Actionable Outputs (System that Acts):** Generates 2 ready-to-use ad copy variations with CTAs for top-of-funnel leaks, or a 3-point landing-page/pricing fix checklist for bottom-of-funnel leaks, plus 1 post-purchase retention/advocacy action (Stages 4–5).
4. **Human-in-the-Loop Control Gate:** Flags 2–3 mandatory business checks (e.g., actual gross margin/COGS, inventory capacity, multi-channel attribution) that a human manager must verify before acting.

> **Anti-Hallucination Guardrail:** If critical financial data (such as revenue or ad spend) is omitted, the agent refuses to fabricate figures, outputs `[MISSING]`, computes only valid metrics, and requests the missing inputs.

---

## 🚀 Quick Start (Using with Claude)

1. Download or clone this repository.
2. Open **Claude** and create a new **Skill** (or a **Claude Project**).
3. Upload `SKILL.md` and `references/benchmarks.md` to the Skill/Project knowledge base.
4. Paste any raw campaign metrics (or copy one of the 3 synthetic scenarios from `test_scenarios_and_runs.md`) to run an instant audit.

---

## 🧪 Validation & Demo
The agent has been tested against 3 controlled, 100% fictional SME scenarios producing distinct outcomes:
* **Test 1 (`UNPROFITABLE - PAUSE`):** Exposes a vanity-metrics trap and diagnoses a bottom-of-funnel conversion leak.
* **Test 2 (`MISSING DATA`):** Demonstrates strict anti-hallucination behavior using `[MISSING]` flags.
* **Test 3 (`PROFITABLE`):** Validates positive ROI, flags diminishing-returns/margin guardrails, and shifts focus to retention & referrals.

---

## ⚠️ Limitations & Governance
* **Arithmetic & Attribution:** LLM calculations should always be cross-checked against ERP/accounting figures, and platform-reported conversions do not capture offline or multi-touch attribution.
* **Gross Margin Blindness:** Positive campaign ROI based on gross revenue does not guarantee net profit without factoring in Cost of Goods Sold (COGS) and fulfillment costs.
* **Data Privacy:** All test scenarios in this repository use 100% fictional data. Real business data should only be processed under enterprise zero-data-retention environments.

---

*Developed as an individual AI-in-Management project for the course "Introduction to Business Administration" (Department of Accounting & Finance, Athens University of Economics and Business).*
