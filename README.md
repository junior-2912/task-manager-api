# Task Manager API

REST API for a personal task management application, developed with Java and Spring Boot. Users can create an account, sign in, and manage their own tasks.

Frontend repository: [Task Manager Frontend](https://github.com/junior-2912/taskmanager-frontend)

## Features

- Create, retrieve, replace, partially update, and delete tasks.
- Track task status and due dates, and organize tasks by category.
- Combine status, category, title, and overdue filters with sorting and pagination.
- Store tasks and accounts in PostgreSQL, with schema changes managed by Flyway.

## Technologies

- Java 21, Spring Boot 4.1.1, and Spring Web MVC
- Spring Security, BCrypt, and Auth0 java-jwt 4.4.0
- Spring Data JPA, Hibernate, PostgreSQL 18, and Flyway
- Jakarta Bean Validation and MapStruct
- Maven Wrapper and Docker Compose
- JUnit, Mockito, and MockMvc

## Security

### Authentication

- `POST /auth/register` validates the account data, hashes the password with BCrypt, and stores the account. PostgreSQL enforces email uniqueness. The response contains the account name and email.
- `POST /auth/login` authenticates the email and password through Spring Security's `AuthenticationManager` and returns a signed JWT in the `token` field.
- `TokenService` signs tokens with HS256 using `JWT_SECRET`. Issued tokens have the issuer `task-manager-api`, the email as the subject, a `userId` claim, an issue time, and a 20-minute lifetime. The verifier checks the signature, issuer, and expiration of issued tokens.
- `SecurityFilter` reads the `Authorization: Bearer <token>` header, validates the token, loads the user by email, and sets the authenticated principal in the Spring Security context for that request.
- Registration and login are public. Task routes require authentication. The security chain uses stateless sessions and disables CSRF protection for the bearer-token API. The CORS configuration permits the local Angular origin `http://localhost:4200` for `GET`, `POST`, `PUT`, `PATCH`, and `DELETE` requests.

### Task ownership

- The service takes the owner from the authenticated principal. Creation assigns that user to the task, and Flyway enforces a required `task.user_id` foreign key to `users.id`.
- Listing adds the authenticated user's ID to the database query before pagination. Lookups, updates, status changes, and deletion match both the task ID and the owner's ID.
- A task that does not belong to the caller and a nonexistent task both return `404 Not Found` for valid requests. Authorization is based on ownership.

## Getting Started

You will need Git, JDK 21, and Docker with Docker Compose.

```bash
git clone https://github.com/junior-2912/task-manager-api.git
cd task-manager-api
```

### 1. Start PostgreSQL

Create a `.env` file beside `compose.yaml` with these example values for local development.

```dotenv
POSTGRES_DB=taskmanager
POSTGRES_USER=taskmanager
POSTGRES_PASSWORD=local-dev-password
```

```bash
docker compose up -d
```

### 2. Run the API

Set the database connection and a private JWT signing secret in the shell that launches Spring Boot. The Compose `.env` supplies variables to Compose. Configure the Spring process separately using the environment below or the equivalent IntelliJ run configuration.

**PowerShell**

```powershell
$env:SPRING_DATASOURCE_URL = 'jdbc:postgresql://localhost:5432/taskmanager'
$env:SPRING_DATASOURCE_USERNAME = 'taskmanager'
$env:SPRING_DATASOURCE_PASSWORD = 'local-dev-password'
$env:JWT_SECRET = '<replace with a private random secret>'
.\mvnw.cmd spring-boot:run
```

**Linux or macOS**

```bash
export SPRING_DATASOURCE_URL='jdbc:postgresql://localhost:5432/taskmanager'
export SPRING_DATASOURCE_USERNAME='taskmanager'
export SPRING_DATASOURCE_PASSWORD='local-dev-password'
export JWT_SECRET='<replace with a private random secret>'
./mvnw spring-boot:run
```

The API runs at `http://localhost:8080`. Flyway applies the migrations on startup and Hibernate validates the resulting schema. If you are upgrading an existing database with tasks from before user ownership, backfill each task with its intended owner after V5 adds `user_id` and before V6 makes the column required. For a fresh local database, the migrations can run in sequence.

## API Endpoints

| Method | Endpoint | Access | Successful response |
| --- | --- | --- | --- |
| `POST` | `/auth/register` | Public | `201 Created` with the account name and email |
| `POST` | `/auth/login` | Public | `200 OK` with a JWT |
| `GET` | `/tasks` | Authenticated | `200 OK` with a page of the caller's tasks |
| `GET` | `/tasks/{id}` | Owner | `200 OK` with the task |
| `POST` | `/tasks` | Authenticated | `201 Created` with the task |
| `PUT` | `/tasks/{id}` | Owner | `200 OK` with the replaced task details |
| `PATCH` | `/tasks/{id}` | Owner | `200 OK` with the partially updated task |
| `PATCH` | `/tasks/{id}/status` | Owner | `200 OK` with the updated status |
| `DELETE` | `/tasks/{id}` | Owner | `204 No Content` |

Invalid login credentials return `401 Unauthorized`. Duplicate registration emails return `400 Bad Request`. Task date, deletion, and status conflicts return `409 Conflict`.

Task responses contain `title`, `description`, `dueDate`, `status`, and `category`. Create and update requests use `taskCategory` for the category field.

### Register and sign in

```http
POST /auth/register
Content-Type: application/json

{
  "name": "Demo User",
  "email": "demo@example.com",
  "password": "local-demo-password"
}
```

```http
POST /auth/login
Content-Type: application/json

{
  "email": "demo@example.com",
  "password": "local-demo-password"
}
```

Copy the `token` value from the login response and send it as `Authorization: Bearer <token>` on each task request.

### Create and update tasks

```http
POST /tasks
Authorization: Bearer <token>
Content-Type: application/json

{
  "title": "Review weekly inventory",
  "description": "Check pending inventory tasks",
  "dueDate": "2099-10-20T17:30:00",
  "taskCategory": "WORK"
}
```

The API accepts `dueDate` as a local date and time (ISO 8601, without an offset). New tasks start as `PENDING`. Categories are `WORK`, `PERSONAL`, `IMPORTANT`, `STUDY`, and `OTHER`. `PUT` replaces the editable task details. `PATCH /tasks/{id}` applies non-null fields and keeps the other values.

```http
PATCH /tasks/1/status
Authorization: Bearer <token>
Content-Type: application/json

{
  "status": "IN_PROGRESS"
}
```

Status values are `PENDING`, `IN_PROGRESS`, `FINISHED`, and `CANCELED`. Tasks in `FINISHED` or `CANCELED` cannot change status. Deletion is allowed for tasks in either of those two states.

### Filter and paginate tasks

| Parameter | Description |
| --- | --- |
| `status` | Filter by task status |
| `category` | Filter by task category |
| `title` | Search by title substring, ignoring case |
| `overdue` | When `true`, return tasks whose due date has passed and whose status is `PENDING` or `IN_PROGRESS` |
| `page` | Zero-based page index |
| `size` | Number of tasks per page |
| `sort` | Sorting property and direction, such as `dueDate,asc` |

```http
GET /tasks?status=PENDING&category=WORK&overdue=true&page=0&size=10&sort=dueDate,asc
Authorization: Bearer <token>
```

## Architecture

- Controllers and DTOs define the HTTP contract. MapStruct maps between DTOs and entities.
- Services implement account registration, task business rules, and ownership checks. Spring Security handles authentication for each request.
- Spring Data JPA repositories handle persistence. Specifications combine the ownership check with filters so PostgreSQL applies them before returning a page.
- The controller advice formats handled errors with a timestamp, status, error, message, and request path.

## Running Tests

The project contains service tests with Mockito, controller tests with MockMvc, and an application context test. Use the local database and environment settings above for the application context test.

**PowerShell**

```powershell
.\mvnw.cmd test
```

**Linux or macOS**

```bash
./mvnw test
```

## Author

Developed by Junior ([junior-2912](https://github.com/junior-2912)) as a personal learning project focused on Java backend development, Spring Boot, and relational database integration.
