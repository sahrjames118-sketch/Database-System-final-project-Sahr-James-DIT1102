 # University Student Management System

A Python/PyQt6 desktop application backed by a PostgreSQL relational database. This repository contains the Database Systems implementation of a University Student Management System. It uses Python, PyQt6, and PostgreSQL, with a layered application structure and a relational database designed for university administration.

## 1. Features

- Login and registration with bcrypt password hashing and administrator approval.
- Role-based access for Admin, Registrar, Lecturer, and Student.
- University setup and logo selection.
- Faculty, department, programme, and course management.
- Student records with optional login-account linking.
- Course enrolment by academic year and semester.
- Attendance marking and attendance summaries.
- Grade entry, grade-point calculation, GPA reporting, and transcripts.
- Student fee accounts, payments, receipts, and outstanding balances.
- Audit trail, dashboard figures, at-risk student reporting, CSV and Excel exports.

## 2. Technology

- Python 3.10 or later
- PyQt6
- PostgreSQL 14 or later
- psycopg2-binary
- bcrypt
- python-dotenv
- openpyxl

## 3. Project structure

```text
Student_Management_System/
├── main.py
├── config.py
├── database.py
├── seed_demo.py
├── requirements.txt
├── .env.example
├── models/
├── repositories/
├── services/
├── ui/
├── sql/
│   ├── 01_schema.sql
│   ├── 02_advanced_features.sql
│   ├── 03_sample_data.sql
│   └── 04_presentation_queries.sql
├── tests/
└── docs/
```

`repositories/` and `services/` are intentionally plural because this is how the existing Python modules import them.

## 4. Installation on Windows

Open the project folder in PyCharm. Open **Terminal** at the bottom of PyCharm and run:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

If PowerShell blocks activation, run this once in the current terminal and activate again:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.venv\Scripts\Activate.ps1
```

## 5. PostgreSQL setup

1. Install and start PostgreSQL.
2. In pgAdmin, create a database named `student_management_system_db` (or use a different name and update `.env`).
3. Copy `.env.example` to a new file named `.env` in the project root.
4. Put your actual local PostgreSQL password in `DB_PASSWORD`. Do not include `.env` in GitHub or share it publicly.
5. Run the schema bootstrap:

```powershell
python database.py
```

The bootstrap runs `sql/01_schema.sql` and `sql/02_advanced_features.sql` in one transaction. It creates the tables, constraints, views, indexes, functions, procedures, and triggers. It does not automatically insert sample students or a demo administrator.

### Optional classroom demo data

To create the demo administrator and a basic sample faculty/department/programme:

```powershell
python seed_demo.py
```

Demo account:

- Username: `demo_admin`
- Password: `ChangeMe123!`

Change this password immediately after the first login. Do not use the demo account for real university records.

To load the extra fictional sample student, course, enrolment, grade, and fee data, open `sql/03_sample_data.sql` in pgAdmin Query Tool while connected to `student_management_system_db`, then execute it. The sample identity and address are fictional classroom data.

## 6. Run the application

From the project root, with the virtual environment active:

```powershell
python main.py
```

On first startup, the application initializes the database schema. If university settings do not exist, the setup form opens. The first Admin account must be provisioned using the instructions in `docs/FIRST_ADMIN.md`, or created by running the optional demo seed.

## 7. Database design and advanced features

The relational schema is documented in `docs/DATABASE_DESIGN.md` and `docs/physical_model.dot` (rendered diagram: `docs/physical_model.png`). The design separates login identities, student profiles, academic structure, course activity, and finance to reduce duplication and update anomalies.

Advanced PostgreSQL items included:

- **Views:** `v_student_academic_profile`, `v_enrollment_roster`, `v_grade_results`, `v_fee_balances`, `v_attendance_summary`.
- **Indexes:** role/status, student programme, course lecturer, enrolment period, attendance date, grade period, fee period, audit time, and unread notifications.
- **Functions:** `fn_grade_point`, `fn_student_gpa`, `fn_fee_balance`.
- **Stored procedures:** `sp_enroll_student`, `sp_record_fee_payment`.
- **Triggers:** calculate grade results, validate grade enrolment, validate attendance enrolment, and audit enrolment/attendance/grade/fee/payment changes.
- **Transactions:** repository/service operations use the `get_connection()` context manager; it commits on success and rolls back on exceptions. The payment procedure locks the fee row using `SELECT ... FOR UPDATE` to protect against concurrent overpayment.

The course and fee procedures are called by the existing application repository/service methods, not simply included as unused examples.

## 8. Test the project

Run the included unit and source-contract tests:

```powershell
python -m unittest discover -s tests -v
```

These tests do not replace a live PostgreSQL integration test. After creating the database and installing requirements, test the actual PyQt6 application and execute the SQL demonstration script against your own local PostgreSQL database.

## 9. SQL presentation demonstration

Open `sql/04_presentation_queries.sql` in pgAdmin Query Tool and run the queries section by section. It includes CRUD examples, joins, aggregates, views, indexes, function calls, stored-procedure calls, and transaction examples. Read the comments before executing data-changing statements.

 presentation sequence:

1. Explain the entities and relationships using the physical model.
2. Show table definitions, keys, constraints, and normalization.
3. Demonstrate student/course/enrolment CRUD and joins.
4. Show the views and indexes.
5. Demonstrate the GPA and fee functions.
6. Show enrolment and payment procedures and database triggers.
7. Demonstrate `BEGIN`, `COMMIT`, and `ROLLBACK`.
8. Run the PyQt6 application and show that the same records appear in the frontend.


## 10. Important academic note

The grade thresholds and grade-point values in `services/grade_service.py` and `sql/02_advanced_features.sql` are a demonstration policy, not an official university grading regulation. 