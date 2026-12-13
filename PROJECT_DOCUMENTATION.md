University Labs Management System

1. Project Overview

The University Labs Management System is a database project designed to organize and manage university laboratories, students, course schedules, and equipment fault reports.

The system uses a relational database to store information and maintain relationships between students, instructors, laboratories, and reported faults.

2. Project Objectives

* Manage student information.
* Organize instructors and course schedules.
* Associate laboratories with their schedules.
* Record and classify equipment fault reports.
* Track the number of broken computers in each laboratory.
* Manage spare parts and their availability.

3. Technologies Used

* MySQL
* MySQL Workbench
* SQL

4. Database Structure

The database is named university_labs and contains seven main tables:

Table	Description
students	Stores student information, including name, major, email, phone, and study year.
teacher_courses	Stores instructor information, course names, and course schedules.
labs	Stores laboratory numbers, study days, and associated schedules.
lab_broken_computers	Tracks the number of broken computers in each laboratory.
fault_reports	Stores equipment fault reports, descriptions, and fault classifications.
spare_parts	Stores spare-part names, quantities, and availability.
enrollments	Connects students with scheduled courses.

5. Database Relationships

The database uses primary keys and foreign keys to maintain relationships between its tables.

* enrollments connects students and teacher_courses.
* labs can be associated with a schedule in teacher_courses.
* fault_reports is connected to labs.
* lab_broken_computers is connected to labs.
* The enrollments table uses a composite primary key consisting of student_id and schedule_id.

6. Database Functions and Triggers

Fault Classification Function

The function fn_fault_type analyzes the fault description and classifies the fault as:

* Hardware
* Software
* Unknown

Fault Classification Trigger

The trigger trg_fault_classify runs before inserting a new fault report. If the fault type is unknown, it uses the classification function to determine the fault type.

Broken Computer Count Trigger

The trigger trg_fault_count runs after inserting a fault report. It automatically updates the broken computer count for the related laboratory.

7. Main Features

* Student information management.
* Instructor and course schedule management.
* Laboratory organization.
* Equipment fault reporting.
* Automatic fault classification.
* Automatic broken computer counting.
* Spare-parts inventory management.
* Relational database constraints.

8. Project Files

* University_Labs_Project.sql – SQL database script.
* ER DEGREM.png – Entity Relationship Diagram.
* README.md – Project overview and main information.
* PROJECT_DOCUMENTATION.md – Detailed project documentation.

9. Conclusion

The University Labs Management System provides a structured way to manage university laboratory information using MySQL. It demonstrates relational database design, primary and foreign keys, SQL functions, triggers, and data management.
