# Darna Backend API — SPEC

## 1. Tech Stack

| Layer | Technology |
|-------|-----------|
| **Language** | Kotlin |
| **Framework** | Spring Boot 3.x |
| **Build** | Gradle (Kotlin DSL) |
| **Database** | PostgreSQL |
| **ORM** | Spring Data JPA + Hibernate |
| **Auth** | Spring Security + JWT + OTP |
| **Email** | Resend SDK (`resend.com`) |
| **Push** | Firebase Admin SDK (FCM) |
| **Validation** | Jakarta Validation |
| **API Docs** | SpringDoc OpenAPI (Swagger UI) |
| **i18n** | Spring MessageSource (FR / AR) |
| **File Uploads** | Local storage (MVP), S3 later |
| **Migrations** | Flyway |

---

## 2. Database Schema

### 2.1 Auth & Users

```sql
app_admins
  id              UUID PRIMARY KEY
  email           VARCHAR(255) UNIQUE NOT NULL
  password_hash   VARCHAR(255) NOT NULL
  name            VARCHAR(255) NOT NULL
  created_at      TIMESTAMP NOT NULL DEFAULT NOW()

syndics
  id              UUID PRIMARY KEY
  phone           VARCHAR(20) UNIQUE NOT NULL
  email           VARCHAR(255)
  first_name      VARCHAR(100) NOT NULL
  last_name       VARCHAR(100) NOT NULL
  language        VARCHAR(2) NOT NULL DEFAULT 'fr'   -- 'fr' or 'ar'
  is_verified     BOOLEAN NOT NULL DEFAULT FALSE
  is_active       BOOLEAN NOT NULL DEFAULT TRUE
  created_at      TIMESTAMP NOT NULL DEFAULT NOW()

residents
  id                  UUID PRIMARY KEY
  phone               VARCHAR(20) UNIQUE NOT NULL
  first_name          VARCHAR(100) NOT NULL
  last_name           VARCHAR(100) NOT NULL
  unit_id             UUID REFERENCES units(id)
  building_id         UUID REFERENCES buildings(id) NOT NULL
  type                VARCHAR(20) NOT NULL           -- OWNER, TENANT
  status              VARCHAR(20) NOT NULL DEFAULT 'PENDING'  -- PENDING, APPROVED, REJECTED
  language            VARCHAR(2) NOT NULL DEFAULT 'fr'
  is_verified         BOOLEAN NOT NULL DEFAULT FALSE
  added_by_syndic_id  UUID REFERENCES syndics(id)
  fcm_token           TEXT
  created_at          TIMESTAMP NOT NULL DEFAULT NOW()

otp_codes
  id              UUID PRIMARY KEY
  phone           VARCHAR(20) NOT NULL
  code            VARCHAR(6) NOT NULL
  expires_at      TIMESTAMP NOT NULL
  is_used         BOOLEAN NOT NULL DEFAULT FALSE
  created_at      TIMESTAMP NOT NULL DEFAULT NOW()
```

### 2.2 Syndic Management

```sql
syndic_subscriptions
  id                   UUID PRIMARY KEY
  syndic_id            UUID REFERENCES syndics(id) NOT NULL
  pv_reference         VARCHAR(255) NOT NULL
  pv_document_path     TEXT NOT NULL
  status               VARCHAR(20) NOT NULL DEFAULT 'PENDING'  -- PENDING, APPROVED, REJECTED
  review_note          TEXT
  reviewed_by_admin_id UUID REFERENCES app_admins(id)
  created_at           TIMESTAMP NOT NULL DEFAULT NOW()
  reviewed_at          TIMESTAMP

account_removal_requests
  id                   UUID PRIMARY KEY
  syndic_id            UUID REFERENCES syndics(id) NOT NULL
  reason               TEXT NOT NULL
  status               VARCHAR(20) NOT NULL DEFAULT 'PENDING'  -- PENDING, APPROVED, REJECTED
  review_note          TEXT
  reviewed_by_admin_id UUID REFERENCES app_admins(id)
  created_at           TIMESTAMP NOT NULL DEFAULT NOW()
  reviewed_at          TIMESTAMP
```

### 2.3 Buildings & Units

```sql
buildings
  id              UUID PRIMARY KEY
  syndic_id       UUID REFERENCES syndics(id) NOT NULL
  name            VARCHAR(255) NOT NULL
  address         TEXT NOT NULL
  city            VARCHAR(100) NOT NULL
  total_units     INTEGER NOT NULL DEFAULT 0
  created_at      TIMESTAMP NOT NULL DEFAULT NOW()

units
  id              UUID PRIMARY KEY
  building_id     UUID REFERENCES buildings(id) NOT NULL
  unit_number     VARCHAR(20) NOT NULL
  floor           INTEGER NOT NULL DEFAULT 0
  type            VARCHAR(20) NOT NULL           -- APARTMENT, COMMERCIAL, PARKING
  area            DECIMAL(10,2)                  -- in m²
  tantiemes       INTEGER                        -- share for charges calculation
```

### 2.4 Financial

```sql
charges
  id              UUID PRIMARY KEY
  unit_id         UUID REFERENCES units(id) NOT NULL
  amount          DECIMAL(10,2) NOT NULL         -- in MAD
  month           INTEGER NOT NULL               -- 1-12
  year            INTEGER NOT NULL
  type            VARCHAR(20) NOT NULL           -- MONTHLY, EXCEPTIONAL
  description     TEXT
  created_at      TIMESTAMP NOT NULL DEFAULT NOW()

payments
  id                      UUID PRIMARY KEY
  charge_id               UUID REFERENCES charges(id) NOT NULL
  resident_id             UUID REFERENCES residents(id) NOT NULL
  amount                  DECIMAL(10,2) NOT NULL   -- in MAD
  method                  VARCHAR(20) NOT NULL     -- CASH, TRANSFER, CHECK
  reference               VARCHAR(255)
  paid_at                 TIMESTAMP NOT NULL
  recorded_by_syndic_id   UUID REFERENCES syndics(id) NOT NULL
```

### 2.5 Operations

```sql
reclamations
  id              UUID PRIMARY KEY
  resident_id     UUID REFERENCES residents(id) NOT NULL
  building_id     UUID REFERENCES buildings(id) NOT NULL
  category        VARCHAR(30) NOT NULL           -- PLUMBING, ELEVATOR, CLEANING, ELECTRICAL, OTHER
  title           VARCHAR(255) NOT NULL
  description     TEXT NOT NULL
  photos          TEXT[]                          -- array of file paths
  status          VARCHAR(20) NOT NULL DEFAULT 'OPEN'  -- OPEN, IN_PROGRESS, RESOLVED, CLOSED
  priority        VARCHAR(10) NOT NULL DEFAULT 'LOW'   -- LOW, MEDIUM, HIGH
  syndic_response TEXT
  created_at      TIMESTAMP NOT NULL DEFAULT NOW()
  updated_at      TIMESTAMP NOT NULL DEFAULT NOW()

announcements
  id                      UUID PRIMARY KEY
  building_id             UUID REFERENCES buildings(id) NOT NULL
  title                   VARCHAR(255) NOT NULL
  content                 TEXT NOT NULL
  created_by_syndic_id    UUID REFERENCES syndics(id) NOT NULL
  created_at              TIMESTAMP NOT NULL DEFAULT NOW()
```

### 2.6 Notifications

```sql
notifications
  id              UUID PRIMARY KEY
  recipient_type  VARCHAR(20) NOT NULL           -- SYNDIC, RESIDENT
  recipient_id    UUID NOT NULL
  type            VARCHAR(50) NOT NULL           -- NEW_RECLAMATION, CHARGE_POSTED, etc.
  title           VARCHAR(255) NOT NULL
  body            TEXT NOT NULL
  channel         VARCHAR(10) NOT NULL           -- EMAIL, PUSH
  is_read         BOOLEAN NOT NULL DEFAULT FALSE
  created_at      TIMESTAMP NOT NULL DEFAULT NOW()
```

---

## 3. API Endpoints

### 3.1 Authentication (`/api/auth`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/admin/login` | Admin login with email + password → JWT |
| POST | `/request-otp` | Send OTP to phone number (syndic or resident) |
| POST | `/verify-otp` | Verify OTP code → JWT |
| POST | `/syndic/register` | Syndic registration + PV document upload → pending subscription |
| POST | `/resident/register` | Resident registration (select building/unit) → pending approval |

### 3.2 App Admin (`/api/admin`) — Role: ADMIN

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/subscriptions` | List syndic subscriptions (filterable by status) |
| PATCH | `/subscriptions/{id}` | Approve or reject a subscription |
| GET | `/removal-requests` | List account removal requests |
| PATCH | `/removal-requests/{id}` | Approve or reject a removal request |
| GET | `/syndics` | List all syndics |
| GET | `/dashboard` | Platform-level statistics |

### 3.3 Syndic (`/api/syndic`) — Role: SYNDIC

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/buildings` | List own buildings |
| POST | `/buildings` | Create a building |
| GET | `/buildings/{id}` | Get building details |
| PUT | `/buildings/{id}` | Update building |
| DELETE | `/buildings/{id}` | Delete building |
| GET | `/buildings/{id}/units` | List units in a building |
| POST | `/buildings/{id}/units` | Create a unit |
| PUT | `/units/{id}` | Update a unit |
| DELETE | `/units/{id}` | Delete a unit |
| GET | `/residents` | List residents across own buildings |
| POST | `/residents` | Add a resident directly (auto-approved) → push notification |
| PATCH | `/residents/{id}/approve` | Approve a pending resident → push notification |
| PATCH | `/residents/{id}/reject` | Reject a pending resident |
| GET | `/charges` | List charges (filterable by building, unit, month, year) |
| POST | `/charges` | Create a charge → push notification to unit residents |
| PUT | `/charges/{id}` | Update a charge |
| DELETE | `/charges/{id}` | Delete a charge |
| GET | `/payments` | List payments |
| POST | `/payments` | Record a payment → push notification to resident |
| GET | `/reclamations` | List reclamations for own buildings |
| PATCH | `/reclamations/{id}` | Respond or update status → push notification to resident |
| GET | `/announcements` | List announcements |
| POST | `/announcements` | Post announcement → push to all building residents |
| PUT | `/announcements/{id}` | Update announcement |
| DELETE | `/announcements/{id}` | Delete announcement |
| POST | `/account/request-removal` | Submit account removal request |
| GET | `/dashboard` | Building-level statistics |
| GET | `/notifications` | Notification history |

### 3.4 Resident (`/api/resident`) — Role: RESIDENT

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/profile` | Get own profile |
| PATCH | `/profile` | Update profile (including FCM token) |
| GET | `/charges` | View own charges |
| GET | `/payments` | View own payment history |
| POST | `/reclamations` | Submit a reclamation (with photos) → email to syndic |
| GET | `/reclamations` | View own reclamations |
| GET | `/announcements` | View building announcements |
| GET | `/notifications` | Notification history |

---

## 4. Project Structure

```
darna-api/
├── build.gradle.kts
├── settings.gradle.kts
├── src/
│   ├── main/
│   │   ├── kotlin/com/darna/api/
│   │   │   ├── DarnaApplication.kt
│   │   │   ├── config/
│   │   │   │   ├── SecurityConfig.kt
│   │   │   │   ├── JwtConfig.kt
│   │   │   │   ├── FirebaseConfig.kt
│   │   │   │   ├── ResendConfig.kt
│   │   │   │   └── I18nConfig.kt
│   │   │   ├── security/
│   │   │   │   ├── JwtTokenProvider.kt
│   │   │   │   ├── JwtAuthenticationFilter.kt
│   │   │   │   └── UserDetailsServiceImpl.kt
│   │   │   ├── entity/
│   │   │   │   ├── AppAdmin.kt
│   │   │   │   ├── Syndic.kt
│   │   │   │   ├── Resident.kt
│   │   │   │   ├── Building.kt
│   │   │   │   ├── Unit.kt
│   │   │   │   ├── Charge.kt
│   │   │   │   ├── Payment.kt
│   │   │   │   ├── Reclamation.kt
│   │   │   │   ├── Announcement.kt
│   │   │   │   ├── SyndicSubscription.kt
│   │   │   │   ├── AccountRemovalRequest.kt
│   │   │   │   ├── OtpCode.kt
│   │   │   │   ├── Notification.kt
│   │   │   │   └── enums/
│   │   │   │       ├── Language.kt
│   │   │   │       ├── SubscriptionStatus.kt
│   │   │   │       ├── ResidentType.kt
│   │   │   │       ├── ResidentStatus.kt
│   │   │   │       ├── UnitType.kt
│   │   │   │       ├── ChargeType.kt
│   │   │   │       ├── PaymentMethod.kt
│   │   │   │       ├── ReclamationCategory.kt
│   │   │   │       ├── ReclamationStatus.kt
│   │   │   │       ├── ReclamationPriority.kt
│   │   │   │       ├── NotificationType.kt
│   │   │   │       ├── NotificationChannel.kt
│   │   │   │       └── RecipientType.kt
│   │   │   ├── repository/
│   │   │   ├── service/
│   │   │   │   ├── AuthService.kt
│   │   │   │   ├── OtpService.kt
│   │   │   │   ├── AdminService.kt
│   │   │   │   ├── SyndicService.kt
│   │   │   │   ├── BuildingService.kt
│   │   │   │   ├── ResidentService.kt
│   │   │   │   ├── ChargeService.kt
│   │   │   │   ├── PaymentService.kt
│   │   │   │   ├── ReclamationService.kt
│   │   │   │   ├── AnnouncementService.kt
│   │   │   │   ├── EmailService.kt
│   │   │   │   ├── PushService.kt
│   │   │   │   └── NotificationService.kt
│   │   │   ├── controller/
│   │   │   │   ├── AuthController.kt
│   │   │   │   ├── AdminController.kt
│   │   │   │   ├── SyndicController.kt
│   │   │   │   └── ResidentController.kt
│   │   │   ├── dto/
│   │   │   │   ├── request/
│   │   │   │   └── response/
│   │   │   ├── exception/
│   │   │   │   ├── ApiException.kt
│   │   │   │   └── GlobalExceptionHandler.kt
│   │   │   └── util/
│   │   └── resources/
│   │       ├── application.yml
│   │       ├── application-dev.yml
│   │       ├── messages_fr.properties
│   │       ├── messages_ar.properties
│   │       └── db/migration/
│   └── test/
│       └── kotlin/com/darna/api/
├── uploads/
└── .env.example
```

---

## 5. Configuration & Environment Variables

```env
# Database
DATABASE_URL=jdbc:postgresql://localhost:5432/darna
DATABASE_USERNAME=postgres
DATABASE_PASSWORD=your_password

# JWT
JWT_SECRET=your-jwt-secret-key
JWT_EXPIRATION_MS=86400000

# Resend (Email)
RESEND_API_KEY=re_xxxxxxxxxxxx
RESEND_FROM_EMAIL=noreply@darna.ma

# Firebase (Push Notifications)
FIREBASE_CREDENTIALS_PATH=./firebase-service-account.json

# File Upload
UPLOAD_DIR=./uploads
MAX_FILE_SIZE=10MB

# OTP
OTP_EXPIRY_MINUTES=5
OTP_MAX_ATTEMPTS_PER_HOUR=3
```

---

## 6. Notification Services

### 6.1 Email Service (Resend)
- Uses Resend SDK to send transactional emails to syndics
- Localized email templates (FR/AR) based on syndic's language preference
- Events: new resident sign-up, new reclamation, subscription decision, removal decision

### 6.2 Push Service (Firebase Cloud Messaging)
- Uses Firebase Admin SDK to send push notifications to residents
- Residents store their FCM token via `PATCH /api/resident/profile`
- Events: account approved, new charge, payment recorded, reclamation update, new announcement

### 6.3 Notification Logging
- Every sent notification (email or push) is logged in the `notifications` table
- Provides in-app notification history for both syndics and residents
- Supports read/unread tracking

---

## 7. Implementation Steps

1. Project initialization (Spring Boot + Gradle + dependencies)
2. Entity classes and enums (JPA entities)
3. Database migrations (Flyway)
4. Application configuration (PostgreSQL, JWT, Resend, Firebase)
5. Security configuration (JWT filter, role-based access)
6. Auth module (admin login, OTP flow, syndic/resident registration)
7. Notification services (Resend email + FCM push + DB logging)
8. Admin module (subscriptions, removal requests, dashboard)
9. Syndic module (buildings, units, residents CRUD with notifications)
10. Charges and payments module (with notifications)
11. Reclamations module (with notifications)
12. Announcements module (with notifications)
