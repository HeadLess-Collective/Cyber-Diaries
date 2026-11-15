# Cyber Diaries — Isolated Cyber Range Architecture

## 1. القرار المعماري الأساسي

هنبني النظام على مبدأ:

Assume Breach — Defense in Depth

كل Lab Instance نتعامل معاه على إنه نظام مخترق بالفعل، والمستخدم الذي بداخله لديه القدرة على تنفيذ أوامر هجومية، حتى لو حصل على Root داخل الـ Container.

المطلوب أن تظل جميع صلاحياته محصورة داخل حدود الـ Lab، ولا تتحول إلى صلاحيات على Docker Host أو VM أو باقي المنصة.

# Cyber Range Architecture

Control Plane

Trusted Environment

Backend APIs

Worker Services

PostgreSQL

Job Queue

Data Plane

Untrusted Environment

Lab Containers

Vulnerable Apps

User Terminal

Lab Networks

Security Principle

الـ Control Plane يتحكم في الـ Labs، لكن الـ Labs لا تتحكم في الـ Control Plane.

- الـ Control Plane مسؤول عن إنشاء الجلسات وإدارتها والتحقق من النتائج.
    
- الـ Data Plane مسؤول فقط عن تشغيل بيئة التدريب.
    
- لا يوجد اتصال مباشر من Lab Containers إلى قواعد بيانات المنصة.
    
- لا يوجد Docker Socket متاح لأي Container غير موثوق.
    
- الـ Backend لا ينفذ Docker Commands مباشرة داخل Request Lifecycle.
    
- لا نستخدم Message Broker؛ جميع المهام الخلفية تُدار من خلال PostgreSQL.
    

## 2. High-Level System Architecture

```
                    ┌──────────────────────────────┐
                    │           STUDENT            │
                    │       Browser / Desktop      │
                    └──────────────┬───────────────┘
                                   │
                              HTTPS / WSS
                                   │
                    ┌──────────────▼───────────────┐
                    │          FRONTEND            │
                    │                              │
                    │  - Authentication            │
                    │  - Lab Catalog               │
                    │  - Lab Workspace             │
                    │  - Web Terminal              │
                    │  - Flag Submission           │
                    │  - Timer & Progress          │
                    └──────────────┬───────────────┘
                                   │
                              HTTPS / REST
                                   │
                    ┌──────────────▼───────────────┐
                    │       API GATEWAY / WAF      │
                    │                              │
                    │  - TLS Termination           │
                    │  - Rate Limiting             │
                    │  - JWT Validation            │
                    │  - Request Filtering         │
                    └──────────────┬───────────────┘
                                   │
             ┌─────────────────────▼──────────────────────┐
             │                BACKEND API                 │
             │             ASP.NET Core                   │
             │                                            │
             │  ┌──────────────────────────────────────┐  │
             │  │         Application Services         │  │
             │  │                                      │  │
             │  │  - Lab Session Service               │  │
             │  │  - Lab Management Service            │  │
             │  │  - Submission Service                │  │
             │  │  - Progress & Scoring Service        │  │
             │  │  - Audit Service                     │  │
             │  └──────────────────┬───────────────────┘  │
             │                     │                      │
             └─────────────────────┼──────────────────────┘
                                   │
                                   ▼
             ┌───────────────────────────────────────────┐
             │                POSTGRESQL                 │
             │                                           │
             │  - Users                                  │
             │  - Lab Sessions                           │
             │  - Submissions                            │
             │  - Scores                                 │
             │  - Audit Events                           │
             │  - Lab Templates                          │
             │  - Worker Jobs (DATABASE JOB QUEUE)       │
             │                                           │
             └──────────────────────┬────────────────────┘
                                    │
                             Job Polling
                                    │
                    ┌───────────────▼────────────────┐
                    │         WORKER SERVICES        │
                    │                                │
                    │  Lab Lifecycle Worker          │
                    │  - Start / Stop                │
                    │  - Termination                 │
                    │  - Provisioning                │
                    │                                │
                    │  Verification Worker           │
                    │  - Check Lab State             │
                    │  - Evaluate Conditions         │
                    │                                │
                    │  Expiration Worker             │
                    │  - TTL Monitoring              │
                    │  - Timeout Handling            │
                    │                                │
                    │  Cleanup Worker                │
                    │  - Resource Cleanup            │
                    └───────────────┬────────────────┘
                                    │
                          Authenticated Commands
                                    │
                    ┌───────────────▼────────────────┐
                    │       LAB MANAGEMENT AGENT     │
                    │         On Lab VM Host         │
                    │                                │
                    │  - Validate Commands           │
                    │  - Validate Lab Templates      │
                    │  - Docker Lifecycle Operations │
                    │  - Resource Enforcement        │
                    │  - Network Provisioning        │
                    └───────────────┬────────────────┘
                                    │
                              Docker Engine API
                                    │
             ┌──────────────────────▼──────────────────────┐
             │                  LAB HOST VM                │
             │                                             │
             │  ┌───────────────────────────────────────┐  │
             │  │           SECURITY BOUNDARY           │  │
             │  │                                       │  │
             │  │  - Dedicated Kernel / VM              │  │
             │  │  - Host Firewall                      │  │
             │  │  - User Namespace                     │  │
             │  │  - gVisor Runtime                     │  │
             │  │  - Resource Quotas                    │  │
             │  │                                       │  │
             │  │  ┌─────────────────────────────────┐  │  │
             │  │  │      SESSION NETWORKS           │  │  │
             │  │  │                                 │  │  │
             │  │  │  Session A    Session B         │  │  │
             │  │  │  ┌────────┐  ┌────────┐         │  │  │
             │  │  │  │ Lab A  │  │ Lab B  │         │  │  │
             │  │  │  └────────┘  └────────┘         │  │  │
             │  │  └─────────────────────────────────┘  │  │
             │  └───────────────────────────────────────┘  │
             └─────────────────────────────────────────────┘
```

## 3. Infrastructure Isolation

Critical Security Boundary

نحتفظ بنفس قرار تخصيص Lab VM مستقلة عن Control VM وDatabase VM.

```
                  PHYSICAL SERVER
                         │
                         ▼
                 HYPERVISOR LAYER
                         │
       ┌─────────────────┼─────────────────┐
       │                 │                 │
       ▼                 ▼                 ▼
  CONTROL VM          LAB VM           DATABASE VM
       │                 │                 │
  Backend API       Docker Engine       PostgreSQL
  Workers           gVisor              Persistent Data
  API Gateway       Lab Containers
                    Lab Networks
       │                 │
       └──── Management ─┘
             Network
```

التوصيات:

1. لا تضع Backend وDatabase وDocker Engine على نفس VM.
    
2. لا تسمح للـ Lab VM بالاتصال بالـ Database VM.
    
3. لا تسمح للـ Lab VM بالاتصال بـ Hypervisor Management Interface.
    
4. لا تعرض SSH الخاص بالـ Lab VM للإنترنت.
    
5. استخدم Firewall على مستوى Hypervisor أو الشبكة.
    
6. استخدم VM منفصلة لمجموعات اللابات ذات مستويات الخطورة المختلفة.
    

السبب: Docker Containers تشترك في Kernel الخاص بالـ Host VM، وبالتالي لا يكفي الاعتماد على Docker وحده لمقاومة Kernel-Level Exploits.

## 4. Container Runtime Isolation

التوصية الأساسية هي gVisor (`runsc`)، مع تقييم Kata Containers للابات عالية الخطورة أو التي تتطلب Kernel-level operations.

[Notes about gVisor - L](https://images.openai.com/static-rsc-4/SYsrrJ2WP6WSVBdO3riiaQxYt3uedUYUKLKF4k-P_fzIwRXT-I2vWFyx2MDgS7orFpd5VKxgXLOkD2fkq8e6AFxSbc9CsIkvZQf7KEk5uPWItL1xX2QBeA759uGXc6Sysm1bURvWQPOoLEAk8XgqH2DI_ROJpkdFMoKPnIh68kk?purpose=inline)

gVisor

طبقة وسيطة تعترض وتنفذ عددًا كبيرًا من System Calls داخل Sentry بدل تمريرها مباشرة إلى Kernel الخاص بالـ VM.

[Kata Containers | Confidential Computing Notes](https://images.openai.com/static-rsc-4/Hb1iXU0HadV3_QeXmgjubt6vegi45BaBOXIuhfvTbaP1B9LjbQe_LLTVIZ0Fr5cDJ-AoI33nwREaK6CMyN5SAe5Rmg49PdPL3PGsX-uyHtldUr6JOkxA_6yei0HKTOsau-4d2Vz8ZcYg6jKjA0AZdVqhQlMwPGBK5EgouI3X7UI?purpose=inline)

Kata Containers

توفر VM خفيفة لكل مجموعة Containers، وبالتالي تضيف حد عزل أقوى من مشاركة Kernel مباشرة.

|الخاصية|runc|gVisor|Kata|
|---|---|---|---|
|Container isolation|أساسي|أقوى|VM boundary|
|Kernel sharing|نعم|Sentry intercepts syscalls|Guest kernel|
|Compatibility|مرتفعة|تحتاج اختبارًا|تحتاج اختبارًا|
|Performance overhead|أقل|متوسط|غالبًا أعلى|
|مناسب للـ Vulnerable Labs|مع دفاعات إضافية|جيد جدًا|ممتاز للعزل الأعلى|

الاختيار: gVisor كـ Baseline، وKata للـ Labs عالية الخطورة عند الحاجة.

## 5. Container Hardening

كل Container يتم إنشاؤه وفق Security Profile ثابت.

|الإعداد|القيمة|
|---|---|
|Privileged Mode|Disabled|
|Capabilities|Drop ALL|
|No New Privileges|Enabled|
|Root Filesystem|Read-only where possible|
|PID Limit|80–100|
|Memory|512 MB كبداية|
|CPU|0.5–1 Core|
|Swap|محدود|
|Host PID|Disabled|
|Host Network|Disabled|
|Host IPC|Disabled|
|Host Devices|Not mounted|
|Docker Socket|Never mounted|
|Host Volumes|Never mounted|
|Restart Policy|No|
|Container Logging|Bounded|

مثال Baseline:

```
docker run -d \
  --name lab-session-123 \
  --runtime=runsc \
  --network lab-net-123 \
  --read-only \
  --cap-drop=ALL \
  --security-opt=no-new-privileges:true \
  --pids-limit=80 \
  --memory=512m \
  --memory-swap=512m \
  --cpus=0.5 \
  --restart=no \
  --user=10001:10001 \
  --tmpfs /tmp:rw,nosuid,nodev,noexec,size=32m \
  --log-driver=json-file \
  --log-opt max-size=10m \
  --log-opt max-file=2 \
  vulnerable-lab@sha256:IMAGE_DIGEST
```

هذا مثال Baseline وليس إعدادًا ثابتًا لكل Lab. بعض التطبيقات تحتاج صلاحيات أو مسارات قابلة للكتابة، وتُمنح هذه الاستثناءات لكل Template على حدة.

قواعد أساسية:

- لا تستخدم `--privileged`.
    
- لا تستخدم `--network host`.
    
- لا تستخدم `--pid host`.
    
- لا تمرر Docker Socket.
    
- لا تستخدم Bind Mount لمسارات Host.
    
- لا تسمح للمستخدم بتحديد Docker Arguments.
    
- لا تعتمد على `noexec` وحده لمنع تنفيذ الأدوات.
    

## 6. Network Isolation — Zero Egress

المطلوب منع:

1. الإنترنت.
    
2. الوصول إلى Host VM.
    
3. الوصول إلى Control VM.
    
4. الوصول إلى Database.
    
5. الوصول إلى Containers لمستخدمين آخرين.
    
6. Docker Management API.
    
7. استخدام اللاب كنقطة انطلاق لهجمات على الشبكات الداخلية.
    

### 6.1 Dedicated Network per Session

```
docker network create \
  --driver bridge \
  --internal \
  lab-session-123
```

كل Session تحصل على Network مستقلة.

إذا كان اللاب مكوّنًا من Web Server وDatabase وAttacker Machine، يمكن السماح لهذه الحاويات بالتواصل داخل شبكة الجلسة نفسها فقط.

### 6.2 Host Firewall

لا تعتمد على `internal: true` وحده.

طبّق Default Deny على Forwarded Traffic، مع السماح فقط بالاتصالات الضرورية.

كذلك:

- منع الوصول إلى Host IPs وManagement Interfaces.
    
- منع الوصول إلى الشبكات الخاصة الأخرى.
    
- منع الوصول إلى Cloud Metadata Services.
    
- منع IPv6 Egress إذا لم توجد سياسة مكافئة.
    
- منع DNS Egress إلى Resolver خارجي.
    
- منع NAT وRouting غير المطلوب.
    
- مراجعة قواعد Docker-generated iptables/nftables.
    

### 6.3 منع التواصل بين Sessions

```
Session A ──X──> Session B
Session A ──X──> Lab Host
Session A ──X──> Control VM
Session A ──X──> Internet
```

اختبر TCP وUDP وIPv4 وIPv6، وليس مجرد `ping`.

## 7. Lab Access Isolation

المستخدم ممنوع من الإنترنت ومن الوصول إلى الخدمات الداخلية، لكنه يجب أن يستطيع التفاعل مع Lab.

الحل هو Controlled Access Channel.

### Web-based Labs

- SQL Injection.
    
- XSS.
    
- Authentication Bypass.
    
- Vulnerable REST API.
    

يتم الوصول إليها عبر Reverse Proxy أو Lab Gateway.

### Terminal-based Labs

- Linux Command Line.
    
- Network Enumeration.
    
- Linux Privilege Escalation.
    
- Basic Penetration Testing.
    

يتم توفير Terminal داخل المتصفح باستخدام WebSocket وTerminal Gateway.

```
                  USER BROWSER
                       │
                       │ HTTPS / WSS
                       ▼
              ┌─────────────────────┐
              │   EDGE GATEWAY      │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │   LAB ACCESS API    │
              │                     │
              │ Validate Session    │
              │ Validate Ownership  │
              │ Validate Expiry     │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │   ACCESS ROUTER     │
              │                     │
              │ Session Mapping     │
              │ Port Mapping        │
              │ WebSocket Proxy     │
              └──────────┬──────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │  LAB CONTAINER      │
              └─────────────────────┘
```

قواعد الـ Gateway:

- لا تستخدم Container IP أو Port يرسله المستخدم مباشرة.
    
- استخرج الوجهة من Session Mapping موثوقة.
    
- تحقق من User ID وLab ID وContainer ID.
    
- تحقق من حالة الجلسة ووقت انتهائها.
    
- استخدم Short-lived Lab Access Tokens.
    
- تحقق من WebSocket Origin.
    
- حدد عدد الاتصالات وحجم الرسائل ومعدلها.
    
- لا تسمح بالوصول إلى Docker API أو Management Agent.
    

## 8. Control Plane Isolation

|Source|Destination|Policy|
|---|---|---|
|Frontend|Backend API|Allow|
|Backend|PostgreSQL|Allow|
|Backend|Worker Jobs|Allow|
|Worker|PostgreSQL|Allow|
|Worker|Lab Management Agent|Allow, Authenticated|
|Lab Agent|Docker Engine|Local only|
|Gateway|Active Lab Endpoint|Allow, Restricted|
|Lab Container|Backend API|Deny|
|Lab Container|PostgreSQL|Deny|
|Lab Container|Other Sessions|Deny|
|Lab Container|Internet|Deny|
|Lab Container|Host Management|Deny|

الـ Lab Container لا يحتاج معرفة وجود PostgreSQL أو خدمات الإدارة أصلًا.

# 9. PostgreSQL-Backed Job Queue — البديل عن Message Broker

Approved Architecture

ده التغيير الأساسي في التصميم.

بدل ما Backend يرسل Message إلى RabbitMQ، هيضيف Job في جدول `WorkerJobs` داخل PostgreSQL.

الـ Worker Services تعمل Polling على الجدول وتسحب المهام المتاحة.

## 9.1 Architecture

```
                 ASP.NET CORE BACKEND
                          │
                          │ Create Job
                          ▼
                ┌──────────────────────┐
                │      POSTGRESQL      │
                │                      │
                │  WorkerJobs          │
                │  LabSessions         │
                │  LabSubmissions      │
                │  AuditEvents         │
                └──────────┬───────────┘
                           │
                      Job Polling
                           │
           ┌───────────────┼────────────────┐
           │               │                │
           ▼               ▼                ▼
      LIFECYCLE        VERIFICATION      EXPIRATION
       WORKER            WORKER            WORKER
           │               │                │
           └───────────────┼────────────────┘
                           │
                           ▼
                     CLEANUP WORKER
                           │
                           ▼
                  LAB MANAGEMENT AGENT
                           │
                           ▼
                     DOCKER ENGINE
```

## 9.2 Job Lifecycle

كل مهمة تمر بالمراحل التالية:

```
        Backend Creates Job
                │
                ▼
           Pending
                │
                ▼
          Worker Claims Job
                │
                ▼
           Processing
                │
         ┌──────┴──────┐
         │             │
         ▼             ▼
     Completed       Failed
                       │
                 ┌─────┴─────┐
                 │           │
                 ▼           ▼
               Retry       Dead Letter
                 │
                 ▼
              Pending
```

`Dead Letter` هنا تعني حالة نهائية للمهمة التي استنفدت محاولات التنفيذ، وليست Message Broker أو Queue مستقلة.

## 9.3 WorkerJobs Database Table

التصميم المقترح:

```
CREATE TABLE "WorkerJobs"
(
    "Id" UUID PRIMARY KEY,

    "JobType" VARCHAR(100) NOT NULL,

    "Payload" JSONB NOT NULL,

    "Status" VARCHAR(30) NOT NULL
        DEFAULT 'Pending',

    "Priority" INT NOT NULL DEFAULT 0,

    "CreatedAt" TIMESTAMPTZ NOT NULL
        DEFAULT NOW(),

    "AvailableAt" TIMESTAMPTZ NOT NULL
        DEFAULT NOW(),

    "StartedAt" TIMESTAMPTZ NULL,

    "CompletedAt" TIMESTAMPTZ NULL,

    "LockedBy" VARCHAR(150) NULL,

    "LockedUntil" TIMESTAMPTZ NULL,

    "HeartbeatAt" TIMESTAMPTZ NULL,

    "Attempts" INT NOT NULL DEFAULT 0,

    "MaxAttempts" INT NOT NULL DEFAULT 5,

    "LastError" TEXT NULL,

    "CorrelationId" UUID NULL
);
```

Indexes مهمة:

```
CREATE INDEX "IX_WorkerJobs_Pending"
ON "WorkerJobs"
("Priority" DESC, "AvailableAt")
WHERE "Status" = 'Pending';

CREATE INDEX "IX_WorkerJobs_LockedUntil"
ON "WorkerJobs" ("LockedUntil")
WHERE "Status" = 'Processing';

CREATE INDEX "IX_WorkerJobs_CorrelationId"
ON "WorkerJobs" ("CorrelationId");
```

يجب كذلك تقييد قيم `Status` بقائمة مسموحة أو Database Constraint.

## 9.4 Claim Job Safely

المشكلة الأساسية في Polling هي احتمال أن يسحب أكثر من Worker نفس المهمة.

الحل هو استخدام PostgreSQL:

`FOR UPDATE SKIP LOCKED`

مثال:

```
WITH next_job AS
(
    SELECT "Id"
    FROM "WorkerJobs"
    WHERE "Status" = 'Pending'
      AND "AvailableAt" <= NOW()
    ORDER BY "Priority" DESC, "CreatedAt"
    FOR UPDATE SKIP LOCKED
    LIMIT 1
)
UPDATE "WorkerJobs" AS job
SET
    "Status" = 'Processing',
    "LockedBy" = @WorkerId,
    "LockedUntil" = NOW() + INTERVAL '2 minutes',
    "HeartbeatAt" = NOW(),
    "StartedAt" = COALESCE(
        "StartedAt", NOW()
    ),
    "Attempts" = "Attempts" + 1
FROM next_job
WHERE job."Id" = next_job."Id"
RETURNING job.*;
```

هذه العملية يجب تنفيذها داخل Transaction قصيرة، ثم يتم Commit قبل بدء العملية الخارجية.

مهم: لا تترك Database Transaction مفتوحة أثناء إنشاء Container أو انتظار Health Check. احجز Job ثم Commit، وبعدها نفّذ العمل خارج المعاملة.

## 9.5 Job Leasing & Heartbeat

ماذا لو Worker توقف فجأة أثناء تنفيذ Job؟

الحل هو Lease.

مثال:

- Worker يحجز Job لمدة دقيقتين.
    
- أثناء التنفيذ يرسل Heartbeat.
    
- يتم تمديد `LockedUntil`.
    
- لو Worker تعطل ولم يرسل Heartbeat، تنتهي مدة الحجز.
    
- Worker آخر يستطيع استعادة المهمة بعد انتهاء الحجز.
    

```
              WORKER A
                  │
                  ▼
             Claim Job
                  │
                  ▼
           Lease = 2 Minutes
                  │
                  ▼
             Execute Job
                  │
             Heartbeat
                  │
          ┌───────┴────────┐
          │                │
          ▼                ▼
       Success           Crash
          │                │
          ▼                ▼
      Completed       Lease Expires
                           │
                           ▼
                      Worker B
                           │
                           ▼
                      Retry / Recover
```

لازم تكون مدة الـ Lease مناسبة لطبيعة المهمة، مع Heartbeat دوري. كما يجب ألا تسمح لـ Worker قديم باستكمال عملية بعد فقدان ملكية المهمة؛ يمكن استخدام Lease Token أو Fencing Token للتحقق من أن الـ Worker ما زال المالك الحالي.

## 9.6 Retry Policy

مثال:

|Attempt|Retry Delay|
|---|---|
|1|5 seconds|
|2|15 seconds|
|3|30 seconds|
|4|60 seconds|
|5|Dead Letter|

استخدم Exponential Backoff مع Jitter، وحدد أنواع الأخطاء التي تستحق إعادة المحاولة.

لا تعِد تنفيذ أخطاء Validation أو Invalid Template بشكل متكرر؛ هذه غالبًا أخطاء دائمة تحتاج تدخلًا.

## 9.7 Idempotency

لأن PostgreSQL Queue تضمن تنسيق سحب المهام، لكنها لا تضمن أن العملية الخارجية لن تتكرر.

مثال:

1. Worker يرسل أمر Create Container.
    
2. Docker ينشئ Container بنجاح.
    
3. Worker يتعطل قبل تحديث Job إلى Completed.
    
4. Worker آخر يستعيد المهمة.
    

هنا يجب ألا ينشئ Container ثانيًا.

الحل:

- استخدم `SessionId` كـ Idempotency Key.
    
- أنشئ Resource Names ثابتة مشتقة من Session ID.
    
- ضع Labels على Docker Resources.
    
- قبل الإنشاء، تحقق من وجود Resource مرتبط بنفس Session.
    
- اجعل عمليات Stop وRemove قابلة للتكرار.
    

ملاحظة: PostgreSQL Job Queue تقدم At-least-once Processing عمليًا، وليست Exactly-once Execution. لذلك Idempotency وReconciliation ضروريان.

## 9.8 هل نحتاج Transactional Outbox؟

في التصميم الحالي، الـ Backend يكتب Session والـ Job في نفس PostgreSQL Database.

بالتالي يمكن تنفيذ الاثنين داخل Transaction واحدة:

```
BEGIN TRANSACTION

    INSERT LabSession

    INSERT WorkerJob

COMMIT
```

وبذلك نتجنب مشكلة إنشاء Session دون Job أو إنشاء Job دون Session.

لا نحتاج Transactional Outbox لنقل الأحداث إلى Broker طالما لا يوجد Broker. لكن إذا فصلنا لاحقًا إرسال الأحداث إلى نظام خارجي، يمكن إضافة Outbox لهذا الغرض.

# 10. Worker Services Architecture

سنحتفظ بنفس تقسيم المسؤوليات:

|Worker|Responsibility|
|---|---|
|Lab Lifecycle Worker|إنشاء الجلسات وتشغيلها وإنهاؤها|
|Verification Worker|التحقق من صحة الحل|
|Expiration Worker|مراقبة TTL|
|Cleanup Worker|إزالة الموارد|
|Event Processing Worker|معالجة أحداث الجلسات|

يمكن أن تكون هذه الخدمات عدة `BackgroundService` داخل تطبيق Worker واحد في البداية، أو تطبيقات مستقلة حسب احتياجات النشر والتوسع.

```
              POSTGRESQL
                  │
                  ▼
           WORKER JOB QUEUE
                  │
        ┌─────────┼──────────┐
        │         │          │
        ▼         ▼          ▼
     LIFECYCLE  VERIFY    EXPIRATION
      WORKER    WORKER      WORKER
        │         │          │
        └─────────┼──────────┘
                  │
                  ▼
             CLEANUP WORKER
                  │
                  ▼
          MANAGEMENT AGENT
                  │
                  ▼
             DOCKER ENGINE
```

### لماذا Lab Management Agent؟

الـ Worker لا يحصل على Docker Socket.

بدلًا من ذلك:

```
Backend
   │
   ▼
Worker Service
   │
   │ mTLS / Authenticated Command
   ▼
Lab Management Agent
   │
   │ Local Docker API
   ▼
Docker Engine
```

الـ Agent يقبل عمليات محددة:

```
CreateLab
StopLab
RemoveLab
GetLabStatus
CollectResourceMetrics
```

ولا يقبل أمرًا عامًا مثل:

```
ExecuteDockerCommand(userInput)
```

قواعده:

1. يقبل الأوامر من مصادر موثوقة فقط.
    
2. يتحقق من Lab Template ID.
    
3. يتحقق من Image Digest.
    
4. ينشئ Network وفق Policy ثابتة.
    
5. يطبق Security Profile معتمدًا.
    
6. يفرض Resource Limits.
    
7. يرفض Mount غير موجود في Allowlist.
    
8. يرفض Privileged Containers.
    
9. لا يقبل Docker Arguments من المستخدم.
    
10. يسجل كل عملية باستخدام Correlation ID.
    

# 11. دورة حياة الـ Lab

## 11.1 Start Lab Workflow

```
 USER
  │
  │ Click: Start Lab
  ▼
 FRONTEND
  │
  │ POST /api/labs/{labId}/sessions
  ▼
 BACKEND API
  │
  ├── Authenticate User
  ├── Check Lab Availability
  ├── Check User Permission
  ├── Check Active Sessions Limit
  ├── Check Capacity
  │
  ▼
 DATABASE TRANSACTION
  │
  ├── Create LabSession
  ├── Generate SessionId
  ├── Set Status = Provisioning
  ├── Set ExpiresAt
  ├── Insert WorkerJob
  │
  ▼
 COMMIT
  │
  ▼
 LAB LIFECYCLE WORKER
  │
  ├── Poll PostgreSQL
  ├── Claim StartLab Job
  ├── Validate Command
  ├── Load Approved Template
  ├── Generate Dynamic Flag
  ├── Provision Isolated Network
  ├── Request Lab Agent
  │
  ▼
 LAB MANAGEMENT AGENT
  │
  ├── Verify Image Digest
  ├── Apply Security Profile
  ├── Create Network
  ├── Create Container
  ├── Start Container
  ├── Health Check
  │
  ▼
 DOCKER ENGINE
  │
  ▼
 LAB CONTAINER
  │
  │ Ready
  ▼
 LAB MANAGEMENT AGENT
  │
  ▼
 LIFECYCLE WORKER
  │
  ├── Update Session = Running
  ├── Save Container Metadata
  ├── Save Access Mapping
  ├── Mark WorkerJob = Completed
  │
  ▼
 DATABASE
  │
  ▼
 BACKEND API
  │
  ▼
 FRONTEND
  │
  └── Open Lab Workspace
```

## 11.2 Session State Machine

## Lab Session States

1. Created
    
    تم إنشاء طلب الجلسة.
    
2. Provisioning
    
    Worker يقوم بتجهيز الموارد.
    
3. Starting
    
    إنشاء وتشغيل Container وإجراء Health Check.
    
4. Running
    
    اللاب متاح للمستخدم.
    
5. Verifying
    
    تقييم الحل أو شروط اللاب.
    
6. Completed / Failed
    
    تم حسم نتيجة التحدي.
    
7. Stopping → Cleaning → Terminated
    
    إيقاف وإزالة الموارد.
    

Additional states: `ProvisioningFailed`, `Expired`, `Cancelled`, `CleanupFailed`.

كل انتقال له شروط، ويتم تحديث الحالة بعد تأكيد العملية الفعلية، وليس بمجرد إضافة Job إلى قاعدة البيانات.

# 12. User Access Workflow

```
Frontend
   │
   │ Request Lab Access
   ▼
Backend
   │
   ├── Validate User
   ├── Validate Session Ownership
   ├── Validate Status = Running
   ├── Validate ExpiresAt
   │
   ▼
Issue Short-lived Lab Access Token
   │
   ▼
Frontend
   │
   ├── Web Lab  → HTTPS Proxy
   │
   └── CLI Lab  → WebSocket Terminal
                         │
                         ▼
                    Lab Gateway
                         │
                         ▼
                    Lab Container
```

الـ Access Token محدود بـ:

- Session ID.
    
- User ID.
    
- Allowed destination.
    
- Allowed protocol.
    
- Expiration.
    
- Audience.
    

# 13. Verification & Scoring

لا تجعل الـ Container هو المسؤول عن إخبار المنصة أن المستخدم نجح.

التحقق يتم خارج الـ Lab.

## 13.1 أنواع Verification

|Verification Type|آلية العمل|مثال|
|---|---|---|
|Static Flag|المستخدم يقدم Flag ثابتًا|SQL Injection|
|Dynamic Flag|Flag مختلف لكل Session|XSS Challenge|
|State-based Verification|فحص حالة محددة|تجاوز صلاحية|

### Dynamic Flag Flow

```
START LAB
   │
   ▼
Generate Cryptographically Random Flag
   │
   ├──────────────────────┐
   │                      │
   ▼                      ▼
Store HMAC/Hash       Inject Flag
in Database           into Lab
   │                      │
   │                      ▼
   │                 Container
   │                      │
   │                 User Exploits
   │                      │
   │                 Retrieves Flag
   │                      │
   │                 Submits Flag
   │                      │
   ▼                      ▼
Verification API  ◄── User Submission
   │
   ▼
Create VerifyLab Job in PostgreSQL
   │
   ▼
Verification Worker
   │
   ▼
Compare HMAC / Hash
   │
   ├── Valid → Success
   │
   └── Invalid → Incorrect Answer
   │
   ▼
Update Submission + Score + Session
   │
   ▼
Backend API
   │
   ▼
Frontend
```

يفضل توليد Flag باستخدام CSPRNG وتخزين HMAC أو Hash آمن بدل القيمة الصريحة.

## 13.2 State-based Verification

الـ Verifier يكون منفصلًا عن الـ Container، بصلاحيات قراءة محدودة.

```
             USER ACTION
                  │
                  ▼
             LAB CONTAINER
                  │
                  ▼
             VERIFICATION API
                  │
                  ▼
           Insert VerifyLab Job
                  │
                  ▼
           VERIFICATION WORKER
                  │
                  ├── Validate Session
                  ├── Load Challenge Rules
                  ├── Check Submitted Evidence
                  ├── Execute Trusted Checks
                  ├── Calculate Score
                  │
                  ▼
               DATABASE
                  │
                  ▼
              BACKEND API
                  │
                  ▼
               FRONTEND
```

لا تقبل Evidence من Lab باعتبارها موثوقة دون تحقق مستقل.

# 14. تسجيل الإجابات الصحيحة والخاطئة

جدول مستقل باسم `LabSubmissions`.

|Field|Purpose|
|---|---|
|SubmissionId|Unique ID|
|SessionId|Lab Session|
|UserId|Student|
|ChallengeId|Challenge|
|SubmittedAt|Submission timestamp|
|AnswerHash|Hash of submitted answer|
|IsCorrect|Correct / Incorrect|
|ScoreAwarded|Points|
|AttemptNumber|Attempt sequence|
|VerificationStatus|Pending / Accepted / Rejected|
|VerificationDuration|Processing time|

لا تخزن Flag كنص صريح في سجل الإجابات.

كذلك يجب أن تكون عمليات Submission وJob Creation وAttempt Tracking متناسقة Transactionally داخل PostgreSQL.

# 15. Audit & Telemetry

نفصل بين:

Platform Audit Logs

- User Started Lab.
    
- Lab Provisioning Started.
    
- Container Created.
    
- Lab Access Granted.
    
- User Submitted Flag.
    
- Verification Passed.
    
- Verification Failed.
    
- Session Expired.
    
- Container Stopped.
    
- Network Removed.
    
- Cleanup Completed.
    

Lab Activity Telemetry

- HTTP Requests.
    
- Terminal Session Started.
    
- Challenge-specific actions.
    
- Application security events.
    
- Failed login attempts داخل التطبيق التدريبي.
    

```
           BACKEND EVENTS
                 │
                 ▼
           AUDIT SERVICE
                 │
                 ▼
             POSTGRESQL
                 │
                 ▼
           EVENT PROCESSING WORKER
                 │
                 ▼
           TELEMETRY STORE

           LAB EVENTS
                 │
                 ▼
           RESTRICTED COLLECTOR
                 │
                 ▼
           EVENT PROCESSING WORKER
```

قواعد التسجيل:

1. كل حدث له `EventId` و`CorrelationId` و`SessionId`.
    
2. تسجيل `ActorId` و`EventType` و`Timestamp` و`Outcome`.
    
3. استخدام UTC.
    
4. تطبيق Retention Policy.
    
5. تحديد حجم Logs لكل Session.
    
6. عدم تسجيل Passwords أو Tokens أو Flags.
    
7. فصل Audit Logs عن Debug Logs.
    
8. التعامل مع بيانات Lab باعتبارها غير موثوقة.
    

لا أنصح بتسجيل كامل Terminal I/O افتراضيًا؛ الأفضل تسجيل الأحداث المهمة وتوفير Recording اختياري للابات المحددة.

# 16. نظام الوقت وإدارة مدة الـ Lab

الـ Backend هو المرجع الوحيد للوقت.

كل Lab Template يحتوي على:

```
LabTemplate
│
├── DefaultDuration
├── MaximumDuration
├── GracePeriod
├── MaximumAttempts
├── ResourceProfile
└── VerificationPolicy
```

مثال:

|Setting|Value|
|---|---|
|Default Duration|45 minutes|
|Maximum Duration|60 minutes|
|Grace Period|2 minutes|
|Maximum Attempts|10|
|Idle Timeout|15 minutes|

عند بدء الجلسة:

```
StartedAt = UTC Now
ExpiresAt = StartedAt + AllowedDuration
```

وعند كل طلب:

```
RemainingTime = ExpiresAt - UTC Now
```

الـ Frontend يعرض Countdown فقط، ولا يتحكم في انتهاء الجلسة.

## 16.1 Expiration Workflow

```
                EXPIRES AT
                    │
                    ▼
             EXPIRATION WORKER
                    │
                    ▼
             Check Session State
                    │
          ┌─────────┴──────────┐
          │                   │
          ▼                   ▼
      Completed             Running
          │                   │
          ▼                   ▼
    Keep Result          Mark Expired
                              │
                              ▼
                         Create Cleanup Job
                              │
                              ▼
                         CLEANUP WORKER
                              │
                              ▼
                         Revoke Access
                              │
                              ▼
                         Stop Container
                              │
                              ▼
                         Remove Network
                              │
                              ▼
                         Cleanup Storage
                              │
                              ▼
                         Mark Terminated
```

تأكد من أن إنشاء Cleanup Job وتحديث Session إلى Expired يتمان داخل Transaction واحدة.

### حساب مدة الحل

```
StartedAt
CompletedAt
ExpiresAt
TerminatedAt
```

\[ \text{SolveDuration} = \text{CompletedAt} - \text{StartedAt} \]

\[ \text{ActualRuntime} = \text{TerminatedAt} - \text{StartedAt} \]

افصل بين:

- `SolveDuration`
    
- `ProvisioningDuration`
    
- `RuntimeDuration`
    
- `CleanupDuration`
    

وأضف Idle Timeout مع Heartbeat، لكن لا تعتبر غياب HTTP Requests وحده دليلًا على عدم نشاط المستخدم.

# 17. Database Design

## 17.1 Core Entities

```
Users
  │
  ├──────────────< LabSessions
  │                     │
  │                     ├──────< LabSubmissions
  │                     │
  │                     ├──────< LabSessionEvents
  │                     │
  │                     ├──────< LabResources
  │                     │
  │                     └──────< LabAccessGrants
  │
  └──────────────< UserLabProgress


LabTemplates
    │
    ├──────────────< Challenges
    │
    └──────────────< LabVersions


VerificationPolicies
    │
    └──────────────< Challenges


WorkerJobs
    │
    └──────────────< WorkerJobAttempts


AuditEvents
```

|Entity|Responsibility|
|---|---|
|LabTemplates|تعريف بيئة اللاب|
|LabVersions|إصدارات Images والـ Configuration|
|Challenges|الأسئلة وشروط النجاح|
|LabSessions|جلسات المستخدمين|
|LabResources|Container وNetwork وResource IDs|
|LabSubmissions|محاولات الإجابة|
|LabSessionEvents|أحداث الجلسة|
|AuditEvents|سجل عمليات المنصة|
|LabAccessGrants|صلاحيات الوصول المؤقتة|
|WorkerJobs|PostgreSQL Job Queue|
|WorkerJobAttempts|تاريخ محاولات تنفيذ Jobs|
|UserLabProgress|تقدم المستخدم|

## 17.2 LabSessions

```
public class LabSession
{
    public Guid Id { get; set; }

    public Guid UserId { get; set; }

    public Guid LabTemplateId { get; set; }

    public string Status { get; set; } = "Created";

    public DateTimeOffset CreatedAt { get; set; }

    public DateTimeOffset? StartedAt { get; set; }

    public DateTimeOffset ExpiresAt { get; set; }

    public DateTimeOffset? CompletedAt { get; set; }

    public DateTimeOffset? TerminatedAt { get; set; }

    public DateTimeOffset? CleanedAt { get; set; }

    public int Score { get; set; }

    public int AttemptsCount { get; set; }

    public string? FailureReasonCode { get; set; }

    public string? WorkerCorrelationId { get; set; }
}
```

استخدم Enum أو Database Constraint للحالة. ولا تعيّن `StartedAt` عند إنشاء الطلب؛ بل عند بداية التشغيل الفعلية أو وفق سياسة الوقت المعتمدة.

## 17.3 LabResources

```
public class LabResource
{
    public Guid Id { get; set; }

    public Guid LabSessionId { get; set; }

    public string ResourceType { get; set; } = null!;

    public string ExternalResourceId { get; set; } = null!;

    public string ResourceName { get; set; } = null!;

    public string Status { get; set; } = null!;

    public DateTimeOffset CreatedAt { get; set; }

    public DateTimeOffset? DeletedAt { get; set; }
}
```

Resource Types:

- Container
    
- Network
    
- Volume
    
- GatewayMapping
    

# 18. Cleanup Architecture

```
                  CLEANUP TRIGGER
                         │
             ┌───────────┼───────────┐
             │           │           │
             ▼           ▼           ▼
          Expired     Completed    Manual Stop
             │           │           │
             └───────────┼───────────┘
                         │
                         ▼
                  CREATE CLEANUP JOB
                         │
                         ▼
                   CLEANUP WORKER
                         │
                         ▼
                  Revoke Lab Access
                         │
                         ▼
                  Stop Containers
                         │
                         ▼
                  Remove Containers
                         │
                         ▼
                  Remove Networks
                         │
                         ▼
                  Remove Temporary Volumes
                         │
                         ▼
                  Remove Gateway Mapping
                         │
                         ▼
                  Clear Temporary Data
                         │
                         ▼
                  Verify Resource Removal
                         │
                    ┌────┴────┐
                    │         │
                    ▼         ▼
                 Success    Failure
                    │         │
                    ▼         ▼
               Terminated  Retry / Alert
```

قواعد Cleanup:

- كل عملية Idempotent.
    
- لا تحذف Session Record.
    
- احذف موارد Docker الفعلية.
    
- احذف Temporary Volumes وملفات الجلسة.
    
- تأكد من إزالة Network.
    
- أزل Gateway Mapping.
    
- احتفظ بالـ Audit Events.
    
- Retry مع Backoff.
    
- استخدم Reconciliation Worker لاكتشاف Orphaned Resources.
    

ضع Labels على Docker Resources:

```
platform.managed=true
platform.session_id=<session-id>
platform.template_id=<template-id>
platform.resource_version=<version>
```

يتم اكتشاف الموارد اليتيمة ومقارنتها بحالة PostgreSQL قبل اتخاذ قرار الحذف.

# 19. Image Management & Supply Chain Security

```
          LAB DEVELOPMENT
                 │
                 ▼
           BUILD PIPELINE
                 │
                 ▼
           IMAGE SCANNING
                 │
                 ▼
         VULNERABILITY REVIEW
                 │
                 ▼
          IMAGE SIGNING
                 │
                 ▼
         PRIVATE REGISTRY
                 │
                 ▼
        APPROVED IMAGE LIST
                 │
                 ▼
          LAB MANAGEMENT AGENT
                 │
                 ▼
           DOCKER ENGINE
                 │
                 ▼
           LAB CONTAINER
```

السياسات:

1. بناء Images خارج بيئة الإنتاج.
    
2. فحص Images.
    
3. Image Signing.
    
4. استخدام Image Digest.
    
5. منع Pull من Public Registries وقت التشغيل.
    
6. منع المستخدم من تحديد Image URL.
    
7. تحديث Runtime وBase Images.
    
8. فصل ثغرات التدريب عن ثغرات البنية الأساسية.
    

# 20. منع تنزيل Packages خطرة

عدم وجود Egress يمنع التنزيل المباشر من الإنترنت، لكنه لا يمنع استخدام Packages الموجودة بالفعل داخل Image أو الملفات التي يرفعها المستخدم.

|Area|Policy|
|---|---|
|Internet Downloads|Denied|
|Package Repositories|No External Access|
|Runtime Image Pull|Approved Registry Only|
|Package Installation|Controlled by Lab Design|
|Uploaded Files|Size Limit + Inspection|
|Host Filesystem|No Access|
|Privileged Operations|Denied|
|Dangerous Kernel Interfaces|Restricted|

لو بعض اللابات تحتاج أدوات إضافية، يتم تجهيزها مسبقًا داخل Image معتمدة، أو توفير Package Mirror داخلي محدود.

# 21. Failure Handling

يجب التفريق بين فشل المستخدم وفشل البنية التحتية.

|Scenario|Result|
|---|---|
|Wrong Flag|Incorrect Answer|
|Time Expired|Expired|
|User Stops Lab|Cancelled|
|Container Crash|Infrastructure Failure|
|Provisioning Failed|ProvisioningFailed|
|Health Check Failed|Startup Failed|
|Worker Crash|Lease Expiry + Recovery|
|Worker Timeout|Retry / Reconciliation|
|Cleanup Failed|CleanupFailed|
|Valid Solution|Completed|

مثال Response للنجاح:

```
{
  "sessionId": "session-guid",
  "status": "Completed",
  "result": {
    "isSuccessful": true,
    "score": 100,
    "attempts": 3
  },
  "timing": {
    "startedAt": "2026-11-07T08:00:00Z",
    "completedAt": "2026-11-07T08:18:00Z",
    "expiresAt": "2026-11-07T08:45:00Z",
    "solveDurationSeconds": 1080,
    "remainingSeconds": 1620
  }
}
```

مثال Response للفشل:

```
{
  "sessionId": "session-guid",
  "status": "ProvisioningFailed",
  "result": null,
  "error": {
    "code": "LAB_STARTUP_FAILED",
    "message": "The lab environment could not be started."
  }
}
```

لا تعرض Docker Stack Traces أو Host IP أو تفاصيل البنية الداخلية للمستخدم.

# 22. Frontend Communication

نحتفظ باستخدام REST API وSignalR وWebSocket.

|Technology|Responsibility|
|---|---|
|REST API|Start, Stop, Submit, Get Status|
|SignalR|Live Session Status, Notifications|
|WebSocket Gateway|Terminal Interaction|
|HTTP Reverse Proxy|Web Lab Interaction|

Events:

```
LabProvisioningStarted
LabProvisioningProgress
LabReady
LabAccessGranted
LabTimeWarning
LabSubmissionReceived
LabVerificationStarted
LabVerificationCompleted
LabCompleted
LabExpired
LabTerminationStarted
LabCleanupCompleted
LabInfrastructureFailed
```

مصدر هذه الأحداث هو Backend وWorker Services. يمكن حفظها في `LabSessionEvents` داخل PostgreSQL ثم إرسالها إلى SignalR.

الـ Frontend يستعيد الحالة عن طريق REST عند إعادة الاتصال؛ لأنه لا يمكن ضمان وصول جميع SignalR Events أثناء انقطاع الشبكة.

# 23. Technology Stack النهائي

|Layer|Technology|
|---|---|
|Frontend|Angular أو React|
|Desktop Client (Optional)|Electron.js|
|Backend|ASP.NET Core Web API|
|Background Processing|.NET Worker Services|
|Real-time Notifications|SignalR|
|Database|PostgreSQL|
|Background Job Queue|PostgreSQL|
|Job Coordination|`SKIP LOCKED` + Job Leasing|
|Cache|Redis|
|Container Engine|Docker Engine|
|Default Sandbox Runtime|gVisor|
|High Isolation Runtime|Kata Containers|
|Host OS|Linux|
|Container Security|Seccomp + AppArmor + User Namespaces|
|Network Isolation|Docker Internal Networks + nftables|
|Reverse Proxy|Envoy أو Nginx|
|Terminal|xterm.js + WebSocket Gateway|
|Image Registry|Private Container Registry|
|Image Security|Trivy + Image Signing|
|Metrics|Prometheus|
|Monitoring|Grafana|
|Centralized Logs|Loki أو OpenSearch|
|Secrets|Dedicated Secrets Manager|
|Infrastructure|Hypervisor + Dedicated VMs|

ملاحظة: Redis هنا للـ Cache فقط، وليس Job Queue أو بديلًا للـ Message Broker.

# 24. الشكل النهائي لتوزيع البنية التحتية

```
                       CYBER DIARIES PLATFORM
┌──────────────────────────────────────────────────────────────┐
│                       USER INTERFACE                         │
│                                                              │
│       Angular / React / Electron                             │
│       Lab Workspace / Terminal / Progress / Scoring          │
└────────────────────────────┬─────────────────────────────────┘
                             │
                         HTTPS / WSS
                             │
┌────────────────────────────▼─────────────────────────────────┐
│                      CONTROL PLANE                            │
│                                                              │
│  ┌─────────────────┐          ┌─────────────────────────┐    │
│  │ API Gateway     │          │ Lab Access Gateway      │    │
│  └────────┬────────┘          └────────────┬────────────┘    │
│           │                                │                 │
│  ┌────────▼────────────────┐               │                 │
│  │ ASP.NET Core Backend    │               │                 │
│  │                         │               │                 │
│  │ Authentication          │               │                 │
│  │ Lab Management          │               │                 │
│  │ Submission              │               │                 │
│  │ Scoring                 │               │                 │
│  │ Audit                   │               │                 │
│  └───────────┬─────────────┘               │                 │
│              │                             │                 │
│              ▼                             │                 │
│     ┌──────────────────────┐               │                 │
│     │     POSTGRESQL       │               │                 │
│     │                      │               │                 │
│     │ LabSessions          │               │                 │
│     │ LabSubmissions       │               │                 │
│     │ AuditEvents          │               │                 │
│     │ WorkerJobs           │               │                 │
│     └──────────┬───────────┘               │                 │
│                │                           │                 │
│           Job Polling                      │                 │
│                │                           │                 │
│     ┌──────────▼───────────┐               │                 │
│     │ .NET Worker Services │               │                 │
│     │                      │               │                 │
│     │ Lifecycle Worker     │               │                 │
│     │ Verification Worker  │               │                 │
│     │ Expiration Worker    │               │                 │
│     │ Cleanup Worker       │               │                 │
│     └──────────┬───────────┘               │                 │
└────────────────┼───────────────────────────┼─────────────────┘
                 │                           │
                 │ Authenticated             │
                 │ Management                │
                 ▼                           │
     ┌───────────────────────┐               │
     │ LAB MANAGEMENT AGENT  │               │
     │                       │               │
     │ Template Validation   │               │
     │ Runtime Provisioning  │               │
     │ Network Management    │               │
     │ Resource Management   │               │
     └──────────┬────────────┘               │
                │                            │
                ▼                            │
     ┌────────────────────────────┐          │
     │         LAB VM HOST         │          │
     │                             │          │
     │       Docker Engine         │          │
     │             │               │          │
     │          gVisor              │          │
     │             │               │          │
     │  ┌──────────▼─────────────┐ │          │
     │  │   ISOLATED SESSIONS    │ │          │
     │  │                        │ │          │
     │  │  Session A             │ │          │
     │  │   ├── Lab Container    │ │          │
     │  │   └── Lab Network      │ │          │
     │  │                        │ │          │
     │  │  Session B             │ │          │
     │  │   ├── Lab Container    │ │          │
     │  │   └── Lab Network      │ │          │
     │  └────────────────────────┘ │          │
     │                             │          │
     │  HOST FIREWALL              │          │
     │  RESOURCE QUOTAS            │          │
     │  NO INTERNET EGRESS         │          │
     └─────────────────────────────┘          │
                                              │
                  Restricted Lab Access ◄─────┘
```

الرسم يوضح العلاقات المنطقية. يجب أن تُنفذ مسارات الاتصال من خلال شبكات وقواعد Firewall مستقلة، وليس شبكة واحدة مشتركة.

# 25. قرارات Architecture المعتمدة

|Decision|Recommended Choice|
|---|---|
|Isolation Model|Defense in Depth|
|Infrastructure|Dedicated Lab VM|
|Container Runtime|gVisor|
|High-Risk Labs|Kata Containers|
|Network Model|Dedicated Network per Session|
|Internet Egress|Deny by Default|
|Container Management|Dedicated Management Agent|
|Background Processing|.NET Worker Services|
|Job Queue|PostgreSQL-Backed Job Queue|
|Job Locking|`FOR UPDATE SKIP LOCKED`|
|Job Recovery|Lease + Heartbeat|
|Retry|Exponential Backoff|
|Duplicate Prevention|Idempotency|
|Lab Access|Restricted HTTP / WebSocket Gateway|
|Verification|Out-of-Band Verification|
|Session Management|State Machine + Server-side TTL|
|Logging|Audit + Telemetry|
|Cleanup|Idempotent Workers + Reconciliation|

# 26. Implementation Roadmap

## Implementation Roadmap

1. Phase 1 — Isolation PoC
    
    First priority
    
    - إعداد Linux Lab VM.
        
    - تثبيت Docker Engine.
        
    - تجربة gVisor.
        
    - إنشاء Network لكل Session.
        
    - اختبار Zero Egress.
        
    - اختبار عدم الوصول إلى Host وVM Management.
        
    
2. Phase 2 — Lab Management
    
    - بناء Lab Management Agent.
        
    - تعريف Lab Templates.
        
    - بناء Container Provisioning.
        
    - تطبيق Resource Profiles.
        
    - اختبار Start / Stop.
        
    
3. Phase 3 — PostgreSQL Job Queue
    
    - إنشاء WorkerJobs Table.
        
    - إنشاء Job Claiming باستخدام `SKIP LOCKED`.
        
    - بناء Job Leasing وHeartbeat.
        
    - Retry & Backoff.
        
    - Idempotency.
        
    - Reconciliation.
        
    
4. Phase 4 — Lifecycle Workers
    
    - Lab Lifecycle Worker.
        
    - Expiration Worker.
        
    - Cleanup Worker.
        
    - Verification Worker.
        
    - Failure Recovery.
        
    
5. Phase 5 — Lab Access
    
    - Reverse Proxy.
        
    - Terminal Gateway.
        
    - WebSocket.
        
    - Short-lived Session Tokens.
        
    - Session Ownership Validation.
        
    
6. Phase 6 — Verification & Scoring
    
    - Dynamic Flags.
        
    - Flag Verification.
        
    - State-based Verification.
        
    - Submission Tracking.
        
    - Score Calculation.
        
    
7. Phase 7 — Audit & Monitoring
    
    - Audit Events.
        
    - Lab Telemetry.
        
    - Resource Metrics.
        
    - Monitoring & Alerts.
        
    - Session History.
        
    
8. Phase 8 — Security Validation
    
    - Escape Testing.
        
    - Network Isolation Testing.
        
    - Resource Exhaustion Testing.
        
    - Multi-tenant Isolation Testing.
        
    - Failure Recovery Testing.
        
    

# 27. ملاحظات معمارية مهمة حول PostgreSQL Job Queue

قبل اعتماد البديل نهائيًا، هناك خمس نقاط يجب مراعاتها:

1. لا تجعل Polling سريعًا بشكل مبالغ فيه.

استخدم Polling Interval مناسبًا، مثل 500ms–2s كبداية، مع إمكانية تقليل أو زيادة المدة حسب الحمل. تجنب استعلامات متكررة بلا داعٍ.

2. افصل Job Queue عن بيانات الـ Audit قدر الإمكان.

يمكن استخدام نفس PostgreSQL Server، لكن يفضل فصل الجداول والفهارس، ومراقبة تأثير الـ Jobs على استعلامات المستخدمين.

3. لا تنفذ المهام الطويلة داخل Database Transactions.

عملية إنشاء Container أو انتظار Health Check يجب أن تتم خارج Transaction، مع حفظ التقدم في قاعدة البيانات.

4. راقب PostgreSQL Queue Performance.

تابع:

- Pending Jobs Count.
    
- Oldest Pending Job Age.
    
- Processing Jobs Count.
    
- Failed Jobs Count.
    
- Expired Leases.
    
- Retry Count.
    
- Average Job Execution Time.
    
- Database Connection Pool.
    

5. خطط للتوسع لاحقًا.

PostgreSQL Job Queue مناسبة جدًا للنسخة الأولى والمرحلة الحالية. لكن لو زاد عدد الجلسات والمهام بصورة كبيرة، راقب ضغط الـ Polling والفهارس والـ Database Connections قبل التفكير في تغيير التصميم.

# القرار النهائي

التصميم الجديد يحتفظ بجميع القرارات الأمنية والمعمارية السابقة، مع التغييرات التالية فقط:

|Before|After|
|---|---|
|RabbitMQ|PostgreSQL Job Queue|
|Message Publishing|Insert WorkerJob|
|Message Consumption|Worker Polling|
|Broker Acknowledgment|Job Status Update|
|Broker Redelivery|Lease Expiry + Retry|
|Broker Dead Letter|Dead Letter Job Status|
|Broker Coordination|PostgreSQL Row Locking|
|Broker Event Processing|Database-backed Event Processing|

الـ Stack النهائي لن يحتوي على RabbitMQ أو Kafka أو أي Message Broker.

وسيكون مسار تنفيذ المهام:

```
Frontend
   │
   ▼
ASP.NET Core Backend
   │
   ▼
PostgreSQL Transaction
   │
   ├── Update LabSession
   │
   └── Insert WorkerJob
          │
          ▼
     PostgreSQL Job Queue
          │
          ▼
     .NET Worker Service
          │
          ▼
     Lab Management Agent
          │
          ▼
       Docker Engine
          │
          ▼
      Lab Container
```

وفي الاتجاه العكسي:

```
Lab Container
      │
      ▼
Lab Access Gateway
      │
      ▼
Frontend Interaction

Worker Service
      │
      ▼
PostgreSQL
      │
      ▼
ASP.NET Core Backend
      │
      ▼
SignalR / REST API
      │
      ▼
Frontend Result
```

توصيتي النهائية: اعتمد PostgreSQL كـ Job Queue في الإصدار الأول من Cyber Diaries. هو أبسط تشغيليًا، يقلل عدد المكونات، ويحقق احتياجاتنا الحالية بشرط تنفيذ Job Leasing وRetry وIdempotency وReconciliation بصورة صحيحة. لا نحتاج إدخال Message Broker في المعمارية الحالية.