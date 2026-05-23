# Student Management REST API

A production-style RESTful API built with **Spring Boot**, **Spring Data JPA**, and **PostgreSQL** for managing student records with full CRUD operations.

## Tech Stack

- Java 17
- Spring Boot 3.2
- Spring Data JPA
- PostgreSQL
- Maven
- Postman (for testing)

## Project Structure

```
src/main/java/com/soni/studentmanagement/
├── controller/    → StudentController.java  (REST endpoints)
├── service/       → StudentService.java     (business logic)
├── repository/    → StudentRepository.java  (database layer)
├── model/         → Student.java            (entity)
└── StudentManagementApplication.java
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/students` | Get all students |
| GET | `/api/students/{id}` | Get student by ID |
| POST | `/api/students` | Add new student |
| PUT | `/api/students/{id}` | Update student |
| DELETE | `/api/students/{id}` | Delete student |

## Sample Request (POST)

```json
{
  "name": "Sonali Sahu",
  "email": "soni@gmail.com",
  "department": "CSE",
  "age": 22
}
```

## Sample Response

```json
{
  "id": 1,
  "name": "Sonali Sahu",
  "email": "soni@gmail.com",
  "department": "CSE",
  "age": 22
}
```

## How to Run

1. Clone the repository
2. Create a PostgreSQL database named `student_management`
3. Update `src/main/resources/application.properties` with your DB credentials
4. Run `mvn spring-boot:run`
5. API runs at `http://localhost:8080`

## Key Highlights

- Controller-Service-Repository layered architecture
- Spring Data JPA eliminates manual SQL — ~60% less boilerplate than JDBC
- Environment-safe database configuration via application.properties
- Proper HTTP status codes (200, 201, 404) for all responses
- Tested with Postman for all CRUD operations
