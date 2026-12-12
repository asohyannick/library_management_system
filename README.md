# 📚 Library Management System

> A modern, secure and AI-assisted **Library Management Platform** built with **Java 25**, **Spring Boot 4.2.x** and **Angular 22**.
> Catalogue, lend, return, reserve, acquire and serve your readers, all in one place. 🚀

👨‍💻 **Created and authored by [Asoh Yannick](#-author)**, Full Stack Java Developer (Spring Boot, Angular & Flutter).

![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.x-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-336791?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📑 Table of Contents

1. [📖 Overview](#-overview)
2. [🎯 Business Requirements](#-business-requirements)
3. [🧰 Tech Stack](#-tech-stack)
4. [🏗️ Architecture](#️-architecture)
5. [📂 Project Structure](#-project-structure)
6. [⚙️ Getting Started](#️-getting-started)
7. [🔧 Configuration](#-configuration)
8. [🗄️ Database Migrations (Flyway)](#️-database-migrations-flyway)
9. [🔐 Security & Data Privacy](#-security--data-privacy)
10. [🤖 AI Features (Spring AI)](#-ai-features-spring-ai)
11. [📚 API Documentation](#-api-documentation)
12. [🧪 Testing](#-testing)
13. [🐳 Docker](#-docker)
14. [🤝 Developer Onboarding & Contribution Guide](#-developer-onboarding--contribution-guide)
15. [🩹 Troubleshooting](#-troubleshooting)
16. [🗺️ Roadmap](#️-roadmap)
17. [👨‍💻 Author](#-author)
18. [📄 License](#-license)

---

## 📖 Overview

The Library Management System centralises everything a library needs: the catalogue, physical copies, members, borrowing and returns, reservations, fines, acquisitions and digital resources. It replaces card files and spreadsheets with a single, auditable and secure platform, for one library or a network of branches (school, university, public or private).

Every physical copy has a **barcode** and a **status**, and every loan is recorded once, so you always know who has what and when it is due. 📖

| Actor | 🎭 What they do |
|---|---|
| 🛡️ **Super Admin** | Configures the whole system, manages libraries, roles and settings |
| 🏢 **Library Admin** | Manages branches, staff, loan rules, fines and reports |
| 🧑‍💼 **Librarian** | Registers members, lends and receives books, handles holds and fines |
| 🗂️ **Cataloguer** | Creates and maintains catalogue records and copies |
| 🧑‍🎓 **Member** | Searches the catalogue, reserves, renews, reads digital items and pays fines |

---

## 🎯 Business Requirements

> 📝 This section is the **source of truth** for the product scope. Each module maps to a package/feature in the backend and a feature area in the Angular app. Mark items with ✅ when done. More modules will be added later.

### 🔐 1. Authentication & Authorization
- [ ] Email/password login with **JWT** access + refresh tokens 🔑
- [ ] Optional **Google sign-in** through Firebase Authentication 🔵 (members only)
- [ ] Member registration with email verification, plus forgot / reset password flow (email via Resend) 📧
- [ ] First-login password change for staff accounts
- [ ] **Role-based access control (RBAC)**: `SUPER_ADMIN`, `LIBRARY_ADMIN`, `LIBRARIAN`, `CATALOGUER`, `MEMBER`
- [ ] Method-level security (`@PreAuthorize`) and data-scope rules (a librarian acts **only within their library**, a member sees **only their own** loans and fines)
- [ ] Strict **library isolation**: no library can read another library's data 🧱
- [ ] Account lock after repeated failed logins, logout, token revocation and 2FA for staff

### 🪪 2. Members & Memberships
- [ ] Member types: student, staff, adult, child, visitor
- [ ] Unique **member card number** with barcode / QR 🏷️
- [ ] Membership start, expiry and renewal
- [ ] Guardian details for children
- [ ] Borrowing limits and loan periods per member type
- [ ] Suspension and blocking (e.g. unpaid fines, lost items)
- [ ] Member photo and documents (object storage) 🖼️
- [ ] Bulk import/export of members (CSV / Excel)

### 📖 3. Catalogue
- [ ] Bibliographic records: title, authors, publisher, year, edition, language, ISBN, summary and cover
- [ ] Categories, subjects, tags and call numbers (e.g. Dewey Decimal)
- [ ] Series, formats (book, journal, DVD, e-book) and languages
- [ ] Import records by ISBN or from files (CSV / MARC, future)
- [ ] Duplicate detection when adding titles
- [ ] Authority records for authors and publishers (future)

### 🔖 4. Copies & Inventory
- [ ] One title, many **physical copies**, each with a unique barcode
- [ ] Copy status: `AVAILABLE`, `ON_LOAN`, `ON_HOLD_SHELF`, `LOST`, `DAMAGED`, `IN_REPAIR`, `WITHDRAWN`
- [ ] Branch and shelf location, condition and acquisition details
- [ ] Label printing (PDF) 📄
- [ ] Stocktaking by scanning shelves, with a missing-items report
- [ ] Withdrawal and disposal records

### 🔄 5. Circulation (Lending & Returns)
- [ ] Checkout and return by scanning member card and copy barcode
- [ ] **A copy can be on loan to only one member at a time** 🚫
- [ ] Due dates from loan rules, skipping closed days and holidays
- [ ] Renewals with limits, blocked when another member is waiting
- [ ] Per-member and per-item-type limits
- [ ] Overdue tracking and reminders ⏰
- [ ] Lost and damaged item handling
- [ ] Self-checkout and RFID (future)

### ⏳ 6. Reservations & Holds
- [ ] Place a hold on a title when no copy is available
- [ ] **Fair queue**: first come, first served
- [ ] Hold shelf with a pickup deadline, then pass to the next member
- [ ] Notification when a copy is ready
- [ ] Cancel holds and handle expired ones
- [ ] One active hold per member per title

### 💰 7. Fines & Fees
- [ ] Overdue fines by day, with a maximum cap
- [ ] Replacement and processing fees for lost or damaged items
- [ ] Fine waivers with approval
- [ ] Payments: cash, mobile money, card; online payments via a gateway (e.g. **Stripe**) 💵
- [ ] Receipts (PDF) and idempotent webhooks
- [ ] Borrowing blocked above a fine threshold
- [ ] Fine history that is never silently deleted

### 🛒 8. Acquisitions & Suppliers
- [ ] Suppliers and contacts
- [ ] Purchase requests, approvals and orders
- [ ] Receiving items and creating copies
- [ ] Budgets and spending by category
- [ ] Donations register
- [ ] Serials and subscriptions (future)

### 💻 9. Digital Library
- [ ] E-books, PDFs and audio stored in object storage
- [ ] Access through **short-lived pre-signed URLs**
- [ ] Licence rules: concurrent users and expiry dates
- [ ] Access limited to active members
- [ ] Reading online and DRM (future)

### 🔎 10. Search & Discovery
- [ ] Fast full-text search by title, author, ISBN, subject and keyword
- [ ] Filters and facets: category, language, format, branch, availability
- [ ] Availability shown per branch
- [ ] New arrivals and popular titles
- [ ] Reading lists and favourites
- [ ] Member reviews and ratings, moderated (future)

### 📣 11. Notifications & Communication
- [ ] Transactional emails via **Resend** (due soon, overdue, hold ready, fine issued, membership expiring)
- [ ] In-app notifications for staff and members
- [ ] Library announcements and events
- [ ] SMS / WhatsApp notifications (future)

### 🌐 12. Member Portal
- [ ] Member dashboard: current loans, holds, fines and history
- [ ] Self-service renewals and holds
- [ ] Online fine payment
- [ ] Digital library access
- [ ] Mobile app in Flutter (future) 📱

### 🤖 13. AI-Powered Features (Spring AI)
- [ ] Library assistant chatbot: opening hours, rules, and "do you have this book?" 💬
- [ ] Natural-language catalogue search ("short mystery novels for teenagers")
- [ ] Recommendations based on catalogue data and **opt-in** reading preferences
- [ ] Draft book summaries and subject suggestions for cataloguer review ✍️
- [ ] Demand forecasting for acquisitions (future)

### 📈 14. Reporting & Analytics
- [ ] Loans and returns by period, branch and category
- [ ] Most borrowed titles and subjects
- [ ] Overdue items and fines collected
- [ ] Collection size, age and usage
- [ ] Member activity and membership growth
- [ ] Acquisition spending against budget
- [ ] Export to CSV / Excel / PDF

### 🛠️ 15. System Administration
- [ ] Manage roles, permissions and system settings
- [ ] Configurable loan rules, fines, calendars, holidays, categories and templates
- [ ] **Audit logs** of staff actions on members, loans, fines and permissions 📜
- [ ] Data backup, disaster recovery and retention policies

### 🧱 16. Non-Functional Requirements
- [ ] **Security**: OWASP Top 10, input validation, rate limiting, CORS, secrets from environment
- [ ] **Privacy**: borrowing history reveals what people read, so protect it, keep it only as long as needed and align with applicable data protection law
- [ ] **Performance**: fast catalogue search, caching, pagination, indexed queries
- [ ] **Reliability**: transactional and idempotent checkout, return and payment operations
- [ ] **Observability**: structured logging, Actuator health and metrics
- [ ] **Quality**: ≥ 80 % unit-test coverage on services
- [ ] **Scalability**: stateless API, horizontally scalable via Docker

### ➕ 17. Future Modules *(to be added)*
- [ ] Inter-library loans
- [ ] Room and equipment booking
- [ ] Events and programmes
- [ ] Integration with school or university systems
- [ ] Standards such as SIP2 and Z39.50
- [ ] _Reserved for upcoming business requirements_

---

## 🧰 Tech Stack

| Layer | 🔧 Technology | 🎯 Purpose |
|---|---|---|
| ☕ Language | **Java 25** | Core language |
| 🌱 Framework | **Spring Boot 4.2.x** | Application framework |
| 🛡️ Security | **Spring Security + JWT** | AuthN / AuthZ |
| 🔵 Social login | **Firebase** | Google authentication (optional, members) |
| 🐘 Database | **PostgreSQL** | Primary datastore and full-text search |
| 🛫 Migrations | **Flyway** | Versioned schema changes |
| ⚡ Cache | **Redis** | Caching & rate-limit counters |
| 🗂️ Storage | **S3-compatible** (SeaweedFS locally) | Book covers, e-books, documents, receipts |
| 💳 Payments | **Stripe** (optional) | Online fine payments |
| 📧 Email | **Resend API** | Transactional email |
| 🤖 AI | **Spring AI** | Library assistant & recommendations |
| 📘 API docs | **OpenAPI / Swagger UI** (springdoc) | Interactive documentation |
| ✂️ Boilerplate | **Lombok** | Reduce getters/setters/builders |
| 🧪 Testing | **JUnit 6 + Mockito + Testcontainers** | Unit & integration tests |
| 🐳 DevOps | **Docker / Docker Compose** | Local & deployment environments |
| 🅰️ Frontend | **Angular 22** | Staff dashboard and member portal |
| 🔨 Build | **Maven** (wrapper included) | Build & dependencies |

---

## 🏗️ Architecture

```
                    ┌─────────────────────────┐
                    │      Angular 22 SPA     │
                    │ (Library Staff / Member)│
                    └────────────┬────────────┘
                                 │ HTTPS + JWT
                    ┌────────────▼────────────┐
                    │   Spring Boot 4.2 API   │
                    │  Controller → Service → │
                    │ Repository (+DTO/Mapper)│
                    └───┬─────┬─────┬─────┬───┘
        ┌───────────────┘     │     │     └───────────────┐
 ┌──────▼─────┐  ┌────────────▼┐ ┌──▼─────────┐   ┌───────▼────────┐
 │ PostgreSQL │  │    Redis    │ │ S3 Storage │   │ External APIs  │
 │  + Flyway  │  │   (cache)   │ │ (covers,   │   │ Resend·Firebase│
 │            │  │             │ │  e-books)  │   │ Stripe·AI LLM  │
 └────────────┘  └─────────────┘ └────────────┘   └────────────────┘
```

**Layered design:** `controller` (HTTP) → `service` (business rules, transactions) → `repository` (Spring Data JPA) → `entity` (database). Data crosses the API boundary only as `dto` objects, converted by `mapper` classes.

**Tenancy rule:** every business record belongs to a **library**, and every query is filtered by it. 🔒

**Circulation rule:** only the circulation service may create loans or change a copy's status, always in one transaction. 📚

---

## 📂 Project Structure

```
library/
├── 📁 .mvn/                          # Maven wrapper config
├── 📁 src/
│   ├── 📁 main/
│   │   ├── 📁 java/com/asohBooks/library/
│   │   │   ├── 📁 config/            # Security, CORS, Redis, S3, OpenAPI, Stripe, AI beans
│   │   │   ├── 📁 constant/          # Enums & constants (roles, copy/loan/hold status, etc.)
│   │   │   ├── 📁 controller/        # REST controllers (thin, no business logic)
│   │   │   ├── 📁 dto/               # Request / response objects
│   │   │   ├── 📁 entity/            # JPA entities
│   │   │   ├── 📁 exception/         # Custom exceptions + global exception handler
│   │   │   ├── 📁 mapper/            # Entity ⇄ DTO mappers
│   │   │   ├── 📁 repository/        # Spring Data JPA repositories
│   │   │   ├── 📁 service/           # Business logic (interfaces + implementations)
│   │   │   ├── 📁 utils/             # Helpers (barcode, ISBN, money, JWT, dates…)
│   │   │   └── 📄 LibraryApplication.java
│   │   └── 📁 resources/
│   │       ├── 📁 db/migration/      # Flyway SQL scripts (V1__init.sql, ...)
│   │       ├── 📁 static/
│   │       ├── 📁 templates/         # Email, receipt & library card templates
│   │       ├── 📄 application.yaml           # Shared config
│   │       ├── 📄 application-dev.yaml       # Development (laptop and shared server)
│   │       ├── 📄 application-test.yaml      # Automated tests
│   │       └── 📄 application-prod.yaml      # Production
│   └── 📁 test/                      # Tests (mirrors main packages)
├── 📄 .env.example
├── 📄 docker-compose.yml
├── 📄 pom.xml
├── 📄 mvnw / mvnw.cmd
└── 📄 README.md
```

> 🅰️ The Angular app lives in its **own folder/repository** (for example `library-ui/`) and talks to this API over REST.
> 📌 Adjust the base package (`com.asohBooks.library`) and application class name to match your project.

---

## ⚙️ Getting Started

### ✅ Prerequisites

| Tool | Version | Check |
|---|---|---|
| ☕ JDK | **25** | `java -version` |
| 🔨 Maven | 3.9+ (or use `./mvnw`) | `mvn -v` |
| 🐳 Docker & Compose | latest | `docker -v` |
| 🌿 Node.js (frontend) | version required by Angular 22 | `node -v` |
| 🔧 Git | latest | `git --version` |
| 💡 IDE | IntelliJ IDEA (Lombok plugin + annotation processing **enabled**) | |

### 🚀 Quick Start

```bash
# 1️⃣ Clone
git clone <your-repository-url>
cd library

# 2️⃣ Create your local env file, then fill in the values (see Configuration)
cp .env.example .env

# 3️⃣ Start infrastructure (PostgreSQL, Redis, S3 storage)
docker compose up -d postgres redis storage

# 4️⃣ Load the variables and run the API with the "dev" profile
set -a; source .env; set +a
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

Windows PowerShell:

```powershell
Get-Content .env | Where-Object { $_ -match '^\s*[^#].*=' } | ForEach-Object {
  $name, $value = $_ -split '=', 2
  Set-Item "env:$($name.Trim())" $value.Trim()
}
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=dev"
```

The API starts on **http://localhost:8080** 🎉

| 🔗 Service | URL |
|---|---|
| API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| OpenAPI JSON | http://localhost:8080/v3/api-docs |
| S3 endpoint | http://localhost:8333 |

### 🅰️ Run the Frontend

```bash
cd library-ui
npm install
ng serve          # http://localhost:4200
```

### ▶️ Running from IntelliJ
1. Open **Run → Edit Configurations → your Spring Boot application**
2. Set **Active profiles** to `dev`
3. Load environment variables from your `.env` (EnvFile plugin) or paste them into **Environment variables**

> ⚠️ Use **synthetic test data only** in dev and test environments. Never copy real member or borrowing data into a developer machine.

---

## 🔧 Configuration

Configuration is driven by **Spring profiles** and **environment variables**. 🔒 **Never commit secrets.**

### 🌍 Profiles

| Profile | Use |
|---|---|
| `dev` | Your laptop with Docker services, and the shared development server |
| `test` | Automated tests |
| `prod` | Production |

> ⚠️ If the app stops with *"Failed to determine a suitable driver class"*, no datasource was configured. Activate a profile (for example `dev`) or set the `DB_*` variables below.

### 🔑 Environment Variables

```dotenv
# 🐘 Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=library
DB_USER=postgres
DB_PASSWORD=change_me

# ⚡ Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# 🗂️ S3-compatible storage
S3_ENDPOINT=http://localhost:8333
S3_ACCESS_KEY=library_local
S3_SECRET_KEY=change_me
S3_BUCKET=library-files

# 🔐 JWT
JWT_SECRET=use_a_long_random_base64_secret
JWT_ACCESS_EXPIRATION_MS=900000
JWT_REFRESH_EXPIRATION_MS=604800000

# 🔒 Field-level encryption key (national IDs, phone numbers, addresses)
DATA_ENCRYPTION_KEY=use_a_32_byte_random_key

# 📚 Library defaults
BASE_CURRENCY=XAF
BUSINESS_TIMEZONE=Africa/Douala

# 💳 Stripe (optional)
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx

# 📧 Resend
RESEND_API_KEY=re_xxx
MAIL_FROM=no-reply@yourdomain.com

# 🔵 Firebase (optional, service account JSON path)
FIREBASE_CREDENTIALS_PATH=./secrets/firebase-service-account.json

# 🤖 Spring AI (example: OpenAI-compatible provider)
SPRING_AI_API_KEY=xxx
```

> 💡 Add `.env` and `secrets/` to `.gitignore`. Commit only `.env.example` with fake values.

---

## 🗄️ Database Migrations (Flyway)

- Scripts live in `src/main/resources/db/migration`
- Naming: `V<version>__<description>.sql` → e.g. `V1__create_catalogue_and_circulation.sql`
- ✅ **Never edit** a migration that has been merged; create a new version instead
- ✅ Hibernate DDL should be `validate` (or `none`), never `update`
- ✅ One logical change per migration; include indexes and constraints

The example below shows how PostgreSQL can **stop a copy being lent to two people at once**, **stop duplicate holds** and **stop charging the same overdue fine twice**. Libraries and branches live in another migration, so their foreign keys are left out here.

```sql
-- V1__create_catalogue_and_circulation.sql
CREATE TABLE titles (
    id         BIGSERIAL PRIMARY KEY,
    library_id BIGINT       NOT NULL,
    isbn       VARCHAR(20),
    title      VARCHAR(500) NOT NULL,
    created_at TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    UNIQUE (library_id, isbn),
    UNIQUE (id, library_id)
);

CREATE TABLE copies (
    id         BIGSERIAL PRIMARY KEY,
    library_id BIGINT      NOT NULL,
    title_id   BIGINT      NOT NULL,
    barcode    VARCHAR(40) NOT NULL,
    status     VARCHAR(30) NOT NULL DEFAULT 'AVAILABLE',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (library_id, barcode),
    UNIQUE (id, library_id),
    FOREIGN KEY (title_id, library_id) REFERENCES titles (id, library_id)
);

CREATE TABLE members (
    id          BIGSERIAL PRIMARY KEY,
    library_id  BIGINT      NOT NULL,
    card_number VARCHAR(30) NOT NULL,
    status      VARCHAR(30) NOT NULL DEFAULT 'ACTIVE',
    expires_on  DATE,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (library_id, card_number),
    UNIQUE (id, library_id)
);

CREATE TABLE loans (
    id          BIGSERIAL PRIMARY KEY,
    library_id  BIGINT      NOT NULL,
    copy_id     BIGINT      NOT NULL,
    member_id   BIGINT      NOT NULL,
    borrowed_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    due_date    DATE        NOT NULL,
    returned_at TIMESTAMPTZ,                       -- NULL while the copy is out
    renewals    INT         NOT NULL DEFAULT 0 CHECK (renewals >= 0),
    version     BIGINT      NOT NULL DEFAULT 0,    -- optimistic locking
    CHECK (returned_at IS NULL OR returned_at >= borrowed_at),
    -- a loan, its copy and its member must belong to the same library
    FOREIGN KEY (copy_id,   library_id) REFERENCES copies  (id, library_id),
    FOREIGN KEY (member_id, library_id) REFERENCES members (id, library_id)
);

-- a copy can have only one open loan at a time
CREATE UNIQUE INDEX uq_one_open_loan_per_copy
    ON loans (copy_id) WHERE returned_at IS NULL;

CREATE TABLE holds (
    id         BIGSERIAL PRIMARY KEY,
    library_id BIGINT      NOT NULL,
    title_id   BIGINT      NOT NULL,
    member_id  BIGINT      NOT NULL,
    status     VARCHAR(20) NOT NULL DEFAULT 'WAITING'
               CHECK (status IN ('WAITING', 'READY', 'FULFILLED', 'CANCELLED', 'EXPIRED')),
    placed_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    FOREIGN KEY (title_id,  library_id) REFERENCES titles  (id, library_id),
    FOREIGN KEY (member_id, library_id) REFERENCES members (id, library_id)
);

-- one active hold per member per title; the queue is ordered by placed_at, id
CREATE UNIQUE INDEX uq_one_active_hold
    ON holds (title_id, member_id) WHERE status IN ('WAITING', 'READY');

CREATE TABLE fines (
    id         BIGSERIAL PRIMARY KEY,
    library_id BIGINT        NOT NULL,
    member_id  BIGINT        NOT NULL,
    loan_id    BIGINT        NOT NULL REFERENCES loans(id),
    fine_type  VARCHAR(30)   NOT NULL,              -- OVERDUE, LOST, DAMAGED
    amount     NUMERIC(10,2) NOT NULL CHECK (amount > 0),
    status     VARCHAR(20)   NOT NULL DEFAULT 'OPEN',
    created_at TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    FOREIGN KEY (member_id, library_id) REFERENCES members (id, library_id),
    -- the nightly job can safely re-run: one fine of each type per loan
    UNIQUE (loan_id, fine_type)
);

CREATE INDEX idx_loans_member_open ON loans (member_id) WHERE returned_at IS NULL;
CREATE INDEX idx_loans_due         ON loans (due_date)  WHERE returned_at IS NULL;
CREATE INDEX idx_titles_search     ON titles USING gin (to_tsvector('simple', title));
```

> 💡 Borrowing limits, loan periods and fine amounts depend on rules that change, so keep them in the service layer and configuration. When a fine grows each day, update the **same** fine row instead of adding new ones.

---

## 🔐 Security & Data Privacy

What people borrow reveals what they read, think and need. 🛡️ Protect borrowing history like the sensitive data it is, and follow the data protection and child protection laws that apply where you operate.

- 🔑 **JWT**: short-lived access token + rotating refresh token; stateless sessions
- 🛡️ **RBAC + data scoping**: roles enforced with `@PreAuthorize`, plus library, branch and ownership checks in services
- 🔏 **Borrowing privacy**: never reveal one member's loans or holds to another, and show staff only what they need
- 🗑️ **Keep history only as long as needed**: delete or anonymise a loan record after return unless the member opts in to a reading history
- 👪 Follow your policy on what guardians may see about a child's account
- 🔒 **Encryption**: national IDs and contact details encrypted at rest (field-level); TLS everywhere in transit
- 💳 **Card data**: never store raw card numbers or CVV; use the payment gateway's tokens
- 🧂 Passwords hashed with **BCrypt**
- 🌐 CORS restricted to known frontend origins
- ✅ Bean Validation on every request DTO
- 📜 **Audit trail** for fines, waivers, member changes, permission changes and staff access to member records
- 🚫 Never log tokens, passwords, loan details or personal identifiers
- 🧯 Rate limiting on login, password-reset, search and renewal endpoints (Redis counters)
- 🪝 Verify payment webhook signatures and process them idempotently
- 🔗 Private documents and e-books are served via **short-lived pre-signed URLs**
- 🧪 Use anonymised or synthetic data outside production

---

## 🤖 AI Features (Spring AI)

- Provider and model are configured through `spring.ai.*` properties and environment variables
- Keep prompts in dedicated classes/resources, not scattered in services
- ⚠️ **Never send a member's identity or borrowing history to an external model** unless it is de-identified and your library has approved the provider and a data-processing agreement
- Recommendations use catalogue data and only the preferences a member has **opted in** to share
- AI is **assistive only**. It never waives fines, blocks members, approves purchases or changes catalogue records without a person's review
- Label AI-generated content clearly in the UI and keep a record of what was generated
- The chatbot answers only from the catalogue and approved library information, and never invents books or availability
- Treat user messages and uploaded documents as untrusted input (prompt injection)
- Wrap AI calls with timeouts and graceful fallbacks, since AI must never block lending

---

## 📚 API Documentation

Interactive docs are generated automatically by **springdoc OpenAPI**:

- 🌐 Swagger UI → `http://localhost:8080/swagger-ui.html`
- 📄 OpenAPI spec → `http://localhost:8080/v3/api-docs`

Annotate controllers with `@Tag`, `@Operation` and `@ApiResponse` so every endpoint is documented. Click **Authorize** in Swagger UI and paste your JWT to test protected endpoints. 🔓

Example requests:

Search the catalogue:

```http
GET /api/v1/books?query=things+fall+apart&category=FICTION&page=0&size=20
Authorization: Bearer <token>
```

Lend a copy:

```http
POST /api/v1/loans
Authorization: Bearer <token>
Idempotency-Key: 0b9f6a52-3c1d-4c8e-a5f4-9e2d7a1b6c30
Content-Type: application/json

{
  "copyBarcode": "BK-000123",
  "memberCardNumber": "M-2026-0042"
}
```

---

## 🧪 Testing

```bash
./mvnw test                 # run all unit tests
./mvnw verify               # tests + packaging checks
./mvnw test -Dtest=LoanServiceTest   # a single class
```

**Guidelines**
- 🧱 Unit-test the **service layer** with **JUnit 6 + Mockito** (`@ExtendWith(MockitoExtension.class)`, `@Mock`, `@InjectMocks`)
- 🐘 Test loan and hold constraints against **real PostgreSQL** with Testcontainers, not H2
- 🧾 Name tests clearly: `shouldRejectCheckout_whenCopyIsAlreadyOnLoan()`
- 📐 Follow **Arrange → Act → Assert**
- 🧮 Test due dates, renewals, fines and hold queues with edge cases (holidays, month ends, caps, time zones)
- 🔐 Test access rules: a member cannot see another member's loans, a librarian cannot act outside their library
- 🔁 Test two librarians lending the same copy at once, hold queue order and repeated payment webhooks
- 🚫 No real network calls (Resend, Firebase, Stripe and AI must be mocked)
- 🎯 Target **≥ 80 %** coverage on services

---

## 🐳 Docker

Example `docker-compose.yml` for the local infrastructure. It reads its values from your `.env` file.

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports: ["127.0.0.1:5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]

  redis:
    image: redis:7
    ports: ["127.0.0.1:6379:6379"]

  storage:
    image: chrislusf/seaweedfs   # pin a version tag for shared environments
    command: mini -dir=/data
    environment:
      AWS_ACCESS_KEY_ID: ${S3_ACCESS_KEY}
      AWS_SECRET_ACCESS_KEY: ${S3_SECRET_KEY}
      S3_BUCKET: ${S3_BUCKET}
    ports: ["127.0.0.1:8333:8333"]
    volumes: [s3data:/data]

volumes:
  pgdata:
  s3data:
```

> 💡 Use **path-style access** in your S3 client when pointing it at SeaweedFS.

Build the API image (requires a `Dockerfile` in the project root):

```bash
./mvnw clean package
docker build -t library-api .
```

---

## 🤝 Developer Onboarding & Contribution Guide

Welcome to the team! 🎉 Follow this guide to get productive quickly.

### 🗓️ Your First Day Checklist

- [ ] ☕ Install JDK 25, Docker, Git, IntelliJ IDEA
- [ ] 🔌 Install IntelliJ plugins: **Lombok**, **EnvFile**, **Docker**
- [ ] 🔓 Enable **Annotation Processing** (*Settings → Build → Compiler → Annotation Processors*)
- [ ] 📥 Clone the repository and start Docker services
- [ ] 🔑 Ask a teammate for your `.env` values (Resend key, Stripe test key, Firebase service account, AI key…)
- [ ] 🔏 Read the data privacy rules and sign the team's confidentiality agreement
- [ ] ▶️ Run the app with the `dev` profile and open Swagger UI
- [ ] 🧪 Run `./mvnw test` and make sure everything is green
- [ ] 📖 Read the [Business Requirements](#-business-requirements) and this guide
- [ ] 🐞 Pick a ticket labelled `good first issue`

### 🌿 Branching Strategy

| Branch | Purpose |
|---|---|
| `main` | Production-ready code 🚦 |
| `develop` | Integration branch |
| `feature/<ticket>-short-name` | New features, e.g. `feature/LIB-21-hold-queue` |
| `bugfix/<ticket>-short-name` | Bug fixes |
| `hotfix/<ticket>-short-name` | Urgent production fixes |

### 💬 Commit Convention ([Conventional Commits](https://www.conventionalcommits.org))

```
feat(loan): block double checkout of a copy
fix(auth): refresh token not rotated on login
docs(readme): update setup guide
test(fine): cover overdue fine cap
refactor(copy): extract barcode generator
chore(deps): bump springdoc version
```

### 🔄 Contribution Workflow

1. 🍴 Create a branch from `develop`
2. 💻 Implement the change, following the standards below
3. 🧪 Add or update **tests**
4. 🗄️ Add a **new Flyway migration** if the schema changes
5. 📚 Update Swagger annotations and this README if behaviour changes
6. ✅ Run `./mvnw clean verify` locally
7. 📤 Push and open a **Pull Request** into `develop`
8. 👀 Get at least **1 approval**, or **2** for circulation, payment and security changes
9. 🔀 Squash-merge once CI is green

### 🧑‍💻 Coding Standards

- 🧱 **Layering**: controllers stay thin; business logic belongs in `service`; no repositories in controllers
- 📦 **Never expose entities** in API responses; always use DTOs
- ✂️ Use Lombok (`@Getter`, `@Builder`, `@RequiredArgsConstructor`); avoid `@Data` on JPA entities
- 💉 Prefer **constructor injection**, never field `@Autowired`
- 🚨 Throw **custom exceptions** handled by the global `@RestControllerAdvice`
- ✅ Validate input with `@Valid` and Bean Validation annotations
- 💰 Use `BigDecimal` for money and rates, never `float` or `double`; always pair an amount with its **currency**; state the `RoundingMode`
- 🔄 Use `@Transactional` on service methods that modify data
- 🧱 Filter every query by **library** and check membership or ownership in the service layer
- 📤 Never call external services inside a database transaction; use a **transactional outbox**
- 📝 Payments and loan history are never overwritten or hard deleted: use reversals and new versions
- 🌍 Store timestamps in UTC; keep due dates as `LocalDate`
- 🏷️ Naming: classes `PascalCase`, methods/variables `camelCase`, constants `UPPER_SNAKE_CASE`, tables `snake_case`
- 🔒 Never hard-code secrets or commit credentials

### 🌐 API Conventions

- Base path: `/api/v1/...`
- Nouns, plural resources: `/api/v1/books`, `/api/v1/loans/{id}`
- Correct HTTP verbs and status codes (`201` on create, `404`, `409` for conflicts, `422` for business rule failures, `429` for rate limits)
- Require an `Idempotency-Key` header on every payment `POST`
- Send amounts as **decimal strings** with a currency code
- Paginate lists: `?page=0&size=20&sort=createdAt,desc`
- Consistent error body:

```json
{
  "timestamp": "2026-12-08T17:00:00Z",
  "status": 409,
  "error": "Conflict",
  "message": "Copy 4521 is already on loan",
  "path": "/api/v1/loans"
}
```

### ⚡ Caching Rules (Redis)

- Cache **read-heavy, rarely changing** data (categories, branches, loan rules, subjects)
- Always set a **TTL**
- **Evict** the cache when the underlying data changes (`@CacheEvict` / `@CachePut`)
- Cache catalogue lookups briefly, but never decide from a cache whether a copy is available
- **Never** decide whether access rights from a stale cache

### 🗂️ File Upload Rules (S3 Storage)

- Validate content type and size, and scan for malware before accepting a file
- Store files under structured keys: `libraries/{libraryId}/covers/{titleId}/{uuid}.jpg`, `libraries/{libraryId}/ebooks/{titleId}/{uuid}.pdf`
- Use opaque keys: no names or national IDs in file paths
- Save only the object key in the database
- Serve private documents through **pre-signed URLs** with short expiry, after an access check and audit entry

### ✅ Pull Request Checklist

- [ ] The code compiles and `./mvnw clean verify` passes
- [ ] Tests added or updated
- [ ] No secrets, debug prints or commented-out code
- [ ] No member or borrowing data in logs, test fixtures or screenshots
- [ ] Flyway migration added (if the schema changed)
- [ ] Swagger documentation updated
- [ ] Access rules, library isolation and audit logging reviewed for new endpoints
- [ ] Circulation and payment flows checked for concurrency and idempotency
- [ ] README or docs updated (if needed)
- [ ] PR description explains **what** and **why**, with linked ticket

### 🏁 Definition of Done

A task is done when it is **implemented**, **tested**, **documented**, **reviewed**, **merged**, and the acceptance criteria in its ticket are met. ✅

### 🆘 Getting Help

- 💬 Ask in the team chat channel before being blocked for more than 30 minutes
- 🐞 Report bugs with: steps to reproduce, expected vs actual result, logs (with no personal data)
- 🔐 Report security issues and suspected data exposure **privately** to the maintainers, not in public issues

---

## 🩹 Troubleshooting

| ❗ Problem | 💡 Fix |
|---|---|
| `Failed to configure a DataSource` / app exits with code 1 | No active profile or missing DB variables. Run with `-Dspring-boot.run.profiles=dev` and check `DB_*` values |
| Flyway migrations do not run | Spring Boot 4 needs `spring-boot-starter-flyway`, plus `flyway-database-postgresql` |
| Flyway checksum mismatch | A merged migration was edited. Restore it and add a new migration instead |
| Lombok getters/builders not found | Install the Lombok plugin and enable annotation processing |
| `409 Conflict` when lending a book | That copy is already on loan; return it first |
| Duplicate hold rejected | The member already has an active hold on that title |
| `403 Forbidden` on a member or loan | The user is outside the library, branch or ownership scope |
| `docker compose` cannot pull `minio/minio` | That image is no longer published. Use the `storage` service shown above |
| Stripe webhook returns 400 | Check `STRIPE_WEBHOOK_SECRET` and that the raw request body is used for signature verification |
| Port 5432/6379/8333 already in use | Stop the conflicting service or change the mapped port in `docker-compose.yml` |
| 403 when pushing to GitHub | Git is using another cached account. Clear the credential in Windows Credential Manager and sign in with the right one |
| 401 on Swagger requests | Click **Authorize** and paste a valid JWT |

---

## 🗺️ Roadmap

- [ ] 🧱 Foundation: security, users, roles, libraries, global error handling, audit logs
- [ ] 🪪 Members and 📖 catalogue
- [ ] 🔖 Copies and inventory
- [ ] 🔄 Circulation and ⏳ holds
- [ ] 💰 Fines and payments
- [ ] 🔎 Search and 🌐 member portal
- [ ] 🛒 Acquisitions and 💻 digital library
- [ ] 📈 Analytics & reporting
- [ ] 🤖 AI library assistant
- [ ] 🚢 CI/CD pipeline & production deployment
- [ ] ➕ _More business requirements to be added_

---

## 👨‍💻 Author

**Asoh Yannick**: Full Stack Java Developer (Spring Boot, Angular and Flutter), creator and author of this project. 🌟

| 🔗 | Details |
|---|---|
| 🧑‍💻 Role | Creator, author & lead developer |
| 🛠️ Expertise | Spring Boot · Angular · Flutter |
| 🐙 GitHub | `https://github.com/asohyannick/` |
| 💼 LinkedIn | `https://linkedin.com/in/asohyannickk/` |
| 📧 Contact | `<your-email>` |

> 🙌 Contributions are welcome. Follow the [contribution guide](#-developer-onboarding--contribution-guide) to join the project.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

---

<p align="center">Built with ❤️ by <strong>Asoh Yannick</strong> using Spring Boot & Angular · Happy coding! 🚀</p>