
# ServerOps DevOps Lab — Backend Architecture

## 1. Introduction

The ServerOps backend will be implemented using Java 21,
Spring Boot and Spring Data JPA.

The application will follow a layered architecture
to separate HTTP handling, business logic and data access.

This document defines the planned backend structure.
The implementation will be completed in later issues.

## 2. Backend Layers

### Controller Layer

Responsibilities:
- Receive HTTP requests.
- Map requests to REST endpoints.
- Validate incoming request data.
- Return appropriate HTTP responses.
- Delegate business operations to the service layer.

Spring annotation: `@RestController`

### Service Layer

Responsibilities:
- Implement business rules.
- Coordinate application operations.
- Handle application-specific errors.
- Call repository methods.
- Manage transaction boundaries when required.

Spring annotation: `@Service`

### Repository Layer

Responsibilities:
- Access persistent data.
- Retrieve server records.
- Save and update server entities.
- Delete server records.
- Execute database queries when needed.

Spring Data interface: `JpaRepository`

### Entity Layer

Responsibilities:
- Represent persistent domain data.
- Map Java objects to database tables.
- Define entity identifiers and relationships.

JPA annotation: `@Entity`

### DTO Layer

Responsibilities:
- Define API request structures.
- Define API response structures.
- Separate database models from external API contracts.
- Prevent exposing internal entity details.

DTOs will initially be implemented using Java records
where appropriate.

## 3. Planned Package Structure

The backend will use the root Java package:

`com.serverops`

Planned structure:

```text
com.serverops
├── ServerOpsApplication
├── controller
│   ├── HealthController
│   └── ServerController
├── service
│   └── ServerService
├── repository
│   └── ServerRepository
├── entity
│   └── Server
├── dto
│   ├── ServerRequest
│   └── ServerResponse
├── exception
│   ├── ServerNotFoundException
│   └── GlobalExceptionHandler
└── config
```

### Package Responsibilities

- controller: HTTP request mapping and responses.
- service: Application business logic.
- repository: Database access using Spring Data JPA.
- entity: Persistence models and JPA mappings.
- dto: API request and response data structures.
- exception: Application exceptions and HTTP error handling.
- config: Spring configuration when required.

The main application class will be placed in the
root package so Spring component scanning can discover
components in its subpackages.

## 4. Dependency Injection

Dependency Injection is a design technique where
a class receives its dependencies from an external
component instead of creating them directly.

Spring manages application components as beans.

### Constructor Injection

The ServerService will receive ServerRepository
through its constructor.

Conceptual example:

```java
@Service
public class ServerService {

    private final ServerRepository repository;

    public ServerService(ServerRepository repository) {
        this.repository = repository;
    }
}
```

Advantages:

- Clear dependencies between classes.
- Easier unit testing.
- Reduced coupling.
- Better maintainability.
- Dependencies can be replaced with test implementations.

Constructor injection will be the preferred approach
for required dependencies.

## 5. Spring Boot Component Annotations

### @RestController

Marks a class as a REST controller that handles
HTTP requests and returns response data.

### @Service

Marks a class as a Spring-managed service component
that contains application business logic.

### @Repository

Identifies a data access component.

Spring Data JPA repositories usually extend
JpaRepository, and Spring creates their implementations.

### @Entity

Marks a Java class as a JPA persistence entity
that can be mapped to a database table.

### @SpringBootApplication

Marks the main application configuration class
and enables auto-configuration and component scanning.

## 6. HTTP Request Lifecycle

### GET /api/servers/{id}

1. Client sends GET /api/servers/{id}.
2. ServerController receives the HTTP request.
3. Controller delegates the request to ServerService.
4. ServerService calls ServerRepository.findById(id).
5. Repository retrieves the Server entity from PostgreSQL.
6. Service checks whether the server exists.
7. Service converts the entity into ServerResponse DTO.
8. Controller returns HTTP 200 OK with JSON data.

If the server does not exist:

1. ServerService throws ServerNotFoundException.
2. GlobalExceptionHandler handles the exception.
3. The application returns HTTP 404 Not Found.

### POST /api/servers

1. Client sends POST /api/servers with JSON data.
2. Spring converts the JSON request into ServerRequest DTO.
3. Bean Validation checks the request fields.
4. ServerController delegates the request to ServerService.
5. ServerService verifies business rules.
6. Service converts ServerRequest into a Server entity.
7. ServerRepository saves the entity using Spring Data JPA.
8. PostgreSQL persists the server record.
9. Service converts the saved entity into ServerResponse DTO.
10. Controller returns HTTP 201 Created.

The response should include a Location header identifying
the newly created resource.

## 7. Validation and Exception Handling

### Request Validation

Request validation will be implemented using
Jakarta Bean Validation.

Planned annotations include:

- @NotBlank for required text fields.
- @NotNull for required non-text fields.
- @Size for string length constraints.
- @Pattern or custom validators where appropriate.

Example:

```java
public record ServerRequest(
    @NotBlank String hostname,
    @NotBlank String ipAddress,
    @NotNull String environment,
    @NotNull String status
) {}
```

This example demonstrates basic required-field validation.
Additional validation will enforce IP address formats,
allowed enum values and hostname constraints.

### Business Validation

ServerService will validate application-specific rules.

Examples:

- Hostname must be unique.
- The requested server must exist before updating.
- The requested server must exist before deleting.

PostgreSQL constraints will also enforce data integrity.
Database constraint violations must be mapped to
appropriate application errors.

### Global Exception Handling

The application will use @RestControllerAdvice
and @ExceptionHandler to convert exceptions
into consistent HTTP responses.

Examples:

- ServerNotFoundException -> 404 Not Found.
- Invalid request data -> 400 Bad Request.
- Duplicate hostname -> 409 Conflict.
- Unexpected internal failure -> 500 Internal Server Error.

Internal exception details and credentials must not
be exposed in API responses.

## 8. Backend Architecture Diagram

```mermaid
flowchart TD
    A[HTTP Client] --> B[ServerController]
    B --> C[ServerService]
    C --> D[ServerRepository]
    D --> E[(PostgreSQL)]
    C --> F[Entity and DTO Mapping]
    B -. Error handling .-> G[GlobalExceptionHandler]
```

## 9. Architecture Decisions

- Use Java 21 and Spring Boot.
- Use constructor-based dependency injection.
- Separate Controller, Service and Repository responsibilities.
- Use Spring Data JPA for persistence.
- Use request and response DTOs.
- Use Jakarta Bean Validation for request validation.
- Use centralized exception handling.
- Keep database credentials outside source control.
- Design the backend to support automated testing.

## 10. Related Documentation

- [REST API Contract](api-contract.md)
- [Project Architecture](architecture.md)
