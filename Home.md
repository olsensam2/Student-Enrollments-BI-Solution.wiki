# Student Enrollments BI Solution — Wiki

An end-to-end Microsoft BI solution built for a small private school: an **Azure SQL OLTP
source**, a **star-schema data warehouse**, a **fully logged T-SQL ETL pipeline**, an **SSAS
Tabular model** with DAX measures, and **Excel / Report Builder** outputs — all built and
deployed from a single Visual Studio (SSDT) solution.

Built as the capstone for **UW BIDD 310 – Relational & Non-Relational Databases** (Fall 2025).

---

## Solution at a glance

```mermaid
flowchart LR
    A["Azure SQL<br/>StudentEnrollments<br/><i>OLTP · snowflake</i>"]
    B["ETL layer<br/>T-SQL views + procs<br/><i>via linked server</i>"]
    C["DWStudentEnrollments<br/><i>star schema</i>"]
    D["Tabular ETL views"]
    E["SSAS Tabular Model<br/><i>DAX</i>"]
    F["Excel /<br/>Report Builder"]
    A -->|linked server| B --> C --> D --> E --> F
    C -->|direct| F
```

---

## Explore the wiki

- **[[Solution Architecture]]** — the Visual Studio solution, environment, tech stack, and data flow
- **[[Data Model and ERDs]]** — source snowflake vs. warehouse star schema, with ERDs
- **[[ETL Pipeline]]** — load sequence, audit logging, and the full ETL object inventory
- **[[Tabular Model and Reporting]]** — the semantic model, DAX measures, and reporting outputs
- **[[Data Dictionary]]** — column-level reference for every warehouse table

---

## Stack

`SQL Server` · `Azure SQL` · `T-SQL` · `SSAS Tabular` · `Visual Studio (SSDT)` · `Report Builder` · `Excel`

The full [Admin Manual](https://github.com/olsensam2/student-enrollments-bi-solution/blob/main/docs/StudentEnrollments_Admin_Manual.pdf)
and both ERDs live in the `docs/` folder of the [main repository](https://github.com/olsensam2/student-enrollments-bi-solution).
