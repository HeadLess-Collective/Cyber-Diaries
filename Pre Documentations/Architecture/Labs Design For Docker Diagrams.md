```mermaid
---
title: D1 — Images · Build Hierarchy
---
flowchart TB
    subgraph L0["Layer 0 · Common"]
        COMMON["Common Base<br/>Debian 13 slim<br/>bash · coreutils · ca-certificates<br/>non-root user · locale"]
    end

    subgraph L1["Layer 1 · Tooling"]
        TOOLING["Tooling Base<br/>curl · grep · tail · less<br/>jq · iproute2 · procps"]
    end

    subgraph L2["Layer 2 · Role Images"]
        RED["RedImage<br/>recon tooling"]
        BLUE["BlueImage<br/>log + DB inspection tooling"]
        DEV["DeveloperImage<br/>runtime + build/test tooling"]
    end

    subgraph TSIDE["Target Lineage"]
        VULAPP["VulAPP Image<br/>vulnerable source<br/>SQLi · XSS · OSCi"]
        TARGET["TargetApplication Image<br/>runtime + artifacts<br/>no learner shell"]
        DBIMG["DB Image<br/>engine + seeded schema"]
    end

    COMMON --> TOOLING
    TOOLING --> RED
    TOOLING --> BLUE
    TOOLING --> DEV
    VULAPP --> TARGET
    COMMON -.->|runtime base| TARGET

    Q1{{"OPEN · Tooling shared<br/>= tool leakage across roles?"}}
    Q2{{"OPEN · TargetApplication vs VulAPP<br/>duplicate or distinct?"}}
    TOOLING -.-> Q1
    TARGET -.-> Q2

    classDef base fill:#0f172a,stroke:#64748b,color:#e2e8f0
    classDef role fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef targ fill:#334155,stroke:#f59e0b,color:#f8fafc
    classDef open fill:#4c1d1d,stroke:#b08080,color:#f8fafc
    class COMMON,TOOLING base
    class RED,BLUE,DEV role
    class VULAPP,TARGET,DBIMG targ
    class Q1,Q2 open
```

```mermaid
---
title: D2 — Image to Container Mapping per Role Session
---
flowchart LR
    subgraph REDS["Red Session"]
        R1["RedImage<br/>→ terminal container"]
        R2["TargetApplication Image<br/>→ target container"]
        R3["DB Image<br/>→ db container"]
        R4["Gateway<br/>shared"]
    end

    subgraph BLUES["Blue Session"]
        B1["BlueImage<br/>→ terminal container"]
        B2["Evidence volume<br/>read-only"]
        B3["DB Image<br/>→ post-incident state"]
    end

    subgraph DEVS["Developer Session"]
        D1["DeveloperImage<br/>→ workspace container<br/>source + own app instance"]
        D2["Clean-room target<br/>transient · verification only"]
    end

    R1 -->|only route| R4 --> R2 --> R3
    B1 --> B2
    B1 --> B3
    D1 -->|submit diff| D2

    classDef ctr fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef vol fill:#0f172a,stroke:#64748b,color:#e2e8f0
    classDef tmp fill:#134e4a,stroke:#5f9e95,color:#f0fdfa
    class R1,R2,R3,R4,B1,B3,D1 ctr
    class B2 vol
    class D2 tmp
```

```mermaid
---
title: D3 — Storage · Volumes and Mount Scope
---
flowchart TB
    subgraph HOST["VM Guest Filesystem · outside containers"]
        DLOG["Docker log store<br/>/var/lib/docker/containers"]
        EVID["Per-instance evidence volume<br/>lab-{id}-data"]
    end

    subgraph TGT["Target Container"]
        APP["Vulnerable app"]
        DBV[("DBVolume<br/>database files")]
    end

    subgraph TERM["Terminal Container · learner"]
        WS["Workspace<br/>tmpfs · read-only rootfs"]
    end

    subgraph VER["Verifier Container · transient"]
        VRO[("Evidence mount<br/>READ-ONLY")]
    end

    SHARED{{"SharedVolume<br/>OPEN · scope undefined<br/>who mounts it writeable?"}}

    APP --> DBV
    APP -->|stdout/stderr| DLOG
    DLOG -->|read by Lab Service only| EVID
    EVID --> VRO
    WS -.->|no mount| DBV
    WS -.->|no mount| DLOG
    WS -.-> SHARED
    TGT -.-> SHARED

    DENY["DENY · learner writeable mount<br/>to DB files · logs · ground truth"]
    SHARED -.-> DENY

    classDef store fill:#0f172a,stroke:#64748b,color:#e2e8f0
    classDef ctr fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef open fill:#4c1d1d,stroke:#b08080,color:#f8fafc
    classDef deny fill:#3f1d1d,stroke:#b08080,color:#fee2e2
    class DLOG,EVID,DBV,VRO store
    class APP,WS ctr
    class SHARED open
    class DENY deny
```

```mermaid
---
title: D4 — Docker Logs · Evidence Capture Path
---
flowchart LR
    subgraph UNTRUSTED["Untrusted · inside containers"]
        L["Learner terminal"]
        A["Target app"]
        DECOY["Decoy Endpoint"]
    end

    subgraph GWC["Gateway Container · no learner shell"]
        GW["Request Logging<br/>method · path · payload · response<br/>timestamp · session id"]
    end

    subgraph DAEMON["Docker Daemon · VM side · outside container FS"]
        STDOUT["stdout / stderr capture<br/>append-only shipped stream"]
        GWLOG["Gateway log stream"]
    end

    subgraph CTRL["Lab Service · sole socket holder"]
        COLLECT["Evidence collector<br/>docker logs · read-only"]
    end

    L -->|only route| GW
    GW --> A
    L -.->|probe| DECOY
    DECOY -.-> A
    A --> STDOUT
    GW --> GWLOG
    STDOUT --> COLLECT
    GWLOG --> COLLECT

    classDef un fill:#3f1d1d,stroke:#b08080,color:#fee2e2
    classDef gw fill:#134e4a,stroke:#5f9e95,color:#f0fdfa
    classDef dm fill:#0f172a,stroke:#64748b,color:#e2e8f0
    classDef ct fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    class L,A,DECOY un
    class GW gw
    class STDOUT,GWLOG dm
    class COLLECT ct
```

```mermaid
---
title: D5 — Log Tamper Resistance · Fail Closed
---
flowchart TB
    RCE["Learner achieves RCE<br/>inside target container"]

    RCE --> T1["Attempt · edit already-shipped log lines"]
    RCE --> T2["Attempt · stop logging by killing process"]
    RCE --> T3["Attempt · read ground truth from container"]
    RCE --> T4["Attempt · reach other session logs"]

    T1 --> B1["BLOCKED<br/>stream lives on daemon side<br/>outside container filesystem"]
    T2 --> B2["DETECTED<br/>heartbeat + log-gap signal<br/>FAIL CLOSED · no points"]
    T3 --> B3["BLOCKED<br/>ground truth never enters<br/>untrusted zone"]
    T4 --> B4["BLOCKED<br/>per-instance network + labels<br/>no cross-session route"]

    B2 --> VERDICT["Verification verdict = FAIL or INCONCLUSIVE<br/>never PASS"]

    classDef threat fill:#3f1d1d,stroke:#b08080,color:#fee2e2
    classDef block fill:#1c3d2c,stroke:#6f9b7e,color:#dcfce7
    classDef out fill:#0f172a,stroke:#64748b,color:#e2e8f0
    class RCE,T1,T2,T3,T4 threat
    class B1,B2,B3,B4 block
    class VERDICT out
```

```mermaid
---
title: D6 — TeacherSystem · Routing by Evidence Type
---
flowchart TB
    SUBMIT["Learner submission"]
    ROLE{"Selected role"}

    SUBMIT --> ROLE

    ROLE -->|Developer| DEVT["DevTeacherSystem<br/>SOURCE-based evidence"]
    ROLE -->|Blue| BLUET["BlueTeacherSystem<br/>INCIDENT-based evidence"]
    ROLE -->|Red| REDT["RedTeacherSystem<br/>OUTCOME-based evidence"]

    DEVT --> DO["Oracle = executable behaviour<br/>clean-room replay"]
    BLUET --> BO["Oracle = answer key + seeded evidence<br/>key stays in trusted zone"]
    REDT --> RO["Oracle = security outcome in target<br/>gateway + daemon logs"]

    DO --> OUT["Dual output"]
    BO --> OUT
    RO --> OUT

    OUT --> V["Security verdict<br/>PASS / FAIL / INCONCLUSIVE"]
    OUT --> S["Technique score<br/>percentage · partial credit"]

    classDef sys fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef oracle fill:#134e4a,stroke:#5f9e95,color:#f0fdfa
    classDef out fill:#0f172a,stroke:#64748b,color:#e2e8f0
    class DEVT,BLUET,REDT sys
    class DO,BO,RO oracle
    class OUT,V,S out
```

```mermaid
---
title: D7 — DevTeacherSystem · Source-Based Validator
---
flowchart TB
    IN["Source Code · Repair"]

    subgraph STATIC["Static · ADVISORY · produces explanation"]
        P1["Ph1 / L1<br/>Pattern Detection"]
        P2["Ph2 / L2<br/>Structural Check"]
        P3["Ph3 / L3<br/>Semantic Check"]
        P4["Ph4 / L4<br/>Source-Level Consistency Check"]
    end

    subgraph DYNAMIC["Dynamic · GATES · produces verdict"]
        G1["Gate A<br/>Exploit blocked<br/>payload family"]
        G2["Gate B<br/>Legitimate function preserved"]
        G3["Gate C<br/>Environment integrity<br/>process · endpoint · binary"]
        G4["Gate D<br/>Clean-room replay<br/>pristine instance"]
    end

    IN --> P1 --> P2 --> P3 --> P4
    IN --> G4 --> G1
    G4 --> G2
    G4 --> G3

    P4 --> AGG["Ph5 / L5 · Aggregation"]
    G1 --> AGG
    G2 --> AGG
    G3 --> AGG

    AGG --> SEC["Security = Gate A AND B AND C AND D"]
    AGG --> TEC["Technique = weighted advisory score"]

    SEC --> FB["Feedback"]
    TEC --> FB

    classDef stat fill:#0f172a,stroke:#64748b,color:#e2e8f0
    classDef gate fill:#1c3d2c,stroke:#6f9b7e,color:#dcfce7
    classDef agg fill:#134e4a,stroke:#5f9e95,color:#f0fdfa
    class P1,P2,P3,P4 stat
    class G1,G2,G3,G4 gate
    class AGG,SEC,TEC,FB agg
```

```mermaid
---
title: D8 — BlueTeacherSystem · Incident-Based Validator
---
flowchart TB
    subgraph INPUTS["Inputs"]
        I1["Submitted Report"]
        I2["Security Telemetry"]
        I3["Learner Audit Trail"]
        I4["Ground Truth<br/>TRUSTED ZONE ONLY"]
    end

    subgraph PHASES["Phases"]
        P1["Ph1 / L1<br/>Pattern Detection · structured"]
        P2["Ph2 / L2<br/>Structural Check · evidence"]
        P3["Ph3 / L3<br/>Semantic Check · inference chain"]
        P4["Ph4 / L4<br/>Response Validation"]
        P5["Ph5 / L5<br/>Investigation Consistency"]
        P6["Ph6 / L6<br/>Aggregation"]
    end

    I1 --> P1
    I2 --> P2
    I3 --> P5
    I4 --> P3

    P1 --> P2 --> P3 --> P4 --> P5 --> P6

    P6 --> SEC["Security verdict<br/>PASS / FAIL / INCONCLUSIVE"]
    P6 --> TEC["Technique score<br/>per inference step"]

    Q1{{"OPEN · Ph4 Response Validation<br/>no HTTP response exists<br/>define or remove"}}
    P4 -.-> Q1

    Q2{{"ADVISORY ONLY · audit trail<br/>opened file ≠ understood"}}
    P5 -.-> Q2

    classDef inp fill:#0f172a,stroke:#64748b,color:#e2e8f0
    classDef ph fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef out fill:#134e4a,stroke:#5f9e95,color:#f0fdfa
    classDef open fill:#4c1d1d,stroke:#b08080,color:#f8fafc
    class I1,I2,I3,I4 inp
    class P1,P2,P3,P4,P5,P6 ph
    class SEC,TEC out
    class Q1,Q2 open
```

```mermaid
---
title: D9 — RedTeacherSystem · Outcome-Based Validator
---
flowchart TB
    subgraph INPUTS["Inputs"]
        I1["Exploitation Attempt<br/>gateway capture"]
        I2["Attack Environment"]
        I3["Evidence Sources<br/>daemon logs"]
        I4["Ground Truth<br/>TRUSTED ZONE ONLY"]
    end

    subgraph PHASES["Phases"]
        P1["Ph1 / L1<br/>Objective Validation<br/>GATE"]
        P2["Ph2 / L2<br/>Technique Evidence"]
        P3["Ph3 / L3<br/>Evidence Validation<br/>authenticity"]
        P4["Ph4 / L4<br/>Aggregation"]
    end

    I1 --> P1
    I2 --> P2
    I3 --> P3
    I4 --> P1

    P1 -->|objective NOT achieved| FAIL["FAIL · short-circuit"]
    P1 -->|objective achieved| P2 --> P3 --> P4

    P4 --> SEC["Security verdict"]
    P4 --> TEC["Technique score"]

    SEC --> CASE["Objective achieved<br/>but wrong technique<br/>= PASS outcome · FAIL technique"]

    classDef inp fill:#0f172a,stroke:#64748b,color:#e2e8f0
    classDef ph fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef gate fill:#1c3d2c,stroke:#6f9b7e,color:#dcfce7
    classDef fail fill:#3f1d1d,stroke:#b08080,color:#fee2e2
    classDef out fill:#134e4a,stroke:#5f9e95,color:#f0fdfa
    class I1,I2,I3,I4 inp
    class P2,P3,P4 ph
    class P1 gate
    class FAIL fail
    class SEC,TEC,CASE out
```

```mermaid
---
title: D10 — Aggregation Model · Gates vs Weighted Advisory
---
flowchart TB
    subgraph WRONG["Rejected · weighted average of everything"]
        W1["Static L1 = 20%"]
        W2["Static L2 = 20%"]
        W3["Static L3 = 20%"]
        W4["Dynamic L4 = 0% FAIL"]
        W5["Consistency = 20%"]
        W1 --> WSUM["Total 80% → PASS"]
        W2 --> WSUM
        W3 --> WSUM
        W4 --> WSUM
        W5 --> WSUM
        WSUM --> WBAD["Broken fix passes"]
    end

    subgraph RIGHT["Adopted · gate conjunction + advisory score"]
        G1["Gate A"]
        G2["Gate B"]
        G3["Gate C"]
        A1["Advisory 1"]
        A2["Advisory 2"]

        G1 --> AND["AND"]
        G2 --> AND
        G3 --> AND
        AND --> SEC["Security verdict · binary"]

        A1 --> WS["weighted"]
        A2 --> WS
        WS --> TEC["Technique score · percentage"]
    end

    WBAD -.->|replaced by| RIGHT

    classDef bad fill:#3f1d1d,stroke:#b08080,color:#fee2e2
    classDef gate fill:#1c3d2c,stroke:#6f9b7e,color:#dcfce7
    classDef adv fill:#0f172a,stroke:#64748b,color:#e2e8f0
    classDef out fill:#134e4a,stroke:#5f9e95,color:#f0fdfa
    class W1,W2,W3,W4,W5,WSUM,WBAD bad
    class G1,G2,G3,AND gate
    class A1,A2,WS adv
    class SEC,TEC out
```

```mermaid
---
title: D11 — ResourcePolicy
---
flowchart TB
    RP["ResourcePolicy"]

    RP --> VM["VM budget<br/>~4 GB total"]
    RP --> PER["Per-container limits"]
    RP --> LIFE["Lifecycle limits"]
    RP --> CONC["Concurrency"]

    PER --> M["memory 1.5 GB<br/>memory-swap 1.5 GB"]
    PER --> C["cpus 1 vCPU"]
    PER --> P["pids-limit 256"]
    PER --> RO["read-only rootfs<br/>+ tmpfs /tmp"]

    LIFE --> D1["default session 60 min"]
    LIFE --> D2["max session 120 min"]
    LIFE --> D3["reaper · orphan cleanup"]

    CONC --> N1["2 concurrent sessions"]
    CONC --> N2["3rd request → queue"]

    M --> ENF["Enforced by cgroups<br/>not by application code"]
    C --> ENF
    P --> ENF

    classDef pol fill:#134e4a,stroke:#5f9e95,color:#f0fdfa
    classDef lim fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef enf fill:#0f172a,stroke:#64748b,color:#e2e8f0
    class RP,VM,PER,LIFE,CONC pol
    class M,C,P,RO,D1,D2,D3,N1,N2 lim
    class ENF enf
```

```mermaid
---
title: D12 — NetworkPolicy
---
flowchart TB
    NP["NetworkPolicy"]

    NP --> ISO["Per-instance internal network<br/>--internal · no default route · no DNS"]
    NP --> PATH["Gateway = only supported access path"]
    NP --> EGRESS["Egress denial"]
    NP --> CROSS["Cross-session denial"]

    EGRESS --> E1["DENY internet"]
    EGRESS --> E2["DENY university network"]
    EGRESS --> E3["DENY Windows host"]
    EGRESS --> E4["DENY metadata endpoint"]

    CROSS --> X1["DENY container ↔ container<br/>across LabInstances"]
    CROSS --> X2["Shared volume = covert channel<br/>NetworkPolicy alone insufficient"]

    PATH --> P1["Authenticate → authorize<br/>→ route to correct lab endpoint"]
    PATH --> P2["Learner network ≠ target network<br/>gateway bridges both"]
    PATH --> P3["HTTP inside lab<br/>TLS terminates at gateway"]

    classDef pol fill:#134e4a,stroke:#5f9e95,color:#f0fdfa
    classDef deny fill:#3f1d1d,stroke:#b08080,color:#fee2e2
    classDef rule fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    class NP,ISO,PATH,EGRESS,CROSS pol
    class E1,E2,E3,E4,X1,X2 deny
    class P1,P2,P3 rule
```

```mermaid
---
title: D13 — VulnerabilityContinuity · SQLi → XSS → OSCi
---
flowchart LR
    V1["1 · SQLi<br/>query manipulation"]
    V2["2 · XSS<br/>stored payload written via SQLi"]
    V3["3 · OSCi<br/>command execution"]

    V1 -->|"write payload into DB"| V2
    V2 -->|"fires in admin browser<br/>session theft"| V3

    V1 --> CAP1["Capability · data read/write"]
    V2 --> CAP2["Capability · act as admin"]
    V3 --> CAP3["Capability · server RCE"]

    CAP1 --> MON["Monotonic escalation<br/>each step gains capability"]
    CAP2 --> MON
    CAP3 --> MON

    V3 --> INC["Incident · data leak<br/>root cause = SQLi"]

    classDef vuln fill:#3f1d1d,stroke:#b08080,color:#fee2e2
    classDef cap fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef out fill:#134e4a,stroke:#5f9e95,color:#f0fdfa
    class V1,V2,V3 vuln
    class CAP1,CAP2,CAP3 cap
    class MON,INC out
```

```mermaid
---
title: D14 — Trust Zones and Boundaries
---
flowchart TB
    subgraph Z1["Trusted · Windows Host"]
        FE["Next.js frontend"]
        API["Platform API · Modular Monolith"]
        PG[("PostgreSQL · Ground Truth · AuditLog")]
        BW["Background Worker"]
    end

    subgraph Z2["Semi-trusted · VirtualBox Debian Guest"]
        LS["Lab Service · sole Docker socket holder"]
        DE["Docker Engine"]
        GW["Gateway"]
        LOGSTORE["Daemon log store"]
    end

    subgraph Z3["Untrusted · Lab Containers"]
        TERM["Terminal · learner shell"]
        TGT["Target · vulnerable app"]
        DBC["DB container"]
    end

    BROWSER["Learner browser"]

    BROWSER -->|TB-01 HTTPS| FE
    FE -->|TB-02 REST| API
    API -->|TB-03 queries| PG
    API -->|TB-04 restricted control channel| LS
    BW -->|cleanup| LS
    BROWSER -->|WSS via gateway| GW
    GW --> TERM
    LS -->|TB-05 create · limit · destroy| DE
    DE --> TERM
    DE --> TGT
    DE --> DBC
    TGT --> LOGSTORE
    LOGSTORE --> LS

    TERM -.->|TB-06 DENY| Z1
    TERM -.->|TB-07 DENY cross-session| Z3

    classDef trust fill:#1c3d2c,stroke:#6f9b7e,color:#dcfce7
    classDef semi fill:#3d3419,stroke:#b0a080,color:#fef9c3
    classDef un fill:#3f1d1d,stroke:#b08080,color:#fee2e2
    class FE,API,PG,BW trust
    class LS,DE,GW,LOGSTORE semi
    class TERM,TGT,DBC un
```

```mermaid
---
title: D15 — Control Plane Separation · Sole Socket Holder
---
flowchart TB
    subgraph PLAT["Platform · no Docker SDK reference"]
        API["Platform API"]
        WORKER["Background Worker"]
    end

    subgraph LABPLANE["Lab Control Plane"]
        LS["Lab Service<br/>Docker SDK allowed here only"]
        SOCK["Docker socket"]
        DE["Docker Engine"]
    end

    subgraph EXEC["Untrusted Execution"]
        TGT["Target"]
        TERM["Terminal"]
        VER["Verifier · transient"]
    end

    API -->|allow-listed command| LS
    WORKER -->|allow-listed command| LS
    LS --> SOCK --> DE
    DE --> TGT
    DE --> TERM
    DE --> VER

    API -.->|DENY direct socket| SOCK
    WORKER -.->|DENY second socket holder| SOCK
    TERM -.->|DENY socket mount| SOCK

    RULE["Structural invariant<br/>reject any PR adding Docker reference<br/>to Platform or Worker projects"]
    RULE -.-> PLAT

    C1["Docker settings derived from<br/>trusted lab definitions only"]
    C2["Never from user-supplied<br/>Docker parameters"]
    LS --> C1 --> C2

    classDef plat fill:#1c3d2c,stroke:#6f9b7e,color:#dcfce7
    classDef ctrl fill:#134e4a,stroke:#5f9e95,color:#f0fdfa
    classDef un fill:#3f1d1d,stroke:#b08080,color:#fee2e2
    classDef rule fill:#0f172a,stroke:#64748b,color:#e2e8f0
    class API,WORKER plat
    class LS,SOCK,DE ctrl
    class TGT,TERM,VER un
    class RULE,C1,C2 rule
```

```mermaid
---
title: D16 — LabInstance Provisioning Sequence
---
sequenceDiagram
    autonumber
    participant L as Learner
    participant FE as Frontend
    participant API as Platform API
    participant PG as PostgreSQL
    participant W as Background Worker
    participant LS as Lab Service
    participant DE as Docker Engine
    participant GW as Gateway

    L->>FE: Request lab
    FE->>API: POST lab session
    API->>API: Authenticate + authorize
    API->>PG: Capacity check
    alt capacity full
        API-->>FE: 202 queued · position
    else capacity available
        API->>PG: Create LabInstance + Provision job
        API-->>FE: 202 Accepted · LabInstanceId
        W->>PG: Claim job atomically
        W->>LS: Provision LabInstance
        LS->>DE: Create internal network
        LS->>DE: Create per-instance volume
        LS->>DE: Create target container
        LS->>DE: Create terminal container
        LS->>DE: Apply limits + hardening
        LS->>GW: Register route
        DE-->>LS: Resources ready
        LS-->>W: Provisioned
        W->>PG: LabInstance = Ready
        FE->>GW: Open lab · WSS
        GW->>GW: Verify session authorization
        GW-->>L: Terminal + target reachable
    end
```

```mermaid
---
title: D17 — Job State Machine · PostgreSQL Backed
---
stateDiagram-v2
    [*] --> Pending: job created
    Pending --> Claimed: worker claims atomically
    Claimed --> Running: execution starts
    Running --> Succeeded: result recorded
    Running --> Failed: classified error
    Failed --> Pending: retry · attempt < max
    Failed --> Dead: attempt = max
    Claimed --> Pending: lease expired · reclaim
    Running --> Pending: worker lost · lease timeout
    Succeeded --> [*]
    Dead --> [*]

    note right of Claimed
        JobId · LabSessionId · WorkerId
        CorrelationId · attempt number
        start/finish · outcome · error code
    end note

    note right of Dead
        No points awarded
        Partial resources cleaned
    end note
```

```mermaid
---
title: D18 — LabInstance Lifecycle
---
stateDiagram-v2
    [*] --> Requested
    Requested --> Queued: capacity full
    Queued --> Provisioning: slot free
    Requested --> Provisioning: slot free
    Provisioning --> Ready: network + volume + containers
    Provisioning --> Failed: provisioning error
    Ready --> Active: learner connects via gateway
    Active --> Verifying: submission
    Verifying --> Active: FAIL · retry allowed
    Verifying --> Completed: PASS
    Active --> Expired: 60 / 120 min
    Active --> Abandoned: heartbeat lost
    Completed --> Destroying
    Expired --> Destroying
    Abandoned --> Destroying
    Failed --> Destroying: partial cleanup
    Destroying --> Destroyed: containers + network + volume removed
    Destroyed --> [*]

    note right of Verifying
        Verifier container spawned
        read-only evidence mount
        destroyed after verdict
    end note
```

```mermaid
---
title: D19 — Domain Model · Labs · Sessions · Jobs · Attempts
---
erDiagram
    LabDefinition ||--o{ LabSession : "instantiated as"
    LabDefinition ||--o{ LabTask : "defines"
    LabSession ||--|| LabInstance : "realized by"
    LabSession ||--o{ Attempt : "has"
    LabInstance ||--o{ Job : "lifecycle work"
    LabInstance ||--o{ Evidence : "produces"
    Attempt ||--o| VerificationResult : "yields"
    LabTask ||--o{ VerificationRule : "governed by"
    LabInstance ||--o{ DockerResource : "owns"

    LabDefinition {
        uuid LabDefinitionId PK
        string Category
        string ImageDigest
        string VulnChain
        int SchemaVersion
    }
    LabSession {
        uuid LabSessionId PK
        uuid UserId FK
        string SelectedRole
        string Difficulty
        string Status
        datetime ExpiresAt
    }
    LabInstance {
        uuid LabInstanceId PK
        string NetworkName
        string VolumeName
        string State
    }
    Job {
        uuid JobId PK
        string JobType
        string State
        int AttemptNumber
        uuid WorkerId
        uuid CorrelationId
        string ErrorCode
    }
    Attempt {
        uuid AttemptId PK
        int AttemptNumber
        datetime SubmittedAt
    }
    Evidence {
        uuid EvidenceId PK
        string Source
        string Payload
        datetime CapturedAt
    }
    VerificationResult {
        uuid ResultId PK
        string SecurityVerdict
        float TechniqueScore
        string Feedback
        string SourceId
    }
    VerificationRule {
        uuid RuleId PK
        string GateType
        int RuleVersion
    }
    DockerResource {
        string ResourceName PK
        string ResourceRole
        string LabelSet
    }
```

```mermaid
---
title: D20 — Resource Naming and Labels
---
flowchart TB
    ID["LabInstanceId<br/>generated · normalized<br/>never raw user input"]

    ID --> N1["lab-{id}-target"]
    ID --> N2["lab-{id}-terminal"]
    ID --> N3["lab-{id}-network"]
    ID --> N4["lab-{id}-data"]
    ID --> N5["lab-{id}-verifier"]

    N1 --> LBL["Docker labels on every resource"]
    N2 --> LBL
    N3 --> LBL
    N4 --> LBL
    N5 --> LBL

    LBL --> L1["com.cyberdiaries.managed = true"]
    LBL --> L2["com.cyberdiaries.lab-instance-id"]
    LBL --> L3["com.cyberdiaries.lab-definition-id"]
    LBL --> L4["com.cyberdiaries.resource-role"]
    LBL --> L5["com.cyberdiaries.created-at"]

    L1 --> U1["Reconciliation<br/>live resources ↔ DB records"]
    L2 --> U2["Orphan cleanup<br/>no active owner"]
    L3 --> U3["Audit and tracing<br/>which definition created this"]

    classDef id fill:#134e4a,stroke:#5f9e95,color:#f0fdfa
    classDef name fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef lbl fill:#0f172a,stroke:#64748b,color:#e2e8f0
    class ID,LBL id
    class N1,N2,N3,N4,N5 name
    class L1,L2,L3,L4,L5,U1,U2,U3 lbl
```

```mermaid
---
title: D21 — Verifier Container · Transient Isolation
---
flowchart LR
    subgraph PERSIST["Per LabInstance · persistent"]
        TGT["Target container"]
        TERM["Terminal container"]
        VOL[("Per-instance volume")]
        NET["Internal network"]
    end

    subgraph SHARED["Shared · outside per-lab count"]
        GW["Gateway"]
        LS["Lab Service"]
        DE["Docker Engine"]
    end

    subgraph TEMP["Transient · finalization only"]
        VER["Verifier container<br/>read-only evidence mount<br/>no Docker control<br/>destroyed after verdict"]
    end

    VOL -->|READ-ONLY| VER
    LS -->|spawn| VER
    VER -->|structured result| LS
    LS -->|destroy| VER

    TERM -.->|DENY route| VER
    VER -.->|no socket| DE

    classDef per fill:#1e293b,stroke:#94a3b8,color:#f1f5f9
    classDef shr fill:#0f172a,stroke:#64748b,color:#e2e8f0
    classDef tmp fill:#134e4a,stroke:#5f9e95,color:#f0fdfa
    class TGT,TERM,VOL,NET per
    class GW,LS,DE shr
    class VER tmp
```

```mermaid
---
title: D22 — Full Container Topology per LabInstance
---
flowchart TB
    subgraph WIN["Windows Host · trusted"]
        API["Platform API"]
        PG[("PostgreSQL")]
        BW["Background Worker"]
    end

    subgraph VMG["VirtualBox Debian Guest · semi-trusted"]
        LS["Lab Service"]
        DE["Docker Engine"]
        GWS["Gateway · shared"]

        subgraph INST["LabInstance · lab-{id}"]
            subgraph NETI["Internal network · no egress"]
                TGT["Target container<br/>VulAPP + runtime"]
                TERM["Terminal container<br/>Red / Blue / Dev image"]
                DBC["DB container"]
            end
            VOL[("lab-{id}-data")]
            VERT["Verifier · transient"]
        end
    end

    LEARN["Learner browser"]

    LEARN -->|HTTPS| API
    API --> PG
    API -->|control channel| LS
    BW -->|cleanup| LS
    LEARN -->|WSS| GWS
    GWS --> TERM
    GWS --> TGT
    LS --> DE
    DE --> TGT
    DE --> TERM
    DE --> DBC
    DE --> VERT
    TGT --> DBC
    TGT --> VOL
    VOL -->|read-only| VERT

    TERM -.->|DENY egress| OUT["internet · university · Windows host"]
    TERM -.->|DENY cross-instance| OTHER["other LabInstance"]

    classDef trust fill:#1c3d2c,stroke:#6f9b7e,color:#dcfce7
    classDef semi fill:#3d3419,stroke:#b0a080,color:#fef9c3
    classDef un fill:#3f1d1d,stroke:#b08080,color:#fee2e2
    classDef store fill:#0f172a,stroke:#64748b,color:#e2e8f0
    classDef tmp fill:#134e4a,stroke:#5f9e95,color:#f0fdfa
    class API,PG,BW trust
    class LS,DE,GWS semi
    class TGT,TERM,DBC un
    class VOL store
    class VERT tmp
```