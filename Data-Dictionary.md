# Data Dictionary

Column-level reference for the `DWStudentEnrollments` warehouse tables. In the solution itself,
this documentation is generated dynamically by the **`vMetaDataStudentEnrollments`** view, which
reports each table's columns, data types, and nullability from the system catalog.

---

## FactEnrollments

One row per student enrollment in a class on a given date.

| Column | Type | Nullability | Key |
| --- | --- | --- | --- |
| `EnrollmentID` | int | Not Null | PK |
| `EnrollmentDateKey` | int | Not Null | PK · FK → `DimDates` |
| `StudentKey` | int | Not Null | PK · FK → `DimStudents` |
| `ClassKey` | int | Not Null | PK · FK → `DimClasses` |
| `ActualEnrollmentPrice` | money | Not Null | Measure |

---

## DimClasses

One row per class (department and classroom collapsed in).

| Column | Type | Nullability | Key |
| --- | --- | --- | --- |
| `ClassKey` | int (identity) | Not Null | PK (surrogate) |
| `ClassID` | int | Not Null | |
| `ClassName` | nvarchar(100) | Not Null | |
| `ClassStartDate` | date | Not Null | |
| `ClassEndDate` | date | Not Null | |
| `CurrentClassPrice` | money | Not Null | |
| `MaxCourseEnrollment` | int | Not Null | |
| `ClassroomID` | int | Not Null | |
| `ClassroomName` | nvarchar(100) | Not Null | |
| `MaxClassroomSize` | int | Not Null | |
| `DepartmentID` | int | Not Null | |
| `DepartmentName` | nvarchar(100) | Not Null | |

---

## DimStudents

One row per student.

| Column | Type | Nullability | Key |
| --- | --- | --- | --- |
| `StudentKey` | int (identity) | Not Null | PK (surrogate) |
| `StudentID` | int | Not Null | |
| `StudentFullName` | nvarchar(200) | Not Null | |
| `StudentEmail` | nvarchar(100) | Not Null | |

---

## DimDates

One row per calendar date (2019–2029), plus `-1` (Unknown) and `-2` (Corrupt) members.

| Column | Type | Nullability | Key |
| --- | --- | --- | --- |
| `DateKey` | int | Not Null | PK |
| `FullDate` | date | Not Null | |
| `DateName` | nvarchar(50) | Not Null | |
| `MonthKey` | int | Not Null | |
| `MonthName` | nvarchar(50) | Not Null | |
| `QuarterKey` | int | Not Null | |
| `QuarterName` | nvarchar(50) | Not Null | |
| `YearKey` | int | Not Null | |
| `YearName` | nvarchar(50) | Not Null | |

---

*Back to [[Home]]*
