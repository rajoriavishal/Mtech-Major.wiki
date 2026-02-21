# High Level Steps

1. AI-Optimized SQL Views
2. Text Projection Layer
3. Embedding Pipeline
4. Vector Indexing (pgvector)
5. Hybrid Retrieval Engine


Good move. Before scaling further, we formalize what we’ve learned and what is now stable.

This documentation becomes part of your system design record.

---

# 📘 PHASE 2 — STEP 2A

## AI Trial Index Construction (Finalized)

---

# 🔎 Key Findings (Schema & Data Behavior)

### 1️⃣ AACT Schema Version Behavior

* `ctgov.studies` does **not** use an internal numeric `id` key.
* `nct_id` is the primary relational key across tables.
* All joins to results tables must use `nct_id`.

---

### 2️⃣ study_type Values Are Uppercase

Valid values include:

* `INTERVENTIONAL`
* `OBSERVATIONAL`
* `EXPANDED_ACCESS`

Filters must use exact uppercase string matching.

---

### 3️⃣ overall_status Values Are Uppercase

Examples:

* `COMPLETED`
* `TERMINATED`
* `RECRUITING`
* `APPROVED_FOR_MARKETING`

String filters must match exact casing.

---

### 4️⃣ Results Presence Is Best Determined via `result_groups`

* `result_groups` reliably indicates posted results.
* `outcome_measurements` alone is not sufficient to determine results availability.
* `result_groups.nct_id` is the correct linking column.

---

### 5️⃣ High-Signal Dataset Size

From AACT:

* Total INTERVENTIONAL trials: **434,350**
* INTERVENTIONAL trials with results: **71,784**

This subset is:

* Large enough for strong protocol intelligence
* Small enough for efficient embedding on local hardware
* Ideal foundation for RAG layer

---

### 6️⃣ Correct Indexing Strategy

The AI backbone must:

* Filter by INTERVENTIONAL
* Require existence in `result_groups`
* Avoid unnecessary status restrictions
* Be indexed on `nct_id`, `phase`, `overall_status`, `enrollment`

---

# 📂 Final Working Queries (In Execution Order)

Below are all SQL commands that successfully established the AI Trial Index.

---

## 1️⃣ Confirm Available study_type Values

```sql
SELECT DISTINCT study_type
FROM ctgov.studies;
```

---

## 2️⃣ Confirm Available overall_status Values

```sql
SELECT DISTINCT overall_status
FROM ctgov.studies;
```

---

## 3️⃣ Count INTERVENTIONAL Trials

```sql
SELECT COUNT(*)
FROM ctgov.studies
WHERE study_type = 'INTERVENTIONAL';
```

---

## 4️⃣ Count Trials With Results

```sql
SELECT COUNT(DISTINCT nct_id)
FROM ctgov.result_groups;
```

---

## 5️⃣ Count INTERVENTIONAL Trials With Results

```sql
SELECT COUNT(DISTINCT s.nct_id)
FROM ctgov.studies s
JOIN ctgov.result_groups r
ON s.nct_id = r.nct_id
WHERE s.study_type = 'INTERVENTIONAL';
```

Result: **71,784**

---

## 6️⃣ Create AI Trial Index (Filtered Core Dataset)

```sql
CREATE TABLE ai_trial_index AS
SELECT
    s.nct_id,
    s.phase,
    s.study_type,
    s.enrollment,
    s.overall_status,
    s.start_date,
    s.completion_date
FROM ctgov.studies s
JOIN ctgov.result_groups r
    ON s.nct_id = r.nct_id
WHERE s.study_type = 'INTERVENTIONAL'
GROUP BY
    s.nct_id,
    s.phase,
    s.study_type,
    s.enrollment,
    s.overall_status,
    s.start_date,
    s.completion_date;
```

---

## 7️⃣ Add Core Indexes

```sql
CREATE INDEX idx_ai_trial_nct
ON ai_trial_index (nct_id);

CREATE INDEX idx_ai_trial_phase
ON ai_trial_index (phase);

CREATE INDEX idx_ai_trial_status
ON ai_trial_index (overall_status);

CREATE INDEX idx_ai_trial_enrollment
ON ai_trial_index (enrollment);
```

---

## 8️⃣ Confirm Final Dataset Size

```sql
SELECT COUNT(*) FROM ai_trial_index;
```

Result: **71,784**

---

# ✅ Outcome of Step 2A

You now have:

* A clean, high-signal trial dataset
* 71k interventional trials with results
* Proper relational joins
* Correct case-sensitive filters
* Indexed backbone for hybrid retrieval
* Hardware-friendly scale for embedding

This table becomes:

> The structured filter foundation of your AI Data Layer.

---

Next phase:

**Step 2B — Enrich ai_trial_index with condition arrays and intervention type arrays for hybrid filtering.**

When you’re ready, we proceed.







-----
#Last Section
Next Steps After above 5 steps completed
NEXT PHASE AFTER THIS

Once vector search works, we build:
Hybrid SQL + Vector query
LLM reasoning layer
JSON schema enforcement
API layer