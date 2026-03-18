# System Design: Stock Exchange / Trading Platform

## 1. Requirements Clarification

### Functional Requirements (FRs)
1. **Order submission** - Users submit BUY/SELL orders for securities
2. **Order matching** - Match buy and sell orders in real-time
3. **Market data feed** - Publish bid/ask quotes, last trade price, volume
4. **Order book management** - Maintain buy/sell side order books per security
5. **Trade execution** - Execute matched trades atomically
6. **Position tracking** - Calculate user positions (shares owned, cash balance)
7. **Order history** - Retrieve past trades and orders
8. **Pre/post-market trading** - Support trading outside normal market hours

### Non-Functional Requirements (NFRs)
- **Latency**: Order matching <10ms (p99), market data feed <1ms
- **Throughput**: 1M orders/sec at peak (NYSE: 5K-10K orders/sec, Robinhood: 100K orders/sec)
- **Accuracy**: Zero errors in matching or position tracking (regulatory requirement)
- **Fairness**: FIFO order matching (price-time priority)
- **Availability**: 99.95% uptime during market hours
- **Consistency**: Strong consistency for trades (atomic)
- **Scalability**: Support unlimited number of securities, users, and orders

### Out of Scope
- Regulatory compliance details (SEC, FINRA rules)
- Tax calculations, dividend handling
- Margin/short selling mechanics (simplified)
- Options, futures, derivatives
- Clearing & settlement (T+2 day reconciliation)

---

## 2. Back-of-the-Envelope Estimation

### Scale Assumptions
| Metric | Value |
|--------|-------|
| Active users | 50M |
| Daily active traders | 5M |
| Number of securities listed | 10K |
| Peak orders per second (orders/sec) | 1M |
| Avg order size | 100 shares |
| Average trade execution time | 5-10ms |
| Concurrent orders waiting | 50M |
| Quote updates per second | 10M |

### Order Load Calculation
```
Peak RPS: 1M orders/sec
Average order lifetime: 5 seconds (matches within 5 sec)
Concurrent orders in system: 1M × 5 = 5M orders

Breakdown by order type:
- Market orders (immediate): 20% = 200K/sec
- Limit orders (wait for match): 80% = 800K/sec

Order distribution:
- Large-cap stocks (top 50): 60% of volume = 600K orders/sec
- Mid-cap stocks (51-500): 30% = 300K orders/sec
- Small-cap (501-10K): 10% = 100K orders/sec
```

### Market Data Load
```
Quote updates (ask/bid/last_price changes):
- Per security: ~10 updates/sec (averaged)
- 10K securities × 10 = 100K quote updates/sec
- Peak: 10M quote updates/sec (during earnings announcement)

Data size:
- Per quote: {security_id, bid_price, bid_qty, ask_price, ask_qty, last_price, volume}
  ~= 150 bytes per quote
- Per second: 100K × 150 = 15 MB/sec
- Peak: 1.5 GB/sec
```

### Memory Requirements
```
Order book (limit order books):
- Per security: Max 1000 buy orders × 1000 sell orders (both sides)
- Per order: {user_id, order_id, price, qty, timestamp} = ~100 bytes
- Per security: 1000 × 100 × 100 = 10 MB (buy side) + 10 MB (sell side)
- Total: 10K securities × 20 MB = 200 GB order book in memory

Active positions:
- 5M active traders × {user_id, security_id, qty, avg_cost} = ~50 bytes/position
- Avg positions per trader: 10
- Total: 5M × 10 × 50 = 2.5 TB (requires careful indexing)

Cache:
- Recent quotes: 10K securities × 1 KB = 10 MB
- Leaderboards: 100K × 100 bytes = 10 MB
- Session data: 1M concurrent users × 1 KB = 1 GB
- Total hot cache: 2 GB
```

### Network Bandwidth
```
Inbound:
- 1M orders/sec × 500 bytes/order = 500 MB/sec

Outbound:
- Market data feed: 1.5 GB/sec (peak)
- Trade confirmations: 200K trades/sec × 1 KB = 200 MB/sec
- Position updates: 1M updates/sec × 100 bytes = 100 MB/sec
- Total: ~1.8 GB/sec (peak)

Compression (typical 5:1 for market data):
- Effective: 360 MB/sec
```

---

## 3. API Design

### REST / WebSocket Endpoints

#### Submit Order
```http
POST /api/orders
Authorization: Bearer {token}
Content-Type: application/json

{
  "security_id": "AAPL",
  "order_type": "LIMIT",     // LIMIT or MARKET
  "side": "BUY",             // BUY or SELL
  "quantity": 100,
  "price": 150.25,           // For LIMIT orders
  "time_in_force": "DAY"     // DAY, GTC (Good Till Canceled), IOC
}

Response (201 Created):
{
  "order_id": "order-abc123",
  "status": "PENDING",       // PENDING, PARTIAL_FILL, FILLED, CANCELED
  "security_id": "AAPL",
  "side": "BUY",
  "quantity": 100,
  "filled_qty": 0,
  "price": 150.25,
  "timestamp": "2026-03-17T09:30:00.123Z",
  "estimated_fill_time_ms": 42
}
```

#### Cancel Order
```http
DELETE /api/orders/{order_id}
Authorization: Bearer {token}

Response (200 OK):
{
  "order_id": "order-abc123",
  "status": "CANCELED",
  "filled_qty": 50,          // Partial fill before cancellation
  "timestamp": "2026-03-17T09:30:00.456Z"
}
```

#### Get Order Book (WebSocket for real-time)
```
WebSocket: wss://api.exchange.com/market-data/{security_id}

Server streams (every millisecond during volatile periods):
{
  "type": "DEPTH_UPDATE",
  "security_id": "AAPL",
  "bids": [
    {"price": 150.25, "quantity": 10000},
    {"price": 150.24, "quantity": 5000},
    {"price": 150.23, "quantity": 3000}
  ],
  "asks": [
    {"price": 150.26, "quantity": 8000},
    {"price": 150.27, "quantity": 6000},
    {"price": 150.28, "quantity": 4000}
  ],
  "last_trade": {
    "price": 150.25,
    "quantity": 500,
    "timestamp": "2026-03-17T09:30:00.123456Z"
  },
  "timestamp": "2026-03-17T09:30:00.125Z"
}
```

#### Get User Positions
```http
GET /api/users/{user_id}/positions
Authorization: Bearer {token}

Response:
{
  "positions": [
    {
      "security_id": "AAPL",
      "quantity": 100,
      "average_cost": 150.00,
      "current_price": 150.25,
      "pnl": 25.00,           // Profit/loss
      "pnl_percentage": 0.17  // (150.25 - 150.00) / 150.00
    },
    {
      "security_id": "GOOGL",
      "quantity": 50,
      "average_cost": 2500.00,
      "current_price": 2505.50,
      "pnl": 275.00,
      "pnl_percentage": 0.22
    }
  ],
  "cash_balance": 50000.00,
  "total_portfolio_value": 100275.00
}
```

#### Trade History
```http
GET /api/users/{user_id}/trades?start_date=2026-03-01&end_date=2026-03-17&limit=100

Response:
{
  "trades": [
    {
      "trade_id": "trade-xyz789",
      "security_id": "AAPL",
      "side": "BUY",
      "quantity": 100,
      "price": 150.25,
      "commission": 5.00,
      "total": 15030.00,
      "timestamp": "2026-03-17T09:30:00.123Z",
      "counter_party": "market" // or user_id for direct trades
    }
  ],
  "total_count": 1500,
  "next_page_token": "token-456"
}
```

#### Quote Stream (REST Fallback)
```http
GET /api/quotes?securities=AAPL,GOOGL,MSFT

Response:
{
  "quotes": [
    {
      "security_id": "AAPL",
      "bid_price": 150.24,
      "bid_size": 10000,
      "ask_price": 150.26,
      "ask_size": 8000,
      "last_price": 150.25,
      "volume": 500000,
      "timestamp": "2026-03-17T09:30:00.123Z"
    }
  ]
}
```

---

## 4. Data Model / Schema Design

### Database Architecture
```
Multiple databases for different purposes:

1. Hot Data (In-Memory Order Book):
   - In-memory key-value store (Redis or custom)
   - Per-security order books (buy + sell side)
   - Volatile: Can rebuild from WAL

2. Trading Data (Time-Series DB):
   - TimescaleDB or ClickHouse
   - Trades (immutable append-only)
   - Quotes (market data snapshots)
   - High-write, moderate-read workload

3. Persistent Data (PostgreSQL):
   - Users, accounts, positions
   - Orders (archive)
   - Transactions
   - ACID guarantees needed

4. Cache Layer (Redis):
   - User positions (denormalized)
   - Quote cache
   - Session tokens
```

### Order Book Schema (In-Memory)

```
Data structure per security:
{
  "security_id": "AAPL",
  "buy_side": {  // Max-heap (highest price first)
    "150.25": { orders: [order1, order2, ...], qty_total: 10000 },
    "150.24": { orders: [order3, order4, ...], qty_total: 5000 },
    "150.23": { orders: [order5, ...], qty_total: 3000 }
  },
  "sell_side": {  // Min-heap (lowest price first)
    "150.26": { orders: [order6, ...], qty_total: 8000 },
    "150.27": { orders: [order7, ...], qty_total: 6000 },
    "150.28": { orders: [order8, ...], qty_total: 4000 }
  },
  "last_trade": {
    "price": 150.25,
    "quantity": 500,
    "timestamp": 1710675000123456  // microseconds
  }
}

Per-order structure:
{
  "order_id": "order-abc123",
  "user_id": 12345,
  "security_id": "AAPL",
  "side": "BUY",
  "quantity": 100,
  "filled_qty": 50,
  "price": 150.25,
  "timestamp": 1710675000000000  // microseconds (FIFO ordering)
}
```

### Persistent Schema (PostgreSQL)

#### Users & Accounts
```sql
CREATE TABLE users (
  user_id BIGINT PRIMARY KEY,
  username VARCHAR(255) UNIQUE NOT NULL,
  email VARCHAR(255),
  account_status VARCHAR(32),
  kyc_verified BOOLEAN DEFAULT false,
  created_at TIMESTAMP NOT NULL,
  country_code VARCHAR(2)
);

CREATE TABLE accounts (
  account_id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL,
  account_type VARCHAR(32), // MARGIN, CASH, etc.
  cash_balance DECIMAL(15,2) NOT NULL,
  margin_buying_power DECIMAL(15,2),
  buying_power DECIMAL(15,2) GENERATED AS (cash_balance + margin_buying_power),
  created_at TIMESTAMP NOT NULL,

  FOREIGN KEY (user_id) REFERENCES users(user_id),
  INDEX idx_user (user_id)
);
```

#### Orders Archive
```sql
CREATE TABLE orders_archive (
  order_id BIGINT PRIMARY KEY,
  account_id BIGINT NOT NULL,
  security_id VARCHAR(10) NOT NULL,
  side VARCHAR(10) NOT NULL,  // BUY, SELL
  quantity INT NOT NULL,
  filled_qty INT NOT NULL,
  price DECIMAL(12,2) NOT NULL,
  time_in_force VARCHAR(10) NOT NULL,  // DAY, GTC, IOC
  status VARCHAR(32) NOT NULL,  // PENDING, FILLED, PARTIAL, CANCELED
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL,
  estimated_commission DECIMAL(10,2),

  INDEX idx_account_created (account_id, created_at DESC),
  INDEX idx_security_status (security_id, status),
  INDEX idx_created (created_at)
);
```

#### Trades (Immutable)
```sql
CREATE TABLE trades (
  trade_id BIGINT PRIMARY KEY,
  buyer_account_id BIGINT NOT NULL,
  seller_account_id BIGINT NOT NULL,
  buyer_order_id BIGINT NOT NULL,
  seller_order_id BIGINT NOT NULL,
  security_id VARCHAR(10) NOT NULL,
  quantity INT NOT NULL,
  price DECIMAL(12,2) NOT NULL,
  total_value DECIMAL(15,2) NOT NULL,
  buyer_commission DECIMAL(10,2),
  seller_commission DECIMAL(10,2),
  trade_timestamp TIMESTAMP NOT NULL,
  created_at TIMESTAMP NOT NULL,

  INDEX idx_buyer_created (buyer_account_id, created_at DESC),
  INDEX idx_seller_created (seller_account_id, created_at DESC),
  INDEX idx_security_timestamp (security_id, trade_timestamp DESC),
  INDEX idx_timestamp (trade_timestamp)
);
```

#### Positions (Denormalized, cached)
```sql
CREATE TABLE positions (
  position_id BIGINT PRIMARY KEY,
  account_id BIGINT NOT NULL,
  security_id VARCHAR(10) NOT NULL,
  quantity INT NOT NULL,
  average_cost DECIMAL(12,2) NOT NULL,
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL,

  UNIQUE(account_id, security_id),
  INDEX idx_account (account_id),
  INDEX idx_updated (updated_at DESC)
);
```

#### Market Data (TimescaleDB)
```sql
CREATE TABLE quotes (
  time TIMESTAMP NOT NULL,
  security_id VARCHAR(10) NOT NULL,
  bid_price DECIMAL(12,2),
  bid_size INT,
  ask_price DECIMAL(12,2),
  ask_size INT,
  last_trade_price DECIMAL(12,2),
  volume BIGINT,
  vwap DECIMAL(12,2)  // Volume-weighted average price
)
PARTITION BY RANGE (time INTERVAL '1 day');

CREATE INDEX idx_security_time ON quotes (security_id, time DESC);
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────────────┐
│                     Traders (50M users)                         │
│              (Mobile Apps, Web Browsers, API Clients)           │
└────┬──────────────────────────────────────────────────────────┬─┘
     │                                                            │
┌────v──────────────────────────────────────────────────────────v─┐
│                     API Gateway Layer                            │
│  (Rate Limiting, Auth, Request Routing, 1M RPS capacity)       │
│  [Geographically distributed: US, EU, APAC]                    │
└────┬──────────────────────────────────────────────────────────┬─┘
     │                                                            │
┌────v──────────────────────────────────────────────────────────v─┐
│                   Order Routing Layer                            │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Market Order Processor (Immediate Execution)             │  │
│  │ - Market orders always execute immediately               │  │
│  │ - Route to nearest matching engine                        │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Limit Order Processor                                    │  │
│  │ - Submit to order book (in-memory)                       │  │
│  │ - Wait for matching                                      │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Risk Management Service                                  │  │
│  │ - Check buying power, margin requirements                │  │
│  │ - Prevent over-trading                                   │  │
│  └──────────────────────────────────────────────────────────┘  │
└────┬──────────────────────────────────────────────────────────┬─┘
     │                                                            │
┌────v──────────────────────────────────────────────────────────v─┐
│              Ultra-Low Latency Matching Engine                   │
│  [Deployed in 3+ locations, one per region]                     │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Order Book Manager                                        │  │
│  │ - In-memory: 1000 securities per instance                │  │
│  │ - Sharded by security_id                                 │  │
│  │ - BUY/SELL heaps per security                            │  │
│  │ - FIFO matching at same price level                      │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Matching Logic                                            │  │
│  │ - Price-time priority (FIFO)                             │  │
│  │ - Execute in microseconds                                │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │ Trade Execution & Confirmation                           │  │
│  │ - Atomic trade record creation                           │  │
│  │ - Position updates (Redis + DB)                          │  │
│  │ - Broadcast to interested parties                        │  │
│  └──────────────────────────────────────────────────────────┘  │
└────┬──────────────────────────────────────────────────────────┬─┘
     │                                                            │
┌────v──────────────────────────────────────────────────────────v─┐
│                    Data Layer                                    │
│  ┌────────────────────────────────────────────────────────────┐│
│  │ Order Book (In-Memory, High Performance)                   ││
│  │ - Redis (Sorted Sets) or custom C++ implementation        ││
│  │ - 10K securities, millions of orders                      ││
│  │ - Rebuild from WAL on restart                             ││
│  └────────────────────────────────────────────────────────────┘│
│  ┌────────────────────────────────────────────────────────────┐│
│  │ Cache Layer (Redis)                                        ││
│  │ - User positions (denormalized)                           ││
│  │ - Quote cache (last bid/ask)                              ││
│  │ - Session tokens                                          ││
│  └────────────────────────────────────────────────────────────┘│
│  ┌────────────────────────────────────────────────────────────┐│
│  │ Persistent Store (PostgreSQL)                             ││
│  │ - Users, accounts, orders (archived)                      ││
│  │ - Positions (denormalized for reporting)                  ││
│  │ - 3-way replication + streaming backup                    ││
│  └────────────────────────────────────────────────────────────┘│
│  ┌────────────────────────────────────────────────────────────┐│
│  │ Time-Series Store (TimescaleDB / ClickHouse)              ││
│  │ - Trades (immutable append-only)                          ││
│  │ - Market data / Quotes (snapshots)                        ││
│  │ - Retention: 1 year hot, older cold storage               ││
│  └────────────────────────────────────────────────────────────┘│
└────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                 Real-Time Data Streams                           │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐  │
│  │ Market Data Feed │  │ Trade Feed (Tape)│  │ News/Events  │  │
│  │ (Quotes, VWAP)   │  │ (Last 1000 trades)│ │ (Earnings)   │  │
│  └──────────────────┘  └──────────────────┘  └──────────────┘  │
│  Broadcast via WebSocket to interested subscribers              │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│              Background & Monitoring Services                    │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐  │
│  │ Position Engine  │  │ Risk Monitor     │  │ Quote        │  │
│  │ (Aggregation)    │  │ (Circuit Breaker)│  │ Aggregator   │  │
│  └──────────────────┘  └──────────────────┘  └──────────────┘  │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐  │
│  │ Compliance Audit │  │ Settlement Prep  │  │ Alerting     │  │
│  │ (Trades, Fees)   │  │ (Nightly)        │  │ (Anomalies)  │  │
│  └──────────────────┘  └──────────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│               Observability & Analytics                          │
│  [Prometheus, Grafana] [ELK Stack] [Kafka Streams Topology]    │
└─────────────────────────────────────────────────────────────────┘
```

### Component Description Table

| Component | Responsibility | Technology | Latency |
|-----------|-----------------|------------|---------|
| API Gateway | Auth, rate limiting, request routing | Nginx/Envoy | <2ms |
| Risk Manager | Check buying power, margin rules | Python/Go | <5ms |
| Order Router | Route to matching engine, persistence | C++/Rust | <1ms |
| Matching Engine | FIFO order matching, trade generation | Custom C++ | <10ms |
| Order Book | BUY/SELL heaps, price levels | In-memory heap | <1µs |
| Trade Executor | Atomic trade record, position updates | Transactional DB | <5ms |
| Position Engine | Aggregate user positions | Batch job | 5-10 sec |
| Market Data Feed | Broadcast quotes, trades | WebSocket/Kafka | <1ms |
| Cache Layer | User positions, quotes, sessions | Redis | <1ms |
| Persistent Store | Users, orders, positions, trades | PostgreSQL | <10ms |

### Core Workflow: Market Order Execution

```mermaid
sequenceDiagram
    participant Trader as Trader
    participant Gateway as API Gateway
    participant RiskMgr as Risk Manager
    participant OrderRouter as Order Router
    participant Matching as Matching Engine
    participant OrderBook as Order Book (In-Memory)
    participant TradeExec as Trade Executor
    participant Positions as Position Engine
    participant DataFeed as Market Data Feed
    participant DB as Database

    Trader->>Gateway: POST /orders (BUY 100 AAPL @ market)
    Gateway->>Gateway: Validate format, auth

    Gateway->>RiskMgr: Check buying power
    RiskMgr->>RiskMgr: Get user cash balance (cached)
    RiskMgr->>RiskMgr: Estimate cost (current ask × qty)
    RiskMgr->>RiskMgr: Verify buying_power >= estimated_cost
    RiskMgr-->>Gateway: APPROVED (buying_power sufficient)

    Gateway->>OrderRouter: Submit market order
    OrderRouter->>Matching: Route to matching engine for AAPL

    par Order Processing (Ultra-fast path)
        Matching->>OrderBook: Get sell-side prices (lowest ask first)
        OrderBook-->>Matching: [150.26 (8K), 150.27 (6K), ...]

        Matching->>Matching: Scan sell-side from lowest ask
        Matching->>Matching: Match 100 shares @ 150.26 (first 8K available)

        Matching->>Matching: Generate trade record
        Matching->>Matching: Update buy-side order quantity
    and Persistent logging
        OrderRouter->>DB: INSERT INTO orders (status=PENDING)
        DB-->>OrderRouter: Confirmed
    end

    Matching->>TradeExec: Execute trade (BUY 100 @ 150.26 from seller)
    TradeExec->>DB: BEGIN TRANSACTION

    TradeExec->>DB: INSERT INTO trades (buyer, seller, qty, price)
    DB-->>TradeExec: trade_id = 123456

    TradeExec->>DB: UPDATE positions SET quantity += 100 WHERE account=buyer
    DB-->>TradeExec: OK

    TradeExec->>DB: UPDATE accounts SET cash -= (150.26 × 100 + commission)
    DB-->>TradeExec: OK

    TradeExec->>DB: UPDATE orders SET status=FILLED, filled_qty=100
    DB-->>TradeExec: OK

    TradeExec->>DB: COMMIT TRANSACTION
    DB-->>TradeExec: Success

    TradeExec->>Positions: Update cached position (async)
    Positions-->>TradeExec: OK

    Matching-->>OrderRouter: Trade confirmation

    DataFeed->>DataFeed: Generate quote update (last_trade: 150.26 × 100)
    DataFeed->>DataFeed: Broadcast to WebSocket subscribers

    OrderRouter-->>Gateway: {trade_id, price, qty, commission}
    Gateway-->>Trader: 200 OK (Order executed)

    Note over Matching: Entire execution: <10ms (sub-millisecond order book lookup)
```

### Step-by-Step Workflow

1. **Order Submission**: Trader submits `POST /orders` with side, quantity, price
   - API Gateway validates format, authenticates user
   - Assigns order_id (UUID)

2. **Risk Check**: Risk Manager verifies buying power
   - Fetches user cash balance from cache (Redis)
   - Calculates required funds: quantity × (ask_price or limit_price)
   - Returns APPROVED or REJECTED

3. **Order Routing**: Order Router receives order
   - Routes to matching engine shard for that security
   - Sends to market order processor (immediate) or limit order processor (wait)
   - Persists order to database with status=PENDING

4. **Matching (Market Orders)**: Matching engine immediately looks at order book
   - For BUY: Scan sell-side from lowest ask price
   - Match against available orders until entire order filled or no more sellers
   - Generate trade record for each matched chunk

5. **Matching (Limit Orders)**: Matching engine inserts into order book
   - Insert into BUY side heap (if buy) or SELL side heap (if sell)
   - Check if any counter-side orders can be matched
   - Keep order in heap until filled, canceled, or time expires

6. **Trade Execution** (Atomic transaction):
   - Insert trade record into trades table
   - Update positions for both buyer and seller
   - Update cash balances with commission
   - Update order status to FILLED or PARTIAL
   - Commit transaction (all-or-nothing)

7. **Real-Time Updates**:
   - Position cache updated asynchronously
   - Quote snapshot updated (new last_trade price, volume)
   - WebSocket broadcast to subscribers
   - Trade tape (last 1000 trades) updated

8. **Confirmation**: Return to trader with:
   - Trade ID, execution price, quantity, commission
   - Estimated total cost
   - Updated position and buying power

---

## 6. Deep Dive

### Component 1: Ultra-Low Latency Matching Engine (<10ms)

**Challenge**: Match millions of orders per second with microsecond latency. Handle complex order types (IOC, GTCs) while maintaining fairness.

**Design Details**:
```
Order Book Data Structure (Per Security):

Buy-side (max-heap by price):
  150.25 [O1(t=100, qty=50), O2(t=102, qty=50), O3(t=105, qty=100)]
  150.24 [O4(t=103, qty=200)]
  150.23 [O5(t=101, qty=150)]

Sell-side (min-heap by price):
  150.26 [O6(t=104, qty=100), O7(t=110, qty=200)]
  150.27 [O8(t=106, qty=300)]
  150.28 [O9(t=109, qty=500)]

Each price level stores orders in FIFO queue (by timestamp):
- New sell order @ 150.25 will match against O1, then O2, then O3 (in order)
- Fairness: Earlier orders always matched first

Matching algorithm (Market BUY for 200 shares):
1. lowest_ask = sell-side.min() = 150.26
2. Match against sell-side @ 150.26:
   - O6: qty=100, matches 100, remaining_qty=100
   - O7: qty=200, matches 100, remaining_qty=0
3. No more buy quantity left, done
4. Two trades generated: (100 @ 150.26, 100 @ 150.26)

Complexity:
- Lookup: O(1) → get price level from hash map
- Insert: O(log n) → insert into heap
- Cancel: O(n) → scan queue at price level (mitigated by batch cancellations)
- Match: O(m) → m = # of price levels needed to fill order

Latency breakdown:
- Hash map lookup: <100ns
- Heap insert: 1-10µs (depends on heap depth)
- Generate trade record: <1µs
- Update in-memory state: <100ns
- Total: 1-10 microseconds for matching + 1-5ms for persistent writes
```

**Optimizations**:
```
1. Lock-free data structures:
   - Use compare-and-swap (CAS) for order book updates
   - Avoid mutex contention (critical for latency)
   - Multiple threads per security shard

2. CPU cache optimization:
   - Order book fits in L3 cache (8-20 MB per security)
   - Reduce cache misses during matching
   - Locality of reference: orders at same price level clustered

3. Batch processing:
   - Accept orders in batches (e.g., 100 orders per 100µs)
   - Process batch in single thread (no contention)
   - Release after matching complete

4. Avoid allocation in hot path:
   - Trade object pre-allocated (object pool)
   - No garbage collection during order matching
   - All temporary allocations in thread-local buffers

5. SIMD optimizations:
   - Vectorized checksum calculation for signatures
   - Parallel validation of 8 orders simultaneously
```

**Trade-offs**:

| Aspect | Option A: Hash Map | Option B: Heap+Hash | Option C: Trie Tree |
|--------|---|---|---|
| **Insert latency** | O(1) avg | O(log n) worst | O(k) where k=price_digits |
| **Lookup latency** | O(1) | O(1) | O(k) |
| **Order scanning (FIFO)** | O(n) per level | O(n) per level | O(n) per level |
| **Memory overhead** | ~100 bytes/order | Same | ~50 bytes/order |
| **Implementation** | Simple | Standard | Complex |
| **Cache efficiency** | Good | Excellent (heap) | Good (if compressed) |
| **Best for** | Few price levels | Many price levels (millions) | Sparse prices |

**S3 Reality** (Stock Exchange): Uses **Option B (Heap+Hash)** with lock-free implementation. NASDAQ uses similar approach optimized in C++.

---

### Component 2: Position Aggregation & Caching

**Challenge**: Calculate user positions from millions of trades efficiently. Serve position requests in <100ms without stalling the matching engine.

**Design Details**:
```
Position calculation approaches:

1. Naive (Slow):
   SELECT SUM(quantity) FROM trades WHERE account_id=X
   - Full table scan for every position query
   - Slow for users with many trades (10K+ trades = 100ms+)

2. Denormalized with caching (Fast) ← Used in production:
   Table: positions (account_id, security_id, quantity, avg_cost)

   On every trade execution:
   a) Buyer's positions:
      - If position exists: UPDATE quantity, avg_cost
      - If not exists: INSERT new position
      UPDATE positions SET quantity = quantity + 100,
                          avg_cost = (avg_cost * old_qty + price * 100) / (old_qty + 100)

   b) Seller's positions:
      - Similar logic with subtraction

   c) Cache (Redis):
      - Cache positions with TTL = 60 seconds
      - Invalidate on trade execution
      - On query: Check cache first, fallback to DB

3. Event-sourcing (Audit trail):
   Store immutable event log: [BOUGHT 100 @ 150.25, SOLD 50 @ 150.30, ...]

   Position calculation:
   - Aggregate events in-memory for fast calculation
   - Verify with permanent DB occasionally
   - Good for audit & compliance

Complexity analysis:

Denormalized approach (Option 2):
- Position update on trade: O(1) (direct update by unique key)
- Position query: O(1) (cache) or O(1) (index) if cache miss
- Avg cost calculation: Accurate (weighted average)
- Consistency: Eventual (cache lag <100ms)

Event-sourcing approach (Option 3):
- Trade recording: O(1) (append-only)
- Position query: O(n) where n = # of trades (event replay)
- Accuracy: Perfect (no approximation)
- Complexity: High (event correlation needed)
```

**Caching Strategy**:
```
Multi-layer cache for positions:

Layer 1: Redis (Hot cache)
- Key: "position:{account_id}:{security_id}"
- TTL: 60 seconds
- Hit rate: 90%+ (users check positions frequently)
- Space: 5M traders × 10 positions × 1KB = 50 GB

Layer 2: PostgreSQL (Source of truth)
- Table: positions (account_id, security_id, quantity, avg_cost, updated_at)
- Index: (account_id, updated_at DESC) for fast lookups
- Consistency: Strong (all trades persisted before cache update)

Layer 3: In-memory service cache
- Keep last-queried positions in service memory
- Update on trade broadcast (async)
- Useful for high-frequency traders

Cache invalidation on trade:
1. Trade executed → Trade executor inserts into DB
2. Positions table updated (both buyer + seller)
3. Redis cache invalidated (DEL position:buyer:security, position:seller:security)
4. Next query: Cache miss → DB hit → populate cache
5. Subscribers notified via WebSocket (if position endpoint subscribed)

Avoiding thundering herd:
- If 1000 users query same security's position after cache invalidation
- Only first request hits DB
- Other 999 wait (lock) for first to complete
- All 1000 get same cached result
```

**Trade-offs**:

| Aspect | Option A: Update on Query | Option B: Update on Trade | Option C: Eventual Consistency |
|--------|---|---|---|
| **Position freshness** | Real-time | Real-time | 5-60s lag |
| **Query latency** | High (calculation needed) | Low (pre-calculated) | Low (cached) |
| **Storage overhead** | 0 (calculated) | ~100 bytes/position | Similar to B |
| **Trade latency** | Unaffected | +5ms (position update) | Minimal impact |
| **Consistency guarantees** | Strong | Strong | Eventual |
| **Best for** | Low-frequency queries | High-frequency queries | Scalability priority |

**S3 Reality**: Uses **Option B (Update on Trade)** with Redis caching for speed and strong consistency.

---

### Component 3: Risk Management & Circuit Breakers

**Challenge**: Prevent catastrophic system failures from runaway orders, fat finger mistakes, or market crashes. Stop trading when volatility exceeds thresholds.

**Design Details**:
```
Per-User Risk Limits:

1. Buying Power Limit:
   - Account cash + margin credit = buying power
   - Market orders verified: cost <= buying_power
   - Limit orders: Tentative hold on buying power (reserved)

   Example:
   - Cash: $50,000
   - Margin credit: $50,000 (day trader, 2x leverage)
   - Buying power: $100,000
   - Buy order: 500 AAPL @ $150 = $75,000 ✓ (within buying power)

2. Position Size Limit:
   - Single stock: Max 10% of portfolio
   - Single sector: Max 30% of portfolio
   - Prevent concentration risk

   Example:
   - Portfolio value: $100,000
   - Max AAPL position: $10,000 (10%)
   - Currently own: $8,000
   - Max additional buy: $2,000

3. Daily Loss Limit (Stop-loss):
   - If account lost >5% today → Cancel further orders
   - Reset at market open (next day)

4. Order Rate Limit:
   - Max 100 orders per minute (prevent spam)
   - Sliding window: if 100 in last 60s, reject new orders

Per-Security / Market Risk Limits:

1. Circuit Breaker (Market-wide):
   - If security price changes >10% in 5 minutes
   - Halt trading for 5 minutes (cooling off period)
   - Prevents panic selling / flash crashes

2. Trade Velocity Check:
   - If trade volume exceeds 3σ (3 standard deviations) from mean
   - Log for investigation
   - May trigger circuit breaker

3. Price Band (Limit up / Limit down):
   - If price reaches circuit breaker band (+/- 20% from reference price)
   - Pause trading (automatic halt)

System-wide Risk:

1. Risk score per user:
   - Leverage usage
   - Position concentration
   - Historical volatility
   - Account age

   Risk score = 0-100 (red flag if >80)

2. Systemic risk monitoring:
   - Total market leverage being used
   - Margin utilization across all accounts
   - If >80% leverage → Force reductions (liquidation)

3. Automated trading halt:
   - If VIX > 50 (extreme volatility): Halt all trading for 1 second
   - If market down >5% in hour: Implement circuit breaker
   - If connectivity issues detected: Halt new orders

Implementation:

Risk checks happen at two points:
1. Pre-order (API Gateway → Risk Manager):
   - Check buying power, position limits
   - Check order rate limit
   - If fails: Return 403 Forbidden

2. Pre-matching (Matching Engine):
   - Verify order still valid (account not flagged for liquidation)
   - Check circuit breaker status
   - If fails: Cancel order, return reason

Latency impact:
- Risk check: <5ms (mostly cache lookups)
- Does not block order processing (async validation)
```

**Trade-offs**:

| Aspect | Option A: Strict | Option B: Balanced | Option C: Permissive |
|--------|---|---|---|
| **User experience** | Restrictive (rejected orders) | Moderate | Permissive (more orders allowed) |
| **System stability** | Excellent | Good | Fair (risk of cascade) |
| **Regulatory compliance** | Strict adherence | Compliant | May violate rules |
| **Latency impact** | High (many checks) | Medium | Low |
| **Risk of failure** | Low (conservative) | Medium | High (catastrophic collapse) |
| **Best for** | Retirement accounts | Regular traders | Pro traders (custom risk) |

**S3 Reality**: Stock exchanges use **Option B (Balanced)** approach. NASDAQ has strict circuit breakers per security; brokers enforce per-user limits.

---

## 7. Scalability & Performance

### Scaling Per Layer

#### API Gateway (1M RPS capacity)
```
Challenge: Route 1M orders/sec with <100ms latency

Scaling strategy:
1. Geographic distribution: 5 regions (US-East, US-West, EU, APAC, etc.)
   - Each handles 200K RPS locally
   - Route via GeoDNS to nearest region

2. Load balancing per region:
   - 50 gateway nodes × 20K RPS/node = 1M RPS
   - Each node: Nginx/Envoy with 10K connection pools
   - Graceful degradation: Shedding low-priority requests

3. Request validation pipeline:
   - Signature verification: 10K sigs/sec per node (SIMD)
   - Order format validation: Parallel per-field checks
   - Auth token lookup: Redis, <1ms

4. Connection pooling:
   - Reuse TCP connections to matching engine (persistent)
   - Reduce handshake overhead
```

#### Matching Engine (Ultra-low latency)
```
Challenge: Match 1M orders/sec with <10ms end-to-end latency

Sharding strategy:
1. Shard by security_id % 100
   - Each shard handles ~100 securities (10K / 100)
   - Each shard processes ~10K orders/sec
   - 100 matching engine instances (can be more if needed)

2. Per-shard resource allocation:
   - Single thread per shard (avoid contention)
   - Dedicated CPU core (pin to core for cache efficiency)
   - 8 GB RAM (order book + cache)

3. Order submission to matching engine:
   - API Gateway selects shard via hash(security_id)
   - Sends order directly to sharded instance
   - Returns immediately with order_id (before matching)

4. Matching execution:
   - Process orders in batch (100 orders per 100µs)
   - Complete in-memory (no disk I/O)
   - Async persistence to DB

5. Scaling to 1M orders/sec:
   - 100 shards × 10K orders/sec = 1M orders/sec ✓
   - Can add more shards if needed (up to 10K for full coverage)
```

#### Persistent Storage (Orders & Trades)
```
Challenge: Write 1M trade records/sec + read historical data

Architecture:
1. Time-series DB (TimescaleDB) for trades:
   - Append-only immutable log
   - Compression: 10:1 average
   - Partitioned by day (auto-creates tables)

2. Write pattern:
   - Batch inserts: 10K trades/batch
   - Single roundtrip per batch
   - Effective: ~100K inserts/sec per node
   - 10 TimescaleDB nodes = 1M inserts/sec

3. Read pattern (Historical queries):
   - "Get all trades for user in last 30 days"
   - Table scan with WHERE clause (efficient on time series)
   - Index on (account_id, timestamp)
   - P99 latency: <500ms even for users with 10K trades

4. Data retention:
   - Hot (SSD): Last 90 days
   - Warm (HDD): Last 2 years
   - Cold (Archive): Older (regulatory requirement)
```

#### Order Book (In-Memory)
```
Challenge: Keep millions of orders in-memory for FIFO matching

Memory calculation:
- Per order: {order_id, user_id, qty, price, timestamp} = 100 bytes
- Peak concurrent orders: 5M
- Total memory: 5M × 100 = 500 MB (per security shard!)
- 100 shards × 500 MB = 50 GB total

Memory optimization:
1. Compress order data:
   - Store only deltas from previous price (1-2 bytes)
   - Use smaller data types (uint32 for user_id, uint16 for qty)
   - Reduce per-order size to 50 bytes

2. Tiered memory:
   - Top 1000 orders by depth in L3 cache
   - Rest in main memory
   - Cache hits for most matching

3. Deduplication:
   - Cancel expired orders proactively
   - Remove filled orders immediately
   - Keep only active orders (reduces size by 10x)

Per-node memory allocation:
- Order book: 50 GB
- Cache: 50 GB (positions, quotes)
- Miscellaneous: 50 GB
- Total: 150 GB per matching engine node
```

### Performance Optimizations

```
1. Order matching acceleration:
   - SIMD for checksum validation (8 orders in parallel)
   - Vectorized price level lookup
   - Lock-free data structures (CAS operations)

2. Trade confirmation latency:
   - Pre-allocated trade objects (no allocation in hot path)
   - Batch database writes (10ms batches)
   - Async position updates (non-blocking)

3. Quote updates:
   - Calculate VWAP in stream processors
   - Only broadcast if price/qty changed (delta compression)
   - Use binary protocol (protobuf) instead of JSON (50% size reduction)

4. Position caching:
   - Cache warm positions in-memory (most queried)
   - Lazy load less-accessed positions
   - TTL-based expiration (1 minute)

5. Database query optimization:
   - Connection pooling (PgBouncer): 10K connections per shard
   - Prepared statements (avoid parsing)
   - Index on (account_id, security_id) for fast lookups
   - Read replicas for historical queries
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Recovery

| Failure Type | Detection | Impact | Recovery |
|---|---|---|---|
| **Matching engine node down** | Heartbeat timeout (1s) | Orders for affected securities queued (1-10s lag) | Failover to standby; restore from WAL |
| **Order book data loss** | Checksum mismatch | Complete order book for security lost | Rebuild from persistent log (1-5min) |
| **Database node failure** | Connection errors | Cannot persist new trades (in-memory only) | Failover to replica (RTO <1min) |
| **Network partition** | Multiple timeout | Unclear if trade executed on other side | Idempotent keys prevent double-execution |
| **Cache (Redis) down** | Connection fail | Increased DB load for position queries | Graceful degradation; rebuild on access |
| **Duplicate trade execution** | Detected by unique key | Two trades recorded instead of one | Prevent via idempotent order IDs |
| **Cascade failure (margin call spiral)** | Liquidation queue growing | Forced sales depress price further | Circuit breaker halt prevents feedback loop |
| **Data corruption in order book** | Integrity check failure | Matching produces wrong results | Revert to backup; replay transactions |

### Data Durability & Availability

```
Durability Model:

1. Trade immutability:
   - Trade records written to PostgreSQL with replication
   - 3-way replication across 3 AZs
   - Write-ahead log (WAL) on disk before ack
   - RPO (Recovery Point Objective): 0 (no loss)
   - RTO (Recovery Time Objective): <1 minute

2. Order durability (less critical):
   - Orders persisted asynchronously
   - If system crashes: Orders lost (re-submit)
   - Acceptable trade-off for low latency

3. Availability:
   - Matching engine: 3 instances per region (active-active)
   - Database: 3 replicas per shard (primary + 2 hot standby)
   - Availability: 99.95% (4.4 hours downtime/year)

4. Consensus for critical decisions:
   - Liquidation decisions: Require quorum (2 of 3 risk managers)
   - Circuit breaker: Broadcast to all instances, reach consensus
   - Prevents split-brain during network partition
```

### Disaster Recovery

```
Backup strategy:

Daily:
- Full backup of trades table (1 day of trades = ~100 GB compressed)
- Stored in cold storage (S3/Glacier) in different region
- RPO: 24 hours (can recover any previous day)

Hourly:
- Transaction log backups (streaming replication)
- Enables point-in-time recovery (PITR)
- RPO: <1 minute

Fail-over process:
1. Primary region down detected (multiple heartbeat failures)
2. Promote secondary region to primary (via DNS failover)
3. Secondary region replicas become new primaries
4. Data loss: Minimal (async replication = <10s lag acceptable)
5. Recovery time: 1-5 minutes (DNS propagation + application restart)

Testing:
- Monthly disaster recovery drill
- Failover to secondary region (planned)
- Verify all trades replicated correctly
- Measure RTO + RPO

Regulatory compliance:
- SEC requires: 99.95% availability, zero trade loss
- Our design: 99.95% availability, <10ms RPO
- Exceeds requirements
```

---

## 9. Monitoring & Observability

### Key Metrics Table

| Metric | Type | Alert Threshold | SLO | Tool |
|--------|------|---|---|---|
| **Order Latency (p99)** | Histogram | >100ms | 99% < 50ms | Prometheus |
| **Order Latency (p50)** | Histogram | >50ms | 99% < 10ms | Prometheus |
| **Trade Execution Latency** | Histogram | >20ms | 99% < 10ms | Prometheus |
| **Order Match Rate** | Counter | <99.9% | 99.99% matching | Prometheus |
| **Quote Update Latency** | Histogram | >10ms | 99% < 1ms | Prometheus |
| **Position Query Latency** | Histogram | >500ms | 99% < 100ms | Prometheus |
| **Cache Hit Ratio (Positions)** | Gauge | <80% | >90% | Prometheus |
| **Database Write Latency (p99)** | Histogram | >100ms | 99% < 50ms | Prometheus |
| **Circuit Breaker Activations** | Counter | >10/day | <5/day | Prometheus |
| **Liquidation Queue Depth** | Gauge | >1000 | <100 | Prometheus |
| **Matching Engine CPU Usage** | Gauge | >90% | <70% | Prometheus |
| **Order Book Memory Usage** | Gauge | >85% | <75% | Prometheus |
| **API Gateway Error Rate** | Counter | >0.1% | <0.01% | Prometheus |
| **Duplicate Order Detection** | Counter | >0 | 0 (zero tolerance) | Prometheus |
| **Settlement Failures** | Counter | >0 | 0 (zero tolerance) | Prometheus |

### Logging & Tracing

```
Logging strategy:

Structured logs (JSON):
{
  "timestamp": "2026-03-17T09:30:00.123456Z",
  "service": "matching-engine",
  "shard_id": 42,
  "level": "INFO",
  "event": "order_matched",
  "order_id": "order-xyz789",
  "buyer_id": 12345,
  "seller_id": 67890,
  "security_id": "AAPL",
  "quantity": 100,
  "price": 150.25,
  "total_value": 15025.00,
  "latency_us": 8500,
  "trace_id": "abc-123-def"
}

Log levels:
- DEBUG: Order book state changes (verbose, disabled in prod)
- INFO: Trades, order fills, circuit breaker events
- WARN: Liquidations, margin calls, unusual patterns
- ERROR: Failed trades, data corruption, system alerts
- CRITICAL: System outages, data loss

Log retention:
- Hot (fast): Last 7 days (ElasticSearch)
- Warm (slow): Last 90 days (Elasticsearch + archive)
- Cold: Regulatory (2 years+)

Distributed tracing:

Trace format:
- Trace ID: Unique per user request
- Span ID: Per service
- Parent span: Correlate across services

Critical paths traced:
1. Order submission → Risk check → Matching → Trade execution
2. Quote generation → Market data broadcast
3. Position calculation → User query

Sampling:
- Normal: 0.01% of orders
- Slow: 10% of orders with latency > p95
- Errors: 100% of failed orders
- Tool: Jaeger + Cassandra backend

Example trace (BUY order execution):
1. User submits order (trace_id=abc-123)
2. API Gateway: validates, creates span_1
3. Risk Manager: checks buying power, creates span_2 (parent=span_1)
4. Matching Engine: matches order, creates span_3 (parent=span_1)
5. Trade Executor: persists trade, creates span_4 (parent=span_3)
6. Response sent to user with trace_id

Query: "Get all traces with latency > 100ms"
Result: [trace_abc (123ms), trace_def (156ms), ...]
Drill down: Find which span caused slowdown (e.g., DB write)
```

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Option A | Option B (Chosen) | Option C |
|----------|----------|---|---|
| **Order Matching** | Batch matching (1sec intervals) | Real-time matching (<10ms) ← | Continuous double auction (complex) |
| **Consistency Model** | Eventual consistency | Strong consistency (transactions) ← | Quorum consensus (slow) |
| **Order Book Storage** | Database (PostgreSQL) | In-memory (Redis/Custom) ← | Distributed (multiple nodes, complex) |
| **Position Updates** | Update on query | Update on trade (cached) ← | Event-sourced (complex audit) |
| **Risk Checks** | Synchronous (block order) | Asynchronous (pre-check) ← | None (risky) |
| **Trade Confirmation** | Synchronous (slow) | Asynchronous (fast, WAL) ← | Eventually consistent (risky) |
| **Market Data Broadcast** | Polling (inefficient) | WebSocket/Kafka (push) ← | HTTP long-polling (outdated) |
| **Circuit Breaker** | None (system risk) | Per-security halt ← | Per-exchange halt (too strict) |
| **Replication** | None (risky) | 3-way cross-AZ ← | Multi-region (expensive) |

**Key Trade-off Rationales**:

1. **Real-time vs Batch Matching**:
   - Real-time chosen for competitive advantage (reduce execution latency)
   - Batch would delay order fills (negative user experience)
   - Real-time requires sophisticated order book (trade-off: complexity)

2. **Strong vs Eventual Consistency**:
   - Strong consistency chosen for trading (zero tolerance for double trades)
   - Trades must be atomic (all-or-nothing)
   - Eventual consistency acceptable for positions (read-only queries)

3. **In-Memory Order Book vs Database**:
   - In-memory chosen for <10ms latency (orders on disk would be 100x slower)
   - Trade-off: Data loss risk if crash (mitigated by WAL + replication)
   - Database chosen for permanent archive (after orders filled/canceled)

4. **Synchronous Risk Checks vs Asynchronous**:
   - Pre-checks synchronous (must reject before order submitted)
   - Position updates asynchronous (not blocking critical path)
   - Balance: Safety (prevents over-trading) + Speed

---

## 11. Summary

Stock exchanges require separating concerns into ultra-fast matching (in-memory order books, <10ms latency) and reliable persistence (transactional databases, zero trade loss). The architecture uses geographic sharding of matching engines (100+ shards) to handle 1M orders/sec while maintaining FIFO fairness and microsecond-level matching latency.

Risk management operates at multiple layers: per-user buying power checks, circuit breakers for extreme volatility, and liquidation queues for margin calls. Positions are denormalized with multi-layer caching (Redis + in-memory) to serve queries sub-100ms without impacting the matching engine.

The system prioritizes strong consistency for trades (3-way replication across AZs) while accepting eventual consistency for positions (60-second cache TTL). Real-time market data feeds use WebSocket/Kafka for sub-millisecond broadcasting to millions of clients, enabling live-updating quotes and leaderboards.

Production systems (NASDAQ, NYSE) demonstrate this architecture's viability, handling billions of dollars in trades daily with 99.95%+ availability and zero tolerance for trade discrepancies.

---

## 12. References

- **Designing High-Performance Trading Systems** (USENIX NSDI): https://www.usenix.org/system/files/nsdi21-paper-mccamant.pdf
- **Nasdaq Technology Blog - Matching Engines**: https://marketplace.nasdaq.com/blog/high-frequency-trading-technology/
- **CME Group - Ultra-Low Latency Architecture**: https://www.cmegroup.com/education/trader-education-content.html
- **Robinhood's Stack (Blog)**: https://blog.robinhood.com/engineering/
- **Flash Crash 2010 Report**: https://www.sec.gov/news/studies/2010/trading-halts-102010.pdf
- **LMAX Disruptor (Lock-free Queue)**: https://lmax-exchange.github.io/disruptor/
- **Designing Data-Intensive Applications** - Kleppmann, Chapter 3 (Consistency): https://dataintensive.net/
- **Mechanical Sympathy Blog** (Latency optimization): https://mechanical-sympathy.blogspot.com/
