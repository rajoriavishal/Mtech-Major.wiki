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

Perfect. These counts are exactly what we want.

You now have:

* **71,784 trials** (high-signal corpus)
* **598,726 endpoint blocks** (~8.3 endpoints per trial)
* One-to-one blocks for eligibility, narrative, design, results

This is a strong AI-ready substrate.

Now I’m going to document **all corrected and improved Phase 2 SQL steps** cleanly and in order. This becomes your official Phase 2 data layer spec.

No ambiguity.

---

# 📘 PHASE 2 — STEP 2

## AI Semantic Block Construction (Finalized & Corrected)

---

# 🔹 STEP 2A — AI Trial Index (High-Signal Core)

### Purpose

Create filtered structured backbone:

* INTERVENTIONAL
* Has results (exists in `result_groups`)

---

### 1️⃣ Create Core Trial Index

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

### 2️⃣ Add Structured Indexes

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

### 3️⃣ Confirm Size

```sql
SELECT COUNT(*) FROM ai_trial_index;
```

Expected: **71,784**

---

# 🔹 STEP 2B — Endpoint Semantic Blocks

### Purpose

One row per endpoint. High granularity for similarity search.

---

```sql
CREATE TABLE ai_endpoint_blocks AS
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
```

---

### Confirm Size

```sql
SELECT COUNT(*) FROM ai_endpoint_blocks;
```

Your result: **598,726**

Perfect.

---

# 🔹 STEP 2C — Eligibility Semantic Blocks

```sql
CREATE TABLE ai_eligibility_blocks AS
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
```

---

### Confirm

```sql
SELECT COUNT(*) FROM ai_eligibility_blocks;
```

Your result: **71,784**

---

# 🔹 STEP 2D — Narrative Semantic Blocks (Corrected)

⚠ Fix applied: `brief_summary` comes from `brief_summaries` table.

---

```sql
CREATE TABLE ai_narrative_blocks AS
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
```

---

### Confirm

```sql
SELECT COUNT(*) FROM ai_narrative_blocks;
```

Your result: **71,784**

---

# 🔹 STEP 2E — Study Design Semantic Blocks

```sql
CREATE TABLE ai_design_blocks AS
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
```

---

### Confirm

```sql
SELECT COUNT(*) FROM ai_design_blocks;
```

Your result: **71,784**

---

# 🔹 STEP 2F — Results Intelligence Blocks (Optimized Aggregation)

⚠ Fix applied:

* `result_groups` uses `id`, not `result_group_id`
* Avoid join explosion via independent aggregation

---

```sql
CREATE TABLE ai_results_blocks AS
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
```

---

### Confirm

```sql
SELECT COUNT(*) FROM ai_results_blocks;
```

Your result: **71,784**

---

# ✅ Phase 2 Status Summary

You now have:

| Table                 | Rows    |
| --------------------- | ------- |
| ai_trial_index        | 71,784  |
| ai_endpoint_blocks    | 598,726 |
| ai_eligibility_blocks | 71,784  |
| ai_narrative_blocks   | 71,784  |
| ai_design_blocks      | 71,784  |
| ai_results_blocks     | 71,784  |

This is a clean, modular AI-ready data layer.

No giant joins.
No messy concatenations.
No over-embedding.

---

# 🚀 NEXT STEP — STEP 2C

Now we design:

* `ai_embeddings` table
* pgvector integration
* Metadata model
* HNSW indexing
* Embedding pipeline architecture

This is where your RAG engine officially begins.

Before we proceed:

Confirm:

`CREATE EXTENSION vector;`

Has already been run successfully?

If yes, we move into embedding architecture.

Perfect. This is clean engineering.

You now have a properly staged **AI semantic layer** over AACT.
No join explosions. No noise. No irrelevant trials.

This is exactly how a serious RAG foundation should look.

---

# ✅ Where You Are Now (Architectural View)

You have:

### Structured Filter Backbone

* `ai_trial_index` → 71,784 high-signal trials

### Section-Specific Semantic Blocks

* 598k endpoint blocks
* 71k eligibility blocks
* 71k narrative blocks
* 71k design blocks
* 71k results intelligence blocks

This is excellent.

Now we move to the most important transition:

---

# 🚀 PHASE 2 — STEP 2C

## Build the Embedding + pgvector Layer

This is where your system becomes an actual RAG engine.

---

# 🔷 Step 2C.1 — Confirm pgvector Installed

Run:

```sql
SELECT * FROM pg_extension WHERE extname = 'vector';
```

If not installed:

```sql
CREATE EXTENSION vector;
```

Confirm before proceeding.

---

# 🔷 Step 2C.2 — Decide Embedding Model Dimension

We will use a local embedding model.

Recommended:

* `BAAI/bge-small-en-v1.5`
* Dimension: 384

Why:

* Lightweight
* Fast on CPU
* Sufficient quality
* Good tradeoff for laptop

If you want stronger embeddings later, we can move to 768-dim.

For now, use 384.

Confirm you're okay with 384-dimension embeddings.

---

# 🔷 Step 2C.3 — Create Embedding Table

We do NOT mix sections in one messy table without type.

Create this:

```sql
CREATE TABLE ai_embeddings (
    id BIGSERIAL PRIMARY KEY,
    nct_id TEXT NOT NULL,
    section_type TEXT NOT NULL,
    source_id TEXT,
    embedding vector(384),
    metadata JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);
```

Explanation:

* `section_type`: endpoint | eligibility | narrative | design | results
* `source_id`: outcome_id (for endpoints), NULL otherwise
* `metadata`: filtering fields
* `embedding`: pgvector column

Run that.

---

# 🔷 Step 2C.4 — Add Indexes

Vector index:

```sql
CREATE INDEX ai_embeddings_vector_idx
ON ai_embeddings
USING hnsw (embedding vector_cosine_ops);
```

Metadata filter index:

```sql
CREATE INDEX ai_embeddings_metadata_idx
ON ai_embeddings
USING GIN (metadata);
```

---

# 🔷 Step 2C.5 — Define Metadata Model

Metadata must include:

* phase
* study_type
* overall_status
* enrollment
* section_type
* has_results

Example JSON:

```json
{
  "phase": "Phase 3",
  "study_type": "INTERVENTIONAL",
  "overall_status": "COMPLETED",
  "enrollment": 450,
  "has_results": true
}
```

This allows hybrid retrieval.

---

# 🔥 Critical Design Rule

We do NOT embed everything at once.

We embed in batches by section type.

Order of embedding:

1. Endpoint blocks (highest value for protocol logic)
2. Eligibility blocks
3. Design blocks
4. Narrative blocks
5. Results blocks

---

# 🧠 Why Endpoints First?

Because:

* Endpoint structure defines statistical plan
* Eligibility depends on endpoints
* Study design depends on endpoints

Endpoint intelligence is the heart of protocol reasoning.

---

# 🚀 After Embedding Layer Is Created

Next phase:

Build Python embedding pipeline:

```
Fetch batch →
Construct semantic text →
Generate embedding →
Insert into ai_embeddings
```

We will write that carefully to avoid RAM overload.

---

# 📌 Before Moving On

Confirm:

1️⃣ pgvector extension exists
2️⃣ You are okay with 384-dimension embeddings
3️⃣ `ai_embeddings` table created successfully

Once confirmed, we move to:

**STEP 2D — Build Python Embedding Pipeline (Batch + Scalable)**

This is where the RAG engine actually comes alive.

## Step 1 — Activate Correct Environment

Open PowerShell and run:

```bash
cd C:\Users\rajor
ctai_env\Scripts\activate
```

Confirm:

```bash
python --version
```

Must show:

```
Python 3.10.x
```

---

## Step 2 — Install Required Packages Inside ctai_env

Run:

```bash
pip install psycopg2-binary
pip install sentence-transformers
pip install tqdm
```

Do NOT install outside the venv.

---

Perfect. This is a major milestone.

You now have:

* ✅ Clean high-signal trial subset (71k)
* ✅ Section-level semantic blocks
* ✅ pgvector installed
* ✅ HNSW index ready
* ✅ Metadata index ready
* ✅ ai_embeddings table created

You officially have the skeleton of a serious RAG system.

Now we move to the part that turns this into intelligence:

---

# 🚀 PHASE 2 — STEP 2D

## Build the Embedding Pipeline (Scalable + Safe for Laptop)

This step must be engineered carefully.

You have:

* 598,726 endpoint blocks
* 71,784 eligibility blocks
* etc.

We CANNOT:

* Load everything into memory
* Embed everything in one shot
* Insert row by row inefficiently

We must batch properly.

---

# 🔷 STEP 2D.1 — Install Embedding Model

Inside your Python venv:

```bash
pip install sentence-transformers
```

We will use:

```
BAAI/bge-small-en-v1.5
```

It outputs 384-dim vectors.

Test in Python:

```python
from sentence_transformers import SentenceTransformer

model = SentenceTransformer("BAAI/bge-small-en-v1.5")

print(model.get_sentence_embedding_dimension())
```

You must see:

```
384
```

Confirm before proceeding.

---

# 🔷 STEP 2D.2 — Build Embedding Script (Endpoint First)

Create new file:

```
embedding_pipeline.py
```

Put this:

```python
import psycopg2
import json
from sentence_transformers import SentenceTransformer
from tqdm import tqdm

# DB connection
conn = psycopg2.connect(
    dbname="your_db",
    user="your_user",
    password="your_password",
    host="localhost",
    port="5432"
)
conn.autocommit = True
cursor = conn.cursor()

# Load embedding model
model = SentenceTransformer("BAAI/bge-small-en-v1.5")

BATCH_SIZE = 500

def fetch_endpoint_batch(offset):
    query = f"""
        SELECT nct_id, outcome_id, outcome_type, title, description, time_frame
        FROM ai_endpoint_blocks
        ORDER BY outcome_id
        LIMIT {BATCH_SIZE}
        OFFSET {offset};
    """
    cursor.execute(query)
    return cursor.fetchall()

def insert_embeddings(rows, embeddings):
    insert_query = """
        INSERT INTO ai_embeddings (nct_id, section_type, source_id, embedding, metadata)
        VALUES (%s, %s, %s, %s, %s);
    """

    for row, vector in zip(rows, embeddings):
        nct_id, outcome_id, outcome_type, title, description, time_frame = row

        metadata = {
            "section_type": "endpoint",
            "outcome_type": outcome_type
        }

        cursor.execute(
            insert_query,
            (
                nct_id,
                "endpoint",
                str(outcome_id),
                vector.tolist(),
                json.dumps(metadata)
            )
        )

def embed_endpoints():
    offset = 0

    while True:
        rows = fetch_endpoint_batch(offset)

        if not rows:
            break

        texts = []
        for row in rows:
            _, _, outcome_type, title, description, time_frame = row
            text = f"""
            Outcome Type: {outcome_type}
            Title: {title}
            Description: {description}
            Time Frame: {time_frame}
            """
            texts.append(text)

        embeddings = model.encode(texts, normalize_embeddings=True)

        insert_embeddings(rows, embeddings)

        offset += BATCH_SIZE
        print(f"Processed {offset} endpoint rows")

if __name__ == "__main__":
    embed_endpoints()
```

---

# 🔥 Important Notes

1. Replace DB credentials
2. Start with small batch (500)
3. Monitor RAM
4. Let it run

This will take time (several hours for 600k rows)

That is normal.

---

# ⚠ Performance Warning

Right now this inserts row-by-row.

That is slow but safe.

After first test batch works, we will upgrade to bulk COPY for speed.

First priority = correctness.

---

# 🔷 STEP 2D.3 — Run on Small Subset First

Before full 600k rows:

Modify fetch query temporarily:

```sql
LIMIT 2000
```

Test 2000 rows.

Confirm:

```sql
SELECT COUNT(*) FROM ai_embeddings;
```

You should see 2000.

Once confirmed stable → remove limit and run full embedding.

---

# 🚀 After Endpoint Embeddings Complete

We repeat same pattern for:

* eligibility
* design
* narrative
* results

Each as separate section_type.

---

# 🧠 What This Unlocks

After endpoints are embedded:

You can already test:

```sql
SELECT nct_id, source_id
FROM ai_embeddings
WHERE section_type = 'endpoint'
ORDER BY embedding <-> '[vector_here]'
LIMIT 10;
```

That is your first semantic retrieval.

---

# 🎯 Your Immediate Task

1. Install sentence-transformers
2. Confirm embedding dimension = 384
3. Create embedding_pipeline.py
4. Test embedding 2000 endpoint rows
5. Confirm insertion count

Once done, report:

* Embedding dimension
* Rows inserted successfully

Then we optimize for full-scale embedding.




Good catch. Yes — stop it.

That UPDATE is slow because:

* 598k rows
* JSONB rewrite per row
* No index on section_type
* Full table scan + join
* HNSW index also getting touched

That’s why it’s crawling.

Press cancel.

---

# ✅ Better Approach (Correct Way)

We do NOT mass-update after insertion.

We insert metadata correctly at embedding time.

But since embeddings are already inserted, we fix this efficiently.

---

# 🚀 FAST FIX (Create Temp Mapping Table + Update with Index)

### Step 1 — Add Index on section_type

```sql
CREATE INDEX idx_ai_embeddings_section
ON ai_embeddings (section_type);
```

Wait for it to finish.

---

### Step 2 — Create Small Metadata Lookup Table

Instead of joining 600k rows repeatedly, create mapping once.

```sql
CREATE TEMP TABLE tmp_trial_metadata AS
SELECT
    nct_id,
    jsonb_build_object(
        'phase', phase,
        'overall_status', overall_status,
        'enrollment', enrollment,
        'study_type', study_type
    ) AS meta
FROM ai_trial_index;
```

This table is only 71k rows.

---

### Step 3 — Update Using Indexed Join

```sql
UPDATE ai_embeddings e
SET metadata = e.metadata || t.meta
FROM tmp_trial_metadata t
WHERE e.nct_id = t.nct_id
AND e.section_type = 'endpoint';
```

This will be much faster.

---

# 🔥 Even Better (If Still Slow)

If still heavy:

Drop vector index temporarily:

```sql
DROP INDEX ai_embeddings_vector_idx;
```

Run update.

Then recreate index.

Because updating rows forces index rewrite.

---

# ⚡ What I Recommend Right Now

1. Cancel running query
2. Create section_type index
3. Create temp metadata table
4. Drop vector index
5. Run UPDATE
6. Recreate vector index

This will finish dramatically faster.

---

# 🧠 Lesson

Never run heavy UPDATE on vector table without planning.

Vector index makes UPDATE expensive.

---

Do that and tell me how long it takes.

We optimize properly from here.


Run this:

```sql
CREATE INDEX ai_embeddings_vector_idx
ON ai_embeddings
USING hnsw (embedding vector_cosine_ops);
```

That recreates your HNSW vector index using cosine similarity.

---

If you want slightly better recall (recommended for large datasets), use this tuned version instead:

```sql
CREATE INDEX ai_embeddings_vector_idx
ON ai_embeddings
USING hnsw (embedding vector_cosine_ops)
WITH (m = 16, ef_construction = 200);
```

Defaults are fine, but this gives better search quality at minor build-time cost.

---

After creation, confirm:

```sql
SELECT indexname
FROM pg_indexes
WHERE tablename = 'ai_embeddings';
```

You should see `ai_embeddings_vector_idx`.

Let it finish building fully before running similarity queries.



Its done. below are results
"ai_embeddings_pkey"
"ai_embeddings_metadata_idx"
"idx_ai_embeddings_section"
"ai_embeddings_vector_idx"

What are next steps


I execute Below Code

from sentence_transformers import SentenceTransformer
import psycopg2

model = SentenceTransformer("BAAI/bge-small-en-v1.5")

query = "Primary endpoint overall survival at 24 months in Phase 3 lung cancer trial"
vector = model.encode([query], normalize_embeddings=True)[0].tolist()

conn = psycopg2.connect(
    dbname="aact",
    user="postgres",
    password="admin",
    host="localhost",
    port="5432"
)

cursor = conn.cursor()

sql = """
SELECT nct_id, source_id, metadata
FROM ai_embeddings
WHERE section_type = 'endpoint'
ORDER BY embedding <-> %s::vector
LIMIT 10;
"""

cursor.execute(sql, (vector,))
results = cursor.fetchall()

for r in results:
    print(r)

and got below results
BertModel LOAD REPORT from: BAAI/bge-small-en-v1.5
Key                     | Status     |  | 
------------------------+------------+--+-
embeddings.position_ids | UNEXPECTED |  | 

Notes:
- UNEXPECTED	:can be ignored when loading from different task/architecture; not ok if you expect identical arch.
('NCT02407171', '187026395', {'phase': 'PHASE1/PHASE2', 'enrollment': 61, 'study_type': 'INTERVENTIONAL', 'outcome_type': 'PRIMARY', 'section_type': 'endpoint', 'overall_status': 'COMPLETED'})
('NCT00329719', '186723101', {'phase': 'PHASE1/PHASE2', 'enrollment': 115, 'study_type': 'INTERVENTIONAL', 'outcome_type': 'PRIMARY', 'section_type': 'endpoint', 'overall_status': 'COMPLETED'})
('NCT00553150', '186663021', {'phase': 'PHASE1/PHASE2', 'enrollment': 122, 'study_type': 'INTERVENTIONAL', 'outcome_type': 'PRIMARY', 'section_type': 'endpoint', 'overall_status': 'COMPLETED'})
('NCT02395016', '186623886', {'phase': 'PHASE3', 'enrollment': 90, 'study_type': 'INTERVENTIONAL', 'outcome_type': 'PRIMARY', 'section_type': 'endpoint', 'overall_status': 'COMPLETED'})
('NCT00351039', '187013881', {'phase': 'PHASE1/PHASE2', 'enrollment': 8, 'study_type': 'INTERVENTIONAL', 'outcome_type': 'PRIMARY', 'section_type': 'endpoint', 'overall_status': 'TERMINATED'})
('NCT00378573', '187052195', {'phase': 'PHASE2', 'enrollment': 17, 'study_type': 'INTERVENTIONAL', 'outcome_type': 'PRIMARY', 'section_type': 'endpoint', 'overall_status': 'TERMINATED'})
('NCT00960297', '187009248', {'phase': 'PHASE2', 'enrollment': 4, 'study_type': 'INTERVENTIONAL', 'outcome_type': 'PRIMARY', 'section_type': 'endpoint', 'overall_status': 'TERMINATED'})
('NCT00826540', '186700341', {'phase': 'PHASE2', 'enrollment': 83, 'study_type': 'INTERVENTIONAL', 'outcome_type': 'PRIMARY', 'section_type': 'endpoint', 'overall_status': 'COMPLETED'})
('NCT03347838', '187032410', {'phase': 'PHASE2', 'enrollment': 19, 'study_type': 'INTERVENTIONAL', 'outcome_type': 'PRIMARY', 'section_type': 'endpoint', 'overall_status': 'ACTIVE_NOT_RECRUITING'})
('NCT00942825', '186578504', {'phase': 'PHASE2', 'enrollment': 195, 'study_type': 'INTERVENTIONAL', 'outcome_type': 'PRIMARY', 'section_type': 'endpoint', 'overall_status': 'COMPLETED'})




-----
#Last Section
Next Steps After above 5 steps completed
NEXT PHASE AFTER THIS

Once vector search works, we build:
Hybrid SQL + Vector query
LLM reasoning layer
JSON schema enforcement
API layer