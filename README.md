# 🎓 SamsTrack Attendance Management API — Spring Boot, Hibernate, RESTful Backend

## 📌 Overview
SamsTrack is an **enterprise-grade Attendance Management REST API** built with **Spring Boot** and **Hibernate ORM**.  
It follows a **layered architecture** with clean separation of concerns, featuring:
- **CRUD operations** for Students, Subjects, Faculty, Users  
- **Attendance tracking** with many-to-many student associations  
- **Validation & transaction management** for data integrity  
- **Authentication & role-based access** for secure workflows  
- **Custom exception handling** for robust error management  

Designed to highlight **Java backend development skills**, this project demonstrates **real-world API features** and **enterprise-ready architecture** for recruiter and industry use cases.

---

## 🧱 Tech Stack
- **Java 8**  
- **Spring Boot 2.5.6**  
- **Hibernate ORM (JPA)**  
- **RESTful APIs**  
- **MySQL 8**  
- **Maven**  
- **Postman** (API testing)  

---

## 📂 Project Structur
src/main/java/com/samstrack
 ├── controller/       # REST endpoints (API layer)
 ├── service/          # Business logic (Service layer)
 ├── repository/       # Database operations (Data Access layer using JPA/Hibernate)
 ├── entity/           # JPA models (Persistence layer)
 ├── dto/              # Data Transfer Objects (optimized responses/projections)
 ├── utility/          # Validation & helper functions
 └── exceptions/       # Custom error handling (Exception layer)
 
---

## 🚀 Features
- ✅ CRUD operations for Students, Subjects, Faculty, Users  
- ✅ Attendance tracking with subject, faculty, and student associations  
- ✅ Authentication & user registration  
- ✅ Validation of request payloads  
- ✅ Transaction management for data integrity  
- ✅ Exception handling with custom messages  
- ✅ Scalable architecture with layered design  

---

## 📮 API Endpoints

| Module      | Method | Endpoint                                   | Description |
|-------------|--------|-------------------------------------------|-------------|
| **Student** | GET    | `/student/get-all-students`                | Fetch all students |
|             | POST   | `/student/add-student`                     | Add new student |
|             | GET    | `/student/get-student-by-id/{id}`          | Get student by ID |
|             | PUT    | `/student/update-student`                  | Update student |
|             | DELETE | `/student/delete-student/{id}`             | Delete student |
| **Subject** | GET    | `/subject/get-all-subjects`                | Fetch all subjects |
|             | POST   | `/subject/add-subject`                     | Add new subject |
|             | GET    | `/subject/get-subject-by-id/{id}`          | Get subject by ID |
|             | PUT    | `/subject/update-subject`                  | Update subject |
|             | DELETE | `/subject/delete-subject/{id}`             | Delete subject |
| **Faculty** | GET    | `/faculty/get-all-faculties`               | Fetch all faculty |
|             | POST   | `/faculty/add-faculty`                     | Add new faculty |
|             | GET    | `/faculty/get-faculty-by-id/{id}`          | Get faculty by ID |
|             | PUT    | `/faculty/update-faculty`                  | Update faculty |
|             | DELETE | `/faculty/delete-faculty/{id}`             | Delete faculty |
| **Attendance** | GET | `/attendance/get-all-attendance-records`   | Fetch all attendance records |
|             | POST   | `/attendance/add-attendance`               | Add new attendance record |
| **User**    | POST   | `/user/login-user`                         | Authenticate user |
|             | POST   | `/user/register-user`                      | Register new user |
|             | GET    | `/user/get-user-by-username/{username}`    | Get user by username |
|             | GET    | `/user/get-all-user`                       | Fetch all users |
|             | DELETE | `/user/delete-user/{username}`             | Delete user |

---

## 🗄️ Database ER Diagram
Entities: **Student, Subject, Faculty, AttendanceRecord, User**  
Relationships:
- Many-to-Many → `AttendanceRecord ↔ Student`  
- One-to-Many → `Faculty ↔ AttendanceRecord`  
- One-to-Many → `Subject ↔ AttendanceRecord`  

---

## 🚀 Running the Project

### Prerequisites
- Install **Java 8+**
- Install **Maven**
- Install **MySQL 8**

### Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/samstrack-backend.git

2. - Configure application.properties with MySQL credentials
     spring.datasource.url=jdbc:mysql://localhost:3306/samstrack
     spring.datasource.username=root
     spring.datasource.password=yourpassword
     spring.jpa.hibernate.ddl-auto=update

3. Run this project:
   mvn spring-boot:run
   
5. Test APIs using Postman.


🙋‍♂️ Author
Aditya Desai — Aspiring Software Engineer & Full Stack Developer
Passionate about scalable backend architectures, REST API design, and enterprise-grade application development.

