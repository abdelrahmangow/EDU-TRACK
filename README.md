# Edu Track 🎓

Edu Track is an academic management system built with Oracle APEX to simplify the management of students, courses, departments, and course enrollments.

The system provides an interactive dashboard and CRUD operations that allow administrators to efficiently manage academic data and monitor enrollment information.

---

## 📌 Project Overview

Edu Track is designed to provide a simple and user-friendly platform for managing an educational institution.

The system allows administrators to:

- Manage students
- Manage courses
- Manage departments
- Manage student enrollments
- Track enrollment status and grades
- Monitor student statistics
- Prevent duplicate course enrollment
- View academic data through interactive dashboards

---

## 🚀 Features

### 🔐 Login System
- Secure administrator login page
- Username and password authentication
- Remember username option

### 📊 Dashboard
The dashboard provides an overview of the academic system, including:

- Total Students
- Active Students
- Inactive Students
- Total Courses
- Total Departments
- Students by Department
- Enrollment Status

### 👨‍🎓 Student Management
Administrators can:

- View all students
- Add new students
- Edit student information
- Search for students
- Track student status
- Manage student departments

Student information includes:

- Full Name
- Email
- Phone
- Gender
- Date of Birth
- Address
- Admission Date
- Department
- Status

### 📚 Course Management

Administrators can:

- View all courses
- Add new courses
- Edit course information
- Search for courses
- Assign courses to departments
- Manage course status

Course information includes:

- Course Name
- Course Code
- Description
- Credit Hours
- Department
- Status

### 📝 Enrollment Management

The enrollment module allows administrators to:

- Register students in courses
- View all enrollments
- Edit enrollment information
- Track enrollment status
- Record grades
- Manage semester and academic year

Enrollment information includes:

- Student
- Course
- Enrollment Date
- Semester
- Academic Year
- Status
- Grade

### 🛡️ Data Validation

Edu Track includes validation rules to maintain data integrity.

For example, the system prevents a student from registering for the same course more than once during the same semester and academic year.

---

## 🏗️ System Modules

```text
Edu Track
│
├── 🔐 Login
│
├── 📊 Dashboard
│
├── 👨‍🎓 Students
│
├── 📚 Courses
│
├── 📝 Enrollments
│
└── 🏢 Departments
