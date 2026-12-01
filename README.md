# Nicolás Girón

**Systems Engineer (UAI) | Backend (.NET / C#), AI Product Engineering (Python) & Data / IT Controls**

I build transactional backend systems and AI-assisted workflows with explicit validation, independent testing and traceable results.
My projects connect APIs, SQL data integrity, controlled automation and usable web/mobile interfaces.
My experience as an IT Auditor at EY (2023–2026) and a freelance SQL data analyst informs my controls-focused approach to software: clear permissions, reliable evidence and maintainable architecture.

**[Web Portfolio](https://hironk11.github.io/portfolio-nicolas-giron/)** · [LinkedIn](https://www.linkedin.com/in/nicolas-giron11/) · [Email](mailto:nicolaseduardogiron@gmail.com)

## Featured Engineering Projects

### [Web Engineering Portfolio](https://github.com/HiroNk11/portfolio-nicolas-giron)

Bilingual EN/ES portfolio built with React, strict TypeScript, Vite and Tailwind CSS. One-page English/Spanish PDF resumes are generated from shared typed content. **13 automated tests**; four recorded axe WCAG A/AA audits across desktop/mobile and both languages found **zero violations**. These are automated checks, not a complete accessibility certification.

[Visit the portfolio](https://hironk11.github.io/portfolio-nicolas-giron/) · [Accessibility evidence](https://github.com/HiroNk11/portfolio-nicolas-giron/blob/main/docs/browser-validation.json)

### [ComercioPedidos](https://github.com/HiroNk11/Proyecto-BackEnd-BaseDeDatos-FrontEnd)

Full-stack order and inventory management with **.NET 10, EF Core, SQL Server, React TypeScript and Expo**.

- JWT/OIDC and RBAC, resource ownership checks, RFC 7807 `ProblemDetails`, optimistic concurrency and audited stock/order histories.
- Natural-language order drafts with deterministic catalog/stock validation and local fallback; AI never creates orders or changes stock directly. `Idempotency-Key` and HMAC-SHA256 outbox webhooks support orchestration with n8n.
- Formula-safe CSV/XLSX operational reports, Mercado Pago Checkout Pro with HMAC-SHA256 webhook verification and reverse-fetch, and non-fiscal PDF receipts.

Reproducible Docker Compose with a SQL runtime account restricted to reader/writer roles; `/health/live` and `/health/ready`, `X-Correlation-ID`, and rate limiting with `429 ProblemDetails`.

**189 backend xUnit tests + 25 client-core tests**, documented in the [verification notes](https://github.com/HiroNk11/Proyecto-BackEnd-BaseDeDatos-FrontEnd/blob/main/README.md). Public payment demonstrations are simulated.

### [incident-triage-agent](https://github.com/HiroNk11/incident-triage-agent)

Python 3.11+ AI agent MVP using the OpenAI SDK, Pydantic and pytest. Restricted file edits, independent test verification, token budgets and JSON audit records with before/after SHA-256 fingerprints.

**28/28 tests in CI on each of Python 3.11–3.13**. Deterministic offline evaluation covers five incidents against a single-shot baseline; the scripted oracle verifies the pipeline, not LLM repair performance. The file sandbox is not OS isolation.

[CI results](https://github.com/HiroNk11/incident-triage-agent/actions/runs/46675084459) · [Offline benchmark](https://github.com/HiroNk11/incident-triage-agent/blob/main/docs/OFFLINE_BENCHMARK.md)

### [RentaEquipos](https://github.com/HiroNk11/RentaEquipos)

Equipment rental and transactional reservation API built with **.NET 10, EF Core 10 and SQL Server**. Equipment state machines, availability-conflict prevention, transactional reservation checks and explicit domain validation support booking, pickup and returns.

### [rbac-itgc-provisioning](https://github.com/HiroNk11/rbac-itgc-provisioning)

Layered **.NET 10** prototype for ITGC access-request workflows and Segregation of Duties (SoD) validation. Immutable event models, SHA-256 hash-linked audit history and idempotent request intake.

Storage is in memory; this milestone records requests and does not provision accounts. Hash linking does not make the store tamper-proof or durable.

## Core Technical Stack

| Area | Technologies & practices |
| --- | --- |
| **Backend & Data** | C#, .NET 8/10, ASP.NET Core Web API, Entity Framework Core, SQL Server, MySQL, T-SQL, REST / RFC 7807, xUnit |
| **AI & Automation** | Python 3.11+, OpenAI SDK, Pydantic, deterministic fallbacks, restricted tool use, n8n webhooks / HMAC-SHA256, pytest |
| **Frontend & Mobile** | React, TypeScript, Vite, Tailwind CSS, React Native / Expo, Playwright, Vitest |
| **Security, Audit & Ops** | JWT / OIDC, RBAC, SoD, ITGC / ITAC, ISO 27001 control concepts, Docker, GitHub Actions CI |

[Explore all repositories](https://github.com/HiroNk11?tab=repositories)
