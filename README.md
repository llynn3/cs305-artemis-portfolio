## 📁 Portfolio Artifact — Artemis Financial Vulnerability Assessment (Project One)

**Author:** Rodelynne Lumanog 
**Date:** 2025-08-24

### Reflection (Journal)

**Client & what they needed**  
Artemis Financial is a consulting firm that creates personalized financial plans (savings, retirement, investments, insurance). Their public web app touches sensitive PII/financial data. They asked our team at Global Rain to review the app, find risks, and recommend practical security fixes—especially around **secure communications** and **data integrity** during file/data transfer.

**What I did well & why secure code matters**  
I mapped assets and trust boundaries, lined them up with **OWASP Top 10** and **STRIDE**, and ranked issues by **likelihood × impact**. For each risk I tied a specific control and a way to verify it. Writing secure code protects privacy, prevents data tampering, avoids fines/reputational damage, and basically keeps the business running.

**What was tricky / helpful**  
Sorting real dependency risks from false positives took the most time. Building a quick data-flow diagram and threat model helped me focus on the highest-value fixes instead of chasing everything.

**How I added layers of security & what I’d use next time**  
I recommended: enforce **TLS 1.2/1.3** + **HSTS**, set secure cookie flags, validate input and encode output, add CSRF protections, keep least-privilege access, and verify integrity with **SHA-256** (or **HMAC-SHA-256** when authenticity matters). Next time I’d combine **SAST** (Semgrep/SonarQube), **DAST** (ZAP/Burp), **SCA** (Dependency-Check/OSS Index/Snyk), plus an **SBOM** (CycloneDX) to guide mitigation choices.

**How I kept it functional & checked for new issues**  
I ran the app end-to-end, watched logs, confirmed headers/TLS settings, and re-scanned dependencies after changes to make sure I didn’t introduce new high-severity findings.

**Resources/tools I’ll reuse**  
OWASP ASVS + Cheat Sheets, OWASP Top 10, STRIDE threat modeling, Dependency-Check/OSS Index, Spring Boot hardening basics, and good config hygiene (no secrets in git, pinned versions).

**What I’d show an employer from this work**  
A clean assessment PDF with the asset list, threat model, prioritized risk table, and a concrete mitigation plan—plus proof I connect findings to actions and tests.
