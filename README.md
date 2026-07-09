# ☕ MyDiary Application – Personal Diary Management System

<p align="center">

![Java](https://img.shields.io/badge/Java-21-orange?style=for-the-badge\&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-Framework-brightgreen?style=for-the-badge\&logo=springboot)
![MySQL](https://img.shields.io/badge/MySQL-Database-blue?style=for-the-badge\&logo=mysql)
![Maven](https://img.shields.io/badge/Maven-Build-red?style=for-the-badge\&logo=apachemaven)
![JSP](https://img.shields.io/badge/JSP-View-yellow?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-Markup-orange?style=for-the-badge\&logo=html5)
![CSS3](https://img.shields.io/badge/CSS3-Styling-blue?style=for-the-badge\&logo=css3)
![Bootstrap](https://img.shields.io/badge/Bootstrap-Frontend-purple?style=for-the-badge\&logo=bootstrap)
![Git](https://img.shields.io/badge/Git-Version%20Control-red?style=for-the-badge\&logo=git)
![GitHub](https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge\&logo=github)

</p>

---

# 📖 Introduction

**MyDiary Application** is a secure and user-friendly **Personal Diary Management System** developed using **Java Spring Boot** following the **MVC (Model-View-Controller)** architecture. The application enables users to register, log in securely, and manage their daily diary entries with ease.

Users can create, update, delete, search, and organize their memories, thoughts, notes, and experiences in one secure place. The application emphasizes clean architecture, responsive design, data security, and an intuitive user experience.

This project is ideal for:

* 🎓 Students learning Spring Boot
* 💼 Placement Preparation
* 👨‍💻 Java Full Stack Developers
* 📚 Academic Mini Projects
* 🚀 Portfolio & GitHub Showcase

---

# ✨ Features

## 🔐 User Authentication

| Feature             | Status |
| ------------------- | ------ |
| User Registration   | ✅      |
| Secure Login        | ✅      |
| Logout              | ✅      |
| Session Management  | ✅      |
| Password Validation | ✅      |

---

## 📝 Diary Management

| Feature              | Status |
| -------------------- | ------ |
| Create Diary Entry   | ✅      |
| View All Entries     | ✅      |
| View Single Entry    | ✅      |
| Edit Entry           | ✅      |
| Delete Entry         | ✅      |
| Search Entries       | ✅      |
| Sort Entries by Date | ✅      |
| Dashboard            | ✅      |

---

## 🎨 User Experience

* ✅ Responsive Design
* ✅ User-Friendly Interface
* ✅ Clean Navigation
* ✅ Form Validation
* ✅ Error Handling
* ✅ Success Messages

---

# 🛠️ Tech Stack

| Category            | Technologies                                                 |
| ------------------- | ------------------------------------------------------------ |
| **Backend**         | Java 21, Spring Boot, Spring MVC, Spring Data JPA, Hibernate |
| **Frontend**        | JSP, HTML5, CSS3, Bootstrap, JavaScript                      |
| **Database**        | MySQL                                                        |
| **Build Tool**      | Maven                                                        |
| **Server**          | Embedded Apache Tomcat                                       |
| **IDE**             | IntelliJ IDEA, Eclipse, VS Code                              |
| **Version Control** | Git, GitHub                                                  |

---

# 📂 Project Structure

```text
src
├── main
│   ├── java
│   │   ├── controller
│   │   ├── service
│   │   ├── repository
│   │   ├── entity
│   │   ├── dto
│   │   ├── config
│   │   └── exception
│   │
│   ├── resources
│   │   ├── static
│   │   │   ├── css
│   │   │   ├── js
│   │   │   └── images
│   │   ├── templates
│   │   └── application.properties
│   │
│   └── webapp
│       └── WEB-INF
│           └── jsp
│
└── pom.xml
```

---

# 🗄️ Database Design

## 👤 User Table

| Column   | Description        |
| -------- | ------------------ |
| id       | Primary Key        |
| name     | User Name          |
| email    | User Email         |
| password | Encrypted Password |

---

## 📒 Diary Entry Table

| Column      | Description       |
| ----------- | ----------------- |
| id          | Primary Key       |
| title       | Diary Title       |
| content     | Diary Content     |
| createdDate | Created Date      |
| updatedDate | Last Updated Date |
| userId      | Foreign Key       |

### 🔗 Relationship

```text
User (1)
    │
    │ One-to-Many
    ▼
Diary Entry (Many)
```

One user can have multiple diary entries, while each diary entry belongs to one user.

---

# 🔄 Application Workflow

```text
🏠 Home Page
      │
      ▼
📝 Register
      │
      ▼
🔐 Login
      │
      ▼
📊 Dashboard
      │
      ▼
✍️ Create Diary Entry
      │
      ▼
📚 View Entries
      │
      ▼
✏️ Update Entry
      │
      ▼
🗑 Delete Entry
      │
      ▼
🚪 Logout
```

---

# 🏗️ MVC Architecture

```text
Client
   │
   ▼
Controller
   │
   ▼
Service
   │
   ▼
Repository
   │
   ▼
Database
```

### MVC Responsibilities

| Layer      | Responsibility        |
| ---------- | --------------------- |
| Client     | Sends requests        |
| Controller | Handles HTTP requests |
| Service    | Business Logic        |
| Repository | Database Operations   |
| Database   | Stores Data           |

---

# 📸 Screenshots

> Add screenshots after completing the UI.

* 🏠 Home Page
* 🔐 Login Page
* 📝 Registration Page
* 📊 Dashboard
* ✍️ Add Diary Entry
* 📚 View Entries
* ✏️ Edit Entry

---

# ⚙️ Installation

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/MyDiary-Application.git
```

### 2️⃣ Open Project

Open the project in your preferred IDE.

### 3️⃣ Configure MySQL

Create a MySQL database.

```sql
CREATE DATABASE mydiary;
```

### 4️⃣ Update `application.properties`

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/mydiary
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
```

### 5️⃣ Install Dependencies

```bash
mvn clean install
```

### 6️⃣ Start Spring Boot

```bash
mvn spring-boot:run
```

### 7️⃣ Open Browser

Visit:

```text
http://localhost:8080
```

---

# ▶️ How to Run

```bash
git clone https://github.com/your-username/MyDiary-Application.git

cd MyDiary-Application

mvn clean install

mvn spring-boot:run
```

---

# 📦 Dependencies

* Spring Boot Starter Web
* Spring Boot Starter Data JPA
* Spring Boot Starter Validation
* Spring Boot Starter Tomcat
* MySQL Connector
* JSTL
* JSP Support
* Lombok (Optional)

---

# 🔐 Security Features

* ✅ User Authentication
* ✅ Session Handling
* ✅ Input Validation
* ✅ SQL Injection Prevention using JPA
* ✅ Global Exception Handling
* ✅ Password Encryption *(if implemented using BCrypt or Spring Security)*

---

# 📚 Concepts Used

* Object-Oriented Programming (OOP)
* MVC Architecture
* REST Principles
* CRUD Operations
* Spring Boot
* Spring MVC
* Dependency Injection (IoC)
* Hibernate ORM
* Spring Data JPA
* JDBC
* JSP
* JSTL
* HTML5
* CSS3
* Bootstrap
* JavaScript
* MySQL

---

# 🎯 Learning Outcomes

By building this project, you will learn:

* ☕ Core Java Programming
* 🌱 Spring Boot Development
* 🏗 MVC Architecture
* 🗄 Database Design
* 🔄 CRUD Operations
* 🔗 Spring Data JPA & Hibernate
* 💾 MySQL Integration
* 🎨 Responsive UI Development
* 🔐 Authentication & Session Management
* 🧩 Exception Handling
* 🚀 Full-Stack Java Web Development
* 💼 Industry-Level Project Structure

---

# 💼 Interview Questions Covered

This project helps prepare for interviews covering:

| Topic                 |
| --------------------- |
| Spring Boot           |
| Spring MVC            |
| Hibernate ORM         |
| Spring Data JPA       |
| CRUD Operations       |
| Dependency Injection  |
| Bean Lifecycle        |
| JSP & JSTL            |
| Session Management    |
| MySQL                 |
| Maven Build Lifecycle |
| MVC Architecture      |
| Entity Relationships  |
| Repository Pattern    |
| Exception Handling    |

---

# 🚀 Future Enhancements

* 📝 Rich Text Editor
* 🖼 Image Upload
* 📄 PDF Export
* ☁ Cloud Database Integration
* 📧 Email Verification
* 🔑 Forgot Password
* 🌙 Dark Mode
* 🔍 Advanced Search Filters
* 🌐 REST API
* 📱 Android/iOS Mobile Application
* 🔒 JWT Authentication
* 🛡 Spring Security Integration
* 🐳 Docker Deployment
* ☁ AWS Deployment

---

# 🤝 Contribution

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a Pull Request.

Please ensure your code follows clean coding standards, includes meaningful commit messages, and is properly tested.

---

# 📄 License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this project under the terms of the license.

---

# 👨‍💻 Author

| Information   | Details                                                 |
| ------------- | ------------------------------------------------------- |
| **Name**      | Your Name                                               |
| **Email**     | [your.email@example.com](mailto:your.email@example.com) |
| **LinkedIn**  | https://linkedin.com/in/your-profile                    |
| **GitHub**    | https://github.com/your-username                        |
| **Portfolio** | https://yourportfolio.com                               |

---

# ⭐ Support

If you found this project useful:

* ⭐ Star this repository
* 🍴 Fork this repository
* 🐞 Report Issues
* 💡 Suggest Improvements
* 📢 Share it with others

Thank you for visiting this project. Happy Coding! ☕🚀
