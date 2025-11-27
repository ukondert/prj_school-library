# School Library

A Spring Boot REST API for managing a school library.

## Technologies

- Java 21
- Spring Boot 3.2.0
- Spring Data JPA
- H2 Database (in-memory)

## Prerequisites

- JDK 21

## Building and Running

```bash
# Build the project
mvn clean compile

# Run tests
mvn test

# Run the application
mvn spring-boot:run
```

## API Endpoints

### Books

- `GET /api/books` - Get all books
- `GET /api/books/{id}` - Get a book by ID
- `POST /api/books` - Create a new book
- `PUT /api/books/{id}` - Update a book
- `DELETE /api/books/{id}` - Delete a book

## H2 Console

The H2 database console is available at `/h2-console` when the application is running.

- JDBC URL: `jdbc:h2:mem:schoollibrarydb`
- Username: `sa`
- Password: (empty)
