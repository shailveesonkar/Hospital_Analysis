# Hospital Management SQL Project

## 📌 Project Overview
This project is a **Hospital Management Database** designed to store and manage information about patients, doctors, appointments, treatments, and billing records.  
The database enables efficient querying for insights like patient details, doctor experience, billing status, and hospital revenue.

## 📂 Project Files
- **Hospital.sql** → Contains SQL table creation, sample data, and queries.
- **billing.csv** → Billing records data.
- **patients.csv** → Patient information data.
- **treatments.csv** → Treatment details data.
- **SQL_Project_Questions.docx** → List of SQL query questions for the project.

## 🗄 Database Tables
1. **Patients** – Stores patient details such as name, gender, DOB, contact info.
2. **Doctors** – Stores doctor details including specialization and years of experience.
3. **Appointments** – Links patients to doctors with appointment dates and reasons for visit.
4. **Treatments** – Contains treatment details, cost, and related appointment.
5. **Billing** – Stores billing records, amounts, and payment status.

## 🧾 SQL Queries List
The project contains **20 SQL queries** that cover:
- Patient details retrieval
- Doctor experience filtering
- Appointment tracking
- Treatment and cost analysis
- Billing and payment reports
- Hospital revenue calculation
- Identifying high-spending patients
- Tracking missed appointments

For the full list of queries, see **SQL_Project_Questions.docx**.

## ⚙️ How to Run the Project
1. Import `Hospital.sql` into your MySQL or MariaDB database.
2. Load CSV files into their respective tables (if required).
3. Execute queries from **SQL_Project_Questions.docx** to analyze data.

## 🛠 Technologies Used
- **MySQL** (Database)
- **SQL** (Query Language)
- **CSV Files** for dataset storage

## 📊 Example Query
```sql
-- Show all doctors with more than 20 years of experience
SELECT first_name, last_name, specialization, years_experience
FROM doctors
WHERE years_experience > 20;
```

## 📈 Future Improvements
- Add more datasets (appointments.csv, doctors.csv)
- Create a front-end dashboard using Python or PHP
- Implement stored procedures for automated reports

---
💡 *This project is ideal for SQL learning, database management practice, and academic case studies.*

