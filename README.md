# Dawid Nowak

**IT Systems Specialist — ERP Integration & Automation** | Wrocław, Poland

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ddawidnowak-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ddawidnowak)
[![Email](https://img.shields.io/badge/Email-dnowak.pv%40gmail.com-444444?style=flat-square&logo=gmail&logoColor=white)](mailto:dnowak.pv@gmail.com)

I design, harden, and maintain enterprise automation platforms, fault-tolerant API/ERP integrations, and **Oracle Database 19c SQL/PL/SQL** solutions. In daily engineering work, I use AI-assisted workflows with **Google Antigravity**, **Google Gemini**, and **MCP (Model Context Protocol)**, run production self-hosted **n8n** infrastructure on **Docker / RHEL 9**, diagnose incidents with **Graylog (Lucene & Regex)**, and mentor teammates on **REST API** integrations and **n8n** automation.

---

## Featured Clean-Room Repositories

> All public repositories below are clean-room, synthetic-data architectural implementations distilled from real-world enterprise integration patterns — zero proprietary employer code or confidential data.

| Repository | Focus & Solved Failure Modes | Core Stack |
| --- | --- | --- |
| [**`n8n-hardened-compose-mcp`**](https://github.com/ddawidnowak/n8n-hardened-compose-mcp) | Hardened 4-container self-hosted **n8n** stack with isolated JS/Python task-runners, **Caddy** TLS/HTTP2/SSE proxy with corporate PKI (`NODE_EXTRA_CA_CERTS`, no SSL bypass), **`n8n-mcp`** server, SQLite WAL + filesystem binaries, V8 heap limits, SELinux guidance, and online backup/rollback scripts. | `Docker Compose` · `n8n` · `MCP` · `Caddy` · `RHEL 9` · `SELinux` · `Bash` |
| [**`idempotent-api-sync-and-utf8-guard`**](https://github.com/ddawidnowak/idempotent-api-sync-and-utf8-guard) | Transactional 1-by-1 **OpenAPI** sync engine with fail-closed fencing locks, automatic `HTTP 409` duplicate reconciliation, `HTTP 429` `Retry-After` backoff, and a dual **Node.js + Oracle 19c PL/SQL** multi-byte **UTF-8 140-byte & XML/XSD-safe** truncation guard, plus automated mutation/runtime tests and a PowerShell validator. | `Node.js (ESM)` · `Oracle 19c PL/SQL` · `OpenAPI` · `n8n` · `PowerShell` |
| [**`fifo-allocator-and-graylog-playbook`**](https://github.com/ddawidnowak/fifo-allocator-and-graylog-playbook) | Deterministic **FIFO / LIFO / FEFO** warehouse batch pre-split allocator with fixed-precision integer scaling and quantity-sum invariant verification, paired with a 5-scenario **Graylog Lucene & Regex** forensic diagnostics playbook validated against synthetic JSONL logs. | `Node.js (ESM)` · `Graylog` · `Lucene` · `Regex` · `ERP Patterns` |

---

## Technical Stack

| Domain | Technologies & Tools |
| --- | --- |
| **AI & Automation** | Google Antigravity, Google Gemini, Model Context Protocol (MCP), self-hosted n8n (Task Runners, Error Handling, `n8n-mcp`), Claude, Cursor, REST API, OpenAPI / Swagger, SOAP / WCF, Oracle ORDS, ETL, ExcelJS, Webhooks |
| **Databases & ERP** | Oracle Database 19c (SQL, PL/SQL, `XMLTYPE` / `XMLTABLE` / `XMLNAMESPACES`, SARGable indexing), Microsoft SQL Server, Unit4 TETA ERP (HR, RP, Sumo, ME — Lead Implementer), Comarch EGERIA (Implementer), EZD, IdoSell |
| **Programming & Testing** | JavaScript (Node.js / ES6+), C# (ERP scripts), PowerShell (validation suites, XML/JSON parsing, runtime & mutation tests), Python, XML (ERP forms, .NET transforms), Regex, React.js, HTML5, CSS3, three.js, 11ty |
| **Infrastructure & Security** | Docker (multi-stage builds), Docker Compose, Portainer, Linux (RHEL 9, SELinux), Caddy (TLS, HTTP/2, WebSockets/SSE), Corporate PKI / SSL-TLS, Graylog (Lucene & Regex log diagnostics), SQLite WAL, V8 Heap Tuning, WAF (F5 BIG-IP ASM), X.509 / XAdES, Git, Postman, Jira |
| **Domain & Compliance** | KSeF (incl. KSeF 2027), CRU JSFP, Corporate Banking (ISO 20022 `pain.001`, iBiznes24, Split Payment / MPP), Machine Learning (ML) |

---

## Selected Production Impact

- **Self-Hosted Automation Platform:** Architected and modernized a production 4-container **n8n** + **`n8n-mcp`** Compose stack on resource-constrained **RHEL 9** with full corporate PKI validation, isolated task-runners, SQLite WAL + filesystem binaries, and documented rollback procedures.
- **Mass HR Document Automation:** Built an **n8n + MS SQL Server (EZD)** integration automating generation, transfer, and dispatch of **40,000+ PIT and RMUA** documents.
- **KSeF 2027 Corporate Banking (Oracle 19c PL/SQL):** Engineered a single schema-independent **PL/SQL** solution covering **5 corporate banking channels** (**46,000+ annual bank transfers**, **100% coverage of 12,255 source invoices**) without waiting for a vendor ERP patch, preserving automated bank reconciliation (NREF, MPP, US/ZUS, FX).
- **Fault-Tolerant OpenAPI Integration (CRU JSFP):** Redesigned synchronization to 1-by-1 transactional processing with fail-closed concurrency locking, duplicate reconciliation, and `HTTP 429` handling, verified by **2,200+ automated structural and runtime assertions** (**144 contracts**, **100% duplicate recovery**, **0 stuck records**, **0 HTTP 429 errors**).
- **Production Forensics & Mentoring:** Diagnosed **20/20** historical banking SOAP/WAF outages via Oracle `XMLTYPE`/`XMLTABLE` analysis and UTF-8 byte-length protection; conduct ongoing **Graylog/Lucene** diagnostics and mentor colleagues on **API integrations** and **n8n**.

---

## Engineering Principles

1. **Fail-closed idempotency over blind retries** — use fencing locks, deterministic duplicate reconciliation, and explicit backoff so partial failures never corrupt state.
2. **Real PKI verification over TLS shortcuts** — inject internal CA chains (`NODE_EXTRA_CA_CERTS`) instead of disabling certificate checks.
3. **Verifiable invariants in code** — encode mathematical bounds (UTF-8 post-escaping byte limits, batch quantity-sum invariants) and prove them with automated tests.
4. **Evidence-first root-cause diagnostics** — inspect raw payloads, database triggers, and structured **Graylog Lucene/Regex** traces before proposing fixes.
5. **Multiply impact through mentoring & docs** — document operational runbooks and help teammates ship reliable API and **n8n** workflows independently.

---

## Background & Outside of Work

- **Education:** M.Sc. in Computer Science (Minor in Cybersecurity), WSB Merito University, Wrocław (2022–2025) · B.Eng. in Computer Science, Wyższa Szkoła Informatyki i Zarządzania "COPERNICUS", Wrocław (2018–2022)
- **Languages:** Polish (Native) · English (C1)
- **Outside of work:** Competitive esports — sharpens fast decision-making, structured review under pressure, and clear team communication.

---

## Contact

- **LinkedIn:** [linkedin.com/in/ddawidnowak](https://www.linkedin.com/in/ddawidnowak)
- **Email:** [dnowak.pv@gmail.com](mailto:dnowak.pv@gmail.com)
