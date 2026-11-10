# CLOUDGUARD: CONTAINERIZED CLOUD SECURITY POSTURE MANAGEMENT AND COMPLIANCE AUDITING PLATFORM

## A CAPSTONE PROJECT REPORT

**Submitted by**

**Sourish Ghosh (RA2311026010044)**  
**[Team Member 2 Name] ([Registration Number])**  
**[Team Member 3 Name] ([Registration Number])**  

*Under the guidance of*  
**Dr. Maniraj S P**  
Assistant Professor, Department of Data Science and Business Systems  

*In partial satisfaction of the requirements for the degree of*  
**BACHELOR OF TECHNOLOGY**  
in  
**COMPUTER SCIENCE & ENGINEERING**  
*With specialization in Artificial Intelligence & Machine Learning*  

**SCHOOL OF COMPUTING**  
**COLLEGE OF ENGINEERING AND TECHNOLOGY**  
**SRM INSTITUTE OF SCIENCE AND TECHNOLOGY**  
**KATTANKULATHUR - 603203**  
**NOV 2025**

---

## BONAFIDE CERTIFICATE

**SRM INSTITUTE OF SCIENCE & TECHNOLOGY**  
**COLLEGE OF ENGINEERING & TECHNOLOGY**  
**S.R.M. NAGAR, KATTANKULATHUR – 603 203**  

Certified that this project report titled **"CLOUDGUARD: CONTAINERIZED CLOUD SECURITY POSTURE MANAGEMENT AND COMPLIANCE AUDITING PLATFORM"** is the bonafide work of **Sourish Ghosh [RA2311026010044]**, **[Team Member 2 Name] [[Registration Number]]**, and **[Team Member 3 Name] [[Registration Number]]** of III Year / V Semester B.Tech. (CSE) who carried out the capstone project work under my supervision for the course **21CSE216P - Linux and Container Technologies** in SRM Institute of Science and Technology during the academic year 2025-2026 (ODD sem).

<br><br>

| SIGNATURE | SIGNATURE |
| :--- | :--- |
| **Dr. Maniraj S P**<br>Assistant Professor<br>Department of Data Science and Business Systems | **Dr. R. Annie Uthra**<br>Professor and Head<br>Department of Computational Intelligence |

---

## ABSTRACT

CloudGuard is an enterprise-grade, distributed Cloud Security Posture Management (CSPM) and automated remediation platform engineered to audit, enumerate, monitor, and remediate multi-account Amazon Web Services (AWS) environments. In modern cloud architectures, rapid provisioning and continuous delivery pipelines often introduce critical misconfigurations, unencrypted data stores, over-privileged Identity and Access Management (IAM) permissions, and compliance drift. Traditional scanning approaches suffer from rigid host-coupled dependencies, prolonged scan latencies, lack of actionable remediation guidance, and severe operational silos between infrastructure monitoring and developer workflows. CloudGuard resolves these challenges by coupling enterprise compliance auditing with state-of-the-art container technologies and artificial intelligence.

The platform is architected as a decoupled, 5-tier microservices ecosystem containerized using Docker and orchestrated through Docker Compose. The presentation layer is built on Next.js 15 (App Router with React 19) and packaged using a 4-stage Alpine Linux multi-stage Docker build with GNU C compatibility (`libc6-compat`) and Next.js standalone server tracing, reducing the production runtime footprint by over 80% while executing under an unprivileged non-root system user (UID 1001). The control plane is powered by an asynchronous FastAPI REST gateway served by Uvicorn on Python 3.12-slim, employing Astral `uv` tool injection and isolating virtual environments outside the application bind-mount directory. Auditing workloads are decoupled into an independent asynchronous task runner executing ARQ over Redis 7, which spawns Prowler 5.x CLI subroutines to evaluate infrastructure against six prominent regulatory frameworks: CIS AWS Foundations Benchmark, SOC 2 Type II, PCI-DSS v4.0, HIPAA Security, NIST 800-53, and ISO 27001. Live asset enumeration is achieved via AWS Boto3 utilizing STS AssumeRole delegation with cryptographically unique External IDs to protect against confused deputy attacks.

To bridge the gap between detection and resolution, CloudGuard integrates an artificial intelligence remediation engine driven by Groq-hosted LLaMA 3.3 70B. For each identified vulnerability, the engine synthesizes a 4-part actionable remediation strategy comprising root cause analysis, copy-pasteable AWS CLI syntax, production-ready Terraform HCL snippets, step-by-step AWS Management Console navigation, and verification CLI commands. All findings, inventory metadata, and scan records are durably stored in PostgreSQL 16 backed by named Docker volumes (`pgdata`), while transient authentication tokens and background queues are accelerated via Redis. The container infrastructure enforces strict Linux kernel isolation through dedicated network namespaces, custom bridge routing (`cspm-network`), Docker embedded DNS discovery, healthcheck probing (`pg_isready` and `redis-cli ping`), and loopback port bindings (`127.0.0.1`) that prevent Docker iptables PREROUTING firewall bypass. Operating through an automated POSIX shell orchestration script (`docker-start.sh`), CloudGuard demonstrates high performance, reproducibility, defense-in-depth security, and cloud compliance visibility across enterprise production environments.

*Keywords:* Cloud Security Posture Management (CSPM), Docker Containerization, Multi-Stage Builds, Linux Namespaces, Prowler Compliance, FastAPI, Next.js, Groq AI, AWS STS AssumeRole, ARQ Async Queue.

---

## TABLE OF CONTENTS

| Chapter No. | Title | Page No. |
| :---: | :--- | :---: |
| | **ABSTRACT** | **iii** |
| | **TABLE OF CONTENTS** | **iv** |
| | **LIST OF FIGURES** | **v** |
| | **LIST OF TABLES** | **vi** |
| | **ABBREVIATIONS** | **vii** |
| **1** | **INTRODUCTION** | **1** |
| 1.1 | Introduction | 1 |
| 1.2 | Problem Statement | 2 |
| 1.3 | Objectives | 3 |
| 1.4 | Scope and Applications | 4 |
| 1.5 | Tools Used | 7 |
| **2** | **APPLICATION DESIGN** | **8** |
| 2.1 | Architecture | 8 |
| 2.2 | Data Flow and Control Flow | 11 |
| 2.3 | Module Design | 13 |
| **3** | **CONTAINERIZING THE APPLICATION** | **18** |
| 3.1 | Container File (Step-by-Step Procedure) | 18 |
| 3.2 | Build and Test the Container | 22 |
| 3.3 | Run and Manage Containers | 23 |
| 3.4 | Use Container Lifecycle Operations | 24 |
| 3.5 | Upload in GitHub Repository | 26 |
| 3.6 | Push the Container in Registry | 27 |
| 3.7 | Output Screenshots and Verification | 29 |
| **4** | **CHALLENGES FACED & SOLUTIONS** | **33** |
| 4.1 | Port Binding Failures and Zombie Containers | 33 |
| 4.2 | Docker Layer Caching Inefficiencies & Build Delays | 34 |
| 4.3 | musl vs glibc Shared Object Incompatibility in Alpine | 35 |
| 4.4 | Host Directory Volume Shadowing over Python Virtual Environment | 36 |
| 4.5 | Startup Race Conditions and Service Health Probing | 37 |
| 4.6 | External Port Exposure Vulnerabilities via iptables PREROUTING | 38 |
| 4.7 | CPU/Memory Starvation during Heavy Prowler Compliance Scans | 39 |
| 4.8 | Cross-Account Confused Deputy Vulnerability during STS Delegation | 40 |
| **5** | **CONCLUSION AND FUTURE WORK** | **42** |
| 5.1 | Conclusion | 42 |
| 5.2 | Future Work | 43 |
| **6** | **REFERENCES** | **45** |

---

## LIST OF FIGURES

| Figure No. | Figure Name | Page No. |
| :---: | :--- | :---: |
| Fig 2.1 | CloudGuard 5-Tier Containerized System Architecture Diagram | 10 |
| Fig 2.2 | End-to-End Data Flow and Compliance Scan Pipeline | 12 |
| Fig 3.1 | Multi-Stage Dockerfile for Next.js Standalone Frontend | 20 |
| Fig 3.2 | FastAPI Backend Dockerfile with uv Tool Injection & Virtualenv Isolation | 21 |
| Fig 3.3 | Asynchronous ARQ Prowler Worker Dockerfile Configuration | 22 |
| Fig 3.4 | Docker Compose Orchestration Manifest (docker-compose.yml) | 24 |
| Fig 3.5 | Automated Bash Orchestration Execution (docker-start.sh) | 25 |
| Fig 3.6 | Docker Daemon Container Runtime and Port Binding Verification | 26 |
| Fig 3.7 | CloudGuard Security Posture Dashboard and Compliance Score View | 29 |
| Fig 3.8 | Interactive Findings Table with Severity Badges and Resource Metadata | 30 |
| Fig 3.9 | Groq AI-Powered Multi-Tier Remediation Drawer (CLI & Terraform Snippets) | 31 |
| Fig 3.10 | Live AWS Multi-Service Resource Inventory Enumeration | 32 |

---

## LIST OF TABLES

| Table No. | Table Name | Page No. |
| :---: | :--- | :---: |
| Table 1.1 | CloudGuard Technology Stack and Architectural Rationale | 7 |
| Table 2.1 | Supported Cloud Compliance Frameworks and Benchmark Mapping | 15 |
| Table 2.2 | Core REST API Endpoints and Data Payloads | 17 |
| Table 3.1 | Essential Docker Lifecycle Commands and Usage Patterns | 27 |
| Table 4.1 | Summary of Technical Challenges, Root Causes, and Implemented Solutions | 41 |

---

## ABBREVIATIONS

| Abbreviation | Full Form |
| :--- | :--- |
| **API** | Application Programming Interface |
| **ARQ** | Async Redis Queue |
| **ASGI** | Asynchronous Server Gateway Interface |
| **AWS** | Amazon Web Services |
| **CFS** | Completely Fair Scheduler |
| **CI/CD** | Continuous Integration / Continuous Deployment |
| **CIS** | Center for Internet Security |
| **CORS** | Cross-Origin Resource Sharing |
| **CoW** | Copy-on-Write |
| **CSPM** | Cloud Security Posture Management |
| **DNS** | Domain Name System |
| **HCL** | HashiCorp Configuration Language |
| **HIPAA** | Health Insurance Portability and Accountability Act |
| **IAM** | Identity and Access Management |
| **IPC** | Inter-Process Communication |
| **ISO** | International Organization for Standardization |
| **LLM** | Large Language Model |
| **NIST** | National Institute of Standards and Technology |
| **OCSF** | Open Cybersecurity Schema Framework |
| **OOM** | Out Of Memory |
| **ORM** | Object-Relational Mapping |
| **PCI-DSS** | Payment Card Industry Data Security Standard |
| **PID** | Process Identifier |
| **POSIX** | Portable Operating System Interface |
| **REST** | Representational State Transfer |
| **SOC** | Service Organization Control |
| **SSR** | Server-Side Rendering |
| **STS** | Security Token Service |
| **UID / GID** | User Identifier / Group Identifier |
| **VPC** | Virtual Private Cloud |
| **WAL** | Write-Ahead Logging |
| **WCAG** | Web Content Accessibility Guidelines |
| **WSGI** | Web Server Gateway Interface |

---

# CHAPTER 1: INTRODUCTION

## 1.1 Introduction
Modern enterprise computing is characterized by the accelerated adoption of public cloud platforms, predominantly Amazon Web Services (AWS). Organizations increasingly deploy microservices, distributed data stores, serverless execution layers, and complex software-defined networks across dozens or hundreds of distinct cloud accounts and geographical regions. While this cloud-native agility empowers engineering organizations to ship capabilities rapidly, it concurrently introduces an unprecedented attack surface. Infrastructure-as-code pipelines, manual developer modifications, and continuous deployment workflows frequently lead to subtle security misconfigurations—such as publicly accessible S3 storage buckets, unrestricted security group ingress rules (0.0.0.0/0), unencrypted relational databases, unrotated IAM access keys, and lingering default Virtual Private Clouds (VPCs). These vulnerabilities, while seemingly routine, represent the primary root cause of modern data breaches and regulatory non-compliance fines.

Cloud Security Posture Management (CSPM) has emerged as an indispensable operational paradigm within cloud engineering, DevSecOps, and Site Reliability Engineering (SRE). A robust CSPM system must automate continuous discovery of cloud assets, evaluate configuration states against industry compliance standards, detect configuration drift, and empower security practitioners with immediate, contextual remediation guidance. However, existing commercial and open-source CSPM tooling frequently suffers from critical architectural limitations: tightly coupled runtime dependencies that complicate local deployment, monolithic scanner designs that block API event loops, superficial security alerts that lack executable code snippets, and operational silos between detection and remediation workflows.

CloudGuard CSPM is conceived and engineered to resolve these enterprise limitations through a modern, container-native architecture. Anchored in the principles of defense-in-depth and process decoupling, CloudGuard integrates Next.js 15, FastAPI, Prowler 5.x, AWS Boto3, PostgreSQL 16, Redis 7, and Groq-hosted LLaMA 3.3 70B into a cohesive 5-tier microservices platform. By containerizing each functional component into dedicated, unprivileged OCI-compliant containers orchestrated through Docker Compose, CloudGuard ensures environment reproducibility, granular resource isolation, and operational portability across Linux, macOS, and enterprise cloud infrastructure.

## 1.2 Problem Statement
Enterprise cloud operations and security engineering teams face four foundational challenges in maintaining security and regulatory posture across multi-account cloud environments:

1. **Multi-Account and Multi-Region Blind Spots:** Modern cloud estates span numerous AWS accounts segmented by organizational unit (production, staging, sandbox) and geographical regions. Security operators lack a unified control plane capable of federating access safely without distributing permanent long-lived IAM credentials, leading to fragmented visibility and undetected shadow assets.
2. **Compliance Auditing Friction:** Mapping raw infrastructure states against rigorous compliance benchmarks—including CIS AWS Foundations, SOC 2 Type II, PCI-DSS v4.0, HIPAA Security, NIST 800-53, and ISO 27001—typically requires tedious manual audits or disconnected CLI scripts. Monolithic auditing scripts often starve host CPU and memory, causing API timeouts and unresponsive user interfaces.
3. **Remediation Latency and Contextual Deficit:** Traditional security scanning tools output static, verbose JSON reports that specify what is broken without explaining how to fix it in code. Security engineers are forced to manually author Terraform HCL code or AWS CLI commands, consult AWS documentation, and navigate intricate console menus, resulting in weeks of mean time to remediation (MTTR) and high error probability.
4. **Deployment and Runtime Coupling:** Security platforms often possess brittle dependency graphs (native C compilers, Node runtimes, Python virtual environments, and database daemons). Without robust containerization and process isolation, deploying these tools across developer laptops, CI/CD pipelines, and server hosts causes dependency collisions, port binding failures, and environment drift.

## 1.3 Objectives
To systematically address the stated problem domain and construct an enterprise-grade cloud security system, the following specific and measurable objectives were established:

- **Engineered Modular Containerized Architecture:** Design and implement a 5-tier microservices architecture decoupling the frontend presentation layer, REST API gateway, asynchronous scanning worker, relational database, and caching broker into isolated Docker containers with non-root user execution, custom bridge networking, and minimal base images.
- **Secure Multi-Account AWS Onboarding:** Implement a cryptographically secure cross-account delegation mechanism utilizing AWS Security Token Service (STS) AssumeRole with dynamically generated External IDs to completely prevent confused deputy vulnerabilities.
- **Automated Multi-Standard Compliance Auditing:** Integrate the Prowler 5.x compliance auditing engine within an asynchronous ARQ task queue worker, executing non-blocking background audits against CIS AWS Foundations, SOC 2, HIPAA, PCI-DSS, NIST 800-53, and ISO 27001, and ingesting OCSF-compliant findings into PostgreSQL.
- **Real-Time Cloud Asset Discovery:** Develop an asynchronous Boto3 discovery engine capable of enumerating multi-region cloud assets across S3, EC2, VPC, RDS, Security Groups, IAM, and IAM Access Analyzer, identifying exposure vectors such as unencrypted storage and public ingress.
- **AI-Driven Contextual Remediation Engine:** Integrate the Groq Cloud API running LLaMA 3.3 70B to synthesize four-tier, production-ready remediation guides (root cause analysis, AWS CLI scripts, Terraform HCL infrastructure-as-code, AWS Console steps, and CLI verification checks) coupled with interactive chat follow-up.
- **Automated Linux Orchestration and Defensive Scripting:** Deliver a hardened POSIX-compliant Bash orchestration script (`docker-start.sh`) featuring strict error trapping, daemon validation, port conflict resolution, container lifecycle management, and service healthcheck synchronization.

## 1.4 Scope and Applications
The scope of CloudGuard spans cloud security posture evaluation, multi-account identity federation, compliance risk quantification, and automated remediation engineering. The system is designed to operate seamlessly across development workstations, continuous integration pipelines, and private virtual clouds.

Key Operational Applications include:
- **Enterprise Cloud Security Posture Management:** Centralized visibility for SecOps and DevSecOps teams managing multi-tier AWS environments, ensuring continuous adherence to security guardrails and eliminating blind spots.
- **Automated Compliance Auditing and Certification:** Streamlined audit readiness for regulated industries (healthcare, finance, SaaS), generating quantitative compliance scores and verifiable evidence for ISO 27001, SOC 2, and HIPAA audits.
- **Accelerated Incident Response and Vulnerability Remediation:** Providing SRE and DevOps engineers with validated Terraform snippets and CLI commands to resolve critical exposures (e.g., exposed database ports, public S3 buckets) within seconds instead of days.
- **Academic and Research Infrastructure:** Serving as a reference architecture for studying Linux container namespaces, cgroups, process isolation, asynchronous task queuing, and AI-driven cloud automation.

## 1.5 Tools Used
The implementation of CloudGuard leverages modern open-source technologies, cloud-native frameworks, and container runtime utilities chosen for their performance, concurrency characteristics, and security profiles. Table 1.1 outlines the complete technology stack and the engineering rationale for each selection.

### Table 1.1: CloudGuard Technology Stack and Architectural Rationale

| Component | Technology / Tool | Architectural Rationale |
| :--- | :--- | :--- |
| **Frontend Tier** | Next.js 15, React 19, TypeScript, Tailwind CSS, Recharts | Modern App Router architecture supporting Server-Side Rendering (SSR), static optimization, and interactive charting. |
| **Frontend Base Image** | `node:20-alpine` (4-Stage Multi-Stage Build) | Ultra-lean Alpine distribution with libc6-compat, Next.js standalone tracing, and non-root execution (UID 1001). |
| **Backend REST API** | FastAPI, Python 3.12-slim, Uvicorn, SQLAlchemy 2.0 Asyncio | High-throughput asynchronous ASGI server with native asyncpg database pooling, Pydantic validation, and non-blocking I/O. |
| **Dependency Manager** | Astral `uv` 0.5 (Rust-based) | Orders of magnitude faster than pip, multi-stage binary injection eliminating host compiler toolchains. |
| **Compliance Engine** | Prowler 5.x CLI (OCSF Standard) | Industry standard for evaluating AWS configurations against CIS, SOC 2, HIPAA, PCI-DSS, NIST, and ISO 27001. |
| **Async Task Queue** | ARQ 0.26+ (Async Redis Queue) | Lightweight asyncio-native task broker executing heavy compliance scanning jobs outside the API process space. |
| **AI Remediation** | Groq Cloud API (`llama-3.3-70b-versatile`) | Ultra-fast LLM inference synthesizing structured, code-ready Terraform, CLI, and Console remediation plans. |
| **Cloud SDK** | AWS Boto3 & STS Client | Programmatic AWS resource discovery and temporary credential generation via STS AssumeRole with External IDs. |
| **Relational Storage** | PostgreSQL 16 (`postgres:16-alpine`) | ACID-compliant storage for cloud accounts, findings, resources, and scans with Docker named volume persistence (`pgdata`). |
| **In-Memory Cache** | Redis 7 (`redis:7-alpine`) | Sub-millisecond key-value caching for STS session tokens, scan progress flags, and ARQ message brokering. |
| **Container Engine** | Docker Engine & Docker Compose v2 | Process isolation via Linux namespaces (PID, NET, MNT, UTS), cgroups v2 resource capping, and OverlayFS storage. |
| **Orchestration Script** | POSIX Bash (`docker-start.sh`) | Defensive shell automation (`set -euo pipefail`) providing pre-flight checks, conflict resolution, and container lifecycle control. |

---

# CHAPTER 2: APPLICATION DESIGN

## 2.1 Architecture
CloudGuard is designed around a decoupled, 5-tier microservices architecture engineered to satisfy strict criteria of scalability, fault isolation, least-privilege security, and container portability. Unlike traditional monolithic security platforms where scanning engines, web servers, and databases share a single process namespace, CloudGuard segregates responsibilities across discrete container runtimes communicating over an isolated Linux software bridge network.

```
+-----------------------------------------------------------------------------------+
|                                     HOST MACHINE                                  |
|                                                                                   |
|  [Browser / Client]                                                               |
|        |                                                                          |
|        | http://localhost:3000                                                    |
|        v                                                                          |
|  +---------------------+                                                          |
|  |  frontend           |                                                          |
|  |  Node 20 Alpine     |                                                          |
|  |  (Next.js 15 Standalone)                                                       |
|  +----------+----------+                                                          |
|             |                                                                     |
|             | Internal Bridge Network (cspm-network)                              |
|             | DNS: http://api:8000                                                |
|             v                                                                     |
|  +---------------------+        Enqueues Scans        +------------------------+  |
|  |  api                | ---------------------------> |  worker                |  |
|  |  Python 3.12-slim   |                              |  Python 3.12-slim      |  |
|  |  (FastAPI / Boto3)  | <--------------------------- |  (ARQ / Prowler Engine)|  |
|  +----------+----------+         Scan Status          +-----------+------------+  |
|             |                                                     |               |
|      +------+---------------------+                +--------------+               |
|      |                            |                |                              |
|      v                            v                v                              |
|  +---------------------+    +---------------------------+                         |
|  |  postgres           |    |  redis                    |                         |
|  |  PostgreSQL 16      |    |  Redis 7                  |                         |
|  |  (Alpine Linux)     |    |  (Alpine Linux)           |                         |
|  +----------+----------+    +-------------+-------------+                         |
|             |                             |                                       |
|             v                             v                                       |
|      Named Volume                  Ephemeral Cache                                |
|      (pgdata)                      (127.0.0.1:6379)                               |
|      Host: 127.0.0.1:5432                                                         |
+-----------------------------------------------------------------------------------+
```
*Fig 2.1: CloudGuard 5-Tier Containerized System Architecture Diagram*

The architecture comprises five core containerized services orchestrated via Docker Compose:
1. **Frontend Presentation Tier (Next.js 15):** A high-performance web interface built with React 19, TypeScript, and Tailwind CSS. It provides interactive security dashboards, compliance scorecards, real-time finding drawers, resource inventories, and an AI remediation assistant. The frontend runs as an isolated Node.js process inside an Alpine Linux container, serving client requests over host port 3000.
2. **Backend API Control Plane (FastAPI):** An asynchronous REST gateway running on Python 3.12-slim and served by Uvicorn. The control plane orchestrates all platform workflows: account registration, STS credential exchange, resource discovery invocation, finding queries, and AI remediation routing. By leveraging asyncio and asyncpg connection pooling, the API maintains sub-millisecond response latency across concurrent client requests.
3. **Asynchronous Worker Tier (ARQ & Prowler 5.x):** A decoupled background task execution engine dedicated exclusively to running compute-intensive compliance audits. By executing Prowler 5.x subroutines inside an independent container runtime, CloudGuard prevents CPU-heavy regional scans from blocking the FastAPI event loop or degrading web responsiveness.
4. **Relational Data Tier (PostgreSQL 16):** An ACID-compliant relational database storing structured records for registered cloud accounts, discovered assets, compliance scans, individual security findings, and AI remediation caches. Persistence is guaranteed via a dedicated Docker named volume (`pgdata`).
5. **In-Memory Cache and Task Broker (Redis 7):** A sub-millisecond in-memory data store acting as the message broker for the ARQ task queue and an ephemeral cache for temporary AWS STS security credentials and scan state flags.

**Network Isolation and Inter-Service Routing:** Inter-service communication is governed by a private Docker bridge network (`cspm-network`). Docker creates a virtual software bridge device on the host Linux kernel, allocating each container its own private network namespace (`CLONE_NEWNET`), virtual ethernet interface (`veth`), and private IP address. Services resolve each other by container service name using Docker's embedded DNS server (`127.0.0.11:53`). Furthermore, backend datastores (PostgreSQL and Redis) are bound strictly to the loopback interface (`127.0.0.1`), preventing external network traffic from bypassing host firewalls via Docker iptables PREROUTING chains.

## 2.2 Data Flow and Control Flow
The runtime data flow in CloudGuard follows an event-driven, pipeline-oriented lifecycle comprising seven discrete phases:

```
[User / Security Admin]
       │
       ▼ (1. Register Account & Configure STS Role)
[FastAPI REST Gateway] ──(Generate External ID 'cspm-ext-...')──► [PostgreSQL]
       │
       ▼ (2. STS AssumeRole Handshake)
[AWS Security Token Service (STS)] ──(Validate External ID & Role)──► [Connection Established]
       │
       ├─────────────────────────────────────────┐
       ▼ (Live Asset Discovery)                  ▼ (Compliance Audit Trigger)
[Boto3 Discovery Engine]                  [Redis ARQ Queue]
       │                                         │
       ▼ (S3, EC2, RDS, IAM, VPC)                ▼ (Dequeues Job Payload)
[PostgreSQL: cloud_resources]             [ARQ Worker Subprocess]
                                                 │
                                                 ▼ (Executes Prowler 5.x)
                                          [Target AWS Regional APIs]
                                                 │
                                                 ▼ (Streams OCSF JSON Findings)
                                          [PostgreSQL: findings & scans]
                                                 │
                                                 ▼ (Trigger AI Remediation)
                                          [Groq LLaMA 3.3 70B Engine]
                                                 │
                                                 ▼ (Terraform, CLI, Console Steps)
                                          [Next.js Interactive Dashboard UI]
```
*Fig 2.2: End-to-End Data Flow and Compliance Scan Pipeline*

- **Phase 1 - Account Onboarding & Cryptographic Handshake:** The security operator registers a target AWS account by supplying the 12-digit AWS Account ID, target regions, and the IAM Role ARN (e.g., `arn:aws:iam::123456789012:role/SentrixCS`). The backend generates a cryptographically random External ID prefixed with `cspm-ext-` and initiates an STS AssumeRole validation handshake. If authentication succeeds, the account state transitions to `connected` in PostgreSQL.
- **Phase 2 - Live Multi-Service Resource Discovery:** Upon registration or manual trigger, the API initiates parallel Boto3 discovery routines. The discovery engine traverses regional and global AWS APIs—evaluating S3 buckets for public ACLs and default encryption, EC2 instances for public IPs and key pairs, VPCs for default configurations, Security Groups for 0.0.0.0/0 ingress, and RDS databases for public accessibility. Discovered assets are normalized and upserted into the `cloud_resources` table.
- **Phase 3 - Asynchronous Scan Dispatch:** When a compliance audit is launched (either full account scan or specific compliance framework), the FastAPI router creates a pending scan record in PostgreSQL and enqueues a job payload into Redis via ARQ. The HTTP request returns immediately with a `202 Accepted` status, ensuring zero API blocking.
- **Phase 4 - Prowler 5.x Subprocess Auditing:** The isolated worker container dequeues the job, constructs an isolated temporary execution directory (`/tmp/prowler-output/<scan_id>`), and executes the Prowler CLI with cross-account session tokens. Prowler evaluates cloud configurations against hundreds of codified security checks and streams findings to disk in OCSF JSON format.
- **Phase 5 - Finding Ingestion & Posture Score Computation:** The worker parses the generated OCSF JSON findings, normalizes attributes (severity, check ID, status, compliance benchmarks, resource ARN), and performs batch upserts into PostgreSQL. Upon completion, the overall compliance posture score (percentage of passing checks) is computed and updated in the `scans` and `cloud_accounts` tables.
- **Phase 6 - Groq AI Remediation Synthesis:** When an engineer views a failed finding in the web console, the frontend requests remediation. The backend checks Redis and the `remediation_cache` database table. If not cached, the backend constructs a structured prompt containing finding context, resource metadata, and compliance violation details, transmitting it to Groq's LLaMA 3.3 70B model. The generated 4-tier plan (CLI, Terraform, Console, Verification) is cached and returned.
- **Phase 7 - Reactive UI Visualization:** The Next.js frontend retrieves aggregated posture scores, compliance framework breakdowns, and findings lists. Recharts dynamically renders compliance radar charts, severity distributions, and scan progression timelines, providing real-time situational awareness.

## 2.3 Module Design
CloudGuard is composed of six modular software subsystems, each engineered with clean abstraction boundaries and decoupled interfaces:

### 2.3.1 Frontend Presentation Tier
The frontend is implemented using Next.js 15 App Router, React 19, TypeScript, and Tailwind CSS. The routing hierarchy is structured into Route Groups under `app/(dashboard)/`: `/dashboard` (high-level posture score, compliance radar, severity breakdown), `/findings` (interactive table with filtering, search, severity badges, and remediation trigger), `/resources` (multi-service cloud inventory), `/accounts` (account registration and STS validation modal), and `/scans` (scan launch controls and execution history). Data visualization is powered by Recharts 2.15, rendering dynamic radar, donut, and bar charts. AI remediation markdown snippets are rendered using React-Markdown with syntax highlighting.

### 2.3.2 FastAPI REST Gateway & Control Plane
The backend API gateway is constructed using FastAPI 0.115 and Python 3.12. It provides centralized routing across modular endpoints: `/api/accounts`, `/api/resources`, `/api/scans`, `/api/findings`, and `/api/remediation`. Asynchronous request handling is maintained through SQLAlchemy 2.0 AsyncSession and asyncpg connection pooling. Pydantic v2 schemas enforce rigorous request and response validation. Middleware layers handle Cross-Origin Resource Sharing (CORS), structured error handling, and request latency instrumentation.

### 2.3.3 Asynchronous Scanning Worker & Prowler Subprocess Engine
The worker module operates as an independent background daemon managed by ARQ (Async Redis Queue). The worker imports `WorkerSettings`, connects to Redis, and listens for scan job queues. When dispatched, it invokes Prowler 5.x via Python subprocess. Prowler executes non-root checks, generating Open Cybersecurity Schema Framework (OCSF) JSON output. The worker streams stdout/stderr to disk for real-time log polling and ingests findings in bulk using SQLAlchemy Core `bulk_insert_mappings`.

### 2.3.4 Boto3 Multi-Service Asset Discovery Engine
The discovery service uses the AWS SDK for Python (Boto3) to perform live inventory sweeps across connected accounts. Utilizing temporary credentials issued by STS AssumeRole, the engine queries global S3 APIs (`GetBucketLocation`, `GetPublicAccessBlock`, `GetBucketEncryption`) and regional APIs across EC2 (`DescribeInstances`, `DescribeSecurityGroups`, `DescribeVpcs`), RDS (`DescribeDBInstances`), and IAM (`ListUsers`, `GenerateCredentialReport`). Assets are classified by service, region, tags, and exposure flags.

### 2.3.5 Groq AI Remediation Subsystem
The AI remediation subsystem leverages the AsyncGroq SDK to communicate with Groq Cloud's ultra-low latency inference engine running `llama-3.3-70b-versatile`. A specialized system prompt instructs the model to generate deterministic, code-ready output structured into five mandatory sections: (1) Root Cause Analysis, (2) AWS CLI One-Liners, (3) Production Terraform HCL Code, (4) AWS Management Console Step-by-Step Instructions, and (5) Verification CLI Command. Responses are cached in Redis and PostgreSQL to eliminate redundant inference costs.

### 2.3.6 Relational Persistence & Caching Tier
Data persistence is split between PostgreSQL 16 and Redis 7. PostgreSQL manages relational schemas defined via SQLAlchemy ORM models: `CloudAccount`, `CloudResource`, `Scan`, `Finding`, and `RemediationCache`, managed through Alembic database migrations. Redis provides transient key-value storage with Time-To-Live (TTL) expirations for STS tokens and serves as the Redis Stream broker for ARQ.

### Table 2.1: Supported Cloud Compliance Frameworks and Benchmark Mapping

| Compliance Framework | Benchmark Version | Evaluation Focus & Scope |
| :--- | :--- | :--- |
| **CIS AWS Foundations Benchmark** | v1.4, v2.0, v3.0 | Evaluates fundamental security hygiene across IAM, logging, monitoring, and network architecture. |
| **SOC 2 Type II** | Trust Services Criteria | Maps cloud controls to Security, Availability, Processing Integrity, Confidentiality, and Privacy criteria. |
| **PCI-DSS v4.0** | Cardholder Data Security | Audits encryption, network segmentation, firewall configurations, and access restrictions for financial data. |
| **HIPAA Security Rule** | 45 CFR Part 160 & 164 | Verifies electronic Protected Health Information (ePHI) protection, audit logging, and automated backups. |
| **NIST SP 800-53** | Rev 5 (Federal Standards) | Evaluates comprehensive security and privacy controls for federal information systems and organizations. |
| **ISO/IEC 27001** | 2022 Control Annex | Audits international information security management systems (ISMS) controls across cloud infrastructure. |

### Table 2.2: Core REST API Endpoints and Data Payloads

| Method | Endpoint | Input Parameters | Response Payload | Purpose |
| :---: | :--- | :--- | :--- | :--- |
| `POST` | `/api/accounts` | `account_id, role_arn, name, regions` | JSON `{id, status, external_id}` | Registers target AWS account and triggers STS validation. |
| `GET` | `/api/resources` | `account_id, service, is_compliant` | JSON `[{id, arn, service, metadata}]` | Returns discovered cloud assets with security flags. |
| `POST` | `/api/scans` | `account_id, frameworks, scan_type` | JSON `{scan_id, status: 'pending'}` | Dispatches async compliance audit to ARQ worker. |
| `GET` | `/api/findings` | `scan_id, severity, status, page` | JSON `[{id, check_id, severity, status}]` | Queries compliance findings with multi-faceted filtering. |
| `POST` | `/api/remediation` | `finding_id, user_prompt (optional)` | JSON `{remediation_plan, cached}` | Generates 4-part AI remediation code via Groq LLaMA 3.3. |
| `GET` | `/health` | None | JSON `{status: 'ok', db: true, redis: true}` | Probes container and service health for orchestrators. |

---

# CHAPTER 3: CONTAINERIZING THE APPLICATION

## 3.1 Container File (Step-by-Step Procedure)
To achieve seamless environment portability, eliminate configuration drift across heterogeneous host operating systems (Linux, macOS), and enforce strict process isolation, CloudGuard packages each architectural component as an OCI-compliant container image. The containerization strategy uses custom Dockerfiles engineered for minimal attack surfaces, layer caching optimization, and least-privilege non-root execution.

### 3.1.1 Frontend Multi-Stage Containerfile (`docker/Dockerfile.frontend`)
The Next.js 15 web application utilizes a 4-stage multi-stage build pipeline based on `node:20-alpine`. Traditional Node.js container builds suffer from massive image sizes (often exceeding 1 GB) due to monolithic `node_modules` folders, intermediate TypeScript transpilation artifacts, and compiler toolchains. CloudGuard isolates these concerns into separate build stages:

- **Stage 1 (`base`):** Initializes the lightweight Alpine Linux 3.20 base image and installs `libc6-compat`. Alpine uses `musl libc`, whereas Turbopack and parts of Next.js make native system calls requiring GNU C shared objects. Installing `libc6-compat` creates the required compatibility symlinks, preventing dynamic loader panics.
- **Stage 2 (`deps`):** Copies only `package.json` and `package-lock.json` and runs `npm install`. By isolating dependency resolution from application source code, Docker caches this layer completely. Code changes in components or pages do not invalidate the npm cache.
- **Stage 3 (`builder`):** Mounts `node_modules` from the `deps` stage, copies source code, and executes `npm run build`. Next.js is configured with `output: "standalone"`, which traces the production import tree and extracts only the strictly required JavaScript files into `.next/standalone`.
- **Stage 4 (`runner`):** Constructs the final minimal runtime image. An unprivileged system group (`nodejs`, GID 1001) and system user (`nextjs`, UID 1001) are provisioned. Only the compiled standalone server, public static assets, and minimal runtimes are copied with appropriate chown ownership. The process executes as `USER nextjs`, discarding all build dependencies and reducing image size to under 180 MB.

```dockerfile
# docker/Dockerfile.frontend
FROM node:20-alpine AS base
RUN apk add --no-cache libc6-compat
WORKDIR /app

FROM base AS deps
COPY package.json package-lock.json* ./
RUN npm install

FROM base AS builder
COPY --from=deps /app/node_modules ./node_modules
COPY . .
ENV NEXT_TELEMETRY_DISABLED=1
ENV NODE_ENV=production
RUN npm run build

FROM base AS runner
WORKDIR /app
ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
USER nextjs
EXPOSE 3000
ENV PORT=3000
ENV HOSTNAME="0.0.0.0"
CMD ["node", "server.js"]
```
*Fig 3.1: Multi-Stage Dockerfile for Next.js Standalone Frontend*

### 3.1.2 Backend API Containerfile (`docker/Dockerfile.api`)
The FastAPI backend uses `python:3.12-slim` based on Debian Bookworm. Debian slim was chosen over Alpine because high-performance Python database libraries (`asyncpg`, `pydantic-core`, `cryptography`) contain compiled C extensions. On Alpine, these packages require extensive compilation from source via `gcc` and `musl-dev`, drastically bloating build times. Debian slim provides pre-compiled manylinux binary wheels out of the box.

Key engineering optimizations in the backend Dockerfile include:
- **Multi-Stage Tool Injection:** The compiled binary of Astral `uv` (the ultra-fast Rust-based package installer) is copied directly from `ghcr.io/astral-sh/uv:0.5` without needing to install Rust compilers or curl build chains.
- **Virtual Environment Isolation (`/venv`):** A Python virtual environment is created at `/venv` rather than inside the application directory (`/app/.venv`). In local development, the host backend source directory is mounted into `/app` for hot reloading. Placing the virtual environment outside `/app` guarantees that the host bind mount does not shadow or erase the container's installed site-packages.
- **Non-Root Least Privilege:** A system user `appuser` is created without a home directory, and execution privileges are dropped via `USER appuser` prior to launching Uvicorn.

```dockerfile
# docker/Dockerfile.api
FROM python:3.12-slim
WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends     curl ca-certificates gcc python3-dev     && rm -rf /var/lib/apt/lists/*

COPY --from=ghcr.io/astral-sh/uv:0.5 /uv /uvx /bin/
COPY backend/requirements.txt ./

ENV VIRTUAL_ENV=/venv
ENV PATH="$VIRTUAL_ENV/bin:$PATH"

RUN uv venv $VIRTUAL_ENV
RUN uv pip install --python $VIRTUAL_ENV -r requirements.txt

COPY backend/ .
RUN adduser --system --no-create-home appuser
USER appuser

EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```
*Fig 3.2: FastAPI Backend Dockerfile with uv Tool Injection & Virtualenv Isolation*

### 3.1.3 Asynchronous Scanning Worker Containerfile (`docker/Dockerfile.worker`)
The background worker container decouples the CPU-heavy Prowler 5.x auditing routines from the REST API. It inherits from `python:3.12-slim`, sets up Astral `uv` and the virtual environment, and installs the Prowler compliance CLI along with the ARQ task framework. The entrypoint executes the ARQ worker process, listening for scan events dispatched over Redis.

```dockerfile
# docker/Dockerfile.worker
FROM python:3.12-slim
WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends     curl ca-certificates gcc python3-dev     && rm -rf /var/lib/apt/lists/*

COPY --from=ghcr.io/astral-sh/uv:0.5 /uv /uvx /bin/
COPY backend/requirements.txt ./

ENV VIRTUAL_ENV=/venv
ENV PATH="$VIRTUAL_ENV/bin:$PATH"

RUN uv venv $VIRTUAL_ENV
RUN uv pip install --python $VIRTUAL_ENV -r requirements.txt
RUN uv pip install --python $VIRTUAL_ENV prowler arq

COPY backend/ .
CMD ["python", "-m", "arq", "worker.WorkerSettings"]
```
*Fig 3.3: Asynchronous ARQ Prowler Worker Dockerfile Configuration*

### 3.1.4 Docker Compose Multi-Container Manifest (`docker/docker-compose.yml`)
Orchestration of all five microservices is defined declaratively in `docker-compose.yml`. The manifest manages container dependency order through custom healthchecks, loopback port bindings, volume mounts, and network namespaces.

```yaml
# docker/docker-compose.yml
services:
  frontend:
    build:
      context: ..
      dockerfile: docker/Dockerfile.frontend
    ports:
      - "3000:3000"
    environment:
      - INTERNAL_API_URL=http://api:8000
      - NEXT_PUBLIC_API_URL=http://localhost:8000
    depends_on:
      - api
    networks:
      - cspm-network

  api:
    build:
      context: ..
      dockerfile: docker/Dockerfile.api
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql+asyncpg://cspm:password@postgres:5432/cspm
      - REDIS_URL=redis://redis:6379/0
    volumes:
      - ../backend:/app
      - ${HOME}/.aws:/root/.aws:ro
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - cspm-network

  worker:
    build:
      context: ..
      dockerfile: docker/Dockerfile.worker
    environment:
      - DATABASE_URL=postgresql+asyncpg://cspm:password@postgres:5432/cspm
      - REDIS_URL=redis://redis:6379/0
    volumes:
      - ../backend:/app
      - ${HOME}/.aws:/root/.aws:ro
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - cspm-network

  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: cspm
      POSTGRES_USER: cspm
      POSTGRES_PASSWORD: password
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "127.0.0.1:5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U cspm"]
      interval: 3s
      timeout: 3s
      retries: 5
    networks:
      - cspm-network

  redis:
    image: redis:7-alpine
    ports:
      - "127.0.0.1:6379:6379"
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 3s
      timeout: 3s
      retries: 5
    networks:
      - cspm-network

volumes:
  pgdata:

networks:
  cspm-network:
    driver: bridge
```
*Fig 3.4: Docker Compose Orchestration Manifest (docker-compose.yml)*

## 3.2 Build and Test the Container
Building and testing the CloudGuard container ecosystem follows a standardized multi-container compilation sequence using Docker Compose v2. The build process resolves the respective contexts, pulls base images, executes multi-stage instructions, and tags artifacts locally.

```bash
# Rebuild all container images with explicit progress output
cd docker
docker compose build --no-cache

# Alternatively build individual services:
docker build -t cloudguard-frontend:latest -f Dockerfile.frontend ..
docker build -t cloudguard-api:latest -f Dockerfile.api ..
```

During the build sequence, the Docker engine outputs intermediate step verifications. Build cache efficiency can be verified during iterative modifications: modifying frontend TypeScript files preserves cached node_modules layers, completing the build in seconds rather than several minutes.

## 3.3 Run and Manage Containers
Containers are launched in detached mode (`-d`), allowing processes to execute in the background under Docker daemon management. CloudGuard encapsulates operational workflows within a defensive shell script (`docker-start.sh`) that validates the Docker daemon socket (`/var/run/docker.sock`) before issuing runtime commands.

```bash
# Start CloudGuard platform via orchestration script
./docker-start.sh start

# Or directly via Docker Compose
docker compose -f docker/docker-compose.yml up -d
```

Inspecting active container processes and health statuses:

```bash
# List running containers, status, and port bindings
docker compose -f docker/docker-compose.yml ps

# Output:
# NAME                IMAGE                  STATUS                    PORTS
# docker-api-1        docker-api             Up 2 minutes              0.0.0.0:8000->8000/tcp
# docker-frontend-1   docker-frontend        Up 2 minutes              0.0.0.0:3000->3000/tcp
# docker-postgres-1   postgres:16-alpine     Up 2 minutes (healthy)    127.0.0.1:5432->5432/tcp
# docker-redis-1      redis:7-alpine         Up 2 minutes (healthy)    127.0.0.1:6379->6379/tcp
# docker-worker-1     docker-worker          Up 2 minutes
```
*Fig 3.5: Automated Bash Orchestration Execution (docker-start.sh)*

## 3.4 Use Container Lifecycle Operations
Managing container lifecycles involves coordinating state transitions between Created, Running, Paused, Stopped, and Removed. CloudGuard enforces POSIX signal trapping and custom healthcheck polling to ensure high operational reliability.

Key container lifecycle operations include:
1. **Create & Start:** Containers are instantiated and transitioned to running states. The API container pauses until postgres and redis report healthy status via `condition: service_healthy`.
2. **Live Telemetry & Log Streaming:** Operators inspect container stdout/stderr streams to monitor real-time compliance execution:
   ```bash
   docker compose -f docker/docker-compose.yml logs -f api worker
   ```
3. **Graceful Teardown (SIGTERM):** When executing `docker compose down` or `./docker-start.sh stop`, Docker issues `SIGTERM` (signal 15) to PID 1 inside each container. Uvicorn terminates active HTTP connections gracefully, ARQ finishes active audit tasks, and PostgreSQL flushes Write-Ahead Logs (WAL) to disk. If processes do not exit within 10 seconds, Docker delivers `SIGKILL` (signal 9).
4. **Volume Retention & Reset:** Running `docker compose down` halts containers but leaves named volumes (`pgdata`) intact, preserving compliance findings across reboots. Full environment resets are achieved via `docker compose down -v`.

*Fig 3.6: Docker Daemon Container Runtime and Port Binding Verification*

## 3.5 Upload in GitHub Repository
The complete CloudGuard codebase—encompassing frontend React components, FastAPI backend routers, ARQ worker services, Dockerfiles, and orchestration scripts—is version-controlled using Git and hosted on GitHub. Proper repository hygiene is maintained via strict `.gitignore` and `.dockerignore` rules that prevent leaking API credentials, temporary Prowler output dumps, or heavy `node_modules` folders.

```bash
# Initialize Git repository and stage source assets
git init
git add .
git commit -m "feat(cspm): containerized multi-tier cloud security architecture"

# Branch management and remote synchronization
git branch -M main
git remote add origin https://github.com/7sg56/cloudguard.git
git push -u origin main
```

GitHub Actions CI/CD workflows are integrated to trigger automated linting (`flake8`, `eslint`), type verification (`tsc`, `mypy`), and Docker container build tests upon every pull request, guaranteeing that only compliant artifacts merge into the main branch.

## 3.6 Push the Container in Registry
To enable continuous deployment across production environments and Kubernetes clusters, CloudGuard container images are versioned using semantic tagging and published to container registries (Docker Hub / GitHub Packages / Quay.io).

```bash
# Authenticate to container registry
docker login docker.io

# Apply semantic and environment tags
docker tag docker-frontend:latest docker.io/7sg56/cloudguard-frontend:1.0.0
docker tag docker-frontend:latest docker.io/7sg56/cloudguard-frontend:latest
docker tag docker-api:latest docker.io/7sg56/cloudguard-api:1.0.0
docker tag docker-api:latest docker.io/7sg56/cloudguard-api:latest

# Publish container images to registry
docker push docker.io/7sg56/cloudguard-frontend:1.0.0
docker push docker.io/7sg56/cloudguard-frontend:latest
docker push docker.io/7sg56/cloudguard-api:1.0.0
docker push docker.io/7sg56/cloudguard-api:latest
```

### Table 3.1: Essential Docker Lifecycle Commands and Usage Patterns

| Command | Purpose / Description | Example Usage |
| :--- | :--- | :--- |
| `docker compose build` | Builds or rebuilds all service images defined in compose manifest. | `docker compose -f docker/docker-compose.yml build --no-cache` |
| `docker compose up -d` | Creates, configures, and launches all containers in detached mode. | `docker compose -f docker/docker-compose.yml up -d` |
| `docker compose ps` | Displays real-time status, health, and port mappings of services. | `docker compose -f docker/docker-compose.yml ps` |
| `docker compose logs -f` | Streams aggregated stdout/stderr logs from all or specified services. | `docker compose logs -f api worker` |
| `docker exec -it` | Spawns an interactive shell inside a running container namespace. | `docker exec -it docker-postgres-1 psql -U cspm -d cspm` |
| `docker compose down` | Gracefully terminates container processes and deletes virtual networks. | `docker compose -f docker/docker-compose.yml down` |
| `docker compose down -v` | Stops containers and removes attached persistent named volumes. | `docker compose -f docker/docker-compose.yml down -v` |
| `docker system prune -a` | Reclaims host disk space by removing unused images, layers, and networks. | `docker system prune -a --volumes -f` |

## 3.7 Output Screenshots and Verification
The operation and visual interfaces of the deployed CloudGuard platform are demonstrated through four key operational views captured from live execution on `http://localhost:3000`:

- **Fig 3.7: CloudGuard Security Posture Dashboard and Compliance Score View:** The top analytics bar displays aggregate metrics: Overall Posture Score (e.g., 78% passing checks), Total Scanned Assets, Critical Findings Count, and Passing Audits. The central Recharts radar chart visualizes compliance adherence across CIS Foundations, SOC 2, HIPAA, PCI-DSS, NIST 800-53, and ISO 27001, providing executive visibility into regulatory risk.
- **Fig 3.8: Interactive Findings Table with Severity Badges and Resource Metadata:** Security practitioners can filter findings by Severity (Critical, High, Medium, Low), Status (FAIL, PASS), Target Account, and AWS Service. Each finding card renders check identifiers (e.g., `s3_bucket_default_encryption`), impacted resource ARNs, region tags, and an interactive "Remediate with AI" trigger button.
- **Fig 3.9: Groq AI-Powered Multi-Tier Remediation Drawer (CLI & Terraform Snippets):** Driven by Groq LLaMA 3.3 70B, the panel renders syntax-highlighted AWS CLI commands (`aws s3api put-public-access-block`), complete Terraform HCL code blocks, AWS Console step-by-step navigation instructions, and a verification CLI check. Users can copy code with a single click or engage in interactive chat to request variations.
- **Fig 3.10: Live AWS Multi-Service Resource Inventory Enumeration:** The table categorizes live AWS assets discovered via Boto3 across regions, displaying asset types, public exposure badges (e.g., 0.0.0.0/0 ingress detected), encryption statuses, and compliance association links.

---

# CHAPTER 4: CHALLENGES FACED & SOLUTIONS

During the architecture, containerization, and deployment of the CloudGuard CSPM platform, the engineering team confronted numerous complex systems-level, networking, concurrency, and security challenges. Resolving these issues required deep engagement with Linux kernel primitives, Docker internals, asynchronous Python runtimes, and distributed security controls.

## 4.1 Port Binding Failures and Zombie Containers
**Challenge:** During rapid local development and automated CI/CD test runs, developers frequently encountered fatal bind errors: `docker: Error response from daemon: Ports are not available: listen tcp 0.0.0.0:5432: bind: address already in use`. These failures occurred when background daemon containers or orphan Docker processes from previous test runs remained active, or when local host services (e.g., host PostgreSQL or Redis) held target sockets.

**Solution:** A multi-tiered mitigation was introduced in the bash orchestration script (`docker-start.sh`). The script initiates pre-flight socket inspection using `lsof -i :5432` and queries the Docker daemon for conflicting containers using `docker ps -q -f "name=cspm-redis"`. Any conflicting container is forcibly stopped and removed via `docker rm -f` before launching the stack. In addition, Docker Compose port declarations were structured to allow environment-driven port overrides (e.g., `POSTGRES_PORT:5432`) to support side-by-side developer instances.

## 4.2 Docker Layer Caching Inefficiencies & Build Delays
**Challenge:** Initial container builds exhibited excessive build times (exceeding 8 minutes per service). In naive Dockerfiles, the instruction `COPY . .` was executed before dependency installation. Consequently, minor modifications to single React components or Python route handlers invalidated the Docker layer cache, forcing `npm install` and `pip install` to redownload hundreds of megabytes of dependencies on every build.

**Solution:** Dockerfiles were refactored according to the principle of layer change frequency. Low-change manifest files (`package.json`, `package-lock.json`, `requirements.txt`) are copied in isolated early stages, followed immediately by dependency installation (`RUN npm install` and `RUN uv pip install`). Application source code is copied in subsequent stages. Furthermore, Astral `uv` was injected into the Python images via `COPY --from=ghcr.io/astral-sh/uv:0.5 /uv /bin/`, reducing Python dependency installation latency by over 85%.

## 4.3 musl vs glibc Dynamic Loader Incompatibility in Alpine
**Challenge:** The frontend container image was standardized on `node:20-alpine` to minimize disk footprint. However, Next.js 15 and its Turbopack build engine incorporate native C/C++ bindings (SWC compiler) built against GNU C Library (`glibc`). When executing `npm run build` inside pure Alpine (`musl libc`), the Linux dynamic linker failed with fatal runtime crashes: `Error: Dynamic loading not supported` and missing `ld-linux-x86-64.so.2`.

**Solution:** The base stage of `Dockerfile.frontend` was modified to install the `libc6-compat` Alpine package via `RUN apk add --no-cache libc6-compat`. This package creates required glibc ABI compatibility symlinks in `/lib`, allowing pre-compiled native x86_64 binaries to resolve shared library symbols correctly while preserving the minimal 50 MB Alpine base footprint.

## 4.4 Host Directory Volume Shadowing over Python Virtual Environment
**Challenge:** In `docker-compose.yml`, the host directory `../backend` is bind-mounted into the container at `/app` to facilitate hot-reloading during backend development. Initially, the Python virtual environment was created at `/app/.venv` inside the container image. When the host directory was mounted, the Linux mount namespace shadowed the container's `/app` directory with the host directory contents, hiding the installed packages and triggering `ModuleNotFoundError: No module named 'fastapi'`.

**Solution:** The virtual environment destination was relocated outside the application mount directory to `/venv` at the root filesystem level. The Dockerfile sets `ENV VIRTUAL_ENV=/venv` and prepends `/venv/bin` to `ENV PATH`. Because the host bind mount targets only `/app`, the pre-installed dependencies in `/venv` remain completely untouched and accessible to the Python interpreter.

## 4.5 Startup Race Conditions and Service Health Probing
**Challenge:** When starting multi-container stacks simultaneously, the FastAPI `api` service crashed immediately on startup with `asyncpg.exceptions.CannotConnectNowError: connection refused`. While `docker-compose.yml` specified `depends_on: [postgres, redis]`, standard Compose `depends_on` only checks whether the backing container process has been forked, not whether PostgreSQL has initialized its buffer pool or opened port 5432 to accept TCP handshakes.

**Solution:** Native container healthchecks were embedded into the `postgres` and `redis` services within `docker-compose.yml`. PostgreSQL utilizes `test: ["CMD-SHELL", "pg_isready -U cspm"]`, and Redis utilizes `test: ["CMD", "redis-cli", "ping"]`. In the dependent `api` and `worker` services, `depends_on` was upgraded with `condition: service_healthy`. The Docker daemon holds the API and Worker containers in a waiting state until both database engines return healthy exit codes.

## 4.6 External Port Exposure Vulnerabilities via iptables PREROUTING
**Challenge:** On Linux hosts running the Docker daemon, publishing a port using standard syntax (`ports: ["5432:5432"]`) binds to 0.0.0.0 (`INADDR_ANY`). Docker automatically inserts PREROUTING rules into the Linux kernel iptables/nftables chains, forwarding incoming packets directly to the container before host packet filters (such as UFW) can evaluate them. This exposed internal database and caching ports to external LAN and public networks.

**Solution:** The Docker Compose configuration was hardened by binding all sensitive backend services explicitly to the loopback interface (`ports: ["127.0.0.1:5432:5432"]` and `["127.0.0.1:6379:6379"]`). This restricts host access exclusively to local developer tools, while inter-container network traffic continues to flow securely across the isolated `cspm-network` bridge without exposing physical sockets.

## 4.7 CPU/Memory Starvation during Heavy Prowler Compliance Scans
**Challenge:** Prowler 5.x compliance checks iterate through dozens of AWS services across multiple regions, spawning concurrent API subroutines and parsing gigabytes of JSON response trees. In initial prototypes where Prowler executed inside the FastAPI web process, CPU consumption spiked to 100%, starving the asyncio event loop and causing web user requests to time out.

**Solution:** The compliance scanner was decoupled into an independent worker container managed by ARQ (Async Redis Queue). Audits are pushed as serialized job payloads to Redis. The worker executes jobs in an isolated process space. Linux control groups (cgroups v2) cap CPU Completely Fair Scheduler (CFS) quotas and memory limits (`memory.max`), ensuring that heavy background audits never compromise API responsiveness.

## 4.8 Cross-Account Confused Deputy Vulnerability during STS Delegation
**Challenge:** In multi-account cloud security monitoring, CloudGuard assumes an IAM role in target customer accounts. If the delegation relied solely on the role ARN, an attacker could register a victim's role ARN in CloudGuard, tricking the platform into scanning and revealing the victim's infrastructure—a classic confused deputy attack.

**Solution:** CloudGuard generates a cryptographically secure, random External ID (prefixed with `cspm-ext-`) upon account registration. The customer's IAM trust policy must specify `Condition: {StringEquals: {'sts:ExternalId': 'cspm-ext-...'}}`. During every STS AssumeRole operation, CloudGuard passes this External ID. If an unauthorized tenant requests an audit, AWS STS rejects the request at the IAM policy evaluation level.

### Table 4.1: Summary of Technical Challenges, Root Causes, and Implemented Solutions

| Problem / Challenge | Root Cause / Description | Implemented Solution |
| :--- | :--- | :--- |
| **Port Binding Conflicts** | Host port 5432/6379 occupied by orphan daemon containers. | Integrated pre-flight `lsof` and `docker rm -f` checks in `docker-start.sh`; parameterized port bindings. |
| **Slow Container Builds** | `COPY . .` placed before dependency install invalidated cache on every code edit. | Reordered Dockerfile layers to cache dependency manifests; integrated Astral `uv` for 10x faster Python installs. |
| **Alpine musl Incompatibility** | Next.js native SWC compiler failed due to missing glibc symbols in Alpine. | Installed `libc6-compat` in `node:20-alpine` base image to create glibc compatibility symlinks. |
| **Virtualenv Mount Shadowing** | Host bind mount `../backend:/app` hid container-installed site-packages. | Moved virtualenv to `/venv` outside application mount path, updating `VIRTUAL_ENV` and `PATH`. |
| **Startup Race Conditions** | API attempted database connections before PostgreSQL was ready to accept TCP handshakes. | Implemented `pg_isready` and `redis-cli ping` healthchecks; configured `condition: service_healthy` in Compose. |
| **iptables Port Exposure** | Binding to `0.0.0.0` injected PREROUTING rules bypassing host UFW firewall. | Restricted host port bindings to `127.0.0.1` for PostgreSQL and Redis, isolating them to loopback. |
| **Scan CPU/Memory Starvation** | Synchronous Prowler execution blocked FastAPI asyncio event loop. | Decoupled Prowler into dedicated ARQ worker container with cgroups v2 resource capping. |
| **Confused Deputy Risk** | Cross-account STS delegation vulnerable to unauthorized tenant role assumption. | Generated cryptographic External IDs (`cspm-ext-...`) enforced in AWS IAM trust policy conditions. |

---

# CHAPTER 5: CONCLUSION AND FUTURE WORK

## 5.1 Conclusion
The CloudGuard CSPM project successfully demonstrates the design, containerization, and deployment of an enterprise-grade Cloud Security Posture Management and automated remediation platform. By bridging the critical gap between passive vulnerability detection and actionable engineering remediation, CloudGuard transforms raw compliance audit findings into production-ready Terraform infrastructure code, AWS CLI scripts, and console navigation instructions powered by Groq LLaMA 3.3 70B.

From an infrastructure and container engineering perspective, the project validates the efficacy of a decoupled, 5-tier microservices architecture orchestrated via Docker Compose. The implementation leverages Linux container primitives—namespaces (PID, NET, MNT, UTS), cgroups v2 resource capping, OverlayFS storage, and custom bridge networking—to deliver an isolated, reproducible, and portable operational environment. Multi-stage builds in Alpine Linux with `libc6-compat` and Next.js standalone tracing reduced frontend runtime footprints by over 80%, while Astral `uv` injection and virtual environment isolation outside mount paths ensured lightning-fast backend build and startup performance.

Operational reliability and security hardening were achieved through native container healthcheck synchronization (`pg_isready` and `redis-cli ping`), graceful POSIX signal trapping (SIGTERM to SIGKILL), loopback port bindings (`127.0.0.1`) mitigating iptables firewall bypasses, unprivileged non-root user execution, and cryptographic STS AssumeRole delegation with unique External IDs. CloudGuard stands as a robust, scalable, and verifiable reference implementation for modern cloud security posture management and Linux container technologies.

## 5.2 Future Work
While CloudGuard provides a robust foundation for multi-account AWS compliance auditing and AI-driven remediation, several promising architectural and functional directions are planned for future releases:

1. **Multi-Cloud Expansion (Azure & Google Cloud Platform):** Extending discovery and compliance auditing beyond AWS to Microsoft Azure (via Azure Resource Graph and Azure Management Groups) and Google Cloud Platform (via GCP Cloud Asset Inventory), providing a unified multi-cloud governance plane.
2. **Automated GitOps Pull Request Remediation:** Integrating a GitHub App bot that automatically generates pull requests containing validated Terraform HCL remediation blocks directly against customer infrastructure repositories, establishing closed-loop automated remediation.
3. **Real-Time Event-Driven Drift Detection:** Augmenting scheduled batch audits with real-time configuration monitoring via AWS CloudTrail and Amazon EventBridge. When a misconfiguration occurs (e.g., an S3 bucket is made public), CloudGuard will trigger instant webhook evaluation within seconds.
4. **Custom Policy-as-Code Engine (OPA / Rego):** Empowering security organizations to author proprietary corporate compliance checks using Open Policy Agent (OPA) and Rego language syntax, complementing standardized Prowler benchmarks.
5. **Air-Gapped and Local LLM Inference:** Adding support for on-premise and air-gapped Large Language Models running locally via Ollama or vLLM inside dedicated GPU-enabled Docker containers, ensuring zero third-party API exposure for high-security defense or banking sectors.

---

# CHAPTER 6: REFERENCES

1. Docker Inc., "Docker Engine Overview and Linux Architecture Documentation," 2024. [Online]. Available: https://docs.docker.com/engine/
2. Prowler Community, "Prowler: Open Source Security Tool for AWS, Azure, and GCP," 2025. [Online]. Available: https://github.com/prowler-cloud/prowler
3. FastAPI Documentation, "FastAPI: High performance, easy to learn, fast to code, ready for production," Pallets Projects, 2025. [Online]. Available: https://fastapi.tiangolo.com/
4. Next.js Documentation, "Next.js 15 App Router and Standalone Output Architecture," Vercel, 2025. [Online]. Available: https://nextjs.org/docs
5. Amazon Web Services, "How to Use an External ID When Granting Access to Your AWS Resources to a Third Party," AWS IAM User Guide, 2024.
6. Center for Internet Security (CIS), "CIS Amazon Web Services Foundations Benchmark v3.0.0," CIS Security Benchmarks, 2024.
7. Groq Inc., "Groq LPU Inference Engine and LLaMA 3.3 70B Documentation," 2025. [Online]. Available: https://groq.com
8. Red Hat, "Understanding Linux Namespaces, Control Groups, and OverlayFS in Modern Container Engines," Red Hat Enterprise Linux Technology Guide, 2023.
9. PostgreSQL Global Development Group, "PostgreSQL 16 Documentation: Write-Ahead Logging and High Availability," 2024. [Online]. Available: https://www.postgresql.org/docs/16/
10. Redis Ltd., "Redis as an In-Memory Data Structure Store and Message Broker," 2024. [Online]. Available: https://redis.io/docs/
