# MovieShark 🎬🍿

MovieShark is a backend REST API application built using **Java and Spring Boot** for managing movies, users, and bookings. The project demonstrates core backend development concepts such as RESTful services, database integration, and CRUD operations using **MySQL and JPA/Hibernate**.

---

## 🚀 Features

- Add, update, delete, and view movies
- Manage users
- Create and manage movie bookings
- RESTful APIs for all operations
- Database persistence using MySQL
- Clean layered (Controller, Service, Repository) architecture
- Input validation and structured API responses

---

## 🛠️ Tech Stack

- **Language:** Java  
- **Framework:** Spring Boot  
- **ORM:** JPA / Hibernate  
- **Database:** MySQL  
- **API Testing:** Postman  
- **Build Tool:** Maven  
- **Version Control:** Git & GitHub  

---

## 📂 Project Structure

- `controller` – Handles API requests
- `service` – Contains business logic
- `repository` – Handles database operations
- `entity` – Defines database models
- `dto` (if present) – Data transfer objects
- `config` (if present) – Configuration files

---

## ⚙️ How to Run the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/meet-gfg/movieshark.git
2. Open the project in IntelliJ IDEA / Eclipse

3. Configure MySQL in application.properties:
    spring.datasource.url=jdbc:mysql://localhost:3306/movieshark
    spring.datasource.username=your_username
    spring.datasource.password=your_password


4. Create the database in MySQL:
   CREATE DATABASE movieshark;

5. Run the Spring Boot application

6. Test APIs using Postman at:

http://localhost:8080/
