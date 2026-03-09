# Darna Backend — Claude Code Guide

## Project Overview

**Darna** is a syndic (copropriété) management platform for Morocco.
This repo is the backend API: `Spring Boot 3.x + Kotlin + PostgreSQL`.

Full platform spec: `SPEC.md`

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Kotlin |
| Framework | Spring Boot 3.x |
| Build | Gradle (Kotlin DSL) |
| Database | PostgreSQL + Flyway migrations |
| ORM | Spring Data JPA + Hibernate |
| Auth | Spring Security + JWT + OTP |
| Email | Resend SDK |
| Push | Firebase Admin SDK (FCM) |
| Validation | Jakarta Validation |
| API Docs | SpringDoc OpenAPI (Swagger UI) |
| i18n | Spring MessageSource (FR / AR) |

---

## Project Structure

```
src/main/kotlin/com/darna/api/
├── config/          # Spring config (Security, JWT, Firebase, Resend, i18n)
├── security/        # JWT filter, token provider, UserDetailsService
├── entity/          # JPA entities + enums
├── repository/      # Spring Data JPA repositories
├── service/         # Business logic
├── controller/      # REST controllers
├── dto/             # Request/Response DTOs
│   ├── request/
│   └── response/
├── exception/       # ApiException + GlobalExceptionHandler
└── util/

src/main/resources/
├── application.yml
├── application-dev.yml
├── messages_fr.properties   # French i18n
├── messages_ar.properties   # Arabic i18n
└── db/migration/            # Flyway SQL migrations
```

---

## User Roles & API Routes

| Role | Base Path | Auth |
|------|-----------|------|
| App Admin | `/api/admin` | Email + Password → JWT |
| Syndic | `/api/syndic` | Phone + OTP → JWT |
| Resident | `/api/resident` | Phone + OTP → JWT |

Auth endpoints: `/api/auth/*`

---

## Key Domain Rules

- **Syndic onboarding**: registers → uploads PV document → PENDING → Admin approves/rejects → email notification
- **Resident onboarding**: self-signup → PENDING → Syndic approves → push notification; OR syndic adds directly → auto-approved
- **Syndic account removal**: submit request → Admin approves → soft delete (`is_active = false`)
- **Reclamations**: Resident submits → OPEN → Syndic updates status (OPEN → IN_PROGRESS → RESOLVED → CLOSED)
- **OTP**: 6 digits, 5-min expiry, max 3 requests/phone/hour

---

## Environment Variables

Copy `.env.example` and fill in values:

```env
DATABASE_URL=jdbc:postgresql://localhost:5432/darna
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=

JWT_SECRET=
JWT_EXPIRATION_MS=86400000

RESEND_API_KEY=
RESEND_FROM_EMAIL=noreply@darna.ma

FIREBASE_CREDENTIALS_PATH=./firebase-service-account.json

UPLOAD_DIR=./uploads
MAX_FILE_SIZE=10MB

OTP_EXPIRY_MINUTES=5
OTP_MAX_ATTEMPTS_PER_HOUR=3
```

**Never commit `.env` or `firebase-service-account.json`.**

---

## Development

```bash
# Run locally (requires PostgreSQL running)
./gradlew bootRun --args='--spring.profiles.active=dev'

# Run tests
./gradlew test

# Build JAR
./gradlew build
```

---

## Implementation Order

1. Project init (Spring Boot + Gradle + deps)
2. Entities + enums
3. Flyway DB migrations
4. Security config (JWT)
5. Auth module (OTP flow, registration)
6. Notification services (Resend + FCM)
7. Admin module
8. Syndic module (buildings, units, residents)
9. Charges & payments
10. Reclamations
11. Announcements
