# Enterprise Task Manager

A backend application for an enterprise task management system, built using **Java and Spring Boot**. The project is structured to provide a foundation for developing secure, scalable task-management APIs with database persistence and application monitoring.

## 🚀 Features

* Spring Boot backend application
* RESTful web application foundation
* Database integration using Spring Data JPA
* PostgreSQL database support
* Spring Security integration
* Request validation
* Application monitoring with Spring Boot Actuator
* Lombok for reducing boilerplate code
* Maven-based project management
* Unit testing with Spring Boot Test

## 🛠️ Technologies Used

* **Java 21**
* **Spring Boot 4.1.0**
* **Spring MVC**
* **Spring Data JPA**
* **Spring Security**
* **Spring Validation**
* **PostgreSQL**
* **Spring Boot Actuator**
* **Lombok**
* **Maven**
* **JUnit**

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

Before running the project, make sure you have:

* Java 21 or later
* Maven 3.9+
* PostgreSQL
* Git

## ▶️ Running the Application

Clone the repository:

```bash
git clone https://github.com/Omkarjos/enterprise-task-manager.git
cd enterprise-task-manager
```

Navigate to the Spring Boot project:

```bash
cd taskmanager/taskmanager
```

Run the application using Maven:

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

## 🧪 Running Tests

Run the test suite with:

```bash
./mvnw test
```

On Windows:

```bash
mvnw.cmd test
```

## 🔐 Security

The project includes **Spring Security** as a foundation for implementing authentication and authorization. Security configuration can be extended according to the application's requirements.

## 🗄️ Database

The project uses **PostgreSQL** as its database and **Spring Data JPA** for persistence and database interaction.

Database configuration can be added to:

```text
src/main/resources/application.properties
```

Example:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/taskmanager
spring.datasource.username=your_username
spring.datasource.password=your_password
```

Do not commit real database passwords or other sensitive credentials to GitHub.

## 📊 Monitoring

Spring Boot Actuator is included to support application monitoring and health checks.

## 🎯 Project Objective

The objective of this project is to build a maintainable and scalable backend foundation for managing enterprise tasks while gaining practical experience with **Spring Boot, REST APIs, database persistence, security, validation, and Java backend development**.

## 👨‍💻 Author

**Omkar Joshi**

GitHub: [Omkarjos](https://github.com/Omkarjos)

## 📄 License

This project is intended for educational and portfolio purposes.
