# System Design: UPI (Unified Payments Interface)

## 1. Requirements Clarification

### Functional Requirements (FRs)
- Users can send money to recipients using UPI ID (handle@bankname)
- Receive money from other UPI users
- Check account balance
- View transaction history
- Link bank accounts and manage them
- Generate and scan QR codes for payments
- Request money from other users
- Set transaction limits and security
- Receive real-time notifications
- Support peer-to-peer (P2P) and merchant payments

### Non-Functional Requirements (NFRs)
- Transaction latency: <5 seconds from initiation to completion
- Availability: 99.99% (maximum 52 minutes downtime/year)
- Support 500M DAU with 10M transactions/day (peak: 200K TPS)
- Data durability: 100% (no transaction loss)
- Settlement within 30 minutes
- Support multiple currencies (initially INR)
- Fraud detection with <0.1% false positive rate
- Regulatory compliance (RBI, NPCI guidelines)

### Out of Scope
- Bill payments and utility provider integration
- Insurance and investment products
- Loan origination
- Complex analytics (covered separately)
- Mobile app development
- International transfers (cross-border)

---

## 2. Back-of-the-Envelope Estimation

### Scale
- **DAU (Daily Active Users)**: 500M
- **Transactions per day**: 10M
- **Peak TPS (Transactions Per Second)**: 200K (during peak hours)
- **Average transaction value**: 500 INR (~6 USD)
- **Daily transaction volume**: 10M × 500 = **5 billion INR (~63M USD/day)**

### Storage
- **Per transaction record**: ~1KB
  - Transaction ID, sender/receiver, amount, timestamp, status
- **Annual transaction storage**: 10M/day × 365 × 1KB = **3.65TB/year**
- **5-year retention**: ~18.25TB
- **User profiles** (500M users × 500 bytes): 250GB
- **Total storage**: ~19TB (with 3x replication = 57TB)

### Bandwidth
- **Transaction initiation**: 200K TPS × 500 bytes = **100MB/s**
- **Settlement notifications**: 200K TPS × 100 bytes = **20MB/s**
- **Total**: ~120MB/s peak

### Database Transactions
- **Write-heavy**: Each transaction = 2-3 DB writes (sender ledger, receiver ledger, transaction log)
- **200K TPS × 3 writes** = 600K database operations/sec
- **Distributed database required** (PostgreSQL sharding or NoSQL)

---

## 3. API Design

### REST/gRPC Endpoints

#### POST /transactions/send (Send Money)
```
Request:
{
  "recipient_upi_id": "user123@bank",
  "amount": 1000,
  "currency": "INR",
  "description": "Rent payment",
  "device_id": "device_abc123",
  "gps_location": {"lat": 28.6139, "lng": 77.2090},
  "pin": "encrypted_pin"
}

Response:
{
  "status": "success",
  "transaction_id": "TXN123456789",
  "timestamp": "2026-03-17T10:30:15Z",
  "recipient_name": "John Doe",
  "amount": 1000,
  "currency": "INR",
  "status_code": "PENDING"
}

Status Codes:
- 200: Success (PENDING)
- 201: Transaction initiated
- 400: Invalid recipient/amount
- 403: Insufficient balance / transaction limit exceeded
- 429: Rate limited
- 503: Service unavailable
```

#### POST /transactions/request (Request Money)
```
Request:
{
  "payer_upi_id": "user456@bank",
  "amount": 500,
  "currency": "INR",
  "description": "Movie tickets reimbursement",
  "expiry_hours": 24
}

Response:
{
  "status": "success",
  "request_id": "REQ123456789",
  "status_code": "PENDING",
  "created_at": "2026-03-17T10:30:15Z",
  "expires_at": "2026-03-18T10:30:15Z"
}
```

#### GET /transactions/history (View History)
```
Request:
  GET /transactions/history?page=1&limit=20&sort=recent
  Authorization: Bearer {user_token}

Response:
{
  "status": "success",
  "transactions": [
    {
      "transaction_id": "TXN123456789",
      "type": "sent",  // sent, received, request
      "recipient_upi_id": "user123@bank",
      "amount": 1000,
      "currency": "INR",
      "status": "success",
      "timestamp": "2026-03-17T10:30:15Z"
    }
  ],
  "pagination": {"page": 1, "limit": 20, "total": 5000}
}
```

#### GET /account/balance (Check Balance)
```
Request:
  GET /account/balance
  Authorization: Bearer {user_token}

Response:
{
  "status": "success",
  "available_balance": 50000,
  "pending_amount": 1000,  // In-flight transactions
  "currency": "INR",
  "last_updated": "2026-03-17T10:30:15Z"
}
```

#### POST /qr/generate (Generate QR Code)
```
Request:
{
  "upi_id": "user@bank",
  "name": "John Doe",
  "amount": 100,  // optional, static amount
  "description": "Payment for goods"
}

Response:
{
  "status": "success",
  "qr_code_url": "data:image/png;base64,...",
  "upi_string": "upi://pay?pa=user@bank&pn=JohnDoe&am=100&tn=Payment"
}
```

---

## 4. Data Model / Schema Design

### Database Choice: **PostgreSQL (Sharded) + Redis + Kafka**
- **PostgreSQL**: Primary ledger (ACID transactions)
- **Redis**: Real-time balance cache, session management
- **Kafka**: Event streaming for settlement, notifications, analytics

### Schema

#### PostgreSQL: Users Table
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  upi_id VARCHAR(50) UNIQUE NOT NULL,  -- user@bank
  phone_number VARCHAR(20) UNIQUE NOT NULL,
  email VARCHAR(100),
  full_name VARCHAR(100) NOT NULL,
  kyc_status VARCHAR(20) DEFAULT 'pending',  -- pending, verified, rejected
  kyc_document_id VARCHAR(100),  -- Aadhaar, PAN
  daily_limit BIGINT DEFAULT 100000,  -- 1L INR default
  monthly_limit BIGINT DEFAULT 1000000,  -- 10L INR default
  created_at TIMESTAMP NOT NULL DEFAULT now(),
  updated_at TIMESTAMP NOT NULL DEFAULT now(),
  is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_upi_id ON users(upi_id);
CREATE INDEX idx_phone ON users(phone_number);
```

#### PostgreSQL: Bank Accounts Table
```sql
CREATE TABLE bank_accounts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  account_number VARCHAR(50) UNIQUE NOT NULL,
  ifsc_code VARCHAR(20) NOT NULL,
  bank_name VARCHAR(100) NOT NULL,
  account_holder_name VARCHAR(100) NOT NULL,
  is_primary BOOLEAN DEFAULT FALSE,
  is_verified BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP NOT NULL DEFAULT now(),
  CONSTRAINT one_primary_per_user UNIQUE (user_id, is_primary) WHERE is_primary = TRUE
);

CREATE INDEX idx_user_primary ON bank_accounts(user_id, is_primary);
```

#### PostgreSQL: Ledger (Sharded Table)
```sql
-- Sharded by user_id (hash-based partitioning)
CREATE TABLE ledgers (
  id BIGSERIAL PRIMARY KEY,
  user_id UUID NOT NULL,
  transaction_id VARCHAR(50) UNIQUE NOT NULL,
  transaction_type VARCHAR(20) NOT NULL,  -- debit, credit, reversal
  amount BIGINT NOT NULL,  -- in paise (1 INR = 100 paise)
  balance_before BIGINT NOT NULL,
  balance_after BIGINT NOT NULL,
  description TEXT,
  related_upi_id VARCHAR(50),
  status VARCHAR(20) DEFAULT 'pending',  -- pending, success, failed, reversed
  created_at TIMESTAMP NOT NULL DEFAULT now(),
  CONSTRAINT positive_amount CHECK (amount > 0)
) PARTITION BY HASH (user_id);

-- Create 256 partitions for distribution
CREATE INDEX idx_user_time ON ledgers(user_id, created_at DESC);
CREATE INDEX idx_transaction ON ledgers(transaction_id);
```

#### PostgreSQL: Transactions Table (OLAP)
```sql
CREATE TABLE transactions (
  id VARCHAR(50) PRIMARY KEY,
  sender_user_id UUID REFERENCES users(id),
  receiver_user_id UUID REFERENCES users(id),
  sender_upi_id VARCHAR(50) NOT NULL,
  receiver_upi_id VARCHAR(50) NOT NULL,
  amount BIGINT NOT NULL,  -- in paise
  currency VARCHAR(10) DEFAULT 'INR',
  description TEXT,
  status VARCHAR(20) DEFAULT 'pending',  -- pending, success, failed, reversed
  initiated_at TIMESTAMP NOT NULL,
  completed_at TIMESTAMP,
  failure_reason TEXT,
  device_id VARCHAR(100),
  gps_location POINT,  -- PostGIS for location
  CONSTRAINT both_users_exist CHECK (sender_user_id != receiver_user_id)
);

CREATE INDEX idx_sender_time ON transactions(sender_user_id, initiated_at DESC);
CREATE INDEX idx_receiver_time ON transactions(receiver_user_id, initiated_at DESC);
CREATE INDEX idx_status_time ON transactions(status, initiated_at DESC);
-- Partitioned by date for quick purging
```

### Redis Data Structure
```
KEY: balance:{user_id}
VALUE: {
  "available": 50000,
  "pending": 1000,
  "currency": "INR",
  "last_updated": 1234567890
}
TTL: 300 seconds (5 minutes)

KEY: daily_spent:{user_id}:{YYYY-MM-DD}
VALUE: 500000
TTL: 86400 seconds (24 hours)

KEY: transaction:{txn_id}
VALUE: {
  "status": "pending",
  "sender": "user1@bank",
  "amount": 1000,
  "initiated_at": 1234567890
}
TTL: 3600 seconds (1 hour)

KEY: session:{session_token}
VALUE: {user_id, permissions}
TTL: 86400 seconds (24 hours)

KEY: request_token:{user_id}
VALUE: Rate limit counter
TTL: 60 seconds
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌────────────────────────────────┐
│   UPI Client Apps / Web        │
│  (Phone, Browser, Merchant QR) │
└────────────────────┬───────────┘
                     │
        ┌────────────▼────────────┐
        │   API Gateway / TLS     │
        │ (Request validation)    │
        └────────────┬────────────┘
                     │
    ┌────────────────┼────────────────┐
    │                │                │
┌───▼──┐         ┌───▼──┐        ┌───▼──┐
│Server│         │Server│        │Server│
│  1   │         │  2   │        │  3   │
└───┬──┘         └───┬──┘        └───┬──┘
    │                │              │
    └────────────────┼──────────────┘
                     │
    ┌────────────────┼──────────────────┐
    │                │                  │
┌───▼────┐    ┌──────▼──────┐    ┌──────▼───┐
│ Redis  │    │ PostgreSQL  │    │ Kafka    │
│ Cache  │    │  Ledger DB  │    │ Event    │
│(Balance)   │ (Sharded)   │    │  Stream  │
└────────┘    └─────────────┘    └──────────┘
                     │
         ┌───────────┴────────────┐
         │                        │
    ┌────▼────┐           ┌──────▼──┐
    │HDFS / S3│           │ Batch   │
    │Ledger   │           │ Settle  │
    │Archival │           │ Job     │
    └─────────┘           └─────────┘
                               │
                           ┌───▼──┐
                           │Banks │
                           │(NEFT)│
                           └──────┘
```

### Component Table

| Component | Purpose | Technology | Scaling |
|-----------|---------|-----------|---------|
| API Gateway | TLS, validation, rate limiting | Nginx / Kong | Layer 7 |
| Payment Servers | Transaction processing | Go / Rust | Stateless, horizontal scale |
| Redis Cache | Real-time balance | Redis Cluster | Sharding by user_id |
| PostgreSQL Ledger | ACID transactions | PostgreSQL 14+, sharded | 256 hash partitions |
| Kafka Streams | Event processing | Kafka + Streams API | Topic partitions |
| Settlement Jobs | Batch settlement to banks | Spark / Airflow | Daily execution |
| Fraud Detection | ML-based anomaly detection | Python + scikit-learn | Real-time scoring |
| Notification Service | Push/SMS/Email | Firebase Cloud Messaging | Async queue |

### Core Workflow

```mermaid
sequenceDiagram
    participant User as User A
    participant App as Mobile App
    participant API as Payment Server
    participant Redis as Redis Cache
    participant DB as PostgreSQL Ledger
    participant Kafka as Kafka
    participant Settlement as Settlement Job

    User->>App: Initiates payment to User B
    activate App
    App->>App: Validate amount, recipient
    App->>API: POST /transactions/send (with PIN)
    deactivate App

    activate API
    API->>API: Decrypt PIN, validate
    API->>Redis: GET balance:user_a
    activate Redis
    Redis-->>API: balance=50000
    deactivate Redis

    alt Sufficient balance
        API->>DB: BEGIN TRANSACTION
        activate DB

        API->>DB: SELECT * FROM users WHERE user_id=user_a FOR UPDATE
        DB-->>API: User data (with row lock)

        API->>DB: INSERT INTO ledgers (user_a, -1000, debit, pending)
        DB-->>API: Ledger entry created

        API->>DB: INSERT INTO transactions (user_a→user_b, 1000, pending)
        DB-->>API: Transaction created

        API->>DB: COMMIT
        DB-->>API: Success

        API->>Kafka: Publish event: "txn_initiated"
        activate Kafka
        Kafka-->>API: Acknowledged
        deactivate Kafka

        API->>Redis: SET balance:user_a = 49000 (TTL 5 min)
        Redis-->>API: OK

        API-->>App: 201 Created (TXN123456789, PENDING)
    else Insufficient balance
        API-->>App: 403 Forbidden
    end
    deactivate DB
    deactivate API

    Note over Kafka,Settlement: Background Settlement (every 30 seconds)
    Kafka->>Settlement: Read events: "txn_initiated"
    activate Settlement
    Settlement->>DB: Lock transaction, verify both users
    activate DB
    DB-->>Settlement: Transaction details
    deactivate DB

    Settlement->>DB: Debit ledger for user_a (confirm)
    Settlement->>DB: Credit ledger for user_b (confirm)
    activate DB
    DB-->>Settlement: Both confirmed
    deactivate DB

    Settlement->>Kafka: Publish: "txn_settled"
    Settlement->>DB: Update transaction status = "success"
    deactivate Settlement

    Kafka->>App: Notification: "Payment successful"
    App->>User: Show confirmation
```

### Step-by-Step Workflow

**Payment Initiation**:
1. User enters recipient UPI ID and amount
2. Client validates amount against daily limit
3. User enters PIN (encrypted with device public key)
4. API server decrypts PIN, validates user authentication
5. Check Redis cache for sender balance
6. If insufficient, return 403 error
7. Begin PostgreSQL transaction with row-level locks

**Transaction Processing (ACID)**:
1. Lock sender's user row (prevents concurrent transactions)
2. Insert debit entry in ledger (status: PENDING)
3. Insert transaction record in transactions table
4. Commit (atomically)
5. Kafka receives "txn_initiated" event
6. Return response to client (TXN ID, status: PENDING)

**Settlement (Async)**:
1. Settlement service polls Kafka for new transactions (every 30 seconds)
2. Verifies both users exist and are KYC-verified
3. Locks both ledger rows to prevent race conditions
4. Confirms debit for sender and credit for receiver
5. Updates transaction status to "SUCCESS"
6. Kafka publishes "txn_settled" event
7. Notification service sends confirmations to both users

**Inter-bank Settlement**:
1. Daily batch job aggregates transactions by bank pair
2. Creates net settlement instruction (NEFT/IMPS)
3. Sends to RBI for clearing
4. Receives settlement confirmation
5. Updates ledger with bank settlement status

---

## 6. Deep Dive

### Component 1: Transaction Isolation & Atomicity

**Challenge**: Prevent double-spend and race conditions at 200K TPS

**Approach: Distributed ACID with PostgreSQL Row Locks**
```
Two-Phase Commit Pattern:

Phase 1: Validation & Locking
  BEGIN TRANSACTION;

  -- Lock both user rows (prevent concurrent txns)
  SELECT * FROM users WHERE id=sender_id FOR UPDATE;
  SELECT * FROM users WHERE id=receiver_id FOR UPDATE;

  -- Verify sender balance
  SELECT SUM(amount) FROM ledgers WHERE user_id=sender_id;
  IF balance < txn_amount:
    ROLLBACK;
    RETURN 403 Insufficient Balance;

  -- Verify both users KYC-verified
  IF sender.kyc_status != 'verified' OR receiver.kyc_status != 'verified':
    ROLLBACK;
    RETURN 403 KYC Required;

Phase 2: Ledger Update
  INSERT INTO ledgers (sender, -amount, PENDING);
  INSERT INTO ledgers (receiver, +amount, PENDING);
  INSERT INTO transactions (sender→receiver, amount, PENDING);

  COMMIT;
  -- All or nothing: either all succeed or all fail

Settlement Phase (later):
  UPDATE transactions SET status='SUCCESS' WHERE id=?;
  UPDATE ledgers SET status='SUCCESS' WHERE transaction_id=?;
  -- Asynchronous, idempotent
```

**Trade-offs**:

| Aspect | Row Locks | Optimistic Locking | Sharding |
|--------|----------|------------------|----------|
| **Consistency** | Strong (serializable) | Weak (requires retry) | Eventual (tuned) |
| **Latency** | High (locking overhead) | Low (no locks) | Medium (good balance) |
| **Deadlocks** | Possible | None | Rare (isolated shards) |
| **Throughput** | Limited (lock contention) | High (read-friendly) | Very high (distributed) |
| **Code Complexity** | Simple | Medium (retry logic) | High (shard routing) |

**Chosen: Row Locks with Sharding** for safety and acceptable latency.

### Component 2: Balance Ledger & Sharding Strategy

**Problem**: 500M users, each with ~10 transactions/month = billions of writes

**Solution: Hash-based Sharding by user_id**
```
Shard Function:
  shard_id = hash(user_id) % 256

PostgreSQL Cluster:
  8 database instances
  Each instance holds 32 shards (256 / 8)
  Shards are hash partitions within each DB

Example:
  User 1234: hash(1234) = 42 → Shard 42 → DB instance 5
  User 5678: hash(5678) = 200 → Shard 200 → DB instance 25

Benefits:
  - Distributes 200K TPS across 8 databases
  - Each DB: 25K TPS (manageable)
  - Transactions between users on same shard: single txn
  - Transactions across shards: distributed txn (rare case)

Consistency:
  - Single shard transactions: ACID guaranteed
  - Cross-shard: eventual consistency (rare, complex)
  - Most P2P payments within same region: same shard

Challenges:
  - Reshuffling on scaling (add 9th DB instance)
  - Join queries across shards (slow)
  - Aggregations require scatter-gather
```

**Trade-offs**:

| Aspect | Hash Sharding | Range Sharding | Directory-based |
|--------|---------------|----------------|-----------------|
| **Distribution** | Even (uniform) | Skewed (by UPI ID) | Tunable (flexible) |
| **Rebalancing** | Complex (reshard) | Easy (add ranges) | Easy (update directory) |
| **Hot Spots** | Rare | Possible | Unlikely |
| **Cross-shard Txns** | Simple routing | Simple routing | Simple lookup |
| **Implementation** | Straightforward | Straightforward | Extra indirection |

### Component 3: Fraud Detection & Real-time Monitoring

**Challenge**: Detect fraudulent transactions with <100ms latency

**Solution: ML-based Anomaly Detection in Real-time**
```
Feature Engineering:
  1. User profile features:
     - Average transaction amount
     - Transaction frequency (per hour)
     - Devices used (historical)
     - Login locations (geohashing)

  2. Transaction context features:
     - Amount deviation (vs average)
     - Recipient relationship (new vs known)
     - Time of day (vs usual pattern)
     - Device match (known vs new)
     - GPS location (vs usual)
     - Velocity check (txns per minute)

Rules-based Checks (Fast):
  - Amount > daily_limit: BLOCK
  - New device + amount > 1000: CHALLENGE
  - Recipient never seen before + amount > 5000: CHALLENGE
  - >5 txns in last 5 minutes: BLOCK
  - Unusual GPS location + new device: CHALLENGE

ML Model (Slow but accurate):
  - Input: 50 features
  - Model: Gradient Boosted Trees (XGBoost)
  - Output: Risk score [0, 1]
  - Threshold: score > 0.8 → BLOCK, 0.5-0.8 → CHALLENGE

Pipeline:
  1. Rules check (blocking in < 1ms)
  2. If passed, run ML model (async, < 50ms)
  3. If risk > threshold, reverse transaction
  4. Notify user immediately
  5. Log for investigation

Metrics:
  - True Positive Rate (catch fraud): >99%
  - False Positive Rate: <0.1% (minimize false declines)
  - Latency: <100ms
```

**Trade-offs**:

| Aspect | Rules-based | ML Model | Hybrid |
|--------|-----------|----------|--------|
| **Latency** | <1ms | ~50ms | <100ms |
| **Accuracy** | 70% | 95% | 98% |
| **False Positives** | 2% | 0.5% | 0.1% |
| **Maintainability** | Easy | Complex | Medium |
| **Training Data Needed** | None | Large labeled set | Some |

---

## 7. Scalability & Performance

### Scaling Per Layer

#### Payment Servers
- **Current**: 50 servers handling 200K TPS
- **TPS per server**: 4000 TPS
- **CPU utilization**: ~60%
- **Auto-scaling**: Add servers when CPU > 75%

#### PostgreSQL Shards
- **Shard distribution**: 256 shards across 8 databases
- **Shards per DB**: 32 shards
- **TPS per shard**: ~800 TPS
- **Total capacity**: 256 × 800 = 204K TPS (headroom)

#### Redis Cache
- **Nodes**: 16 (Redis Cluster with 8 shards, 2 replicas each)
- **Throughput**: 1M operations/sec total
- **Memory**: 256GB total (hot balances)

#### Kafka Topics
- **Partitions**: 256 (match DB shards)
- **Replication factor**: 3
- **Throughput**: 300K messages/sec
- **Retention**: 7 days (for replay)

### Optimization Techniques

1. **Ledger Batching**: Accumulate balance updates, flush every 100ms
   - Reduces write frequency 10x
   - Acceptable latency trade-off

2. **Read Replicas for Analytics**: Separate OLAP from OLTP
   - Main DB: transactional writes
   - Replicas: reports, dashboards
   - Replication lag: <1 second

3. **Cache Warming**: Pre-populate Redis with top 10M user balances
   - Hit rate: 95% on average
   - Misses query DB + update cache (lazy loading)

4. **Compression**: Store only delta in ledger
   - Instead of full balance, store only txn delta
   - Reconstruct balance on-demand (cumulative sum)
   - Storage: 60% reduction

5. **Early Termination**: Stop validation early on failure
   - Check daily limit first (fast)
   - Check KYC second (cached)
   - Check balance last (might require DB hit)

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Cause | Detection | Recovery | Impact |
|----------|-------|-----------|----------|--------|
| **Database Shard Down** | Hardware failure | Health check (2s) | Failover to replica | Txns on that shard blocked; auto-route to healthy shard |
| **Redis Replica Lag** | High write volume | Monitor lag | Promote replica, resync | Balance reads stale; accurate on next sync |
| **Kafka Broker Down** | Hardware failure | Partition reassign | Rebalance (30s) | Event processing delayed; no transaction loss |
| **Payment Server Crash** | OOM / bug | LB health check | Restart + re-route | ~1% of concurrent txns retry automatically |
| **Network Partition** | Split-brain | Multi-zone heartbeat | Quorum decision | Txns in minority partition blocked temporarily |

### Durability & Availability

**Durability**:
- WAL (Write-Ahead Logging) in PostgreSQL
- Kafka persistence (committed logs)
- RTO: <5 minutes (promote replica)
- RPO: <30 seconds (batch size)

**Availability**:
- SLA: 99.99% (52 minutes downtime/year)
- Multi-AZ deployment (same region)
- Cross-region backup (async)
- Automatic failover

**Redundancy**:
```
PostgreSQL: 8 instances × 2 replicas each = 16 nodes
  - Any 1 instance failure: no impact (replica takes over)
  - Any 2 instances: data accessible via replicas

Redis: 8 shards × 2 replicas = 16 nodes
  - 1 replica failure: no impact (master still serves)
  - 1 master failure: <30s failover to replica

Kafka: 3 broker cluster, RF=3
  - 1 broker failure: no impact
  - 2 broker failure: still operational (degraded)
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Alert | Tool |
|--------|--------|-------|------|
| **Transaction Latency (p99)** | <5s | >8s | DataDog |
| **Success Rate** | >99.9% | <99% | Prometheus |
| **Database Response Time (p99)** | <100ms | >200ms | NewRelic |
| **Cache Hit Ratio** | >90% | <80% | Prometheus |
| **Fraud Detection Accuracy** | >99% | <98% | Custom |
| **Settlement Time** | <30 min | >45 min | CloudWatch |
| **Error Rate** | <0.1% | >0.5% | DataDog |
| **Replication Lag** | <1s | >5s | CloudWatch |

### Logging & Tracing

**Structured Logging**:
```json
{
  "timestamp": "2026-03-17T10:30:15.123Z",
  "level": "INFO",
  "event": "transaction_initiated",
  "transaction_id": "TXN123456789",
  "sender_id": "sender_hash",
  "receiver_id": "receiver_hash",
  "amount": 1000,
  "currency": "INR",
  "latency_ms": 145,
  "db_latency_ms": 50,
  "fraud_score": 0.35,
  "fraud_decision": "ALLOW",
  "trace_id": "trace123"
}
```

**Distributed Tracing** (Jaeger):
```
Trace: payment_initiation
├─ API validation (10ms)
├─ Redis balance check (5ms)
├─ DB lock + validation (80ms)
├─ Ledger insert (20ms)
├─ Kafka publish (5ms)
├─ Response serialization (5ms)
└─ Total: 125ms
```

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Pros | Cons | Alternative |
|----------|--------|------|------|-------------|
| **Primary DB** | PostgreSQL sharded | ACID, proven | Operational complexity | MongoDB (eventual consistency) |
| **Cache Layer** | Redis cluster | Fast, reliable | Memory-bound | Memcached (simpler, no persistence) |
| **Message Queue** | Kafka | Distributed, durable | Operational overhead | RabbitMQ (simpler, less scalable) |
| **Settlement** | Async batching | Decouples, efficient | 30s delay | Sync (immediate, bottleneck) |
| **Sharding** | Hash-based | Even distribution | Complex rebalancing | Range-based (easier rebalancing) |
| **Fraud Detection** | ML + rules | High accuracy | Complex to maintain | Rules-only (faster, less accurate) |

---

## 11. Summary

This UPI system design handles 200K TPS with 5-second transaction latency using PostgreSQL sharding (256 shards across 8 databases) for ACID guarantees, Redis caching for real-time balance lookups, and Kafka for asynchronous settlement and event streaming. Row-level locking ensures atomicity and prevents double-spend, while hash-based sharding distributes the load uniformly. ML-based fraud detection with rules-based fast-path provides <0.1% fraud while maintaining <100ms decision latency. The architecture achieves 99.99% availability through multi-AZ deployment with automatic failover and cross-region backup replication.

---

## 12. References

- [NPCI UPI Specification v3.0](https://www.npci.org.in/what-we-do/upi/upi-specifications)
- [PostgreSQL Distributed Transactions](https://www.postgresql.org/docs/current/sql-set-transaction.html)
- [Kafka for Payment Systems](https://kafka.apache.org/documentation/#uses_payments)
- [Google Payments Architecture: Dremel](https://research.google/pubs/pub36632/)
- [PayPal's Resilience Engineering](https://www.youtube.com/watch?v=yxZuyEMYS3w)
- [Designing Data-Intensive Applications - Chapters 5-9](https://dataintensive.net/) (transactions, distributed systems)
