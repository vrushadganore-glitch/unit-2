# Student Record and Academic Management System

> **Data Organization using Python Collections** — A beginner-friendly, menu-driven console application and documentation suite demonstrating **Strings, Lists, Tuples, Sets, and Dictionaries** in Python.

---

## Project Overview

This college project models an end-to-end **Student Record and Academic Management System** using only Python's standard built-in data structures and control flow—without external libraries, databases, or GUI frameworks.

### Key Features
- **Complete CRUD Operations**: Add, Search, Update, Delete, and Display student records.
- **Duplicate & Input Validation**: Prevents duplicate roll numbers and registration numbers; validates emails, 10-digit phone numbers, `DD-MM-YYYY` dates, and `0–100` marks/attendance ranges.
- **Academic Analytics**: Calculates per-student and class averages, assigns letter grades (`A+` to `F`), finds highest scorer(s) including ties, counts total/department-wise students, and lists students by department.
- **Set-Based Insights & Club Management**: Extracts unique departments and subjects; manages student club memberships and demonstrates **Union (`|`)**, **Intersection (`&`)**, and **Difference (`-`)**.
- **Academic Summary Report**: Displays pass/fail counts, department averages, attendance alerts (`< 75%`), and active club participation.
- **Preloaded Sample Data**: Includes 5 sample students and 3 clubs so every feature works immediately on startup.

---

## Python Collections Mapping

| Python Collection | Usage in Project |
| :--- | :--- |
| **Strings (`str`)** | Student names, department codes, addresses, email IDs, phone numbers, registration numbers, DOBs, subject names |
| **Lists (`list`)** | Master `students` list, `subjects` list, `marks` list, `attendance` list |
| **Tuples (`tuple`)** | Immutable student identity `(roll_number, registration_number, dob)` |
| **Sets (`set`)** | Unique departments, unique subjects, club member roll-number sets (Union, Intersection, Difference) |
| **Dictionaries (`dict`)** | Complete student profiles (`identity`, `name`, `department`, `subjects`, `marks`, `attendance`, `contact`) and `clubs` directory |

---

## Project Structure

```text
StudentRecordManagementSystem/
├── .gitignore
├── README.md
├── docs/
│   ├── problem_analysis.md
│   ├── data_structure_selection.md
│   ├── algorithms.md
│   ├── flowcharts.md
│   ├── pseudocode.md
│   ├── testing_report.md
│   └── observations.md
├── exercises/
│   ├── string_exercises.py
│   ├── list_exercises.py
│   ├── tuple_exercises.py
│   ├── set_exercises.py
│   └── dictionary_exercises.py
├── src/
│   └── student_management.py
└── screenshots/
    ├── .gitkeep
    └── README.md
```

---

## Prerequisites

- **Python 3.8 or higher** (uses only the Python Standard Library — zero `pip install` steps required).

---

## How to Run

### 1. Run the Integrated Student Management System
Open a terminal in the project root directory (`StudentRecordManagementSystem`) and run:

```bash
python src/student_management.py
```

*(On some systems, use `python3 src/student_management.py`.)*

### 2. Run Individual Collection Exercises
You can run each standalone collection demonstration script separately:

```bash
python exercises/string_exercises.py
python exercises/list_exercises.py
python exercises/tuple_exercises.py
python exercises/set_exercises.py
python exercises/dictionary_exercises.py
```

---

## Main Menu Preview

```text
=======================================================
  STUDENT RECORD & ACADEMIC MANAGEMENT SYSTEM
=======================================================
  1.  Add Student
  2.  Search Student
  3.  Update Student
  4.  Delete Student
  5.  Display All Students
  6.  Calculate Average Marks
  7.  Find Highest Scorer
  8.  List Students by Department
  9.  Count Total Students
  10. Display Unique Departments
  11. Display Subjects
  12. Manage Student Clubs
  13. Generate Academic Reports
  14. Exit
=======================================================
```

---

## Documentation Index

- [Problem Analysis](docs/problem_analysis.md) — Data entities, inputs/outputs, and entity relationships
- [Data Structure Selection](docs/data_structure_selection.md) — Justification of Strings, Lists, Tuples, Sets, and Dictionaries
- [Algorithms](docs/algorithms.md) — Step-by-step algorithms for all core operations
- [Flowcharts](docs/flowcharts.md) — Mermaid flowcharts for CRUD, analytics, and reporting
- [Pseudocode](docs/pseudocode.md) — Structured pseudocode for every module
- [Testing Report](docs/testing_report.md) — Manual test cases, edge cases, and static dry-run trace tables
- [Observations](docs/observations.md) — Design insights, trade-offs, and viva takeaways

---

## Screenshots

Place console output screenshots of the running application and exercises inside the [screenshots/](screenshots/) directory. See [screenshots/README.md](screenshots/README.md) for suggested captures.
