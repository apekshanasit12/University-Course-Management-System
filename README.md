# University Course Management System 📊

Final Project: a database system for managing students, courses, instructors, enrollments and departments.

## Objective

Apply a broad range of SQL concepts: CRUD, joins, subqueries, aggregation, filtering, sorting, string and date functions, window functions and the `CASE` expression.

## Tables

| Table | Stores | Fields |
|---|---|---|
| `Students` | Student information | StudentID, FirstName, LastName, Email, BirthDate, EnrollmentDate |
| `Courses` | Courses available | CourseID, CourseName, DepartmentID, Credits |
| `Instructors` | Course instructors | InstructorID, FirstName, LastName, Email, DepartmentID, Salary |
| `Enrollments` | Who is enrolled in what | EnrollmentID, StudentID, CourseID, EnrollmentDate |
| `Departments` | Academic departments | DepartmentID, DepartmentName |

Relationships: courses and instructors each belong to a department, and each enrollment links one student to one course.

## Assumptions

1. **Instructor salary:** query 8 needs a salary, but the brief's Instructors table has none, so a `Salary` column was added.
2. **Spelling:** the brief writes both `EnrolmentID` and `EnrollmentID`; `EnrollmentID` is used.
3. **Extra data:** rows were added to the sample data so that the limit of 5, "more than 5 students" and "more than 10 students" queries return meaningful results.
4. **Data Structures department:** kept under Mathematics (DepartmentID 2), as in the sample data.
5. **After 2022:** means an enrollment date of 1 January 2023 or later.
6. **Students per department:** based on the department of each course taken. A student is counted once per department, and can appear in both.
7. **Running total:** counts enrollments in date order, so a student taking two courses is counted twice.
8. **Senior / Junior:** Senior means the enrollment date is more than 4 years before the current date. The result changes with the day the query is run.
9. **CRUD:** uses temporary rows that are deleted afterwards.

## How to Run

1. Open `university.sql` in MySQL Workbench or another MySQL 8.0+ client.
2. Run the whole script. It drops any existing `UniversityCourseManagement` database and creates a new one.
3. Select individual queries to run them again.

The script was tested on MariaDB 10.11. Saved output is in `query_results.txt`.

## Database Setup

```sql
DROP DATABASE IF EXISTS UniversityCourseManagement;
CREATE DATABASE UniversityCourseManagement;
USE UniversityCourseManagement;

CREATE TABLE Departments (
    DepartmentID   INT PRIMARY KEY,
    DepartmentName VARCHAR(100) NOT NULL
);

CREATE TABLE Students (
    StudentID      INT PRIMARY KEY,
    FirstName      VARCHAR(50) NOT NULL,
    LastName       VARCHAR(50) NOT NULL,
    Email          VARCHAR(100) UNIQUE,
    BirthDate      DATE,
    EnrollmentDate DATE
);

CREATE TABLE Courses (
    CourseID     INT PRIMARY KEY,
    CourseName   VARCHAR(100) NOT NULL,
    DepartmentID INT,
    Credits      INT,
    FOREIGN KEY (DepartmentID) REFERENCES Departments(DepartmentID)
);

CREATE TABLE Instructors (
    InstructorID INT PRIMARY KEY,
    FirstName    VARCHAR(50) NOT NULL,
    LastName     VARCHAR(50) NOT NULL,
    Email        VARCHAR(100) UNIQUE,
    DepartmentID INT,
    Salary       DECIMAL(10,2),
    FOREIGN KEY (DepartmentID) REFERENCES Departments(DepartmentID)
);

CREATE TABLE Enrollments (
    EnrollmentID   INT PRIMARY KEY,
    StudentID      INT,
    CourseID       INT,
    EnrollmentDate DATE,
    UNIQUE (StudentID, CourseID),
    FOREIGN KEY (StudentID) REFERENCES Students(StudentID),
    FOREIGN KEY (CourseID) REFERENCES Courses(CourseID)
);

-- In each table, the first two rows are from the project brief; the rest are added test data.
INSERT INTO Departments VALUES
(1, 'Computer Science'),
(2, 'Mathematics');

INSERT INTO Students VALUES
(1,  'John',   'Doe',    'john.doe@email.com',     '2000-01-15', '2022-08-01'),
(2,  'Jane',   'Smith',  'jane.smith@email.com',   '1999-05-25', '2021-08-01'),
(3,  'Aarav',  'Shah',   'aarav.shah@email.com',   '2003-02-10', '2023-08-01'),
(4,  'Priya',  'Patel',  'priya.patel@email.com',  '2004-07-19', '2023-08-01'),
(5,  'Rohan',  'Mehta',  'rohan.mehta@email.com',  '2004-11-03', '2023-08-01'),
(6,  'Sneha',  'Iyer',   'sneha.iyer@email.com',   '2005-03-22', '2024-08-01'),
(7,  'Karan',  'Verma',  'karan.verma@email.com',  '2005-09-14', '2024-08-01'),
(8,  'Neha',   'Gupta',  'neha.gupta@email.com',   '2005-12-30', '2024-08-01'),
(9,  'Vikram', 'Rao',    'vikram.rao@email.com',   '2006-04-08', '2024-08-01'),
(10, 'Ananya', 'Nair',   'ananya.nair@email.com',  '2006-06-17', '2025-08-01'),
(11, 'Ishaan', 'Joshi',  'ishaan.joshi@email.com', '2006-08-25', '2025-08-01'),
(12, 'Meera',  'Desai',  'meera.desai@email.com',  '2007-01-09', '2025-08-01'),
(13, 'Arjun',  'Kapoor', 'arjun.kapoor@email.com', '2007-05-12', '2025-08-01'),
(14, 'Diya',   'Menon',  'diya.menon@email.com',   '2007-10-27', '2025-08-01');

INSERT INTO Courses VALUES
(101, 'Introduction to SQL', 1, 3),
(102, 'Data Structures',     2, 4),
(103, 'Calculus',            2, 4),
(104, 'Linear Algebra',      2, 3),
(105, 'Statistics',          2, 3),
(106, 'Discrete Mathematics',2, 3),
(107, 'Probability',         2, 3),
(108, 'Operating Systems',   1, 4);

INSERT INTO Instructors VALUES
(1, 'Alice', 'Johnson', 'alice.johnson@univ.com', 1, 85000.00),
(2, 'Bob',   'Lee',     'bob.lee@univ.com',       2, 80000.00),
(3, 'Carol', 'White',   'carol.white@univ.com',   1, 92000.00),
(4, 'David', 'Brown',   'david.brown@univ.com',   2, 78000.00);

INSERT INTO Enrollments VALUES
(1,  1,  101, '2022-08-01'),
(2,  2,  102, '2021-08-01'),
(3,  3,  101, '2023-08-01'),
(4,  4,  101, '2023-08-02'),
(5,  5,  101, '2023-08-03'),
(6,  6,  101, '2024-08-01'),
(7,  7,  101, '2024-08-02'),
(8,  8,  101, '2024-08-03'),
(9,  9,  101, '2024-08-04'),
(10, 10, 101, '2025-08-01'),
(11, 11, 101, '2025-08-02'),
(12, 12, 101, '2025-08-03'),
(13, 1,  102, '2022-08-05'),
(14, 3,  102, '2023-08-05'),
(15, 4,  102, '2023-08-06'),
(16, 5,  102, '2023-08-07'),
(17, 6,  102, '2024-08-05'),
(18, 13, 103, '2025-08-04'),
(19, 7,  104, '2024-08-06'),
(20, 8,  108, '2024-08-07');
```

## Queries

### 1. CRUD operations on all tables

```sql
-- A temporary row is used in each table, so the data above stays unchanged.

-- Create
INSERT INTO Departments VALUES (99, 'Physics');
INSERT INTO Students VALUES (99, 'Test', 'Student', 'test.student@email.com', '2005-01-01', '2026-08-01');
INSERT INTO Courses VALUES (999, 'Mechanics', 99, 3);
INSERT INTO Instructors VALUES (99, 'Test', 'Instructor', 'test.instructor@univ.com', 99, 70000.00);
INSERT INTO Enrollments VALUES (99, 99, 999, '2026-08-01');

-- Read
SELECT * FROM Departments;
SELECT * FROM Students;
SELECT * FROM Courses;
SELECT * FROM Instructors;
SELECT * FROM Enrollments;

-- Update
UPDATE Departments SET DepartmentName = 'Applied Physics' WHERE DepartmentID = 99;
UPDATE Students    SET Email = 'updated.student@email.com' WHERE StudentID = 99;
UPDATE Courses     SET Credits = 4 WHERE CourseID = 999;
UPDATE Instructors SET Salary = 75000.00 WHERE InstructorID = 99;
UPDATE Enrollments SET EnrollmentDate = '2026-08-05' WHERE EnrollmentID = 99;

-- Delete (child rows first, because of foreign keys)
DELETE FROM Enrollments WHERE EnrollmentID = 99;
DELETE FROM Instructors WHERE InstructorID = 99;
DELETE FROM Courses     WHERE CourseID = 999;
DELETE FROM Students    WHERE StudentID = 99;
DELETE FROM Departments WHERE DepartmentID = 99;
```

### 2. Students who enrolled after 2022

```sql
SELECT * FROM Students
WHERE EnrollmentDate > '2022-12-31';
```

### 3. Courses offered by the Mathematics department (limit 5)

```sql
SELECT c.CourseID, c.CourseName, c.Credits
FROM Courses c
INNER JOIN Departments d ON c.DepartmentID = d.DepartmentID
WHERE d.DepartmentName = 'Mathematics'
ORDER BY c.CourseID
LIMIT 5;
```

### 4. Number of students in each course, only courses with more than 5

```sql
SELECT c.CourseID, c.CourseName, COUNT(e.StudentID) AS StudentCount
FROM Courses c
INNER JOIN Enrollments e ON c.CourseID = e.CourseID
GROUP BY c.CourseID, c.CourseName
HAVING COUNT(e.StudentID) > 5;
```

### 5. Students enrolled in both Introduction to SQL and Data Structures

```sql
SELECT s.StudentID, s.FirstName, s.LastName
FROM Students s
INNER JOIN Enrollments e ON s.StudentID = e.StudentID
INNER JOIN Courses c ON e.CourseID = c.CourseID
WHERE c.CourseName IN ('Introduction to SQL', 'Data Structures')
GROUP BY s.StudentID, s.FirstName, s.LastName
HAVING COUNT(DISTINCT c.CourseName) = 2;
```

### 6. Students enrolled in either Introduction to SQL or Data Structures

```sql
SELECT DISTINCT s.StudentID, s.FirstName, s.LastName
FROM Students s
INNER JOIN Enrollments e ON s.StudentID = e.StudentID
INNER JOIN Courses c ON e.CourseID = c.CourseID
WHERE c.CourseName IN ('Introduction to SQL', 'Data Structures')
ORDER BY s.StudentID;
```

### 7. Average number of credits for all courses

```sql
SELECT AVG(Credits) AS AverageCredits
FROM Courses;
```

### 8. Maximum salary of instructors in Computer Science

```sql
SELECT MAX(i.Salary) AS MaxSalary
FROM Instructors i
INNER JOIN Departments d ON i.DepartmentID = d.DepartmentID
WHERE d.DepartmentName = 'Computer Science';
```

### 9. Number of students enrolled in each department

```sql
SELECT d.DepartmentName, COUNT(DISTINCT e.StudentID) AS StudentCount
FROM Departments d
LEFT JOIN Courses c ON d.DepartmentID = c.DepartmentID
LEFT JOIN Enrollments e ON c.CourseID = e.CourseID
GROUP BY d.DepartmentID, d.DepartmentName;
```

### 10. INNER JOIN: students and their courses

```sql
SELECT s.StudentID, s.FirstName, s.LastName, c.CourseName
FROM Students s
INNER JOIN Enrollments e ON s.StudentID = e.StudentID
INNER JOIN Courses c ON e.CourseID = c.CourseID
ORDER BY s.StudentID, c.CourseID;
```

### 11. LEFT JOIN: all students and their courses, if any

```sql
SELECT s.StudentID, s.FirstName, s.LastName, c.CourseName
FROM Students s
LEFT JOIN Enrollments e ON s.StudentID = e.StudentID
LEFT JOIN Courses c ON e.CourseID = c.CourseID
ORDER BY s.StudentID, c.CourseID;
```

### 12. Subquery: students in courses that have more than 10 students

```sql
SELECT StudentID, FirstName, LastName
FROM Students
WHERE StudentID IN (
    SELECT StudentID
    FROM Enrollments
    WHERE CourseID IN (
        SELECT CourseID
        FROM Enrollments
        GROUP BY CourseID
        HAVING COUNT(StudentID) > 10
    )
);
```

### 13. Year of each student's EnrollmentDate

```sql
SELECT StudentID, FirstName, LastName, YEAR(EnrollmentDate) AS EnrollmentYear
FROM Students;
```

### 14. Instructor full name

```sql
SELECT InstructorID, CONCAT(FirstName, ' ', LastName) AS FullName
FROM Instructors;
```

### 15. Running total of students enrolled in courses

```sql
SELECT e.EnrollmentID, c.CourseName, e.EnrollmentDate,
       COUNT(*) OVER (ORDER BY e.EnrollmentDate, e.EnrollmentID) AS RunningTotal
FROM Enrollments e
INNER JOIN Courses c ON e.CourseID = c.CourseID
ORDER BY e.EnrollmentDate, e.EnrollmentID;
```

### 16. Label students as Senior or Junior

```sql
SELECT StudentID, FirstName, LastName, EnrollmentDate,
       CASE
           WHEN EnrollmentDate < DATE_SUB(CURDATE(), INTERVAL 4 YEAR) THEN 'Senior'
           ELSE 'Junior'
       END AS StudentLabel
FROM Students;
```
