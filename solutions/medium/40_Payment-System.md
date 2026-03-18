# System Design: Payment System (Stripe-like)

## 1. Requirements Clarification

### Functional Requirements (FRs)
1. **Payment Processing**: Accept payments via credit cards, debit cards, digital wallets
2. **Transaction Management**: Support one-time payments, recurring charges, refunds
3. **Payment Methods**: Store and manage payment methods securely (PCI compliance)
4. **Webhooks**: Send real-time events to merchant systems (payment confirmed, failed, refunded)
5. **Idempotency**: Support idempotent payment requests to prevent duplicates
6. **Dispute Resolution**: Handle chargebacks and disputes
7. **Settlement**: Batch processing and settlement to merchant accounts
8. **Multi-currency**: Support international payments in multiple currencies
9. **Tax & Compliance**: Calculate and handle taxes, generate compliance reports
10. **Balance & Fees**: Track balances, apply fees, generate payouts

### Non-Functional Requirements (NFRs)
- **Availability**: 99.99% uptime (4 nines) for payment processing
- **Latency**: < 500ms for payment authorization
- **Throughput**: Support 100,000+ transactions/second at peak
- **Scalability**: Horizontal scaling for payment nodes
- **Security**: PCI-DSS Level 1 compliance, encrypt sensitive data at rest/transit
- **Consistency**: Strong consistency for financial transactions (ACID guarantees)
- **Auditability**: Every transaction immutable and fully audited
- **Regulatory**: GDPR, CCPA, KYC/AML compliance

### Out of Scope
- Loan/credit products
- Insurance or financial advisory
- Investment products
- Cryptocurrency handling
- Physical payment terminals (focus on API-based)

---

## 2. Back-of-the-Envelope Estimation

### Scale & Traffic
- **DAU (Daily Active Users)**: 500M merchants + 1B+ end users
- **Peak RPS**: 100,000 TPS (transactions per second)
- **Average RPS**: 30,000 TPS
- **Requests per transaction**: ~5 (authorize, validate, charge, confirm, webhook)
- **Total API RPS**: 150,000-500,000 RPS

### Storage Estimation
- **Transactions per day**: 2.5B transactions (30,000 TPS * 86,400 sec)
- **Per transaction**: ~2 KB (metadata, logs, audit)
- **Daily storage**: 2.5B * 2 KB = 5 TB/day
- **Monthly storage**: ~150 TB
- **Annual storage**: ~1.8 PB (with 3x replication = 5.4 PB)
- **Payment methods**: 500M users * 5 methods avg = 2.5B, ~1 KB each = 2.5 TB

### Bandwidth
- **Upload**: 150,000 RPS * 1 KB avg = 150 GB/s
- **Download**: 150,000 RPS * 0.5 KB = 75 GB/s
- **Total**: ~225 GB/s sustained

### Cache
- **Hot payment methods**: Top 20% of merchants = 100M merchants
  - 100M * 1 KB = 100 GB (Redis cluster)
- **Exchange rates**: ~200 currency pairs, ~1 KB each = 200 KB (update hourly)
- **Merchant configs**: 100M merchants * 500 B = 50 GB (cache hit rate: 90%)

---

## 3. API Design

### Core Endpoints

#### Payment Charge
```
POST /v1/charges
Request:
{
  "amount": 5000,                    // cents
  "currency": "USD",
  "source": "card_token_xxx",        // tokenized card
  "description": "Order #12345",
  "metadata": {"order_id": "12345"},
  "idempotency_key": "unique-key-1"  // prevent duplicates
}

Response:
{
  "id": "ch_1234567890",
  "object": "charge",
  "status": "succeeded",             // succeeded, pending, failed
  "amount": 5000,
  "currency": "USD",
  "source": {
    "id": "card_4242",
    "type": "card",
    "brand": "visa",
    "last4": "4242"
  },
  "created": 1710700000,
  "fee": 145,                        // 2.9% + $0.30
  "net": 4855
}
```

#### Refund
```
POST /v1/charges/{charge_id}/refunds
Request:
{
  "amount": 2500,                    // optional; full refund if omitted
  "reason": "requested_by_customer"  // fraudulent, duplicate, requested_by_customer
}

Response:
{
  "id": "re_1234567890",
  "charge_id": "ch_1234567890",
  "amount": 2500,
  "status": "succeeded",
  "created": 1710700100
}
```

#### Create Payment Method
```
POST /v1/payment_methods
Request:
{
  "type": "card",
  "card": {
    "number": "4242424242424242",
    "exp_month": 12,
    "exp_year": 2025,
    "cvc": "123"
  }
}

Response:
{
  "id": "pm_1234567890",
  "type": "card",
  "card": {
    "brand": "visa",
    "last4": "4242",
    "exp_month": 12,
    "exp_year": 2025"
  },
  "created": 1710700000
}
```

#### Customer Management
```
POST /v1/customers
Request:
{
  "email": "user@example.com",
  "payment_method": "pm_1234567890"
}

Response:
{
  "id": "cus_1234567890",
  "email": "user@example.com",
  "payment_methods": ["pm_1234567890"],
  "created": 1710700000
}
```

#### Setup Recurring Payment
```
POST /v1/subscriptions
Request:
{
  "customer": "cus_1234567890",
  "items": [{"price": "price_monthly_99"}],
  "payment_behavior": "default_incomplete"
}

Response:
{
  "id": "sub_1234567890",
  "customer": "cus_1234567890",
  "status": "active",
  "next_billing": 1713292000,
  "created": 1710700000
}
```

---

## 4. Data Model / Schema Design

### Database Choice: PostgreSQL (primary) + MongoDB (events log)
- **PostgreSQL**: ACID compliance for financial transactions, strong consistency
- **MongoDB**: Event log for audit trail, flexible schema for transaction metadata
- **Redis**: Cache for payment methods, exchange rates, session state

### Core Tables

#### charges
```sql
CREATE TABLE charges (
  id VARCHAR(50) PRIMARY KEY,
  merchant_id BIGINT NOT NULL,
  customer_id BIGINT,
  amount BIGINT NOT NULL,                    -- in smallest unit (cents)
  currency CHAR(3) NOT NULL,
  status VARCHAR(20),                        -- succeeded, pending, failed, refunded
  payment_method_id VARCHAR(50),
  source_ip VARCHAR(45),
  description TEXT,
  idempotency_key VARCHAR(255) UNIQUE,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (merchant_id) REFERENCES merchants(id),
  FOREIGN KEY (payment_method_id) REFERENCES payment_methods(id),
  INDEX idx_merchant_created (merchant_id, created_at),
  INDEX idx_customer (customer_id)
);
```

#### payment_methods
```sql
CREATE TABLE payment_methods (
  id VARCHAR(50) PRIMARY KEY,
  customer_id BIGINT NOT NULL,
  type VARCHAR(20),                          -- card, bank_account, wallet
  card_token VARCHAR(500) NOT NULL ENCRYPTED,
  card_brand VARCHAR(20),                    -- visa, mastercard, amex
  card_last4 CHAR(4),
  card_exp_month INT,
  card_exp_year INT,
  is_default BOOLEAN DEFAULT FALSE,
  billing_address JSONB,
  created_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (customer_id) REFERENCES customers(id),
  INDEX idx_customer (customer_id)
);
```

#### customers
```sql
CREATE TABLE customers (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  email VARCHAR(255) UNIQUE NOT NULL,
  name VARCHAR(255),
  phone VARCHAR(20),
  address JSONB,
  kyc_status VARCHAR(20),                    -- pending, verified, rejected
  kyc_verified_at TIMESTAMP,
  metadata JSONB,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_email (email)
);
```

#### refunds
```sql
CREATE TABLE refunds (
  id VARCHAR(50) PRIMARY KEY,
  charge_id VARCHAR(50) NOT NULL,
  amount BIGINT NOT NULL,
  reason VARCHAR(50),
  status VARCHAR(20),                        -- pending, succeeded, failed
  created_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (charge_id) REFERENCES charges(id),
  INDEX idx_charge (charge_id),
  INDEX idx_created (created_at)
);
```

#### merchant_accounts
```sql
CREATE TABLE merchant_accounts (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  merchant_id BIGINT NOT NULL UNIQUE,
  account_balance BIGINT DEFAULT 0,          -- in cents
  pending_balance BIGINT DEFAULT 0,
  settlement_schedule VARCHAR(50),           -- daily, weekly, monthly
  settlement_delay_days INT,
  fee_percentage DECIMAL(5,2) DEFAULT 2.9,
  fee_fixed BIGINT DEFAULT 30,               -- in cents
  kyc_verified BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (merchant_id) REFERENCES merchants(id),
  INDEX idx_merchant (merchant_id)
);
```

#### transactions_log (audit)
```sql
CREATE TABLE transactions_log (
  id BIGINT PRIMARY KEY AUTO_INCREMENT,
  charge_id VARCHAR(50),
  event_type VARCHAR(50),                    -- charge_created, charge_authorized, charge_captured, refund_initiated
  previous_status VARCHAR(20),
  new_status VARCHAR(20),
  details JSONB,
  created_at TIMESTAMP DEFAULT NOW(),
  INDEX idx_charge (charge_id),
  INDEX idx_created (created_at)
);
```

#### dispute_records
```sql
CREATE TABLE dispute_records (
  id VARCHAR(50) PRIMARY KEY,
  charge_id VARCHAR(50) NOT NULL,
  dispute_reason VARCHAR(100),               -- unauthorized, fraudulent, unrecognized
  dispute_status VARCHAR(20),                -- under_review, won, lost
  evidence JSONB,
  created_at TIMESTAMP DEFAULT NOW(),
  resolved_at TIMESTAMP,
  FOREIGN KEY (charge_id) REFERENCES charges(id),
  INDEX idx_charge (charge_id),
  INDEX idx_status (dispute_status)
);
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────────────┐
│                        Client Applications                        │
│              (Web, Mobile, Server-to-Server)                     │
└────────────┬─────────────────────────────────────────────────────┘
             │
┌────────────▼──────────────────────────────────────────────────────┐
│                    API Gateway & Rate Limiting                     │
│            (Load Balancer, Auth, Request Validation)              │
└────────────┬──────────────────────────────────────────────────────┘
             │
      ┌──────┴───────────┬─────────────────┬──────────────────┐
      │                  │                 │                  │
┌─────▼──────┐  ┌────────▼─────┐  ┌───────▼──────┐  ┌───────▼──────┐
│  Payment    │  │ Customer     │  │ Refund       │  │ Webhook      │
│  Service    │  │ Service      │  │ Service      │  │ Service      │
│  (Charge)   │  │ (Manage PM)  │  │ (Refunds)    │  │ (Dispatch)   │
└─────┬──────┘  └────────┬─────┘  └───────┬──────┘  └───────┬──────┘
      │                  │                 │                  │
      └──────────────────┼─────────────────┼──────────────────┘
                         │
              ┌──────────▼──────────────┐
              │   Core Service Layer    │
              │                        │
              │ • Transaction Manager  │
              │ • Payment Orchestrator │
              │ • Risk & Fraud Engine  │
              │ • Settlement Engine    │
              └──────────┬─────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
  ┌─────▼─────┐  ┌──────▼──────┐  ┌─────▼──────┐
  │ PostgreSQL │  │   Redis     │  │  MongoDB   │
  │  (Primary) │  │   (Cache)   │  │  (Events)  │
  │            │  │             │  │            │
  │ • Charges  │  │ • Payment   │  │ • Audit    │
  │ • Customers│  │   Methods   │  │   Log      │
  │ • Refunds  │  │ • Sessions  │  │ • Timeline │
  │ • Merchants│  │ • Rates     │  │            │
  └────────────┘  └─────────────┘  └────────────┘
        │                │                │
        └────────────────┼────────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
  ┌─────▼─────┐  ┌──────▼──────┐  ┌─────▼──────┐
  │ Payment    │  │ Settlement  │  │ Dispute &  │
  │ Processor  │  │ Batch Job   │  │ Chargeback │
  │ Integration│  │ (Daily 2am) │  │ Processor  │
  │            │  │             │  │            │
  │ Stripe/    │  │ • Aggregate │  │ • Listen   │
  │ Paypal     │  │ • Balance   │  │   to Bank  │
  │ Square     │  │ • Payout    │  │ • Respond  │
  └────────────┘  └─────────────┘  └────────────┘
        │
  ┌─────▼──────────────────────┐
  │  Financial Institutions     │
  │  (Banks, Card Networks)     │
  └────────────────────────────┘
```

### Component Table

| Component | Technology | Purpose | Notes |
|-----------|-----------|---------|-------|
| API Gateway | Nginx/Envoy | Request routing, rate limiting, auth | 100k RPS capacity |
| Payment Service | Java/Go microservice | Process charges, authorize | 10k RPS per instance |
| Payment Processor Bridge | Adapter pattern | Route to multiple processors | Stripe, PayPal, Square |
| Transaction Manager | Saga pattern | Distributed transaction orchestration | Ensure consistency |
| Risk Engine | Python/ML service | Fraud detection, velocity checks | Real-time scoring |
| Settlement Engine | Batch processor | Daily payouts to merchants | Scheduled job |
| Cache Layer | Redis Cluster | Store payment methods, rates, sessions | 300 GB capacity |
| Primary DB | PostgreSQL Cluster | ACID transactions, strong consistency | Read replicas for reporting |
| Audit Log | MongoDB Sharded | Immutable event log | Time-series collection |
| Message Queue | Kafka | Async event processing, webhooks | 1M events/sec capacity |
| Webhook Service | Go microservice | Deliver events to merchants | Retry with exponential backoff |

### Core Workflow with Mermaid Sequence Diagram

```mermaid
sequenceDiagram
    actor Client
    participant API as API Gateway
    participant PaySvc as Payment Service
    participant TxnMgr as Transaction Manager
    participant RiskEng as Risk & Fraud Engine
    participant Processor as Payment Processor
    participant PrimaryDB as PostgreSQL
    participant Cache as Redis Cache
    participant MsgQueue as Message Queue
    participant WebhookSvc as Webhook Service
    participant MerchantServer as Merchant Server

    Client->>API: POST /v1/charges (idempotency_key: xyz)
    API->>PaySvc: Validate request, extract details

    PaySvc->>Cache: Check idempotency_key cache
    alt Duplicate detected
        Cache-->>PaySvc: Found existing charge
        PaySvc-->>Client: Return cached response (200 OK)
    else New request
        PaySvc->>TxnMgr: Start transaction
        TxnMgr->>PrimaryDB: BEGIN (isolation level: SERIALIZABLE)

        PaySvc->>RiskEng: Score transaction (amount, velocity, country)
        RiskEng-->>PaySvc: Risk score + recommendation

        alt High risk detected
            PaySvc->>PrimaryDB: INSERT charge (status: declined)
            PaySvc-->>Client: 402 Payment Required (declined)
        else Approved
            PaySvc->>PaySvc: Tokenize card (PCI compliance)
            PaySvc->>Processor: Authorize payment (tokenized card, amount)
            Processor-->>PaySvc: Auth response (approval_code, processing_fee)

            alt Authorization succeeded
                PaySvc->>PrimaryDB: INSERT charge (status: succeeded)
                PaySvc->>PrimaryDB: INSERT transaction_log (event: charge_authorized)
                PaySvc->>Cache: SET idempotency_key -> charge_id (TTL: 24h)

                TxnMgr->>PrimaryDB: COMMIT
                PaySvc-->>Client: 200 OK (charge_id, status: succeeded)

                PaySvc->>MsgQueue: Publish event (charge.created, charge.succeeded)
                MsgQueue-->>WebhookSvc: Consume event
                WebhookSvc->>MerchantServer: POST /webhooks (charge data)
                MerchantServer-->>WebhookSvc: 200 OK (idempotent)
                WebhookSvc->>PrimaryDB: Log webhook delivery

            else Authorization failed
                PaySvc->>PrimaryDB: INSERT charge (status: failed, error_code)
                TxnMgr->>PrimaryDB: COMMIT
                PaySvc-->>Client: 402 Payment Required (reason: declined_by_processor)

                PaySvc->>MsgQueue: Publish event (charge.failed)
                MsgQueue-->>WebhookSvc: Consume event
                WebhookSvc->>MerchantServer: POST /webhooks (charge failed data)
            end
        end
    end
```

### Workflow Steps

1. **Request Validation**: API Gateway validates request format, rate limiting, API key authentication
2. **Idempotency Check**: Payment Service queries Redis for idempotency_key to prevent duplicate charges
3. **Risk Scoring**: Async call to Risk Engine for fraud detection (velocity, geolocation, amount anomalies)
4. **Database Transaction**: Begin SERIALIZABLE transaction in PostgreSQL
5. **Card Tokenization**: Sensitive card data tokenized by payment processor (never stored plainly)
6. **Authorization**: Call payment processor (Stripe, PayPal) with tokenized card
7. **Database Commit**: Insert charge record and audit log on success
8. **Cache Idempotency**: Store idempotency_key in Redis with 24-hour TTL
9. **Event Publishing**: Emit charge.succeeded/charge.failed to Kafka message queue
10. **Webhook Delivery**: Webhook Service consumes events and delivers to merchant endpoints with retry logic
11. **Response**: Return charge object with ID and status to client

---

## 6. Deep Dive

### Component 1: Risk & Fraud Detection Engine

#### Fraud Detection Strategy

```
Risk Score Calculation (0-100):
├─ Card Velocity (0-30): How many charges with this card in last hour
├─ Merchant Velocity (0-20): How many customers charged this merchant today
├─ Geolocation Anomaly (0-20): Is card used in unlikely location
├─ Amount Anomaly (0-15): Is amount unusual for this customer
├─ Device Fingerprint (0-15): Is device known/trusted
└─ Blacklist Check (0-30): Is card/merchant/customer blacklisted

Decision Logic:
- Score < 30: Auto-approve
- Score 30-70: Require 3D Secure or additional verification
- Score > 70: Auto-decline or hold for manual review
```

#### Trade-offs

| Approach | Pros | Cons | When to Use |
|----------|------|------|------------|
| **ML-based (Real-time)** | High accuracy, adaptive | Expensive, complex, needs training data | High volume (100k+ TPS) |
| **Rule-based (Thresholds)** | Fast, transparent, debuggable | Lower accuracy, requires manual tuning | Startup/Medium volume |
| **Hybrid (ML + Rules)** | Balanced accuracy & performance | Operational complexity | Production systems |
| **3rd Party (Kount/Sift)** | Outsourced, updated models | Vendor lock-in, latency | Budget allows, lower risk |

**Choice: Hybrid approach with ensemble of ML models + fallback rules**

### Component 2: Settlement & Payout Engine

#### Settlement Workflow

```
Daily Settlement (2 AM UTC):
1. Query charges from previous day
2. Group by merchant, sum amounts
3. Calculate fees:
   - Processing fee: 2.9% + $0.30 per transaction
   - Platform fee: 0.5% (for subscription merchants)
4. Calculate net payout: Total - fees - reserves - chargebacks
5. Apply reserve policy: Hold 5% for 14 days (chargeback window)
6. Generate settlement batches (max 10M per batch)
7. Send ACH/SEPA transfer to merchant banks
8. Create settlement record with full audit trail
9. Publish settlement.completed event
```

#### Reserve & Payout Policy

| Scenario | Reserve % | Hold Period | Rationale |
|----------|-----------|-------------|-----------|
| New merchant (<30 days) | 25% | 30 days | High chargeback risk |
| Medium risk | 10% | 14 days | Industry standard |
| Low risk (>1yr, <0.5% disputes) | 5% | 7 days | Chargeback window |
| High-risk industry (travel) | 20% | 21 days | Extended protection |

#### Trade-offs

| Approach | Pros | Cons | When to Use |
|----------|------|------|------------|
| **Batch Settlement (Daily)** | Efficient, aggregated, cost-effective | 1-day delay for merchants | Standard for payment systems |
| **Real-time Settlement** | Instant payouts, better UX | Higher operational costs, ACH fees | Premium merchants only |
| **Tiered Settlement** | Flexible, risk-adjusted | Complex business logic | Enterprise platforms |
| **Marketplace Holds** | Protects platform from chargebacks | Reduces merchant satisfaction | High-risk verticals |

**Choice: Tiered daily settlement with per-merchant hold policies**

### Component 3: Idempotency & Idempotent Request Handling

#### Idempotency Key Strategy

```
Idempotency Table (Redis + PostgreSQL):

Redis: Fast path for recent requests (< 1 hour)
├─ Key: "idempotency:{merchant_id}:{idempotency_key}"
├─ Value: {"charge_id": "ch_123", "status": "succeeded", "timestamp": 1710700000}
└─ TTL: 1 hour

PostgreSQL: Long-term storage (24 hours)
├─ idempotency_key (unique)
├─ charge_id (reference)
├─ merchant_id
├─ request_hash (SHA256 of request body)
├─ response_body (stored as JSON)
└─ created_at

Logic:
1. Client sends: POST /v1/charges {amount, currency, source, idempotency_key: "key123"}
2. Server checks Redis: MGET idempotency:merchant123:key123
3. If hit: Return cached response immediately (200)
4. If miss: Query PostgreSQL for idempotency_key (in case cache expired)
5. If found: Return stored response (200, ensures idempotence)
6. If new: Process charge normally, store in both Redis + PostgreSQL
7. Return response (201 Created)

Request Hash Verification:
- Hash = SHA256({amount, currency, source})
- If request_hash != stored_hash: Return 400 (request body changed)
- Prevents accidental reuse with different amounts
```

#### Trade-offs

| Approach | Pros | Cons | When to Use |
|----------|------|------|------------|
| **Redis only** | Fast, simple | Data loss on crash, limited TTL | Low-value txns |
| **PostgreSQL only** | Durable, queryable | Higher latency | Accuracy-critical |
| **Redis + PostgreSQL (Dual-write)** | Best of both, audit trail | Operational complexity | Production financial systems |
| **Event Sourcing** | Complete history, replay | Storage overhead, complexity | Complex workflows |

**Choice: Redis (hot path 1h) + PostgreSQL (long-term 24h) with request hash validation**

---

## 7. Scalability & Performance

### Horizontal Scaling

#### Payment Service (Stateless)
```
Per instance capacity: 10,000 TPS
Required instances for 100k TPS: 10 instances

Scaling strategy:
- Auto-scale based on CPU utilization (>70%) or RPS (>9000)
- Scale down if avg RPS < 2000 for 5 minutes
- Min replicas: 3 (high availability)
- Max replicas: 50 (cost control)
- Use round-robin load balancing
```

#### Database Scaling

**PostgreSQL (Primary - Charges, Customers)**
```
Write scaling: Master-Slave replication
├─ Master (Primary): All writes, 5k TPS capacity
├─ Read Replica 1: Reporting queries
├─ Read Replica 2: Analytics/backups
└─ Failover: Automatic with pgBouncer

Sharding for extreme scale (100k+ TPS):
├─ Shard by merchant_id (hash % N)
├─ N = 16 shards initially (can grow to 256)
├─ Each shard handles 6,250 TPS
└─ Consistent hash for repartitioning

Connection pooling:
- PgBouncer: 10k connections per shard
- Statement-level pooling
- 5s idle timeout
```

**Redis Cluster (Cache)**
```
Architecture: 16-node Redis cluster
├─ Each node: ~20 GB RAM
├─ Total capacity: 320 GB
├─ Replication factor: 2 (failover)
└─ Eviction policy: LRU when full (99% hit rate target)

Sharding:
├─ Hash slots: 16,384 total
├─ Each node manages: 1,024 slots + replica
└─ Allows consistent read/write distribution
```

**MongoDB (Audit Log)**
```
Sharding by charge_id
├─ Collections: transactions_log, disputes
├─ TTL index: Auto-expire audit logs after 7 years
└─ Retention: Full transaction history
```

### Query Optimization

#### Charge Lookup (Hot Path)
```sql
-- FAST: indexed by PK
SELECT * FROM charges WHERE id = 'ch_123';
-- Expected: <1ms, 1 index seek

-- SLOWER: Reporting query, must scan
SELECT merchant_id, COUNT(*), SUM(amount)
FROM charges
WHERE created_at >= NOW() - INTERVAL '1 day'
GROUP BY merchant_id;
-- Solution: Materialized view updated hourly
```

#### Idempotency Check (Critical)
```lua
-- Redis Lua script (atomic, prevents race conditions)
local key = KEYS[1]  -- idempotency:{merchant}:{key}
local existing = redis.call('GET', key)

if existing then
    return existing  -- Charge already exists
else
    redis.call('SETEX', key, 3600, ARGV[1])  -- Store response, 1h TTL
    return nil  -- New request, proceed
end
```

### Caching Strategy

| Data | Cache | TTL | Hit Rate | Justification |
|------|-------|-----|----------|---|
| Payment Methods | Redis | 1 hour | 95% | Frequently accessed, slow DB lookup |
| Exchange Rates | Redis | 1 hour | 99% | Rarely changes, used on every international txn |
| Merchant Config | Redis | 24 hours | 90% | Static, accessed on every charge |
| Idempotency Keys | Redis | 1 hour | 80% | Prevents duplicate charges |
| Customer Profiles | Redis | 30 min | 70% | Used for risk scoring |
| Charge Details | PostgreSQL | - | 100% | ACID required, not cached |

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Mitigation

| Failure Scenario | Impact | Detection | Recovery | RTO | Notes |
|------------------|--------|-----------|----------|-----|-------|
| Payment Processor Outage | Charges fail | 5s timeout | Retry queue, circuit breaker | 30s | Queue failed charges, replay when available |
| PostgreSQL Master Failure | All writes blocked | Heartbeat lost | Auto-failover to replica (pgBouncer) | 10-30s | Requires streaming replication |
| Redis Cache Crash | Cache miss spike | Health check fails | Auto-restart container | 5s | Graceful cache miss, fallback to DB |
| API Gateway Down | All requests fail | Health check | Failover to backup region | 1m | Multi-region deployment |
| Network Partition | Distributed consensus broken | No heartbeat | Isolate minority partition | Varies | Prevent split-brain with Raft |
| Webhook Service Failure | Events not delivered | 3 failed retries | Retry queue with exponential backoff | 30m | Persist failed webhooks in DB |
| Fraud Engine Timeout | Risk scoring blocked | 1s timeout | Default to medium risk, approve | 1s | Degrade gracefully, don't block payment |

### Durability Guarantees

```
Payment Transaction Durability:

1. Write-ahead Logging (WAL)
   └─ PostgreSQL writes change to disk before applying

2. Replication
   └─ Master waits for replica ACK before confirming
   └─ Sync replication: durability_level = synchronous

3. Audit Trail
   └─ Every charge also written to MongoDB audit log
   └─ MongoDB with majority write concern (3-node replica set)

4. Backup & Recovery
   └─ Daily full backups to S3
   └─ Point-in-time recovery (PITR) enabled
   └─ Test recovery weekly

Guarantee: Zero transaction loss (even with simultaneous failures)
RPO: 0 (no data loss)
RTO: <30s (failover + restart)
```

### Consistency Model

```
Strong consistency for financial transactions:

Payment Processing:
├─ Isolation Level: SERIALIZABLE (PostgreSQL)
├─ Conflict Resolution: Fail on conflict (pessimistic locking)
└─ Guarantee: No race conditions on same charge

Distributed Transactions (Charge + Settlement):
├─ Pattern: Saga pattern with compensating transactions
├─ Implementation: Outbox pattern
│  ├─ 1. Insert charge + outbox entry (same transaction)
│  ├─ 2. Commit to PostgreSQL (atomic)
│  ├─ 3. Poll outbox, publish to Kafka
│  └─ 4. Consumer acks message
└─ Guarantee: Eventual consistency within 5 minutes

Constraints:
- No distributed consensus needed for single-merchant charges
- Settlement uses 2-phase commit for multi-party transfers
- Disputes use "last write wins" with manual review
```

### Availability

```
Target: 99.99% availability (52 minutes downtime per year)

Architecture:
├─ Multi-region deployment (3 regions: us-east-1, eu-west-1, ap-southeast-1)
├─ Active-active: All regions handle traffic
├─ Failover: DNS health check + automatic route to healthy region
├─ Database: Cross-region replication (eventual consistency)
└─ Cache: Regional Redis clusters

Health Checks:
├─ API: Liveness probe every 10s (K8s)
├─ Database: Connection pool + query timeout
├─ External Services: Circuit breaker (fail after 5 consecutive failures)
└─ Business: Monitor transaction success rate (alert if <99%)

Incident Response:
├─ Automatic: Circuit breaker, retry queue
├─ Manual: On-call engineer paged after 5 minutes
└─ Post-mortem: Root cause analysis within 24 hours
```

---

## 9. Monitoring & Observability

### Key Metrics

| Category | Metric | Target | Alert Threshold | Collection |
|----------|--------|--------|-----------------|------------|
| **Throughput** | Transactions/sec | 100k TPS | <90k TPS | Prometheus counter |
| **Latency** | p50 charge latency | 100ms | >200ms | Histogram |
| | p99 charge latency | 500ms | >1s | Histogram |
| **Error Rate** | Failed transactions % | <0.1% | >0.2% | Error counter |
| | Processor decline rate | 2-3% | >5% | Counter |
| **Success Rate** | Authorization success | >99% | <98% | Counter |
| **Cache** | Hit rate (Redis) | 90% | <85% | Counter |
| | Eviction rate | <1/sec | >10/sec | Counter |
| **Database** | Query latency p95 | 50ms | >100ms | Histogram |
| | Connection pool usage | 50% | >80% | Gauge |
| | Replication lag | <1s | >5s | Gauge |
| **Business** | Merchant settlement delay | 1-2 days | >3 days | Gauge |
| | Dispute rate | <0.1% | >0.5% | Rate |
| | Chargeback rate | <0.05% | >0.1% | Rate |

### Logging & Tracing

#### Structured Logging
```json
{
  "timestamp": "2026-03-17T10:30:45.123Z",
  "level": "INFO",
  "service": "payment-service",
  "trace_id": "550e8400-e29b-41d4-a716-446655440000",
  "span_id": "f4d6d3a7-1234-5678",
  "merchant_id": "mer_123",
  "charge_id": "ch_456",
  "event": "charge_authorized",
  "amount": 5000,
  "currency": "USD",
  "processor": "stripe",
  "duration_ms": 250,
  "status": "succeeded"
}
```

#### Distributed Tracing
- **Tool**: Jaeger/Zipkin
- **Trace Sample Rate**: 10% of transactions (100% for errors)
- **Span Context**: Propagate trace_id across services
- **Latency Breakdown**:
  - API Gateway: 10ms
  - Risk Engine: 50ms
  - Processor Call: 150ms
  - Database: 30ms
  - Total: 250ms

#### Alerting Rules
```yaml
PaymentLatencyHigh:
  expr: histogram_quantile(0.99, charge_latency_ms) > 1000
  for: 5m
  severity: critical
  action: page oncall engineer

TransactionErrorRateHigh:
  expr: rate(transaction_errors[5m]) / rate(transactions[5m]) > 0.002
  for: 2m
  severity: critical
  action: page oncall engineer

ProcessorOutage:
  expr: processor_availability < 0.95
  for: 1m
  severity: high
  action: slack alert + page

DatabaseReplicationLag:
  expr: replication_lag_seconds > 10
  for: 2m
  severity: warning
  action: page database team
```

---

## 10. Trade-offs & Alternatives

### Architecture Decisions

| Decision | Chosen | Alternative 1 | Alternative 2 | Rationale |
|----------|--------|---|---|--|
| **Primary DB** | PostgreSQL (ACID) | MongoDB (flexible) | CockroachDB (distributed) | Financial data requires strong consistency; PostgreSQL is mature, PCI-compliant |
| **Idempotency** | Redis + PostgreSQL | Event Sourcing | Tuple space | Dual-write gives fast path (Redis) + durability (PostgreSQL); Event Sourcing adds complexity |
| **Settlement** | Batch daily | Real-time payout | On-demand | Daily batch balances cost/speed; real-time too expensive for $0.30 per charge |
| **Fraud Detection** | ML + Rules | 3rd party service | Rule-based only | In-house control + accuracy; 3rd party adds vendor risk |
| **Payment Router** | Direct integration | Payment-as-a-Service | Custom abstraction | Multiple processors for resilience; avoids single vendor lock-in |
| **Message Queue** | Kafka | RabbitMQ | AWS SQS | Kafka handles throughput (1M events/sec); auditable event log needed for compliance |
| **Webhook Delivery** | Async w/ retries | Sync webhooks | Event streaming | Async prevents blocking; retries handle transient failures |
| **Cache Invalidation** | TTL-based | Event-driven | Write-through | TTL simpler; event-driven adds coupling; write-through not viable at this scale |

### Cost vs. Performance Trade-offs

| Component | Cost Optimization | Performance Optimization | Chosen |
|-----------|-------------------|--------------------------|--------|
| **PostgreSQL** | Shared RDS (lower cost) | Dedicated instance + read replicas | Dedicated replicas |
| **Redis** | Smaller cluster (10GB) | Large cluster (300GB) | Large cluster |
| **Compute** | Spot instances (auto-discard) | Reserved instances (guaranteed) | Reserved (financial criticality) |
| **Backups** | Monthly backups | Daily + PITR | Daily + PITR |
| **Multi-region** | Single region | 3 regions active | 3 regions (99.99% SLA) |
| **Risk Detection** | Rule-based | Real-time ML | Hybrid ML + rules |

---

## 11. Summary

This Payment System design handles 100,000+ transactions per second with 99.99% availability and zero financial transaction loss. The architecture combines PostgreSQL for strong consistency, Redis for high-speed idempotency checks, and Kafka for reliable event distribution. Idempotent request handling via dual-layer caching (Redis + PostgreSQL) prevents duplicate charges even under network failures. Risk & fraud detection uses hybrid ML + rules for real-time decision making under 500ms latency. Daily settlement with tiered hold policies balances merchant satisfaction with platform protection against chargebacks. Multi-region deployment, comprehensive monitoring with distributed tracing, and automated failover mechanisms ensure reliability and observability at financial-grade standards.

---

## 12. References

- Stripe Architecture: https://stripe.com/en-ca/blog/scaling-payment-infrastructure
- Building Reliable Payment Systems: https://www.postgresql.org/about/news/postgresql-in-financial-services/
- Designing Payment Processing at Lyft: https://eng.lyft.com/
- ACID Compliance in Payments: https://research.google/pubs/pubpage/?id=6129/
- Idempotency Best Practices: https://en.wikipedia.org/wiki/Idempotence
- Redis Streams for Event Processing: https://redis.io/docs/data-types/streams/
- Settlement Engine Design: https://www.section.io/blog/payment-settlement/
- PCI-DSS Compliance: https://www.pcisecuritystandards.org/
