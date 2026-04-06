# Prototype, UI Mockups, and Basic Module Implementation

## 1. Purpose
This document summarizes:
1. The current prototype and UI mockups used by the Online Exam Proctor system.
2. The basic module implementation for login/authentication.
3. The database setup and initialization basics.
4. Core CRUD functions for student management.

## 2. Prototype and UI Mockups

### 2.1 Prototype Scope
The system includes two user perspectives:
1. Student flow for exam participation and monitoring.
2. Admin flow for student management and exam result review.

### 2.2 Main Student Screens (Prototype)
Current template-driven screens in the student journey:
1. `login.html` (login entry)
2. `ExamRules.html` (exam rules and regulations)
3. `ExamFaceInput.html` (face capture)
4. `ExamConfirmFaceInput.html` (face capture confirmation)
5. `ExamSystemCheck.html` (device/system compatibility check)
6. `ExamSystemCheckError.html` (system check failure)
7. `Exam.html` (main exam interface)
8. `ExamResultPass.html` and `ExamResultFail.html` (final result screens)

### 2.3 Main Admin Screens (Prototype)
Current template-driven screens in the admin journey:
1. `Students.html` (student CRUD panel)
2. `Results.html` (result listing)
3. `ResultDetails.html` (detailed violation/result summary)
4. `ResultDetailsVideo.html` (violation evidence video page)

### 2.4 UI Mockup and Media Assets
The current project stores visual mockups and UI assets in `static/img`.

Representative assets include:
1. Face and camera flow: `Take-photo.png`, `Detect-face.png`, `Not-detect-face.png`, `confirm.png`
2. Proctoring warnings and states: `Talking.png`, `Detect-two-persons.png`, `error.png`, `error2.png`
3. General presentation and backgrounds: `bg.png`, `bg.svg`, `wave.png`, `img-bg-01.png`
4. User context visuals: `hands-working-with-laptop-title-online-study-screen.jpg`, `close-up-hands-typing-keyboard.jpg`

### 2.5 High-Level User Flow (Prototype)
1. User logs in.
2. Student reads rules.
3. Student captures face for verification.
4. Student runs system compatibility checks.
5. Student starts exam while proctoring modules run in parallel.
6. System computes result/trust score.
7. Admin can review students and exam records.

## 3. Basic Module Implementation

### 3.1 Login Module
The login module is implemented in `app.py` via:
1. `GET /` to render the login page.
2. `POST /login` to validate credentials from MySQL.

Current login behavior:
1. Reads `username` and `password` from form input.
2. Queries `students` table.
3. If no match, shows an error flash message and redirects to login.
4. If role is `STUDENT`, redirects to `/rules`.
5. If role is admin, redirects to `/adminStudents`.

Notes:
1. Login currently stores user context in global variables (`studentInfo`) and not in a robust session model.
2. Password is currently handled as plain text.
3. The SQL statement in login uses string concatenation and should be parameterized.

### 3.2 Database Setup
The project is configured for MySQL using `flask_mysqldb`.

Current database configuration (from `app.py`):
1. Host: `localhost`
2. User: `root`
3. Password: empty string (`''`)
4. Database: `examproctordb`

Minimal schema required for login and student CRUD:

```sql
CREATE DATABASE IF NOT EXISTS examproctordb;
USE examproctordb;

CREATE TABLE IF NOT EXISTS students (
    ID INT AUTO_INCREMENT PRIMARY KEY,
    Name VARCHAR(100) NOT NULL,
    Email VARCHAR(120) NOT NULL UNIQUE,
    Password VARCHAR(255) NOT NULL,
    Role VARCHAR(20) NOT NULL DEFAULT 'STUDENT'
);
```

Example seed records:

```sql
INSERT INTO students (Name, Email, Password, Role)
VALUES
('Admin User', 'admin@exam.local', 'admin123', 'ADMIN'),
('Student One', 'student1@exam.local', 'student123', 'STUDENT');
```

## 4. Core CRUD Implementation (Students)

Student CRUD is implemented in `app.py` and rendered through `Students.html`.

### 4.1 Create
1. Route: `POST /insertStudent`
2. Operation: Inserts new student (`Name`, `Email`, `Password`, `Role='STUDENT'`)

### 4.2 Read
1. Route: `GET /adminStudents`
2. Operation: Reads all student records where `Role='STUDENT'`

### 4.3 Update
1. Route: `POST /updateStudent`
2. Operation: Updates student `Name`, `Email`, and `Password` by `ID`

### 4.4 Delete
1. Route: `GET /deleteStudent/<stdId>`
2. Operation: Deletes student by `ID`

## 5. Summary of Current Implementation Status

### 5.1 Implemented
1. End-to-end student exam journey screens are available.
2. Admin interface includes student CRUD and results viewing.
3. MySQL connectivity and core student operations are integrated.

### 5.2 Immediate Improvement Recommendations
1. Replace plain text passwords with hashed passwords.
2. Use parameterized query for login to prevent SQL injection.
3. Add role-based session guards for admin/student routes.
4. Add database migration/version control for schema changes.

## 6. Conclusion
The current prototype already demonstrates complete front-end flow and basic back-end modules for authentication and student management. With security hardening (password hashing, query parameterization, session controls), the system can move from prototype quality toward production readiness.
