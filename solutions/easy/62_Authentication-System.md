# System Design: Authentication System (OAuth2, SSO)

## 1. Requirements Clarification

### Functional Requirements
- User registration and login with email/password
- OAuth2 support (Google, Facebook, GitHub login)
- Multi-factor authentication (MFA: SMS, TOTP, email)
- Session management with JWT tokens
- Password reset and account recovery
- Role-based access control (RBAC)
- Single Sign-On (SSO) across multiple services
- Account lockout on failed attempts
- Audit logging of authentication events

### Non-Functional Requirements
- **Latency**: < 200ms for authentication requests
- **Availability**: 99.99% uptime (critical system)
- **Throughput**: 100K+ authentications per minute globally
- **Security**: Industry-standard encryption (bcrypt, HMAC-SHA256)
- **Scalability**: Support 100M+ users
- **Compliance**: GDPR, SOC2, HIPAA ready
- **Backward Compatibility**: Support legacy token formats
- **Auditability**: Complete audit trail of auth events

### Out of Scope
- Biometric authentication (fingerprint, face recognition)
- Hardware security keys (FIDO2)
- Passwordless magic link flows
- Custom authorization policies
- Real-time fraud detection

---

## 2. Back-of-the-Envelope Estimation

### Scale Assumptions
- **Daily Active Users (DAU)**: 100 million
- **Peak Concurrent Users**: 10 million
- **Login/Token Refresh RPS**: 50K
- **Session Duration**: 24 hours average
- **Token Lifetime**: 1 hour (access), 7 days (refresh)
- **MFA Adoption**: 20% of users (20M)

### Storage Calculation
```
Active Sessions (concurrent):
= 10M concurrent users × 500 bytes per session
= 5 TB in-memory cache (Redis)

Session Data per user:
{
  "session_id": 256 bytes
  "user_id": 16 bytes
  "ip_address": 4 bytes
  "device_type": 10 bytes
  "last_activity": 8 bytes
  "mfa_verified": 1 byte
  "permissions": 200 bytes
}
= ~500 bytes per session

JWT Token Size:
- Header: 100 bytes
- Payload (user_id, roles, permissions): 300 bytes
- Signature (HMAC-SHA256): 43 bytes
Total: ~450 bytes

User Credential Storage:
= 100M users × 300 bytes (email, hash, salt, metadata)
= 30 GB (PostgreSQL)
```

### Throughput Estimation
```
Peak Authentication Load (50K RPS):
- Login requests: 20K RPS
- Token refresh: 25K RPS
- OAuth callback: 5K RPS

Per-server capacity (single auth server):
= 5K requests/sec (with 2-3 database lookups per request)

Servers needed:
= 50K / 5K = 10 auth servers minimum
Use 15-20 for redundancy and maintenance

Token Validation Requests (from all services):
= 500K RPS (assuming 5x internal requests)
Solution: Cache token validation results (Redis, 5 min TTL)
```

### Infrastructure Costs
```
Authentication Infrastructure:
- Auth servers: 20 × 2vCPU @ $50/month = $1,000
- Redis cluster: 10 nodes × $100/month = $1,000
- PostgreSQL: Multi-AZ @ $5,000/month = $5,000
- Message queue (SQS): $100/month
- Total: ~$7,000/month (~$0.07 per 1M authentications)
```

---

## 3. API Design

### Core REST Endpoints

#### User Registration
```
POST /auth/register
Request:
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "first_name": "John",
  "last_name": "Doe",
  "phone": "+1-415-555-0100"
}

Response (201 Created):
{
  "user_id": "usr_123abc",
  "email": "user@example.com",
  "created_at": "2026-03-17T10:30:00Z",
  "email_verified": false,
  "mfa_enabled": false,
  "verification_token": "email_verify_token_xyz"
}

Error Response (409 Conflict):
{
  "error": "EMAIL_EXISTS",
  "message": "Email already registered"
}

Error Response (400 Bad Request):
{
  "error": "WEAK_PASSWORD",
  "message": "Password must be at least 12 characters"
}
```

#### User Login (Email/Password)
```
POST /auth/login
Request:
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "device_type": "web",
  "ip_address": "192.168.1.1"
}

Response (200 OK):
{
  "user_id": "usr_123abc",
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "refresh_token_xyz...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "mfa_required": false,
  "mfa_methods": ["sms", "totp"]
}

Response with MFA Required (202 Accepted):
{
  "mfa_required": true,
  "mfa_token": "mfa_token_xyz...",
  "mfa_methods": ["sms", "email", "totp"],
  "verification_id": "ver_abc123"
}
```

#### Multi-Factor Authentication (Verify)
```
POST /auth/mfa/verify
Request:
{
  "mfa_token": "mfa_token_xyz...",
  "method": "sms",
  "code": "123456"
}

Response (200 OK):
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "refresh_token_xyz...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

#### Token Refresh
```
POST /auth/token/refresh
Request:
{
  "refresh_token": "refresh_token_xyz..."
}

Response (200 OK):
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "refresh_token_xyz_new..."
}
```

#### Logout / Token Revocation
```
POST /auth/logout
Request:
{
  "refresh_token": "refresh_token_xyz..."
}

Response (200 OK):
{
  "status": "logged_out",
  "revoked_at": "2026-03-17T10:30:00Z"
}

DELETE /auth/tokens/{token_id}
Response (204 No Content)
```

#### OAuth2 Authorization
```
GET /auth/oauth/authorize?client_id=google_client_id&redirect_uri=https://app.example.com/callback&scope=profile%20email&state=random_state

(Redirects to OAuth provider: Google, Facebook, etc.)

POST /auth/oauth/callback
Request:
{
  "code": "authorization_code_from_provider",
  "state": "random_state"
}

Response (200 OK):
{
  "user_id": "usr_123abc",
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "refresh_token_xyz...",
  "provider": "google",
  "is_new_user": false
}
```

#### Password Reset
```
POST /auth/password/forgot
Request:
{
  "email": "user@example.com"
}

Response (200 OK):
{
  "message": "Password reset email sent",
  "reset_token_sent_at": "2026-03-17T10:30:00Z"
}

---

POST /auth/password/reset
Request:
{
  "reset_token": "reset_token_xyz...",
  "new_password": "NewSecurePass123!"
}

Response (200 OK):
{
  "status": "password_reset",
  "message": "Your password has been updated"
}
```

#### Token Validation (Internal Service)
```
POST /auth/validate
Request:
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}

Response (200 OK):
{
  "valid": true,
  "user_id": "usr_123abc",
  "email": "user@example.com",
  "roles": ["user", "premium"],
  "permissions": ["read", "write"],
  "expires_at": "2026-03-17T11:30:00Z"
}

Response (401 Unauthorized):
{
  "valid": false,
  "error": "TOKEN_EXPIRED"
}
```

---

## 4. Data Model / Schema Design

### Database Choice Justification
**PostgreSQL** chosen for authentication because:
- ACID transactions for data consistency
- Strong password/security data constraints
- Complex queries for audit logging
- Row-level security for sensitive data
- Reliable backups and recovery
- Multi-version concurrency control (MVCC)

**Trade-off**: Lower throughput than NoSQL, but security > performance

### Core Tables

#### Users Table
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  email_verified BOOLEAN DEFAULT FALSE,
  email_verified_at TIMESTAMP,
  phone VARCHAR(20),
  phone_verified BOOLEAN DEFAULT FALSE,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  password_hash VARCHAR(255) NOT NULL,  -- bcrypt hash
  password_salt VARCHAR(255) NOT NULL,
  password_changed_at TIMESTAMP NOT NULL DEFAULT NOW(),
  account_status VARCHAR(20) DEFAULT 'active',  -- active, suspended, deleted
  account_locked BOOLEAN DEFAULT FALSE,
  account_locked_until TIMESTAMP,
  failed_login_attempts INT DEFAULT 0,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
  deleted_at TIMESTAMP,  -- Soft delete
  last_login_at TIMESTAMP,

  INDEX idx_email (email),
  INDEX idx_account_status (account_status),
  INDEX idx_created_at (created_at)
);

Password Hash Strategy:
- Algorithm: bcrypt with cost=12
- Salt: auto-generated per password
- Hash: 60 characters
- Never store plaintext password
```

#### Sessions Table
```sql
CREATE TABLE sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id),
  access_token_hash VARCHAR(255) UNIQUE NOT NULL,
  refresh_token_hash VARCHAR(255) UNIQUE NOT NULL,
  ip_address INET,
  device_type VARCHAR(50),  -- web, mobile, tablet
  device_os VARCHAR(50),  -- iOS, Android, Windows, macOS
  user_agent TEXT,
  is_mfa_verified BOOLEAN DEFAULT FALSE,
  mfa_verified_at TIMESTAMP,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  expires_at TIMESTAMP NOT NULL,
  revoked_at TIMESTAMP,
  last_activity_at TIMESTAMP,

  PRIMARY KEY (id),
  FOREIGN KEY (user_id) REFERENCES users(id),
  INDEX idx_user_id (user_id),
  INDEX idx_expires_at (expires_at),
  INDEX idx_revoked_at (revoked_at)
);

Token Storage:
- Store hash of tokens (not plaintext)
- Hash algorithm: HMAC-SHA256
- Lookup by token_hash for validation
- Prevents DB breach exposing all tokens
```

#### MFA Methods Table
```sql
CREATE TABLE mfa_methods (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id),
  method_type VARCHAR(20) NOT NULL,  -- sms, totp, email, backup_codes
  phone_number VARCHAR(20),
  totp_secret VARCHAR(32),  -- Base32-encoded secret for authenticator apps
  email_for_mfa VARCHAR(255),
  is_primary BOOLEAN DEFAULT FALSE,
  is_verified BOOLEAN DEFAULT FALSE,
  verified_at TIMESTAMP,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW(),

  UNIQUE (user_id, method_type),
  INDEX idx_user_id (user_id)
);

TOTP (Time-based One-Time Password):
- Algorithm: HMAC-SHA1
- Time window: 30 seconds
- Code length: 6 digits
- Shared secret: 32 bytes (base32 encoded)
```

#### OAuth Providers Table
```sql
CREATE TABLE oauth_providers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id),
  provider VARCHAR(50) NOT NULL,  -- google, facebook, github, microsoft
  provider_user_id VARCHAR(255) NOT NULL,
  provider_email VARCHAR(255),
  access_token_encrypted TEXT,
  refresh_token_encrypted TEXT,
  token_expires_at TIMESTAMP,
  scope TEXT,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW(),

  UNIQUE (provider, provider_user_id),
  INDEX idx_user_id (user_id),
  INDEX idx_provider (provider)
);

Token Encryption:
- Algorithm: AES-256-GCM
- Key: Stored in AWS KMS (Key Management Service)
- IV: Unique per encrypted token
```

#### Audit Log Table
```sql
CREATE TABLE audit_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  event_type VARCHAR(50) NOT NULL,  -- login, logout, mfa_enabled, password_changed, etc.
  event_status VARCHAR(20) NOT NULL,  -- success, failure
  ip_address INET,
  user_agent TEXT,
  error_message TEXT,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),

  INDEX idx_user_id (user_id),
  INDEX idx_event_type (event_type),
  INDEX idx_created_at (created_at)
);

Audit Events:
- login_success, login_failure
- logout
- token_refresh
- mfa_enabled, mfa_verified
- password_changed, password_reset_requested
- account_locked, account_unlocked
- oauth_connected, oauth_disconnected
```

#### Rate Limiting Table (Redis)
```
Key format: rate_limit:{user_id}:{event}:{minute}
Value: counter

Example:
INCR rate_limit:usr_123:login:202603171030
TTL: 60 seconds

Thresholds:
- Login attempts: 5 per minute per user
- MFA attempts: 3 per 10 minutes
- Password reset: 3 per hour
- Token refresh: 100 per minute per user
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌────────────────────────────────────────────────────────────────┐
│               CLIENT APPLICATIONS                               │
│  (Web Browser, Mobile App, Backend Service, Third-party Client)│
└────────────────────┬─────────────────────────────────────────┘
                     │
       ┌─────────────┼─────────────┐
       │             │             │
   ┌───▼──────┐  ┌──▼──────┐  ┌──▼──────┐
   │ API GW1  │  │ API GW2 │  │ API GW3 │
   │ (Router) │  │(Router) │  │(Router) │
   └───┬──────┘  └──┬──────┘  └──┬──────┘
       │            │            │
       └────────────┼────────────┘
                    │
    ┌───────────────┼────────────────┐
    │               │                │
┌───▼─────────────┐ │  ┌────────────▼──────┐
│ Auth Service    │ │  │ Token Validator    │
│ (20 instances)  │ │  │ Service (10 inst)  │
├─────────────────┤ │  ├────────────────────┤
│ - Register      │ │  │ - Cache validation │
│ - Login         │ │  │ - Fast path        │
│ - MFA Verify    │ │  │ - JWT parsing      │
│ - OAuth Callback│ │  │                    │
│ - Refresh Token │ │  │                    │
└─┬───────────────┘ │  └────────┬───────────┘
  │                 │           │
  │        ┌────────┴─────────┐ │
  │        │                  │ │
  │  ┌─────▼──────────────────▼─┴─────┐
  │  │     Shared Cache Layer          │
  │  │     Redis Cluster               │
  │  │  (Sessions, Token Blacklist)    │
  │  │  (MFA state, Rate Limiting)     │
  │  └─────┬──────────────────┬────────┘
  │        │                  │
  └────────┼──────────────────┘
           │
    ┌──────▼──────────────────────┐
    │    PostgreSQL Database       │
    │    (Users, Credentials)      │
    │    (Sessions, Audit Logs)    │
    │    (OAuth Providers)         │
    │    (MFA Methods)             │
    │    (Multi-AZ replication)    │
    └──────┬──────────────────────┘
           │
    ┌──────┼──────────────────────┐
    │      │                      │
┌───▼──────┴──┐   ┌──────────────▼──┐
│ SQS (Async) │   │ Elasticsearch    │
│ - Email     │   │ (Audit logs)     │
│ - SMS       │   │ (Search)         │
│ - Webhooks  │   │                  │
└─────────────┘   └──────────────────┘
```

### Component Table

| Component | Technology | Responsibility | Scaling |
|-----------|-----------|-----------------|---------|
| **API Gateway** | Kong/AWS API Gateway | Rate limiting, routing, SSL/TLS | Auto-scales |
| **Auth Service** | Node.js/Go | User registration, login, token generation | 20 instances |
| **Token Validator** | In-process cache + DB | Validate JWT tokens | 10 instances |
| **Redis Cluster** | Redis 7.x | Session cache, token blacklist, rate limits | 10 nodes |
| **PostgreSQL** | Multi-AZ | User credentials, audit logs | Vertical + read replicas |
| **OAuth Providers** | External | Google, Facebook, GitHub SSO | External APIs |
| **Email Service** | SES/SendGrid | Password reset, email verification | Async queue |
| **SMS Service** | Twilio/SNS | MFA SMS codes | Async queue |
| **SQS** | AWS SQS | Async task queue | Auto-scales |
| **Elasticsearch** | ELK Stack | Audit log search | Separate cluster |

### Core Workflow

#### User Registration & Email Verification
```mermaid
sequenceDiagram
    participant App as Web App
    participant APIGW as API Gateway
    participant AuthSvc as Auth Service
    participant DB as PostgreSQL
    participant Redis as Redis
    participant SES as Email Service
    participant User as User Email

    App->>APIGW: POST /auth/register {email, password, name}
    APIGW->>AuthSvc: Route to auth instance
    AuthSvc->>AuthSvc: Validate password strength
    AuthSvc->>DB: Check email uniqueness
    DB->>AuthSvc: Email available

    AuthSvc->>AuthSvc: Hash password (bcrypt, cost=12)
    AuthSvc->>DB: INSERT user {email, password_hash}
    DB->>AuthSvc: user_id, verification_token

    AuthSvc->>Redis: SETEX email_verify:{token} 3600 {user_id}
    AuthSvc->>SES: Send verification email

    par Async Email Send
        SES->>User: Email with verification link
    end

    AuthSvc->>APIGW: 201 Created {user_id, email_verified: false}
    APIGW->>App: Registration response

    User->>App: Click email verification link
    App->>APIGW: POST /auth/email/verify {token}
    APIGW->>AuthSvc: Verify token

    AuthSvc->>Redis: GET email_verify:{token}
    Redis->>AuthSvc: user_id

    AuthSvc->>DB: UPDATE users SET email_verified=true
    AuthSvc->>Redis: DEL email_verify:{token}
    AuthSvc->>APIGW: 200 OK {email_verified: true}
```

#### Login with MFA
```mermaid
sequenceDiagram
    participant App as Web App
    participant APIGW as API Gateway
    participant AuthSvc as Auth Service
    participant DB as PostgreSQL
    participant Redis as Redis
    participant Twilio as SMS Service
    participant User as User Phone

    App->>APIGW: POST /auth/login {email, password}
    APIGW->>AuthSvc: Route to auth service

    AuthSvc->>DB: SELECT user BY email
    DB->>AuthSvc: user {id, password_hash}

    AuthSvc->>AuthSvc: Verify password with bcrypt

    alt Password incorrect
        AuthSvc->>Redis: INCR failed_login:{user_id}
        AuthSvc->>DB: UPDATE failed_login_attempts
        AuthSvc->>APIGW: 401 Unauthorized
    else Password correct
        AuthSvc->>DB: Check MFA enabled
        DB->>AuthSvc: mfa_methods = [{type: sms}]

        AuthSvc->>AuthSvc: Generate 6-digit MFA code
        AuthSvc->>Redis: SETEX mfa:{mfa_token} 600 {user_id, code}
        AuthSvc->>Twilio: Send SMS with code

        par Async SMS Send
            Twilio->>User: SMS "Your code is: 123456"
        end

        AuthSvc->>APIGW: 202 Accepted {mfa_required: true, mfa_token}
        APIGW->>App: MFA challenge response
    end

    User->>App: Enter MFA code
    App->>APIGW: POST /auth/mfa/verify {mfa_token, code}
    APIGW->>AuthSvc: Verify MFA code

    AuthSvc->>Redis: GET mfa:{mfa_token}
    Redis->>AuthSvc: {user_id, stored_code}

    AuthSvc->>AuthSvc: Compare code

    alt Code matches
        AuthSvc->>AuthSvc: Generate JWT access token (1 hour)
        AuthSvc->>AuthSvc: Generate refresh token (7 days)
        AuthSvc->>DB: INSERT session {user_id, tokens, ip, device}
        AuthSvc->>Redis: SET session:{session_id} {user_id, mfa_verified: true}
        AuthSvc->>Redis: DEL mfa:{mfa_token}

        AuthSvc->>APIGW: 200 OK {access_token, refresh_token}
    else Code incorrect
        AuthSvc->>Redis: INCR mfa_failed:{mfa_token}
        AuthSvc->>APIGW: 401 Unauthorized {error: INVALID_MFA_CODE}
    end
```

#### OAuth2 Google Login
```mermaid
sequenceDiagram
    participant App as Web App
    participant APIGW as API Gateway
    participant AuthSvc as Auth Service
    participant Google as Google OAuth
    participant DB as PostgreSQL
    participant Redirect as Browser Redirect

    App->>Redirect: Redirect to /auth/oauth/authorize?provider=google
    Redirect->>Google: Authorization request (state, client_id)
    Google->>App: Google login & consent screen
    App->>Google: User approves

    Google->>APIGW: POST /auth/oauth/callback {code, state}
    APIGW->>AuthSvc: OAuth callback

    AuthSvc->>AuthSvc: Verify state token (CSRF protection)
    AuthSvc->>Google: Exchange code for access_token
    Google->>AuthSvc: access_token, id_token

    AuthSvc->>AuthSvc: Decode id_token (JWT)
    AuthSvc->>AuthSvc: Extract {sub (google_id), email}

    AuthSvc->>DB: SELECT user FROM oauth_providers WHERE provider=google AND provider_user_id=sub

    alt User exists
        DB->>AuthSvc: user_id
        AuthSvc->>AuthSvc: Generate JWT access_token
        AuthSvc->>DB: UPDATE oauth_providers (refresh_token, updated_at)
    else First time Google login
        AuthSvc->>DB: INSERT user {email, name from Google}
        AuthSvc->>DB: INSERT oauth_providers {google_id, access_token}
        DB->>AuthSvc: user_id
    end

    AuthSvc->>DB: INSERT session {user_id}
    AuthSvc->>APIGW: 200 OK {access_token, refresh_token, is_new_user}
    APIGW->>App: JSON response (redirect to dashboard)
```

#### Token Validation (Internal Services)
```mermaid
sequenceDiagram
    participant Service as Internal Service
    participant Cache as Local Token Cache
    participant TokenVal as Token Validator Service
    participant Redis as Redis
    participant DB as PostgreSQL

    Service->>Service: Receive HTTP request with JWT
    Service->>Cache: Is token valid? (local memory cache)

    alt Cache hit (5 min TTL)
        Cache->>Service: {valid: true, user_id, roles}
    else Cache miss
        Service->>TokenVal: POST /auth/validate {token}
        TokenVal->>TokenVal: Parse JWT header
        TokenVal->>TokenVal: Verify signature (secret key)

        alt Signature valid
            TokenVal->>TokenVal: Check expiry
            alt Token expired
                TokenVal->>Service: {valid: false, error: TOKEN_EXPIRED}
            else Token valid
                TokenVal->>Redis: Check blacklist token:{token_hash}
                Redis->>TokenVal: Not in blacklist

                TokenVal->>Service: {valid: true, user_id, roles, expires_at}
                Service->>Cache: Cache for 5 minutes
            end
        else Signature invalid
            TokenVal->>Service: {valid: false, error: INVALID_SIGNATURE}
        end
    end
```

### Step-by-Step Process

**1. User Registration**
- Client submits email, password, name
- Auth service validates password strength (12+ chars, mixed case, numbers, symbols)
- Hash password with bcrypt (cost=12, auto-salted)
- Check email uniqueness in database
- Create user record in PostgreSQL
- Generate email verification token
- Send verification email asynchronously (SQS)
- Return user_id with email_verified=false
- Client receives verification email and clicks link
- Auth service validates verification token
- Mark email as verified in database
- User can now login

**2. User Login (with MFA)**
- Client submits email and password
- Auth service queries PostgreSQL for user by email
- Verify password hash with bcrypt
- Check if MFA is enabled for user
- If MFA enabled: generate 6-digit OTP, store in Redis (10 min TTL)
- Send OTP via SMS/email asynchronously
- Return mfa_token to client
- Client submits mfa_token + OTP code
- Auth service validates OTP from Redis
- If valid: generate JWT access token (1 hour) + refresh token (7 days)
- Store session in PostgreSQL + Redis
- Return tokens to client
- Log successful login to audit logs

**3. Token Validation (Per Request)**
- Client includes JWT in Authorization header
- Internal service extracts JWT
- Check local token cache (in-memory, 5 min TTL)
- If miss: call token validator service
- Token validator verifies JWT signature using secret key
- Check token expiry time
- Check token blacklist (Redis) for revoked tokens
- Extract user_id, roles, permissions from JWT payload
- Return validation result to calling service
- Service caches result for 5 minutes

**4. Token Refresh**
- Client sends POST /auth/token/refresh with refresh_token
- Auth service validates refresh_token (check expiry, signature)
- Look up session in PostgreSQL
- Verify refresh_token matches stored token_hash
- Generate new access_token (1 hour TTL)
- Optionally generate new refresh_token (rotation)
- Return new tokens to client

**5. Logout / Token Revocation**
- Client sends POST /auth/logout with refresh_token
- Auth service looks up session in PostgreSQL
- Mark session as revoked in PostgreSQL
- Add access_token + refresh_token to blacklist in Redis (with TTL = original expiry)
- Delete from active sessions cache
- Return success to client
- Future requests with revoked token are rejected

---

## 6. Deep Dive

### Component 1: Password Security & Hashing

#### Password Hashing Algorithm
```
Algorithm: bcrypt (adaptive key derivation)
Cost parameter: 12 (adjusts computational work)

How it works:
1. Generate random salt (16 bytes)
2. Hash password + salt iteratively (2^cost times)
3. Hash = bcrypt(password + salt, cost=12)

Computation time per hash:
- Cost 10: ~10ms
- Cost 12: ~100ms (chosen for security vs speed tradeoff)
- Cost 14: ~1 second (too slow for real-time)

Verification:
- User login: bcrypt.compare(input_password, stored_hash)
- Brute force resistant: 100ms per attempt × 10M passwords = 1,157 days

Storage:
- Format: $2y$12$R9h/cIPz0gi.URNNGG3h2OPST9/PgBkqquzi.Ss7KIUgO2t0jWMUW
- Length: 60 characters
- Field type: VARCHAR(255) (for future algorithm migration)
```

#### Password Policy
```
Requirements:
- Minimum 12 characters (NIST recommends 12+)
- At least one uppercase letter
- At least one lowercase letter
- At least one number
- At least one special character (!@#$%^&*)

Validation:
- Check against breached password database (HaveIBeenPwned API)
- Reject common passwords (top 10K)
- Reject if similar to username/email

Example:
✓ ValidPass123!
✗ password123 (no uppercase/special)
✗ P@ssw0rd (common pattern)
```

#### Trade-offs Table

| Method | Security | Speed | Cost | Adoption |
|--------|----------|-------|------|----------|
| **bcrypt** | Very High | ~100ms | Moderate | Industry standard |
| **scrypt** | Very High | ~200ms | High | Less common |
| **PBKDF2** | High | ~100ms | Low | Legacy systems |
| **Argon2** | Very High | ~100ms | High | Newer standard |
| **Plain MD5** | None | < 1ms | None | DO NOT USE |

---

### Component 2: JWT Token Design & Management

#### JWT Structure
```
JWT = Header.Payload.Signature

Header (JSON, Base64URL encoded):
{
  "alg": "HS256",
  "typ": "JWT",
  "kid": "key_version_1"  // Key ID for rotation
}

Payload (JSON, Base64URL encoded):
{
  "sub": "usr_123abc",
  "email": "user@example.com",
  "roles": ["user", "premium"],
  "permissions": ["read", "write"],
  "iat": 1710700800,  // Issued at
  "exp": 1710704400,  // Expires (1 hour)
  "iss": "auth.example.com",
  "aud": "api.example.com"
}

Signature (HMAC-SHA256):
HMACSHA256(
  base64UrlEncode(header) + "." +
  base64UrlEncode(payload),
  secret_key
)

Result:
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c3JfMTIzYWJjIiwi...
```

#### Token Lifecycle
```
Access Token:
- Lifetime: 1 hour (short-lived)
- Stored: In memory (not localStorage due to XSS)
- Validation: Full signature verification on each use
- Revocation: Check Redis blacklist
- Use: API calls, authenticated requests

Refresh Token:
- Lifetime: 7 days (long-lived)
- Stored: In HttpOnly cookie (prevent XSS theft)
- Validation: Check if still in PostgreSQL session
- Revocation: Delete from sessions table + Redis
- Use: Get new access token

Refresh Token Rotation:
- On refresh: issue new access_token + new refresh_token
- Old refresh_token: still valid but can be revoked
- Benefit: Limits damage from stolen refresh tokens
```

#### Token Validation Flow
```python
def validate_token(token):
    try:
        # Check local cache first (5 min TTL)
        cached = cache.get(f"token_valid:{hash(token)}")
        if cached:
            return cached

        # Parse JWT
        header = jwt.get_header(token)
        payload = jwt.get_payload(token)
        signature = jwt.get_signature(token)

        # Get key ID and load key
        key_id = header.get('kid', 'current_key')
        secret_key = key_manager.get_key(key_id)

        # Verify signature
        expected_sig = HMACSHA256(header + "." + payload, secret_key)
        if signature != expected_sig:
            raise InvalidSignatureException()

        # Check expiry
        if payload['exp'] < current_time():
            raise TokenExpiredException()

        # Check blacklist (for revoked tokens)
        if redis.exists(f"blacklist:{hash(token)}"):
            raise TokenRevokedException()

        # Cache validation result
        user_id = payload['sub']
        validation_result = {
            'valid': True,
            'user_id': user_id,
            'roles': payload.get('roles', []),
            'expires_at': payload['exp']
        }
        cache.setex(f"token_valid:{hash(token)}", 300, validation_result)

        return validation_result

    except JWTException as e:
        return {'valid': False, 'error': str(e)}
```

#### Trade-offs Table

| Aspect | JWT | Session Cookies | OAuth Tokens |
|--------|-----|-----------------|--------------|
| **Stateless** | Yes | No (requires server) | No (requires server) |
| **Scalability** | High | Medium | Medium |
| **Security** | Medium (no encryption) | High (encrypted) | High (provider managed) |
| **XSS Risk** | High (if stored in localStorage) | Low (HttpOnly) | Medium |
| **CSRF Risk** | None | High | None |
| **Size** | Medium (400 bytes) | Low (few bytes) | Large (2KB) |
| **Use Case** | Mobile, SPA | Web apps | Third-party integrations |

---

### Component 3: Multi-Factor Authentication

#### MFA Methods Implementation
```
1. SMS (SMS-based OTP)
   - Delivery: Twilio/SNS
   - Code: 6 digits
   - Lifetime: 10 minutes
   - Attempts: 3 per token
   - Fallback: Backup codes

2. TOTP (Authenticator App)
   - Algorithm: HMAC-SHA1
   - Time window: 30 seconds
   - Code: 6 digits
   - Apps: Google Authenticator, Authy, Microsoft Authenticator
   - Setup: QR code with Base32-encoded secret

3. Email (Email-based OTP)
   - Delivery: SES/SendGrid
   - Code: 6 digits
   - Lifetime: 30 minutes
   - Attempts: 3 per token

4. Backup Codes (One-time use)
   - Generated: 10 codes per user
   - Format: 12-character alphanumeric
   - Storage: Hashed in database
   - Use: When primary MFA unavailable
```

#### TOTP Setup & Verification
```python
import pyotp
import qrcode

def setup_totp(user_id):
    # Generate secret
    secret = pyotp.random_base32()

    # Store encrypted in database
    totp_secret_encrypted = encrypt(secret, kms_key)
    db.update(f"UPDATE mfa_methods SET totp_secret = {totp_secret_encrypted}")

    # Generate QR code for client
    totp = pyotp.TOTP(secret)
    qr_uri = totp.provisioning_uri(
        name=user.email,
        issuer_name='Example App'
    )
    qr_code_image = qrcode.make(qr_uri)

    return {
        'qr_code_url': s3.upload(qr_code_image),
        'secret': secret,  // Show to user for manual entry
        'issuer': 'Example App'
    }

def verify_totp(user_id, code):
    # Get secret from database
    mfa_method = db.get(f"SELECT totp_secret FROM mfa_methods WHERE user_id={user_id}")
    secret = decrypt(mfa_method.totp_secret, kms_key)

    # Verify code (allow 30-sec window before/after for clock skew)
    totp = pyotp.TOTP(secret)
    if totp.verify(code, valid_window=1):  // valid_window allows ±30 seconds
        return True
    return False
```

---

## 7. Scalability & Performance

### Scaling per Layer

#### Auth Service Scaling
```
Single-instance capacity: 5K auth requests/sec
Peak demand: 50K RPS
Required instances: 50K / 5K = 10 minimum
Recommended: 20 instances (for redundancy, maintenance, spikes)

Load balancing:
- Round-robin distribution
- Sticky sessions by user_id (route same user to same server)
- Health checks: every 5 seconds
- Unhealthy instance: removed from pool in < 1 second

Autoscaling rules:
- Target CPU: 70%
- Target memory: 80%
- Scale up: +5 instances if exceeded for 1 minute
- Scale down: -2 instances if below 30% for 5 minutes
```

#### Redis Cluster Scaling
```
Sessions in Redis:
- 10M concurrent users × 500 bytes = 5 TB
- Replication factor: 3 (master + 2 replicas)
- Total: 15 TB across cluster

Node configuration:
- Instance type: r6g.16xlarge (512 GB RAM)
- Per node: ~300 GB usable (accounting for replication overhead)
- Nodes needed: 15 TB / 300 GB = 50 nodes

Sharding:
- Use Redis Cluster (16384 slots)
- Partition key: user_id
- Distribution: automatic slot assignment

Scaling out:
- Add new node: automatic slot migration
- Add 5 nodes at a time (avoid overload)
- Monitor migration: should take < 1 hour
```

#### PostgreSQL Scaling
```
Workload:
- 50K login/register requests per second
- Each request: 2-3 DB queries
- Total: ~150K queries/sec

Scaling strategies:

1. Vertical Scaling:
   - Instance type: AWS RDS r6i.4xlarge (128 vCPU, 1 TB RAM)
   - Max throughput: ~100K queries/sec per instance
   - Need: 2 instances (primary + read replica)

2. Horizontal Scaling (Read Replicas):
   - Primary: Accept all writes
   - Replicas (x3): Handle read-only queries (sessions, user lookup)
   - Distribution: 20% write queries, 80% read queries
   - Read replicas: 3 × 80K = 240K read queries/sec capacity

3. Caching Layer:
   - Cache frequently queried data (user, MFA methods)
   - Redis cache: 5 min TTL
   - Hit rate: 90%+ (reduces DB load to 15K queries/sec)

Final topology:
- PostgreSQL Primary (writes): 1 instance
- PostgreSQL Replicas (reads): 3 instances
- Redis Cache: 10 nodes (for cache + sessions)
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios Table

| Failure | Detection | Recovery | RTO | RPO | Impact |
|---------|-----------|----------|-----|-----|--------|
| **Single auth server down** | 5 sec (health check) | LB reroutes to healthy server | 5 sec | 0 | No impact (stateless) |
| **Redis node down** | 1 sec (cluster) | Slave promotion | 1 sec | 0 | No impact (replication) |
| **PostgreSQL replica down** | 1 sec (health check) | Remove from read pool | 1 sec | 0 | Reduced read throughput |
| **PostgreSQL primary down** | 30 sec (detection) | Promote replica to primary | 30 sec | 0 | Write downtime |
| **Email service down** | On send failure | Retry with SQS backoff | 10 min | < 5 min | Verification emails delayed |
| **SMS service down** | On send failure | Retry with exponential backoff | 15 min | < 10 min | MFA SMS delayed |
| **OAuth provider down** | On request failure | Graceful fallback to email/password | 5 min | N/A | OAuth login unavailable |
| **Network partition** | On request timeout | Health check fails, LB removes | 5 sec | 0 | Affected service removed |
| **Rate limit exceeded** | Monitored | Auto-scale (add instances) | 2 min | 0 | Temporary 429 responses |

### High Availability Strategy

#### Multi-Region Setup
```
Primary Region: US-East
- Auth servers: 15 instances
- PostgreSQL: Primary + 2 replicas
- Redis: 10 nodes
- Load balancer: 2 instances

Replica Region: US-West
- Auth servers: 5 instances (read-only auth)
- PostgreSQL: Read-only replica
- Redis: Read-only cache
- Load balancer: 2 instances

Failover:
- Primary region healthy: All traffic to US-East
- Primary region down: Switch to US-West (manual or DNS failover)
- Replication: 100-200ms between regions (acceptable for auth)
- RTO: 1-5 minutes (manual intervention)
```

#### Backup Strategy
```
PostgreSQL Backups:
- Continuous replication to standby (synchronous)
- Daily automated snapshots to S3 (encrypted)
- Point-in-time recovery: 35 days
- Backup size: ~100 GB compressed

Recovery procedure:
1. Detect failure (primary stops responding for 30 sec)
2. Promote standby to primary (< 10 sec)
3. Update connection strings (cached, < 30 sec)
4. Applications reconnect automatically
5. RTO: ~1 minute total

Redis Snapshots:
- RDB snapshots: every 6 hours
- AOF logs: every 1 second
- Storage: S3 (for disaster recovery)
- Recovery: Restore from RDB + replay AOF
```

---

## 9. Monitoring & Observability

### Key Metrics Table

| Metric | Type | Alert Threshold | Owner | Action |
|--------|------|-----------------|-------|--------|
| **Login requests/sec** | Throughput | > 50K | Platform | Scale up |
| **Auth latency p99** | Latency | > 500ms | Platform | Investigate |
| **Failed login rate** | Error Rate | > 5% | Security | Investigate attack |
| **Password reset requests/user/hour** | Rate | > 3 | Security | Flag suspicious |
| **MFA verification success rate** | Quality | < 95% | Platform | Check SMS provider |
| **Token validation cache hit rate** | Performance | < 90% | Platform | Optimize |
| **Session count** | Resource | > 15M | Platform | Scale Redis |
| **DB query latency p99** | Performance | > 100ms | Database | Scale DB |
| **Redis memory usage** | Resource | > 90% | Platform | Scale Redis |
| **Error rate per endpoint** | Health | > 1% | Platform | Investigate |

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Choice | Alternatives | Reasoning |
|----------|--------|--------------|-----------|
| **Password Hash** | bcrypt | Argon2, scrypt | bcrypt: proven, balanced security/speed |
| **Token Type** | JWT | Session cookies, OAuth tokens | JWT: stateless, scalable, mobile-friendly |
| **Token Storage** | HttpOnly cookie + memory | localStorage, sessionStorage | HttpOnly: protects against XSS |
| **MFA Methods** | SMS + TOTP + Backup | Email only, biometric | SMS: most users have phone, TOTP: secure, Backup: recovery |
| **Session Store** | Redis | PostgreSQL, Memcached | Redis: fast, supports data types, pub/sub |
| **User DB** | PostgreSQL | MongoDB, DynamoDB | PostgreSQL: ACID, security constraints, audit logs |
| **OAuth Providers** | Google, Facebook, GitHub | Custom OAuth, SAML | OAuth: user convenience, outsourced security |

---

## 11. Summary

An authentication system is the critical foundation for any user-facing application, requiring high availability, strong security, and horizontal scalability. This design handles 50K+ login requests per second with < 200ms latency through stateless JWT tokens, distributed session storage in Redis, and multi-region redundancy. By combining bcrypt password hashing, multi-factor authentication (SMS/TOTP), OAuth2 integration, and comprehensive audit logging, the system provides both user convenience and enterprise security. The architecture supports 100M+ users with automatic scaling, transparent failover, and < 1 minute RTO for any single component failure, making it suitable for high-scale applications requiring GDPR/SOC2 compliance.

---

## 12. References

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [JWT.io - JSON Web Tokens](https://jwt.io/)
- [NIST Digital Identity Guidelines (SP 800-63B)](https://pages.nist.gov/800-63-3/sp800-63b.html)
- [Auth0 - OAuth 2.0 Best Practices](https://auth0.com/docs/get-started/authentication-and-authorization)
- [Google Cloud Security Best Practices](https://cloud.google.com/security/best-practices)
- [The Twelve-Factor App - Authentication](https://12factor.net/)
- [Redis Security Documentation](https://redis.io/topics/security)
- [PostgreSQL Security Documentation](https://www.postgresql.org/docs/current/sql-security.html)
