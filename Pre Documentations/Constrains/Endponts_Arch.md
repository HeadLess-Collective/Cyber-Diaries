# Cyber Diaries — API Specification (MVP)

> **Document Type:** Backend API Specification  
> **Project:** Cyber Diaries — Cybersecurity Training Platform  
> **API Version:** v1  
> **Base URL:** `/api/v1`  
> **Backend:** ASP.NET Core (.NET 10)  
> **Architecture:** Modular Monolith — Clean Architecture  
> **API Style:** RESTful API  
> **Data Format:** JSON  
> **API Documentation:** OpenAPI / Swagger UI  
> **Status:** Approved — MVP Scope

---

# 1. Introduction

## 1.1 Purpose

This document defines the RESTful API contract for the Minimum Viable Product (MVP) of Cyber Diaries.

It specifies the required endpoints, HTTP methods, request parameters, request DTOs, response DTOs, HTTP status codes, and authorization requirements.

The document serves as a shared technical reference for Backend and Frontend development.

## 1.2 API Design Principles

The API follows these principles:

- RESTful resource-oriented design.
- Correct HTTP method semantics.
- Consistent request and response structures.
- Separation between DTOs and database entities.
- Server-side validation and business rule enforcement.
- Role-Based Access Control (RBAC).
- Resource ownership verification.
- Secure authentication and authorization.
- Pagination for collection endpoints.
- Idempotency for sensitive operations.
- API versioning.
- OpenAPI documentation.

## 1.3 MVP Scope

The MVP includes the following modules:

| Module | Responsibility |
|---|---|
| Identity | Authentication and account management |
| Learning Content | Categories, lessons, and educational resources |
| Labs | Lab tasks and lab session lifecycle |
| Assessment | Automated lab verification |
| Progress | Tracking user learning progress |
| Gamification | Points, achievements, and leaderboard |
| Administration | Content and lab operations management |

Advanced analytics, advanced reporting, additional account recovery workflows, and other optional functionality are outside the initial MVP scope.

---

# 2. General API Standards

## 2.1 Base URL

All API endpoints must use the following base path:

```http
/api/v1
```

Example:

```http
GET /api/v1/categories
```

## 2.2 HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve resources |
| POST | Create resources or execute operations |
| PUT | Replace an existing resource |
| PATCH | Partially update an existing resource |
| DELETE | Delete a resource or trigger its termination |

### Method Guidelines

- GET must not modify application state.
- POST is used for resource creation and operations.
- PUT replaces the complete editable representation.
- PATCH modifies selected properties.
- DELETE removes a resource or initiates its termination according to its lifecycle.

## 2.3 Standard Response Structure

All API responses containing a response body must follow this structure.

### Success Response

```json
{
  "success": true,
  "message": "Operation completed successfully.",
  "data": {}
}
```

### Error Response

```json
{
  "success": false,
  "message": "An error occurred.",
  "data": null
}
```

### Validation Error Response

```json
{
  "success": false,
  "message": "One or more validation errors occurred.",
  "data": {
    "errors": {
      "username": [
        "Username is required."
      ],
      "password": [
        "Password must meet the security requirements."
      ]
    }
  }
}
```

### Important Rules

1. `success` indicates whether the API operation was successfully executed.
2. `message` provides a readable description of the operation result.
3. `data` contains the response payload.
4. Business-level outcomes must not be confused with API execution failures.
5. Error details must not expose internal exceptions, database information, or sensitive implementation details.

**Important:** HTTP `204 No Content` is reserved for responses without a body. To preserve the standard response envelope, use `200 OK` for successful DELETE operations when a confirmation message is required.

## 2.4 HTTP Status Codes

| Status Code | Description |
|---|---|
| 200 OK | Successful operation |
| 201 Created | Resource successfully created |
| 202 Accepted | Asynchronous operation accepted |
| 400 Bad Request | Invalid request structure |
| 401 Unauthorized | Authentication required or invalid |
| 403 Forbidden | Insufficient permissions |
| 404 Not Found | Resource does not exist |
| 409 Conflict | Resource state conflict |
| 422 Unprocessable Content | Business or validation rule failure |
| 429 Too Many Requests | Rate limit exceeded |
| 500 Internal Server Error | Unexpected server error |
| 503 Service Unavailable | Required service unavailable |

## 2.5 Pagination Standard

Collection endpoints should support pagination.

### Query Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| page | int | 1 | Current page |
| pageSize | int | 10 | Number of records |
| search | string | null | Search term |
| sortBy | string | null | Sorting property |
| sortOrder | string | asc | asc / desc |

Maximum page size: `100`.

### Standard Pagination Response

```json
{
  "success": true,
  "message": "Resources retrieved successfully.",
  "data": {
    "items": [],
    "pagination": {
      "page": 1,
      "pageSize": 10,
      "totalItems": 0,
      "totalPages": 0
    }
  }
}
```

## 2.6 Date and Time

All timestamps must use ISO 8601 UTC format.

Example:

```text
2026-12-17T10:30:00Z
```

## 2.7 Content Type

Requests and responses use:

```http
Content-Type: application/json
Accept: application/json
```

---

# 3. Authentication and Authorization

## 3.1 Authentication Strategy

The API uses:

- JWT Access Tokens.
- Refresh Tokens.
- Secure HttpOnly Cookies.
- Refresh Token Rotation.
- Role-Based Access Control.

Access and refresh tokens are transported using secure cookies rather than being exposed in the JSON response body.

Recommended cookie attributes:

```text
HttpOnly
Secure
SameSite
```

Cookie-based authentication must also implement appropriate CSRF protection.

## 3.2 User Roles

| Role | Responsibility |
|---|---|
| Learner | Access learning content and complete labs |
| Content Administrator | Manage educational content |
| Operations Administrator | Manage lab operations |
| Release Officer | Manage assessment and release configurations |

## 3.3 Authorization Rules

- Learners can access their own private resources.
- Administrators can only access operations assigned to their roles.
- Users cannot modify their own roles.
- Users cannot directly modify their points or achievements.
- Users cannot submit their own verification results.
- Resource ownership must be verified server-side.

---

# 4. Identity Module

**Base Route:** `/api/v1/auth`

## 4.1 Register

**Endpoint**

```http
POST /api/v1/auth/register
```

**Authorization:** Anonymous

### Request DTO

```json
{
  "username": "mohamed",
  "password": "StrongPassword123!",
  "displayName": "Mohamed Yasser"
}
```

### Response — 201 Created

```json
{
  "success": true,
  "message": "Account created successfully.",
  "data": {
    "userId": "uuid",
    "username": "mohamed",
    "displayName": "Mohamed Yasser",
    "role": "Learner"
  }
}
```

### Possible Errors

- 400: Invalid request.
- 409: Username already exists.
- 422: Password does not satisfy security requirements.

## 4.2 Login

**Endpoint**

```http
POST /api/v1/auth/login
```

**Authorization:** Anonymous

### Request DTO

```json
{
  "username": "mohamed",
  "password": "StrongPassword123!"
}
```

### Response — 200 OK

```json
{
  "success": true,
  "message": "Login successful.",
  "data": {
    "user": {
      "id": "uuid",
      "username": "mohamed",
      "displayName": "Mohamed Yasser",
      "role": "Learner"
    }
  }
}
```

**Additional Behavior:**

- Set the Access Token cookie.
- Set the Refresh Token cookie.
- Never return passwords or token secrets in the response body.

### Possible Errors

- 400: Invalid request.
- 401: Invalid credentials.
- 429: Too many login attempts.

## 4.3 Refresh Token

**Endpoint**

```http
POST /api/v1/auth/refresh
```

**Authorization:** Valid Refresh Token Cookie

### Request

No JSON body is required.

The refresh token is obtained from the secure cookie.

### Response — 200 OK

```json
{
  "success": true,
  "message": "Token refreshed successfully.",
  "data": {
    "authenticated": true
  }
}
```

**Additional Behavior:**

- Validate the existing refresh token.
- Revoke or rotate the existing token.
- Issue a new Access Token.
- Issue a new Refresh Token.
- Update the authentication cookies.

### Possible Errors

- 401: Invalid or expired refresh token.
- 409: Invalid token reuse or session conflict.

## 4.4 Logout

**Endpoint**

```http
POST /api/v1/auth/logout
```

**Authorization:** Authenticated

### Request

No JSON body is required.

### Response — 200 OK

```json
{
  "success": true,
  "message": "Logout successful.",
  "data": null
}
```

**Additional Behavior:**

- Revoke the current refresh token.
- Clear authentication cookies.

---

# 5. User Account Module

**Base Route:** `/api/v1/users/me`

## 5.1 Get Current User

**Endpoint**

```http
GET /api/v1/users/me
```

**Authorization:** Authenticated

### Request

No request body.

### Response — 200 OK

```json
{
  "success": true,
  "message": "User profile retrieved successfully.",
  "data": {
    "id": "user-uuid",
    "username": "mohamed",
    "displayName": "Mohamed Yasser",
    "role": "Learner",
    "isHidden": true,
    "createdAt": "2026-12-17T10:00:00Z"
  }
}
```

## 5.2 Update Current User

**Endpoint**

```http
PATCH /api/v1/users/me
```

**Authorization:** Authenticated

### Request DTO

```json
{
  "displayName": "Mohamed Yasser",
  "isHidden": false
}
```

All properties are optional. Only provided properties are updated.

### Response — 200 OK

```json
{
  "success": true,
  "message": "User profile updated successfully.",
  "data": {
    "id": "user-uuid",
    "username": "mohamed",
    "displayName": "Mohamed Yasser",
    "isHidden": false
  }
}
```

**Business Rules:**

- Username cannot be changed through this endpoint.
- Role cannot be modified by the user.
- `isHidden` controls leaderboard visibility.
- Only explicitly supported profile fields can be modified.

---

# 6. Learning Content Module

## 6.1 Categories

### Get All Categories

```http
GET /api/v1/categories
```

**Authorization:** Authenticated

**Query Parameters:**

```text
page
pageSize
search
sortBy
sortOrder
```

### Response — 200 OK

```json
{
  "success": true,
  "message": "Categories retrieved successfully.",
  "data": {
    "items": [
      {
        "id": "category-uuid",
        "name": "Injection",
        "description": "Injection vulnerabilities.",
        "displayOrder": 1,
        "lessonsCount": 3
      }
    ],
    "pagination": {
      "page": 1,
      "pageSize": 10,
      "totalItems": 1,
      "totalPages": 1
    }
  }
}
```

### Get Category By ID

```http
GET /api/v1/categories/{categoryId}
```

**Authorization:** Authenticated

### Response — 200 OK

```json
{
  "success": true,
  "message": "Category retrieved successfully.",
  "data": {
    "id": "category-uuid",
    "name": "Injection",
    "description": "Injection vulnerabilities.",
    "displayOrder": 1
  }
}
```

## 6.2 Lessons

### Get Category Lessons

```http
GET /api/v1/categories/{categoryId}/lessons
```

**Authorization:** Authenticated

### Response — 200 OK

```json
{
  "success": true,
  "message": "Lessons retrieved successfully.",
  "data": {
    "items": [
      {
        "id": "lesson-uuid",
        "title": "SQL Injection Fundamentals",
        "description": "Introduction to SQL Injection.",
        "estimatedDuration": 20,
        "displayOrder": 1
      }
    ],
    "pagination": {
      "page": 1,
      "pageSize": 10,
      "totalItems": 1,
      "totalPages": 1
    }
  }
}
```

### Get Lesson By ID

```http
GET /api/v1/lessons/{lessonId}
```

**Authorization:** Authenticated

### Response — 200 OK

```json
{
  "success": true,
  "message": "Lesson retrieved successfully.",
  "data": {
    "id": "lesson-uuid",
    "categoryId": "category-uuid",
    "title": "SQL Injection Fundamentals",
    "description": "Introduction to SQL Injection.",
    "content": "Lesson content...",
    "estimatedDuration": 20,
    "createdAt": "2026-12-17T10:00:00Z"
  }
}
```

## 6.3 Narrative Scenes

### Get Lesson Scenes

```http
GET /api/v1/lessons/{lessonId}/scenes
```

**Authorization:** Authenticated

### Response — 200 OK

```json
{
  "success": true,
  "message": "Lesson scenes retrieved successfully.",
  "data": [
    {
      "id": "scene-uuid",
      "title": "The Initial Incident",
      "content": "Narrative scene content...",
      "displayOrder": 1
    }
  ]
}
```

## 6.4 External Resources

### Get Lesson Resources

```http
GET /api/v1/lessons/{lessonId}/resources
```

**Authorization:** Authenticated

### Response — 200 OK

```json
{
  "success": true,
  "message": "Lesson resources retrieved successfully.",
  "data": [
    {
      "id": "resource-uuid",
      "title": "OWASP SQL Injection Prevention",
      "url": "https://example.com/resource",
      "resourceType": "Documentation"
    }
  ]
}
```

---

# 7. Labs Module

**Base Route:** `/api/v1`

## 7.1 Lab Tasks

### Get Lab Tasks

```http
GET /api/v1/lab-tasks
```

**Authorization:** Authenticated

**Query Parameters:**

```text
categoryId
difficulty
role
page
pageSize
```

### Response — 200 OK

```json
{
  "success": true,
  "message": "Lab tasks retrieved successfully.",
  "data": {
    "items": [
      {
        "id": "task-uuid",
        "title": "SQL Injection Challenge",
        "description": "Identify and exploit the vulnerability.",
        "categoryId": "category-uuid",
        "difficulty": "Easy",
        "availableRoles": [
          "RedTeam",
          "BlueTeam",
          "Developer"
        ],
        "estimatedDuration": 30
      }
    ],
    "pagination": {
      "page": 1,
      "pageSize": 10,
      "totalItems": 1,
      "totalPages": 1
    }
  }
}
```

### Get Lab Task By ID

```http
GET /api/v1/lab-tasks/{taskId}
```

**Authorization:** Authenticated

### Response — 200 OK

```json
{
  "success": true,
  "message": "Lab task retrieved successfully.",
  "data": {
    "id": "task-uuid",
    "title": "SQL Injection Challenge",
    "description": "Lab description...",
    "categoryId": "category-uuid",
    "difficulty": "Easy",
    "availableRoles": [
      "RedTeam",
      "BlueTeam",
      "Developer"
    ],
    "estimatedDuration": 30
  }
}
```

## 7.2 Lab Sessions

### Start Lab Session

```http
POST /api/v1/lab-sessions
```

**Authorization:** Learner

### Request DTO

```json
{
  "labTaskId": "task-uuid",
  "selectedRole": "RedTeam",
  "difficulty": "Easy"
}
```

### Response — 202 Accepted

```json
{
  "success": true,
  "message": "Lab session provisioning has started.",
  "data": {
    "sessionId": "session-uuid",
    "status": "Provisioning",
    "startedAt": "2026-12-17T10:00:00Z",
    "expiresAt": "2026-12-17T11:00:00Z"
  }
}
```

**Business Rules:**

- Verify the selected task exists.
- Verify the selected role is supported.
- Verify the requested difficulty is available.
- Verify user session limits.
- Create the session record.
- Request environment provisioning from Lab Service.
- Do not wait for container provisioning to finish inside the HTTP request.

### Get User Lab Sessions

```http
GET /api/v1/lab-sessions
```

**Authorization:** Learner

**Query Parameters:**

```text
page
pageSize
status
sortOrder
```

### Response — 200 OK

```json
{
  "success": true,
  "message": "Lab sessions retrieved successfully.",
  "data": {
    "items": [
      {
        "id": "session-uuid",
        "labTaskId": "task-uuid",
        "title": "SQL Injection Challenge",
        "status": "Active",
        "startedAt": "2026-12-17T10:00:00Z",
        "expiresAt": "2026-12-17T11:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "pageSize": 10,
      "totalItems": 1,
      "totalPages": 1
    }
  }
}
```

### Get Lab Session By ID

```http
GET /api/v1/lab-sessions/{sessionId}
```

**Authorization:** Session Owner or Authorized Administrator

### Response — 200 OK

```json
{
  "success": true,
  "message": "Lab session retrieved successfully.",
  "data": {
    "id": "session-uuid",
    "labTaskId": "task-uuid",
    "status": "Active",
    "selectedRole": "RedTeam",
    "startedAt": "2026-12-17T10:00:00Z",
    "expiresAt": "2026-12-17T11:00:00Z",
    "connectionUrl": "https://platform.example/lab/session-uuid"
  }
}
```

The connection URL must only be provided when the lab environment is ready and the session is authorized for access.

### Terminate Lab Session

```http
DELETE /api/v1/lab-sessions/{sessionId}
```

**Authorization:** Session Owner or Operations Administrator

### Request

No request body.

### Response — 200 OK

```json
{
  "success": true,
  "message": "Lab session termination requested successfully.",
  "data": {
    "sessionId": "session-uuid",
    "status": "Terminating"
  }
}
```

**Business Rules:**

- Verify session ownership or administrative permission.
- Request environment termination through Lab Service.
- Preserve the session record.
- Update the session lifecycle status.
- Do not physically delete historical session data.

---

# 8. Assessment Module — Lab Verification

**Base Route:** `/api/v1/lab-sessions`

## 8.1 Verify Lab Progress

```http
POST /api/v1/lab-sessions/{sessionId}/verification
```

**Authorization:** Session Owner

### Request DTO

```json
{}
```

No user-submitted solution, success flag, score, or verification result is accepted.

### Response — 200 OK (Passed)

```json
{
  "success": true,
  "message": "Verification completed successfully.",
  "data": {
    "verificationId": "verification-uuid",
    "sessionId": "session-uuid",
    "passed": true,
    "feedback": "The required security condition has been verified.",
    "checkedAt": "2026-12-17T10:30:00Z",
    "progressUpdated": true,
    "pointsAwarded": 100,
    "retryAllowed": false
  }
}
```

### Response — 200 OK (Not Passed)

```json
{
  "success": true,
  "message": "Verification completed.",
  "data": {
    "verificationId": "verification-uuid",
    "sessionId": "session-uuid",
    "passed": false,
    "feedback": "Some required conditions are still missing.",
    "checkedAt": "2026-12-17T10:30:00Z",
    "progressUpdated": false,
    "pointsAwarded": 0,
    "retryAllowed": true
  }
}
```

**Important Design Rules:**

1. Verification is executed server-side.
2. Evidence is collected from trusted lab-side sources.
3. The verification engine evaluates the evidence.
4. Verification results are stored as immutable records.
5. Progress is updated only when the relevant completion criteria are satisfied.
6. Points are awarded only once for the same qualifying achievement.
7. The frontend cannot manipulate verification outcomes.

If verification requires an asynchronous process, the endpoint may return `202 Accepted` with a verification ID and processing status instead of holding the request open.

## 8.2 Get Verification Results

```http
GET /api/v1/lab-sessions/{sessionId}/verification-results
```

**Authorization:** Session Owner or Authorized Administrator

### Response — 200 OK

```json
{
  "success": true,
  "message": "Verification results retrieved successfully.",
  "data": [
    {
      "id": "verification-uuid",
      "passed": true,
      "feedback": "The required security condition has been verified.",
      "checkedAt": "2026-12-17T10:30:00Z",
      "pointsAwarded": 100
    }
  ]
}
```

---

# 9. Progress Module

## 9.1 Get Overall User Progress

```http
GET /api/v1/users/me/progress
```

**Authorization:** Authenticated Learner

### Response — 200 OK

```json
{
  "success": true,
  "message": "Progress retrieved successfully.",
  "data": {
    "overallCompletionPercentage": 40,
    "completedCategories": 2,
    "totalCategories": 5,
    "categories": [
      {
        "categoryId": "category-uuid",
        "name": "Injection",
        "completionPercentage": 75,
        "completedLessons": 3,
        "totalLessons": 4,
        "state": "InProgress"
      }
    ]
  }
}
```

## 9.2 Get Category Progress

```http
GET /api/v1/users/me/progress/categories/{categoryId}
```

**Authorization:** Authenticated Learner

### Response — 200 OK

```json
{
  "success": true,
  "message": "Category progress retrieved successfully.",
  "data": {
    "categoryId": "category-uuid",
    "name": "Injection",
    "completionPercentage": 75,
    "completedLessons": 3,
    "totalLessons": 4,
    "completedLabTasks": 2,
    "totalLabTasks": 3,
    "state": "InProgress"
  }
}
```

**Business Rule:**

Progress must be calculated using verified and persisted application data, not frontend-submitted percentages.

---

# 10. Gamification Module

## 10.1 Get User Points

```http
GET /api/v1/users/me/points
```

**Authorization:** Authenticated Learner

### Response — 200 OK

```json
{
  "success": true,
  "message": "Points retrieved successfully.",
  "data": {
    "totalPoints": 350,
    "totalTransactions": 5
  }
}
```

## 10.2 Get User Point Transactions

```http
GET /api/v1/users/me/point-transactions
```

**Authorization:** Authenticated Learner

**Query Parameters:**

```text
page
pageSize
sortOrder
```

### Response — 200 OK

```json
{
  "success": true,
  "message": "Point transactions retrieved successfully.",
  "data": {
    "items": [
      {
        "id": "transaction-uuid",
        "points": 100,
        "sourceId": "verification-uuid",
        "createdAt": "2026-12-17T10:30:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "pageSize": 10,
      "totalItems": 1,
      "totalPages": 1
    }
  }
}
```

## 10.3 Get User Achievements

```http
GET /api/v1/users/me/achievements
```

**Authorization:** Authenticated Learner

### Response — 200 OK

```json
{
  "success": true,
  "message": "Achievements retrieved successfully.",
  "data": [
    {
      "id": "achievement-uuid",
      "name": "First Challenge Completed",
      "description": "Complete your first lab challenge.",
      "unlockedAt": "2026-12-17T10:30:00Z"
    }
  ]
}
```

## 10.4 Get Leaderboard

```http
GET /api/v1/leaderboard
```

**Authorization:** Authenticated

**Query Parameters:**

```text
page
pageSize
```

### Response — 200 OK

```json
{
  "success": true,
  "message": "Leaderboard retrieved successfully.",
  "data": {
    "items": [
      {
        "rank": 1,
        "displayName": "CyberLearner",
        "totalPoints": 1200
      },
      {
        "rank": 2,
        "displayName": "SecurityStudent",
        "totalPoints": 950
      }
    ],
    "pagination": {
      "page": 1,
      "pageSize": 10,
      "totalItems": 2,
      "totalPages": 1
    }
  }
}
```

**Business Rules:**

- Only users who allow leaderboard participation are visible.
- Personal account information must not be exposed.
- Ranking and point totals are calculated server-side.
- Users cannot directly modify leaderboard records.

---

# 11. Administration Module

Administrative endpoints must be protected using role-specific authorization policies.

## 11.1 Content Administration

**Base Route:**

```http
/api/v1/admin/content
```

### Category Management

| Method | Endpoint | Description |
|---|---|---|
| POST | `/categories` | Create category |
| PUT | `/categories/{id}` | Replace category |
| DELETE | `/categories/{id}` | Delete category |

#### Create Category

```http
POST /api/v1/admin/content/categories
```

**Authorization:** Content Administrator

Request:

```json
{
  "name": "Injection",
  "description": "Injection vulnerabilities.",
  "displayOrder": 1
}
```

Response — 201 Created:

```json
{
  "success": true,
  "message": "Category created successfully.",
  "data": {
    "id": "category-uuid",
    "name": "Injection",
    "description": "Injection vulnerabilities.",
    "displayOrder": 1
  }
}
```

#### Update Category

```http
PUT /api/v1/admin/content/categories/{id}
```

Request:

```json
{
  "name": "Injection",
  "description": "Updated category description.",
  "displayOrder": 1
}
```

Response — 200 OK:

```json
{
  "success": true,
  "message": "Category updated successfully.",
  "data": {
    "id": "category-uuid",
    "name": "Injection",
    "description": "Updated category description.",
    "displayOrder": 1
  }
}
```

#### Delete Category

```http
DELETE /api/v1/admin/content/categories/{id}
```

Response — 200 OK:

```json
{
  "success": true,
  "message": "Category deleted successfully.",
  "data": {
    "id": "category-uuid"
  }
}
```

Deletion must be rejected when it would violate content dependencies or historical records.

### Lesson Management

| Method | Endpoint | Description |
|---|---|---|
| POST | `/lessons` | Create lesson |
| PUT | `/lessons/{id}` | Replace lesson |
| DELETE | `/lessons/{id}` | Delete lesson |

#### Create Lesson

```http
POST /api/v1/admin/content/lessons
```

Request:

```json
{
  "categoryId": "category-uuid",
  "title": "SQL Injection Fundamentals",
  "description": "Introduction to SQL Injection.",
  "content": "Lesson content...",
  "estimatedDuration": 20,
  "displayOrder": 1
}
```

Response — 201 Created:

```json
{
  "success": true,
  "message": "Lesson created successfully.",
  "data": {
    "id": "lesson-uuid",
    "categoryId": "category-uuid",
    "title": "SQL Injection Fundamentals",
    "displayOrder": 1
  }
}
```

#### Update Lesson

```http
PUT /api/v1/admin/content/lessons/{id}
```

Request:

```json
{
  "categoryId": "category-uuid",
  "title": "SQL Injection Fundamentals",
  "description": "Updated description.",
  "content": "Updated lesson content...",
  "estimatedDuration": 25,
  "displayOrder": 1
}
```

Response — 200 OK:

```json
{
  "success": true,
  "message": "Lesson updated successfully.",
  "data": {
    "id": "lesson-uuid",
    "title": "SQL Injection Fundamentals"
  }
}
```

#### Delete Lesson

```http
DELETE /api/v1/admin/content/lessons/{id}
```

Response — 200 OK:

```json
{
  "success": true,
  "message": "Lesson deleted successfully.",
  "data": {
    "id": "lesson-uuid"
  }
}
```

### Lab Task Content Management

| Method | Endpoint | Description |
|---|---|---|
| POST | `/lab-tasks` | Create lab task |
| PUT | `/lab-tasks/{id}` | Replace lab task |
| DELETE | `/lab-tasks/{id}` | Delete lab task |

**Authorization:** Content Administrator

These operations manage educational descriptions, learning objectives, and task metadata. Container configuration remains under Operations Administration.

#### Create Lab Task

```http
POST /api/v1/admin/content/lab-tasks
```

Request:

```json
{
  "categoryId": "category-uuid",
  "title": "SQL Injection Challenge",
  "description": "Identify the injection vulnerability.",
  "difficulty": "Easy",
  "availableRoles": [
    "RedTeam",
    "BlueTeam",
    "Developer"
  ],
  "estimatedDuration": 30
}
```

Response — 201 Created:

```json
{
  "success": true,
  "message": "Lab task created successfully.",
  "data": {
    "id": "task-uuid",
    "title": "SQL Injection Challenge",
    "categoryId": "category-uuid"
  }
}
```

---

## 11.2 Operations Administration

**Base Route:**

```http
/api/v1/admin/operations
```

### Get All Lab Sessions

```http
GET /api/v1/admin/operations/lab-sessions
```

**Authorization:** Operations Administrator

Query Parameters:

```text
page
pageSize
status
userId
sortOrder
```

Response — 200 OK:

```json
{
  "success": true,
  "message": "Lab sessions retrieved successfully.",
  "data": {
    "items": [
      {
        "id": "session-uuid",
        "userId": "user-uuid",
        "labTaskId": "task-uuid",
        "status": "Active",
        "startedAt": "2026-12-17T10:00:00Z",
        "expiresAt": "2026-12-17T11:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "pageSize": 10,
      "totalItems": 1,
      "totalPages": 1
    }
  }
}
```

### Get Lab Settings

```http
GET /api/v1/admin/operations/lab-settings
```

**Authorization:** Operations Administrator

Response — 200 OK:

```json
{
  "success": true,
  "message": "Lab settings retrieved successfully.",
  "data": {
    "defaultSessionDurationMinutes": 60,
    "maxSessionDurationMinutes": 120,
    "maxConcurrentSessions": 2
  }
}
```

### Update Lab Settings

```http
PATCH /api/v1/admin/operations/lab-settings
```

**Authorization:** Operations Administrator

Request:

```json
{
  "defaultSessionDurationMinutes": 60,
  "maxSessionDurationMinutes": 120,
  "maxConcurrentSessions": 2
}
```

Response — 200 OK:

```json
{
  "success": true,
  "message": "Lab settings updated successfully.",
  "data": {
    "defaultSessionDurationMinutes": 60,
    "maxSessionDurationMinutes": 120,
    "maxConcurrentSessions": 2
  }
}
```

---

# 12. Error Handling

The API must use centralized exception handling and consistent error responses.

## 12.1 Resource Not Found

HTTP Status: `404 Not Found`

```json
{
  "success": false,
  "message": "The requested resource was not found.",
  "data": null
}
```

## 12.2 Unauthorized

HTTP Status: `401 Unauthorized`

```json
{
  "success": false,
  "message": "Authentication is required.",
  "data": null
}
```

## 12.3 Forbidden

HTTP Status: `403 Forbidden`

```json
{
  "success": false,
  "message": "You do not have permission to perform this operation.",
  "data": null
}
```

## 12.4 Resource Conflict

HTTP Status: `409 Conflict`

```json
{
  "success": false,
  "message": "The requested operation conflicts with the current resource state.",
  "data": null
}
```

## 12.5 Internal Server Error

HTTP Status: `500 Internal Server Error`

```json
{
  "success": false,
  "message": "An unexpected error occurred.",
  "data": null
}
```

Detailed exception information must only be written to internal logs, never returned to the client.

---

# 13. Security Requirements

## 13.1 Authentication

- JWT-based authentication.
- Secure HttpOnly cookies.
- Refresh token rotation.
- Password hashing using Argon2id.
- CSRF protection for cookie-authenticated requests.

## 13.2 Authorization

- Role-Based Access Control.
- Resource ownership validation.
- Administrative authorization policies.
- No trust in frontend authorization decisions.

## 13.3 Rate Limiting

Apply rate limits to sensitive endpoints, particularly:

- Registration.
- Login.
- Refresh Token.
- Lab Session Creation.
- Verification Requests.

The initial limits must be configurable and adjusted based on testing.

## 13.4 Lab Security

- Lab environments must be isolated.
- The public API must not directly expose Docker management operations.
- Lab provisioning and termination must be delegated to Lab Service.
- Lab access must pass through the authorized access mechanism.
- Users must not access other users' lab environments.

## 13.5 Verification Security

- Never trust frontend-submitted verification results.
- Collect evidence from trusted server-side sources.
- Keep verification results immutable.
- Prevent duplicate point awards.
- Do not expose internal verification rules or expected answers.

---

# 14. DTO and Application Layer Guidelines

## 14.1 DTO Separation

Database Entities must never be returned directly from API endpoints.

The API must use dedicated DTOs for incoming requests and outgoing responses.

Example:

```text
User Entity
    |
    v
Application Logic
    |
    v
UserResponseDto
    |
    v
API Response
```

For incoming requests:

```text
HTTP Request
    |
    v
RegisterRequestDto
    |
    v
Application Logic
    |
    v
User Entity
    |
    v
Database
```

## 14.2 DTO Naming Convention

Recommended naming:

```text
RegisterRequestDto
LoginRequestDto
UserResponseDto

CreateCategoryRequestDto
UpdateCategoryRequestDto
CategoryResponseDto

CreateLabSessionRequestDto
LabSessionResponseDto

VerificationResponseDto

UserProgressResponseDto
LeaderboardResponseDto
```

## 14.3 Request and Response Contracts

The initial implementation must maintain DTO separation from database entities.

A stricter separation between API contracts and Application Layer models is not mandatory at this stage.

This separation can be introduced when required by:

- Multiple API consumers.
- Different application interfaces.
- Independent versioning requirements.
- Increased mapping complexity.
- A need for stronger module boundaries.

The implementation should avoid unnecessary abstraction in the MVP.

---

# 15. OpenAPI and Swagger Documentation

OpenAPI must be used as the API description standard, with Swagger UI providing an interactive interface.

## 15.1 Required Swagger Features

- All API endpoints documented.
- HTTP methods and routes.
- Request DTO schemas.
- Response DTO schemas.
- HTTP status codes.
- Authentication requirements.
- Role authorization descriptions.
- Example JSON requests.
- Example JSON responses.
- API version information.

## 15.2 Authentication in Swagger

Swagger must support authenticated API testing through the configured authentication mechanism.

For cookie-based authentication, the browser must be able to preserve and send the appropriate cookies, while CSRF protection must remain enforced.

## 15.3 API Versioning

The initial version is:

```text
/api/v1
```

Future breaking changes should use a new API version.

---

# 16. MVP Endpoint Inventory

This table is the consolidated endpoint reference.

| # | Method | Endpoint | Module |
|---:|---|---|---|
| 1 | POST | `/auth/register` | Identity |
| 2 | POST | `/auth/login` | Identity |
| 3 | POST | `/auth/refresh` | Identity |
| 4 | POST | `/auth/logout` | Identity |
| 5 | GET | `/users/me` | Identity |
| 6 | PATCH | `/users/me` | Identity |
| 7 | GET | `/categories` | Learning |
| 8 | GET | `/categories/{categoryId}` | Learning |
| 9 | GET | `/categories/{categoryId}/lessons` | Learning |
| 10 | GET | `/lessons/{lessonId}` | Learning |
| 11 | GET | `/lessons/{lessonId}/scenes` | Learning |
| 12 | GET | `/lessons/{lessonId}/resources` | Learning |
| 13 | GET | `/lab-tasks` | Labs |
| 14 | GET | `/lab-tasks/{taskId}` | Labs |
| 15 | POST | `/lab-sessions` | Labs |
| 16 | GET | `/lab-sessions` | Labs |
| 17 | GET | `/lab-sessions/{sessionId}` | Labs |
| 18 | DELETE | `/lab-sessions/{sessionId}` | Labs |
| 19 | POST | `/lab-sessions/{sessionId}/verification` | Assessment |
| 20 | GET | `/lab-sessions/{sessionId}/verification-results` | Assessment |
| 21 | GET | `/users/me/progress` | Progress |
| 22 | GET | `/users/me/progress/categories/{categoryId}` | Progress |
| 23 | GET | `/users/me/points` | Gamification |
| 24 | GET | `/users/me/point-transactions` | Gamification |
| 25 | GET | `/users/me/achievements` | Gamification |
| 26 | GET | `/leaderboard` | Gamification |
| 27 | POST | `/admin/content/categories` | Administration |
| 28 | PUT | `/admin/content/categories/{id}` | Administration |
| 29 | DELETE | `/admin/content/categories/{id}` | Administration |
| 30 | POST | `/admin/content/lessons` | Administration |
| 31 | PUT | `/admin/content/lessons/{id}` | Administration |
| 32 | DELETE | `/admin/content/lessons/{id}` | Administration |
| 33 | POST | `/admin/content/lab-tasks` | Administration |
| 34 | PUT | `/admin/content/lab-tasks/{id}` | Administration |
| 35 | DELETE | `/admin/content/lab-tasks/{id}` | Administration |
| 36 | GET | `/admin/operations/lab-sessions` | Administration |
| 37 | GET | `/admin/operations/lab-settings` | Administration |
| 38 | PATCH | `/admin/operations/lab-settings` | Administration |

**Total: 38 MVP Endpoints.**

This inventory represents the initial implementation scope. It excludes optional and advanced functionality that can be introduced in later versions.

---

# 17. Final Design Decisions

The following decisions are considered approved for the MVP:

| Decision | Status |
|---|---|
| RESTful API | Approved |
| API Versioning | Approved |
| JSON Response Format | Approved |
| `success / message / data` | Approved |
| Correct HTTP Methods | Approved |
| DTOs separate from Entities | Approved |
| Additional Request/Response abstraction | Deferred until needed |
| OpenAPI Specification | Approved |
| Swagger UI | Approved |
| JWT Authentication | Approved |
| Secure Refresh Token Cookies | Approved |
| Role-Based Authorization | Approved |
| Server-Side Lab Verification | Approved |
| Pagination | Approved |
| Idempotency for sensitive operations | Approved |
| MVP-first implementation | Approved |

## Conclusion

This specification establishes the initial API contract for Cyber Diaries.

The implementation must prioritize correctness, consistency, security, and simplicity.

The API should remain aligned with the project's Clean Architecture and Modular Monolith design, while avoiding unnecessary abstractions and infrastructure complexity during MVP development.

**Document Status: Approved — Initial MVP API Specification.**