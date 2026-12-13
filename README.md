# NotesIO

A REST API for managing personal notes, built with Java 21 and Spring Boot.

[![Java 21](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1.0-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![JWT](https://img.shields.io/badge/Auth-JWT-black?logo=jsonwebtokens)](https://jwt.io/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![AWS EC2](https://img.shields.io/badge/Deployed%20on-AWS%20EC2-FF9900?logo=amazonaws&logoColor=white)](https://aws.amazon.com/ec2/)

## Features

- JWT-based user authentication
- Create, retrieve, update, and soft-delete notes
- Pin and unpin notes
- Archive and restore notes
- Search notes by keyword
- Sort and paginate note listings
- View, update, and soft-delete user accounts
- OpenAPI documentation with Swagger UI

## Tech Stack

- Java 21
- Spring Boot
- Spring Security
- Spring Data JPA
- PostgreSQL
- JWT (JJWT)
- MapStruct
- Lombok
- Springdoc OpenAPI
- Docker
- AWS EC2
- GitHub Actions

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/signup` | Register a user |
| POST | `/api/auth/login` | Authenticate and receive a JWT |

### Notes

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/notes` | Create a note |
| GET | `/api/notes` | List notes with search, sorting, and pagination |
| GET | `/api/notes/{id}` | Retrieve a note |
| PATCH | `/api/notes/{id}` | Update a note |
| DELETE | `/api/notes/{id}` | Soft-delete a note |
| PATCH | `/api/notes/{id}/pin` | Pin or unpin a note |
| PATCH | `/api/notes/{id}/archive` | Archive or restore a note |

### Users

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/users/me` | Retrieve the authenticated user's profile |
| PATCH | `/api/users` | Update the authenticated user's profile |
| DELETE | `/api/users` | Soft-delete the authenticated user's account |

## Authentication

Protected endpoints require a JWT in the `Authorization` header:

```http
Authorization: Bearer <token>
```

## Configuration

| Variable | Description |
|---|---|
| `DB_URL` | PostgreSQL JDBC connection URL |
| `DB_USERNAME` | PostgreSQL username |
| `DB_PASSWORD` | PostgreSQL password |
| `JWT_SECRET` | Secret used to sign JWTs |

## Run Locally

**Prerequisites:** Java 21 and PostgreSQL.

Build:

```bash
./mvnw clean package
```

Run:

```bash
export DB_URL="jdbc:postgresql://localhost:5432/notes_db"
export DB_USERNAME="your_username"
export DB_PASSWORD="your_password"
export JWT_SECRET="replace_with_a_long_random_secret"

./mvnw spring-boot:run
```

## Run with Docker

```bash
docker compose up --build
```

## Deployment

The backend is deployed on AWS EC2. GitHub Actions builds the Docker image, pushes it to Docker Hub, and deploys the image to the EC2 instance over SSH.

## Links

- [Live API](http://16.179.65.26:8080)
- [Swagger UI](http://16.179.65.26:8080/swagger-ui/index.html)
- [Web Application](https://notes-io-zeta.vercel.app/login)
- [Contribution Guide](contribute.md)
