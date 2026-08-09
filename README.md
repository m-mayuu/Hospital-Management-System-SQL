# 🏥 Hospital Management System

## 📌 Project Overview

A MySQL-based Hospital Management System designed to manage departments, doctors, patients, appointments, staff, and billing information.

This project also demonstrates practical SQL concepts using a relational database.

## 🎯 Objective

- Design a relational hospital database
- Create and connect related tables
- Insert and manage sample data
- Practice SQL queries on real-world hospital data

## 🛠️ Technologies Used

- **MySQL**
- **SQL**
- **Git & GitHub**

## 🗂️ Database Tables

The project contains 6 tables:

1. **DEPT** — Hospital departments
2. **DOCTOR** — Doctor information
3. **PATIENT** — Patient information
4. **APPOINTMENT** — Patient appointments
5. **STAFF** — Hospital staff
6. **BILL** — Patient billing information

## 🔗 Relationship Overview

```text
DEPT
 ├── DOCTOR
 └── STAFF

DOCTOR ──┐
         ├── APPOINTMENT ─── PATIENT ─── BILL
PATIENT ─┘
```

### Main Relationships

- `DOCTOR.DEPT_ID` → `DEPT.DEPT_ID`
- `STAFF.DEPT_ID` → `DEPT.DEPT_ID`
- `APPOINTMENT.P_ID` → `PATIENT.P_ID`
- `APPOINTMENT.DR_ID` → `DOCTOR.DR_ID`
- `BILL.P_ID` → `PATIENT.P_ID`

## 🔍 SQL Concepts Covered

The project includes 50 tested queries covering:

- SELECT and WHERE
- DISTINCT
- ORDER BY and LIMIT
- AND, OR and NOT
- IN, BETWEEN and LIKE
- Aggregate functions
- GROUP BY and HAVING
- INNER JOIN and LEFT JOIN
- Multiple-table JOINs
- Date queries
- Subqueries
- CASE
- UNION
- Project-based SQL queries

## 📁 Project Structure

```text
Hospital-Management-System-SQL/
│
├── database/
│   ├── 01_create_database.sql
│   ├── 02_create_tables.sql
│   └── 03_insert_data.sql
│
├── queries/
│   └── 04_queries.sql
│
├── screenshots/
│
└── README.md
```

## ▶️ How to Run

1. Create the `Hospital_Management_System` database.
2. Run the table creation SQL file.
3. Run the data insertion SQL file.
4. Open and execute `queries/04_queries.sql` in MySQL.

## 📸 Sample Results

### Database Tables
![Database Tables](screenshots/database-tables.png)

### Appointment Query
![Appointment Query](screenshots/appointment-results.png)

### Query Result
![Query Result](screenshots/query-results.png)


## 👨‍💻 Author

**Mayur Prakash Mali**

**B.Sc. Computer Science**


