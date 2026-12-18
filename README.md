<p align="center">
  <a href="https://www.notion.so/cho-study/Portfolio-1dd0d2ff761780499de1f1820cb1e078">
    <img src="./assets/banner.svg" alt="Seongwon Cho — Cloud·DevSecOps & Security Researcher" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://www.notion.so/cho-study/Portfolio-1dd0d2ff761780499de1f1820cb1e078">
    <img src="https://img.shields.io/badge/Portfolio-Notion-181B22?style=flat-square&logo=notion&logoColor=white" alt="Notion Portfolio" />
  </a>
  <a href="https://www.securious.co.kr">
    <img src="https://img.shields.io/badge/Blog-securious.co.kr-181B22?style=flat-square&logo=rss&logoColor=60A5FA" alt="Blog" />
  </a>
  <a href="https://www.linkedin.com/in/seongwon-cho-legend-won-649584312/">
    <img src="https://img.shields.io/badge/LinkedIn-Seongwon_Cho-181B22?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:won33103310@gmail.com">
    <img src="https://img.shields.io/badge/Email-won33103310%40gmail.com-181B22?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

<br />

### About

B.S. candidate in **Industrial Security** at **Chung-Ang University** (Senior).  
I focus on **Kubernetes runtime security & DAST pipelines**, **vulnerability research & responsible disclosure**, **zero-plaintext security backend architecture**, and **empirical AI agent authorization research**.

> Full case studies, architecture diagrams, papers, and award records are maintained in my **[Notion Portfolio](https://www.notion.so/cho-study/Portfolio-1dd0d2ff761780499de1f1820cb1e078)**.

---

### Selected Work & Research

| Domain | Project / Research | Verified Outcome & Role | Reference |
| :--- | :--- | :--- | :--- |
| **Cloud · DevSecOps** | **SecuBank DevSecOps Golden Path** | Built 4-layer k3s runtime security (OWASP ZAP · Falco · Cilium · kube-bench), PSA `restricted` hardening, DefectDojo/Slack automation, gRPC SQLi & BOLA PoC (`gitops-manifest-repo` 21/32 commits) | [Docs](https://securious-decsecops.github.io/secubank-docs/) · [GitOps](https://github.com/securious-DecSecOps/gitops-manifest-repo) |
| **CVE Research** | **CVE-2026-14279** | Authenticated Subscriber to Admin Privilege Escalation in WordPress *Wholesale Market <= 2.2.2* (**CVSS 3.1 8.8 High · CWE-269**, Finder) | [NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-14279) · [Wordfence](https://www.wordfence.com/threat-intel/vulnerabilities/wordpress-plugins/wholesale-market/wholesale-market-222-authenticated-subscriber-privilege-escalation-via-role-required-parameter) |
| **Security Architecture** | **University Research Security Platform (PoC)** | Sole backend owner of Zero-Plaintext management server (FastAPI · PostgreSQL · Argon2 · PyJWT · AD audit, 384/833 commits) — **2026 Regional Innovation Excellence Award** | [Presentation](https://youtu.be/K9Zc1f6FJLk) |
| **AI Security · DB** | **AI Agent Revocation TOCTOU Empirical Study** | Evaluated 4 DBMSs across 764 runs (check-only **95/96** violations → row-lock re-check **0/48** violations) — **1st Academic Festival Award** | [Interactive Study](https://www.securious.co.kr/academic-festival-2026/) |
| **Offensive Platform** | **Korean Pentesting Playground (`vulunch.kr`)** | KITRI WhiteHat School 3rd · Implemented `WH_AIR` Admin/Manager & Spring4Shell chain; 2-week live run (**110 users · 317 flags · 84.6% helpful**) | [WH_AIR](https://github.com/WHS-PentestingPlayground/WH_AIR) |
| **Open-Source Labs & Tools** | **HTTP/2 CONNECT Lab · CAU e-Class MCP · LightOn · kr-vulhub** | Envoy HTTP/2 SSRF lab, Claude MCP OAuth server, Dark-Pattern Chrome extension, GeoServer `CVE-2023-25157` reproduction | [HTTP/2](https://github.com/legendwon/Playing-with-HTTP-2-CONNECT) · [MCP](https://github.com/legendwon/cau-eclass-mcp) · [LightOn](https://github.com/seCAUrity/lighton) · [PR #289](https://github.com/gunh0/kr-vulhub/pull/289) |

---

### Core Technical Stack

| Area | Technologies |
| :--- | :--- |
| **Cloud · DevSecOps** | Kubernetes (k3s), ArgoCD, Helm, Cilium · Hubble, Falco, kube-bench, DefectDojo, Jenkins, Docker, AWS |
| **Offensive · AppSec** | OWASP ZAP, Burp Suite, PHP/Web Vulnerability Research, SQLi · BOLA · OAuth/OIDC · JWT · SSRF, gRPC DAST, Chainalysis Reactor |
| **Backend · Database** | Python (FastAPI, SQLAlchemy 2, Alembic, pytest), C, SQL, PostgreSQL, MySQL, MariaDB, CockroachDB, Argon2 · PyJWT, Linux |
| **AI Security** | AI Agent Authorization / TOCTOU, Adversarial ML & Machine Unlearning, AgentDojo, MCP |

---

### Verified Recognition

- **CVE-2026-14279** — Official NVD & Wordfence Intelligence Credit (`CVSS 8.8 High`, 2026.08)
- **1st Industrial & Convergence Security Academic Festival Award** — Chung-Ang University (2026.11)
- **2026 Regional Innovation Talent Festival Excellence Award** — Data Analysis / Security / Defense Track (2026.11)
- **2025 International Industrial Security Paper Competition Encouragement Award** — KAIS (OT Machine Unlearning, 2025.10)
- **2024 Entrue DX Journal Student Paper Competition Encouragement Award** — LG CNS (2024)
- **2024 WhiteHat International Academic Conference — 3rd Place** · **2024 CAU PIPIT Encouragement Award**
