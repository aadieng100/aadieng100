# Abdoul Aziz Dieng

### Software & AppSec Engineer · Founder of AADSec · Open-Source Contributor
Dakar, Senegal (UTC/GMT) · Open to Remote & International Opportunities

I build high-reliability software — from **AADSec**, a local-first application security scanner and verified AI remediation workbench (Desktop App & CLI), to open-source security contributions, a Go constraint-satisfaction solver optimized >3,500× (36s → under 10ms), and production cloud infrastructures on AWS & GCP.

My focus: application security, algorithms, performance, and systems that are verifiable by design.

🌐 **AADSec:** [www.aadsec.xyz](https://www.aadsec.xyz) — free offline security scans & verified AI fixes (pay only when an isolated re-scan confirms the bug is gone) · [Install in 1 line](https://www.aadsec.xyz/install) · [View sample HTML report](https://aadieng100.github.io/aadsec-public/examples/report-demo.html)

---

## Core Stack

| Area | Tools |
| :--- | :--- |
| Languages | Go, Java, Python, TypeScript (Rust in progress — see featured projects) |
| Backend & Data | Spring Boot, NestJS, Prisma, PostgreSQL, DynamoDB, REST APIs |
| Algorithms & Testing | Data structures, backtracking/DFS, search pruning, unit testing, edge-case validation, debugging |
| Containers & CI/CD | Docker, Docker Compose, Kubernetes, Helm, GitHub Actions, AWS CodePipeline, ArgoCD |
| Cloud & IaC | AWS (Lambda, EKS, EC2, ALB, RDS, S3, IAM, KMS), Terraform, Linux, Bash |
| Security | SAST, SCA, IaC & secret scanning (Opengrep, gosec, Bandit, Trivy, Checkov, Gitleaks), CISA KEV / FIRST EPSS |
| Observability | Prometheus, Grafana, logging, health checks, runbooks |

---

## Featured Projects

### 01. AADSec — Local-First Security Scanner & Verified AI Remediation (Founder)

**Website:** [www.aadsec.xyz](https://www.aadsec.xyz) · **Install & Docs:** [aadsec-public](https://github.com/aadieng100/aadsec-public)  
**Focus:** Product Engineering, Defensive Security Tooling (Blue Team), Go Desktop & CLI Architecture, Docker Isolation

A local-first application security workbench (Desktop App **AADSec Local** + CLI `aadsec` / `aadsec-agent` for macOS, Linux, and Windows) combining **free unlimited offline scanning** with **verified AI remediation** where users only pay when an isolated re-scan proves the vulnerability is gone.

- **Offline 6-Engine Detection (`aadsec scan`):** Orchestrates 6 open-source engines (**Gitleaks**, **Trivy**, **Opengrep** with 76 clean-room SAST rules, **gosec**, **Bandit**, and **Checkov**) inside an isolated `--network none --read-only` container with read-only source mounts.
- **Exploitability Ranking & Executive Reporting:** Deduplicates findings across engines, ranks issues from Critical to Low using offline **CISA KEV** and **FIRST EPSS** exploitability scores, and exports standalone Light/Dark HTML, JSON, CSV, and Markdown reports.
- **Zero-Cost Local Fixes & Verified AI Patches (`aadsec-agent`):** Fixes hardcoded secrets (Gitleaks) and 28 common code/IaC patterns locally in deterministic Go for **$0 (0 credits)**; for complex bugs, masks secrets locally, shows an explicit file preview before sending, blocks `#nosec` / `checkov:skip` bypasses (anti-Goodhart) and syntax errors, and runs an automatic isolated re-scan (`NOT DETECTED AFTER PATCH`) before you apply (with 1-click `Undo`).
- **Benchmarked on 17 Open-Source Repositories:** Reproducibly tested across 17 major open-source projects (`ollama`, `n8n`, `langchain`, `open-webui`, `excalidraw`, etc.), generating **82 double-scan verified patches** — [view sample HTML report](https://aadieng100.github.io/aadsec-public/examples/report-demo.html).

---

### 02. Tetris Optimizer — Go Algorithmic Optimization Engine

**Repository:** [tetris-optimizer](https://github.com/aadieng100/tetris-optimizer)  
**Focus:** Go, Algorithms, Backtracking, Performance Optimization, Testing

A high-performance constraint-satisfaction solver that packs tetrominoes into the smallest possible square.

- Reduced solver runtime from 36s to under 10ms (>3,500× speedup) using symmetry breaking, cell-first backtracking DFS, and empty-space pruning.
- Starts from the mathematically minimal board size and prunes search branches that exceed the maximum allowed empty cells.
- Validated correctness with an exhaustive test suite covering standard, complex, and edge-case boards plus negative test cases.

---

### 03. AI Evaluation Task Manager — LLM Benchmarking Platform

**Repository:** [AI_Evaluation_Task_Manager](https://github.com/aadieng100/AI_Evaluation_Task_Manager)  
**Focus:** TypeScript, NestJS, Prisma, PostgreSQL, React 18, Terraform

A full-stack platform for benchmarking and scoring LLM outputs side-by-side with strict evaluation workflows.

- Built a modular NestJS REST API with DTO validation, dependency injection, and Swagger/OpenAPI documentation.
- Enforced atomic evaluation submissions with `prisma.$transaction`, so review submission and task state transition can never be left inconsistent.
- Stored flexible multi-criteria metrics (Accuracy, Safety, Latency, Conciseness) in PostgreSQL JSONB without schema migration overhead.
- Wrote Terraform-ready AWS infrastructure (VPC, RDS PostgreSQL, App Runner) for reproducible deployment.

---

### 04. GPU Kernel Benchmark Suite — C++ Performance Engineering

**Repository:** [gpu-kernel-benchmark-suite](https://github.com/aadieng100/gpu-kernel-benchmark-suite)  
**Focus:** C++20, CUDA, Performance Tuning, Profiling

A GPU kernel optimization suite for GEMM workloads across C++20, CUDA, and WebGPU/WGSL.

- Implemented SRAM tiling and float4 SIMD optimizations with Nsight Compute profiling.
- Structured benchmarks for reproducible, comparable performance measurements.

---

### 05. Multi-Tier CI/CD Platform — Automated Delivery Workflows

**Repository:** [devsecops_project02](https://github.com/aadieng100/devsecops_project02)  
**Focus:** GitHub Actions, AWS, Terraform, Java, Spring Boot, Docker

A production-inspired CI/CD platform for automated build, test, security, and deployment workflows.

- Built a GitHub Actions pipeline with automated testing, secret scanning, SAST, IaC checks, container scans, DAST, deployment, and teardown.
- Designed a multi-tier AWS architecture with public ALB, private Auto Scaling Groups, and isolated RDS PostgreSQL.
- Implemented OIDC-based keyless AWS authentication and reusable Terraform modules.

---

### 06. GuardianPy — Python CLI Tooling

**Repository:** [guardianpy](https://github.com/aadieng100/guardianpy)  
**Focus:** Python, CLI Design, Policy-as-Code, CI/CD Gating

A local-first CLI tool that detects Dockerfile and Terraform misconfigurations before code reaches CI/CD.

- Built modular scanners for Dockerfile, Terraform, and AWS S3/IAM posture checks.
- Designed POSIX exit codes so the tool acts as a deterministic CI/CD gate.
- Generated Markdown reports and Slack/Discord notifications for developer feedback.

---

## Open-Source Contributions & Additional Projects

- **[aquasecurity/trivy (PR #11248)](https://github.com/aquasecurity/trivy/pull/11248)** — Fixed a Rust/Cargo dependency-tree blind spot where direct dependencies declared without an explicit version were dropped during scanning (merged & thanked in [Trivy release notes #11789](https://github.com/aquasecurity/trivy/discussions/11789)).
- [KubeSecure-GitOps](https://github.com/aadieng100/KubeSecure-GitOps) — Hardened GitOps platform on AWS EKS with Helm, ArgoCD, and Terraform.
- [devsecops_project01](https://github.com/aadieng100/devsecops_project01) — Ephemeral AWS developer environments with Terraform, GitHub Actions, Prometheus, Grafana, and automated teardown.
- [aadsec-demo-vulnerable](https://github.com/aadieng100/aadsec-demo-vulnerable) — Intentionally vulnerable demo repository used to benchmark and showcase AADSec security reports (educational use only).

---

## Professional Background

- **Founder & Creator of AADSec** (Dieng Tech & Services) — local-first security scanner & verified AI remediation workbench ([www.aadsec.xyz](https://www.aadsec.xyz))
- **AI Technical Contributor – DevSecOps & Cloud Security** at Mercor (Remote, US) — designing and evaluating end-to-end DevSecOps, IaC security, and automated remediation workflows for frontier AI agents
- **Technical Co-Founder & Lead Engineer** at KaartSanté — digital health platform, Java/Spring Boot backend on AWS
- **Software Engineering Program** — Zone01 Dakar / 01Edu Framework (50+ projects delivered)
- **B.Sc. Computer Engineering & Software Engineering** — UNIVERSAT
- **Google Cybersecurity Professional Certificate** · **EF SET English C1 Advanced**

---

## Current Focus

- Building and shipping AADSec (`aadsec` offline scanner & `aadsec-agent` verified remediation) for engineering teams shipping on GitHub, Docker, and AWS
- Open to senior backend / platform software engineering roles (remote)
- Developer tooling, CLI design, algorithms, and performance optimization

---

## Contact

- Website: [aadsec.xyz](https://aadsec.xyz)
- Email: [contact@aadsec.xyz](mailto:contact@aadsec.xyz)
- LinkedIn: [linkedin.com/in/aadieng](https://linkedin.com/in/aadieng) · [AADSec on LinkedIn](https://www.linkedin.com/company/aadsec/)
