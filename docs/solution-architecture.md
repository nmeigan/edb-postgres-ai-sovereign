# Solution Architecture — EDB Postgres AI Sovereign Data Platform

## Overview

EDB Postgres AI is a unified AI data platform built on PostgreSQL. It collapses the traditional three-tier AI architecture (operational DB → ETL → analytical platform → AI model) into a single, air-gappable execution layer.

---

## Layer Diagram

```
┌──────────────────────────────────────────────────────────────────────┐
│                    CLIENT / AI AGENT TIER                            │
│   Applications · REST APIs · AI Agents · Chatbots · Dashboards       │
└──────────────────────────────┬───────────────────────────────────────┘
                               │  sub-50ms round-trip
                               ▼
┌──────────────────────────────────────────────────────────────────────┐
│                   EDB POSTGRES AI — UNIFIED ENGINE                   │
│                                                                      │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐   │
│  │  TRANSACTIONAL   │  │   VECTOR / AI    │  │   ANALYTICAL     │   │
│  │    (OLTP)        │  │   LAYER          │  │   (WarehousePG)  │   │
│  │                  │  │                  │  │                  │   │
│  │ • Account ledger │  │ • pgvector HNSW  │  │ • Sub-second SQL │   │
│  │ • KYC records    │  │ • Agent Factory  │  │ • OLAP queries   │   │
│  │ • Payments       │  │ • Session memory │  │ • Real-time ML   │   │
│  │ • User state     │  │ • Semantic search│  │ • Aggregations   │   │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘   │
│                                                                      │
│  ┌───────────────────────────────────────────────────────────────┐   │
│  │              IN-DATABASE GOVERNANCE LAYER                    │   │
│  │  Data lineage · Access control · Audit trail · PII masking   │   │
│  └───────────────────────────────────────────────────────────────┘   │
└──────────────────────────────┬───────────────────────────────────────┘
                               │  Apache Iceberg / Parquet
                               │  (Zero ETL — open format sync)
                               │  Only for historical / heavy ML workloads
                               ▼
┌──────────────────────────────────────────────────────────────────────┐
│                    ANALYTICAL LAKEHOUSE (Optional)                   │
│              Databricks · Snowflake · Apache Spark                   │
│         Heavy batch ML training · Historical analytics               │
│         (Not for real-time agent decisions)                          │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Data Flow — Agentic AI Request

```
1. User submits request to AI agent (e.g. loan eligibility check)
2. Agent Factory intercepts → queries EDB Postgres AI natively
3. pgvector HNSW index returns semantic matches (<10ms)
4. Transactional tables checked for live account state (<5ms)
5. In-database governance validates access permissions
6. Agent generates decision and writes back to audit table
7. Total round-trip: <50ms — no external API call, no data movement
```

---

## Sovereign Deployment Architecture

```
┌─────────────────────────────────────────────────────────┐
│              SOVEREIGN PRIVATE DATA CENTRE               │
│         (On-premise · Air-gapped · No internet)          │
│                                                         │
│  ┌─────────────────────────────────────────────────┐    │
│  │             EDB Postgres AI Cluster             │    │
│  │  Primary · Standby · Read Replica               │    │
│  │  Automated failover · Auto-scaling              │    │
│  └─────────────────────────────────────────────────┘    │
│                                                         │
│  ┌────────────────┐  ┌────────────────┐                 │
│  │  Local LLM     │  │  Monitoring    │                 │
│  │  (Llama 3 /    │  │  & Observ.    │                 │
│  │   Mistral)     │  │  (Prometheus)  │                 │
│  └────────────────┘  └────────────────┘                 │
│                                                         │
│  No connections to: AWS · Azure · GCP · HuggingFace     │
│  No telemetry sent to vendor control planes             │
└─────────────────────────────────────────────────────────┘
```

---

## Memory and Compute Profile

| Component | Memory | Compute | Notes |
|-----------|--------|---------|-------|
| EDB Postgres AI (base) | 32–64 GB RAM | 8–16 vCPU | Scales horizontally |
| pgvector index (HNSW) | +4–16 GB per million vectors | CPU-intensive at build time | Query is sub-10ms |
| Agent Factory runtime | +4 GB RAM | Low steady-state | Burst on agent invocation |
| Local LLM (Llama 3 8B) | 8 GB VRAM (GPU) or 24 GB RAM (CPU) | GPU preferred | Classification/routing |
| WarehousePG | Shared with main instance | CPU-intensive for aggregations | |

---

## Enterprise Scale Pattern — GCC / Southeast Asia Banks

**Tier 1 bank (2M+ customers, real-time AI):**
- 3-node EDB Postgres AI cluster (primary + 2 replicas)
- pgvector index: ~50M customer interaction vectors
- Agent Factory: fraud detection + credit scoring + customer service
- WarehousePG: regulatory reporting without ETL hop
- Apache Iceberg sync to Databricks: nightly for ML model retraining
- Air-gapped deployment in sovereign data centre (e.g. SCBC in KSA, Equinix SG)

**Key regulatory checkpoints:**
- SAMA: all customer financial data stays in-kingdom, no US cloud control plane
- MAS TRM: audit trail in-database, demonstrable data control
- BNM RMiT: technology risk framework compliance via in-database governance
- ADGM: sovereign processing, CBUAE alignment

---

## Why Not Snowflake / Databricks for This Pattern

| Requirement | Snowflake | Databricks | EDB Postgres AI |
|-------------|-----------|------------|-----------------|
| Sub-50ms transactional reads | ❌ | ❌ | ✅ |
| Air-gapped on-premise | ❌ SaaS only | ❌ SaaS only | ✅ |
| No US cloud control plane | ❌ | ❌ | ✅ |
| Oracle migration path | ❌ | ❌ | ✅ |
| In-database AI governance | ❌ | Partial | ✅ |
| Petabyte ML training | ✅ | ✅ | ❌ (use Iceberg bridge) |

---

## Reference

- EDB Blueprints (validated architectures): https://www.enterprisedb.com/blueprints
- Agent Factory demo: https://www.enterprisedb.com/demos/agent-factory
- Book: *Building a Data and AI Platform with PostgreSQL* (O'Reilly) — Tom Taulli, Benjamin Anderson & Jozef de Vries
- EDB Postgres AI event recording: *Era of Agentic AI Data with EDB Postgres AI* (June 25, 2026)
