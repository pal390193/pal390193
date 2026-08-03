🎓 College ERP Management System - MySQL Capstone Project
📋 Project Overview
The College ERP Management System is a comprehensive relational database designed to efficiently manage academic and administrative operations within a college. This project features complete database design, structured table schemas with Primary & Foreign Keys, meaningful realistic records, essential SQL concepts implementation, and analytical business report queries.  
🗄️ Entity-Relationship (ER) Diagram Architecture
The ER diagram below illustrates the structural relationships and cardinality between the 6 core tables of the College ERP System using Primary Keys (PK) and Foreign Keys (FK).

🏗️ Database Schema & Setup Scripts
Here is the complete SQL script to create the database and its core tables:
CREATE DATABASE CollegeERP_DB;
USE CollegeERP_DB;

-- 1. Departments Table
CREATE TABLE Departments (
    Dept_ID INT PRIMARY KEY,
    Dept_Name VARCHAR(50) NOT NULL,
    HOD_Name VARCHAR(50) NOT NULL
);

-- 2. Faculty Table
CREATE TABLE Faculty (
    Faculty_ID INT PRIMARY KEY,
    Faculty_Name VARCHAR(50) NOT NULL,
    Email VARCHAR(100),
    Dept_ID INT,
    Salary DECIMAL(10,2),
    FOREIGN KEY (Dept_ID) REFERENCES Departments(Dept_ID)
);

-- 3. Courses Table
CREATE TABLE Courses (
    Course_ID INT PRIMARY KEY,
    Course_Name VARCHAR(50) NOT NULL,
    Credits INT,
    Dept_ID INT,
    FOREIGN KEY (Dept_ID) REFERENCES Departments(Dept_ID)
);

-- 4. Students Table
CREATE TABLE Students (
    Student_ID INT PRIMARY KEY,
    Student_Name VARCHAR(50) NOT NULL,
    Gender VARCHAR(10),
    Enrollment_Date DATE,
    Dept_ID INT,
    Phone_Number VARCHAR(15),
    FOREIGN KEY (Dept_ID) REFERENCES Departments(Dept_ID)
);

-- 5. Attendance Table
CREATE TABLE Attendance (
    Attendance_ID INT PRIMARY KEY,
    Student_ID INT,
    Course_ID INT,
    Total_Classes INT,
    Classes_Attended INT,
    FOREIGN KEY (Student_ID) REFERENCES Students(Student_ID),
    FOREIGN KEY (Course_ID) REFERENCES Courses(Course_ID)
);

-- 6. Exams Table
CREATE TABLE Exams (
    Exam_ID INT PRIMARY KEY,
    Student_ID INT,
    Course_ID INT,
    Exam_Name VARCHAR(50),
    Marks_Obtained INT,
    Max_Marks INT,
    FOREIGN KEY (Student_ID) REFERENCES Students(Student_ID),
    FOREIGN KEY (Course_ID) REFERENCES Courses(Course_ID)
);

⚙️ Required SQL Concepts Implemented
1.The project demonstrates core SQL and database management concepts:
2.DDL & DML Operations: Used ALTER TABLE, UPDATE, and DELETE commands.
3.Filtering & Sorting: Queried data efficiently using WHERE conditions and sorted results via ORDER BY.
4.Aggregation & Grouping: Used GROUP BY and HAVING clauses along with aggregate functions (AVG, MAX, MIN, SUM, COUNT).
5.Joins: Implemented INNER JOIN and LEFT JOIN to combine related records across multiple tables.
6.Subqueries: Used nested queries for advanced filtering.

📊 Business Reports & Analytics Queries
The system includes analytical queries designed to generate key performance indicators (KPIs) and operational reports:
1.Department-wise Total Students: Counts the number of students per department using a LEFT JOIN.
2.Average Marks Obtained in Each Course: Calculates average exam scores across courses.
3.Top 5 Performing Students: Ranks students based on highest marks obtained.
4.Faculty List with Respective Departments: Maps faculty members to their respective departments.
5.Students Attendance Percentage: Computes precise attendance ratios for students.
6.Total Salary Expenditure per Department: Aggregates faculty payroll expenses.
7.Course Credits Overview: Displays course structures and credit weights by department.
8.Recent Student Enrollments: Filters students enrolled after a specified date.
9.Maximum Marks Scored in Exam Types: Tracks peak academic scores.
10.Overall System Summary KPI Dashboard: Provides a macro-level overview of total students, faculty, courses, and departments.

🛠️ Technologies Used
Database Management System: MySQL
Management Tool: MySQL Workbench
Language: SQL (Structured Query Language)

👨‍💻 Author
Created as part of the MySQL Capstone Project.




