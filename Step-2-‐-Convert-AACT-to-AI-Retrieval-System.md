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


<html>
<body>
<!--StartFragment--><html><head></head><body><p>Perfect. These counts are exactly what we want.</p><p>You now have:</p><ul><li><p><strong>71,784 trials</strong> (high-signal corpus)</p></li><li><p><strong>598,726 endpoint blocks</strong> (~8.3 endpoints per trial)</p></li><li><p>One-to-one blocks for eligibility, narrative, design, results</p></li></ul><p>This is a strong AI-ready substrate.</p><p>Now I’m going to document <strong>all corrected and improved Phase 2 SQL steps</strong> cleanly and in order. This becomes your official Phase 2 data layer spec.</p><p>No ambiguity.</p><hr><h1>📘 PHASE 2 — STEP 2</h1><h2>AI Semantic Block Construction (Finalized &amp; Corrected)</h2><hr><h1>🔹 STEP 2A — AI Trial Index (High-Signal Core)</h1><h3>Purpose</h3><p>Create filtered structured backbone:</p><ul><li><p>INTERVENTIONAL</p></li><li><p>Has results (exists in <code inline="">result_groups</code>)</p></li></ul><hr><h3>1️⃣ Create Core Trial Index</h3><pre><code class="language-sql">CREATE TABLE ai_trial_index AS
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
</code></pre><hr><h3>2️⃣ Add Structured Indexes</h3><pre><code class="language-sql">CREATE INDEX idx_ai_trial_nct
ON ai_trial_index (nct_id);

CREATE INDEX idx_ai_trial_phase
ON ai_trial_index (phase);

CREATE INDEX idx_ai_trial_status
ON ai_trial_index (overall_status);

CREATE INDEX idx_ai_trial_enrollment
ON ai_trial_index (enrollment);
</code></pre><hr><h3>3️⃣ Confirm Size</h3><pre><code class="language-sql">SELECT COUNT(*) FROM ai_trial_index;
</code></pre><p>Expected: <strong>71,784</strong></p><hr><h1>🔹 STEP 2B — Endpoint Semantic Blocks</h1><h3>Purpose</h3><p>One row per endpoint. High granularity for similarity search.</p><hr><pre><code class="language-sql">CREATE TABLE ai_endpoint_blocks AS
SELECT
    o.nct_id,
    o.id AS outcome_id,
    o.outcome_type,
    o.title,
    o.description,
    o.time_frame,
    o.population,
    o.units,
    o.param_type,
    o.dispersion_type
FROM ctgov.outcomes o
JOIN ai_trial_index t
    ON o.nct_id = t.nct_id;
</code></pre><hr><h3>Confirm Size</h3><pre><code class="language-sql">SELECT COUNT(*) FROM ai_endpoint_blocks;
</code></pre><p>Your result: <strong>598,726</strong></p><p>Perfect.</p><hr><h1>🔹 STEP 2C — Eligibility Semantic Blocks</h1><pre><code class="language-sql">CREATE TABLE ai_eligibility_blocks AS
SELECT
    e.nct_id,
    e.criteria,
    e.population,
    e.minimum_age,
    e.maximum_age,
    e.gender
FROM ctgov.eligibilities e
JOIN ai_trial_index t
    ON e.nct_id = t.nct_id;
</code></pre><hr><h3>Confirm</h3><pre><code class="language-sql">SELECT COUNT(*) FROM ai_eligibility_blocks;
</code></pre><p>Your result: <strong>71,784</strong></p><hr><h1>🔹 STEP 2D — Narrative Semantic Blocks (Corrected)</h1><p>⚠ Fix applied: <code inline="">brief_summary</code> comes from <code inline="">brief_summaries</code> table.</p><hr><pre><code class="language-sql">CREATE TABLE ai_narrative_blocks AS
SELECT
    s.nct_id,
    s.brief_title,
    s.official_title,
    s.baseline_population,
    bs.description AS brief_summary,
    dd.description AS detailed_description
FROM ctgov.studies s
LEFT JOIN ctgov.brief_summaries bs
    ON s.nct_id = bs.nct_id
LEFT JOIN ctgov.detailed_descriptions dd
    ON s.nct_id = dd.nct_id
JOIN ai_trial_index t
    ON s.nct_id = t.nct_id;
</code></pre><hr><h3>Confirm</h3><pre><code class="language-sql">SELECT COUNT(*) FROM ai_narrative_blocks;
</code></pre><p>Your result: <strong>71,784</strong></p><hr><h1>🔹 STEP 2E — Study Design Semantic Blocks</h1><pre><code class="language-sql">CREATE TABLE ai_design_blocks AS
SELECT
    s.nct_id,
    s.phase,
    s.study_type,
    s.number_of_arms,
    s.number_of_groups,
    d.allocation,
    d.intervention_model,
    d.primary_purpose,
    d.masking,
    d.masking_description,
    d.intervention_model_description
FROM ctgov.studies s
LEFT JOIN ctgov.designs d
    ON s.nct_id = d.nct_id
JOIN ai_trial_index t
    ON s.nct_id = t.nct_id;
</code></pre><hr><h3>Confirm</h3><pre><code class="language-sql">SELECT COUNT(*) FROM ai_design_blocks;
</code></pre><p>Your result: <strong>71,784</strong></p><hr><h1>🔹 STEP 2F — Results Intelligence Blocks (Optimized Aggregation)</h1><p>⚠ Fix applied:</p><ul><li><p><code inline="">result_groups</code> uses <code inline="">id</code>, not <code inline="">result_group_id</code></p></li><li><p>Avoid join explosion via independent aggregation</p></li></ul><hr><pre><code class="language-sql">CREATE TABLE ai_results_blocks AS
SELECT
    t.nct_id,
    rg.result_groups_count,
    om.measured_outcomes,
    re.adverse_event_rows
FROM ai_trial_index t
LEFT JOIN (
    SELECT nct_id, COUNT(DISTINCT id) AS result_groups_count
    FROM ctgov.result_groups
    GROUP BY nct_id
) rg ON t.nct_id = rg.nct_id
LEFT JOIN (
    SELECT nct_id, COUNT(DISTINCT outcome_id) AS measured_outcomes
    FROM ctgov.outcome_measurements
    GROUP BY nct_id
) om ON t.nct_id = om.nct_id
LEFT JOIN (
    SELECT nct_id, COUNT(DISTINCT id) AS adverse_event_rows
    FROM ctgov.reported_events
    GROUP BY nct_id
) re ON t.nct_id = re.nct_id;
</code></pre><hr><h3>Confirm</h3><pre><code class="language-sql">SELECT COUNT(*) FROM ai_results_blocks;
</code></pre><p>Your result: <strong>71,784</strong></p><hr><h1>✅ Phase 2 Status Summary</h1><p>You now have:</p>
Table | Rows
-- | --
ai_trial_index | 71,784
ai_endpoint_blocks | 598,726
ai_eligibility_blocks | 71,784
ai_narrative_blocks | 71,784
ai_design_blocks | 71,784
ai_results_blocks | 71,784

<p>This is a clean, modular AI-ready data layer.</p><p>No giant joins.<br>No messy concatenations.<br>No over-embedding.</p><hr><h1>🚀 NEXT STEP — STEP 2C</h1><p>Now we design:</p><ul><li><p><code inline="">ai_embeddings</code> table</p></li><li><p>pgvector integration</p></li><li><p>Metadata model</p></li><li><p>HNSW indexing</p></li><li><p>Embedding pipeline architecture</p></li></ul><p>This is where your RAG engine officially begins.</p><p>Before we proceed:</p><p>Confirm:</p><p><code inline="">CREATE EXTENSION vector;</code></p><p>Has already been run successfully?</p><p>If yes, we move into embedding architecture.</p></body></html><!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment--><html><head></head><body><p>Perfect. These counts are exactly what we want.</p><p>You now have:</p><ul><li><p><strong>71,784 trials</strong> (high-signal corpus)</p></li><li><p><strong>598,726 endpoint blocks</strong> (~8.3 endpoints per trial)</p></li><li><p>One-to-one blocks for eligibility, narrative, design, results</p></li></ul><p>This is a strong AI-ready substrate.</p><p>Now I’m going to document <strong>all corrected and improved Phase 2 SQL steps</strong> cleanly and in order. This becomes your official Phase 2 data layer spec.</p><p>No ambiguity.</p><hr><h1>📘 PHASE 2 — STEP 2</h1><h2>AI Semantic Block Construction (Finalized &amp; Corrected)</h2><hr><h1>🔹 STEP 2A — AI Trial Index (High-Signal Core)</h1><h3>Purpose</h3><p>Create filtered structured backbone:</p><ul><li><p>INTERVENTIONAL</p></li><li><p>Has results (exists in <code inline="">result_groups</code>)</p></li></ul><hr><h3>1️⃣ Create Core Trial Index</h3><pre><code class="language-sql">CREATE TABLE ai_trial_index AS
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
</code></pre><hr><h3>2️⃣ Add Structured Indexes</h3><pre><code class="language-sql">CREATE INDEX idx_ai_trial_nct
ON ai_trial_index (nct_id);

CREATE INDEX idx_ai_trial_phase
ON ai_trial_index (phase);

CREATE INDEX idx_ai_trial_status
ON ai_trial_index (overall_status);

CREATE INDEX idx_ai_trial_enrollment
ON ai_trial_index (enrollment);
</code></pre><hr><h3>3️⃣ Confirm Size</h3><pre><code class="language-sql">SELECT COUNT(*) FROM ai_trial_index;
</code></pre><p>Expected: <strong>71,784</strong></p><hr><h1>🔹 STEP 2B — Endpoint Semantic Blocks</h1><h3>Purpose</h3><p>One row per endpoint. High granularity for similarity search.</p><hr><pre><code class="language-sql">CREATE TABLE ai_endpoint_blocks AS
SELECT
    o.nct_id,
    o.id AS outcome_id,
    o.outcome_type,
    o.title,
    o.description,
    o.time_frame,
    o.population,
    o.units,
    o.param_type,
    o.dispersion_type
FROM ctgov.outcomes o
JOIN ai_trial_index t
    ON o.nct_id = t.nct_id;
</code></pre><hr><h3>Confirm Size</h3><pre><code class="language-sql">SELECT COUNT(*) FROM ai_endpoint_blocks;
</code></pre><p>Your result: <strong>598,726</strong></p><p>Perfect.</p><hr><h1>🔹 STEP 2C — Eligibility Semantic Blocks</h1><pre><code class="language-sql">CREATE TABLE ai_eligibility_blocks AS
SELECT
    e.nct_id,
    e.criteria,
    e.population,
    e.minimum_age,
    e.maximum_age,
    e.gender
FROM ctgov.eligibilities e
JOIN ai_trial_index t
    ON e.nct_id = t.nct_id;
</code></pre><hr><h3>Confirm</h3><pre><code class="language-sql">SELECT COUNT(*) FROM ai_eligibility_blocks;
</code></pre><p>Your result: <strong>71,784</strong></p><hr><h1>🔹 STEP 2D — Narrative Semantic Blocks (Corrected)</h1><p>⚠ Fix applied: <code inline="">brief_summary</code> comes from <code inline="">brief_summaries</code> table.</p><hr><pre><code class="language-sql">CREATE TABLE ai_narrative_blocks AS
SELECT
    s.nct_id,
    s.brief_title,
    s.official_title,
    s.baseline_population,
    bs.description AS brief_summary,
    dd.description AS detailed_description
FROM ctgov.studies s
LEFT JOIN ctgov.brief_summaries bs
    ON s.nct_id = bs.nct_id
LEFT JOIN ctgov.detailed_descriptions dd
    ON s.nct_id = dd.nct_id
JOIN ai_trial_index t
    ON s.nct_id = t.nct_id;
</code></pre><hr><h3>Confirm</h3><pre><code class="language-sql">SELECT COUNT(*) FROM ai_narrative_blocks;
</code></pre><p>Your result: <strong>71,784</strong></p><hr><h1>🔹 STEP 2E — Study Design Semantic Blocks</h1><pre><code class="language-sql">CREATE TABLE ai_design_blocks AS
SELECT
    s.nct_id,
    s.phase,
    s.study_type,
    s.number_of_arms,
    s.number_of_groups,
    d.allocation,
    d.intervention_model,
    d.primary_purpose,
    d.masking,
    d.masking_description,
    d.intervention_model_description
FROM ctgov.studies s
LEFT JOIN ctgov.designs d
    ON s.nct_id = d.nct_id
JOIN ai_trial_index t
    ON s.nct_id = t.nct_id;
</code></pre><hr><h3>Confirm</h3><pre><code class="language-sql">SELECT COUNT(*) FROM ai_design_blocks;
</code></pre><p>Your result: <strong>71,784</strong></p><hr><h1>🔹 STEP 2F — Results Intelligence Blocks (Optimized Aggregation)</h1><p>⚠ Fix applied:</p><ul><li><p><code inline="">result_groups</code> uses <code inline="">id</code>, not <code inline="">result_group_id</code></p></li><li><p>Avoid join explosion via independent aggregation</p></li></ul><hr><pre><code class="language-sql">CREATE TABLE ai_results_blocks AS
SELECT
    t.nct_id,
    rg.result_groups_count,
    om.measured_outcomes,
    re.adverse_event_rows
FROM ai_trial_index t
LEFT JOIN (
    SELECT nct_id, COUNT(DISTINCT id) AS result_groups_count
    FROM ctgov.result_groups
    GROUP BY nct_id
) rg ON t.nct_id = rg.nct_id
LEFT JOIN (
    SELECT nct_id, COUNT(DISTINCT outcome_id) AS measured_outcomes
    FROM ctgov.outcome_measurements
    GROUP BY nct_id
) om ON t.nct_id = om.nct_id
LEFT JOIN (
    SELECT nct_id, COUNT(DISTINCT id) AS adverse_event_rows
    FROM ctgov.reported_events
    GROUP BY nct_id
) re ON t.nct_id = re.nct_id;
</code></pre><hr><h3>Confirm</h3><pre><code class="language-sql">SELECT COUNT(*) FROM ai_results_blocks;
</code></pre><p>Your result: <strong>71,784</strong></p><hr><h1>✅ Phase 2 Status Summary</h1><p>You now have:</p>
Table | Rows
-- | --
ai_trial_index | 71,784
ai_endpoint_blocks | 598,726
ai_eligibility_blocks | 71,784
ai_narrative_blocks | 71,784
ai_design_blocks | 71,784
ai_results_blocks | 71,784

<p>This is a clean, modular AI-ready data layer.</p><p>No giant joins.<br>No messy concatenations.<br>No over-embedding.</p><hr><h1>🚀 NEXT STEP — STEP 2C</h1><p>Now we design:</p><ul><li><p><code inline="">ai_embeddings</code> table</p></li><li><p>pgvector integration</p></li><li><p>Metadata model</p></li><li><p>HNSW indexing</p></li><li><p>Embedding pipeline architecture</p></li></ul><p>This is where your RAG engine officially begins.</p><p>Before we proceed:</p><p>Confirm:</p><p><code inline="">CREATE EXTENSION vector;</code></p><p>Has already been run successfully?</p><p>If yes, we move into embedding architecture.</p></body></html><!--EndFragment-->
</body>
</html>




-----
#Last Section
Next Steps After above 5 steps completed
NEXT PHASE AFTER THIS

Once vector search works, we build:
Hybrid SQL + Vector query
LLM reasoning layer
JSON schema enforcement
API layer