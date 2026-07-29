# final_project_aia

Synthetic **star-schema** dataset for the AIA Audit Analytics final project (VTI Academy).

The data models an agency life-insurance book so students can practise
agent-quality auditing: free-look cancellations, policy replacement, early
surrender, welcome-call (WCC) and acknowledgement (ACK) compliance, and
persistency. A small set of agents carry deliberately **poor quality patterns**
so the audit tests have something to find; the rest of the book is clean.

## Branches

Each dataset branch is an **independent draw** of the same schema — same three
tables, same column names, different underlying data (different random seed).
Use them to develop a test on one branch and confirm it generalises on another.

| Branch | Seed | Purpose |
|---|---|---|
| `dataset-1` | 101 | Primary working set |
| `dataset-2` | 102 | Cross-check / regression |
| `dataset-3` | 103 | Held-out validation |

`main` holds documentation only (`README.md`, `DATA_DICTIONARY.md`).

## Tables (star schema)

```
        dim_agent (200)                dim_policy (3000)
        agent_code  <-------------+    policy_id
        title, status, ...        |    agent_code (FK) --> dim_agent
        leader_code (self-FK)     |    product_code, annual_premium,
                                  |    effective_date, statuscode, ...
                                  |
                                  +--- fact_premium_transaction (~11-12k)
                                       trans_id
                                       policy_id  (FK) --> dim_policy
                                       agent_code (FK) --> dim_agent
                                       trans_type, trans_amount, trans_date, ...
```

| File | Grain | Rows |
|---|---|---|
| `dim_agent.csv` | one row per agent | 200 |
| `dim_policy.csv` | one row per policy | 3000 |
| `fact_premium_transaction.csv` | one row per premium transaction | ~11,000–12,000 |

See **`DATA_DICTIONARY.md`** for every column, the code lists, the seeded
audit patterns, and the expected metric ranges.

## Quick start

```python
import pandas as pd

BASE = "https://raw.githubusercontent.com/MeowvipPro/final_project_aia/dataset-1/"
agent  = pd.read_csv(BASE + "dim_agent.csv", dtype=str)
policy = pd.read_csv(BASE + "dim_policy.csv", dtype={"wcc_status": str, "non_ack": str})
fact   = pd.read_csv(BASE + "fact_premium_transaction.csv")
```

> Read `wcc_status` and `non_ack` as **strings** — otherwise pandas parses the
> literal `TRUE`/`FALSE` text as booleans and your rate calculations will be off.
