# System Design: Mint.com (Personal Finance Aggregator)

## 1. Requirements Clarification

### Functional Requirements (FRs)
1. **Account Aggregation**: Connect and sync bank accounts, credit cards, investments from multiple institutions
2. **Transaction Data**: Fetch, categorize, and normalize transactions from all connected accounts
3. **Budget Management**: Create budgets by category, track spending, set alerts
4. **Spending Analysis**: Dashboard showing spending patterns, trends, insights
5. **Bill Tracking**: Automated bill detection and reminders
6. **Goal Setting**: Financial goals (save for vacation, emergency fund) with progress tracking
7. **Net Worth Tracking**: Calculate total assets - liabilities over time
8. **Investment Tracking**: Monitor investment performance, asset allocation
9. **Credit Score Monitoring**: Display credit score and improvement tips
10. **Financial Insights**: ML-powered recommendations (reduce spending, increase savings)
11. **Multi-user Accounts**: Family sharing, spouse access with permissions
12. **Data Export**: Generate financial reports (PDF, CSV)

### Non-Functional Requirements (NFRs)
- **Availability**: 99.9% uptime (8.7 hours downtime/year)
- **Latency**: Dashboard load < 3s, transaction sync < 5 min
- **Throughput**: 10M+ users, sync 100M+ accounts, 1B+ transactions
- **Security**: Bank-level encryption (AES-256), OAuth for bank connections
- **Privacy**: PCI-DSS compliance, data encryption at rest/transit
- **Scalability**: Handle 100x user growth without redesign
- **Data Freshness**: Transactions synced within 24 hours
- **Consistency**: Accurate balances and transaction history
- **Audit**: Complete audit trail of data access

### Out of Scope
- Direct payments (use Stripe integration)
- Loan origination/lending
- Trading/investment execution
- Cryptocurrency
- Insurance comparison
- International transactions (focus on US)

---

## 2. Back-of-the-Envelope Estimation

### Scale & Traffic
- **Users**: 10M active users
- **Accounts**: 10M users * 3.5 accounts avg = 35M connected accounts
- **Transactions**: 35M accounts * 100 transactions/month = 3.5B transactions/month = 115M transactions/day
- **Sync frequency**: Daily (overnight batch) + manual refresh
- **Dashboard views**: 10M daily active users * 5 views/day = 50M views/day = 579 RPS
- **API RPS**:
  - Dashboard: 579 RPS
  - Sync operations: 1,500 RPS (parallel syncing)
  - Analytics queries: 500 RPS
  - Total: ~2,500 RPS

### Storage Estimation

**Core Data:**
- **Users**: 10M records * 2 KB = 20 GB
- **Accounts**: 35M records * 1 KB = 35 GB
- **Transactions**: 3.5B transactions * 2 KB = 7 TB
- **Transaction history (7 years)**: 3.5B * 365 * 7 = 8.9 trillion records = 17.8 PB
  - With compression/partitioning: ~2 PB (hot), 20 PB (cold archive)
- **Budgets**: 10M users * 12 categories * 500 B = 60 GB
- **Goals**: 10M users * 5 goals * 1 KB = 50 GB
- **Net worth snapshots**: 10M users * 365 days * 7 years * 200 B = 5 TB

**Total Storage:**
- Hot (current data): 200 GB
- Warm (last 2 years): 500 GB
- Cold (archive): 20 PB

### Bandwidth

- **Sync Upload**: 35M accounts * 100 txns/month * 200 B/txn = 700 GB/month = 270 MB/day
- **Dashboard queries**: 50M views * 5 KB = 250 GB/day = 2.9 GB/sec
- **Push notifications**: 10M users * 2 alerts/day = 20M alerts/day
- **API responses**: 2,500 RPS * 50 KB avg = 125 MB/sec

### Cache Requirements

- **User profiles**: 10M * 2 KB = 20 GB
- **Account balances**: 35M * 500 B = 17.5 GB
- **Recent transactions** (per user): 10M * 100 txns * 500 B = 5 TB (use pagination)
- **Budget data**: 10M * 12 categories * 500 B = 60 GB
- **Exchange rates**: 200 pairs * 1 KB = 200 KB

**Total cache**: ~100 GB in Redis

---

## 3. API Design

### Core Endpoints

#### Dashboard Summary
```
GET /v1/users/{user_id}/dashboard
Request: (auth header)

Response:
{
  "user_id": "usr_123",
  "total_net_worth": 50000000,          // cents ($500k)
  "net_worth_change_today": 2500,       // +$25
  "net_worth_history": [
    {"date": "2026-03-17", "value": 50000000},
    {"date": "2026-03-16", "value": 49997500}
  ],
  "accounts": [
    {
      "account_id": "acc_123",
      "institution": "Chase",
      "account_type": "checking",
      "balance": 25000000,
      "currency": "USD"
    }
  ],
  "spending_this_month": {
    "total": 850000,                    // $8,500
    "by_category": {
      "groceries": 150000,
      "dining": 200000,
      "entertainment": 100000,
      "other": 400000
    }
  },
  "recent_transactions": [
    {
      "transaction_id": "txn_1",
      "date": "2026-03-17",
      "description": "Whole Foods Market",
      "amount": 12500,
      "category": "groceries",
      "account_id": "acc_123"
    }
  ],
  "budgets": [
    {
      "category": "dining",
      "budgeted": 50000,
      "spent": 38000,
      "remaining": 12000,
      "percentage": 76
    }
  ],
  "goals": [
    {
      "goal_id": "goal_1",
      "name": "Emergency Fund",
      "target_amount": 1500000,
      "current_amount": 750000,
      "progress_percent": 50
    }
  ]
}
```

#### Connect Account (OAuth)
```
POST /v1/accounts/connect
Request:
{
  "user_id": "usr_123",
  "institution_id": "chase",
  "oauth_token": "plaid_token_xyz",    // From Plaid
  "account_selections": ["checking", "savings"]
}

Response:
{
  "connection_id": "conn_123",
  "status": "pending",
  "accounts_added": 2,
  "sync_status": "queued",
  "estimated_first_sync": "2026-03-17T02:00:00Z"
}
```

#### Get Transactions
```
GET /v1/accounts/{account_id}/transactions?
  start_date=2026-01-01&end_date=2026-03-17&
  category=dining&limit=50&offset=0

Request: (auth header)

Response:
{
  "account_id": "acc_123",
  "transactions": [
    {
      "transaction_id": "txn_1",
      "date": "2026-03-17",
      "amount": 12500,
      "currency": "USD",
      "description": "Whole Foods Market",
      "merchant_name": "Whole Foods",
      "merchant_category": "groceries",
      "merchant_id": "merch_123",
      "category": "groceries",
      "category_confidence": 0.95,
      "tags": ["organic"],
      "is_duplicate_candidate": false,
      "account_id": "acc_123"
    }
  ],
  "total": 500,
  "has_more": true,
  "sync_status": "synced",
  "last_sync_at": "2026-03-17T00:45:00Z"
}
```

#### Create Budget
```
POST /v1/budgets
Request:
{
  "user_id": "usr_123",
  "category": "dining",
  "amount": 50000,                     // $500/month
  "period": "monthly",
  "alert_threshold": 90,               // Alert at 90% spent
  "carry_over_unused": false           // Don't roll over next month
}

Response:
{
  "budget_id": "bud_123",
  "category": "dining",
  "amount": 50000,
  "period": "monthly",
  "created_at": 1710700000,
  "next_reset": "2026-04-01T00:00:00Z"
}
```

#### Get Insights
```
GET /v1/users/{user_id}/insights?period=last_30_days

Request: (auth header)

Response:
{
  "period": "last_30_days",
  "insights": [
    {
      "type": "spending_trend",
      "title": "Dining spending up 25%",
      "description": "You spent $250 more on dining this month",
      "priority": "medium",
      "recommendation": "Consider reducing dining budget"
    },
    {
      "type": "savings_opportunity",
      "title": "Recurring subscriptions",
      "description": "You have $45/month in unused subscriptions",
      "priority": "high",
      "recommendation": "Cancel Netflix, Disney+, or Hulu"
    },
    {
      "type": "cash_flow",
      "title": "Large unusual expense detected",
      "description": "Flight to NYC ($850) on Mar 15",
      "priority": "low",
      "recommendation": "Expected expense; no action needed"
    }
  ]
}
```

#### Sync Accounts
```
POST /v1/sync/trigger
Request:
{
  "user_id": "usr_123",
  "account_ids": ["acc_123", "acc_456"],  // Optional; all if omitted
  "full_sync": false                       // Full or incremental
}

Response:
{
  "sync_id": "sync_abc123",
  "status": "queued",
  "accounts_to_sync": 2,
  "estimated_completion": "2026-03-17T00:15:00Z"
}
```

---

## 4. Data Model / Schema Design

### Database Choice: PostgreSQL (primary) + MongoDB (time-series transactions)
- **PostgreSQL**: User accounts, budgets, goals, net worth snapshots (ACID)
- **MongoDB**: Transaction log (time-series), immutable audit trail
- **Redis**: Cache for balances, exchange rates, session state
- **Elasticsearch**: Transaction search, filtering, analytics

### Core Tables

#### users
```sql
CREATE TABLE users (
  user_id BIGINT PRIMARY KEY AUTO_INCREMENT,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  name VARCHAR(255),
  phone VARCHAR(20),
  kyc_status VARCHAR(20),             -- verified, pending, rejected
  kyc_verified_at TIMESTAMP,
  notification_preferences JSONB,     -- Email, SMS, push
  currency_preference CHAR(3) DEFAULT 'USD',
  timezone VARCHAR(50),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  last_login TIMESTAMP,
  INDEX idx_email (email)
);
```

#### accounts
```sql
CREATE TABLE accounts (
  account_id VARCHAR(50) PRIMARY KEY,
  user_id BIGINT NOT NULL,
  institution_name VARCHAR(255),      -- Chase, BofA, Wells Fargo
  institution_id VARCHAR(50),         -- plaid_institution_id
  account_type VARCHAR(20),           -- checking, savings, credit, investment
  account_number_last_four CHAR(4),
  account_balance BIGINT,             -- cents
  available_balance BIGINT,
  currency CHAR(3) DEFAULT 'USD',
  connection_token VARCHAR(500) ENCRYPTED, -- Plaid token
  sync_status VARCHAR(20),            -- synced, syncing, error, disconnected
  last_sync_at TIMESTAMP,
  sync_error_message TEXT,
  is_active BOOLEAN DEFAULT TRUE,
  is_public BOOLEAN DEFAULT FALSE,    -- Shared in family
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (user_id) REFERENCES users(user_id),
  INDEX idx_user_active (user_id, is_active),
  INDEX idx_last_sync (last_sync_at DESC)
);
```

#### transactions
```sql
CREATE TABLE transactions (
  transaction_id VARCHAR(50) PRIMARY KEY,
  account_id VARCHAR(50) NOT NULL,
  date DATE NOT NULL,
  amount BIGINT NOT NULL,             -- Signed: positive (out), negative (in)
  currency CHAR(3),
  description VARCHAR(500),
  merchant_name VARCHAR(255),
  merchant_category VARCHAR(50),
  category VARCHAR(50),               -- user-assigned category
  category_confidence DECIMAL(3,2),   -- ML confidence 0-1
  transaction_type VARCHAR(20),       -- debit, credit, transfer, fee
  is_duplicate BOOLEAN DEFAULT FALSE,
  is_transfer BOOLEAN DEFAULT FALSE,
  transfer_peer_id VARCHAR(50),       -- If transfer, linked txn
  tags JSONB,                         -- User-added tags
  notes TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  synced_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (account_id) REFERENCES accounts(account_id),
  INDEX idx_account_date (account_id, date DESC),
  INDEX idx_date (date),
  INDEX idx_category (category),
  INDEX idx_merchant (merchant_name)
);
```

#### budgets
```sql
CREATE TABLE budgets (
  budget_id VARCHAR(50) PRIMARY KEY,
  user_id BIGINT NOT NULL,
  category VARCHAR(50) NOT NULL,
  amount BIGINT NOT NULL,             -- cents
  period VARCHAR(20),                 -- monthly, quarterly, annual
  alert_threshold INT,                -- 75, 90, 100 (percent)
  carry_over_unused BOOLEAN DEFAULT FALSE,
  start_date DATE,
  end_date DATE,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (user_id) REFERENCES users(user_id),
  INDEX idx_user_category (user_id, category),
  UNIQUE (user_id, category, period, start_date)
);
```

#### goals
```sql
CREATE TABLE goals (
  goal_id VARCHAR(50) PRIMARY KEY,
  user_id BIGINT NOT NULL,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  target_amount BIGINT NOT NULL,      -- cents
  current_amount BIGINT DEFAULT 0,
  target_date DATE,
  priority VARCHAR(20),               -- low, medium, high
  category VARCHAR(50),               -- vacation, emergency_fund, car, etc.
  status VARCHAR(20),                 -- active, paused, completed
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (user_id) REFERENCES users(user_id),
  INDEX idx_user_status (user_id, status)
);
```

#### net_worth_snapshots
```sql
CREATE TABLE net_worth_snapshots (
  snapshot_id BIGINT PRIMARY KEY AUTO_INCREMENT,
  user_id BIGINT NOT NULL,
  snapshot_date DATE NOT NULL,
  total_assets BIGINT,                -- Sum of all positive accounts
  total_liabilities BIGINT,           -- Sum of all credit card balances
  net_worth BIGINT,                   -- assets - liabilities
  breakdown JSONB,                    -- {assets: {}, liabilities: {}}
  created_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (user_id) REFERENCES users(user_id),
  INDEX idx_user_date (user_id, snapshot_date DESC),
  UNIQUE (user_id, snapshot_date)
);
```

#### spending_summary_daily
```sql
CREATE TABLE spending_summary_daily (
  summary_id BIGINT PRIMARY KEY AUTO_INCREMENT,
  user_id BIGINT NOT NULL,
  date DATE NOT NULL,
  total_spent BIGINT,
  total_earned BIGINT,
  by_category JSONB,                  -- {groceries: 15000, dining: 20000}
  created_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (user_id) REFERENCES users(user_id),
  INDEX idx_user_date (user_id, date DESC),
  UNIQUE (user_id, date)
);
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌──────────────────────────────────────────────────────┐
│       Web & Mobile Applications                       │
│  (React, iOS app, Android app)                        │
└────────────┬─────────────────────────────────────────┘
             │
┌────────────▼────────────────────────────────────────┐
│        API Gateway & Load Balancer                  │
│   (Auth, Rate Limiting, Request Validation)         │
└────────────┬────────────────────────────────────────┘
             │
      ┌──────┴────────────┬──────────────┬───────────────────┐
      │                   │              │                   │
┌─────▼──────┐    ┌──────▼─────┐  ┌────▼────────┐  ┌───────▼──────────┐
│ Dashboard   │    │ Account    │  │ Budget &    │  │ Insights &       │
│ Service     │    │ Sync       │  │ Goals       │  │ Recommendations  │
│ (Aggregate) │    │ Service    │  │ Service     │  │ Service (ML)     │
└─────┬──────┘    └──────┬─────┘  └────┬────────┘  └───────┬──────────┘
      │                  │             │                   │
      └──────────────────┼─────────────┼───────────────────┘
                         │
            ┌────────────▼──────────────┐
            │   Data Aggregation Layer  │
            │ (Normalize, Deduplicate) │
            └──────────────┬────────────┘
                         │
        ┌────────────────┼────────────────┐
        │                │                │
  ┌─────▼─────┐  ┌──────▼──────┐  ┌─────▼──────┐
  │ PostgreSQL │  │   Redis     │  │  MongoDB   │
  │  (OLTP)    │  │   (Cache)   │  │ (Time-series)
  │            │  │             │  │            │
  │ • Users    │  │ • Balances  │  │ • Txn log  │
  │ • Accounts │  │ • Rates     │  │ • Audit    │
  │ • Budgets  │  │ • Sessions  │  │            │
  │ • Goals    │  │             │  │            │
  └────────────┘  └─────────────┘  └────────────┘
        │                │                │
        └────────────────┼────────────────┘
                         │
        ┌────────────────┼────────────────────────────┐
        │                │                            │
  ┌─────▼─────┐  ┌──────▼──────┐  ┌────────────────┐
  │ Plaid API  │  │ Elasticsearch│  │ Batch Analytics
  │ Integration│  │ (Search Txns)│  │ Engine (Spark) │
  │            │  │             │  │                │
  │ • Connect  │  │ • Full-text │  │ • Aggregations │
  │ • Sync     │  │   search    │  │ • Reports      │
  │ • Auth     │  │ • Filters   │  │ • Trends       │
  └────────────┘  └─────────────┘  └────────────────┘
        │
  ┌─────▼───────────────────────┐
  │  External Services           │
  │  • Plaid (Bank API)          │
  │  • Credit Karma (Credit)     │
  │  • Currency Exchange APIs    │
  │  • Email/SMS (Notifications) │
  └──────────────────────────────┘
```

### Component Table

| Component | Technology | Purpose | Scale |
|-----------|-----------|---------|-------|
| API Gateway | Kong/Envoy | Auth, rate limiting, request routing | 10k RPS |
| Dashboard Service | Java/Go | Aggregate and serve dashboard data | 5k RPS |
| Account Sync Service | Java | Fetch accounts, manage connections | 1k concurrent syncs |
| Budget & Goals Service | Java | Budget tracking, goal management | 2k RPS |
| Insights Engine | Python/ML | Generate recommendations | 100 insights/sec |
| Transaction Processor | Spark | Categorize, deduplicate txns | 100M txns/batch |
| PostgreSQL | Primary DB | User accounts, budgets, snapshots | 2,000 TPS |
| Redis Cluster | Cache | Balance cache, session state | 300 GB |
| MongoDB | Time-series DB | Immutable transaction log | 100 GB/day ingest |
| Elasticsearch | Search | Transaction full-text search | 1 billion docs |
| Plaid | Integration | Bank account connectivity | 35M connected accounts |
| Spark Cluster | Analytics | Batch processing, aggregations | 1TB+ data |

### Core Workflow with Mermaid Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant App as Mobile App
    participant Gateway as API Gateway
    participant DashSvc as Dashboard Service
    participant AcctSvc as Account Sync Service
    participant TxnProc as Txn Processor
    participant PostgreSQL as PostgreSQL
    participant Redis as Redis Cache
    participant MongoDB as MongoDB
    participant Plaid as Plaid API

    User->>App: Opens app, views dashboard
    App->>Gateway: GET /v1/users/{user_id}/dashboard

    Gateway->>DashSvc: Retrieve dashboard
    DashSvc->>Redis: GET user:user_id:dashboard (cache check)

    alt Cache hit (< 1 min old)
        Redis-->>DashSvc: Dashboard data
    else Cache miss
        DashSvc->>PostgreSQL: SELECT user, accounts, budgets, goals
        PostgreSQL-->>DashSvc: User profile + linked accounts
        DashSvc->>Redis: GET account:acc_123:balance
        Redis-->>DashSvc: Cached balances

        DashSvc->>MongoDB: Query spending_summary (last 30 days)
        MongoDB-->>DashSvc: Aggregated spending by category

        DashSvc->>PostgreSQL: SELECT goals WHERE user_id
        PostgreSQL-->>DashSvc: Goal progress

        DashSvc->>Redis: SET user:user_id:dashboard (TTL: 5 min)
    end

    DashSvc-->>Gateway: Dashboard response (500ms)
    Gateway-->>App: 200 OK

    User->>App: Taps "Sync Now"
    App->>Gateway: POST /v1/sync/trigger

    Gateway->>AcctSvc: Trigger sync for accounts
    AcctSvc->>PostgreSQL: Get accounts WHERE user_id AND is_active
    PostgreSQL-->>AcctSvc: [Chase, Amex, Fidelity]

    par Parallel account syncs
        AcctSvc->>Plaid: Pull transactions (Chase account)
        Plaid-->>AcctSvc: {txns: [], balance: 50000}
        AcctSvc->>TxnProc: Process transactions

        AcctSvc->>Plaid: Pull transactions (Amex account)
        Plaid-->>AcctSvc: {txns: [], balance: 15000}
        AcctSvc->>TxnProc: Process transactions

        AcctSvc->>Plaid: Pull transactions (Fidelity account)
        Plaid-->>AcctSvc: {txns: [], balance: 250000}
        AcctSvc->>TxnProc: Process transactions
    end

    TxnProc->>TxnProc: Categorize txns (ML model)
    TxnProc->>TxnProc: Deduplicate (same amount, date, merchant)
    TxnProc->>MongoDB: INSERT transaction_log (batch)
    TxnProc->>PostgreSQL: INSERT transactions + UPDATE account balance
    TxnProc->>PostgreSQL: INSERT spending_summary_daily
    TxnProc->>Redis: DEL user:user_id:dashboard (invalidate cache)

    AcctSvc->>PostgreSQL: UPDATE accounts SET last_sync_at = NOW()
    AcctSvc-->>Gateway: Sync completed
    Gateway-->>App: 200 OK (sync_status: completed)

    User->>App: Taps "Insights"
    App->>Gateway: GET /v1/users/{user_id}/insights

    Gateway->>DashSvc: Get insights
    DashSvc->>PostgreSQL: Query spending trends, budgets
    PostgreSQL-->>DashSvc: Last 30 days spend: dining $250, up 25%
    DashSvc-->>App: Insights response
```

### Workflow Steps

1. **Dashboard Load**: User opens app, API Gateway authenticates request
2. **Cache Check**: Dashboard Service checks Redis for cached dashboard (5-min TTL)
3. **Data Aggregation**: If cache miss, query PostgreSQL for user accounts and budgets
4. **Balance Retrieval**: Get cached balances from Redis (updated hourly)
5. **Transaction Summary**: Query MongoDB for spending summary (last 30 days)
6. **Goal Progress**: Fetch goals and calculate progress toward targets
7. **Response Assembly**: Aggregate all data and return dashboard JSON
8. **Sync Trigger**: On manual sync, Account Sync Service queries active accounts
9. **Plaid Integration**: Fetch new transactions from each institution in parallel
10. **Transaction Processing**: Categorize transactions using ML model, deduplicate
11. **Database Update**: Insert transactions to MongoDB, update PostgreSQL balances
12. **Cache Invalidation**: Remove cached dashboard to force refresh on next view
13. **Insights Generation**: Async job analyzes spending patterns and generates recommendations

---

## 6. Deep Dive

### Component 1: Transaction Categorization & Deduplication

#### ML Categorization Model
```
Input Features:
├─ merchant_name (BERT embedding)
├─ merchant_category (from Plaid)
├─ transaction_amount (quantized)
├─ day_of_week (cyclical encoding)
├─ user_history (past category for merchant)
└─ description (TF-IDF vectors)

Model: Gradient Boosting (LightGBM)
├─ Training: 1B historical transactions
├─ Accuracy: 95% (balanced across categories)
├─ Latency: 10ms per transaction
└─ Retrain: Weekly (capture spending pattern shifts)

Confidence Score:
├─ If confidence > 0.9: Auto-assign category
├─ If 0.5-0.9: Suggest to user (can override)
└─ If < 0.5: Ask user for category

Example:
Transaction: "WHOLE FDS MKT #1234 NEW YORK NY"
├─ Predicted: "Groceries" (0.97 confidence)
└─ User: Confirms or changes to "Organic Groceries"
```

#### Duplicate Detection
```
Problem: Same transaction appears in multiple banks
├─ User transfers $100 from Chase to Amex
└─ Both Chase (debit) and Amex (credit) report it

Solution: Fuzzy Matching on (amount, date, merchant)
├─ Amount: Must match exactly
├─ Date: Within 2 days (accounting for settlement)
├─ Merchant: Fuzzy match (edit distance < 5)
└─ Mark one as "transfer" or "duplicate"

Algorithm:
1. For each new transaction:
   - Find candidates: |amount - txn_amount| < 1 AND |date - txn_date| <= 2
   - For each candidate:
     - Calculate merchant similarity (edit distance)
     - If all match: Mark as duplicate
2. Link peer transactions: "Transfer from Chase" <-> "Transfer to Amex"
3. User chooses: Hide duplicate or show both

Precision: 99.5%, Recall: 98%
```

#### Trade-offs

| Approach | Pros | Cons | When to Use |
|----------|------|------|------------|
| **ML Model (95% accuracy)** | Captures complex patterns | Requires training data, latency | Production (retrain weekly) |
| **Rule-based (80% accuracy)** | Fast, transparent, explainable | Many rules needed, maintenance | MVP or high-latency sensitive |
| **Fuzzy matching (99%)** | Very accurate for dedup | Needs ML for merchant normalization | Deduplication (exact matches) |
| **User feedback loop** | Improves over time | Manual effort, adoption required | Production (fine-tune model) |

**Choice: ML model (LightGBM) with user feedback loop for continuous improvement**

### Component 2: Real-time Spending Insights

#### Insight Generation Pipeline

```
Daily Batch (11 PM):
1. Load user spending (last 30 days)
2. Calculate metrics:
   - Total spending by category
   - Spending trend (vs last 30 days)
   - Unusual transactions (outlier detection)
   - Recurring subscriptions (pattern detection)
3. Generate insights:
   - "Dining up 25% vs last month"
   - "Netflix charges recurring $15.99"
   - "Large flight expense detected ($850)"
4. Prioritize insights (importance score)
5. Store in database, serve to dashboard

Real-time Processing (async):
├─ On new transaction: Check against rules
├─ Alert if budget exceeded (push notification)
└─ Update net worth snapshot
```

#### Insight Rules

```yaml
BudgetExceeded:
  condition: spent >= budget * alert_threshold
  action: Send push notification
  example: "You've spent 90% of your $500 dining budget"

SpendingIncrease:
  condition: (spend_this_month / 30) > (spend_last_month / 30) * 1.2
  action: Generate insight with recommendation
  example: "Dining spending up 25%, consider reducing"

RecurringSubscriptions:
  condition: Same merchant, same amount, monthly pattern
  action: List subscriptions, flag unused ones
  example: "Netflix $15.99/mo, last viewed 2 months ago"

UnusualTransaction:
  condition: amount > (user_avg * 3) OR new_merchant
  action: Flag for review
  example: "Large airline ticket $850 detected"

CashFlowWarning:
  condition: Available balance < emergency_reserve (30 days expenses)
  action: Alert user, suggest increase savings
  example: "Emergency fund low; recommend saving $500/mo"
```

#### Trade-offs

| Approach | Pros | Cons | When to Use |
|----------|------|------|------------|
| **Real-time Rules** | Fast, transparent | Limited sophistication | Budget alerts, basic rules |
| **Batch Daily ML** | Accurate, comprehensive | 24h delay | Daily summary insights |
| **Streaming ML** | Real-time, adaptive | Complex, high latency risk | Critical alerts only |
| **Hybrid (Rules + ML)** | Balanced speed/accuracy | Operational complexity | Production systems |

**Choice: Hybrid - real-time rules for budget alerts + nightly batch ML for deep insights**

### Component 3: Account Sync Architecture

#### Plaid Integration

```
Plaid API Workflow:

1. Link Account (OAuth):
   - User authenticates with bank (Plaid handles)
   - Plaid returns access_token
   - Store encrypted token in database

2. Fetch Transactions (Daily):
   - Call Plaid: GET /transactions (days_back=1)
   - Plaid queries bank, normalizes, returns JSON
   - Process: Categorize, deduplicate, store

3. Transaction Webhook:
   - Plaid sends webhook on transaction detected
   - Trigger immediate sync for that account
   - Lower latency (near real-time)

Rate Limits:
├─ Plaid: 10k transactions/day per account
├─ Our service: Distribute across 24 hours
└─ Peak sync: 2 AM (off-peak, lowest API costs)

Resilience:
├─ Retry: Exponential backoff (1s, 5s, 30s, 5m)
├─ Circuit breaker: Fail after 5 consecutive errors
└─ Dead-letter queue: Store failed syncs for replay
```

#### Trade-offs

| Approach | Pros | Cons | When to Use |
|----------|------|------|------------|
| **Plaid API** | Supports 12k+ institutions, turnkey | Cost ($0.5/user/mo), vendor lock-in | Production (standard choice) |
| **Direct Bank API** | Lower cost, full control | Complex, many integrations needed | High-scale platforms (1B+ users) |
| **Open Banking (PSD2)** | EU standard, privacy | Limited to Europe, slow adoption | EU users |
| **CSV/Manual Upload** | Minimal cost, user control | Poor UX, error-prone, security risk | Legacy systems, niche use |

**Choice: Plaid API (supports 99% of US banks, well-tested)**

---

## 7. Scalability & Performance

### Horizontal Scaling

#### Dashboard Service
```
Current: 5k RPS capacity
├─ 5 instances @ 1k RPS each
├─ Load balancer (round-robin)
└─ Auto-scale if > 80% CPU for 2 min

Optimization:
├─ Cache dashboard (5 min TTL in Redis)
├─ Pagination for transactions (not loading all)
└─ GraphQL for selective field loading
```

#### Account Sync Service
```
Concurrency: 35M accounts, daily sync
├─ Sync window: 8 hours (8 PM - 4 AM)
├─ Required parallelism: 35M / (8 * 3600) = 1,215 accounts/sec
├─ With 10s per sync: 121 concurrent syncs
├─ Instances: 5 (24 concurrent per instance)

Scaling:
├─ Queue-based: Enqueue all accounts at 8 PM
├─ Consumer pool: 50 workers, each syncing 1 account
└─ Target: Finish 90% accounts by 4 AM
```

### Database Optimization

#### Query Performance

```sql
-- Problem: Slow dashboard query
SELECT * FROM transactions
WHERE user_id = ? AND date >= ? AND date <= ?
ORDER BY date DESC LIMIT 100;

-- Solution: Composite index
CREATE INDEX idx_user_date ON transactions (user_id, date DESC)
INCLUDE (amount, category, merchant_name);
-- Result: Index-only scan, < 10ms
```

#### Partitioning Strategy

```
transactions table (3.5B+ records):
├─ Partition by month (date_trunc('month', date))
├─ Each partition: ~290M records (12 months avg)
├─ Benefits:
│  ├─ Faster queries (scan 1 partition, not all)
│  └─ Easier archival (move old partitions to cold storage)
└─ Example:
   - transactions_2026_03 (current month)
   - transactions_2026_02 (indexed)
   - transactions_2025_01 (archived)
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Failure | Impact | Detection | Recovery | RTO |
|---------|--------|-----------|----------|-----|
| **Plaid API Outage** | Can't sync accounts | 5s timeout | Retry queue, manual trigger | 1h |
| **PostgreSQL Down** | Reads/writes fail | Connection error | Failover to replica | 10-30s |
| **Redis Crash** | Cache miss spike, slower | Health check | Restart container | 5s |
| **Elasticsearch Down** | Search not available | Health check | Failover replica | 10s |
| **Duplicate Detection Fails** | Show duplicate txns | Manual audit | Run cleanup batch job | 24h |

### Data Consistency

```
Eventual Consistency:
├─ Transaction may appear in Redis cache before PostgreSQL
├─ Plaid sync may be delayed (up to 24 hours)
├─ Insights may be stale (updated nightly)
└─ Acceptable: User expects near-real-time, not instant

ACID Guarantees:
├─ Balance updates: SERIALIZABLE isolation
├─ Budget calculations: ACID guarantee
└─ Ledger writes: Durability (WAL)
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Alert |
|--------|--------|-------|
| Dashboard load time | <3s p95 | >5s |
| Sync success rate | 99.5% | <99% |
| Categorization accuracy | 95% | <93% |
| Duplicate detection precision | 99% | <98% |
| Redis hit rate | 90% | <85% |
| DB query latency p99 | 100ms | >200ms |
| Plaid API latency p99 | 2s | >3s |

---

## 10. Trade-offs & Alternatives

| Decision | Chosen | Alternative | Rationale |
|----------|--------|---|--|
| **Bank Integration** | Plaid API | Direct bank APIs | Plaid reduces complexity, covers 99% institutions |
| **Transaction Categorization** | ML (LightGBM) | Rule-based | ML adapts to user behavior, 95% accuracy |
| **Sync Frequency** | Daily batch | Real-time streaming | Daily balances cost/complexity trade-off |
| **Deduplication** | Fuzzy matching | User manual | Automation reduces friction, high precision |

---

## 11. Summary

This Personal Finance Aggregator system handles 10M active users with 35M connected bank accounts and 3.5B+ annual transactions. PostgreSQL provides ACID guarantees for user accounts and financial snapshots. Redis caches hot data (balances, budgets) with 5-minute TTL for fast dashboard loads (<3 seconds). MongoDB stores immutable transaction logs for audit. Transaction categorization uses LightGBM ML model achieving 95% accuracy with weekly retraining. Fuzzy matching deduplication prevents duplicate entries from multi-bank transfers with 99.5% precision. Plaid API integration supports 12,000+ institutions across US, Canada, UK, and Europe. Daily batch sync at 2 AM processes 35M accounts in parallel, with async processing for immediate transaction categorization and balance updates. Real-time budget alerts push notifications when spending exceeds thresholds, while nightly insights batch job generates AI-powered recommendations for spending reduction and savings optimization.

---

## 12. References

- Mint.com Architecture: https://www.infoq.com/news/2012/12/intuit-mint-acquistion/
- Plaid API Documentation: https://plaid.com/docs/
- Transaction Categorization ML: https://www.kaggle.com/datasets/ealaxi/bank-transaction-classification
- PostgreSQL Partitioning: https://www.postgresql.org/docs/current/ddl-partitioning.html
- Real-time Insights Systems: https://www.confluent.io/blog/real-time-financial-alerts-kafka/
- Financial Data Aggregation: https://martinfowler.com/articles/patterns-of-distributed-systems/
