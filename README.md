### Seongwon Cho

Security engineer focused on authorization: finding access-control flaws, reproducing them, and building the controls that stop them.
Senior, Industrial Security, Chung-Ang University (Seoul).

- **Vulnerability research.** Subscriber-to-administrator privilege escalation in a WordPress plugin, [CVE-2026-14279](https://nvd.nist.gov/vuln/detail/CVE-2026-14279) (CVSS 8.8, CWE-269). One more CVE assigned via Wordfence, pending publication.
- **AI agent authorization.** TOCTOU race between permission revocation and agent writes, reproduced on PostgreSQL, MySQL, MariaDB and CockroachDB: 95/96 violations with lock-free checks, 0/48 with a row-lock re-check inside the write transaction. Top award (최우수상), 1st Industrial & Convergence Security Academic Festival. [Write-up](https://www.securious.co.kr/academic-festival-2026/)
- **Kubernetes runtime security.** Runtime and DAST owner on a six-person DevSecOps team: ZAP, Falco, Cilium and kube-bench deployed via ArgoCD GitOps, findings consolidated in DefectDojo and Slack. [Docs](https://securious-decsecops.github.io/secubank-docs/)
- **Research data protection.** Management server (FastAPI, PostgreSQL) for a university research-security PoC that never stores plaintext documents or file keys. Excellence award (우수상), 2026 Regional Innovation Talent Festival. [Demo](https://youtu.be/K9Zc1f6FJLk)
- **Web pentest and secure coding (coursework).** Hardened a vulnerable PHP board: prepared statements, upload MIME checks, session regeneration, bcrypt. In a separate assessment of a music streaming app, chained UNION SQL injection, admin login, a web shell and internal DB access, and reported seven high-risk findings.
- **vulunch.** Korean pentest training platform by a six-person WHS team. I built the airline scenario's admin features and a Spring4Shell attack chain; 110 users and 317 flag submissions in two weeks. [GitHub](https://github.com/WHS-PentestingPlayground/WH_AIR)

Also: [HTTP/2 CONNECT SSRF wargame](https://github.com/legendwon/Playing-with-HTTP-2-CONNECT) · [CAU e-Class MCP server](https://github.com/legendwon/cau-eclass-mcp) · [LightOn](https://github.com/seCAUrity/lighton) (2nd place, ASCII-THON) · GeoServer CVE-2023-25157 reproduction ([PR to kr-vulhub](https://github.com/gunh0/kr-vulhub/pull/289))

[Portfolio (Korean)](https://cho-study.notion.site/1dd0d2ff761780499de1f1820cb1e078) · [Blog](https://www.securious.co.kr) · [LinkedIn](https://www.linkedin.com/in/seongwon-cho-legend-won-649584312/) · won33103310@gmail.com
