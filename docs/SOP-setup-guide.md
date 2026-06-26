# SOP — EDB Postgres AI Sovereign Setup Guide

## Overview

Phase-by-phase guide to evaluating and deploying EDB Postgres AI in a regulated enterprise environment. Based on the EDB Postgres AI live event (June 25, 2026) and *Building a Data and AI Platform with PostgreSQL* (O'Reilly).

---

## Phase 1 — Evaluate (Week 1)

### 1.1 Access EDB Resources

```
Validated blueprints:    https://www.enterprisedb.com/blueprints
Agent Factory demo:      https://www.enterprisedb.com/demos/agent-factory
On-demand training:      https://www.enterprisedb.com/training/on-demand
Reference book:          Building a Data and AI Platform with PostgreSQL (O'Reilly)
```

### 1.2 Architecture Decision Checklist

Before committing to EDB Postgres AI, answer:

| Question | If Yes → | If No → |
|----------|----------|---------|
| Do you require air-gapped deployment? | EDB is likely required | Cloud alternatives viable |
| Does your regulator prohibit US cloud control planes? | EDB is required | Risk assess alternatives |
| Do you need sub-50ms AI decisions on live transactional data? | EDB wins | Databricks/Snowflake viable |
| Are you migrating from Oracle/MSSQL? | EDB has native migration path | PostgreSQL-compatible alternatives |
| Is per-token API billing unsustainable at your scale? | EDB local inference saves cost | Cloud AI APIs viable |

### 1.3 Regulatory Mapping

| Regulator | Key Requirement | EDB Solution |
|-----------|----------------|--------------|
| SAMA (KSA) | Data localisation for financial records | Air-gapped on-premise deployment |
| MAS (SGP) | Demonstrable data control per TRM | In-database governance + audit |
| BNM (MYS) | Technology risk management framework | Sovereign deployment + lineage |
| ADGM (UAE) | Sovereign data processing | No external data movement |
| GDPR (UK/EU) | Data minimisation + right to erasure | In-database PII masking |

---

## Phase 2 — Proof of Concept (Weeks 2–4)

### 2.1 Install EDB Postgres AI (Self-Hosted)

```bash
# EDB provides RPM/DEB packages — contact EDB for enterprise trial
# Documentation: https://www.enterprisedb.com/docs

# Example: PostgreSQL base with EDB extensions
sudo apt-get install -y edb-postgresai-17

# Enable pgvector
CREATE EXTENSION vector;

# Verify Agent Factory extension
SELECT * FROM pg_available_extensions WHERE name LIKE '%agent%';
```

### 2.2 Create Vector Index (HNSW)

```sql
-- Create table with vector column
CREATE TABLE customer_embeddings (
    customer_id BIGINT PRIMARY KEY,
    embedding VECTOR(1536),
    metadata JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Build HNSW index for sub-10ms similarity search
CREATE INDEX ON customer_embeddings
USING hnsw (embedding vector_cosine_ops)
WITH (m = 16, ef_construction = 64);

-- Query: find top-5 similar customers
SELECT customer_id, metadata,
       1 - (embedding <=> '[0.1, 0.2, ...]'::vector) AS similarity
FROM customer_embeddings
ORDER BY embedding <=> '[0.1, 0.2, ...]'::vector
LIMIT 5;
```

### 2.3 Configure Agent Factory

```sql
-- Register an AI agent (EDB Agent Factory)
SELECT agent_factory.create_agent(
    agent_name := 'fraud_detection_agent',
    model_endpoint := 'http://localhost:11434/v1',  -- local Ollama
    system_prompt := 'You are a fraud detection specialist...',
    allowed_tables := ARRAY['transactions', 'customer_embeddings', 'audit_log']
);
```

### 2.4 Common Errors and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `extension "vector" does not exist` | pgvector not installed | `apt install postgresql-17-pgvector` |
| HNSW index build OOM | Insufficient shared_buffers | Increase `shared_buffers` to 25% RAM |
| Agent Factory timeout | Local LLM response too slow | Use smaller model or increase timeout |
| SSL verification error | Corporate proxy / cert | Add cert to system trust store |

---

## Phase 3 — Production Deployment (Month 2)

### 3.1 High Availability Configuration

```ini
# postgresql.conf — Primary
wal_level = replica
max_wal_senders = 5
synchronous_standby_names = 'standby1'
```

```ini
# postgresql.conf — Standby
hot_standby = on
recovery_target_timeline = 'latest'
```

### 3.2 Zero ETL Sync to Analytical Lakehouse

```sql
-- Configure Apache Iceberg export for Databricks/Snowflake
-- EDB uses pg_lakehouse extension for Iceberg/Parquet sync
CREATE FOREIGN DATA WRAPPER iceberg_wrapper
    HANDLER iceberg_fdw_handler;

-- Export transactional tables to Iceberg format nightly
-- This enables Databricks to read without ETL
SELECT pg_lakehouse.export_to_iceberg(
    source_table := 'transactions',
    target_path := 's3a://your-bucket/iceberg/transactions/',
    partition_by := 'date_trunc(''day'', created_at)'
);
```

### 3.3 In-Database Governance

```sql
-- Row-level security for PII
ALTER TABLE customer_records ENABLE ROW LEVEL SECURITY;

CREATE POLICY pii_access_policy ON customer_records
    FOR SELECT
    USING (
        current_setting('app.user_role') = 'compliance'
        OR customer_id = current_setting('app.customer_id')::BIGINT
    );

-- Audit trail (immutable log)
CREATE TABLE audit_log (
    id BIGSERIAL PRIMARY KEY,
    table_name TEXT,
    operation TEXT,
    user_id TEXT,
    timestamp TIMESTAMPTZ DEFAULT NOW(),
    old_data JSONB,
    new_data JSONB
);
```

---

## Troubleshooting Table

| Symptom | Investigation | Resolution |
|---------|--------------|------------|
| Agent response >50ms | Check pgvector index usage | `EXPLAIN ANALYZE` + verify HNSW index is used |
| Replication lag >10s | Check WAL sender | `pg_stat_replication` view |
| pgvector OOM | Embedding dimension too large | Use 384-dim models for low-VRAM environments |
| Oracle migration errors | PL/SQL compatibility gaps | Use EDB Migration Toolkit + compatibility layer |
| Local LLM slow | Model too large for VRAM | Switch to Phi-3 Mini (2.2GB) for <4GB VRAM |

---

## Reference Architecture Links

- EDB Postgres AI Blueprints: https://www.enterprisedb.com/blueprints
- EDB Sovereign AI page: https://www.enterprisedb.com/what-is-sovereign-ai-data-sovereignty
- Agent Factory demo: https://www.enterprisedb.com/demos/agent-factory
- O'Reilly book resources: https://www.enterprisedb.com/resources/building-a-data-and-ai-platform-with-postgresql
