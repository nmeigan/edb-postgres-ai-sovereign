# Data Residency Is Not Data Sovereignty — EDB Postgres AI Sovereign Architecture

**The AI platform gap every regulated enterprise in the GCC, Singapore, and Malaysia is missing.**

---

> ⚠️ **Disclaimer:** This repository is for educational and informational purposes only. All architecture patterns, code examples, and configurations are provided as-is. Always validate against your organisation's security, compliance, and risk policies before implementation. Back up all data before making changes. The author accepts no liability for any outcomes arising from use of this material.

---

## What This Is

| Capability | Description |
|------------|-------------|
| Sovereign AI Architecture | Pattern for deploying inference at the transactional layer — air-gapped, no cloud dependency |
| EDB Postgres AI Reference | Architecture breakdown for EDB's unified AI data platform |
| Regulatory Mapping | SAMA · MAS · BNM · ADGM compliance alignment |
| Migration Path | Oracle / MSSQL System of Record replacement pattern |
| Zero ETL Design | Apache Iceberg / Parquet bridge to analytical lakehouses |

---

## Why This Matters — Strategic Context

Three problems every Tier 1 bank in the GCC and Southeast Asia faces when adopting AI:

**1. Data Residency ≠ Data Sovereignty**
AWS UAE and Azure Southeast Asia host data in-region. But both are US-headquartered corporations. Under the US CLOUD Act, the US government can compel them to hand over data regardless of geography. A regional data centre does not resolve this legal exposure.

**2. Agentic AI Needs Sub-50ms Access to Operational Data**
Current "extract and centralise" patterns move transactional data to a cloud lakehouse for AI processing. By the time data arrives, it's stale. Real-time fraud detection, credit decisions, and customer AI agents cannot tolerate that latency.

**3. Legacy Oracle / MSSQL Blocks the AI Roadmap**
Most regulated enterprises sit on Oracle or MSSQL systems of record. These sit outside the AI stack entirely. Without migration or integration, agents cannot reason over live ledger data.

---

## Architecture Overview

```
CLIENT APPLICATIONS / AI AGENTS
           │
           ▼  (sub-50ms — Real-Time AI Decisions)
┌──────────────────────────────────────────────┐
│              EDB POSTGRES AI                 │
│   ┌──────────┐ ┌─────────────┐ ┌──────────┐ │
│   │ pgvector │ │Agent Factory│ │WarehouseP│ │
│   │  HNSW    │ │  (Runtime)  │ │    G     │ │
│   └──────────┘ └─────────────┘ └──────────┘ │
│                                              │
│   Transactional + Vector + Analytical        │
│   Air-gapped · On-premise · Sovereign        │
└──────────────────┬───────────────────────────┘
                   │  Apache Iceberg / Parquet
                   │  (Zero ETL sync — open format)
                   ▼
┌──────────────────────────────────────────────┐
│          ANALYTICAL LAKEHOUSE                │
│      Databricks / Snowflake / Spark          │
│   (Heavy ML training on historical data)     │
│   (NOT for real-time agent decisions)        │
└──────────────────────────────────────────────┘
```

---

## The Core Insight

The prevailing enterprise AI pattern moves data UP to a cloud AI platform. EDB inverts this: the model comes DOWN to the operational data.

From the EDB Postgres AI live event (June 25, 2026):
> *"AI is brought to the point where data is born — the transactional system — not the hyperscaler that requires ETL."*

This is architecturally consequential because:
- Snowflake and Databricks are analytical engines — optimised for batch, not sub-millisecond transactional writes
- SaaS cloud platforms maintain control plane connections that violate air-gap requirements
- Per-token / serverless compute billing explodes under real-time agent usage at banking scale

---

## Quick Start

```bash
# Clone repo
git clone https://github.com/nmeigan/edb-postgres-ai-sovereign
cd edb-postgres-ai-sovereign

# Review architecture docs
cat docs/solution-architecture.md

# Review setup guide
cat docs/SOP-setup-guide.md
```

See [docs/SOP-setup-guide.md](docs/SOP-setup-guide.md) for the full phase-by-phase setup walkthrough.

---

## Stack

| Component | Tool | Purpose |
|-----------|------|---------|
| Core Engine | EDB Postgres AI | Transactional + vector + analytical in one |
| Vector Search | pgvector (HNSW index) | Semantic search inside the database |
| Agentic Runtime | Agent Factory | AI agents with native DB access |
| Analytics | WarehousePG | Sub-second analytical queries on operational data |
| Open Format | Apache Iceberg / Parquet | Zero-ETL sync to external lakehouses |
| Legacy Migration | EDB Oracle Compatibility | PL/SQL → Postgres migration path |

---

## Regulatory Alignment

| Regulator | Jurisdiction | EDB Advantage |
|-----------|-------------|---------------|
| SAMA | Saudi Arabia | Air-gapped on-premise — no US cloud control plane |
| MAS | Singapore | TRM-compliant data control with full audit trail |
| BNM | Malaysia | Risk Management in Technology framework alignment |
| ADGM | Abu Dhabi | Sovereign data processing, no external data movement |

---

## Reference: Building a Data and AI Platform with PostgreSQL

*O'Reilly Publication — Tom Taulli, Benjamin Anderson & Jozef de Vries*

16 fault lines that break AI builds. Most are not model failures. They are data proximity failures:
- Governance gaps at the source
- Broken data lineage across ETL hops
- Data quality problems at the point of collection
- Distance between AI agent and operational data

The book validates the core architectural thesis: the constraint on agentic AI in regulated environments is not compute, not the model — it is the distance between the agent and the data it needs to act on.

---

## Author

**Enun Ismath Naina Mohamed**
CDAO · CTO · Enterprise AI Architect

[LinkedIn](https://www.linkedin.com/in/enun) · [GitHub](https://github.com/nmeigan)

*UAE · KSA · Singapore · Malaysia — Financial Services · Enterprise AI*

---

## License

MIT License. See disclaimer at top of this file. Educational and informational use only.
