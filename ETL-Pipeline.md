# ETL Pipeline

The ETL is implemented **entirely in SQL Server**. It reads from the Azure source through a
linked server and runs as a logged full refresh.

---

## Architecture

- **Linked server** to the Azure SQL source, using the modern `MSOLEDBSQL` OLE DB provider,
  with a SQL login configured via `sp_addlinkedsrvlogin`. This lets the ETL run `SELECT`
  queries directly against Azure tables (`Students`, `Classes`, `Enrollments`, `Classrooms`,
  `Departments`).
- **ETL staging views** transform source data for each dimension and the fact.
- **Stored procedures** manage load sequencing, error handling, and FK re-creation.
- **Metadata logging** captures every step.

> The linked-server credentials in `2-PerformTheETLProcess.sql` are placeholders
> (`<your-server>`, `<your-azure-login>`, `<your-azure-password>`) — fill in your own.

---

## Load sequence

```mermaid
flowchart TD
    S1["Create metadata / logging<br/>EtlLog · vEtlLog · pInsEtlLog"]
    S2["Drop fact FKs<br/>pETLDropFks"]
    S3["Truncate all DW tables<br/>pETLTruncateTables"]
    S4["Load DimDates → DimStudents → DimClasses"]
    S5["Load FactEnrollments"]
    S6["Re-create FKs<br/>pETLReplaceFks"]
    S1 --> S2 --> S3 --> S4 --> S5 --> S6
```

---

## Audit logging

Every ETL step writes to an audit trail:

- **`EtlLog`** — table logging every event, including errors
- **`vEtlLog`** — view with human-readable date/time formatting
- **`pInsEtlLog`** — centralized logging procedure with `TRY/CATCH` handling

Each load procedure logs its start, its success with a row count, or the captured SQL Server
error — so any run is fully traceable after the fact.

---

## Object inventory

| Object | Type | Purpose |
| --- | --- | --- |
| `EtlLog` | Table | Stores ETL metadata and error logs |
| `vEtlLog` | View | Human-readable ETL log formatting |
| `pInsEtlLog` | Proc | Centralized logging routine |
| `pETLDropFks` | Proc | Drops fact-table FK constraints |
| `pETLTruncateTables` | Proc | Clears all DW tables |
| `pEtlDimDates` | Proc | Generates the full date dimension |
| `vETLDimStudents` / `pETLDimStudents` | View / Proc | Transforms and loads students |
| `vETLDimClasses` / `pETLDimClasses` | View / Proc | Combines class, classroom, and department data, then loads |
| `vETLFactEnrollments` / `pETLFactEnrollments` | View / Proc | Surrogate-key lookups, then loads the fact |
| `pETLReplaceFks` | Proc | Recreates FK constraints |

---

## Design decisions

- **Full-refresh with FK management.** FKs on `FactEnrollments` are dropped before the reload
  and re-created after, so truncate/reload never fails on referential constraints.
- **Unknown / corrupt date members.** `DimDates` is generated in-database with a `WHILE` loop
  (2019–2029) and includes dedicated `-1` (Unknown) and `-2` (Corrupt) rows, so the fact load
  never breaks on a missing or bad date.
- **Defensive `DimClasses` load.** A `FULL JOIN` across `Classes`, `Classrooms`, and
  `Departments` with `ISNULL` defaults (`Undecided`, `-1` surrogates, sentinel dates) ensures
  incomplete source rows still land cleanly.
- **Fact load by lookup.** `vETLFactEnrollments` joins each enrollment back to the populated
  dimensions to resolve `EnrollmentDateKey`, `StudentKey`, and `ClassKey` before insert.

---

*Next: [[Tabular Model and Reporting]]*
