# Church-Management-Database-SQL-Server-
Church Management Database (SQL Server)

Project Overview

This project is a relational Church Management Database built using Microsoft SQL Server and managed through SQL Server Management Studio (SSMS). It is designed to store, manage, and analyze core church operations such as member records, attendance tracking, offerings/tithes, and church roles. The database supports structured reporting and analytics for informed decision‑making.

The system follows proper relational database design principles, including primary keys, foreign keys, and normalized tables to ensure data integrity and scalability.


---

Objectives

Centralize church data in a structured SQL database

Track member attendance across services and ministries

Record offerings and tithes with payment methods and dates

Support analytics, reporting, and dashboard development (Power BI ready)

Demonstrate SQL skills including table design, constraints, and queries



---

Database Structure

1. Members Table

Stores personal and demographic details of church members.

Key Fields:

MemberID (Primary Key)

FirstName

LastName

Gender

PhoneNumber

Email

City

Country

IsBaptized


Purpose: Acts as the central reference table for all church members.


---

2. Attendance Table

Tracks member attendance for church services and activities.

Key Fields:

AttendanceID (Primary Key)

MemberID (Foreign Key → Members)

ServiceDate

Status (Present / Absent)

Ministry

Notes


Purpose: Enables analysis of service participation, ministry involvement, and attendance trends.


---

3. Tithes_Offerings Table

Records all financial contributions made by members.

Key Fields:

TransactionID (Primary Key)

MemberID (Foreign Key → Members)

Amount

Type (Tithe / Offering)

DateGiven

PaymentMethod (Cash, Bank Transfer, Mobile Payment)

Comment


Purpose: Supports financial tracking, transparency, and contribution analysis.


---

4. Church_Roles Table

Defines leadership or service roles assigned to members.

Key Fields:

RoleID (Primary Key)

MemberID (Foreign Key → Members)

RoleName

StartDate

EndDate


Purpose: Tracks church leadership structure and member responsibilities.


---

Key Features

Fully relational SQL Server database

Proper use of PRIMARY KEY and FOREIGN KEY constraints

Supports historical tracking (attendance, offerings, roles)

Clean, query‑ready structure for analytics

Scalable design for future church modules



---

Sample Use Cases

Monthly attendance reporting

Member participation by ministry

Total tithes and offerings by date or member

Active vs inactive members

Payment method distribution analysis



---

Tools & Technologies

Microsoft SQL Server

SQL Server Management Studio (SSMS)

SQL (DDL & DML)

Power BI (for future dashboards)



---

Skills Demonstrated

Database design & normalization

SQL table creation and constraints

Data insertion and querying

Relational data modeling

Analytical thinking for reporting



---

Future Improvements

Add user authentication tables

Automate reports with stored procedures

Integrate Power BI dashboards

Add event and service scheduling tables



---

Author

Raymond Jacob
Data Analyst | SQL Developer


---

License

This project is for learning and portfolio demonstration purposes.
