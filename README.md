# Hi, I'm Erika Llabres

**Software Developer · C#/.NET · Java · Python · TypeScript · SQL**

I build backend systems that stay correct when things go wrong: two buyers racing for the last item, a payment webhook delivered twice, a message broker restarting mid-delivery, a timesheet corrected while a payroll is being approved. Every project here runs with one `docker compose up`, is tested against real databases in CI, and explains its design decisions.

Computer Engineering graduate with a Master in Information Technology (Software Development). Open to **remote and international** software developer roles.

![C#](https://img.shields.io/badge/C%23-.NET%2010-512BD4?logo=dotnet&logoColor=white)
![Java](https://img.shields.io/badge/Java-Spring%20Boot-6DB33F?logo=springboot&logoColor=white)
![Python](https://img.shields.io/badge/Python-FastAPI-009688?logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-React-3178C6?logo=typescript&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?logo=opentelemetry&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

## Featured projects

### [Hatid](https://github.com/eksllbrs-xx/hatid-courier-system): event-driven courier delivery system
C# · ASP.NET Core 10 · RabbitMQ · PostgreSQL · OpenTelemetry · Docker

- Three services (shipments, dispatch, public tracking) that talk only through RabbitMQ events, each with its own database
- No lost or doubled events: transactional outbox, idempotent consumers, retries with delay, and a dead-letter table staff can replay
- Out-of-order events never move a parcel's status backwards; one trace in Jaeger follows a parcel through all three services
- Two dispatch instances racing over 30 bookings never overfill a courier, with zero retries thanks to per-zone locks
- **89 tests** against real PostgreSQL, RabbitMQ and an SMTP server, including a broker restart and services going down; CI also runs a demo against the full stack

<a href="https://github.com/eksllbrs-xx/hatid-courier-system"><img src="https://raw.githubusercontent.com/eksllbrs-xx/hatid-courier-system/main/docs/images/jaeger-trace.png" alt="A Jaeger trace of one delivery across the Shipments, Tracking and Dispatch services" width="640"></a>

### [Sahod](https://github.com/eksllbrs-xx/sahod-payroll-api): Philippine payroll API
C# · ASP.NET Core 10 · MySQL · QuestPDF · Docker

- Semi-monthly pay runs with SSS, PhilHealth, Pag-IBIG, BIR withholding tax and 13th-month pay, from dated rate tables
- Year-end tax adjustment that withholds or refunds the difference, and the year's BIR Form 2316 figures per employee
- Mid-period joiners and leavers paid for the days they worked, with the month's contributions still adding up
- Every run approved by a second person; once approved, database triggers refuse any change, even from root
- A timesheet edit racing an approval either lands first or is refused, never both: proven by race tests
- PDF payslips, a payroll register and the monthly remittance report
- **215 tests** (134 unit + 81 integration against real MySQL)

### [OrderFlow](https://github.com/eksllbrs-xx/orderflow-ecommerce-api): e-commerce orders and payments API
C# · ASP.NET Core 10 · MySQL · Redis · Docker

- No overselling: 10 buyers racing for 3 items get exactly 3 orders, enforced by an atomic SQL update
- Idempotent checkout, signed payment webhooks applied once, unpaid orders expired by a background worker
- Payments through a bundled gateway simulator, so it runs with no third-party account
- **192 tests** against real MySQL and Redis (Testcontainers), including race and deadlock tests

### [OrderFlow Insights](https://github.com/eksllbrs-xx/orderflow-insights): sales dashboard
TypeScript · React 19 · TanStack Query · Zod · nginx · Playwright

- Sales, refunds, top products and low stock for any date range, counted in SQL in the shop's time zone
- Report endpoints I added to OrderFlow, and a dashboard that validates every API response at runtime
- **71 component tests** and **15 end-to-end tests** in Chromium, Firefox and WebKit, with WCAG 2.2 accessibility checks, against the real stack in CI

<a href="https://github.com/eksllbrs-xx/orderflow-insights"><img src="https://raw.githubusercontent.com/eksllbrs-xx/orderflow-insights/main/docs/screenshots/dashboard-light.png" alt="OrderFlow Insights dashboard showing generated demo data" width="640"></a>

### [Wallet Ledger API](https://github.com/eksllbrs-xx/wallet-ledger-api): digital wallet on a double-entry ledger
Java 21 · Spring Boot 4 · PostgreSQL · Docker

- Every transfer is a balanced journal entry; PostgreSQL itself refuses an unbalanced one (deferred constraint trigger)
- Idempotent top-ups and transfers, daily withdrawal limits, admin reversals, statements, nightly reconciliation
- **158 tests** against real PostgreSQL (Testcontainers), including concurrent transfers

### [ClinicBook](https://github.com/eksllbrs-xx/clinicbook-appointment-api): appointment booking API
C# · ASP.NET Core · EF Core · MySQL · Docker

- No double bookings: 10 simultaneous requests for one slot produce exactly one booking
- Availability search across working hours and time off in the clinic's time zone, stored in UTC
- JWT with rotating refresh tokens, a cancellation window, an audit trail and queued email notifications
- **124 tests** (60 unit + 64 integration against real MySQL)

### [Citewise](https://github.com/eksllbrs-xx/citewise-document-assistant): AI document assistant
Python · FastAPI · SQLite FTS5 · Ollama · Claude API

- Ask questions about your documents and get answers that cite their sources, with every citation checked
- Runs free on a local model by default; Claude is optional
- **119 tests**, mypy strict, and a small labelled evaluation set for retrieval quality

## Earlier projects

- [Library Management API](https://github.com/eksllbrs-xx/library-management-api): Python, FastAPI, JWT roles, loan rules, tests and CI
- [CRM AI Auto-Reply](https://github.com/eksllbrs-xx/crm-ai-autoreply-fastapi): Python, FastAPI, signed webhooks, idempotency, Claude API with an offline fallback
- [Library Management (ASP.NET Core)](https://github.com/eksllbrs-xx/-library-management-aspnet): C#, ASP.NET Core 8, EF Core, SQL Server, xUnit
- [TaskFlow](https://github.com/eksllbrs-xx/taskflow-todo-manager): Python desktop task manager with Tkinter and SQLite

## Education

- **Master in Information Technology – Software Development**, Saint Mary's University
- **BS Computer Engineering**, University of La Salette, Inc.

## Contact

[LinkedIn](https://www.linkedin.com/in/erkallbrs/) · eksllabres@gmail.com
