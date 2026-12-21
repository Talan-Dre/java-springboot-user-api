# Java Spring Boot User API

RESTful User management API built with **Java 21**, **Spring Boot 3**, **Spring Data JPA**, **Bean Validation**, and **OpenAPI/Swagger UI**.

## Endpoints
- `GET /api/users` — List all users
- `GET /api/users/{id}` — Fetch user by ID
- `POST /api/users` — Create a user (validates unique email)
- `PUT /api/users/{id}` — Update user details
- `DELETE /api/users/{id}` — Delete a user
- `GET /swagger-ui.html` — Interactive API docs

## Run with Docker Compose
```bash
docker compose up --build
```

## Run Tests
```bash
mvn test
```
