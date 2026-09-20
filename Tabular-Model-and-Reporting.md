# Tabular Model and Reporting

## Data sources

The SSAS Tabular model loads from the **`vTabularETL*` views** rather than the warehouse tables
directly. This gives a final transformation seam — for example, converting `EnrollmentDateKey`
into a proper date — before data reaches the model.

| Warehouse table | Feeds tabular view |
| --- | --- |
| `DimDates` | `vTabularETLDimDates` |
| `DimStudents` | `vTabularETLDimStudents` |
| `DimClasses` | `vTabularETLDimClasses` |
| `FactEnrollments` | `vTabularETLFactEnrollments` |

---

## Model structure

The model (`Model.bim`) defines the three dimensions, the enrollments fact table, the
relationships between them, calculated columns, and DAX measures.

![Tabular model diagram](https://raw.githubusercontent.com/olsensam2/student-enrollments-bi-solution/main/images/tabular_model_diagram.png)

---

## Measures (DAX)

![Tabular measures](https://raw.githubusercontent.com/olsensam2/student-enrollments-bi-solution/main/images/tabular_measures.png)

Measures on the `Enrollments` table:

```dax
EnrollmentCounts  = DISTINCTCOUNT([EnrollmentID])
EnrollmentDollars = SUM([ActualEnrollmentPrice])
```

---

## Reporting

Two output paths validate the model end to end:

- **Tabular → Excel** — confirms the DAX measures resolve correctly for end users.
- **Data Warehouse → Excel** — confirms a direct warehouse connection also works.

A Report Builder report (`ETLProcess.rdl`) and Excel workbooks sit on top of the reporting view
`vRptStudentEnrollments`. Once both connections run cleanly, reporting stays reliable as more
data is added to the model.

---

*Next: [[Data Dictionary]]*
