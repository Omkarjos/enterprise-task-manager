# Enterprise Task Manager

A Java-based backend project built using **Java 21 and Spring Boot**. The project aims to provide a foundation for developing REST APIs for enterprise task management, with security, database persistence, and automated testing planned for future development.

## 🚀 Features

### Implemented
- Spring Boot backend application
- REST API application foundation
- Spring MVC
- Request validation support
- Spring Boot Actuator integration
- Lombok for reducing boilerplate code
- Maven-based project management

### Planned
- [ ] Spring Security integration
- [ ] User authentication and authorization
- [ ] PostgreSQL database integration
- [ ] Spring Data JPA persistence
- [ ] Task creation, updating and deletion APIs
- [ ] Unit testing with JUnit and Spring Boot Test
- [ ] API error handling and response standardization

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java 21 | Programming language |
| Spring Boot | Backend framework |
| Spring MVC | REST API development |
| Spring Validation | Request validation |
| Spring Boot Actuator | Application monitoring |
| Lombok | Boilerplate reduction |
| Maven | Dependency management |
| PostgreSQL | Planned database |
| Spring Security | Planned security implementation |
| JUnit | Planned unit testing |

## 📁 Project Structure

```text
enterprise-task-manager/
│
├── backend/
│   ├── Dockerfile
│   ├── docker-compose.yml
│   └── README.md
│
└── taskmanager/
    └── taskmanager/
        ├── pom.xml
        ├── mvnw
        ├── mvnw.cmd
        └── src/
            ├── main/
            │   ├── java/
            │   │   └── com/omkar/taskmanager/
            │   │       └── TaskmanagerApplication.java
            │   │
            │   └── resources/
            │       └── application.properties
            │
            └── test/
                └── java/
                    └── com/omkar/taskmanager/
                        └── TaskmanagerApplicationTests.java
```

## ⚙️ Requirements

Before running the application, make sure you have:

- Java 21 or later
- Maven 3.9+
- Git

## ▶️ Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/Omkarjos/enterprise-task-manager.git
```

### 2. Navigate to the Project

```bash
cd enterprise-task-manager/taskmanager/taskmanager
```

### 3. Run the Application

**Windows:**

```bash
mvnw.cmd spring-boot:run
```

**Linux / macOS:**

```bash
./mvnw spring-boot:run
```

The application will start using the configured Spring Boot settings.

## 🔐 Security

**Status: Planned**

Spring Security integration is planned for future development.

The intended implementation includes:
- User authentication
- Role-based authorization
- Secure API endpoints

## 🗄️ Database Integration

**Status: Planned**

PostgreSQL and Spring Data JPA integration are planned for future development.

The intended database functionality includes:
- Database connectivity
- Entity management
- Data persistence
- CRUD operations for task management

## 🧪 Testing

**Status: Planned**

Automated unit testing using JUnit and Spring Boot Test is planned.

Future testing will cover:
- Service-layer logic
- REST API endpoints
- Request validation
- Application functionality

## 📊 Monitoring

Spring Boot Actuator is included in the project dependencies to provide application monitoring capabilities.

## 🎯 Project Objectives

The main objective of this project is to develop a maintainable backend application for enterprise task management while gaining practical experience with:

- Java backend development
- Spring Boot architecture
- REST API development
- Request validation
- Database integration
- Application security
- Software testing

## 👨‍💻 Author

**Omkar Joshi**

- GitHub: https://github.com/Omkarjos

## 📄 License

This project is developed for educational and portfolio purposes.
