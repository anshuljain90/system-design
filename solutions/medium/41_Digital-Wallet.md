# System Design: Digital Wallet (Apple Pay / Google Pay)

## 1. Requirements Clarification

### Functional Requirements (FRs)
1. **Add Payment Methods**: Store credit/debit cards, bank accounts securely
2. **Tokenization**: Create tokens for secure payment without exposing card data
3. **Payment**: Quick payment from wallet with biometric/PIN authentication
4. **Transaction History**: View all wallet transactions with filters
5. **Balance & Limits**: Track spending, enforce daily/monthly limits
6. **Recipient Management**: Save and pay frequent recipients
7. **Money Transfer**: Peer-to-peer transfers between wallet users
8. **Bill Payments**: Pay bills directly from wallet
9. **Recurring Payments**: Setup auto-pay for subscriptions
10. **Real-time Notifications**: Alert on every transaction
11. **Dispute & Refund**: Handle transaction disputes
12. **Multi-currency**: Support international payments and conversions

### Non-Functional Requirements (NFRs)
- **Availability**: 99.95% uptime (4 hours downtime/year)
- **Latency**: Payment <2 seconds end-to-end, balance check <500ms
- **Throughput**: 50,000+ transactions/second peak
- **Security**: End-to-end encryption, biometric + PIN, PCI-DSS Level 1
- **Scalability**: Horizontal scaling for 500M+ users
- **Privacy**: GDPR, CCPA compliant, user data isolation
- **Offline**: Basic operations (view balance, recent transactions) work offline
- **Reliability**: <1 transaction loss per billion, strong consistency for balance
- **Fraud Detection**: Real-time anomaly detection, <100ms decision
- **Audit**: Complete immutable transaction history

### Out of Scope
- Credit lending or BNPL products
- Investment products
- Cryptocurrency
- Physical card issuance (NFC only)
- ATM withdrawals
- Cross-wallet federation (Apple Pay to Google Pay)

---

## 2. Back-of-the-Envelope Estimation

### Scale & Traffic
- **Users**: 500M active (goal: 2B total)
- **Daily Active Users (DAU)**: 100M
- **Transaction volume per day**: 500M transactions (avg 5 per active user)
- **Peak RPS**: 50,000 TPS (during shopping hours)
- **Average RPS**: 6,000 TPS
- **API calls per transaction**: ~8 (auth, balance, charge, notify, settle, log, webhook)
- **Total API RPS**: 50,000 * 8 = 400,000 RPS

### Storage Estimation

**Core Data:**
- **Payment methods**: 500M users * 3 payment methods = 1.5B records
  - Per record: ~1 KB (encrypted) = 1.5 TB
  - With 3x replication: 4.5 TB

- **Wallet accounts**: 500M accounts * 2 KB = 1 TB
  - With 3x replication: 3 TB

- **Transactions**: 500M transactions/day * 365 days = 182.5B records
  - Per transaction: 2 KB = 365 TB
  - With 3x replication: 1.1 PB

- **Transaction history (7 years)**: 182.5B * 365 * 7 = 466 PB (with compression, actual: 100 PB)

- **Balance ledger** (immutable): 500M users * 365 * 7 years = 1.3B balance snapshots
  - Per snapshot: 1 KB = 1.3 TB (with aggregation: 100 GB)

**Total Storage:**
- Hot storage (last 90 days): 100 TB
- Warm storage (last 2 years): 500 TB
- Cold storage (archive): 100 TB
- Total: ~700 TB (before replication)

### Bandwidth

- **Upload**: 400,000 RPS * 1 KB = 400 GB/s
- **Download**: 400,000 RPS * 0.5 KB = 200 GB/s
- **Total**: 600 GB/s
- **Push notifications**: 500M active users * 10 notifs/day = 5.8B notifs/day
  - APNs (Apple Push Notification service) handles backend

### Cache Requirements

- **User profiles**: 100M active * 2 KB = 200 GB
- **Balance cache**: 100M active * 500 B = 50 GB
- **Exchange rates**: 200 currencies * 1 KB = 200 KB
- **Recipient contacts**: 100M users * 50 recipients * 200 B = 1 TB
- **Transaction list (recent 100)**: 100M * 100 * 500 B = 5 TB (pagination reduces)

**Total cache**: ~500 GB in Redis

---

## 3. API Design

### Authentication Endpoints

#### Register Wallet
```
POST /v1/wallets/register
Request:
{
  "phone_number": "+1-555-1234567",
  "email": "user@example.com",
  "pin": "1234" // hashed client-side
}

Response:
{
  "wallet_id": "wal_1234567890",
  "status": "pending_verification",
  "created_at": 1710700000
}
```

#### Add Payment Method
```
POST /v1/wallets/{wallet_id}/payment_methods
Request:
{
  "type": "credit_card",
  "card": {
    "number": "4242424242424242",
    "exp_month": 12,
    "exp_year": 2025,
    "cvv": "123",
    "billing_zip": "94105"
  },
  "is_default": true
}

Response:
{
  "payment_method_id": "pm_1234567890",
  "token": "tok_encrypted_xyz",  // Tokenized for storage
  "card_brand": "visa",
  "last_four": "4242",
  "exp_month": 12,
  "exp_year": 2025,
  "is_default": true,
  "added_at": 1710700000
}
```

### Payment Endpoints

#### Quick Payment (NFC/In-app)
```
POST /v1/payments/quick_pay
Request:
{
  "wallet_id": "wal_1234567890",
  "amount": 2500,          // cents
  "currency": "USD",
  "recipient_id": "cust_abc", // Merchant/person
  "payment_method_id": "pm_1234567890",
  "biometric_token": "face_xyz", // Face ID / Fingerprint
  "nonce": "unique_request_id"   // Prevent replay
}

Response:
{
  "transaction_id": "txn_9876543210",
  "status": "completed",
  "amount": 2500,
  "timestamp": 1710700000,
  "confirmation_code": "ABC123XYZ"
}
```

#### Balance Inquiry
```
GET /v1/wallets/{wallet_id}/balance
Request: (header auth)

Response:
{
  "wallet_id": "wal_1234567890",
  "total_balance": 50000,    // cents
  "available_balance": 48500,
  "currency": "USD",
  "reserved_amount": 1500,   // Pending transactions
  "daily_spent": 15000,      // Today's spending
  "daily_limit": 100000,
  "monthly_spent": 450000,
  "monthly_limit": 2000000,
  "last_updated": 1710700000
}
```

#### Transaction History
```
GET /v1/wallets/{wallet_id}/transactions?limit=50&offset=0&filter=sent
Request: (header auth)

Response:
{
  "transactions": [
    {
      "transaction_id": "txn_123",
      "type": "payment",            // payment, transfer, bill, charge
      "direction": "outgoing",      // incoming, outgoing
      "amount": 2500,
      "currency": "USD",
      "recipient": {
        "id": "user_456",
        "name": "John Doe",
        "avatar": "https://...",
        "type": "person"             // person, merchant, business
      },
      "status": "completed",        // completed, pending, failed
      "timestamp": 1710700000,
      "merchant_category": "food",
      "description": "Lunch at Cafe"
    }
  ],
  "total": 1500,
  "has_more": true
}
```

#### Peer-to-Peer Transfer
```
POST /v1/transfers
Request:
{
  "wallet_id": "wal_sender",
  "recipient_id": "wal_recipient",  // OR phone number
  "amount": 5000,
  "currency": "USD",
  "note": "Lunch money",
  "biometric_token": "fingerprint_xyz"
}

Response:
{
  "transfer_id": "trf_1234567890",
  "status": "completed",
  "amount": 5000,
  "recipient_wallet_id": "wal_recipient",
  "completed_at": 1710700000,
  "confirmation_code": "TRF123"
}
```

#### Setup Recurring Payment
```
POST /v1/wallets/{wallet_id}/recurring_payments
Request:
{
  "name": "Netflix Subscription",
  "recipient_id": "merch_netflix",
  "amount": 1499,
  "currency": "USD",
  "frequency": "monthly",        // daily, weekly, monthly
  "start_date": "2026-04-01",
  "end_date": "2027-04-01",
  "payment_method_id": "pm_1234567890"
}

Response:
{
  "recurring_id": "rec_1234567890",
  "status": "active",
  "next_charge_date": "2026-04-01",
  "created_at": 1710700000
}
```

---

## 4. Data Model / Schema Design

### Database Choice: PostgreSQL (primary ledger) + MongoDB (transactions log)
- **PostgreSQL**: Strong consistency for balance/wallet state, ACID guarantees
- **MongoDB**: Time-series transaction log, flexible schema
- **Redis**: Cache for active users, session state, rate limiting
- **Cassandra**: Optional for immutable audit log (append-only)

### Core Tables

#### wallets
```sql
CREATE TABLE wallets (
  wallet_id VARCHAR(50) PRIMARY KEY,
  user_id BIGINT UNIQUE NOT NULL,
  phone_number VARCHAR(20) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  pin_hash VARCHAR(255) NOT NULL,          -- bcrypt hash
  biometric_enabled BOOLEAN DEFAULT FALSE,
  biometric_template BYTEA ENCRYPTED,      -- Encrypted fingerprint/face
  kyc_status VARCHAR(20),                  -- pending, verified, rejected
  kyc_verified_at TIMESTAMP,
  status VARCHAR(20),                      -- active, suspended, closed
  balance BIGINT DEFAULT 0,                -- cents, always >= 0
  daily_limit BIGINT DEFAULT 100000,       -- cents
  monthly_limit BIGINT DEFAULT 2000000,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  last_login TIMESTAMP,
  country_code CHAR(2),
  preferred_currency CHAR(3),
  FOREIGN KEY (user_id) REFERENCES users(id),
  INDEX idx_user (user_id),
  INDEX idx_phone (phone_number),
  INDEX idx_status (status)
);
```

#### payment_methods
```sql
CREATE TABLE payment_methods (
  payment_method_id VARCHAR(50) PRIMARY KEY,
  wallet_id VARCHAR(50) NOT NULL,
  type VARCHAR(20),                        -- credit_card, debit_card, bank_account
  token VARCHAR(500) NOT NULL ENCRYPTED,   -- Tokenized card data
  card_brand VARCHAR(20),                  -- visa, mastercard, amex
  card_last_four CHAR(4),
  exp_month INT,
  exp_year INT,
  billing_zip VARCHAR(20),
  is_default BOOLEAN DEFAULT FALSE,
  is_verified BOOLEAN DEFAULT FALSE,
  verification_attempts INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW(),
  expired_at TIMESTAMP,
  FOREIGN KEY (wallet_id) REFERENCES wallets(wallet_id),
  INDEX idx_wallet (wallet_id),
  UNIQUE (wallet_id, is_default WHERE is_default = true)
);
```

#### transaction_ledger
```sql
CREATE TABLE transaction_ledger (
  transaction_id VARCHAR(50) PRIMARY KEY,
  wallet_id VARCHAR(50) NOT NULL,
  type VARCHAR(20),                        -- payment, transfer, bill, refund, top_up
  direction VARCHAR(20),                   -- incoming, outgoing
  amount BIGINT NOT NULL,                  -- Always positive
  currency CHAR(3) NOT NULL,
  balance_before BIGINT NOT NULL,          -- Snapshot for audit
  balance_after BIGINT NOT NULL,
  counterparty_wallet_id VARCHAR(50),      -- For transfers
  counterparty_merchant_id VARCHAR(50),    -- For payments
  payment_method_id VARCHAR(50),
  status VARCHAR(20),                      -- completed, pending, failed, reversed
  merchant_category VARCHAR(50),           -- food, transport, retail, etc.
  description TEXT,
  merchant_name VARCHAR(255),
  reference_id VARCHAR(255),               -- External reference (order ID)
  failure_reason VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW(),
  completed_at TIMESTAMP,
  FOREIGN KEY (wallet_id) REFERENCES wallets(wallet_id),
  FOREIGN KEY (payment_method_id) REFERENCES payment_methods(payment_method_id),
  INDEX idx_wallet_created (wallet_id, created_at DESC),
  INDEX idx_status (status),
  INDEX idx_merchant (counterparty_merchant_id),
  CHECK (amount >= 0)
);
```

#### balance_ledger (Immutable, for audit)
```sql
CREATE TABLE balance_ledger (
  balance_id BIGINT PRIMARY KEY AUTO_INCREMENT,
  wallet_id VARCHAR(50) NOT NULL,
  transaction_id VARCHAR(50),
  previous_balance BIGINT NOT NULL,
  new_balance BIGINT NOT NULL,
  delta BIGINT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (wallet_id) REFERENCES wallets(wallet_id),
  FOREIGN KEY (transaction_id) REFERENCES transaction_ledger(transaction_id),
  INDEX idx_wallet (wallet_id),
  INDEX idx_created (created_at)
);
```

#### recurring_payments
```sql
CREATE TABLE recurring_payments (
  recurring_id VARCHAR(50) PRIMARY KEY,
  wallet_id VARCHAR(50) NOT NULL,
  recipient_merchant_id VARCHAR(50),
  amount BIGINT NOT NULL,
  currency CHAR(3) NOT NULL,
  frequency VARCHAR(20),                   -- daily, weekly, monthly, yearly
  status VARCHAR(20),                      -- active, paused, cancelled
  start_date DATE NOT NULL,
  end_date DATE,
  next_charge_date DATE NOT NULL,
  last_charged_at TIMESTAMP,
  payment_method_id VARCHAR(50),
  created_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (wallet_id) REFERENCES wallets(wallet_id),
  INDEX idx_wallet (wallet_id),
  INDEX idx_next_charge (next_charge_date)
);
```

#### recipients
```sql
CREATE TABLE recipients (
  recipient_id BIGINT PRIMARY KEY AUTO_INCREMENT,
  wallet_id VARCHAR(50) NOT NULL,
  name VARCHAR(255) NOT NULL,
  phone_number VARCHAR(20),
  email VARCHAR(255),
  avatar_url TEXT,
  recipient_type VARCHAR(20),              -- person, merchant, business
  last_sent_at TIMESTAMP,
  send_count INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (wallet_id) REFERENCES wallets(wallet_id),
  INDEX idx_wallet (wallet_id),
  UNIQUE (wallet_id, phone_number) WHERE recipient_type = 'person'
);
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌──────────────────────────────────────────────────────┐
│           Mobile Apps & Web Client                   │
│  (iOS, Android, Web with biometric support)          │
└──────────────┬───────────────────────────────────────┘
               │
     ┌─────────▼──────────────┐
     │   API Gateway          │
     │ (Auth, Rate Limit)     │
     └─────────┬──────────────┘
               │
      ┌────────┴──────────┬──────────────┬────────────────┐
      │                   │              │                │
┌─────▼──────┐    ┌──────▼─────┐  ┌────▼────────┐  ┌────▼──────────┐
│ Wallet      │    │ Payment    │  │ Transfer    │  │ Notification  │
│ Service     │    │ Service    │  │ Service     │  │ Service       │
│ (Balance)   │    │ (Charge)   │  │ (P2P)       │  │ (Push)        │
└─────┬──────┘    └──────┬─────┘  └────┬────────┘  └────┬──────────┘
      │                  │             │                 │
      └──────────────────┼─────────────┼─────────────────┘
                         │
            ┌────────────▼──────────────┐
            │   Transaction Manager    │
            │  (Ledger, Consistency)   │
            └────────────┬──────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
  ┌─────▼─────┐  ┌──────▼──────┐  ┌─────▼──────┐
  │ PostgreSQL │  │   Redis     │  │  MongoDB   │
  │  (Ledger)  │  │   (Cache)   │  │  (Events)  │
  │            │  │             │  │            │
  │ • Wallets  │  │ • Balances  │  │ • Txn Log  │
  │ • Methods  │  │ • Sessions  │  │ • Audit    │
  │ • Ledger   │  │ • Limits    │  │ • Timeline │
  │ • Recurring│  │ • Rates     │  │            │
  └────────────┘  └─────────────┘  └────────────┘
        │                │                │
        └────────────────┼────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
  ┌─────▼─────┐  ┌──────▼──────┐  ┌─────▼──────┐
  │ Fraud &    │  │ Settlement  │  │ Messaging  │
  │ Risk       │  │ Engine      │  │ Queue      │
  │ Detection  │  │ (Daily)     │  │ (Kafka)    │
  │            │  │             │  │            │
  │ • ML Model │  │ • Batch Job │  │ • Events   │
  │ • Rules    │  │ • Payout    │  │ • Async    │
  └────────────┘  └─────────────┘  └────────────┘
        │
  ┌─────▼────────────────────┐
  │ External Services        │
  │ • Payment Processors     │
  │ • Bank Settlement        │
  │ • Currency Exchange      │
  │ • Fraud Services         │
  └──────────────────────────┘
```

### Component Table

| Component | Technology | Purpose | Scale |
|-----------|-----------|---------|-------|
| API Gateway | Kong/Envoy | Auth, rate limiting, request validation | 400k RPS |
| Wallet Service | Java/Go | Balance, limits, wallet management | 15k RPS per instance |
| Payment Service | Java/Go | Process transactions | 15k RPS per instance |
| Transfer Service | Java/Go | P2P transfers, recipient mgmt | 10k RPS per instance |
| Notification Service | Go | Push notifications, webhooks | 50k RPS per instance |
| Transaction Manager | Saga orchestrator | ACID guarantees, consistency | Coordinates all services |
| Fraud Engine | Python/ML | Real-time anomaly detection | 50k scoring/sec |
| PostgreSQL | Primary ledger | Wallet state, transactions, balance | ACID, 10k TPS |
| Redis Cluster | Cache layer | Session, balance cache, rate limits | 300 GB, 500k RPS |
| MongoDB | Audit log | Immutable transaction timeline | Time-series, 100 GB/day |
| Kafka | Message queue | Event streaming, async processing | 500k events/sec |
| Settlement Batch | Batch processor | Daily settlements, payouts | Once daily 2 AM |

### Core Workflow with Mermaid Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant Mobile as Mobile App
    participant Gateway as API Gateway
    participant WalletSvc as Wallet Service
    participant PaymentSvc as Payment Service
    participant FraudEngine as Fraud Engine
    participant Redis as Redis Cache
    participant PostgreSQL as PostgreSQL
    participant Kafka as Kafka Queue
    participant NotifSvc as Notification Service
    participant APNs as APNs/FCM

    User->>Mobile: Opens app, taps Pay
    Mobile->>Mobile: Capture biometric (Face ID)
    Mobile->>Gateway: POST /v1/payments/quick_pay (biometric_token, nonce)

    Gateway->>Gateway: Validate API key, rate limit
    Gateway->>WalletSvc: Forward payment request

    WalletSvc->>Redis: GET wallet:wallet_id (balance, limits)
    alt Cache hit
        Redis-->>WalletSvc: Balance: $500, daily_spent: $150, daily_limit: $1000
    else Cache miss
        WalletSvc->>PostgreSQL: SELECT * FROM wallets WHERE wallet_id
        PostgreSQL-->>WalletSvc: Wallet data
        WalletSvc->>Redis: SET wallet:wallet_id (cache for 1 min)
    end

    WalletSvc->>WalletSvc: Validate: amount (2.50) + daily_spent (1.50) <= limit (10.00) ✓
    WalletSvc->>FraudEngine: Score transaction (amount, location, velocity, timestamp)
    FraudEngine-->>WalletSvc: Risk score: 15/100 (low risk), approved

    WalletSvc->>PaymentSvc: Process payment (amount, merchant, method)
    PaymentSvc->>PostgreSQL: BEGIN TRANSACTION (isolation: SERIALIZABLE)

    PaymentSvc->>PostgreSQL: INSERT transaction_ledger (pending)
    PaymentSvc->>PostgreSQL: UPDATE wallets SET balance = balance - 250 (reserved)

    PaymentSvc->>PaymentSvc: Call merchant processor (charge card)
    PaymentSvc->>PostgreSQL: UPDATE transaction_ledger SET status = completed
    PaymentSvc->>PostgreSQL: INSERT balance_ledger (audit trail)

    PaymentSvc->>PostgreSQL: COMMIT TRANSACTION
    PaymentSvc-->>WalletSvc: Transaction confirmed (txn_id: txn_123)

    WalletSvc->>Redis: DEL wallet:wallet_id (invalidate cache)
    WalletSvc->>Gateway: 200 OK (transaction_id, status: completed)
    Gateway-->>Mobile: Response

    WalletSvc->>Kafka: Publish event (transaction.completed)
    Kafka-->>NotifSvc: Consume event
    NotifSvc->>NotifSvc: Format push notification
    NotifSvc->>APNs: Send push (title: Payment of $2.50 completed)
    APNs-->>User: Notification received on device

    Mobile->>PostgreSQL: Background sync: GET recent transactions
    Mobile->>Mobile: Update transaction list UI
```

### Workflow Steps

1. **Biometric Authentication**: User's Face ID/Fingerprint captured on device
2. **Cache Check**: API retrieves cached wallet balance (Redis hit rate 95%)
3. **Balance Validation**: Verify sufficient balance and within daily/monthly limits
4. **Fraud Scoring**: ML model scores transaction (velocity, location, device fingerprint)
5. **Database Lock**: Begin SERIALIZABLE transaction to prevent race conditions
6. **Payment Processing**: Call payment processor, debit from wallet
7. **Ledger Update**: Insert transaction and balance snapshot for audit
8. **Cache Invalidation**: Remove wallet from cache to force refresh on next request
9. **Event Publishing**: Publish transaction.completed to Kafka
10. **Push Notification**: Async notification sent via APNs/FCM
11. **Background Sync**: Mobile app fetches updated transaction history

---

## 6. Deep Dive

### Component 1: Balance Management & Ledger Consistency

#### Two-Phase Balance Update
```
Phase 1: Reserve (Hold)
├─ Transaction marked as PENDING
├─ Amount reserved in balance (balance_after = balance_before - amount)
├─ User sees reduced available_balance
└─ Prevents double-spending

Phase 2: Commit (Finalize)
├─ After processor confirms charge
├─ Transaction marked as COMPLETED
├─ Balance ledger entry created (immutable)
└─ Settlement batches consume these entries

Atomicity Guarantee:
├─ PostgreSQL ACID: All updates in one transaction
├─ Write-ahead logging (WAL) ensures durability
└─ On crash: Incomplete transactions rolled back automatically
```

#### Handling Concurrent Updates
```sql
-- Problem: Race condition on balance update
UPDATE wallets
SET balance = balance - 250
WHERE wallet_id = 'wal_123';

-- Solution 1: Pessimistic lock (lock row)
BEGIN TRANSACTION;
SELECT balance FROM wallets
  WHERE wallet_id = 'wal_123'
  FOR UPDATE;  -- Blocks other writers
UPDATE wallets SET balance = balance - 250
  WHERE wallet_id = 'wal_123';
COMMIT;

-- Solution 2: Optimistic lock (version check)
UPDATE wallets
SET balance = balance - 250,
    version = version + 1
WHERE wallet_id = 'wal_123'
  AND version = 10;  -- Fails if another txn incremented
```

#### Trade-offs

| Approach | Pros | Cons | When to Use |
|----------|------|------|------------|
| **Pessimistic Lock** | Guaranteed no conflicts | Performance impact, deadlock risk | Low concurrency (< 10k TPS per wallet) |
| **Optimistic Lock** | High performance | Retry logic needed | High concurrency, retries acceptable |
| **Event Sourcing** | Complete audit trail, replay | Storage overhead | Financial audit requirement |
| **Sharded Balance** | Parallel updates by shard | Complexity, inconsistency | Extreme scale (100k TPS per user) |

**Choice: Pessimistic lock with short timeout (100ms) + fallback to retry**

### Component 2: Fraud Detection Engine

#### Multi-layer Fraud Detection

```
Layer 1: Rule-based (0-10 ms)
├─ Blacklist check (card, email, IP)
├─ Card not activated/expired
├─ Amount > daily limit
└─ Transaction in impossible location (velocity)

Layer 2: ML-based (50-150 ms)
├─ User behavior model (historical spending)
├─ Transaction pattern (merchant category, time)
├─ Device fingerprint (device ID, model, OS)
└─ Ensemble of random forest + neural network

Layer 3: Manual Review (async)
├─ High-risk transactions queued
├─ Fraud team reviews within 1 hour
└─ Block or whitelist decision

Risk Scoring Formula:
score = 0.3 * rule_score + 0.5 * ml_score + 0.2 * velocity_score

Decision:
├─ Score < 30: Auto-approve (green light)
├─ 30-70: Soft challenge (biometric re-auth or 3D Secure)
├─ 70-90: Manual review (block pending approval)
└─ > 90: Auto-decline (suspicious)
```

#### Trade-offs

| Approach | Pros | Cons | When to Use |
|----------|------|------|------------|
| **Real-time ML** | High accuracy, adaptive | Latency (100-200ms), model drift | Production (accept 100-200ms latency) |
| **3rd-party (Kount)** | Expert models, compliance | Vendor lock-in, latency (200-500ms) | Risk-averse companies |
| **Simple Rules** | Fast (< 5ms), transparent | Lower accuracy (false positives) | MVP/startup phase |
| **Hybrid (ML + Rules)** | Balanced, fallback logic | Operational complexity | Mature platforms |

**Choice: Hybrid approach with fast rules (5ms) + async ML scoring (100ms)**

### Component 3: Notification Delivery at Scale

#### Push Notification Architecture

```
Event → Kafka → Notification Service → APNs/FCM → Device

Kafka topics:
├─ transaction.completed (1M events/day)
├─ transaction.failed (100k events/day)
├─ recurring_payment.upcoming (10k events/day)
└─ fraud_alert.detected (1k events/day)

Notification Service:
├─ Deduplication (same txn, same user, last 5 min)
├─ Batching (5-10 notifications into single push)
├─ Personalization (based on user preferences)
└─ Retry logic (exponential backoff: 1s, 5s, 30s)

APNs/FCM Integration:
├─ Connection pooling (prevent connection exhaustion)
├─ Certificate rotation (monthly)
└─ Delivery confirmation (track delivery rate)

Metrics:
├─ Send success rate: 99.5% target
├─ Delivery latency: < 5 seconds (p99)
└─ Cost per notification: < $0.0001
```

#### Trade-offs

| Approach | Pros | Cons | When to Use |
|----------|------|------|------------|
| **Immediate Push** | Real-time, engaging | High cost, battery drain | Critical txns (payments) |
| **Batched Push** | Cost-efficient, fewer notifs | Delayed (5-30 min) | Non-critical (promotional) |
| **In-app Only** | No infra cost | Low engagement, user must open app | Low-priority updates |
| **SMS Backup** | Universal, reliable | Cost ($0.01/sms), spam risk | Important alerts only |

**Choice: Immediate push for transactions + batched for promotions + SMS for high-risk events**

---

## 7. Scalability & Performance

### Horizontal Scaling

#### Payment Service Scaling
```
Current: 50,000 TPS capacity
├─ 10 instances @ 5,000 TPS each
├─ Load balancer (round-robin)
└─ Auto-scaling: Scale up if > 80% capacity for 2 min

Calculation:
├─ Transaction processing: 10 ms
├─ Throughput per core: 100 TPS (conservative)
├─ Cores per instance: 50 cores
├─ Per-instance capacity: 5,000 TPS
└─ For 50,000 TPS: 10 instances minimum
```

#### Database Scaling

**PostgreSQL Read Scaling:**
```
Master (writes): All charge/transfer operations
├─ Max: 10,000 TPS (connection pooling)
├─ Current: 6,000 TPS

Read replicas (queries):
├─ Replica 1: Transaction history queries (hot read)
├─ Replica 2: Analytics/reporting
├─ Replica 3: Backup

Replication:
├─ Streaming replication (WAL-based)
├─ Replication lag: < 100 ms (monitored)
└─ Failover: Automatic with pg_auto_failover
```

**Redis Cluster Scaling:**
```
Architecture: 16-node Redis Cluster
├─ Each node: 20 GB RAM
├─ Total capacity: 320 GB
├─ Hash slots: 16,384 (1,024 per node)
└─ Replication: 2x (primary + replica per node)

Sharding Strategy:
├─ Key: "{wallet_id}:{metric}" (hash slot from wallet_id)
├─ Consistent hashing for repartitioning
└─ Failover: Automatic if node dies
```

**MongoDB Sharding:**
```
Shard key: wallet_id (distributes writes)
├─ Shard 1: wallet_ids 0-10M (20 GB)
├─ Shard 2: wallet_ids 10M-20M (20 GB)
└─ ... up to 32 shards

Why wallet_id:
├─ Distributes writes evenly
├─ Queries by wallet_id are single-shard
├─ Time-series index on created_at per shard
```

### Query Optimization

#### Transaction History (Frequent Query)
```sql
-- Problem: Scan entire table
SELECT * FROM transaction_ledger
WHERE wallet_id = 'wal_123'
ORDER BY created_at DESC LIMIT 50;

-- Solution: Composite index
CREATE INDEX idx_wallet_created ON transaction_ledger (wallet_id, created_at DESC);

-- Result: Index seek, < 10ms response
```

#### Balance Check (Hot Read)
```
Problem: Hitting DB 10k times/sec
Solution: Redis cache with 1-min TTL

GET wallet:wal_123 (Redis) -- 0.5ms hit rate 95%
MGET wallet:wal_123 (batch 10 wallets) -- 1ms

Fallback to DB on cache miss:
SELECT balance FROM wallets WHERE wallet_id = ? -- 5ms with index
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Failure | Impact | Detection | Recovery | RTO | Notes |
|---------|--------|-----------|----------|-----|-------|
| **PostgreSQL Master Down** | All writes fail | Heartbeat lost | Promote read replica (pg_auto_failover) | 10-30s | Prepared replica ready |
| **Redis Cluster Node Down** | Some cache misses | Health check | Failover to replica node (automatic) | 5s | 2x replication |
| **Kafka Partition Loss** | Event loss | Replication factor < 2 | Resync from nearest replica | 1m | Ensure replication=3 |
| **Network Partition** | Services isolated | No heartbeat | Failover to healthy partition | 30s | Use quorum-based decisions |
| **Payment Processor Down** | Transactions fail | 5s timeout | Retry queue, queue for later processing | 5m | Hold funds in wallet |
| **APNs Down** | Notifications don't send | Failed delivery | Retry queue, SMS fallback | 10m | Store failed notifs for replay |
| **Fraud Engine Timeout** | Block on scoring | 1s timeout | Default to medium risk, approve | 1s | Degrade gracefully |

### Consistency Guarantees

```
Strong Consistency for Balance:
├─ SERIALIZABLE isolation level
├─ Pessimistic locking (SELECT FOR UPDATE)
├─ Write-ahead logging (durability)
└─ Guarantee: No lost transactions, no double-spending

Eventual Consistency for Notifications:
├─ Message queue decouples payment from notification
├─ Kafka guarantees at-least-once delivery
├─ Idempotent notification (dedupe by txn_id)
└─ Notification may be delayed (max 5 min)

Distributed Consistency for P2P Transfers:
├─ Pattern: Saga (compensating transactions)
├─ Debit from sender: successful
├─ Credit to recipient: if fails, refund sender
└─ Timeout: If recipient not credited in 24h, refund sender
```

### High Availability

```
Target: 99.95% uptime (21.6 hours downtime/year)

Multi-region Deployment:
├─ Active-active: All regions serve traffic
├─ DNS failover: Health check every 5s
├─ Regions: us-east, eu-west, ap-southeast
└─ User routed to closest healthy region

Database Replication:
├─ Cross-region: Async replication (eventual consistency)
├─ RPO: < 1 minute
├─ RTO: < 30 seconds (automatic failover)

Service Mesh:
├─ Circuit breaker: Fail after 5 consecutive errors
├─ Timeout: 2s per service call
├─ Retry: Exponential backoff (1s, 2s, 4s)
└─ Bulkhead: Limit concurrent requests (prevent cascade)
```

---

## 9. Monitoring & Observability

### Key Metrics

| Category | Metric | Target | Alert |
|----------|--------|--------|-------|
| **Throughput** | Payments/sec | 50k TPS | <40k TPS |
| | Transfers/sec | 20k TPS | <15k TPS |
| **Latency** | Payment p50 | 500ms | >1s |
| | Payment p99 | 2s | >3s |
| | Balance check p99 | 500ms | >1s |
| **Error Rate** | Payment failure % | <0.1% | >0.2% |
| | Fraud decline rate | 2% | >5% |
| **Availability** | Service uptime | 99.95% | <99.90% |
| **Cache** | Redis hit rate | 95% | <90% |
| | Cache eviction rate | <10/sec | >50/sec |
| **Database** | Connection pool usage | 60% | >80% |
| | Replication lag | <100ms | >500ms |
| **Push Notifications** | Delivery rate | 99.5% | <99% |
| | Latency p99 | 5s | >10s |

### Distributed Tracing

```
Trace flow for payment transaction:

trace_id: 550e8400-e29b-41d4-a716-446655440000

├─ API Gateway span (10ms)
│  └─ Validate request, extract auth
├─ Wallet Service span (300ms)
│  ├─ Redis cache lookup (1ms)
│  ├─ Fraud engine call (100ms)
│  └─ Payment service call (150ms)
├─ Payment Service span (150ms)
│  ├─ PostgreSQL transaction (50ms)
│  └─ Payment processor call (80ms)
└─ Notification Service span (async)
   └─ APNs delivery (5s)

Visualization:
trace_id: 550e8400-e29b-41d4-a716-446655440000
[API------][Wallet Service--------][Payment------]
          [R][Fraud-----][PaymentSvc]
                        [DB][Processor]
```

---

## 10. Trade-offs & Alternatives

### Architectural Decisions

| Decision | Chosen | Alternative 1 | Alternative 2 | Rationale |
|----------|--------|---|---|--|
| **Ledger DB** | PostgreSQL (ACID) | MongoDB (flexible) | CockroachDB (distributed) | Financial ledger requires strong consistency |
| **Balance Storage** | Cache + DB | Event sourcing | Append-only log | Cache speeds up queries, DB provides durability |
| **Fraud Detection** | Hybrid ML | 3rd party (Kount) | Rules only | In-house control, faster feedback loop |
| **Notification** | APNs/FCM | SMS only | Email only | Push has highest engagement, SMS for alerts |
| **Settlement** | Daily batch | Real-time | On-demand | Daily batch balances cost and speed |

### Trade-off: Consistency vs. Performance

| Aspect | Consistent | Fast | Chosen |
|--------|-----------|------|--------|
| **Balance Check** | Query DB every time | Cache for 1 min | Cache 1 min (99% accuracy acceptable) |
| **Transaction History** | Real-time updates | Eventually consistent | Query DB (financial audit required) |
| **P2P Transfer** | Instant settlement | Eventual (next day) | Instant debit, next-day settlement |
| **Fraud Scoring** | Wait for ML (200ms) | Use rules only (5ms) | Hybrid: rules (5ms) + async ML |

---

## 11. Summary

This Digital Wallet system handles 500M+ users with 50,000 transactions per second and 99.95% availability. The architecture uses PostgreSQL for strong consistency on balance and transaction ledgers with pessimistic locking to prevent double-spending. Redis cluster provides sub-millisecond cache for balance checks (95% hit rate). Fraud detection uses a hybrid approach: fast rule-based checks (5ms) with async ML scoring (100ms). Kafka-driven notification service ensures push delivery within seconds with exponential backoff retry. Multi-region active-active deployment with automatic DNS failover provides resilience. Every transaction creates an immutable audit trail in balance_ledger, enforcing strict financial controls and compliance.

---

## 12. References

- Apple Pay Technical Architecture: https://developer.apple.com/apple-pay/
- Google Pay Security: https://developers.google.com/pay/api
- Venmo at Scale: https://www.infoq.com/presentations/venmo-architecture/
- Mobile Payment Systems: https://martinfowler.com/articles/patterns-of-distributed-systems/
- PostgreSQL MVCC: https://postgresql.org/docs/current/mvcc.html
- Ledger Design Patterns: https://www.enterpriseintegrationpatterns.com/
- Real-time Fraud Detection: https://www.kaggle.com/code/adeteminrov/fraud-detection-model
- Push Notification Delivery: https://firebase.google.com/docs/cloud-messaging
