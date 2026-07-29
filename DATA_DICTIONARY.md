# Data Dictionary — final_project_aia

Three tables in a star schema. All dates are ISO `YYYY-MM-DD`. Empty cell = NULL.

---

## 1. `dim_agent.csv` — agent dimension (200 rows)

One row per agent. Includes the full sales hierarchy and employment status.

| Column | Type | Description |
|---|---|---|
| `agent_code` | string | Primary key. Format `100500NNN` (`100500001`–`100500200`). |
| `agent_name` | string | Agent full name (Vietnamese). |
| `title` | string | Role: `DD`, `SDM`, `UM`, `AU`, `SA`, `SE` (see below). |
| `status` | string | `A` active, `T` terminated, `P` pending. |
| `channel_code` | string | Distribution channel — constant `AGT` (agency). |
| `leader_code` | string | FK to `agent_code` of the up-line leader. `DD` rows are self-referential. |
| `office_code` | string | Branch office: one of `AB02, UU01, BE01, NN02, VV01, TT01`. |
| `active_date` | date | Date the agent joined / was activated. |

**Titles & hierarchy (up-line via `leader_code`)**

| Title | Meaning | Count | Reports to |
|---|---|---|---|
| `DD` | District Director | 4 | self |
| `SDM` | Senior District Manager | 10 | DD |
| `UM` | Unit Manager | 16 | SDM |
| `AU` | Agency Unit lead | 20 | UM |
| `SA` | Senior Agent (seller) | 120 | AU |
| `SE` | Sales Executive (seller) | 30 | AU |

The **150 sellers** are all `SA`/`SE` and all have `status = 'A'`. The 50 leaders
(DD/SDM/UM/AU) split 20 `A` / 20 `T` / 10 `P`.

---

## 2. `dim_policy.csv` — policy dimension (3000 rows)

One row per policy. `agent_code` is the selling agent (FK to `dim_agent`).

| Column | Type | Description |
|---|---|---|
| `policy_id` | string | Primary key. `U925NNNNN` (unit-linked) or `C925NNNNN` (conventional). |
| `agent_code` | string | FK → `dim_agent.agent_code`. Always one of the 150 sellers. |
| `product_code` | string | See product list below. |
| `annual_premium` | int | Annualised premium (VND), log-normal, clipped 5,000–80,000. |
| `effective_date` | date | Policy effective date (2024-01-01 … 2026-06-30). |
| `cancellation_date` | date | Cancel / surrender / lapse date if applicable, else NULL. |
| `statuscode` | int | Policy status code (see below). |
| `from_policy` | string | Replaced-policy reference if this is a replacement, else NULL. |
| `payment_mode` | int | Billing frequency code (see below). |
| `duration` | int | Premium-paying term in years: 10, 15, 20, or 25. |
| `wcc_status` | string | Welcome-call outcome: `TRUE`, `FALSE`, or NULL. |
| `ack_status` | int | Acknowledgement code: `100000000` complete; `100000001`/`100000003` other; NULL. |
| `ack_signoff_date` | date | Date ACK was completed, else NULL. |
| `non_ack` | string | `TRUE` if acknowledgement outstanding, else `FALSE`. |

**Products** (`product_code`)

| Code | Type | Prefix | Share |
|---|---|---|---|
| `UL4PA` | Unit-linked | U | 30% |
| `CTI05` | Conventional | C | 25% |
| `MULB` | Unit-linked | U | 15% |
| `MULA` | Unit-linked | U | 15% |
| `PULR` | Unit-linked | U | 10% |
| `PUL5` | Unit-linked | U | 5% |

**`statuscode`**

| Code | Meaning | Notes |
|---|---|---|
| `100000042` | In force | pays premiums through the horizon |
| `100000020` | Fully paid / matured | |
| `100000043` | Lapsed | short renewal horizon |
| `100000041` | Surrendered | early (SU pattern, ≤24 mo) or late (25–36 mo) |
| `100000012` | Terminated | cancel 6–24 mo after effective |
| `100000014` | Other termination | cancel 1–30 mo after effective |
| `100000016` | Free-look cancellation | cancelled within 21 days; no renewals |

**`payment_mode`** — `100000002` annual (12 mo), `100000003` semi-annual (6 mo),
`100000004` quarterly (3 mo), `100000005` monthly (1 mo).

---

## 3. `fact_premium_transaction.csv` — premium fact (~11–12k rows)

One row per premium transaction. Both foreign keys resolve to the dimensions.

| Column | Type | Description |
|---|---|---|
| `trans_id` | int | Primary key (sequential). |
| `policy_id` | string | FK → `dim_policy.policy_id`. |
| `agent_code` | string | FK → `dim_agent.agent_code`. |
| `product_code` | string | Copied from the policy. |
| `trans_amount` | float | Transaction amount (VND). |
| `trans_type` | int | `1` new business, `2` renewal, `5` top-up, `8` reinstatement. |
| `trans_date` | date | Transaction date. |
| `paid_to_date` | date | Coverage-paid-to date after this transaction. |
| `basic_premium` | float | Basic premium component (= `trans_amount` here). |
| `payment_mode` | string | Collection channel: `A`, `C`, or `B`. |

**Transaction types**

Type `1` — exactly one per policy, dated on `effective_date`.
Type `2` — recurring renewals on the payment-mode cadence up to a horizon driven
by policy status and a persistency target (see below). Type `5` — ~500 top-ups on
unit-linked policies only. Type `8` — ~500 reinstatements on lapsed policies.

---

## Seeded audit patterns (what the tests should find)

Sellers are split into production segments. **Clean agents genuinely carry ~0 red
flags**; issues are concentrated in a small "poor high-producer" group so audit
tests separate cleanly.

| Segment | Count | Behaviour |
|---|---|---|
| Poor high-producer | 10 | high volume **and** ≥2 quality red flags |
| Good high-producer | ~18 | high volume, 0 red flags |
| Medium producer | ~80 | 6–18 policies, 0–1 flags |
| Low producer | ~42 | 1–3 policies |

**Red-flag definitions** (per selling agent)

| Flag | Definition | Poor-agent level | Clean baseline |
|---|---|---|---|
| `FL` | Free-look cancellation rate high | ≥ ~18% | ~3% |
| `RP` | Replacement rate high (`from_policy` set) | ≥ ~14% | ~5% |
| `SU` | Early surrenders present (surrender ≤24 mo) | 2–3 forced | 0 |
| `WCC` | Welcome-call completion low | ≤ ~45% TRUE | ~90% |
| `ACK` | Acknowledgement completion low | < ~90% | ~97% |

The 10 poor agents are arranged so each of the five flags is triggered by
several agents and four agents carry three or more flags simultaneously —
giving overlapping-pattern cases to investigate.

**Persistency** — for the 2024 policy cohort, a year-2 renewal (a Type-2
transaction on/after the 12-month anniversary) indicates the policy persisted.
A handful of poor agents run **below the 60% persistency threshold**; good
producers sit around 82–90%.

> Exact counts vary a little branch to branch because each branch is an
> independent random draw. Treat the numbers above as target ranges, not
> guarantees — real audit populations are noisy too.
