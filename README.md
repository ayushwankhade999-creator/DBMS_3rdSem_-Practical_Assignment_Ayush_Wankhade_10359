# DBMS Practical Assignment

**Name:** `Ayush Wankhade`  
**Roll Number:** `RU-25-10359`  
**Platform:** PostgreSQL 15+  
**Selected practicals:** Unit 1: Q1.1, Q1.2 · Unit 2: Q2.1, Q2.2 · Unit 3: Q3.1, Q3.2 · Unit 4: Q4.1, Q4.2 · Unit 5: Q5.1, Q5.2

> This repository contains exactly two practicals from each unit, as required by the assignment. Replace the identity placeholders in this README and in every SQL header before submission.

## Repository structure

```text
DBMS-Practical-Ayush-Wankhade-RU-25-10359/
├── README.md
├── Unit_1/
│   ├── Unit_1_Q1_1.sql
│   ├── Unit_1_Q1_2.sql
│   └── outputs/
├── Unit_2/
│   ├── Unit_2_Q2_1.sql
│   ├── Unit_2_Q2_2.sql
│   └── outputs/
├── Unit_3/
│   ├── Unit_3_Q3_1.sql
│   ├── Unit_3_Q3_2.sql
│   └── outputs/
├── Unit_4/
│   ├── Unit_4_Q4_1.sql
│   ├── Unit_4_Q4_2.sql
│   └── outputs/
└── Unit_5/
    ├── Unit_5_Q5_1.sql
    ├── Unit_5_Q5_2.sql
    └── outputs/
```

## Execution

1. Install PostgreSQL and open pgAdmin or `psql`.
2. Create a database, for example `dbms_practical`.
3. Run each `.sql` file in its own query tab or with `psql -d dbms_practical -f filename.sql`.
4. Unit 5 requires permission to create roles. Run it using a PostgreSQL superuser, or remove/adjust the role-management section if your lab account does not have `CREATEROLE`.
5. Capture genuine screenshots or save terminal output for the table creation, sample queries, constraint failures, transaction demonstrations, function/procedure calls, and trigger audit rows. Place the evidence in the matching `Unit_n/outputs/` folder.

## Practical list

| Unit | Question | Practical |
|---|---|---|
| 1 | 1.1 | University Database Blueprint |
| 1 | 1.2 | Relational Database Design for a Clinic |
| 2 | 2.1 | ER Model for a Campus Placement System |
| 2 | 2.2 | Relational Model, Keys & Integrity Constraints |
| 3 | 3.1 | Academic Records: DDL, DML & Constraints |
| 3 | 3.2 | Retail Analytics Using Joins, Subqueries & Aggregates |
| 4 | 4.1 | Functional Dependency & Candidate-Key Analyzer |
| 4 | 4.2 | Normalization Case Study: 1NF to BCNF |
| 5 | 5.1 | PL/pgSQL Stored Procedure & Function Toolkit |
| 5 | 5.2 | Automated Audit Trail Using Triggers |

## Notes

- Scripts use PostgreSQL syntax.
- Run scripts in the listed order only when a later script depends on objects created earlier; otherwise each practical is designed to be independently executable.
- Some demonstrations intentionally show invalid statements inside exception-handling blocks so that the script continues after proving a constraint violation.
- Do not submit screenshots of expected output as execution evidence. Run the scripts in your own PostgreSQL environment and capture the actual results.
