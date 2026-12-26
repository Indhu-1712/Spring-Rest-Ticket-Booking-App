# 🎫 Spring REST Ticket Booking Application

## 📌 Project Overview
The Spring REST Ticket Booking Application is a Java-based RESTful web application developed using Spring Boot. It manages tourist registration and details, allowing users to perform CRUD operations such as registering tourists, retrieving tourist information, updating details, modifying budgets, and deleting records through REST APIs.

## 🚀 Features
- Register new tourist details.
- Retrieve all registered tourists.
- Search for a tourist using their ID.
- Update tourist information.
- Modify tourist budget.
- Delete tourist records.
- Handle tourist not-found exceptions.
- Perform database operations using Spring Data JPA.

## 🛠️ Technologies Used
- **Java 17** – Programming Language
- **Spring Boot** – Backend Framework
- **Spring REST** – RESTful API Development
- **Spring Data JPA** – Database Operations
- **Hibernate** – ORM Framework
- **MySQL** – Database
- **Maven** – Dependency Management
- **Lombok** – Reducing Boilerplate Code
- **Postman** – API Testing
- **Eclipse / Spring Tool Suite** – Development Environment

## 📂 Project Structure

```text
SpringRestTicketBookingApp
│
├── src/main/java
│   └── com.cat
│       ├── controller
│       │   └── TouristController.java
│       │
│       ├── exception
│       │   └── TouristNotFoundException.java
│       │
│       ├── model
│       │   └── Tourist.java
│       │
│       ├── repo
│       │   └── TouristRepo.java
│       │
│       ├── service
│       │   ├── ITouristMngmt.java
│       │   └── TouristMngmtImpl.java
│       │
│       └── SpringRestTicketBookingAppApplication.java
│
├── src/main/resources
│   └── application.properties
│
├── src/test
│
└── pom.xml
```

## 🗄️ Database Configuration

This project uses MySQL as its database.

1. Install and configure MySQL.
2. Create a database named `ticketapp`.
3. Configure the database credentials in `application.properties`.

Example configuration:

```properties
spring.application.name=SpringRestTicketBookingApp
spring.datasource.url=jdbc:mysql://localhost:3306/ticketapp
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD
spring.jpa.show-sql=true
spring.jpa.hibernate.ddl-auto=update
```

## 🔗 REST API Endpoints

Base URL: `http://localhost:8080/api/tourist`

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/register` | Register a tourist |
| GET | `/alltourists` | Get all tourists |
| GET | `/touristInfo/{id}` | Get tourist by ID |
| PUT | `/modify` | Update tourist details |
| PATCH | `/modifyBudget/{id}/{hike}` | Modify tourist budget |
| DELETE | `/delete/{id}` | Delete tourist by ID |

## ▶️ How to Run the Project

1. Clone this repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Open the project in Eclipse or Spring Tool Suite.

3. Configure your MySQL database.

4. Update database credentials in `application.properties`.

5. Run `SpringRestTicketBookingAppApplication.java`.

6. Open Postman and test the REST API endpoints.

## 🎯 Learning Outcomes

- Understanding RESTful web services.
- Developing REST APIs using Spring Boot.
- Implementing CRUD operations.
- Connecting Java applications with MySQL.
- Understanding Controller, Service, and Repository layers.
- Handling exceptions in Spring Boot applications.
- Testing REST APIs using Postman.

## 👩‍💻 Author

**Indhu**

B.Tech – Computer Science and Engineering

---

⭐ If you find this project useful, feel free to explore the repository!
