1. Objective (الهدف)
> *"To validate the feasibility of running multiple vulnerable web applications within a Dockerized Virtual Machine on a single 16GB host, and to measure the actual resource consumption to justify the architectural decisions (`ADR-001` and `D3b`)."*
> **(الهدف: إثبات إمكانية تشغيل عدة تطبيقات ويب داخل حاوية دوكر على لابتوب 16 جيجا، وقياس الاستهلاك الفعلي لتبرير القرارات المعمارية).**

#### 2. Test Environment (بيئة الاختبار)
*   **Host Machine:** 16GB RAM, Windows 11
*   **Virtualization:** Oracle VirtualBox
*   **Guest VM:** Debian 13 (Trixie) - Minimal CLI (No GUI)
*   **VM Specs:** 6 GB RAM, 4 vCPUs, 40 GB Storage
*   **Container Engine:** Docker Engine (Latest)
*   **Tested Workloads (Applications):**
    *   OWASP Juice Shop (Node.js) - Port 3000
    *   DVWA (PHP + MySQL) - Port 8080
*   *(SecureShift was excluded due to architecture compatibility issues - ARM64 manifest).*

#### 3. Methodology (المنهجية)
*   **Monitoring Tool:** Custom Bash Script utilizing `docker stats --no-stream` capturing metrics every 5 seconds.
*   **Load Generation:** Concurrent HTTP requests (`curl` loop) simulating active users on both applications for a duration of 3 minutes.

#### 4. Results (النتائج - جدول مختصر)
*(الجدول ده هو اللي هتحطه في الشريحة أو الورقة)*

| Application | Peak CPU Usage | Avg CPU Usage | Peak Memory Usage | Memory % of VM |
| :--- | :--- | :--- | :--- | :--- |
| **OWASP Juice Shop** | **104.77%** | ~15% | **343 MiB** | 5.78% |
| **DVWA** | **15.03%** | ~5% | **246 MiB** | 4.13% |
| **Total (Both)** | N/A | N/A | **~589 MiB** | **~9.91%** |
*(Total Available RAM in VM: 5.792 GiB)*

#### 5. Engineering Analysis (التحليل الهندسي - أهم جزء)
اكتب الكلام ده للدكتور:

1.  **Memory Efficiency (كفاءة الذاكرة):** "The two applications consumed less than 600 MiB combined. This proves that the 1.5GB RAM limit per container (as defined in our `D3b` decision) is more than sufficient and provides a safe buffer."
    *(التطبيقات استهلكت أقل من 600 ميجا. ده يثبت إن تخصيص 1.5 جيجا لكل حاوية زي ما وثقنا في D3b أكتر من كافي).*
2.  **CPU Bottleneck (عنق الزجاجة في المعالج):** "Node.js (Juice Shop) spiked to 104% CPU under load, while PHP (DVWA) remained under 15%. This indicates that CPU is the primary constraint, not RAM. Concurrency limits (e.g., 2 sessions max) must be enforced based on CPU capacity, not just memory."
    *(تطبيقات Node.js أثبتت إنها بتاكل معالج كتير تحت الضغط. ده معناه إن المعالج هو القيد الأساسي، مش الرامات. ولازم نحدد عدد الجلسات المتزامنة بناءً على المعالج).*
3.  **Architecture Validation (تأكيد المعمارية):** "Running the lab in a VM successfully isolates the load from the host Windows environment, validating `ADR-001`. The VM used only 6GB of the host's 16GB, leaving enough resources for the development environment and IDE."

#### 6. Conclusion (الخلاصة)
> *"The Technical Spike confirms that the proposed architecture (VirtualBox + Docker) is viable on the team's hardware constraints. The `D3b` parameters (1.5GB RAM) are validated, and we now have empirical data to justify the maximum concurrency of the lab sessions."*

---
Read Performance:
- VM Memory is 5.792 GiB
Summary Table:

| Application      | Service Type | Idle CPU (%) | Peak CPU (%) | Idle RAM (MiB) | Peak RAM (MiB) | Peak RAM (%) |
| :--------------- | :----------- | :----------- | :----------- | :------------- | :------------- | :----------- |
| **DVWA**         | PHP + MySQL  | ~3.7%        | **15.03%**   | 223.9 MiB      | 246.8 MiB      | **4.16%**    |
| **Juice Shop**   | Node.js      | ~8.7%        | **104.77%**  | 277.6 MiB      | 366.4 MiB      | **6.18%**    |
| **Total (Both)** | -            | ~12.4%       | -            | 501.5 MiB      | **613.2 MiB**  | **~10.34%**  |

Appendix:

| Timestamp | Container | CPU (%) | Memory Usage | Memory (%) |
| :--- | :--- | :--- | :--- | :--- |
| 14:53:28 | dvwa | 4.21% | 223.9MiB / 5.792GiB | 3.78% |
| 14:53:28 | juice-shop | 9.55% | 277.6MiB / 5.792GiB | 4.68% |
| 14:53:35 | dvwa | 3.69% | 224.4MiB / 5.792GiB | 3.78% |
| 14:53:35 | juice-shop | **104.77%** | 309.3MiB / 5.792GiB | 5.21% |
| 14:53:42 | dvwa | 3.79% | 224.8MiB / 5.792GiB | 3.79% |
| 14:53:42 | juice-shop | 60.05% | 342.7MiB / 5.792GiB | 5.78% |
| 14:53:50 | dvwa | 3.81% | 224.6MiB / 5.792GiB | 3.79% |
| 14:53:50 | juice-shop | 9.00% | 366.4MiB / 5.792GiB | **6.18%** |
| 14:53:57 | dvwa | 3.96% | 225.3MiB / 5.792GiB | 3.80% |
| 14:53:57 | juice-shop | 9.67% | 354.5MiB / 5.792GiB | 5.98% |
| 14:54:04 | dvwa | 4.16% | 225.5MiB / 5.792GiB | 3.80% |
| 14:54:04 | juice-shop | 8.80% | 354.6MiB / 5.792GiB | 5.98% |
| 14:54:11 | dvwa | 4.10% | 226.1MiB / 5.792GiB | 3.81% |
| 14:54:11 | juice-shop | 9.56% | 354.6MiB / 5.792GiB | 5.98% |
| 14:54:18 | dvwa | 4.28% | 226.6MiB / 5.792GiB | 3.82% |
| 14:54:18 | juice-shop | 10.38% | 354.6MiB / 5.792GiB | 5.98% |
| 14:54:25 | dvwa | 4.04% | 227.2MiB / 5.792GiB | 3.83% |
| 14:54:25 | juice-shop | 22.12% | 342.5MiB / 5.792GiB | 5.77% |
| 14:54:33 | dvwa | 3.93% | 227.9MiB / 5.792GiB | 3.84% |
| 14:54:33 | juice-shop | 9.23% | 342.5MiB / 5.792GiB | 5.77% |
| 14:54:40 | dvwa | 4.31% | 228.8MiB / 5.792GiB | 3.86% |
| 14:54:40 | juice-shop | 9.17% | 342.5MiB / 5.792GiB | 5.77% |
| 14:54:47 | dvwa | 3.94% | 229.2MiB / 5.792GiB | 3.86% |
| 14:54:47 | juice-shop | 8.69% | 342.5MiB / 5.792GiB | 5.78% |
| 14:54:53 | dvwa | 4.94% | 229.8MiB / 5.792GiB | 3.87% |
| 14:54:53 | juice-shop | 10.61% | 342.7MiB / 5.792GiB | 5.78% |
| 14:55:00 | dvwa | 5.33% | 230.2MiB / 5.792GiB | 3.88% |
| 14:55:00 | juice-shop | 21.77% | 342.8MiB / 5.792GiB | 5.78% |
| 14:55:06 | dvwa | 3.79% | 230.8MiB / 5.792GiB | 3.89% |
| 14:55:06 | juice-shop | 8.85% | 342.8MiB / 5.792GiB | 5.78% |
| 14:55:13 | dvwa | 3.95% | 231.2MiB / 5.792GiB | 3.90% |
| 14:55:13 | juice-shop | 10.87% | 342.8MiB / 5.792GiB | 5.78% |
| 14:55:20 | dvwa | 4.09% | 231.8MiB / 5.792GiB | 3.91% |
| 14:55:20 | juice-shop | 9.42% | 342.7MiB / 5.792GiB | 5.78% |
| 14:55:27 | dvwa | 4.16% | 230.6MiB / 5.792GiB | 3.89% |
| 14:55:27 | juice-shop | 8.72% | 342.7MiB / 5.792GiB | 5.78% |
| 14:55:34 | dvwa | 4.32% | 231.2MiB / 5.792GiB | 3.90% |
| 14:55:34 | juice-shop | 10.29% | 342.7MiB / 5.792GiB | 5.78% |
| 14:55:41 | dvwa | 3.80% | 231.7MiB / 5.792GiB | 3.91% |
| 14:55:41 | juice-shop | 9.52% | 342.7MiB / 5.792GiB | 5.78% |
| 14:55:48 | dvwa | 4.41% | 232.2MiB / 5.792GiB | 3.91% |
| 14:55:48 | juice-shop | 10.42% | 342.7MiB / 5.792GiB | 5.78% |
| 14:55:55 | dvwa | 3.95% | 232.7MiB / 5.792GiB | 3.92% |
| 14:55:55 | juice-shop | 9.16% | 342.7MiB / 5.792GiB | 5.78% |
| 14:56:02 | dvwa | 4.09% | 233.5MiB / 5.792GiB | 3.94% |
| 14:56:02 | juice-shop | 8.82% | 342.7MiB / 5.792GiB | 5.78% |
| 14:56:09 | dvwa | 4.39% | 233.7MiB / 5.792GiB | 3.94% |
| 14:56:09 | juice-shop | 9.04% | 343MiB / 5.792GiB | 5.78% |
| 14:56:17 | dvwa | 3.98% | 234.3MiB / 5.792GiB | 3.95% |
| 14:56:17 | juice-shop | 9.08% | 342.7MiB / 5.792GiB | 5.78% |
| 14:56:24 | dvwa | 4.04% | 234.8MiB / 5.792GiB | 3.96% |
| 14:56:24 | juice-shop | 10.10% | 342.7MiB / 5.792GiB | 5.78% |
| 14:56:31 | dvwa | 3.96% | 235.2MiB / 5.792GiB | 3.97% |
| 14:56:31 | juice-shop | 9.26% | 342.7MiB / 5.792GiB | 5.78% |
| 14:56:38 | dvwa | 7.97% | 236MiB / 5.792GiB | 3.98% |
| 14:56:38 | juice-shop | 14.95% | 342.7MiB / 5.792GiB | 5.78% |
| 14:56:45 | dvwa | 7.43% | 237.1MiB / 5.792GiB | 4.00% |
| 14:56:45 | juice-shop | 16.00% | 342.8MiB / 5.792GiB | 5.78% |
| 14:56:52 | dvwa | 8.83% | 238.1MiB / 5.792GiB | 4.01% |
| 14:56:52 | juice-shop | 24.99% | 342.8MiB / 5.792GiB | 5.78% |
| 14:56:59 | dvwa | 12.53% | 239.2MiB / 5.792GiB | 4.03% |
| 14:56:59 | juice-shop | 19.74% | 343.7MiB / 5.792GiB | 5.79% |
| 14:57:07 | dvwa | 11.94% | 240.6MiB / 5.792GiB | 4.06% |
| 14:57:07 | juice-shop | 18.98% | 343.7MiB / 5.792GiB | 5.79% |
| 14:57:14 | dvwa | 11.63% | 242.2MiB / 5.792GiB | 4.08% |
| 14:57:14 | juice-shop | 22.41% | 344MiB / 5.792GiB | 5.80% |
| 14:57:21 | dvwa | 13.55% | 243.5MiB / 5.792GiB | 4.11% |
| 14:57:21 | juice-shop | 33.68% | 343.7MiB / 5.792GiB | 5.79% |
| 14:57:28 | dvwa | **15.03%** | 244.9MiB / 5.792GiB | 4.13% |
| 14:57:28 | juice-shop | 36.25% | 343.7MiB / 5.792GiB | 5.80% |
| 14:57:35 | dvwa | 13.78% | 246.8MiB / 5.792GiB | 4.16% |
| 14:57:35 | juice-shop | 27.61% | 343.7MiB / 5.792GiB | 5.80% |
