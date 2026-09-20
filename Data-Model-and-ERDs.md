# Data Model and ERDs

The solution has two databases: a normalized transactional **source** and a dimensional
**warehouse** optimized for reporting.

---

## Source: `StudentEnrollments` (OLTP)

A normalized, **snowflake-style** schema optimized for transactions, not reporting. It uses
natural keys and separates every entity, which requires transformation before analytics.

**Entities:** `Students`, `Classes`, `Enrollments`, `Classrooms`, `Departments`

```mermaid
erDiagram
    DEPARTMENTS ||--o{ CLASSES : offers
    CLASSROOMS  ||--o{ CLASSES : hosts
    STUDENTS    ||--o{ ENROLLMENTS : "enrolls in"
    CLASSES     ||--o{ ENROLLMENTS : receives
```

---

## Warehouse: `DWStudentEnrollments` (star schema)

The warehouse collapses the source into a **star schema** — one fact table surrounded by three
dimensions — for simpler, faster reporting. Column names are made business-friendly so their
purpose is obvious to report builders.

![DW ERD](https://raw.githubusercontent.com/olsensam2/student-enrollments-bi-solution/main/images/dw_erd.png)

```mermaid
erDiagram
    DimDates    ||--o{ FactEnrollments : date
    DimStudents ||--o{ FactEnrollments : student
    DimClasses  ||--o{ FactEnrollments : class
```

| Table | Type | Grain | Key |
| --- | --- | --- | --- |
| `FactEnrollments` | Fact | One row per enrollment in a class on a date | Composite natural key; FKs to all three dims |
| `DimClasses` | Dimension | One row per class | `ClassKey` (surrogate) |
| `DimStudents` | Dimension | One row per student | `StudentKey` (surrogate) |
| `DimDates` | Dimension | One row per calendar date | `DateKey` |

---

## Why star over snowflake

The source is normalized to avoid redundancy in transaction processing. Reporting has the
opposite priority — fewer joins and intuitive names. Two decisions follow:

- **`Departments` and `Classrooms` are folded into `DimClasses`**, so a single dimension
  carries all class context (department, classroom, capacity, price) without extra joins.
- **Surrogate keys** (`ClassKey`, `StudentKey`) decouple the warehouse from source natural
  keys, which keeps history stable if a source ID is reused or reworked.

---

## Abstraction layer

Physical tables are never queried directly by downstream tools. Instead, layered views serve
each consumer:

- **Base views** — `vDimClasses`, `vDimStudents`, `vDimDates`, `vFactEnrollments`
- **ETL staging views** — `vETL*` (transform source data during loads)
- **Tabular views** — `vTabularETL*` (final shaping for the semantic model)
- **Reporting view** — `vRptStudentEnrollments` (fully denormalized for ad-hoc reporting)
- **Metadata view** — `vMetaDataStudentEnrollments` (documents tables, columns, types — see [[Data Dictionary]])

---

*Next: [[ETL Pipeline]]*
