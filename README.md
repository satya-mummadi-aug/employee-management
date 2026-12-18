# EmployX – Employee Management System

A full-stack Employee Management System built to simplify employee record management with a modern, responsive, and user-friendly dashboard.

## 🚀 Project Overview

EmployX is a full-stack web application developed using React.js, Java, Spring Boot, and MySQL. It allows users to manage employee information through a React frontend connected to REST APIs.

## ✨ Key Features

- Add new employees
- View all employee records
- Update employee information
- Delete employee records
- Search employees
- Filter employees by department
- Sort employees by salary
- Export employee data to CSV
- REST API integration
- MySQL database connectivity
- Responsive dashboard

## 🛠️ Technologies Used

### Backend
- Java
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- REST API

### Frontend
- React.js
- JavaScript
- HTML5
- CSS3
- Bootstrap
- Vite

### Development Tools
- Visual Studio Code
- IntelliJ IDEA
- MySQL Workbench
- Postman
- Git & GitHub
  ## 🔗 API Endpoint

**Base URL:**
http://localhost:8081

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/api/employees` | Get all employees |
| POST | `/api/employees` | Add a new employee |
| PUT | `/api/employees/{id}` | Update employee |
| DELETE | `/api/employees/{id}` | Delete employee |



## 📂 Project Structure

```text
EmployX/
│
├── employee-management/          # Spring Boot Backend
│   ├── src/
│   ├── pom.xml
│   └── README.md
│
└── employee-management-frontend/ # React Frontend
    ├── src/
    ├── public/
    ├── package.json
    └── README.md
```

## ⚙️ Backend Setup

### 1. Clone the Repository

```bash
git clone https://github.com/satya-mummadi-aug/employee-management.git
```

### 2. Configure MySQL

Create a database named:

```sql
CREATE DATABASE employee_management;
```

Configure your MySQL username and password in `application.properties`.

### 3. Run Spring Boot

Open the backend project in your IDE and run the main Spring Boot application.

Backend URL:

```text
http://localhost:8081
```

## ⚙️ Frontend Setup

### 1. Clone the Repository

```bash
git clone https://github.com/satya-mummadi-aug/EmployX-Management.git
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Start the Development Server

```bash
npm run dev
```

Open the frontend URL:

```text
http://localhost:5173/EmployX-Management/
```

## 🔗 API Endpoint

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/employees` | Retrieve employees |

The application also supports employee creation, updating, and deletion through its REST API.

## 👨‍💻 Developer

**Satyasaipavan Mummadi**

GitHub: [satya-mummadi-aug](https://github.com/satya-mummadi-aug)

## 📌 Project Status

Developed as a Full Stack Java Development Project.

---

⭐ If you find this project useful, feel free to explore the repositories!