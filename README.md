
# Student Result & Performance Management — Student Academic Analysis

## Project Overview
This project presents a **Student Result & Academic Performance Report** created as an Academic Data Coordinator. The spreadsheet analyzes the academic performance of **25 students** across **Python**, **Excel**, and **SQL**, calculates totals, percentages, grades, and pass/fail status, highlights students scoring below 60%, summarizes batch-wise performance using a Pivot Table, and visualizes key insights through an interactive dashboard layout.

---

## Dataset Structure (`A15:J40`)
The main table starts at **Row 15** with a dark blue header row (`#2F5597`) and top dashboard charts positioned in **Rows 1–14**.

| Column | Field Name | Description |
| :--- | :--- | :--- |
| **A** | `Student ID` | Unique student identifier (`STU001` – `STU025`) |
| **B** | `Student Name` | Full name of the student |
| **C** | `Batch` | Assigned batch (`Batch A`, `Batch B`, `Batch C`) |
| **D** | `Python Marks` | Marks scored in Python |
| **E** | `Excel Marks` | Marks scored in Excel |
| **F** | `SQL Marks` | Marks scored in SQL |
| **G** | `Total Marks` | Sum of marks across all three subjects |
| **H** | `Percentage` | Percentage calculated out of 300 maximum marks |
| **I** | `Grade` | Letter grade assigned via Nested `IF` |
| **J** | `Result` | `Pass` or `Fail` status based on subject-wise pass criteria |

---

## Practical Tasks & Formulas Used

### 1. Calculate Total Marks (`G16:G40`)
```excel
=SUM(D16:F16)
```

### 2. Calculate Percentage (`H16:H40`)
Assuming maximum marks are `300`, formatted to two decimal places (`0.00`):
```excel
=(G16/300)*100
```

### 3. Assign Grades Using Nested `IF` (`I16:I40`)
- **90% and above:** `A+`
- **80% to below 90%:** `A`
- **70% to below 80%:** `B`
- **60% to below 70%:** `C`
- **Below 60%:** `D`

```excel
=IF(H16>=90,"A+",IF(H16>=80,"A",IF(H16>=70,"B",IF(H16>=60,"C","D"))))
```

### 4. Identify Pass / Fail Status (`J16:J40`)
Pass criteria requires at least **35 marks in every subject**:
```excel
=IF(AND(D16>=35,E16>=35,F16>=35),"Pass","Fail")
```

### 5. Highest & Lowest Percentage (`M16:M17`)
- **Highest Percentage:** `=MAX(H16:H40)` → `94.00`
- **Lowest Percentage:** `=MIN(H16:H40)` → `36.33`

### 6. Subject-Wise Average Marks (`M22:M24`)
- **Python Average:** `=AVERAGE(D16:D40)` → `71.48`
- **Excel Average:** `=AVERAGE(E16:E40)` → `72.84`
- **SQL Average:** `=AVERAGE(F16:F40)` → `71.92`

### 7. Count Failed Students (`M18`)
```excel
=COUNTIF(J16:J40,"Fail")
```
- **Result:** `3` failed students

### 8. Count Students Scoring Above 80% (`M19`)
```excel
=COUNTIF(H16:H40,">80")
```
- **Result:** `11` students above 80%

---

## Conditional Formatting, Pivot Table & Charts

### 9. Conditional Formatting (Below 60%)
- **Range:** `A16:J40`
- **Rule Type:** Custom formula
- **Formula:**
  ```excel
  =$H16<60
  ```
- **Style:** Light red fill highlight to quickly spot students scoring below 60%.

### 10. Pivot Table (Batch-Wise Average Percentage)
Created in `Pivot Table 1` from `A15:J40`:
- **Rows:** `Batch`
- **Values:** `Percentage` summarized by **AVERAGE**
  - **Batch A:** `74.22`
  - **Batch B:** `65.13`
  - **Batch C:** `76.63`
  - **Grand Total:** `72.08`

### 11. Dashboard Charts (`Rows 1–14`)
- **Grade Distribution Chart (`Students vs Grade`):** Horizontal bar chart showing student counts across `A+`, `A`, `B`, `C`, and `D`.
- **Subject-Wise Average Chart (`Average Marks`):** Column chart comparing average marks for `Python`, `Excel`, and `SQL`.
- **Batch-Wise Performance Chart (`Avg Percentage`):** Chart displaying average percentage across `Batch A`, `Batch B`, and `Batch C`.

---

## Expected Output
A clean, structured **Student Result & Academic Performance Report** combining top-level visual charts, summary metrics, conditional highlighting, a batch-wise Pivot Table, and complete student-level performance calculations.
