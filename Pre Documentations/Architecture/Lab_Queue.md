# Cybersecurity Learning Platform
## PostgreSQL Job Queue, Lab & Session Architecture

> **Architecture Design Document**  
> **Scope:** Asynchronous lab provisioning, session lifecycle, worker orchestration, verification, and result reporting.  
> **Technology baseline:** ASP.NET Core · .NET Worker Services · PostgreSQL · Docker Engine · SignalR  
> **Messaging decision:** No external Message Broker (RabbitMQ/Kafka). PostgreSQL is used as a persistent job queue.

---

## 1. Executive Summary

The platform provides isolated, interactive cybersecurity labs. A learner starts a lab, interacts with its environment, submits an answer or flag, and receives a result report.

Starting or stopping a lab is not a short HTTP operation. It may require creating a Docker network, provisioning containers, applying resource limits, waiting for health checks, and cleaning up resources. The API should not keep an HTTP request open while these operations run.

The selected design uses a **PostgreSQL-backed Job Queue**:

1. The API validates the request and creates a lab session.
2. In the same database transaction, it inserts a job into `LabJobs`.
3. The API immediately returns `202 Accepted` with the session identifier.
4. A .NET Worker Service claims the job from PostgreSQL.
5. The worker performs the infrastructure operation through a controlled Docker-management boundary.
6. The worker updates the job and session state.
7. The frontend receives progress through SignalR or reads the session status through the API.

This provides asynchronous processing without introducing and operating a separate message-broker service.

### 1.1 Architecture decisions

| Concern | Decision |
|---|---|
| Job persistence | PostgreSQL `LabJobs` table |
| Job execution | .NET Worker Services |
| Job claiming | Transactional row locking with `FOR UPDATE SKIP LOCKED` |
| Retry and recovery | Attempts, retry schedule, leases, and recovery |
| Lab runtime | Docker containers inside dedicated, isolated VM infrastructure |
| User access | Authenticated Lab Gateway; no public container ports |
| Session state | PostgreSQL `LabSessions` table |
| User progress | SignalR notifications and/or API polling |
| Result verification | Server-side, out-of-band validation |
| Audit history | Separate append-only event table |

### 1.2 What this design is—and is not

- A **job queue** stores work that should be performed later.
- A **worker** claims and performs that work.
- A **message broker** such as RabbitMQ is a dedicated messaging system that manages message delivery, routing, acknowledgements, and other messaging capabilities.
- A PostgreSQL job queue implements the job-management behavior required by this project using database tables and transactions. It is not a full replacement for every advanced broker feature.

---

## 2. Problem Definition

Consider a learner clicking **Start Lab**.

The platform may need to:

- Validate the lab definition and the learner's permissions.
- Create a lab session.
- Allocate a per-session network.
- Create one or more containers.
- Apply CPU, memory, PID, filesystem, and network restrictions.
- Start the containers.
- Wait for readiness and health checks.
- Register the session endpoint with the gateway.
- Set authoritative start and expiry timestamps.
- Notify the frontend that the lab is ready.

Performing all of these operations inside the HTTP request can lead to long-running requests, HTTP timeouts, poor API responsiveness under concurrency, and difficult recovery after partial failure.

The API should **accept and persist the requested operation**, while workers perform the long-running work asynchronously.

---

## 3. Core Concepts

### 3.1 Message Queue (MQ)

A Message Queue is a mechanism for holding messages until a consumer can process them. A message usually describes work or communicates an event.

Typical flow:

1. A **Producer** creates a message.
2. The message is placed in a queue.
3. A **Consumer** receives or claims the message.
4. The consumer performs the work.
5. The message is acknowledged or otherwise marked as completed.

In this project:

| Concept | Project component |
|---|---|
| Producer | ASP.NET Core API / application service |
| Queue | PostgreSQL `LabJobs` table |
| Consumer | .NET Worker Service |
| Work | Provision, stop, verify readiness, expire, or clean up a lab session |

### 3.2 Message Broker

A Message Broker such as RabbitMQ is a dedicated system between producers and consumers. Depending on its configuration, it can provide:

- Message buffering and persistence.
- Acknowledgements and redelivery.
- Routing through exchanges and bindings.
- Multiple queues and consumers.
- Retry and dead-letter patterns.
- Distribution across multiple consumers.

The broker transports and manages messages; the consumer performs the business operation.

### 3.3 PostgreSQL Job Queue

A PostgreSQL Job Queue stores work items in a database table. Workers periodically query for eligible jobs and claim them using transactional row locks.

It is a simpler operational choice when PostgreSQL is already part of the system and the workload does not justify a separate broker.

The application must implement the queue behavior it needs:

- Safe concurrent claiming.
- Job status transitions.
- Retry scheduling.
- Worker leases and recovery.
- Idempotent execution.
- Monitoring and operational recovery.

### 3.4 Producer, Consumer, and Worker

| Term | Meaning | Example |
|---|---|---|
| Producer | Creates work | API enqueues `StartLab` |
| Queue | Stores pending work | `LabJobs` |
| Consumer | Reads and handles work | Worker Service |
| Handler | Implements a job type | `StartLabJobHandler` |
| Acknowledgement equivalent | Marks successful completion | Job status becomes `Completed` |
| Retry | Makes work eligible again | `AvailableAt` is updated |
| Dead-letter equivalent | Holds permanently failed work | `FailedPermanently` status |

---

## 4. High-Level System Architecture

```mermaid
flowchart TB
    U[Learner Browser / Frontend]
    API[ASP.NET Core API]
    DB[(PostgreSQL)]
    JOBS[(LabJobs)]
    SESSIONS[(LabSessions)]
    AUDIT[(LabAuditEvents)]
    W[.NET Worker Services]
    ORCH[Lab Orchestrator]
    DOCKER[Controlled Docker Management Boundary]
    VM[Dedicated Isolated Lab VM]
    GW[Lab Gateway]
    LAB[Per-session Lab Containers]
    HUB[SignalR Hub]

    U -->|HTTPS: Start / Stop / Submit| API
    API -->|Transaction| DB
    DB --- JOBS
    DB --- SESSIONS
    DB --- AUDIT
    W -->|Claim jobs / update state| DB
    W --> ORCH
    ORCH --> DOCKER
    DOCKER --> VM
    VM --> LAB
    U <-->|Authenticated lab traffic| GW
    GW -->|Authorized session route| LAB
    API --> HUB
    HUB -->|Progress notifications| U
```

### 4.1 Main components

#### Frontend

Responsibilities:

- Display available labs and requirements.
- Request lab start and stop.
- Display provisioning progress.
- Connect to the assigned lab through the gateway.
- Submit answers or flags.
- Display score, attempts, elapsed time, and completion status.

The frontend must not decide whether a lab is actually running or whether an answer is correct. Those decisions are authoritative on the server.

#### ASP.NET Core API

Responsibilities:

- Authentication and authorization.
- Validate lab and session requests.
- Create and update session records.
- Enqueue jobs transactionally.
- Expose session status and result endpoints.
- Validate submitted answers.
- Publish user-facing progress notifications.

The API should not perform long-running container provisioning inside the HTTP request.

#### PostgreSQL

PostgreSQL stores durable platform state:

- Lab definitions and configuration references.
- Lab sessions and lifecycle timestamps.
- Pending and completed jobs.
- Attempts and scores.
- Audit events.
- Worker lease and retry metadata.

#### .NET Worker Services

Workers perform background operations:

- Start lab environments.
- Stop lab environments.
- Check readiness.
- Expire sessions.
- Clean up containers, networks, and temporary resources.
- Recover jobs whose workers disappeared.

Workers should use application services and dedicated handlers rather than putting all orchestration logic inside one large `BackgroundService`.

#### Docker management boundary

Workers communicate with a restricted management component that controls Docker operations. Do not expose the Docker Engine socket to lab containers, the public API, or untrusted workloads.

#### Lab Gateway

The gateway is the only supported user access path into a lab. It authenticates the user, verifies session authorization, and routes traffic to the correct lab endpoint.

---

## 5. Domain Model: Labs, Sessions, Jobs, and Attempts

These concepts must remain distinct.

### 5.1 Lab

A **Lab** is a reusable definition or template. It describes the environment to create and what the learner is expected to do.

```text
Lab
├── Id: 101
├── Slug: reflected-xss-basic
├── Title: Reflected XSS - Basic
├── Difficulty: Beginner
├── EstimatedDurationMinutes: 20
├── RuntimeProfile: web-lab-small
├── ImageReference: registry.example/labs/xss-basic:1.0
├── ResourcePolicy: restricted-web-lab
└── IsPublished: true
```

A lab definition should reference approved, versioned images and configuration. It should not contain arbitrary Docker commands supplied by the frontend.

### 5.2 Lab Session

A **Lab Session** is one learner's runtime instance of a lab.

If 20 learners start the same lab, the platform creates 20 separate sessions. Each session has its own isolated runtime resources and session-specific state.

```text
LabSession
├── Id: 500
├── LabId: 101
├── UserId: 20
├── Status: Provisioning
├── RequestedAt: 2026-11-07T10:00:00Z
├── StartedAt: null
├── ExpiresAt: null
├── EndedAt: null
├── RuntimeReference: null
└── Score: null
```

- **Lab:** reusable template.
- **Session:** one learner's execution of that template.

### 5.3 Job

A **Job** is a unit of background work.

Examples:

- `StartLab`
- `StopLab`
- `CheckLabReadiness`
- `ExpireLabSession`
- `CleanupLab`

A job is not the session itself. One session may generate multiple jobs over its lifetime.

### 5.4 Attempt

An **Attempt** records a learner's submitted answer or flag. It should include:

- Session and learner identifiers.
- Challenge or question identifier.
- Server-side submission timestamp.
- Whether the submission was correct.
- Score awarded, if applicable.
- Safe metadata required for reporting.

Do not store plaintext secrets or solution values in ordinary attempt logs.

### 5.5 Audit Event

An **Audit Event** records important platform or infrastructure actions:

- Session requested.
- Provisioning started.
- Container became ready.
- Incorrect or correct answer submitted.
- Session expired.
- Cleanup completed.
- Provisioning failed.

Keep audit history separate from the queue. A job is operational work; an audit event is historical evidence.

---

## 6. Session Lifecycle

A session needs an explicit state machine. Avoid using a single Boolean such as `IsRunning`.

### 6.1 Recommended states

| State | Meaning |
|---|---|
| `Queued` | Start request accepted; provisioning job is waiting |
| `Provisioning` | A worker is preparing the environment |
| `Starting` | Runtime resources have been created and are starting |
| `Ready` | Health checks passed; learner can access the lab |
| `Running` | Learner's lab is active |
| `Verifying` | A submission or server-side verification is in progress |
| `Completed` | Learner completed the challenge |
| `Terminating` | Stop or expiry operation is in progress |
| `Terminated` | Runtime resources have been stopped |
| `Expired` | Session duration elapsed |
| `Failed` | Infrastructure or orchestration operation failed |

`Ready` and `Running` may be represented as one state if the product does not need to distinguish "ready but not yet entered" from "actively being used."

### 6.2 Lifecycle diagram

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Provisioning
    Provisioning --> Starting
    Starting --> Ready
    Ready --> Running
    Running --> Verifying
    Verifying --> Running: Incorrect submission
    Verifying --> Completed: Correct submission
    Running --> Terminating: User stops lab
    Running --> Expired: TTL reached
    Ready --> Terminating: User stops lab
    Provisioning --> Failed: Provisioning error
    Starting --> Failed: Health check failed
    Terminating --> Terminated
    Expired --> Terminating
    Completed --> Terminating: Cleanup
    Failed --> Terminating: Cleanup
    Terminated --> [*]
```

### 6.3 State transition rules

- A session becomes `Queued` when the API successfully persists the session and its start job.
- A worker changes it to `Provisioning` when it claims the start operation.
- The session becomes `Ready` only after runtime readiness checks pass.
- `StartedAt` is set when the environment is ready for the learner, not when the API receives the request.
- The server determines expiry using its own timestamps.
- A user stop request creates a stop job; it does not mean the runtime has already stopped.
- Infrastructure failure must be distinguishable from a learner's incorrect answer.

---

## 7. PostgreSQL Data Model

The following schema is a starting point. Adapt naming, foreign keys, indexes, and data types to the final domain model.

### 7.1 `LabDefinitions`

Stores reusable lab templates.

```sql
CREATE TABLE "LabDefinitions"
(
    "Id" BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    "Slug" VARCHAR(150) NOT NULL UNIQUE,
    "Title" VARCHAR(250) NOT NULL,
    "Description" TEXT,
    "Difficulty" VARCHAR(30) NOT NULL,
    "ImageReference" VARCHAR(500) NOT NULL,
    "RuntimeProfile" VARCHAR(100) NOT NULL,
    "EstimatedDurationMinutes" INTEGER NOT NULL,
    "IsPublished" BOOLEAN NOT NULL DEFAULT FALSE,
    "CreatedAt" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "UpdatedAt" TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

`ImageReference` identifies an approved image. The client must not submit an arbitrary image name or Docker command.

### 7.2 `LabSessions`

Stores one learner's lab execution.

```sql
CREATE TABLE "LabSessions"
(
    "Id" BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    "LabId" BIGINT NOT NULL REFERENCES "LabDefinitions"("Id"),
    "UserId" UUID NOT NULL,

    "Status" VARCHAR(30) NOT NULL,
    "RequestedAt" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "StartedAt" TIMESTAMPTZ,
    "ExpiresAt" TIMESTAMPTZ,
    "EndedAt" TIMESTAMPTZ,

    "RuntimeReference" VARCHAR(200),
    "GatewayRouteId" VARCHAR(200),

    "Score" INTEGER,
    "LastErrorCode" VARCHAR(100),
    "LastErrorMessage" TEXT,

    "CreatedAt" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "UpdatedAt" TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT "CK_LabSessions_Status"
        CHECK ("Status" IN
        (
            'Queued', 'Provisioning', 'Starting', 'Ready',
            'Running', 'Verifying', 'Completed', 'Terminating',
            'Terminated', 'Expired', 'Failed'
        ))
);

CREATE INDEX "IX_LabSessions_User_Status"
    ON "LabSessions" ("UserId", "Status");

CREATE INDEX "IX_LabSessions_ExpiresAt"
    ON "LabSessions" ("ExpiresAt")
    WHERE "ExpiresAt" IS NOT NULL;
```

`RuntimeReference` should contain a safe internal reference, not a credential or secret. Avoid exposing raw container identifiers to the browser unless necessary.

### 7.3 `LabJobs`

Stores background jobs.

```sql
CREATE TABLE "LabJobs"
(
    "Id" BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    "JobType" VARCHAR(80) NOT NULL,
    "LabSessionId" BIGINT NOT NULL
        REFERENCES "LabSessions"("Id"),

    "Payload" JSONB NOT NULL DEFAULT '{}'::jsonb,
    "Status" VARCHAR(30) NOT NULL DEFAULT 'Pending',

    "Priority" INTEGER NOT NULL DEFAULT 0,
    "Attempts" INTEGER NOT NULL DEFAULT 0,
    "MaxAttempts" INTEGER NOT NULL DEFAULT 5,

    "CreatedAt" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "AvailableAt" TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    "LockedBy" VARCHAR(150),
    "LockedUntil" TIMESTAMPTZ,
    "HeartbeatAt" TIMESTAMPTZ,

    "CompletedAt" TIMESTAMPTZ,
    "LastError" TEXT,

    CONSTRAINT "CK_LabJobs_Status"
        CHECK ("Status" IN
        (
            'Pending', 'Processing', 'Completed',
            'Failed', 'FailedPermanently', 'Cancelled'
        ))
);

CREATE INDEX "IX_LabJobs_Claim"
    ON "LabJobs" ("Priority" DESC, "AvailableAt", "CreatedAt")
    WHERE "Status" = 'Pending';

CREATE INDEX "IX_LabJobs_ExpiredLease"
    ON "LabJobs" ("LockedUntil")
    WHERE "Status" = 'Processing';

CREATE INDEX "IX_LabJobs_Session"
    ON "LabJobs" ("LabSessionId", "CreatedAt");
```

Production design should also consider:

- A unique operation/idempotency key.
- A maximum payload size and strict payload schema.
- A dedicated error code separate from human-readable error details.
- Retention and archival for completed jobs.
- Whether jobs need to be cancelled or superseded.

Do not put passwords, flags, API tokens, or other secrets in `Payload`.

### 7.4 `LabAttempts`

```sql
CREATE TABLE "LabAttempts"
(
    "Id" BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    "LabSessionId" BIGINT NOT NULL
        REFERENCES "LabSessions"("Id"),
    "ChallengeId" BIGINT NOT NULL,
    "SubmittedAt" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "IsCorrect" BOOLEAN NOT NULL,
    "ScoreAwarded" INTEGER NOT NULL DEFAULT 0,
    "SubmissionFingerprint" VARCHAR(200)
);

CREATE INDEX "IX_LabAttempts_Session_SubmittedAt"
    ON "LabAttempts" ("LabSessionId", "SubmittedAt");
```

`SubmissionFingerprint` is optional and should only be used if duplicate-submission detection is required. Do not store the submitted secret in plaintext.

### 7.5 `LabAuditEvents`

```sql
CREATE TABLE "LabAuditEvents"
(
    "Id" BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    "LabSessionId" BIGINT REFERENCES "LabSessions"("Id"),
    "ActorUserId" UUID,
    "EventType" VARCHAR(100) NOT NULL,
    "OccurredAt" TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    "CorrelationId" VARCHAR(100),
    "Metadata" JSONB NOT NULL DEFAULT '{}'::jsonb
);

CREATE INDEX "IX_LabAuditEvents_Session_Time"
    ON "LabAuditEvents" ("LabSessionId", "OccurredAt");
```

Audit events should be append-only from the normal application workflow. Redact credentials, submitted secrets, and sensitive payloads.

---

## 8. Enqueuing Jobs Safely

The session record and its start job must not become inconsistent.

For example, the API must not create a session and then crash before inserting its job. Use one database transaction.

### 8.1 API flow

```text
POST /api/labs/{labId}/sessions
        |
        v
Authenticate and authorize user
        |
        v
Validate lab availability and user limits
        |
        v
BEGIN DATABASE TRANSACTION
        |
        +--> INSERT LabSessions (Status = Queued)
        |
        +--> INSERT LabJobs (JobType = StartLab)
        |
        +--> INSERT LabAuditEvents (SessionRequested)
        |
        v
COMMIT
        |
        v
Return 202 Accepted + SessionId
```

### 8.2 Example C# application service

Illustrative code using EF Core:

```csharp
public async Task<long> RequestLabStartAsync(
    long labId,
    Guid userId,
    CancellationToken cancellationToken)
{
    await using var transaction =
        await _db.Database.BeginTransactionAsync(cancellationToken);

    var lab = await _db.LabDefinitions
        .SingleOrDefaultAsync(
            x => x.Id == labId && x.IsPublished,
            cancellationToken);

    if (lab is null)
        throw new LabNotFoundException();

    var session = new LabSession
    {
        LabId = labId,
        UserId = userId,
        Status = LabSessionStatus.Queued,
        RequestedAt = DateTimeOffset.UtcNow
    };

    _db.LabSessions.Add(session);
    await _db.SaveChangesAsync(cancellationToken);

    var job = new LabJob
    {
        JobType = LabJobType.StartLab,
        LabSessionId = session.Id,
        Status = LabJobStatus.Pending,
        Payload = new Dictionary<string, object>(),
        CreatedAt = DateTimeOffset.UtcNow,
        AvailableAt = DateTimeOffset.UtcNow,
        MaxAttempts = 5
    };

    _db.LabJobs.Add(job);

    _db.LabAuditEvents.Add(new LabAuditEvent
    {
        LabSessionId = session.Id,
        ActorUserId = userId,
        EventType = "SessionRequested",
        OccurredAt = DateTimeOffset.UtcNow
    });

    await _db.SaveChangesAsync(cancellationToken);
    await transaction.CommitAsync(cancellationToken);

    return session.Id;
}
```

This is illustrative. Production code should use strongly typed enums/value conversions, validated payload contracts, structured logging, and explicit domain transition methods.

### 8.3 API response

```http
HTTP/1.1 202 Accepted
Location: /api/labs/sessions/500
Content-Type: application/json
```

```json
{
  "sessionId": 500,
  "status": "Queued",
  "statusUrl": "/api/labs/sessions/500"
}
```

`202 Accepted` means the request was accepted for processing. It does not mean the lab is already running.

---

## 9. Claiming Jobs Concurrently

Multiple workers may poll the same table. They must not execute the same job concurrently.

Use PostgreSQL row-level locking with `FOR UPDATE SKIP LOCKED`.

### 9.1 Atomic claim pattern

A robust pattern claims a job and marks it as processing in one short transaction:

```sql
BEGIN;

WITH next_job AS
(
    SELECT "Id"
    FROM "LabJobs"
    WHERE "Status" = 'Pending'
      AND "AvailableAt" <= NOW()
    ORDER BY "Priority" DESC, "CreatedAt"
    FOR UPDATE SKIP LOCKED
    LIMIT 1
)
UPDATE "LabJobs" AS job
SET
    "Status" = 'Processing',
    "LockedBy" = @worker_id,
    "LockedUntil" = NOW() + INTERVAL '60 seconds',
    "HeartbeatAt" = NOW(),
    "Attempts" = job."Attempts" + 1
FROM next_job
WHERE job."Id" = next_job."Id"
RETURNING job.*;

COMMIT;
```

Important points:

- The row lock is held only while the claim transaction runs.
- The worker commits the claim before performing the long-running Docker operation.
- `LockedUntil` is a lease, not a database transaction held open for the entire job.
- The worker must renew the lease while it is still working.
- A worker may update or complete a job only if it still owns the lease, for example by matching `LockedBy`.

### 9.2 Why `SKIP LOCKED` matters

Suppose Worker A has locked Job 101. Worker B executes the same claim query.

Without `SKIP LOCKED`, Worker B may wait for Worker A's transaction. With `SKIP LOCKED`, Worker B skips Job 101 and can claim another available job.

This supports concurrent workers without requiring an in-memory lock shared between processes.

---

## 10. Worker Service Design in .NET

Prefer a small polling loop and separate job handlers.

### 10.1 Suggested solution structure

```text
src/
├── Platform.Api/
│   ├── Controllers/
│   ├── Hubs/
│   └── Program.cs
│
├── Platform.Application/
│   ├── Labs/
│   │   ├── StartLab/
│   │   ├── StopLab/
│   │   └── SubmitAttempt/
│   ├── Jobs/
│   │   ├── IJobQueue.cs
│   │   ├── IJobHandler.cs
│   │   └── JobDispatcher.cs
│   └── Sessions/
│
├── Platform.Domain/
│   ├── Entities/
│   ├── Enums/
│   └── Events/
│
├── Platform.Infrastructure/
│   ├── Persistence/
│   ├── JobQueue/
│   ├── Docker/
│   └── Security/
│
└── Platform.Worker/
    ├── Background/
    │   ├── JobPollingService.cs
    │   ├── LeaseRecoveryService.cs
    │   ├── SessionExpiryService.cs
    │   └── RuntimeReconciliationService.cs
    ├── Handlers/
    │   ├── StartLabJobHandler.cs
    │   ├── StopLabJobHandler.cs
    │   └── CleanupLabJobHandler.cs
    └── Program.cs
```

The names are illustrative; organize the final solution according to the project's architecture.

### 10.2 Job handler contract

```csharp
public interface IJobHandler
{
    string JobType { get; }

    Task HandleAsync(
        LabJob job,
        CancellationToken cancellationToken);
}
```

A dedicated handler keeps each operation focused.

```csharp
public sealed class StartLabJobHandler : IJobHandler
{
    private readonly ILabOrchestrator _orchestrator;

    public string JobType => "StartLab";

    public StartLabJobHandler(ILabOrchestrator orchestrator)
    {
        _orchestrator = orchestrator;
    }

    public async Task HandleAsync(
        LabJob job,
        CancellationToken cancellationToken)
    {
        await _orchestrator.StartAsync(
            job.LabSessionId,
            cancellationToken);
    }
}
```

### 10.3 Polling service concept

```csharp
public sealed class JobPollingService : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly ILogger<JobPollingService> _logger;

    public JobPollingService(
        IServiceScopeFactory scopeFactory,
        ILogger<JobPollingService> logger)
    {
        _scopeFactory = scopeFactory;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(
        CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                using var scope = _scopeFactory.CreateScope();

                var processor = scope.ServiceProvider
                    .GetRequiredService<IJobProcessor>();

                var processed = await processor.ProcessOneAsync(
                    stoppingToken);

                if (!processed)
                {
                    await Task.Delay(
                        TimeSpan.FromMilliseconds(500),
                        stoppingToken);
                }
            }
            catch (OperationCanceledException)
                when (stoppingToken.IsCancellationRequested)
            {
                break;
            }
            catch (Exception exception)
            {
                _logger.LogError(
                    exception,
                    "An error occurred while polling jobs.");

                await Task.Delay(
                    TimeSpan.FromSeconds(2),
                    stoppingToken);
            }
        }
    }
}
```

This demonstrates the polling loop only. `IJobProcessor` must perform the atomic claim, dispatch, lease renewal, and completion/failure updates. Do not implement claiming as a separate unprotected `SELECT` followed by an `UPDATE`.

### 10.4 Worker execution sequence

```text
Polling Service
    |
    v
Claim one eligible job transactionally
    |
    v
Resolve handler by JobType
    |
    v
Validate session and operation
    |
    v
Execute handler outside the claim transaction
    |
    +---- Success ----> Mark job Completed
    |                   Update session state
    |                   Write audit event
    |
    +---- Transient failure
    |                   Schedule retry
    |
    +---- Permanent failure
                        Mark FailedPermanently
                        Update session state
                        Write audit event
```

---

## 11. Retry, Lease, and Crash Recovery

A database-backed queue must handle workers that crash, lose connectivity, or become unresponsive.

### 11.1 Retry policy

Use bounded retries with exponential backoff and jitter.

Example starting policy:

| Attempt | Example delay |
|---:|---:|
| 1 | 2 seconds |
| 2 | 5 seconds |
| 3 | 15 seconds |
| 4 | 30 seconds |
| 5 | 60 seconds |

Tune these values based on the operation and infrastructure.

Do not retry permanent errors such as an invalid lab definition or unsupported runtime profile without first correcting the underlying configuration.

### 11.2 Lease renewal

A worker claims a job for a limited period, for example 60 seconds. If the job is still running, it periodically renews the lease.

```sql
UPDATE "LabJobs"
SET
    "LockedUntil" = NOW() + INTERVAL '60 seconds',
    "HeartbeatAt" = NOW()
WHERE "Id" = @job_id
  AND "Status" = 'Processing'
  AND "LockedBy" = @worker_id;
```

If zero rows are updated, the worker may have lost ownership and must not continue making uncoordinated state changes.

### 11.3 Recover expired leases

A recovery process finds jobs whose lease expired:

```sql
UPDATE "LabJobs"
SET
    "Status" = CASE
        WHEN "Attempts" >= "MaxAttempts"
            THEN 'FailedPermanently'
        ELSE 'Pending'
    END,
    "LockedBy" = NULL,
    "LockedUntil" = NULL,
    "AvailableAt" = NOW(),
    "LastError" = COALESCE(
        "LastError",
        'Worker lease expired.'
    )
WHERE "Status" = 'Processing'
  AND "LockedUntil" < NOW();
```

Production recovery should also update the related session appropriately and write an audit event. Coordinate those changes transactionally where possible.

### 11.4 Idempotency

A job can run more than once. This is a normal possibility in failure-prone distributed processing.

For example, a worker may create a container and crash before recording success. A retry must detect whether the intended resource already exists.

Use deterministic resource identity:

```text
platform-session-500
platform-network-session-500
```

Before creating a resource, the orchestrator checks whether it already exists and whether it belongs to the expected session.

Also use:

- A unique operation key.
- Ownership labels on Docker resources.
- Conditional database updates.
- Safe cleanup operations that can be repeated.
- A session version or operation generation to reject stale jobs.

Do not assume that a job is executed exactly once.

---

## 12. Lab Provisioning and Docker Orchestration

### 12.1 Start Lab sequence

```mermaid
sequenceDiagram
    actor Learner
    participant UI as Frontend
    participant API as ASP.NET Core API
    participant DB as PostgreSQL
    participant Worker as Worker Service
    participant Orch as Lab Orchestrator
    participant Docker as Docker Management
    participant Gateway as Lab Gateway

    Learner->>UI: Click Start Lab
    UI->>API: POST /labs/{id}/sessions
    API->>DB: Insert Session + StartLab Job
    DB-->>API: Commit
    API-->>UI: 202 Accepted + SessionId

    Worker->>DB: Claim StartLab Job
    DB-->>Worker: Claimed Job
    Worker->>DB: Session = Provisioning
    Worker->>Orch: Start session
    Orch->>Docker: Create network and containers
    Docker-->>Orch: Runtime resources created
    Orch->>Docker: Start containers
    Docker-->>Orch: Runtime started
    Orch->>Docker: Run health checks
    Docker-->>Orch: Ready
    Orch->>Gateway: Register authorized route
    Orch-->>Worker: Provisioning succeeded
    Worker->>DB: Session = Ready/Running; Job = Completed
    API-->>UI: SignalR status update or polling response
    UI-->>Learner: Lab is ready
```

### 12.2 Provisioning responsibilities

The orchestrator should:

1. Load the approved lab definition and runtime profile.
2. Validate that the image is approved and available.
3. Allocate a unique session resource namespace.
4. Create a dedicated network for the session.
5. Create containers with the required restrictions.
6. Start the runtime.
7. Wait for readiness using bounded timeouts.
8. Register the route with the gateway.
9. Persist runtime references and timestamps.
10. Report success or a classified failure.

### 12.3 Container isolation

Treat every vulnerable lab as potentially compromised.

The lab runtime should be placed inside dedicated VM infrastructure, separate from the control plane and database.

Apply defense in depth:

- Dedicated, disposable lab VM(s), ideally separate from API/database hosts.
- Default-deny network egress at the VM or hypervisor firewall.
- No route from lab networks to control-plane services or database networks.
- Per-session network isolation; no unintended inter-session connectivity.
- Restrict access to host, metadata, link-local, and private management endpoints.
- Drop unnecessary Linux capabilities.
- Enable `no-new-privileges`.
- Use non-root users and user namespaces where supported.
- Use read-only root filesystems where practical.
- Use bounded `tmpfs` for temporary writable paths.
- Apply CPU, memory, PID, and storage limits.
- Use a hardened, patched host OS.
- Prefer a stronger isolation runtime such as gVisor or Kata Containers when compatible with lab requirements.

A Docker `--internal` network is useful but is not a complete security boundary by itself. Enforce egress restrictions at the host or hypervisor layer as well.

### 12.4 Docker Engine access

The Docker Engine API/socket is highly privileged.

- Never mount `/var/run/docker.sock` into a vulnerable lab container.
- Do not expose the Docker API publicly.
- Do not give the general-purpose API container unrestricted Docker access.
- Keep Docker management on a restricted worker/agent boundary.
- If workers manage remote Docker hosts, use authenticated, encrypted communication and a narrow allowlisted management API.
- Prefer rootless Docker where compatible; use user namespace remapping and other hardening controls as appropriate.

No single setting guarantees that a container cannot escape. The dedicated VM boundary and host-level controls are essential.

---

## 13. Lab Gateway and User Access

The browser must not connect directly to arbitrary Docker container ports.

```text
Learner Browser
      |
      | HTTPS / WSS
      v
Public Reverse Proxy
      |
      v
Authenticated Lab Gateway
      |
      | Resolve authorized SessionId
      v
Per-session Runtime Endpoint
      |
      v
Lab Container
```

The gateway should:

- Authenticate the user.
- Verify that the session belongs to that user or an authorized group.
- Check that the session is in an accessible state.
- Resolve the runtime endpoint from trusted server-side data.
- Enforce session expiry and access revocation.
- Apply connection limits and rate limits.
- Validate WebSocket upgrade requests where WebSockets are used.
- Prevent arbitrary host-header or URL-based routing.
- Avoid exposing raw Docker, SSH, or management interfaces.

For terminal-based labs, provide a controlled browser terminal over WebSocket. Do not expose Docker or host SSH access to the learner.

---

## 14. Session Duration, TTL, and Cleanup

The server—not the browser—must be authoritative for session time.

### 14.1 Timestamps

Recommended fields:

- `RequestedAt`: when the API accepted the request.
- `StartedAt`: when the environment became ready for the learner.
- `ExpiresAt`: server-calculated expiry time.
- `EndedAt`: when the session actually ended.

Example:

```text
RequestedAt = 10:00:00
StartedAt   = 10:00:18
ExpiresAt   = 10:30:18
EndedAt     = 10:24:42
```

The 30-minute lab duration starts when the lab becomes ready, not while infrastructure is still provisioning.

If pause/resume is supported, track accumulated active time explicitly. Otherwise, use wall-clock duration and document that behavior.

### 14.2 Expiry workflow

A background expiry service periodically queries for active sessions whose `ExpiresAt` has passed.

It should enqueue a termination or cleanup job rather than performing every cleanup operation inside the scanning loop.

```sql
SELECT "Id"
FROM "LabSessions"
WHERE "Status" IN ('Ready', 'Running')
  AND "ExpiresAt" <= NOW();
```

The expiry scan must avoid duplicate termination jobs. Use a transaction, a conditional state transition, and an idempotency key.

### 14.3 Cleanup operations

Cleanup may need to:

- Stop the container.
- Remove the container.
- Remove the per-session network.
- Remove session-specific volumes and temporary files.
- Revoke the gateway route.
- Remove temporary credentials or mounted secrets.
- Release allocated resources.
- Record the final session state and audit event.

Cleanup must be idempotent: running it twice should be safe.

Do not blindly delete shared image caches or resources used by other sessions. Use ownership labels and session-scoped resource references.

### 14.4 Reconciliation

In addition to normal jobs, run a reconciliation process that compares database state with actual runtime resources.

Examples:

- Session says `Running`, but its container is missing.
- Container exists, but the session record is expired.
- A network remains after its session was terminated.
- A worker crashed after provisioning but before persisting the final state.

Reconciliation should report and safely repair known inconsistencies. It should not make destructive guesses when ownership is uncertain.

---

## 15. Answer Verification and Result Reporting

The lab environment must not be trusted to determine the learner's score.

### 15.1 Out-of-band verification

1. The learner performs the exercise in the lab.
2. The learner submits an answer or flag through the platform API.
3. The API validates that the session belongs to the learner and is eligible for submission.
4. The server verifies the answer using a protected server-side value, hash, or HMAC-based mechanism.
5. The platform records the attempt and score.
6. The API updates the session if the challenge is complete.
7. The frontend receives the result.

### 15.2 Dynamic flags

For per-session flags:

- Generate a unique value for each session.
- Store a protected verifier (for example, a cryptographic hash or keyed HMAC) in the platform's trusted data store.
- Avoid logging the plaintext flag.
- Do not expose the expected flag in frontend assets or API responses.
- Do not rely on a static environment variable that every process inside the target container can inspect if the challenge is intended to resist that discovery.
- Choose a delivery mechanism appropriate to the challenge design, such as a restricted file or a purpose-built verification side channel.

The challenge design must account for what the learner is intentionally allowed to discover. A flag placed inside a vulnerable target may be discoverable by design; the important point is not to expose unrelated platform secrets or control-plane credentials.

### 15.3 Attempt recording

Record:

- Session ID.
- Challenge ID.
- Server timestamp.
- Correct or incorrect outcome.
- Score awarded.
- Attempt count.
- Safe correlation metadata.

Do not trust client-supplied timestamps, scores, or completion status.

### 15.4 Result response

```json
{
  "sessionId": 500,
  "status": "Completed",
  "score": 100,
  "attempts": 3,
  "startedAt": "2026-11-07T10:00:18Z",
  "endedAt": "2026-11-07T10:18:42Z",
  "durationSeconds": 1104,
  "completed": true
}
```

The exact response should follow the platform's API conventions and authorization rules.

---

## 16. API Design

Possible endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/labs` | List published labs |
| `GET` | `/api/labs/{labId}` | Get lab details |
| `POST` | `/api/labs/{labId}/sessions` | Request a new session |
| `GET` | `/api/labs/sessions/{sessionId}` | Get session state |
| `POST` | `/api/labs/sessions/{sessionId}/stop` | Request session termination |
| `POST` | `/api/labs/sessions/{sessionId}/attempts` | Submit an answer or flag |
| `GET` | `/api/labs/sessions/{sessionId}/result` | Get authorized result details |

### 16.1 Start request

```http
POST /api/labs/101/sessions
Authorization: Bearer <access-token>
```

Response:

```json
{
  "sessionId": 500,
  "status": "Queued"
}
```

### 16.2 Session status request

```http
GET /api/labs/sessions/500
Authorization: Bearer <access-token>
```

Response while provisioning:

```json
{
  "sessionId": 500,
  "status": "Provisioning",
  "progress": {
    "stage": "StartingContainer",
    "message": "Preparing your lab environment"
  }
}
```

Progress messages must be based on server-side state. Do not expose internal hostnames, container secrets, infrastructure credentials, or sensitive error details.

---

## 17. Frontend Progress Updates: Polling and SignalR

Two practical options are available.

### 17.1 API polling

The frontend periodically calls:

```http
GET /api/labs/sessions/500
```

Advantages:

- Simple to implement.
- No additional messaging infrastructure.
- Easy to recover after a browser refresh.

Disadvantages:

- Repeated HTTP requests.
- Updates are not instantaneous.
- Polling intervals need tuning.

For an initial implementation, polling every few seconds during provisioning may be sufficient.

### 17.2 SignalR

The API can notify the frontend when the session changes state.

Example events:

```text
LabSessionQueued
LabProvisioningStarted
LabContainerStarting
LabSessionReady
LabSessionFailed
LabSessionExpired
LabSessionCompleted
```

SignalR is a real-time client communication mechanism; it is not a replacement for the durable job queue.

The database remains the source of truth. If a browser disconnects or misses a notification, it can query the session endpoint and recover the current state.

For a single API instance, direct SignalR notifications may be sufficient. If the API is later scaled across multiple instances, revisit the notification topology. Do not introduce a broker or backplane prematurely; API polling remains a valid fallback.

---

## 18. Operational and Security Requirements

### 18.1 Job queue reliability

- Use short transactions for job claiming.
- Never hold a database transaction open during a long Docker operation.
- Renew leases for long-running jobs.
- Recover expired leases.
- Use bounded retries and jitter.
- Make handlers idempotent.
- Use conditional updates to prevent stale workers from overwriting newer state.
- Monitor queue depth, oldest pending job age, retry counts, and permanent failures.

### 18.2 Database reliability

- Configure connection pooling.
- Set command and connection timeouts.
- Use migrations for schema changes.
- Back up PostgreSQL and test restoration.
- Monitor locks, slow queries, table growth, and index usage.
- Define retention/archival for completed jobs and audit records.
- Avoid excessive polling; use a short idle delay and tune it under load.

### 18.3 Infrastructure security

- Keep the control plane and lab execution plane separated.
- Treat lab workloads as hostile.
- Enforce network isolation outside the container as well as inside it.
- Restrict Docker management access.
- Use approved images and scan them before publication.
- Do not mount platform secrets into lab containers.
- Avoid storing sensitive values in job payloads and logs.
- Apply resource quotas to prevent denial-of-service through lab creation.

### 18.4 Observability

Every job execution should carry:

- `JobId`.
- `LabSessionId`.
- `WorkerId`.
- `CorrelationId`.
- Attempt number.
- Start and finish timestamps.
- Outcome and classified error code.

Monitor:

| Metric | Why it matters |
|---|---|
| Pending job count | Detect queue backlog |
| Oldest pending job age | Detect delayed execution |
| Job execution duration | Detect slow handlers |
| Retry rate | Detect unstable operations |
| Permanently failed jobs | Detect unresolved failures |
| Expired worker leases | Detect worker crashes or stalls |
| Provisioning success rate | Measure lab reliability |
| Lab startup latency | Measure learner experience |
| Cleanup failures | Detect resource leaks |
| Active sessions and containers | Enforce capacity limits |

Do not place secrets, flags, passwords, or sensitive user content in logs.

---

## 19. Why PostgreSQL Job Queue Instead of RabbitMQ?

| Area | RabbitMQ | PostgreSQL Job Queue |
|---|---|---|
| Infrastructure | Separate broker service | Uses existing PostgreSQL |
| Delivery model | Messaging-oriented | Database polling |
| Routing | Exchanges and bindings | Application queries and job types |
| Concurrent consumption | Built-in consumer mechanisms | Row locking with `SKIP LOCKED` |
| Retry/dead-letter | Broker features and configuration | Application-managed status and retry fields |
| Operations | Broker deployment and monitoring | Database operations and queue-specific monitoring |
| Best fit | High-throughput messaging, complex routing, multiple independent consumers | Moderate background workloads with an existing relational database |

### Decision for this project

Use PostgreSQL Job Queue initially because:

- PostgreSQL is already required by the platform.
- The current job types are known and limited.
- The team can implement the required queue behavior without operating another service.
- Session and job state can be coordinated transactionally.
- The design can later be replaced by a broker if workload and operational requirements justify it.

This is a scope and complexity decision, not a claim that PostgreSQL is universally better than RabbitMQ.

---

## 20. Implementation Roadmap

Build the system incrementally.

### Phase 1 — Domain and persistence

- Define `LabDefinition`, `LabSession`, `LabJob`, `LabAttempt`, and `LabAuditEvent`.
- Implement PostgreSQL migrations and indexes.
- Define session and job state transitions.
- Add transaction-safe job enqueueing.

**Exit criteria:** The API can create a session and its `StartLab` job atomically.

### Phase 2 — Job queue engine

- Implement atomic job claiming.
- Implement worker identity and leases.
- Implement job dispatch by type.
- Implement completion and failure updates.
- Add retry and expired-lease recovery.

**Exit criteria:** Multiple worker instances can safely claim different jobs, and abandoned jobs can be recovered.

### Phase 3 — Lab orchestration

- Define approved lab runtime profiles.
- Implement the Docker management boundary.
- Implement per-session network and container provisioning.
- Apply isolation and resource policies.
- Add readiness checks and bounded timeouts.

**Exit criteria:** A worker can provision one isolated lab session and persist its runtime state.

### Phase 4 — Gateway and frontend lifecycle

- Implement session authorization in the gateway.
- Implement start and stop APIs.
- Implement session status retrieval.
- Add polling or SignalR progress notifications.
- Handle browser refresh and reconnect.

**Exit criteria:** A learner can start a lab, see its status, and access it only through the authorized gateway.

### Phase 5 — TTL, verification, and reporting

- Implement expiry scanning and termination jobs.
- Implement idempotent cleanup.
- Implement dynamic flag/answer verification.
- Record attempts and scores.
- Produce a result report.

**Exit criteria:** A session expires safely, its resources are cleaned up, and its result is recorded correctly.

### Phase 6 — Hardening and operations

- Test worker crashes during every provisioning stage.
- Test duplicate job delivery.
- Test simultaneous job claiming.
- Test cleanup after partial provisioning.
- Test network isolation and container escape defenses.
- Add queue, worker, and runtime metrics.
- Validate backup and recovery procedures.

**Exit criteria:** The team can demonstrate reliable recovery and enforce the security boundaries expected of an isolated lab platform.

---

## 21. Essential Test Scenarios

| Scenario | Expected behavior |
|---|---|
| Two workers claim jobs simultaneously | Each job is claimed by at most one active lease owner |
| Worker crashes after claiming | Lease expires and job becomes eligible for recovery |
| Worker crashes after container creation | Retry detects the existing session resource; no duplicate container |
| Docker host is unavailable | Job retries according to policy; session reports infrastructure failure if retries are exhausted |
| Lab health check fails | Session does not become `Ready` |
| User submits an incorrect flag | Attempt is recorded; session remains active if policy allows |
| User submits the correct flag | Server verifies it and records completion |
| Session reaches expiry | Termination is queued and cleanup runs |
| Cleanup job runs twice | Second execution is safe |
| User tries another user's session | API and gateway deny access |
| Lab container attempts database access | Network policy blocks it |
| Lab container attempts external egress | Default-deny egress policy blocks it |

---

## 22. Final Architecture Summary

```text
                         LEARNER
                            |
                            v
                       FRONTEND
                            |
                            v
                    ASP.NET CORE API
                      /           \
                     v             v
               LAB SESSIONS     JOB ENQUEUE
                     \             /
                      \           /
                       v         v
                       POSTGRESQL
                    /      |       \
                   v       v        v
              LabSessions LabJobs AuditEvents
                             |
                             v
                      .NET WORKERS
                             |
                             v
                      JOB HANDLERS
                             |
                             v
                      LAB ORCHESTRATOR
                             |
                             v
                  RESTRICTED DOCKER CONTROL
                             |
                             v
                 DEDICATED ISOLATED VM(S)
                             |
                             v
                  PER-SESSION LAB CONTAINERS
                             ^
                             |
                       LAB GATEWAY
                             ^
                             |
                         FRONTEND

       SignalR / API polling communicates session progress.
       PostgreSQL remains the durable source of session and job state.
```

### Final design principles

1. **The API accepts work; workers execute long-running operations.**
2. **PostgreSQL stores durable job and session state.**
3. **`FOR UPDATE SKIP LOCKED` coordinates concurrent job claiming.**
4. **Leases and recovery handle workers that crash or become unresponsive.**
5. **Idempotency prevents retries from creating duplicate infrastructure.**
6. **The lab definition is reusable; every learner gets a separate session.**
7. **The lab gateway is the only user access path to runtime environments.**
8. **The lab runtime is isolated from the control plane and database.**
9. **The server validates answers, records attempts, and calculates results.**
10. **The platform can start with PostgreSQL Job Queue and adopt a dedicated broker later if justified by measured requirements.**

---

## 23. Terminology Quick Reference

| Term | Simple explanation |
|---|---|
| Lab | Reusable exercise definition |
| Lab Session | One learner's running instance of a lab |
| Job | A unit of background work |
| Job Queue | Persistent list of work waiting to be processed |
| Message Queue | A messaging pattern for holding work/messages until consumption |
| Message Broker | A dedicated system that routes and manages messages |
| Producer | Component that creates a message/job |
| Consumer | Component that receives and processes it |
| Worker Service | Background process that executes jobs |
| Polling | Checking periodically for available jobs |
| `SKIP LOCKED` | Skip rows another worker has already locked |
| Lease | Temporary ownership of a job |
| Retry | Reattempting a failed operation |
| Idempotency | Repeating an operation safely without duplicating its effect |
| TTL | Time limit after which a session expires |
| Reconciliation | Comparing recorded state with actual runtime resources and correcting safe inconsistencies |
| SignalR | Real-time communication from the platform to connected clients |

**Architecture status:** PostgreSQL-backed job processing is the selected initial approach. No external Message Broker is required for the current project scope.