# Student Management System

A Java and Spring Boot REST API for managing students and the courses assigned
to them. The application stores data in MySQL and exposes JSON endpoints for
student and course operations. It is a backend learning project: there is no
web or mobile user interface included.

## Project at a glance

| Area | Implementation |
| --- | --- |
| Language | Java 21 |
| Framework | Spring Boot 4.1.1 |
| Build | Maven, using the included Maven Wrapper |
| API | Spring MVC REST controllers and JSON |
| Persistence | Spring Data JPA and Hibernate |
| Database | MySQL |
| Validation | Jakarta Bean Validation |
| Authentication | Spring Security HTTP Basic |
| Default application port | `8081` |

## Features

- Create, list, retrieve, update, and delete students.
- Search students by exact name, partial name, or email.
- Return students in pages or sorted by name.
- List courses and assign a new course to an existing student.
- Validate student names and email addresses when creating or updating them.
- Return field-level validation errors as JSON.
- Protect API routes with HTTP Basic authentication, except for `GET /hello`.

The current API does not include endpoints to update or delete an individual
course, user registration, role management, or a graphical interface.

## Architecture and request flow

The application follows a small layered design:

1. **HTTP request:** A client sends an HTTP request to the application.
2. **Security filter:** Spring Security allows `GET /hello` without
   authentication and requires HTTP Basic authentication for other routes.
3. **Controller:** `HelloController` maps the URL and HTTP method to an action.
   It validates student request bodies where `@Valid` is used.
4. **Repository:** The controller calls a Spring Data repository. The
   repository interfaces provide standard database operations and, for
   students, derived search queries.
5. **Persistence:** Spring Data JPA and Hibernate translate repository
   operations into database queries against MySQL.
6. **Response:** The controller returns an entity, page, or HTTP response;
   Spring serializes it as JSON. Validation failures are converted to a
   field-to-message JSON object by the global exception handler.

Repository objects are supplied to the controller by Spring through
constructor dependency injection. The controller does not open database
connections itself.

### Domain model and class relationships

```text
Student (students table)
  id: Integer, generated primary key
  name: String, required
  email: String, required and email-formatted
  courses: List<Course>
       1
       |
       | owns the collection; mappedBy = "student"
       | cascade = ALL, orphanRemoval = true
       *
Course (course table)
  id: int, generated primary key
  courseName: String
  credits: int
  student: Student (foreign-key relationship)
```

`Course.student` is the owning side of the relationship (`@ManyToOne`), so the
course row stores the reference to its student. `Student.courses` is the
inverse side (`@OneToMany(mappedBy = "student")`). The cascade and orphan
settings on `Student` mean persistence operations on a student also cascade to
its courses, and courses removed from the student's collection are treated as
orphans.

Jackson's `@JsonManagedReference` on `Student.courses` and
`@JsonBackReference` on `Course.student` prevent recursive JSON serialization.
A student response can include its courses; a course response does not
serialize its student back-reference.

### Main classes and responsibilities

- `StudentManagementApplication` starts Spring Boot and component scanning.
- `Student` and `Course` are JPA entities and the API's data model.
- `HelloController` contains the HTTP routes and delegates persistence to
  repositories.
- `StudentRepository` and `CourseRepository` provide database operations.
- `SecurityConfig` defines which requests are public and the HTTP Basic
  security filter chain.
- `GlobalExceptionHandler` formats request validation failures.

## Requirements

- JDK 21 (make sure `java -version` reports Java 21).
- MySQL server running locally or reachable from the machine running the app.
- A MySQL account that can create/use the application database and modify its
  tables.
- Network access to the configured MySQL host and port (the default is
  `localhost:3306`).

Maven does not need to be installed separately; the project includes
`mvnw.cmd` for Windows and `mvnw` for macOS/Linux.

## Setup

1. Clone the repository and open a terminal in its root directory.
2. Create the database in MySQL:

   ```sql
   CREATE DATABASE studentdb;
   ```

3. Configure the database connection and application authentication. The
   defaults are in `src/main/resources/application.properties`. Set values
   appropriate for your own machine; do not commit real passwords. Spring Boot
   environment variables can override the corresponding properties:

   | Property | Environment variable |
   | --- | --- |
   | `spring.datasource.url` | `SPRING_DATASOURCE_URL` |
   | `spring.datasource.username` | `SPRING_DATASOURCE_USERNAME` |
   | `spring.datasource.password` | `SPRING_DATASOURCE_PASSWORD` |
   | `spring.security.user.name` | `SPRING_SECURITY_USER_NAME` |
   | `spring.security.user.password` | `SPRING_SECURITY_USER_PASSWORD` |
   | `server.port` | `SERVER_PORT` |

   For example, on Windows PowerShell, set local values for the current
   terminal session before starting the application:

   ```powershell
   $env:SPRING_DATASOURCE_URL = "jdbc:mysql://localhost:3306/studentdb"
   $env:SPRING_DATASOURCE_USERNAME = "your_mysql_user"
   $env:SPRING_DATASOURCE_PASSWORD = "your_mysql_password"
   $env:SPRING_SECURITY_USER_NAME = "admin"
   $env:SPRING_SECURITY_USER_PASSWORD = "choose_a_local_password"
   ```

   Use your own application password in place of the example value. The
   checked-in properties file currently contains local credential values;
   replace them or override them before running or sharing the project. The
   configured application user is for development/demo use, not production
   identity management.

4. Ensure MySQL is running and that the configured database and account are
   accessible. Hibernate is configured to update the schema automatically
   (`spring.jpa.hibernate.ddl-auto=update`).

## Run the application

From the repository root in Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

On macOS/Linux:

```bash
./mvnw spring-boot:run
```

When startup completes, the API is available at
`http://localhost:8081` (unless `SERVER_PORT` or `server.port` has been
changed). Stop it with `Ctrl+C`.

To build a packaged JAR:

```powershell
.\mvnw.cmd clean package
java -jar target\student-management-0.0.1-SNAPSHOT.jar
```

Use `./mvnw clean package` and `target/student-management-0.0.1-SNAPSHOT.jar`
on macOS/Linux.

## API reference

All routes below are served from `http://localhost:8081`. Except for
`GET /hello`, requests require HTTP Basic authentication. Use the username and
password configured by `spring.security.user.name` and
`spring.security.user.password`. Student create/update request bodies are
validated; a name must not be blank and email must be a valid, non-blank email
address.

| Method | Route | Purpose | Authentication |
| --- | --- | --- | --- |
| `GET` | `/hello` | Public health/demo message (`Hello, Spring Boot!`) | No |
| `GET` | `/student` | Return a hard-coded sample student; does not query MySQL | Yes |
| `GET` | `/students` | List all students | Yes |
| `POST` | `/students` | Validate and create a student | Yes |
| `GET` | `/students/{id}` | Get a student by ID; returns 404 if absent | Yes |
| `PUT` | `/students/{id}` | Update an existing student's name and email; 404 if absent | Yes |
| `DELETE` | `/students/{id}` | Delete a student; 404 if absent | Yes |
| `GET` | `/students/search/name/{name}` | Search by exact name | Yes |
| `GET` | `/students/search/name/contains/{keyword}` | Search names containing a keyword | Yes |
| `GET` | `/students/search/email/{email}` | Search by exact email | Yes |
| `GET` | `/students/page` | Return a Spring Data page of students | Yes |
| `GET` | `/students/sort/name` | List students sorted by name | Yes |
| `GET` | `/courses` | List all courses | Yes |
| `POST` | `/students/{studentId}/courses` | Create a course for an existing student | Yes |

### Example requests

Public endpoint:

```powershell
curl.exe http://localhost:8081/hello
```

Create a student. Replace the authentication placeholders with the values you
configured:

```powershell
curl.exe -u "<username>:<password>" `
  -H "Content-Type: application/json" `
  -d '{"name":"Ada Lovelace","email":"ada@example.com"}' `
  http://localhost:8081/students
```

List students:

```powershell
curl.exe -u "<username>:<password>" http://localhost:8081/students
```

Get a page of students (page numbers start at zero; Spring Data also accepts
`size` and `sort` query parameters):

```powershell
curl.exe -u "<username>:<password>" "http://localhost:8081/students/page?page=0&size=10"
```

Assign a course to student ID `1`:

```powershell
curl.exe -u "<username>:<password>" `
  -H "Content-Type: application/json" `
  -d '{"courseName":"Database Systems","credits":3}' `
  http://localhost:8081/students/1/courses
```

The course endpoint first looks up the student. If that ID does not exist, it
returns `404 Not Found`; otherwise it sets the relationship and saves the
course.

### Responses and errors

- Student creation returns the saved student, including its generated ID.
- A student lookup/update for a missing ID returns `404 Not Found`.
- Deleting a missing student returns `404 Not Found`; a successful delete
  returns `Student deleted successfully`.
- Invalid student fields return `400 Bad Request` with a JSON object keyed by
  field name and the applicable validation message, for example:

  ```json
  {
    "name": "<validation message>",
    "email": "<validation message>"
  }
  ```

- Unauthenticated requests to protected routes are rejected by Spring
  Security. The exact status and response body are supplied by the security
  framework.

## Configuration details

`src/main/resources/application.properties` sets the application name, port,
MySQL JDBC URL and credentials, Hibernate schema behavior, SQL logging, and
the demo HTTP Basic user. The default JDBC URL targets the `studentdb` schema
on the local MySQL server.

`spring.jpa.hibernate.ddl-auto=update` asks Hibernate to create/update tables
to match the entities when the app starts. This is convenient for coursework
and local development, but production systems should use reviewed database
migrations. `spring.jpa.show-sql=true` logs generated SQL and can make
development easier to follow.

The security configuration disables CSRF and uses a single configured
HTTP Basic account. This is a simple API-course setup, not a production-ready
authentication design. Use HTTPS and a production-grade identity/access
strategy before deploying beyond a trusted local environment.

## Project structure

```text
.
|-- .mvn/wrapper/maven-wrapper.properties  Maven Wrapper distribution config
|-- mvnw                                  Maven Wrapper for macOS/Linux
|-- mvnw.cmd                              Maven Wrapper for Windows
|-- pom.xml                               Java version, dependencies, build config
|-- README.md                             Project, setup, design, and API guide
|-- src
|   |-- main
|   |   |-- java/com/example/ucs067/studentmanagement
|   |   |   |-- StudentManagementApplication.java  Spring Boot entry point
|   |   |   |-- Student.java                       Student entity and validation
|   |   |   |-- Course.java                        Course entity and student link
|   |   |   |-- config/SecurityConfig.java         HTTP security rules
|   |   |   |-- controller/HelloController.java    REST endpoints
|   |   |   |-- exception/GlobalExceptionHandler.java Validation error responses
|   |   |   `-- repository
|   |   |       |-- StudentRepository.java          Student database queries
|   |   |       `-- CourseRepository.java           Course database operations
|   |   `-- resources
|   |       `-- application.properties             Runtime configuration
|   `-- test/java/com/example/ucs067/studentmanagement
|       `-- StudentManagementApplicationTests.java Application/MockMvc tests
```

The Java package uses `com.example.ucs067`, while the Maven artifact group is
`com.example.uit067`; the group ID identifies the Maven artifact and does not
change the Java package used by the source files.

## Tests

Run the test suite from the repository root:

```powershell
.\mvnw.cmd test
```

The tests use Spring Boot's test context and MockMvc. They check that the
application context loads, the public `/hello` route returns the expected
message, and invalid student input produces field errors. The test
application context uses the configured datasource, so MySQL must be
available with valid settings unless a separate test datasource is configured.
There is a mismatch to be aware of in the current invalid-input test: it sends
`POST /students` without authentication even though that route is protected,
and it expects custom validation messages that are not configured on the
entity constraints. As written, this test may need to be aligned with the
security rules and actual validation messages before it can pass.

## Course concepts and learning outcomes

This codebase demonstrates practical introductory backend concepts:

- **REST API design:** Mapping HTTP methods and resource-oriented paths to
  create, read, update, and delete operations.
- **Spring Boot structure:** Starting an application and using framework
  auto-configuration and component discovery.
- **Dependency injection:** Supplying repository dependencies to a controller
  through its constructor.
- **Persistence and ORM:** Mapping Java entities to relational tables with JPA,
  generated IDs, repositories, and a one-to-many/many-to-one association.
- **Derived database queries:** Defining repository methods by their names for
  exact and partial-match searches.
- **Request validation:** Applying Jakarta constraints and `@Valid` to reject
  invalid input at the API boundary.
- **Exception handling:** Centralizing validation failures and returning
  consistent HTTP 400 JSON responses.
- **Authentication and authorization rules:** Requiring HTTP Basic
  authentication for protected routes and explicitly allowing a public route.
- **Pagination and sorting:** Using Spring Data's `Pageable`, `Page`, and
  `Sort` abstractions.
- **Testing:** Exercising Spring application behavior through JUnit and
  MockMvc.

## Current scope and considerations

- The API is backend-only; there is no frontend.
- `/student` is a sample response constructed in code, not a database record.
- Course support currently covers listing courses and adding a course to a
  student; it does not expose course update/delete routes.
- The database schema is updated automatically at startup for development.
- Do not publish real database or application passwords. Replace the
  development credentials in configuration and use an appropriate secrets
  management approach for deployment.