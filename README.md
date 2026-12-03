# Nicolás Girón

**English below · Español: abrir el bloque siguiente**

<details>
<summary><strong>Español — Perfil y proyectos destacados</strong></summary>

## Nicolás Girón

**Ingeniero en Sistemas Informáticos (UAI) | Backend (.NET / C#), ingeniería de productos con IA (Python), datos y controles IT**

Desarrollo sistemas backend transaccionales y flujos asistidos por IA con validación explícita, pruebas independientes y resultados trazables.
Mis proyectos combinan APIs, integridad de datos SQL, automatización controlada e interfaces web y móviles.
Mi experiencia como Auditor IT en EY (2023–2026) y analista de datos SQL freelance aporta una mirada centrada en permisos claros, evidencia confiable y arquitectura mantenible.

**[Portfolio web](https://hironk11.github.io/portfolio-nicolas-giron/)** · [LinkedIn](https://www.linkedin.com/in/nicolas-giron11/) · [Email](mailto:nicolaseduardogiron@gmail.com)

### Proyectos de ingeniería destacados

#### [Portfolio profesional](https://github.com/HiroNk11/portfolio-nicolas-giron)

Portfolio bilingüe EN/ES con React, TypeScript estricto, Vite y Tailwind CSS. Los CVs PDF de una página en inglés y español se generan desde contenido tipado compartido. **13 pruebas automatizadas** y cuatro auditorías axe WCAG A/AA en escritorio/móvil y ambos idiomas, sin infracciones detectadas. Son controles automatizados, no una certificación completa de accesibilidad.

[Visitar el portfolio](https://hironk11.github.io/portfolio-nicolas-giron/) · [Evidencia de accesibilidad](https://github.com/HiroNk11/portfolio-nicolas-giron/blob/main/docs/browser-validation.json)

#### [ComercioPedidos](https://github.com/HiroNk11/Proyecto-BackEnd-BaseDeDatos-FrontEnd)

Gestión full-stack de pedidos e inventario con **.NET 10, EF Core, SQL Server, React TypeScript y Expo**.

- JWT/OIDC, RBAC, validación de propiedad de recursos, RFC 7807 `ProblemDetails`, concurrencia optimista e historiales auditados de stock y pedidos.
- Borradores de pedidos por lenguaje natural con validación determinística de catálogo/stock y alternativa local; la IA nunca crea pedidos ni modifica stock directamente. `Idempotency-Key` y webhooks outbox HMAC-SHA256 permiten orquestación con n8n.
- Reportes operativos CSV/XLSX con protección contra fórmulas, Mercado Pago Checkout Pro con verificación HMAC-SHA256 y consulta inversa al proveedor, y comprobantes PDF no fiscales.

Docker Compose reproducible con usuario SQL de ejecución limitado a lectura/escritura; `/health/live`, `/health/ready`, `X-Correlation-ID` y limitación de solicitudes con `429 ProblemDetails`.

**209 pruebas backend xUnit + 25 pruebas del núcleo de los clientes**, documentadas en las [notas de verificación](https://github.com/HiroNk11/Proyecto-BackEnd-BaseDeDatos-FrontEnd/blob/main/README.md). Las demostraciones públicas de pago son simuladas.

#### [incident-triage-agent](https://github.com/HiroNk11/incident-triage-agent)

MVP de agente IA en Python 3.11+ con OpenAI SDK, Pydantic y pytest. Edición restringida de archivos, verificación independiente con pruebas, presupuestos de tokens y registros JSON de auditoría con huellas SHA-256 antes y después.

**35 tests en CI para cada versión de Python 3.11–3.13**. La evaluación offline determinística compara cinco incidentes con una referencia de un solo intento; el oráculo programado verifica el pipeline, no el rendimiento de reparación de un LLM. El sandbox de archivos no constituye aislamiento del sistema operativo.

[Resultados de CI](https://github.com/HiroNk11/incident-triage-agent/actions/runs/46782014695) · [Evaluación offline](https://github.com/HiroNk11/incident-triage-agent/blob/main/docs/OFFLINE_BENCHMARK.md)

#### [RentaEquipos](https://github.com/HiroNk11/RentaEquipos)

API de alquiler de equipos y reservas transaccionales con **.NET 10, EF Core 10 y SQL Server**. Máquinas de estados, prevención de conflictos de disponibilidad, verificaciones transaccionales y validación explícita de dominio para reservas, retiros y devoluciones.

**16 tests unitarios + 29 pruebas Playwright** del frontend. [Demo interactiva](https://nicolas-giron-rentaequipos-demo.nicogiron09.chatgpt.site/) con datos ficticios en el navegador, sin backend ni pagos reales. [FinOps](https://github.com/HiroNk11/RentaEquipos/blob/main/FINOPS.md): consumo de proveedores $0 por defecto.

#### [rbac-itgc-provisioning](https://github.com/HiroNk11/rbac-itgc-provisioning)

Prototipo por capas en **.NET 10** para solicitudes de acceso ITGC y validación de segregación de funciones (SoD). Modelos de eventos inmutables, historial de auditoría enlazado mediante SHA-256 e ingreso idempotente de solicitudes.

El almacenamiento es en memoria; esta etapa registra solicitudes y no aprovisiona cuentas. El encadenamiento por hash no convierte el almacenamiento en persistente ni resistente a toda manipulación.

### Stack técnico principal

| Área | Tecnologías y prácticas |
| --- | --- |
| **Backend y datos** | C#, .NET 8/10, ASP.NET Core Web API, Entity Framework Core, SQL Server, MySQL, T-SQL, REST / RFC 7807, xUnit |
| **IA y automatización** | Python 3.11+, OpenAI SDK, Pydantic, alternativas determinísticas, uso restringido de herramientas, webhooks n8n / HMAC-SHA256, pytest |
| **Frontend y móvil** | React, TypeScript, Vite, Tailwind CSS, React Native / Expo, Playwright, Vitest |
| **Seguridad, auditoría y operaciones** | JWT / OIDC, RBAC, SoD, ITGC / ITAC, conceptos de controles ISO 27001, Docker, GitHub Actions CI |

[Explorar todos los repositorios](https://github.com/HiroNk11?tab=repositories)

</details>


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

**209 backend xUnit tests + 25 client-core tests**, documented in the [verification notes](https://github.com/HiroNk11/Proyecto-BackEnd-BaseDeDatos-FrontEnd/blob/main/README.md). Public payment demonstrations are simulated.

### [incident-triage-agent](https://github.com/HiroNk11/incident-triage-agent)

Python 3.11+ AI agent MVP using the OpenAI SDK, Pydantic and pytest. Restricted file edits, independent test verification, token budgets and JSON audit records with before/after SHA-256 fingerprints.

**35 CI tests on each of Python 3.11–3.13**. Deterministic offline evaluation covers five incidents against a single-shot baseline; the scripted oracle verifies the pipeline, not LLM repair performance. The file sandbox is not OS isolation.

[CI results](https://github.com/HiroNk11/incident-triage-agent/actions/runs/46782014695) · [Offline benchmark](https://github.com/HiroNk11/incident-triage-agent/blob/main/docs/OFFLINE_BENCHMARK.md)

### [RentaEquipos](https://github.com/HiroNk11/RentaEquipos)

Equipment rental and transactional reservation API built with **.NET 10, EF Core 10 and SQL Server**. Equipment state machines, availability-conflict prevention, transactional reservation checks and explicit domain validation support booking, pickup and returns.

**16 unit tests + 29 Playwright tests** for the frontend. [Interactive demo](https://nicolas-giron-rentaequipos-demo.nicogiron09.chatgpt.site/) with fictional browser data, no backend or real payments. [FinOps](https://github.com/HiroNk11/RentaEquipos/blob/main/FINOPS.md): $0 provider usage by default.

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
