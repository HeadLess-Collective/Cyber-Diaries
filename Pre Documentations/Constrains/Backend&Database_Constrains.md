# Cyber Diaries
# Full-Stack Development Standards

**Document Type:** Technical Standards & Architecture Guidelines  
**Version:** 1.0  
**Status:** Approved — Database & Backend  
**Project:** Cyber Diaries  
**Backend Stack:** ASP.NET Core · C# · PostgreSQL  
**Architecture:** Clean Architecture · Modular Monolith  
**Database Strategy:** Database First

---

## Table of Contents

1. [Document Overview](#1-document-overview)
2. [General Development Principles](#2-general-development-principles)
3. [Database Standards — PostgreSQL](#3-database-standards--postgresql)
4. [Backend Standards — C# and ASP.NET Core](#4-backend-standards--c-and-aspnet-core)
5. [Architecture & Project Structure](#5-architecture--project-structure)
6. [Data Access & Database Integration](#6-data-access--database-integration)
7. [Application Layer & Business Logic](#7-application-layer--business-logic)
8. [API Development Standards](#8-api-development-standards)
9. [Authentication & Authorization](#9-authentication--authorization)
10. [Error Handling & Logging](#10-error-handling--logging)
11. [Background Processing & Event Handling](#11-background-processing--event-handling)
12. [Security & Performance](#12-security--performance)
13. [Testing Standards](#13-testing-standards)
14. [Configuration & Dependency Management](#14-configuration--dependency-management)
15. [Project-Wide Technical Constraints](#15-project-wide-technical-constraints)
16. [Future Documentation Scope](#16-future-documentation-scope)

---

# 1. Document Overview

## 1.1 Purpose

This document defines the technical standards, naming conventions, architectural rules, and implementation constraints that govern the development of the Cyber Diaries platform.

It serves as a unified reference for developers to ensure:

- Consistent coding practices.
- Consistent naming across all development layers.
- Maintainable and scalable architecture.
- Clear separation of responsibilities.
- Reliable database and application integration.
- Consistent security and error-handling practices.
- Reduced technical debt.

## 1.2 Scope

This version covers:

- PostgreSQL Database Standards.
- C# Coding Standards.
- ASP.NET Core Backend Standards.
- Clean Architecture.
- Modular Monolith organization.
- Database access and integration.
- API development.
- Authentication and authorization.
- Logging and background processing.
- Testing and configuration.

Frontend standards will be documented separately after their dedicated design and approval process.

## 1.3 Decision Status

Decisions in this document are classified as:

| Status | Meaning |
|---|---|
| Mandatory | Must be followed throughout the project. |
| Recommended | Preferred implementation unless a valid reason requires otherwise. |
| Context-Dependent | Decision depends on the specific use case. |
| Exception | Requires a documented technical justification. |

---

# 2. General Development Principles

The following principles apply throughout the project:

1. Follow established Microsoft C# and ASP.NET Core coding conventions.
2. Prefer built-in framework capabilities over unnecessary external dependencies.
3. Maintain clear separation of concerns.
4. Avoid unnecessary abstraction and overengineering.
5. Keep business rules independent of infrastructure concerns.
6. Maintain consistent naming conventions across layers.
7. Validate data at appropriate architectural boundaries.
8. Enforce critical data integrity rules at the database level.
9. Never introduce a new dependency without reviewing its necessity, maintenance status, security, and licensing.
10. Any exception to mandatory architectural rules must have a documented justification.

---

# 3. Database Standards — PostgreSQL

## 3.1 Database Naming

**Approved Convention:**

- Use lowercase letters.
- Use snake_case.
- Avoid spaces and special characters.
- Avoid PostgreSQL reserved keywords.
- Use descriptive names.

Example:

```sql
cyber_diaries_db
```

## 3.2 Schema Naming

**Approved Strategy:** Modular Schemas.

Database schemas are organized according to the platform's logical modules.

Each module owns its database objects and is responsible for maintaining its data structures.

Example:

```text
cyber_diaries_db
│
├── identity
├── labs
├── progress
├── notifications
└── audit
```

The exact schema names and module boundaries will follow the final module design.

## 3.3 Table Naming

**Approved Convention:** Plural + snake_case + lowercase.

Examples:

```sql
users
roles
permissions
labs
lab_sessions
lab_attempts
user_roles
audit_logs
```

Rules:

- Table names must use plural nouns.
- Multiple words must use snake_case.
- PascalCase and camelCase are not allowed.
- Junction tables should combine the related entity names consistently.

Example:

```sql
user_roles
```

## 3.4 Column Naming

**Approved Convention:** snake_case + lowercase.

Examples:

```sql
id
user_id
first_name
last_name
email
created_at
updated_at
deleted_at
```

Rules:

- Use descriptive column names.
- Avoid unclear abbreviations.
- Foreign key columns should use the referenced entity name followed by `_id`.
- Boolean columns should use descriptive prefixes such as `is_` and `has_`.
- Timestamp columns should use consistent suffixes such as `_at`.

Examples:

```sql
is_active
is_deleted
has_access
created_at
updated_at
```

## 3.5 Primary Keys

**Approved Convention:**

- Every table must have a primary key.
- The primary key column must be named `id`.
- UUID is the default primary key data type.

Example:

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY
);
```

UUID generation must be explicitly configured.

The generation mechanism will be selected between application-side generation and PostgreSQL's `gen_random_uuid()` according to the entity creation workflow.

## 3.6 Foreign Keys

Foreign key columns follow this convention:

```sql
user_id
lab_id
role_id
```

Rules:

- Use actual database Foreign Key constraints for core relationships.
- Referential integrity must be enforced at the database level.
- Any exception must have a documented architectural justification.

Example:

```sql
CONSTRAINT fk_lab_sessions_users
    FOREIGN KEY (user_id)
    REFERENCES identity.users(id)
```

## 3.7 Relationships

Relationships must be explicitly designed and documented.

Supported relationship types:

- One-to-One.
- One-to-Many.
- Many-to-Many.

Many-to-Many relationships must use junction tables.

Example:

```text
users
  |
  | 1:N
  |
lab_sessions
```

## 3.8 Foreign Key Delete Behavior

Delete behavior must be selected according to the relationship's business requirements.

Supported actions:

| Action | Intended Behavior |
|---|---|
| RESTRICT | Prevent deletion when dependent records exist. |
| CASCADE | Delete dependent records automatically. |
| SET NULL | Set the dependent foreign key to NULL. |

There is no universal delete behavior for all relationships.

The selected action must preserve data integrity and the intended lifecycle of the related records.

## 3.9 Foreign Key Update Behavior

**Approved Default:** `ON UPDATE NO ACTION`.

UUID primary keys are generally treated as immutable identifiers.

Example:

```sql
ON UPDATE NO ACTION
```

## 3.10 Data Types

### String Types

Use `VARCHAR(n)` when the field has a clear functional maximum length.

Use `TEXT` when there is no meaningful functional length restriction.

Examples:

```sql
email VARCHAR(255),
first_name VARCHAR(100),
description TEXT
```

Lengths must reflect actual requirements rather than arbitrary limits.

### Numeric Types

Select numeric types according to the required range and precision.

Avoid using unnecessarily large numeric types.

### Boolean Types

Use PostgreSQL `BOOLEAN` for true/false values.

### UUID

Use `UUID` for primary keys.

### Date and Time

Select the appropriate PostgreSQL timestamp type according to the required timezone semantics.

`TIMESTAMPTZ` is preferred for actual points in time that must be interpreted consistently across different time zones.

`TIMESTAMP` without time zone is appropriate only when the value represents a timezone-independent local date and time.

## 3.11 Nullability

**Approved Convention:**

Use `NOT NULL` by default unless the business requirements explicitly permit a missing value.

Example:

```sql
email VARCHAR(255) NOT NULL
```

Nullable columns must have a clear semantic purpose.

## 3.12 Unique Constraints

Use `UNIQUE` constraints for values that must not be duplicated.

Example:

```sql
CONSTRAINT uq_users_email UNIQUE (email)
```

Uniqueness must be enforced by the database, not only by application validation.

## 3.13 Check Constraints

Check constraints are applied according to business requirements.

Example:

```sql
CONSTRAINT chk_priority_score
    CHECK (priority_score BETWEEN 1 AND 4)
```

They should enforce critical data validity rules that can be expressed at the database level.

## 3.14 Index Naming

**Approved Convention:**

```text
idx_<table_name>_<column_name>
```

Example:

```sql
idx_users_email
idx_lab_sessions_user_id
idx_labs_category_id
```

### Indexing Rules

- Create indexes based on actual query patterns.
- Do not create indexes indiscriminately.
- Evaluate indexes for frequently filtered and joined columns.
- Consider the write overhead of additional indexes.

### Foreign Key Indexing

Foreign keys should be indexed when query patterns and performance requirements justify it.

PostgreSQL does not automatically create an index on the referencing side of every foreign key.

### Composite Indexes

Composite indexes must follow documented naming and column-order conventions.

Column ordering must reflect actual filtering and sorting patterns.

## 3.15 Default Values

Use database defaults when they represent reliable and consistent database-level behavior.

For creation timestamps:

```sql
created_at TIMESTAMPTZ NOT NULL
    DEFAULT CURRENT_TIMESTAMP
```

## 3.16 Updated At

The update mechanism is selected according to the entity and data access strategy.

Possible implementations:

- Application-managed updates.
- Database triggers.

The same entity must not have competing update mechanisms without a specific reason.

## 3.17 Soft Delete

Both `deleted_at` and `is_deleted` are permitted according to the use case.

Examples:

```sql
deleted_at TIMESTAMPTZ
```

```sql
is_deleted BOOLEAN NOT NULL DEFAULT FALSE
```

Use `deleted_at` when deletion time is important.

Use `is_deleted` when a simple deletion flag is sufficient.

The two approaches must not be duplicated unnecessarily on the same entity.

## 3.18 Stored Procedures

**Approved Naming Convention:**

```text
sp_<action>_<entity>
```

Examples:

```sql
sp_create_user
sp_update_lab
sp_get_user_progress
sp_delete_lab_session
```

Stored procedures should have clear and specific responsibilities.

## 3.19 Functions

**Approved Naming Convention:**

```text
fn_<action>_<entity>
```

Examples:

```sql
fn_get_user_statistics
fn_calculate_lab_score
```

Functions must be used according to PostgreSQL's function semantics and intended return values.

## 3.20 Parameters

**Approved Convention:** lowercase snake_case without an additional prefix.

Examples:

```sql
user_id
lab_id
page_size
```

## 3.21 SQL Variables

**Approved Convention:** lowercase snake_case without an additional prefix.

Examples:

```sql
user_count
total_attempts
current_user_id
```

## 3.22 Business Logic Placement

Business logic may be distributed between the Backend and Database according to its responsibility.

General guidelines:

- Core business rules belong primarily to the Domain and Application layers.
- Database operations and data integrity constraints belong to PostgreSQL.
- Complex or data-intensive operations may be implemented using stored procedures when justified.
- Avoid duplicating the same business rules in multiple layers.

## 3.23 Views

**Approved Naming Convention:**

```text
vw_<entity_or_purpose>
```

Examples:

```sql
vw_user_statistics
vw_lab_progress
```

Views should simplify reusable read queries when they provide a meaningful benefit.

## 3.24 Triggers

**Approved Naming Convention:**

```text
trg_<table_name>_<purpose>
```

Examples:

```sql
trg_users_updated_at
trg_lab_sessions_audit
```

Triggers should be used only when necessary.

Avoid using triggers for business workflows that are better handled explicitly in the application.

## 3.25 Transactions

Transaction management depends on the operation and its consistency requirements.

The implementation must ensure that related database operations are atomic when required.

Application workflows may use transactions through the appropriate Infrastructure abstractions.

## 3.26 Pagination

Both pagination approaches are supported:

- Offset / Limit Pagination.
- Keyset / Cursor Pagination.

Select the approach according to the use case.

Offset pagination is suitable for many standard administrative and browsing operations.

Keyset pagination is preferred for large datasets and stable sequential navigation.

## 3.27 Database Migrations

**Approved Strategy:** Database First using version-controlled SQL scripts.

Rules:

- Database structure changes must be represented by SQL scripts.
- Scripts must be stored in version control.
- Changes must be reviewed before deployment.
- Database changes must be traceable.
- EF Core Code First Migrations are not the primary schema management strategy.

## 3.28 Database Error Handling

Error handling depends on the operation.

- PostgreSQL must enforce database integrity.
- Backend must interpret and handle database exceptions.
- Database procedures may handle errors when required by their responsibilities.
- Internal database details must not be exposed to API consumers.

---

# 4. Backend Standards — C# and ASP.NET Core

## 4.1 General C# Conventions

Follow Microsoft's official C# coding conventions.

| Element | Convention | Example |
|---|---|---|
| Classes | PascalCase | `UserService` |
| Interfaces | IPascalCase | `IUserService` |
| Methods | PascalCase | `GetUserAsync` |
| Properties | PascalCase | `FirstName` |
| Local Variables | camelCase | `userId` |
| Parameters | camelCase | `pageSize` |
| Private Fields | _camelCase | `_userRepository` |
| Constants | PascalCase | `DefaultPageSize` |
| Enums | PascalCase | `UserStatus` |
| Namespaces | PascalCase | `CyberDiaries.Domain` |

### Additional Rules

- Async methods must end with `Async`.
- Use `CancellationToken` where cancellation is supported and meaningful.
- Enable Nullable Reference Types.
- Prefer `readonly` fields when appropriate.
- Use `const` for compile-time constants.
- Use `var` when the type is obvious from the expression.
- Use explicit access modifiers.
- Avoid `async void` except for event handlers.
- Avoid blocking asynchronous operations using `.Result` or `.Wait()`.
- Dispose resources correctly using `IDisposable` and `IAsyncDisposable` where applicable.

## 4.2 Project Structure

**Approved Initial Structure:**

```text
CyberDiaries/
│
├── CyberDiaries.Domain/
│
├── CyberDiaries.Application/
│
├── CyberDiaries.Infrastructure/
│
└── CyberDiaries.API/
```

The structure must remain extensible.

Additional projects may be introduced when justified by actual architectural requirements.

## 4.3 Layer Responsibilities

### Domain Layer

Responsible for:

- Core business entities.
- Value Objects.
- Domain Events.
- Business Invariants.
- Domain Services.
- Domain Exceptions.

Must not depend on:

- ASP.NET Core.
- Entity Framework Core.
- PostgreSQL.
- Infrastructure implementations.

### Application Layer

Responsible for:

- Use Cases.
- Application Services.
- Commands and Queries.
- Application Interfaces.
- DTOs.
- Validation.
- Application Events.
- Coordination of business operations.

It must depend on Domain abstractions, not Infrastructure implementations.

### Infrastructure Layer

Responsible for:

- EF Core and Npgsql implementations.
- Stored Procedure execution.
- Repository implementations when required.
- Database transactions.
- MongoDB integration.
- External services.
- Background processing infrastructure.
- Infrastructure-specific dependency registration.

### API Layer

Responsible for:

- HTTP endpoints.
- Controllers.
- Request and Response contracts.
- Authentication and authorization configuration.
- Middleware and exception handling.
- Dependency composition.
- API versioning and documentation.

It must not contain core business logic.

## 4.4 Modular Monolith Organization

**Approved Strategy:** Each module is organized internally within the existing architectural layers.

The modules must maintain clear boundaries.

Example:

```text
CyberDiaries.Application/
│
├── Identity/
│   ├── Commands/
│   ├── Queries/
│   ├── DTOs/
│   └── Interfaces/
│
├── Labs/
│   ├── Commands/
│   ├── Queries/
│   ├── DTOs/
│   └── Interfaces/
│
└── Progress/
    ├── Commands/
    ├── Queries/
    ├── DTOs/
    └── Interfaces/
```

The same logical module organization should be maintained in the other layers where applicable.

## 4.5 Module Communication

**Approved Strategy:** Hybrid Communication.

Use:

- Application Interfaces and Contracts.
- Direct module dependencies only when explicitly justified.
- Domain Events and Application Events for appropriate event-driven workflows.

Modules must not freely access each other's internal implementation details.

## 4.6 Dependency Injection

Each module should provide its own registration extension methods.

Example:

```csharp
services.AddIdentityModule(configuration);
services.AddLabsModule(configuration);
services.AddProgressModule(configuration);
```

The API acts as the Composition Root.

`Program.cs` should orchestrate registrations rather than contain all service registrations directly.

---

# 5. Architecture & Project Structure

## 5.1 Clean Architecture

The project follows Clean Architecture.

Dependency direction must point inward.

```text
API
 |
 v
Application
 |
 v
Domain

Infrastructure ---> Application Abstractions
Infrastructure ---> Domain
```

The Domain layer must remain independent of external infrastructure.

## 5.2 Unit of Work

**Approved Strategy:** Use EF Core `DbContext` as the Unit of Work.

Do not introduce a separate Unit of Work abstraction merely to duplicate functionality already provided by `DbContext`.

## 5.3 Repository Pattern

**Approved Strategy:** Use EF Core directly through the appropriate Application-facing abstractions and Infrastructure implementations.

Do not introduce a generic repository automatically for every entity.

Repositories may be introduced when they represent meaningful aggregate or data access boundaries.

## 5.4 Transactions

Transaction execution belongs to Infrastructure.

Application workflows should define when a transaction is required through suitable abstractions.

EF Core and Npgsql should manage the actual database transaction.

---

# 6. Data Access & Database Integration

## 6.1 Data Access Technology

**Approved Technology:** Entity Framework Core + Npgsql.

Use EF Core for regular database operations.

Npgsql may be used directly for operations requiring lower-level PostgreSQL capabilities.

## 6.2 Stored Procedure Execution

**Approved Strategy:** Npgsql directly.

Stored Procedures must be executed through Infrastructure.

Do not expose Npgsql-specific implementation details to Application or Domain.

## 6.3 Database First

Database schema management follows the SQL-script-based Database First strategy.

EF Core must map to the existing database structure.

Database changes must be reflected in the application mappings and models.

## 6.4 Data Access Boundaries

- Database operations belong to Infrastructure.
- Application defines required abstractions.
- Domain must not know how data is persisted.
- Stored Procedure execution must not be scattered across unrelated application services.

---

# 7. Application Layer & Business Logic

## 7.1 CQRS

**Approved Strategy:** Hybrid CQRS.

Use Commands and Queries when separating write and read responsibilities provides a meaningful benefit.

Do not force CQRS for every simple operation.

## 7.2 MediatR

MediatR is not mandatory.

Use direct Application Services by default where appropriate.

Introduce MediatR or an equivalent mediator implementation only when the application workflow and cross-cutting pipeline requirements justify it.

## 7.3 Validation

**Approved Strategy:** Built-in Validation + FluentValidation.

Validation responsibilities should be separated appropriately:

- Request-level validation.
- Application-level business validation.
- Domain invariants.
- Database-level integrity constraints.

## 7.4 Object Mapping

**Selected Technology:** AutoMapper.

Mapping profiles must be organized clearly.

Avoid unnecessary or overly complex mapping configurations.

Review the package's licensing and compatibility before adoption and verify its suitability for the project's target framework.

## 7.5 Business Logic Placement

Business logic is distributed according to responsibility:

- Domain: Core business rules and invariants.
- Application: Use Case orchestration.
- Infrastructure: External operations and persistence.
- API: HTTP concerns.

## 7.6 Domain Events

Use Domain Events for meaningful domain state changes.

They should be raised by the Domain and handled through appropriate Application or Infrastructure mechanisms.

Avoid introducing events for trivial operations that do not benefit from event-driven communication.

---

# 8. API Development Standards

## 8.1 API Style

**Approved Strategy:** Hybrid.

Use Controllers as the primary API development approach.

Minimal APIs may be used for suitable lightweight endpoints and specific scenarios.

Maintain consistent routing, validation, authorization, and response behavior.

## 8.2 Response Structure

**Approved Strategy:** Unified Success Response + ProblemDetails for Errors.

### Success Response

```json
{
  "success": true,
  "message": "Lab completed successfully",
  "data": {}
}
```

### Error Response

Use ASP.NET Core ProblemDetails according to RFC 9457.

Example:

```json
{
  "type": "https://example.com/errors/validation",
  "title": "Validation Error",
  "status": 400,
  "detail": "The submitted data is invalid."
}
```

Do not expose internal exceptions, SQL statements, stack traces, or sensitive infrastructure information.

## 8.3 API Versioning

**Approved Convention:** URL Versioning.

Example:

```text
/api/v1/users
/api/v1/labs
/api/v1/progress
```

## 8.4 Pagination

Support both Offset and Keyset Pagination.

Select the approach according to dataset size and navigation requirements.

## 8.5 API Documentation

Use OpenAPI as the API description standard.

Use a suitable interactive API documentation interface such as Swagger UI or Scalar.

The exact interface may be selected according to framework compatibility and project requirements.

---

# 9. Authentication & Authorization

## 9.1 Authentication

**Approved Strategy:**

ASP.NET Core Identity + Custom JWT Authentication.

ASP.NET Core Identity handles:

- User management.
- Password hashing.
- Password validation.
- Account management.
- Lockout and related identity capabilities.

Custom JWT services handle:

- Access Token issuance.
- Refresh Token issuance.
- Token validation configuration.
- Refresh Token rotation and revocation.

Avoid rebuilding authentication infrastructure that ASP.NET Core Identity already provides.

## 9.2 JWT Strategy

Use:

- Access Tokens.
- Refresh Tokens.

The implementation must define token expiration, rotation, revocation, and validation policies.

## 9.3 Authorization

**Approved Strategy:** Hybrid Authorization.

Combine:

- Role-Based Authorization.
- Policy-Based Authorization.
- Claims-Based Authorization.

Each approach should be used according to the permission model.

## 9.4 Permissions Management

**Approved Strategy:** Dynamic Permissions stored in PostgreSQL.

Permissions should be managed through database-backed structures and integrated with ASP.NET Core authorization policies.

## 9.5 Refresh Token Storage

**Approved Strategy:** Store hashed Refresh Tokens only.

Never store raw Refresh Tokens in the database.

The implementation must support expiration, rotation, revocation, and secure token comparison.

---

# 10. Error Handling & Logging

## 10.1 Global Exception Handling

Use ASP.NET Core `IExceptionHandler` with ProblemDetails.

Responsibilities:

- Centralized exception handling.
- Consistent HTTP error responses.
- Appropriate status code mapping.
- Internal exception logging.
- Protection of sensitive implementation details.

## 10.2 Logging Framework

**Approved Strategy:**

- `ILogger<T>` as the application logging abstraction.
- Serilog as the logging provider.
- MongoDB as the persistent logging destination.

Application code should depend on Microsoft logging abstractions rather than directly depending on Serilog APIs.

## 10.3 Logging Categories

The project uses MongoDB for:

1. Operational Logs.
2. Audit Logs.
3. Security Logs.

These categories must have clearly defined structures and responsibilities.

Audit and security logging must preserve the information necessary for traceability and investigation.

The previously agreed retention target for operational and audit/security records should be reflected in the logging storage and retention policies.

## 10.4 Sensitive Data

Never log:

- Passwords.
- Access Tokens.
- Refresh Tokens.
- Secret Keys.
- Database Credentials.
- Sensitive personal information without an approved operational justification.

Use structured logging and controlled masking where necessary.

---

# 11. Background Processing & Event Handling

## 11.1 Background Processing

**Approved Strategy:** .NET Worker Service.

The Worker Service is deployed as a separate host when required, while remaining part of the same Modular Monolith solution.

It shares the relevant Application and Infrastructure components.

## 11.2 Job Queue

The previously established PostgreSQL-based Job Queue remains the approved approach.

Initial constraints:

| Constraint | Value |
|---|---|
| Maximum Retries | 3 |
| Timeout | 30 seconds |
| Storage | PostgreSQL |
| Processing | Background Worker |

## 11.3 Event Processing

**Approved Strategy:** Hybrid.

Use:

- In-Process Events for appropriate internal workflows.
- PostgreSQL-based Job Queue for durable asynchronous processing.

Do not introduce RabbitMQ as a mandatory infrastructure component.

## 11.4 Retry Strategy

Use Exponential Backoff with Jitter.

Retries must be bounded by the established maximum retry count.

## 11.5 Failed Jobs

Failed Jobs must be retained for inspection and appropriate manual or automated recovery.

Do not silently delete failed jobs after exhausting retries.

---

# 12. Security & Performance

## 12.1 Rate Limiting

Use ASP.NET Core Built-in Rate Limiting Middleware.

Define separate policies according to endpoint sensitivity and usage patterns.

Do not build a custom rate limiter unless the built-in implementation cannot satisfy a documented requirement.

## 12.2 Caching

**Approved Strategy:** Hybrid Caching.

Use:

- `IMemoryCache` for suitable local caching.
- Distributed Cache when multiple application instances or shared cache state require it.

Redis is not mandatory merely because it is available in the technology stack.

## 12.3 Input Validation

Validate data at multiple appropriate levels:

- Frontend validation (documented separately).
- Backend validation.
- Domain invariants.
- Database constraints.

Never rely exclusively on client-side validation.

## 12.4 HTTP Security

The following are mandatory security considerations:

- HTTPS.
- Appropriate CORS policies.
- Security Headers.
- Request Size Limits.
- Secure Configuration.
- Authentication and Authorization.
- Safe Error Responses.

## 12.5 Secrets Management

**Approved Strategy:**

| Environment | Configuration Method |
|---|---|
| Development | .NET User Secrets |
| Production | Environment Variables or Secret Manager |
| General Settings | appsettings.json |

Never commit production credentials, signing keys, or sensitive configuration values to version control.

---

# 13. Testing Standards

## 13.1 Testing Framework

**Approved Framework:** NUnit.

Test naming must clearly describe:

- The method or behavior being tested.
- The expected scenario.
- The expected result.

Example:

```csharp
GetUserAsync_WhenUserDoesNotExist_ReturnsNull
```

## 13.2 Integration Testing

Use ASP.NET Core Integration Testing with `WebApplicationFactory`.

Integration tests should verify actual application behavior across relevant boundaries.

For PostgreSQL-dependent integration tests, use an appropriate real PostgreSQL test environment when database behavior is part of the verification.

## 13.3 Mocking Strategy

**Approved Strategy:** Fake Implementations first.

Use mocking frameworks only when they provide a meaningful testing benefit.

Do not mock every dependency automatically.

## 13.4 Test Organization

Organize tests according to testing type and logical module.

A separate Test Project for every Layer is not mandatory.

The organization should remain clear and extensible as the platform grows.

---

# 14. Configuration & Dependency Management

## 14.1 Configuration

Use:

- `appsettings.json`.
- Environment-specific configuration files.
- Environment Variables.
- .NET User Secrets during development.

Configuration must be environment-aware and validated where appropriate.

## 14.2 Dependency Registration

Use a hybrid registration strategy:

- Each module registers its own services.
- Infrastructure registers its implementations.
- API acts as the Composition Root.

Avoid centralizing every registration inside `Program.cs`.

## 14.3 NuGet Packages

External packages are allowed, but every new dependency must be reviewed.

Review criteria:

1. Functional necessity.
2. Maintenance activity.
3. Security vulnerabilities.
4. Licensing.
5. Framework compatibility.
6. Existing built-in alternatives.
7. Long-term maintenance cost.

## 14.4 Package Version Management

**Approved Strategy:** Central Package Management.

Use:

```text
Directory.Packages.props
```

Manage package versions centrally instead of duplicating version declarations across project files.

---

# 15. Project-Wide Technical Constraints

The following constraints preserve the approved project architecture:

| Area | Constraint |
|---|---|
| Architecture | Clean Architecture |
| Application Model | Modular Monolith |
| Backend | ASP.NET Core / C# |
| Database | PostgreSQL |
| Database Strategy | Database First |
| Database Changes | Version-Controlled SQL Scripts |
| Data Access | EF Core + Npgsql |
| Stored Procedures | Npgsql |
| Logging Storage | MongoDB |
| Logging Categories | Operational, Audit, Security |
| Authentication | ASP.NET Core Identity + Custom JWT |
| Authorization | Roles + Policies + Claims |
| Background Jobs | PostgreSQL Job Queue |
| Worker | .NET Worker Service |
| Maximum Job Retries | 3 |
| Job Timeout | 30 Seconds |
| API Documentation | OpenAPI |
| Testing | NUnit |
| Package Management | Central Package Management |
| Message Broker | RabbitMQ is not part of the approved initial architecture |

### Architectural Restrictions

- Do not introduce Microservices.
- Do not introduce unnecessary infrastructure components.
- Do not create abstractions without a meaningful responsibility.
- Do not allow arbitrary cross-module access.
- Do not place core business logic in API Controllers.
- Do not expose Infrastructure implementation details to Domain.
- Do not duplicate database and application responsibilities unnecessarily.
- Do not introduce dependencies without technical justification.

---

# 16. Future Documentation Scope

The following sections remain outside Version 1.0 and will be documented separately.

## Frontend Development Standards

Planned topics:

1. Frontend Architecture & Project Structure.
2. JavaScript / TypeScript Naming Conventions.
3. React Components Standards.
4. Next.js Routing & Rendering.
5. State Management.
6. API Integration & Data Fetching.
7. Forms & Validation.
8. UI Components & Styling.
9. Error Handling & Loading States.
10. Authentication & Authorization.
11. Frontend Security.
12. Performance Optimization.
13. Testing Standards.
14. Environment & Configuration.

The frontend technology choices and conventions must be discussed and approved before implementation.

---

## Document Governance

This document is the approved baseline for Database and Backend development.

Any architectural modification must:

1. Identify the affected standard.
2. Explain the technical reason.
3. Evaluate its impact on existing modules.
4. Be reviewed and approved.
5. Be reflected in the next document revision.

**Current Version:** 1.0  
**Approved Scope:** Database + Backend  
**Next Planned Revision:** Frontend Standards Integration