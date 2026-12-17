# Data Vault 2.0 in Snowflake: hubs, links and satellites for a banking model (hands-on)

**Build a Data Vault 2.0 raw vault in Snowflake from three bank source systems, load it batch by batch with a replay-safe procedure, then handle a new source system and new attributes without touching what's already there.** Plain SQL with SHA-256 hash keys and hash diffs.

[![Watch the build on YouTube](https://img.youtube.com/vi/KzJFvkrr9To/maxresdefault.jpg)](https://youtu.be/KzJFvkrr9To)

▶️ **Video walkthrough:** [The Ultimate guide to Data Vault 2.0 in Snowflake](https://youtu.be/KzJFvkrr9To)

---

## What this project does

A bank has a core banking system (customers, accounts) and a CRM (email, city). Later a loan system arrives, and the CRM adds new fields. This project models all of it as Data Vault 2.0:

- **Hubs** say which business entities exist: `HUB_CUSTOMER`, `HUB_ACCOUNT`, later `HUB_LOAN`.
- **Links** say how they relate: `LINK_CUSTOMER_ACCOUNT`, later `LINK_CUSTOMER_LOAN`.
- **Satellites** keep descriptive history per source: `SAT_CUSTOMER_CORE`, `SAT_CUSTOMER_CRM`, `SAT_ACCOUNT`, later `SAT_LOAN` and `SAT_CUSTOMER_RISK`.
- Staging views standardise business keys and compute `SHA2` hash keys and hash diffs. Satellites only get a new row when the hash diff changes.
- `LOAD_BATCH(n)` loads one batch in a transaction and can be replayed safely.
- Mart views rebuild current customer and account pictures from the vault.

## Architecture

```mermaid
flowchart LR
    subgraph LANDING
        CC[(CORE_CUSTOMERS)]; CA[(CORE_ACCOUNTS)]; CR[(CRM_CUSTOMERS)]; LN[(LOAN_CUSTOMERS)]
    end
    subgraph STAGE["STAGE (views: keys + SHA2 hashes)"]
        V1[V_CORE_CUSTOMERS]; V2[V_CORE_ACCOUNTS]; V3[V_CRM_CUSTOMERS]; V4[V_LOANS]
    end
    subgraph RAW_VAULT
        HC{{HUB_CUSTOMER}}; HA{{HUB_ACCOUNT}}; HL{{HUB_LOAN}}
        LCA[[LINK_CUSTOMER_ACCOUNT]]; LCL[[LINK_CUSTOMER_LOAN]]
        SCC[SAT_CUSTOMER_CORE]; SCR[SAT_CUSTOMER_CRM]; SRK[SAT_CUSTOMER_RISK]; SA[SAT_ACCOUNT]; SL[SAT_LOAN]
    end
    subgraph MART
        M1[V_CUSTOMER_CURRENT]; M2[V_CUSTOMER_ACCOUNTS]
    end
    CC --> V1; CA --> V2; CR --> V3; LN --> V4
    V1 --> HC & SCC
    V3 --> HC & SCR & SRK
    V2 --> HA & LCA & SA
    V4 --> HL & LCL & SL
    HC & SCC & SCR --> M1
    LCA & HA & SA --> M2
```

## Prerequisites

- A Snowflake account (free trial is fine) and a role that can create a database.
- An active warehouse. The scripts don't create one, so run `USE WAREHOUSE <your_warehouse>;` first (for example `COMPUTE_WH` on a trial).
- Snowsight worksheets or any SQL client. No secrets, no external data.

## Setup and run order

```bash
git clone https://github.com/deept-agl/Banking_DataVault_2.0_Snowflake.git
```

| # | File | What happens |
|---|---|---|
| 1 | `01_setup.sql` | Creates `DV2_BANK_DEMO` with schemas `LANDING`, `STAGE`, `RAW_VAULT`, `MART`, the landing tables, the staging views and the hub, link and satellite tables. |
| 2 | `02_load_procedure.sql` | Creates `RAW_VAULT.LOAD_BATCH(P_BATCH)`: inserts new hub and link keys with `NOT EXISTS`, and new satellite rows only when the hash diff differs from the latest one. All in one transaction. |
| 3 | `03_load_batches.sql` | Six scenarios: initial load, a CRM city change (Delhi → Gurugram), a second account for C001, a status change for C002, a **replay** of batch 4, and a CRM-first customer C003. |
| 4 | `04_reporting_validation.sql` | Creates the mart views and runs row counts, C001's city history and uniqueness checks on hubs and links. |
| 5 | `05_New_source.sql` | A loan system arrives. New `HUB_LOAN`, `LINK_CUSTOMER_LOAN`, `SAT_LOAN` and staging view. The existing customer hub is reused, so only the new customer C004 is added. |
| 6 | `06_existing_sat_new_attribute.sql` | Approach 1: CRM adds `CUSTOMER_SEGMENT`, so you extend `SAT_CUSTOMER_CRM`. Older rows keep NULL. |
| 7 | `07_new_sat_new_attribute.sql` | Approach 2: CRM adds `RISK_CATEGORY`, which gets its own `SAT_CUSTOMER_RISK` because it changes on its own schedule. |
| 8 | `08_validation.sql` | C001's risk changes LOW → HIGH. Only the risk satellite gets a new row. Then checks that hubs aren't duplicated and old history is kept. |

## Expected output

- After `04`: 3 customers, 3 accounts, 3 links, 3 core satellite versions, 4 CRM satellite versions, 3 account satellite versions. C001's city shows Delhi → Gurugram. The uniqueness checks return 0 rows. The batch 4 replay adds nothing.
- After `05`: `HUB_CUSTOMER` has 4 customers (C004 added once), `HUB_LOAN` has L101 and L102.
- After `08`: C001 has 2 rows in `SAT_CUSTOMER_RISK` (LOW, HIGH), while `SAT_CUSTOMER_CRM` didn't change for that batch.

## Troubleshooting

| Problem | Fix |
|---|---|
| `No active warehouse selected` | Run `USE WAREHOUSE <your_warehouse>;` before the scripts. |
| `SAT_CUSTOMER_SEGMENT does not exist` (last query of `08`) | That satellite isn't built in this project. Segment lives in `SAT_CUSTOMER_CRM` (approach 1). Skip that query or query `SAT_CUSTOMER_CRM.CUSTOMER_SEGMENT`. |
| Counts are double what's expected | `01` uses `CREATE TABLE IF NOT EXISTS`, so re-running `03` on an existing database adds data again. Run `99_cleanup.sql` and start over. |
| A batch loads nothing | `LOAD_BATCH` filters on `BATCH_ID`. Check the landing rows carry the batch number you called. |

## Cleanup

Run `99_cleanup.sql`. It drops the four schemas and the `DV2_BANK_DEMO` database.

## What you'll learn

- Hubs, links and satellites, and what each one answers
- Hash keys vs hash diffs with `SHA2`, and NULL-safe hashing with `COALESCE(..., '~NULL~')`
- Insert-only, replay-safe loading in one transaction
- Adding a new source system without changing existing tables
- When to extend a satellite and when to create a new one
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
