# Solution Architecture

## Environment

The solution serves a **small private school** (fewer than 30 employees). Its purpose is to
track and report on student enrollments, turning transactional data into professional,
user-friendly reports for administration, finance, and academic staff.

| | |
| --- | --- |
| **Organization** | Small private school |
| **Employee count** | < 30 |
| **Primary stakeholders** | Administration, Finance, Academic staff |
| **Technologies** | SQL Server / Azure SQL · SSAS Tabular · Report Builder · Excel |

---

## Data flow

Data moves from a normalized transactional source to an analytics-ready semantic model, with a
full-refresh ETL layer in between.

```mermaid
flowchart LR
    A["Azure SQL<br/>StudentEnrollments<br/><i>OLTP · snowflake</i>"]
    B["ETL layer<br/>T-SQL views + stored procs"]
    C["DWStudentEnrollments<br/><i>star schema</i>"]
    D["Tabular ETL views<br/>vTabularETL*"]
    E["SSAS Tabular Model<br/><i>relationships + DAX</i>"]
    F["Excel /<br/>Report Builder"]
    A -->|linked server| B --> C --> D --> E --> F
    C -->|direct connection| F
```

---

## The Visual Studio solution

The entire solution is developed and maintained in a **single Visual Studio (SSDT) solution**
for source control, consistency, and repeatable deployment. It contains three project areas:

- **SQL scripts** — source database, warehouse schema, ETL, and views
- **SSAS Tabular project** — the semantic model (`Model.bim`) and DAX measures
- **Reports** — a Report Builder `.rdl` and Excel workbooks

**Deployment targets:** a SQL Server instance hosting `DWStudentEnrollments`, and an SSAS
instance hosting the Tabular model.

![Solution Explorer](https://raw.githubusercontent.com/olsensam2/student-enrollments-bi-solution/main/images/tabular_solution_explorer.png)

---

*Next: [[Data Model and ERDs]]*
