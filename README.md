🎓 University Labs Management System (ULMS)

A Database Management System for Organizing University Computer Labs

Manage Students • Course Schedules • Laboratories • Fault Reports • Spare Parts

⸻

📌 1. Project Overview

The University Labs Management System (ULMS) is a database project developed to organize and manage university computer laboratories and their related information.

The system focuses on managing student records, instructor course schedules, laboratory information, equipment fault reports, broken computer records, and spare parts inventory.

The project uses a relational database designed with MySQL to store data, maintain relationships between tables, and automate selected database operations using SQL functions and triggers.

⸻

🎯 2. Project Objectives

The main objectives of this project are:

* Organize and manage student information.
* Store instructor and course schedule information.
* Associate laboratories with course schedules.
* Record equipment fault reports.
* Classify reported faults automatically.
* Track the number of broken computers in each laboratory.
* Manage spare parts and their availability.
* Apply relational database concepts, primary keys, foreign keys, and constraints.
* Use SQL functions and triggers to automate database operations.

⸻

✨ 3. Main Features

👨‍🎓 Student Management

* Store and organize student information.
* Maintain student records in the database.
* Connect students with their course schedules through enrollments.

👨‍🏫 Instructor and Course Schedule Management

* Store instructor and course schedule information.
* Organize course schedules.
* Associate laboratory information with schedules.

🏫 Laboratory Management

* Store university laboratory information.
* Connect laboratories with related records.
* Track broken computers in each laboratory.

🛠️ Fault Reports Management

* Store equipment fault reports.
* Classify fault descriptions as Hardware or Software.
* Use a database trigger to classify reports when the fault type is Unknown.

💻 Broken Computers Tracking

* Maintain broken computer counts for laboratories.
* Automatically update the count when a new fault report is inserted.

🔩 Spare Parts Management

* Store spare parts information.
* Track available quantities.
* Automatically determine spare part availability based on quantity.

⸻

🗄️ 4. Database Design

The database is named:

university_labs

It contains 7 main tables:

Table Name	Description
students	Stores student information.
teacher_courses	Stores instructor and course schedule information.
labs	Stores university laboratory information.
lab_broken_computers	Tracks broken computers in laboratories.
fault_reports	Stores equipment fault reports and their classifications.
spare_parts	Stores spare parts information and quantities.
enrollments	Connects students with their course schedules.

⸻

🔗 5. Database Relationships

The database uses relational connections to organize information and maintain data integrity.

The main relationships include:

* Students and Enrollments: The enrollments table connects students with their course schedules.
* Teacher Courses and Enrollments: The enrollments table references course schedule records.
* Labs and Teacher Courses: Laboratories can be associated with course schedules.
* Labs and Fault Reports: Fault reports are connected to laboratories.
* Labs and Broken Computers: The lab_broken_computers table stores broken computer counts associated with laboratories.

The enrollments table uses a composite primary key consisting of:

* student_id
* schedule_id

⸻

⚙️ 6. SQL Functions and Triggers

The project includes one SQL function and two triggers to automate database operations.

6.1. Function: fn_fault_type

Purpose: Classifies equipment fault descriptions.

How it works:

* Receives a fault description as input.
* Uses LOWER() and REGEXP to analyze the text.
* Classifies the fault as:
    * Hardware
    * Software
    * Unknown

6.2. Trigger: trg_fault_classify

Purpose: Automatically classifies fault reports before insertion.

Type: BEFORE INSERT

How it works:

* Executes before a new record is inserted into fault_reports.
* Checks whether the fault type is Unknown.
* Uses fn_fault_type() to classify the fault description.

6.3. Trigger: trg_fault_count

Purpose: Automatically updates the number of broken computers in a laboratory.

Type: AFTER INSERT

How it works:

* Executes after a new fault report is inserted.
* Updates the corresponding record in lab_broken_computers.
* Uses an upsert operation to insert or update the broken computer count.

⸻

🔩 7. Spare Parts Availability

The spare_parts table includes a generated column named:

is_available

This column determines spare part availability automatically based on the quantity:

* If quantity > 0, the part is available.
* If quantity = 0, the part is unavailable.

This helps maintain accurate spare parts inventory information.

⸻

🧪 8. Testing and Sample Data

The database was tested using sample records to verify table operations, relationships, and automatic SQL behavior.

The sample database contains:

Table	Sample Records
Students	20
Teacher Courses	8
Labs	6
Fault Reports	8
Spare Parts	10
Enrollments	54

Fault Classification Test

The fault classification function was tested with sample fault reports.

Fault Type	Number of Reports
Hardware	4
Software	4
Total	8

The results demonstrate the classification behavior of the SQL function and trigger.

⸻

🛠️ 9. Technologies Used

Technology	Purpose
MySQL	Relational database management system.
MySQL Workbench	Database design, SQL development, and testing.
SQL	Creating tables, relationships, functions, and triggers.
GitHub	Project documentation and version control.

⸻

🧭 10. Entity Relationship Diagram (ERD)

The project includes an Entity Relationship Diagram (ERD) that illustrates the database tables and their relationships.

ER Diagram:

⸻

📂 11. Repository Structure

The repository is organized as follows:

University-Labs-Management-System/
│
├── database/
│   └── University_Labs_Project.sql
│
├── ER DEGREM.png
│
├── PROJECT_DOCUMENTATION.md
│
└── README.md

Project Files

* database/ – Contains the SQL database project file.
* University_Labs_Project.sql – Contains the database structure, sample data, functions, and triggers.
* ER DEGREM.png – Database Entity Relationship Diagram.
* PROJECT_DOCUMENTATION.md – Detailed project documentation.
* README.md – Main project overview and documentation.

⸻

🚀 12. How to Run the Database

Follow these steps to open and test the project:

1. Install and open MySQL Workbench.
2. Open the University_Labs_Project.sql file.
3. Execute the SQL script.
4. Check that the university_labs database and its tables are available.
5. Review the sample records.
6. Test the SQL function and triggers using appropriate SQL statements.

Note: If the database schema does not exist after opening the script, create a schema named university_labs before executing the database statements.

⸻

📚 13. Learning Outcomes

Through this project, we practiced and applied:

* Relational Database Design.
* Entity Relationship Diagrams (ERD).
* Primary Keys and Foreign Keys.
* Composite Primary Keys.
* Database Relationships.
* SQL Data Definition Language (DDL).
* SQL Data Manipulation Language (DML).
* SQL Functions.
* Database Triggers.
* Generated Columns.
* Data Integrity and Constraints.
* Database Testing using MySQL Workbench.

⸻

👥 14. Team Members

This project was developed by:

1. Mohammed Hassan Lugbi – محمد حسن جابر لغبي
2. Moayed Al-Malki – مؤيد المالكي

⸻

🎓 15. Project Conclusion

The University Labs Management System demonstrates how relational database concepts can be applied to organize university laboratory information.

By using MySQL, relational tables, SQL functions, and triggers, the project provides a structured approach to managing student information, course schedules, laboratories, fault reports, broken computer records, and spare parts inventory.

This project represents our practical application of Database Management System concepts and SQL development.

⸻

University Labs Management System (ULMS)

Database Management System Project
