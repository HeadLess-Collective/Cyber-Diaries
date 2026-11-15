# Ephemeral Cybersecurity Labs

## Architecture, Lifecycle, Verification, Security Controls, and Implementation Guide

**Project:** Cyber Diaries --- Interactive Cybersecurity Education
Platform\
**Document type:** Technical Architecture & Implementation
Specification\
**Status:** Proposed implementation baseline for the MVP\
**Version:** 1.0\
**Date:** 10 November 2026

------------------------------------------------------------------------

## 1. Document Purpose

This document defines the end-to-end architecture for provisioning,
operating, verifying, and destroying isolated, temporary cybersecurity
lab environments.

It focuses on the lab execution subsystem and its integration with the
existing Cyber Diaries platform. It is intended to guide implementation,
code review, testing, deployment, and future architectural decisions.

The document covers:

-   The relationship between the Platform API, PostgreSQL job queue,
    Background Worker, Lab Service, Docker Engine, Gateway, and lab
    containers.
-   On-demand lab provisioning and the `LabInstance` lifecycle.
-   The first Injection Lab prototype, using an intentionally vulnerable
    ASP.NET Core MVC target application.
-   SQLite as the embedded database for the MVP target application,
    subject to the SQL-dialect qualification in this document.
-   A separate terminal container and a per-instance persistent Docker
    volume.
-   User-triggered completion, automatic verification, result
    presentation, and automatic cleanup.
-   Failure handling, retries, idempotency, security boundaries, API
    contracts, data models, implementation phases, and test scenarios.

This is a subsystem specification. It does not replace the platform's
master architecture, business requirements, or threat model. Where the
existing project documents define a broader platform boundary, this
document preserves that boundary and specifies the lab subsystem within
it.

## 2. Executive Summary

A learner requests a lab from the platform. The Platform API creates a
`LabInstance` record and enqueues a provisioning job in PostgreSQL. The
API responds with `202 Accepted`; it does not create containers inside
the HTTP request.

A Background Worker claims the job and sends a narrowly scoped,
authenticated command to the Lab Service. The Lab Service is the only
component authorized to control Docker. It creates the isolated network,
per-instance data volume, target container, terminal container, and any
required routing configuration.

The learner interacts with the target application through the platform's
lab interface. The terminal is a separate container. For the first SQL
Injection challenge, database interaction is intentionally performed
through the vulnerable web application; the learner is not given direct
`psql` access.

When the learner selects **Finish Lab & Verify**, the platform closes
new lab access and enqueues a finalization job. If the learner does not
submit before the configured deadline, the expiry workflow initiates the
same finalization process automatically.

The trusted lifecycle controller stops the target application, then
starts a trusted verifier container with the lab's data volume mounted
read-only. The verifier reads the final database state and returns a
structured result. The Worker persists the result in the platform
PostgreSQL database. Only after the result has been durably committed
does cleanup remove the lab containers, volume, and network.

**Core rule:** never delete the lab's only copy of its evidence before
verification and durable result persistence have succeeded.

## 3. Scope and Architectural Alignment

### 3.1 Existing platform baseline

The existing architecture documents describe the following broader
system:

-   Next.js frontend.
-   ASP.NET Core platform backend, designed as a Modular Monolith.
-   PostgreSQL as the platform's persistent database.
-   A Background Worker for deferred work and cleanup.
-   A separate Lab Service in the lab execution zone.
-   Docker Engine controlled only by the Lab Service.
-   An Ubuntu guest VM as the lab execution boundary in the currently
    documented deployment design.
-   `ttyd` as an existing terminal technology candidate.

This specification does not silently replace those decisions.

### 3.2 Responsibility alignment

  -------------------------------------------------------------------------------
  Component             Responsibility in this            Must it control Docker?
                        design                       
  --------------------- ---------------------------- ----------------------------
  Frontend              Show lab state, provide                                No
                        target/terminal UI, submit   
                        finish request, display      
                        result                       

  Platform API          Authenticate learner,                                  No
                        authorize lab ownership,     
                        update platform records,     
                        enqueue jobs                 

  Platform PostgreSQL   Store users, lab metadata,                             No
                        job records, expected        
                        verification state, results, 
                        audit events                 

  Background Worker     Claim jobs, coordinate                                 No
                        provisioning/finalization,   
                        retry work, persist results  

  Lab Service           Execute approved lab             **Yes --- sole holder of
                        lifecycle operations and          Docker control access**
                        enforce Docker resource      
                        policy                       

  Docker Engine         Create, run, stop, inspect,                Infrastructure
                        and remove lab resources     

  Target container      Run the intentionally                                  No
                        vulnerable training          
                        application                  

  Terminal container    Provide a constrained                                  No
                        command-line learning        
                        environment                  

  Verifier container    Read final lab evidence and        No; it receives only a
                        return a structured                  read-only data mount
                        verification result          

  Gateway / routing     Authenticate/authorize                                 No
  layer                 access and route learner     
                        traffic to the correct lab   
                        endpoint                     
  -------------------------------------------------------------------------------

The Background Worker must not become a second Docker-socket holder. It
coordinates through the restricted Platform-to-Lab-Service control
channel. The Lab Service validates every requested operation against an
allow-list and derives Docker settings from trusted lab definitions, not
arbitrary user-supplied Docker parameters.

### 3.3 Trust zones

``` mermaid
flowchart TB
    B["Learner Browser"]
    subgraph TRUSTED["Trusted Platform Zone"]
        FE["Next.js Frontend"]
        API["ASP.NET Core Platform API"]
        PG[("Platform PostgreSQL")]
        W["Background Worker"]
        V["Result / Verification Coordinator"]
    end

    subgraph LABZONE["Semi-trusted Lab Execution Zone — Ubuntu Guest VM"]
        LS["Lab Service — sole Docker controller"]
        DE["Docker Engine"]
        GW["Lab Gateway / Terminal Access"]
        subgraph INSTANCE["One isolated LabInstance"]
            T["Target Container — intentionally vulnerable"]
            TERM["Terminal Container — constrained"]
            VOL[("Per-instance SQLite data volume")]
            NET["Per-instance internal network"]
        end
        VERIFY["Temporary trusted Verifier Container"]
    end

    B -->|"HTTPS"| FE
    FE -->|"REST / JSON"| API
    API --> PG
    API -->|"enqueue job"| PG
    W -->|"claim job"| PG
    W -->|"authenticated allow-listed command"| LS
    LS --> DE
    DE --> T
    DE --> TERM
    T --> VOL
    T --- NET
    TERM --- NET
    B -->|"authorized HTTPS / WSS"| GW
    GW --> T
    GW --> TERM
    LS -->|"stop target; start verifier"| DE
    VERIFY -->|"read-only mount"| VOL
    VERIFY -->|"structured result"| LS
    LS -->|"operation outcome"| W
    W --> PG
```

**Important:** the diagram is a logical view. Actual routing, host
placement, firewall rules, and the Platform-to-Lab-Service control
channel must follow the deployment and threat-model decisions in the
project architecture.

## 4. Terminology

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  `LabDefinition`                     Trusted template describing a lab,
                                      its image versions, resources,
                                      network policy, time limit, and
                                      verification definition

  `LabInstance`                       One learner's temporary execution
                                      environment for one lab attempt

  `LabInstanceId`                     Unique identifier for the
                                      environment; used instead of a
                                      generic `SessionId`

  Target                              Intentionally vulnerable
                                      application the learner is expected
                                      to investigate

  Terminal                            Separate constrained command-line
                                      environment

  Lab volume                          Docker volume holding the
                                      instance's SQLite database and any
                                      required evidence

  Verification                        Trusted evaluation of the final lab
                                      state against the expected outcome

  Finalization                        Transition that prevents further
                                      learner interaction, captures
                                      evidence, verifies, and records the
                                      result

  Cleanup                             Removal of containers, volume,
                                      network, routes, and temporary
                                      credentials

  Orphan resource                     Docker resource that remains after
                                      its owning `LabInstance` is no
                                      longer active

  Lab Service                         Isolated service that is the sole
                                      Docker control-plane component
  -----------------------------------------------------------------------

A `LabInstanceId` is an identifier, not a secret and not an
authorization mechanism. Every learner request must still be
authenticated and checked against ownership and lifecycle state.

## 5. Technology Decisions

### 5.1 MVP technology baseline

  ---------------------------------------------------------------------------
  Area                    MVP choice              Qualification
  ----------------------- ----------------------- ---------------------------
  Platform backend        ASP.NET Core            Existing platform baseline

  Platform database       PostgreSQL              Stores authoritative
                                                  platform state and job
                                                  queue

  Deferred execution      PostgreSQL-backed job   No RabbitMQ required for
                          queue + Background      the MVP
                          Worker                  

  Lab orchestration       Separate Lab Service    Sole Docker control access

  Lab runtime             Docker Engine           Runs isolated resources

  Target application      ASP.NET Core MVC        Intentionally vulnerable,
                                                  isolated training target

  Lab database            SQLite                  Embedded database file for
                                                  the first prototype

  Per-instance            Docker volume per       Preserves evidence until
  persistence             `LabInstance`           verification is committed

  Terminal                Separate terminal       Candidate: `ttyd`; exact
                          container               implementation remains a
                                                  deployment decision

  Frontend lab status     REST polling            Sufficient for
                                                  provisioning/finalization
                                                  status

  Interactive terminal    WebSocket               Only for interactive
                                                  terminal streaming

  Gateway                 One shared              No per-lab Nginx container
                          routing/access layer    is required by this design
  ---------------------------------------------------------------------------

### 5.2 SQLite versus PostgreSQL in the lab

SQLite is recommended for the first MVP **only if the learning objective
is SQL Injection against SQLite-compatible SQL behavior**.

SQLite advantages:

-   No database server process or database container.
-   Small memory and CPU footprint.
-   Simple per-instance file persistence.
-   Straightforward snapshot and read-only verification after the target
    process stops.
-   Fewer containers and fewer network services to secure.

SQLite limitations:

-   It is not PostgreSQL.
-   SQL syntax, functions, type behavior, catalog metadata, error
    messages, and some injection techniques differ.
-   PostgreSQL-specific lessons cannot be faithfully taught using
    SQLite.
-   SQLite concurrency and locking behavior differ from a client/server
    RDBMS.

Decision rule:

-   If the first lab teaches generic injection concepts and its payloads
    are written for SQLite, use SQLite.
-   If the challenge explicitly teaches PostgreSQL-specific
    exploitation, use PostgreSQL for that challenge. Do not describe a
    SQLite exercise as PostgreSQL training.
-   Keep the lab database provider behind a lab-specific data-access
    boundary so a later PostgreSQL-backed challenge does not require
    redesigning the entire platform.

### 5.3 Why SQLite is not a separate container

SQLite is an embedded library used by the Target process. The database
is a file such as `/data/lab.db`. Therefore, the MVP does not need a
separate SQLite container.

The expected runtime resources for one basic Injection Lab are:

1.  Target container.
2.  Terminal container.
3.  Per-instance Docker volume.
4.  Per-instance internal Docker network.
5.  Shared Gateway and Lab Service, outside the individual lab's
    container count.
6.  Temporary verifier container during finalization only.

### 5.4 Persistent data placement

The database file must be written to a mounted per-instance volume, not
only to the target container's writable layer.

Example connection string:

``` text
Data Source=/data/lab.db
```

A container configured with `read_only: true` can still write to an
explicitly mounted writable volume at `/data`. The root filesystem is
read-only; the mounted data volume is a separate writable mount.

## 6. LabInstance Architecture

### 6.1 Per-instance resource model

``` mermaid
flowchart TB
    subgraph SHARED["Shared infrastructure — not duplicated per learner"]
        LS["Lab Service"]
        GW["Gateway"]
        DOCKER["Docker Engine"]
    end

    subgraph LAB["LabInstance: 8f..."]
        NET["Internal network: lab-8f"]
        TARGET["Target container"]
        TERMINAL["Terminal container"]
        DATA[("Volume: lab-data-8f")]
        TARGET --> DATA
        TARGET --- NET
        TERMINAL --- NET
    end

    VERIFY["Temporary verifier container"]
    DOCKER --> TARGET
    DOCKER --> TERMINAL
    DOCKER --> VERIFY
    LS --> DOCKER
    GW --> TARGET
    GW --> TERMINAL
    VERIFY -->|"read-only"| DATA
```

The actual network policy should be stricter than simple membership in
one network. The learner's terminal must reach only the intended target
endpoints and explicitly permitted lab resources. It must not reach the
Platform PostgreSQL database, the Windows host, the university network,
the public Internet, other learners' lab networks, or Docker control
endpoints.

### 6.2 Resource naming and labels

Use generated, normalized identifiers. Never use raw user input as a
Docker resource name.

Example names:

``` text
lab-{LabInstanceId}-target
lab-{LabInstanceId}-terminal
lab-{LabInstanceId}-network
lab-{LabInstanceId}-data
lab-{LabInstanceId}-verifier
```

Apply labels to every Docker resource:

``` text
com.cyberdiaries.managed=true
com.cyberdiaries.lab-instance-id={LabInstanceId}
com.cyberdiaries.lab-definition-id={LabDefinitionId}
com.cyberdiaries.resource-role=target|terminal|network|volume|verifier
com.cyberdiaries.created-at={UTC timestamp}
```

Labels support reconciliation and orphan cleanup. They are not an
authorization mechanism.

### 6.3 Isolation requirements

At minimum:

-   One network per `LabInstance`.
-   No shared writable data volume between learners.
-   No Docker socket mounted in any target or terminal container.
-   No privileged containers.
-   Drop Linux capabilities unless a documented lab requirement needs a
    specific capability.
-   Run as a non-root user where possible.
-   `no-new-privileges`.
-   Read-only root filesystem where compatible with the application.
-   Explicit writable mounts only.
-   CPU, memory, process, and storage limits.
-   Container and image allow-lists.
-   No host networking.
-   No host PID or IPC namespaces.
-   No arbitrary bind mounts.
-   No arbitrary port publishing.
-   No direct route to the Platform database.
-   No direct route to the Docker daemon.
-   No cross-instance communication.
-   Default-deny egress; allow only explicitly required lab traffic.
-   Gateway routes only to active, authorized instances.

Docker containers share the host kernel. Docker hardening reduces risk
but does not provide the same kernel boundary as a VM or microVM. The
existing Ubuntu guest VM boundary remains important. If the threat model
includes hostile kernel-level attacks, evaluate a stronger isolation
runtime such as a microVM rather than claiming ordinary containers
provide VM-equivalent isolation.

## 7. End-to-End Provisioning Workflow

### 7.1 Provisioning sequence

``` mermaid
sequenceDiagram
    autonumber
    actor Learner
    participant FE as Frontend
    participant API as Platform API
    participant PG as Platform PostgreSQL
    participant W as Background Worker
    participant LS as Lab Service
    participant D as Docker Engine

    Learner->>FE: Start lab
    FE->>API: POST /lab-instances
    API->>API: Authenticate + authorize
    API->>PG: Create LabInstance (Queued)
    API->>PG: Enqueue ProvisionLab job
    API-->>FE: 202 Accepted + LabInstanceId
    FE-->>Learner: Preparing your lab
    W->>PG: Claim job atomically
    W->>LS: Provision(LabInstanceId, trusted definition)
    LS->>D: Create internal network
    LS->>D: Create per-instance data volume
    LS->>D: Create Target container
    LS->>D: Create Terminal container
    LS->>D: Start approved containers
    LS->>D: Inspect health/readiness
    LS-->>W: Provisioning outcome + resource references
    W->>PG: Mark LabInstance Ready
    FE->>API: GET /lab-instances/{id}
    API->>PG: Read status and access metadata
    API-->>FE: Ready + authorized endpoints
    FE-->>Learner: Open lab
```

### 7.2 API request behavior

The start endpoint must not wait for image pulls, container creation,
health checks, or terminal readiness.

Example:

``` http
POST /api/lab-instances
Authorization: Bearer <access-token>
Content-Type: application/json

{
  "labDefinitionId": "injection-sqli-01"
}
```

Example response:

``` http
HTTP/1.1 202 Accepted
Location: /api/lab-instances/8f6c...
```

``` json
{
  "labInstanceId": "8f6c...",
  "status": "Queued",
  "statusUrl": "/api/lab-instances/8f6c..."
}
```

The server derives user identity, image names, resource limits, network
rules, and verification configuration from trusted records. The browser
must not be allowed to submit arbitrary image names, Docker arguments,
volume paths, or container privileges.

### 7.3 Provisioning readiness

A container being in Docker's `Running` state does not prove the
application is ready.

The Lab Service should verify:

1.  Container is running.
2.  Health check succeeds.
3.  Target can open its SQLite database.
4.  Required seed data exists.
5.  Gateway route is registered and points to the correct instance.
6.  Terminal endpoint is available if the lab requires a terminal.
7.  Network policy is applied.

Only then may the Worker mark the `LabInstance` as `Ready`.

### 7.4 Provisioning failure

If provisioning fails halfway through:

-   Mark the operation as failed or cleanup-pending.
-   Do not expose a partially provisioned lab to the learner.
-   Remove resources already created, in reverse dependency order.
-   If cleanup fails, retain resource IDs and mark `CleanupPending`.
-   Retry cleanup independently.
-   Do not create a second resource set blindly on retry; inspect labels
    and reconcile existing resources first.

## 8. Lab Runtime and Learner Interaction

### 8.1 Target application

The first target is a fictional ASP.NET Core MVC application, separate
from the Platform API.

It may contain:

-   Login page.
-   Search page.
-   Protected record page.
-   Challenge instructions.
-   Intentionally vulnerable SQL query for the SQL Injection exercise.
-   Lab-only seed data.

The target must not contain real user data, real credentials, production
connection strings, or access to Platform services.

### 8.2 Terminal

The terminal is a separate container from the Target.

For the first SQL Injection challenge, the learner uses the vulnerable
web application as the intended attack surface. Direct `psql` access or
direct access to the SQLite file is not provided. The terminal may be
available for permitted tools and HTTP interaction, but its network
policy must prevent bypassing the intended challenge path.

The terminal must not mount the SQLite data volume. It must not receive
database credentials or Docker control credentials.

### 8.3 Browser access and routing

The Gateway is shared infrastructure. It maps an authenticated learner
request to an active `LabInstance`.

A route may conceptually look like:

``` text
https://labs.example.test/i/{opaque-route}
```

The route value is not a substitute for JWT authentication or ownership
checks. Avoid exposing raw internal container IP addresses as durable
public endpoints.

### 8.4 REST and WebSocket responsibilities

  Channel                    Purpose
  -------------------------- -------------------------------------------------------
  REST                       Start lab, query status, request finish, fetch result
  WebSocket                  Interactive terminal stream
  Internal control channel   Worker-to-Lab-Service lifecycle commands
  Docker API                 Lab Service-to-Docker operations only

Do not use WebSocket merely to display a final status. REST polling is
adequate for the MVP. A future SignalR/WebSocket notification channel
can reduce polling if the platform later needs real-time updates.

## 9. Challenge and Verification Design

### 9.1 Challenge is not the same as vulnerability

A vulnerability is a weakness in the target. A challenge is a defined
learning objective with:

-   Instructions.
-   Initial state.
-   Target state.
-   Allowed interaction path.
-   Verification strategy.
-   Scoring policy.
-   Time limit.
-   Hints and feedback.

Example:

  -----------------------------------------------------------------------
  Property                            Value
  ----------------------------------- -----------------------------------
  Lab                                 SQL Injection

  Challenge                           Modify a protected record

  Initial state                       `LOCKED`

  Expected state                      `UNLOCKED`

  Intended path                       Exploit the vulnerable web
                                      application's search/input flow

  Verification                        Trusted verifier reads the final
                                      SQLite state

  Direct database access              Not provided
  -----------------------------------------------------------------------

### 9.2 Example lab database

A simplified schema:

``` sql
CREATE TABLE challenge_targets (
    id TEXT PRIMARY KEY,
    marker TEXT NOT NULL UNIQUE,
    status TEXT NOT NULL CHECK (status IN ('LOCKED', 'UNLOCKED'))
);

INSERT INTO challenge_targets (id, marker, status)
VALUES ('target-001', 'instance-specific-marker', 'LOCKED');
```

The real implementation should generate an unpredictable per-instance
marker and store the expected marker and target identity in the trusted
Platform database. The marker must not be treated as a password or
user-facing credential.

The vulnerable query is deliberately unsafe only inside the isolated
target image. It must be clearly separated from production data access
code and covered by tests that ensure it cannot be enabled in the
platform application.

### 9.3 What the verifier proves

If the verifier observes the expected row in the expected final state,
it proves that the final state condition was achieved.

It does **not**, by itself, prove that the learner used SQL Injection.
The learner might have achieved the same state through another route if
one exists.

To make the intended route meaningful:

-   Do not expose a normal application endpoint that changes the
    protected state.
-   Do not expose the database file to the terminal.
-   Do not provide database credentials to the browser.
-   Ensure the challenge's allowed interactions are constrained.
-   If proof of technique is required, add independent evidence such as
    a controlled application audit event or a server-side challenge
    event. Do not trust client-submitted claims.

### 9.4 Trusted verification boundary

The target application is intentionally vulnerable and must be treated
as untrusted. It must not be allowed to declare its own success.

The verifier is a trusted, separately built image. It must:

-   Be versioned and allow-listed.
-   Not execute user-controlled scripts or SQL.
-   Receive only the required lab volume mounted read-only.
-   Read a known database file and known record identity.
-   Validate schema, record cardinality, marker, and final value.
-   Return a small structured result.
-   Never receive Docker socket access.
-   Never receive platform database credentials.
-   Never accept arbitrary SQL or file paths from the learner.

## 10. Finish, Verify, Notify, and Cleanup

### 10.1 User experience

The learner works normally and chooses when to submit.

The frontend provides a **Finish Lab & Verify** action. After the
learner confirms the action, the platform begins finalization. The UI
displays `Finalizing` / `Verifying` and polls the status endpoint. It
automatically renders the final result when available.

The learner does not submit the database value manually. The trusted
verifier reads the actual final state from the lab volume.

### 10.2 Finalization sequence

``` mermaid
sequenceDiagram
    autonumber
    actor Learner
    participant FE as Frontend
    participant API as Platform API
    participant PG as Platform PostgreSQL
    participant W as Background Worker
    participant LS as Lab Service
    participant D as Docker Engine
    participant V as Verifier Container

    Learner->>FE: Click Finish Lab & Verify
    FE->>API: POST /lab-instances/{id}/finish
    API->>PG: Validate ownership + transition to FinalizationQueued
    API->>PG: Enqueue FinalizeLab job
    API-->>FE: 202 Accepted
    FE-->>Learner: Finalizing your lab...
    W->>PG: Claim finalization job
    W->>LS: Revoke access and stop lab
    LS->>D: Remove/disable Gateway route
    LS->>D: Stop Target and Terminal
    LS->>D: Inspect stopped resources
    LS->>D: Start trusted verifier with volume read-only
    D->>V: Mount lab data read-only
    V->>V: Validate DB, row, marker, and expected state
    V-->>LS: Structured verification result
    LS-->>W: Result + evidence metadata
    W->>PG: Persist result and finalization state
    W->>LS: Cleanup resources after durable result commit
    LS->>D: Remove verifier, containers, volume, network
    LS-->>W: Cleanup outcome
    W->>PG: Mark Completed or CleanupPending
    FE->>API: GET /lab-instances/{id}
    API->>PG: Read final status/result
    API-->>FE: Passed / NotPassed / TechnicalError
    FE-->>Learner: Display final result
```

### 10.3 Finalization order

The order is intentional:

1.  **Authorize finish request.** Verify JWT, lab ownership, and current
    lifecycle state.
2.  **Close learner access.** Revoke Gateway route/token and reject new
    terminal/target connections.
3.  **Stop writes.** Gracefully stop the Target, then force-stop only
    after a bounded grace period.
4.  **Stop terminal.** Prevent further learner commands.
5.  **Ensure database consistency.** The Target process must be stopped
    before the verifier reads the database. If SQLite WAL mode is
    enabled, account for `-wal` and `-shm` files and checkpoint
    behavior.
6.  **Run verifier.** Start a trusted temporary verifier with the data
    volume mounted read-only.
7.  **Validate final state.** Check database integrity, expected schema,
    expected row identity, marker, and value.
8.  **Persist result.** Save the result transactionally in Platform
    PostgreSQL.
9.  **Cleanup.** Only after result persistence, remove verifier, target,
    terminal, volume, network, and route.
10. **Report state.** The frontend retrieves the persisted result and
    renders it.

### 10.4 Why use a verifier container

The Docker volume's host path is not portable across Docker environments
and should not be guessed by the Worker.

A temporary verifier container is a cleaner boundary:

-   Lab Service mounts the volume read-only into a trusted verifier
    image.
-   Verifier reads the SQLite file.
-   Verifier returns structured output through a constrained internal
    channel.
-   The verifier has no Docker socket and no Platform DB credentials.
-   Lab Service removes the verifier after the result has been
    collected.

The verifier's output must be schema-validated by the Worker before
persistence.

### 10.5 Automatic expiry

If the learner does not press Finish before the deadline, the expiry
process enqueues the same finalization workflow with reason `Expired`.

Expiry does not automatically mean failure. The verifier evaluates the
final state at the cutoff.

### 10.6 Result states

Distinguish learning outcome from infrastructure outcome.

  -----------------------------------------------------------------------
  Result                              Meaning
  ----------------------------------- -----------------------------------
  `Passed`                            Expected state was verified

  `NotPassed`                         Verification completed
                                      successfully, but expected state
                                      was not achieved

  `VerificationError`                 Verifier could not reliably
                                      determine the state

  `Expired`                           Time limit ended the attempt;
                                      verification may still produce
                                      Passed or NotPassed

  `Cancelled`                         Attempt was cancelled under an
                                      explicit policy
  -----------------------------------------------------------------------

A database corruption or verifier crash is not a learner failure. It is
a technical verification error.

## 11. Lifecycle State Machine

### 11.1 LabInstance states

``` mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Provisioning
    Provisioning --> Ready
    Provisioning --> ProvisioningFailed
    ProvisioningFailed --> CleanupPending
    ProvisioningFailed --> Failed
    Ready --> FinalizationQueued: User finishes
    Ready --> FinalizationQueued: Time expires
    FinalizationQueued --> Finalizing
    Finalizing --> Verifying
    Verifying --> ResultPersisted
    Verifying --> VerificationError
    VerificationError --> Verifying: Retry if safe
    VerificationError --> ManualReview: Retry limit reached
    ResultPersisted --> CleanupPending
    CleanupPending --> Completed: Cleanup succeeded
    CleanupPending --> CleanupPending: Cleanup retry
    ManualReview --> CleanupPending: Operator decision
    Completed --> [*]
    Failed --> [*]
```

### 11.2 Recommended persisted states

Use a controlled enum or constrained string set. Do not let arbitrary
strings enter the lifecycle.

-   `Queued`
-   `Provisioning`
-   `Ready`
-   `FinalizationQueued`
-   `Finalizing`
-   `Verifying`
-   `VerificationError`
-   `ResultPersisted`
-   `CleanupPending`
-   `Completed`
-   `ProvisioningFailed`
-   `Failed`
-   `ManualReview`

Store the outcome separately:

-   `Passed`
-   `NotPassed`
-   `TechnicalError`
-   `Cancelled`

This prevents lifecycle and assessment outcome from being conflated.

### 11.3 Valid transitions

Every transition must be checked server-side and performed atomically. A
repeated Finish request must not create multiple independent
finalization workflows.

Example transition constraints:

  -----------------------------------------------------------------------
  From                    To                      Allowed trigger
  ----------------------- ----------------------- -----------------------
  `Queued`                `Provisioning`          Worker claims
                                                  provisioning job

  `Provisioning`          `Ready`                 Lab Service confirms
                                                  readiness

  `Provisioning`          `ProvisioningFailed`    Non-recoverable
                                                  provisioning failure

  `Ready`                 `FinalizationQueued`    Owner finish request or
                                                  expiry job

  `FinalizationQueued`    `Finalizing`            Worker claims
                                                  finalization job

  `Finalizing`            `Verifying`             Access revoked and
                                                  target stopped

  `Verifying`             `ResultPersisted`       Result transaction
                                                  committed

  `Verifying`             `VerificationError`     Reliable verification
                                                  could not complete

  `ResultPersisted`       `CleanupPending`        Cleanup scheduled

  `CleanupPending`        `Completed`             All owned resources
                                                  confirmed removed
  -----------------------------------------------------------------------

## 12. PostgreSQL Job Queue Design

### 12.1 Why a PostgreSQL job queue

For the MVP, the platform already uses PostgreSQL. A database-backed
queue avoids introducing RabbitMQ and its operational overhead.

The queue must support:

-   Atomic claiming by multiple workers.
-   Lease/visibility timeout.
-   Retry count and next-attempt time.
-   Idempotency key.
-   Error summary.
-   Dead-letter/manual-review state.
-   Recovery of jobs whose worker crashed while holding a lease.

### 12.2 Suggested job table

``` sql
CREATE TABLE background_jobs (
    id UUID PRIMARY KEY,
    job_type VARCHAR(80) NOT NULL,
    aggregate_id UUID NOT NULL,
    idempotency_key VARCHAR(180) NOT NULL UNIQUE,
    payload JSONB NOT NULL,
    status VARCHAR(24) NOT NULL,
    attempts INT NOT NULL DEFAULT 0,
    max_attempts INT NOT NULL DEFAULT 5,
    available_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    locked_at TIMESTAMPTZ NULL,
    locked_by VARCHAR(120) NULL,
    last_error TEXT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX ix_background_jobs_claim
ON background_jobs (available_at, created_at)
WHERE status IN ('Queued', 'Retry');
```

A worker can claim work using a transaction and
`FOR UPDATE SKIP LOCKED`. The exact SQL and lease semantics should be
tested under concurrent workers.

Illustrative claim query:

``` sql
WITH candidate AS (
    SELECT id
    FROM background_jobs
    WHERE status IN ('Queued', 'Retry')
      AND available_at <= NOW()
    ORDER BY available_at, created_at
    FOR UPDATE SKIP LOCKED
    LIMIT 1
)
UPDATE background_jobs AS j
SET status = 'Running',
    locked_at = NOW(),
    locked_by = @worker_id,
    attempts = attempts + 1,
    updated_at = NOW()
FROM candidate
WHERE j.id = candidate.id
RETURNING j.*;
```

A production implementation also needs a lease-expiry recovery process
for jobs left `Running` after a worker crash.

### 12.3 Job types

-   `ProvisionLab`
-   `FinalizeLab`
-   `VerifyLab`
-   `CleanupLab`
-   `ReconcileLabResources`

A single `FinalizeLab` orchestration job may internally execute stop,
verify, persist, and cleanup steps. Separate jobs are also possible, but
each step must have durable state and idempotency. For the MVP, keep the
workflow simple while recording each step so recovery is possible.

### 12.4 Idempotency

Use stable keys such as:

``` text
provision:{LabInstanceId}
finalize:{LabInstanceId}
verify:{LabInstanceId}:{VerificationVersion}
cleanup:{LabInstanceId}
```

A duplicate request must return or observe the existing operation, not
create duplicate containers or award points twice.

## 13. Data Model

### 13.1 LabInstances

Illustrative platform schema:

``` sql
CREATE TABLE lab_instances (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    lab_definition_id VARCHAR(120) NOT NULL,
    status VARCHAR(32) NOT NULL,
    outcome VARCHAR(24) NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    started_at TIMESTAMPTZ NULL,
    expires_at TIMESTAMPTZ NOT NULL,
    finish_requested_at TIMESTAMPTZ NULL,
    finalized_at TIMESTAMPTZ NULL,
    verification_version VARCHAR(40) NULL,
    resource_manifest JSONB NULL,
    last_error_code VARCHAR(80) NULL,
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Add foreign keys, indexes, and retention policies according to the
platform's existing schema conventions.

### 13.2 Verification definitions

A trusted challenge definition may contain:

``` json
{
  "challengeKey": "SQLI-MODIFY-RECORD-01",
  "verificationVersion": "1.0",
  "provider": "SQLite",
  "databasePath": "/data/lab.db",
  "table": "challenge_targets",
  "recordKey": "target-001",
  "expectedColumn": "status",
  "expectedValue": "UNLOCKED"
}
```

This is trusted server-side configuration. Do not accept it from the
learner.

### 13.3 Expected and actual state

-   Expected state and verification version live in the trusted platform
    database or signed lab definition.
-   Actual state lives only in the lab's SQLite database.
-   The verifier reads actual state after the target is stopped.
-   The Worker stores the outcome and a small evidence summary in
    Platform PostgreSQL.
-   Do not copy the entire lab database into the platform unless a
    documented forensic/debugging requirement justifies it.

### 13.4 Result record

``` sql
CREATE TABLE lab_results (
    id UUID PRIMARY KEY,
    lab_instance_id UUID NOT NULL UNIQUE,
    outcome VARCHAR(24) NOT NULL,
    verification_version VARCHAR(40) NOT NULL,
    verified_at TIMESTAMPTZ NOT NULL,
    evidence_summary JSONB NULL,
    verifier_image VARCHAR(180) NOT NULL,
    error_code VARCHAR(80) NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

The result transaction should also update the `LabInstance` lifecycle
state. Ensure duplicate verification cannot duplicate points or
achievements.

## 14. API Contracts

These are proposed contracts and should be aligned with the existing API
versioning and response conventions.

### 14.1 Start lab

``` http
POST /api/lab-instances
Authorization: Bearer <token>
Content-Type: application/json
```

``` json
{
  "labDefinitionId": "injection-sqli-01"
}
```

Response: `202 Accepted`.

### 14.2 Get lab status

``` http
GET /api/lab-instances/{labInstanceId}
Authorization: Bearer <token>
```

Example response:

``` json
{
  "labInstanceId": "8f6c...",
  "status": "Ready",
  "expiresAt": "2026-11-10T12:00:00Z",
  "access": {
    "targetAvailable": true,
    "terminalAvailable": true
  }
}
```

Return access details only after ownership and lifecycle checks. Do not
expose internal Docker IPs, volume names, host paths, or control-channel
credentials.

### 14.3 Finish lab

``` http
POST /api/lab-instances/{labInstanceId}/finish
Authorization: Bearer <token>
```

Response: `202 Accepted`.

``` json
{
  "labInstanceId": "8f6c...",
  "status": "FinalizationQueued",
  "message": "Your lab is being finalized and verified."
}
```

If already finalizing, return the current operation state rather than
creating another job.

### 14.4 Get result

``` http
GET /api/lab-instances/{labInstanceId}/result
Authorization: Bearer <token>
```

Example:

``` json
{
  "labInstanceId": "8f6c...",
  "status": "Completed",
  "outcome": "Passed",
  "verifiedAt": "2026-11-10T10:42:00Z",
  "score": 100
}
```

Do not expose verifier internals, SQL statements, secret markers, Docker
resource IDs, or other learners' data.

## 15. Frontend Behavior

### 15.1 State-driven UI

  Backend state               UI
  --------------------------- -------------------------------------------------
  `Queued`                    Preparing your lab
  `Provisioning`              Creating isolated environment
  `Ready`                     Lab is ready
  `FinalizationQueued`        Submitting lab
  `Finalizing`                Closing lab environment
  `Verifying`                 Verifying your solution
  `VerificationError`         Verification is temporarily unavailable
  `ResultPersisted`           Showing result / cleanup in progress
  `Completed` + `Passed`      Challenge completed
  `Completed` + `NotPassed`   Challenge not completed
  `CleanupPending`            Result is saved; environment cleanup is pending
  `ProvisioningFailed`        Lab could not be started

### 15.2 Polling

After start or finish, the frontend can poll the status endpoint at a
modest interval, for example every 1--2 seconds initially, then back
off. Stop polling when a terminal result is reached or the page is
closed.

The frontend must not infer success from a button click or a
`202 Accepted` response. Success is displayed only after the persisted
verification result is returned by the API.

### 15.3 Finish confirmation

The UI should clearly explain that finishing closes the current
environment and that the learner will not be able to continue
interacting with it. If the action is irreversible for that attempt, ask
for confirmation before sending the request.

## 16. Security Requirements

### 16.1 Platform boundary

-   Lab code never runs inside the Platform API process.
-   Platform PostgreSQL credentials never enter lab containers.
-   The Lab Service is the sole Docker control-plane component.
-   Worker-to-Lab-Service requests are authenticated, authorized, and
    allow-listed.
-   No user-controlled Docker command or raw Docker API request is
    accepted.

### 16.2 Container boundary

-   No privileged mode.
-   No Docker socket.
-   No host filesystem mounts from learner-controlled input.
-   No host network.
-   No host PID namespace.
-   No unnecessary capabilities.
-   Non-root execution.
-   CPU, memory, PID, disk, and time limits.
-   Per-instance network and volume.
-   Image provenance, version pinning, scanning, and controlled
    registry.
-   Egress deny by default.
-   Explicit gateway access only.
-   No access to platform services or other lab instances.

### 16.3 Gateway boundary

-   JWT and ownership checks occur before issuing or routing access.
-   Short-lived access grants are bound to the user and `LabInstanceId`.
-   Revoke route and active access on finalization.
-   Rate-limit connection attempts.
-   Validate WebSocket origin and authorization.
-   Do not expose Docker APIs through the Gateway.
-   Do not trust an opaque route identifier as proof of identity.

### 16.4 Verifier boundary

-   Trusted, pinned verifier image.
-   Read-only data mount.
-   No Docker socket.
-   No network access unless strictly required.
-   No Platform DB credentials.
-   Fixed database path and fixed verification definition.
-   Parameterized read queries.
-   Validate table, row count, marker, and value.
-   Bounded execution time and memory.
-   Structured output with schema validation.
-   No raw database content in learner-facing errors.

### 16.5 Data and secrets

-   No real credentials or production data in labs.
-   Per-instance random markers where needed.
-   Secrets must not be embedded in frontend assets or logs.
-   Do not log raw terminal input by default.
-   Apply retention and deletion policies to lab data and logs.
-   Keep audit events for lifecycle transitions and administrative
    actions.
-   Treat all target output and terminal output as untrusted content.

## 17. Failure Modes and Recovery

  -----------------------------------------------------------------------
  Scenario                            Required behavior
  ----------------------------------- -----------------------------------
  Duplicate Start request             Return existing active instance or
                                      reject according to policy; do not
                                      create duplicates

  Duplicate Finish request            Idempotently return current
                                      finalization state

  Worker crashes after claiming job   Lease expires; another worker
                                      reclaims safely

  Lab Service unavailable             Retry control request with bounded
                                      backoff; do not mark learner failed

  Docker Engine unavailable           Keep operation pending/retry; alert
                                      after threshold

  Image pull fails                    Provisioning failure; cleanup any
                                      partial resources

  Target starts but health check      Do not mark Ready; collect bounded
  fails                               diagnostics and clean up

  Terminal starts but Target fails    Keep lab unavailable; clean up both

  Target process does not stop        Revoke access, wait bounded grace
  gracefully                          period, force stop, record event

  SQLite WAL files exist              Stop writers; ensure consistent
                                      database state; verifier reads
                                      database with SQLite-aware handling

  Database file missing               `VerificationError`, not
                                      automatically `NotPassed`

  Database corrupted                  Preserve volume, record technical
                                      error, retry or manual review

  Expected row missing                Verification policy decides invalid
                                      state vs technical error; do not
                                      silently pass

  Duplicate expected rows             Verification error or failed
                                      integrity check

  Status remains `LOCKED`             `NotPassed`

  Status is `UNLOCKED`                Pass only if expected row identity,
                                      marker, and schema checks also pass

  Worker crashes after verification   Re-run idempotent verification from
  but before result commit            retained volume

  Worker crashes after result commit  Result remains authoritative; retry
  but before cleanup                  cleanup only

  Volume deletion fails               Mark `CleanupPending`; retry and
                                      alert

  Container remains orphaned          Reconciliation job finds by managed
                                      labels and reconciles against
                                      platform records

  Lab expires during active terminal  Revoke route and terminate
  connection                          connection before finalization

  User closes browser                 Lab remains active until finish or
                                      expiry policy

  Platform API temporarily            Lab Service must not grant new
  unavailable                         access without valid authorization;
                                      worker retries

  Verifier output malformed           Reject output; preserve volume;
                                      record verifier protocol error
  -----------------------------------------------------------------------

### 17.1 Important distinction: NotPassed vs VerificationError

-   `NotPassed`: verifier successfully read a valid database and
    confirmed the expected state was not achieved.
-   `VerificationError`: the system could not reliably evaluate the
    challenge.

Do not penalize a learner for infrastructure failure.

### 17.2 Cleanup is a retryable workflow

Cleanup must not be a best-effort `finally` block that forgets failed
resources. It is a durable operation with state, retry count, error
records, and reconciliation.

The platform should periodically compare active `LabInstance` records
with Docker resources carrying the project's management labels.

## 18. SQLite Consistency and Snapshot Handling

SQLite may use rollback-journal mode or WAL mode. The implementation
must choose and test its journal configuration.

Safe baseline:

1.  Revoke learner access.
2.  Stop the Target process and ensure all database connections are
    closed.
3.  Do not allow a second writer to remain active.
4.  Run the trusted verifier against the stopped database volume using a
    read-only mount.
5.  If WAL mode is enabled, ensure the database and WAL state are
    handled as one consistent database state. Do not copy only `lab.db`
    while writes are active.
6.  If a snapshot/copy is needed, use SQLite-aware backup/checkpoint
    behavior or copy only after a clean shutdown and confirmed
    consistency.
7.  Preserve the original volume until the platform result transaction
    commits.

The verifier should open the database in read-only mode. A read-only
mount is an additional operating-system-level protection; the verifier
should also configure the SQLite connection as read-only.

## 19. Docker Resource Configuration --- Conceptual Example

The following is an illustrative Compose-style fragment, not a complete
production deployment:

``` yaml
services:
  target:
    image: registry.example/injection-target:1.0.0
    user: "10001:10001"
    read_only: true
    volumes:
      - lab-data:/data
    tmpfs:
      - /tmp
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    networks:
      - lab-network
    mem_limit: 256m
    cpus: 0.50
    pids_limit: 100
    restart: "no"

  terminal:
    image: registry.example/injection-terminal:1.0.0
    user: "10002:10002"
    read_only: true
    tmpfs:
      - /tmp
      - /home/student
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    networks:
      - lab-network
    mem_limit: 256m
    cpus: 0.50
    pids_limit: 100
    restart: "no"

volumes:
  lab-data:

networks:
  lab-network:
    internal: true
```

Production implementation must additionally define health checks,
logging limits, image pinning, gateway routing, host-level firewall
policy, storage quotas, and the exact network permissions required by
the lab. The Lab Service should create these resources from trusted
templates rather than accepting this YAML from the browser.

## 20. Implementation Structure

A possible solution layout:

``` text
src/
├── Platform/
│   ├── Modules/
│   │   ├── Labs/
│   │   │   ├── Domain/
│   │   │   │   ├── LabInstance.cs
│   │   │   │   ├── LabDefinition.cs
│   │   │   │   └── LabLifecycleState.cs
│   │   │   ├── Application/
│   │   │   │   ├── StartLab/
│   │   │   │   ├── FinishLab/
│   │   │   │   └── GetLabStatus/
│   │   │   └── Infrastructure/
│   │   │       ├── LabInstanceRepository.cs
│   │   │       └── JobQueueRepository.cs
│   │   └── Assessment/
│   │       ├── Domain/
│   │       │   ├── ChallengeDefinition.cs
│   │       │   └── LabResult.cs
│   │       └── Application/
│   └── BackgroundWorker/
│       ├── JobPollingService.cs
│       ├── ProvisionLabHandler.cs
│       ├── FinalizeLabHandler.cs
│       └── CleanupLabHandler.cs
│
├── LabService/
│   ├── Contracts/
│   ├── Application/
│   │   ├── Provisioning/
│   │   ├── Finalization/
│   │   └── Cleanup/
│   ├── Docker/
│   │   ├── DockerResourceManager.cs
│   │   └── ResourceReconciler.cs
│   └── Security/
│
├── LabImages/
│   ├── Injection.Target/
│   │   ├── Controllers/
│   │   ├── Models/
│   │   ├── Data/
│   │   ├── Challenges/
│   │   ├── Views/
│   │   ├── wwwroot/
│   │   └── Dockerfile
│   ├── Injection.Terminal/
│   │   └── Dockerfile
│   └── Lab.Verifier/
│       ├── Sqlite/
│       ├── Contracts/
│       └── Dockerfile
│
└── Tests/
    ├── Platform.UnitTests/
    ├── LabService.IntegrationTests/
    ├── LabImages.Tests/
    └── LabLifecycle.EndToEndTests/
```

This is a logical layout. It should be adapted to the existing
repository and its agreed module boundaries rather than copied blindly.

## 21. Implementation Phases

### Phase 1 --- Domain and persistence

-   Define `LabDefinition`, `LabInstance`, lifecycle states, and result
    model.
-   Add PostgreSQL migrations.
-   Implement atomic job enqueue and claim.
-   Add idempotency constraints.
-   Add ownership authorization tests.

### Phase 2 --- Lab Service control boundary

-   Define authenticated internal contracts.
-   Implement operation allow-list.
-   Ensure Lab Service is the only Docker controller.
-   Implement resource labels and reconciliation.
-   Test Docker Engine unavailability and partial creation.

### Phase 3 --- First Target image

-   Create the ASP.NET Core MVC target.
-   Add SQLite database and deterministic seed data.
-   Implement the intentionally vulnerable SQL Injection search path.
-   Keep the vulnerability confined to the target image.
-   Build and pin a versioned image.

### Phase 4 --- Terminal and Gateway

-   Build a constrained terminal image.
-   Implement shared Gateway routing.
-   Bind every route to user identity and `LabInstanceId`.
-   Deny direct access to internal container ports.
-   Verify network isolation.

### Phase 5 --- Verification

-   Build the trusted verifier image.
-   Implement read-only SQLite access.
-   Validate marker, schema, row identity, and expected value.
-   Return a versioned structured result.
-   Test valid, invalid, missing, duplicate, and corrupted database
    states.

### Phase 6 --- Finalization and cleanup

-   Implement Finish API and expiry job.
-   Revoke access before stopping containers.
-   Stop target and terminal.
-   Verify before deleting the volume.
-   Persist result transactionally.
-   Cleanup only after durable result persistence.
-   Add retries and orphan reconciliation.

### Phase 7 --- Frontend experience

-   Show queued/provisioning/ready states.
-   Add Finish Lab & Verify confirmation.
-   Poll status with backoff.
-   Show Passed, NotPassed, or technical error.
-   Ensure the UI never claims success based only on the finish request.

### Phase 8 --- Security and resilience testing

-   Test cross-instance access denial.
-   Test Docker socket absence in lab containers.
-   Test host/platform network denial.
-   Test resource exhaustion limits.
-   Test duplicate finish and worker crash recovery.
-   Test cleanup failure and orphan reconciliation.
-   Run the isolation technology spike required by the broader threat
    model.

## 22. Acceptance Criteria

The MVP is not complete until all of the following are demonstrated:

### Provisioning

-   [ ] A learner can request a lab.
-   [ ] API returns `202 Accepted` without waiting for Docker
    provisioning.
-   [ ] Worker claims the job atomically.
-   [ ] Lab Service alone controls Docker.
-   [ ] Target and terminal are separate containers.
-   [ ] Every LabInstance receives its own network and data volume.
-   [ ] Lab becomes `Ready` only after health checks pass.

### Isolation

-   [ ] No lab container has Docker socket access.
-   [ ] No lab container can reach Platform PostgreSQL.
-   [ ] No cross-instance network or volume access is possible.
-   [ ] Direct database access is not exposed to the learner in the
    first SQLi challenge.
-   [ ] CPU, memory, process, and lifetime limits are enforced.

### Verification

-   [ ] Finish request is authorized and idempotent.
-   [ ] Access is revoked before final verification.
-   [ ] Target is stopped before database inspection.
-   [ ] Verifier uses a trusted image and read-only mount.
-   [ ] Expected record identity and final state are validated.
-   [ ] `NotPassed` is distinct from `VerificationError`.
-   [ ] Result is persisted before volume deletion.

### Cleanup

-   [ ] Cleanup removes all per-instance resources.
-   [ ] Cleanup failures remain visible and retryable.
-   [ ] Orphan resources can be discovered by labels.
-   [ ] Worker restart does not lose finalization progress.
-   [ ] A duplicate finish request cannot award duplicate points.

### User experience

-   [ ] Learner sees provisioning progress.
-   [ ] Learner can finish explicitly.
-   [ ] Expiry triggers the same finalization workflow.
-   [ ] Result appears automatically through status polling.
-   [ ] The UI does not show success until the persisted result is
    available.

## 23. Decisions, Assumptions, and Open Items

### 23.1 Decisions captured in this specification

  -----------------------------------------------------------------------
  ID                      Decision                Status
  ----------------------- ----------------------- -----------------------
  LAB-DEC-01              Use `LabInstanceId` as  Agreed
                          the environment         
                          identity                

  LAB-DEC-02              Use PostgreSQL-backed   Agreed direction
                          jobs for deferred       
                          lifecycle work in the   
                          MVP                     

  LAB-DEC-03              Keep lab execution      Existing platform
                          outside the Platform    constraint
                          API process             

  LAB-DEC-04              Lab Service is the sole Existing architecture
                          Docker control-plane    constraint
                          component               

  LAB-DEC-05              Use a separate Target   Agreed direction
                          and Terminal container  

  LAB-DEC-06              Use SQLite in the first Accepted with
                          target only if          qualification
                          challenge semantics are 
                          SQLite-compatible       

  LAB-DEC-07              Use a per-instance      Agreed direction
                          persistent volume for   
                          lab evidence            

  LAB-DEC-08              User-triggered Finish   Agreed
                          plus automatic          
                          verification and result 
                          display                 

  LAB-DEC-09              Expiry triggers the     Agreed
                          same finalization       
                          workflow                

  LAB-DEC-10              Verify before deleting  Agreed
                          the lab volume          

  LAB-DEC-11              No direct `psql` access Agreed
                          for the first SQLi      
                          challenge               

  LAB-DEC-12              Do not trust client- or Security requirement
                          target-reported success 
  -----------------------------------------------------------------------

### 23.2 Open decisions to resolve during implementation

1.  **SQLite dialect confirmation:** confirm that the first SQLi
    challenge is explicitly SQLite-based. If the learning objective is
    PostgreSQL exploitation, switch the lab database technology before
    writing payloads and verification code.
2.  **Terminal implementation:** confirm `ttyd` or select a custom
    PTY/WebSocket bridge.
3.  **Gateway implementation:** confirm how the existing Gateway routes
    authenticated HTTP and WSS traffic to the correct LabInstance.
4.  **Platform-to-Lab-Service control channel:** use the approved
    authenticated channel from the architecture ADR; do not expose
    Docker API publicly.
5.  **Timeout and resource limits:** set actual values after a
    resource/capacity test on the target deployment hardware.
6.  **Verification evidence:** decide whether final database state is
    sufficient for the MVP or whether the challenge must also prove the
    SQLi technique.
7.  **Retry and retention policy:** define maximum verifier retries,
    manual review behavior, and how long failed/technical-error volumes
    are retained.
8.  **Isolation gate:** complete the existing container/VM isolation
    spike before treating the lab boundary as production-secure.

### 23.3 Reconciliation with broader architecture documents

The current master architecture and threat model contain decisions and
open issues beyond this subsystem. In particular:

-   Preserve the Modular Monolith boundary for the Platform API.
-   Preserve the separate Lab Service as sole Docker controller.
-   Preserve the Ubuntu guest VM isolation boundary where required by
    ADR-001.
-   Preserve the existing frontend/backend technology decisions unless
    separately amended.
-   Do not interpret this document as resolving unrelated open items
    such as module count, API edge style, deployment provider, or
    concurrency targets.
-   Update the master architecture, ADR, and threat model after the
    relevant implementation decisions and isolation tests are accepted.

## 24. Final Architecture Summary

``` mermaid
flowchart TD
    A["Learner requests lab"] --> B["Platform API authorizes request"]
    B --> C["Create LabInstance + Provision job"]
    C --> D["Background Worker claims job"]
    D --> E["Lab Service provisions Docker resources"]
    E --> F["Target + Terminal + per-instance volume/network"]
    F --> G["Learner interacts with target"]
    G --> H{"Finish clicked or deadline reached?"}
    H -->|No| G
    H -->|Yes| I["Revoke access and stop containers"]
    I --> J["Trusted verifier reads SQLite read-only"]
    J --> K{"Expected state achieved?"}
    K -->|Yes| L["Persist Passed"]
    K -->|No| M["Persist NotPassed"]
    K -->|Technical issue| N["Preserve evidence; retry/manual review"]
    L --> O["Cleanup resources"]
    M --> O
    N --> P["Retry verification or operator review"]
    P --> J
    O --> Q["Frontend displays persisted result"]
```

The design separates four concerns:

1.  **Platform management:** identity, authorization, learning progress,
    job records, and results.
2.  **Lab orchestration:** controlled creation, monitoring, stopping,
    and removal of Docker resources.
3.  **Untrusted execution:** the vulnerable target and learner terminal,
    isolated per LabInstance.
4.  **Trusted assessment:** independent verification of final state
    before evidence is destroyed.

The central reliability invariant is:

> A lab's evidence volume must remain available until a trusted verifier
> has produced a valid result and that result has been durably committed
> to the platform database.

The central security invariant is:

> No learner-controlled process, target application, terminal, or
> browser request may directly control Docker, access platform data, or
> declare its own challenge success.
