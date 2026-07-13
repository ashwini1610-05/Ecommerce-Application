# EcommerceApplication
# E-Commerce Application

## 📌 Project Overview

E-Commerce Application is a Spring Boot based backend application developed to manage e-commerce operations. The application provides RESTful APIs to perform CRUD operations and handles data persistence using JPA and Hibernate with MySQL database integration.

The project follows a layered architecture with Controller, Service, Repository, and Entity layers for better code organization and maintainability.

---

## 🚀 Features

- Add new products
- Retrieve product details
- Update existing product information
- Delete products
- Perform CRUD operations using REST APIs
- Database interaction using Spring Data JPA
- Hibernate ORM implementation
- API testing using Postman

---

## 🛠️ Technologies Used

- Java
- Html
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- REST API
- Postman

---

## 🏗️ Project Architecture

The project follows a layered architecture:
Controller Layer
|
↓
Service Layer
|
↓
Repository Layer
|
↓
Database


### Controller Layer
- Handles HTTP requests and responses.
- Provides REST API endpoints.

### Service Layer
- Contains business logic.
- Communicates between Controller and Repository.

### Repository Layer
- Performs database operations using Spring Data JPA.

### Entity Layer
- Represents database tables using JPA entities.

---

## 📂 Project Structure
src/main/java
│
├── controller
│ └── ProductController.java
│
├── service
│ ├── ProductService.java
│ └── ProductServiceImpl.java
│
├── repository
│ └── ProductRepository.java
│
├── entity
│ └── Product.java
│
└── EcommerceApplication.java

---

## ⚙️ Database Configuration

Database used: MySQL

Update `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/ecommerce
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
🔗 REST API Endpoints
HTTP Method	Endpoint	Description
POST	/product	Add product details
GET	/product	Fetch all products
GET	/product/{id}	Fetch product by ID
PUT	/product/{id}	Update product details
DELETE	/product/{id}	Delete product

👩‍💻 Author

Ashwini S K

Java Full Stack Developer Intern

Skills:
Java | Spring Boot | SQL | Hibernate | JPA | REST API
