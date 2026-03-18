# System Design: Vending Machine System

## 1. Requirements Clarification

### Functional Requirements
- Inventory management (track stock levels per item)
- Product selection via buttons/touchscreen
- Payment processing (cash, card, mobile)
- Dispense item to customer
- Handle change dispensing
- Monitor machine status remotely
- Restock notifications when items low
- Log all transactions
- Support multiple payment methods
- Price display and product information

### Non-Functional Requirements
- **Availability**: 99.9% uptime (must accept payments reliably)
- **Latency**: < 1 second for payment authorization
- **Reliability**: No double-dispensing or payment loss
- **Durability**: Transactions survive power loss
- **Scalability**: Support 100K+ vending machines globally
- **Security**: PCI DSS compliant payment processing
- **Offline Capability**: Operate without internet (limited)
- **Cost**: Minimize operational cost (restock frequency)

### Out of Scope
- Real-time demand prediction
- Autonomous restocking robots
- Nutritional information recommendations
- Facial recognition for age-restricted items
- Multi-language support beyond major languages

---

## 2. Back-of-the-Envelope Estimation

### Scale Assumptions
- **Total Vending Machines**: 100,000 globally
- **Machines per Location**: Average 2 machines (office, school, transit)
- **Transactions per Machine per Day**: 50 (busy location), 10 (slow)
- **Average Transactions**: 20 per machine per day
- **Daily Transactions Globally**: 100K machines × 20 = 2M transactions
- **Peak Hour**: 12-2 PM (lunch rush), 3-4 PM (afternoon snacks)
- **Peak Rate**: 2M / 24 hours = 83K RPS globally
- **Per-Machine Peak**: 100 transactions/hour (peak location)

### Product & Inventory
```
Items per machine: 30-60 slots
Typical machine: 40 items
Inventory level: Average 100 units per slot
Total units per machine: ~4,000 units
Restock frequency: Every 3-5 days (deplete ~10% weekly)

Daily cost impact:
- Restocking cost: 50 machines × $50 labor = $2,500
- Fuel/logistics: ~$1,500
- Total: ~$4,000/day for restocking 50 machines
- Economics: Each transaction must average $1.50+ to be profitable
```

### Revenue & Payment Processing
```
Daily transactions: 2M
Average transaction value: $2.50
Daily revenue: 2M × $2.50 = $5M
Monthly revenue: $150M
Annual revenue: $1.8B (if deployed worldwide)

Payment breakdown:
- Cash: 40% of transactions (800K)
- Card: 55% of transactions (1.1M)
- Mobile: 5% of transactions (100K)

Payment processing cost:
- Cash: $0 (internal handling)
- Card: 2.9% + $0.30 per transaction = 3.2%
- Mobile: 3.5% fee
- Average fee: ~2.5% of revenue = $125K/day
```

### Data & Connectivity
```
Data per transaction:
- Timestamp, product_id, price, payment_method, payment_id
- ~200 bytes per transaction

Daily data generated:
- 2M transactions × 200 bytes = 400 MB/day
- Inventory logs: ~100K machines × 100 updates/day = 10GB/day
- Machine diagnostics: ~100K machines × 1KB = 100MB/day
- Total: ~10.5 GB/day

Storage requirements:
- 365 days history: 3.8 TB
- 3 years: 11.4 TB (reasonable cloud storage)
- Cost: ~$250/month for cloud storage (S3)

Connectivity:
- Peak: 83K transactions/sec = 16 MB/sec (manageable)
- Most machines: Cellular 4G LTE connection
- Some: WiFi (if available at location)
```

---

## 3. API Design

### Cloud-Based REST API

#### Payment Authorization
```
POST /vending/payment/authorize
Request:
{
  "machine_id": "VM-12345-NYC",
  "transaction_id": "txn_abc123",
  "amount_cents": 250,
  "currency": "USD",
  "payment_method": "card",
  "card_token": "tok_visa_encrypted",
  "product_id": "DORITOS_001",
  "timestamp": 1710701400000
}

Response (200 OK):
{
  "authorization_id": "auth_xyz789",
  "amount": 250,
  "status": "authorized",
  "approved": true,
  "message": "Payment approved",
  "timestamp": 1710701400500
}

Response (402 Payment Required):
{
  "authorization_id": "auth_xyz789",
  "status": "declined",
  "approved": false,
  "error_code": "insufficient_funds",
  "message": "Card declined - insufficient funds"
}
```

#### Transaction Completion
```
POST /vending/transaction/complete
Request:
{
  "machine_id": "VM-12345-NYC",
  "transaction_id": "txn_abc123",
  "authorization_id": "auth_xyz789",
  "final_amount_cents": 250,
  "status": "success",
  "product_dispensed": true,
  "items": [
    {
      "product_id": "DORITOS_001",
      "quantity": 1,
      "slot": "A3"
    }
  ]
}

Response (200 OK):
{
  "transaction_id": "txn_abc123",
  "status": "completed",
  "receipt": {
    "machine_id": "VM-12345-NYC",
    "timestamp": "2026-03-17T12:30:00Z",
    "items": ["Doritos - $2.50"],
    "total": "$2.50",
    "payment_method": "visa"
  }
}
```

#### Inventory Update
```
POST /vending/inventory/update
Request:
{
  "machine_id": "VM-12345-NYC",
  "timestamp": 1710701400000,
  "inventory": [
    {
      "slot": "A1",
      "product_id": "COKE_001",
      "name": "Coca-Cola 12oz",
      "quantity": 12,
      "capacity": 20,
      "low_stock": false
    },
    {
      "slot": "A2",
      "product_id": "DORITOS_001",
      "name": "Doritos Cool Ranch",
      "quantity": 2,
      "capacity": 25,
      "low_stock": true,
      "alert_threshold": 5
    }
  ],
  "diagnostics": {
    "temperature": 4.2,
    "humidity": 45,
    "door_open": false,
    "cash_level": 1250,
    "battery_percent": 87
  }
}

Response (200 OK):
{
  "status": "inventory_updated",
  "machine_id": "VM-12345-NYC",
  "low_stock_alerts": ["A2"],
  "maintenance_alerts": []
}
```

#### Machine Status & Diagnostics
```
GET /vending/machines/{machine_id}/status
Response (200 OK):
{
  "machine_id": "VM-12345-NYC",
  "last_update": "2026-03-17T12:30:00Z",
  "status": "operational",
  "occupancy_rate": 0.85,
  "low_stock_items": ["A2"],
  "temperature": 4.2,
  "humidity": 45,
  "cash_level": 1250,
  "cash_full_at": 2000,
  "battery_percent": 87,
  "last_restock": "2026-03-15T08:00:00Z",
  "transactions_today": 42,
  "revenue_today": 105.50,
  "maintenance_required": false,
  "alerts": []
}
```

#### Offline Transaction Sync
```
POST /vending/transactions/sync
Request (batch of offline transactions):
{
  "machine_id": "VM-12345-NYC",
  "offline_transactions": [
    {
      "transaction_id": "txn_offline_1",
      "timestamp": 1710701100000,
      "amount": 250,
      "payment_method": "cash",
      "product_id": "COKE_001",
      "status": "completed"
    },
    {
      "transaction_id": "txn_offline_2",
      "timestamp": 1710701200000,
      "amount": 150,
      "payment_method": "card",
      "product_id": "CHIPS_001",
      "status": "pending_authorization"  // Will retry online
    }
  ]
}

Response (200 OK):
{
  "synced_count": 2,
  "failed_count": 0,
  "pending_authorization": ["txn_offline_2"]
}
```

---

## 4. Data Model / Schema Design

### Database Schema

#### Machines
```sql
CREATE TABLE machines (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  machine_id VARCHAR(50) UNIQUE NOT NULL,  -- VM-12345-NYC
  location_name VARCHAR(200),
  address VARCHAR(500),
  latitude DECIMAL(10, 8),
  longitude DECIMAL(11, 8),
  machine_type VARCHAR(50),  -- snacks, beverages, combo
  installation_date DATE,
  last_maintenance DATE,
  owner_id UUID,
  status VARCHAR(20) DEFAULT 'operational',  -- operational, maintenance, decommissioned
  cash_level INT DEFAULT 0,
  cash_capacity INT DEFAULT 2000,
  temperature_c DECIMAL(4, 1),
  humidity_percent INT,
  battery_percent INT,
  last_heartbeat TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),

  INDEX idx_status (status),
  INDEX idx_location (latitude, longitude),
  INDEX idx_last_heartbeat (last_heartbeat)
);
```

#### Products
```sql
CREATE TABLE products (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  sku VARCHAR(50) UNIQUE NOT NULL,
  name VARCHAR(200) NOT NULL,
  description TEXT,
  category VARCHAR(50),  -- snacks, beverages, candy, frozen
  price_cents INT NOT NULL,
  cost_cents INT NOT NULL,
  supplier_id UUID,
  barcode VARCHAR(20),
  image_url VARCHAR(500),
  expiry_days INT,
  storage_requirements VARCHAR(50),  -- room_temp, refrigerated, frozen
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT NOW(),

  INDEX idx_category (category),
  INDEX idx_sku (sku)
);

Sample data:
- Coca-Cola 12oz: $2.50 (cost $1.20)
- Doritos Cool Ranch: $1.50 (cost $0.80)
- Snickers: $1.00 (cost $0.50)
- Bottled Water: $2.00 (cost $0.50)
```

#### Transactions
```sql
CREATE TABLE transactions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  transaction_id VARCHAR(50) UNIQUE NOT NULL,
  machine_id UUID NOT NULL REFERENCES machines(id),
  product_id UUID REFERENCES products(id),
  quantity INT DEFAULT 1,
  amount_cents INT NOT NULL,
  payment_method VARCHAR(20),  -- cash, card, mobile
  payment_status VARCHAR(20),  -- pending, authorized, completed, failed, refunded
  authorization_id VARCHAR(100),
  card_last_4 VARCHAR(4),
  timestamp TIMESTAMP NOT NULL DEFAULT NOW(),
  offline_synced BOOLEAN DEFAULT FALSE,
  notes TEXT,

  INDEX idx_machine_id (machine_id),
  INDEX idx_timestamp (timestamp),
  INDEX idx_payment_status (payment_status),
  FOREIGN KEY (machine_id) REFERENCES machines(id)
);

Daily volume: 2M transactions
Yearly: 730M transactions
```

#### Inventory
```sql
CREATE TABLE inventory (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  machine_id UUID NOT NULL REFERENCES machines(id),
  product_id UUID NOT NULL REFERENCES products(id),
  slot VARCHAR(10),  -- A1, A2, B1, etc.
  quantity INT NOT NULL DEFAULT 0,
  capacity INT NOT NULL,
  last_restocked TIMESTAMP,
  last_depleted TIMESTAMP,
  alert_threshold INT DEFAULT 5,

  UNIQUE (machine_id, slot),
  INDEX idx_machine_id (machine_id),
  INDEX idx_quantity (quantity),
  FOREIGN KEY (machine_id) REFERENCES machines(id),
  FOREIGN KEY (product_id) REFERENCES products(id)
);

Rows per machine: 40-60
Total rows: 100K × 50 = 5M
```

#### Diagnostics Log
```sql
CREATE TABLE diagnostics (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  machine_id UUID NOT NULL REFERENCES machines(id),
  timestamp TIMESTAMP NOT NULL,
  temperature_c DECIMAL(4, 1),
  humidity_percent INT,
  battery_percent INT,
  door_open BOOLEAN,
  dispenser_jammed BOOLEAN,
  cash_level INT,
  error_code VARCHAR(20),
  error_message TEXT,

  INDEX idx_machine_id (machine_id),
  INDEX idx_timestamp (timestamp),
  FOREIGN KEY (machine_id) REFERENCES machines(id)
);

Frequency: Every 5-15 minutes (when online)
Daily per machine: ~100-200 records
Total daily: 10M-20M records
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────────────┐
│                     VENDING MACHINES                             │
│  (100,000 physical machines worldwide)                           │
│  - Embedded system (ARM processor)                               │
│  - 4G/WiFi connectivity                                         │
│  - Local SQL lite database for offline operation                 │
│  - Payment terminal (EMV chip, NFC)                              │
│  - Touchscreen display                                           │
└────────────┬────────────────────────────────────────────────────┘
             │ HTTPS/TLS encrypted
             │ JSON payloads
             │ 200ms - 5s latency
    ┌────────▼────────────┐
    │   API Gateway       │
    │   (AWS/Kong)        │
    │ - Rate limiting     │
    │ - Auth validation   │
    │ - Request routing   │
    └────────┬────────────┘
             │
     ┌───────┴────────┬──────────────┐
     │                │              │
 ┌───▼──────────┐ ┌──▼──────────┐ ┌──▼──────────┐
 │ Payment      │ │ Inventory   │ │ Transaction │
 │ Service      │ │ Service     │ │ Service     │
 │ (20 inst)    │ │ (10 inst)   │ │ (15 inst)   │
 │              │ │             │ │ (Stateless) │
 │ - Auth/Verify│ │ - Track     │ │ - Log       │
 │ - Capture    │ │ - Low stock │ │ - Sync      │
 │ - Refund     │ │ - Restock   │ │ - Report    │
 └───┬──────────┘ └──┬──────────┘ └──┬──────────┘
     │                │              │
     └────────────────┼──────────────┘
                      │
        ┌─────────────┼──────────────┐
        │             │              │
    ┌───▼──┐     ┌────▼─────┐   ┌───▼────┐
    │Redis │     │PostgreSQL│   │S3      │
    │Cache │     │(Primary) │   │Archive │
    │      │     │(9 AZs)   │   │(Long-  │
    │-Sess│     │Multi-AZ  │   │term)   │
    │-OTP │     │Replica   │   │        │
    │-Rate│     │(read)    │   │        │
    │limit│     │          │   │        │
    └──────┘     └──────────┘   └────────┘
        │             │              │
        └─────────────┼──────────────┘
                      │
            ┌─────────▼──────────┐
            │  Message Queue     │
            │  (SQS/RabbitMQ)    │
            │ - Async payments   │
            │ - Restock requests │
            │ - Alerts/Reports   │
            └────────────────────┘
                      │
    ┌─────────────────┼─────────────────┐
    │                 │                 │
┌───▼─────────┐  ┌────▼──────┐  ┌──────▼──────┐
│ Payment     │  │ Restock   │  │ Admin       │
│ Processor   │  │ Team App  │  │ Dashboard   │
│ (Stripe)    │  │ (Mobile)  │  │ (Web)       │
└─────────────┘  └───────────┘  └─────────────┘
```

### Component Table

| Component | Technology | Responsibility | Scaling |
|-----------|-----------|-----------------|---------|
| **Vending Machine** | ARM Linux | Local operations, payment capture | 100K machines |
| **Payment Service** | Node.js/Go | Process payments, fraud detection | 20 instances |
| **Inventory Service** | Python/Java | Track stock, alert on low | 10 instances |
| **Transaction Service** | Go/Node.js | Log transactions, offline sync | 15 instances |
| **Redis Cache** | Redis Cluster | Session, rate limits, OTP | 10 nodes |
| **PostgreSQL** | Multi-AZ | Persistent storage, audit | Primary + replicas |
| **Message Queue** | RabbitMQ/SQS | Async tasks (payments, alerts) | Auto-scaling |
| **Payment Processor** | Stripe/Square | Card processing, settlement | Fully managed |
| **Admin Dashboard** | React/Vue | Machine monitoring, restocking | Web-based |
| **Mobile Restock App** | React Native | Technician operations | Mobile app |

### Core Workflow

#### Payment Processing (Online)
```mermaid
sequenceDiagram
    participant Customer as Customer/Machine
    participant Machine as Vending Machine
    participant PaymentSvc as Payment Service
    participant Processor as Payment Processor
    participant TransactionSvc as Transaction Service
    participant Inventory as Inventory Service

    Customer->>Machine: Select product (Doritos, $2.50)
    Machine->>Machine: Validate product available
    Machine->>Machine: Display price & options
    Customer->>Machine: Tap/insert payment method
    Machine->>Machine: Capture payment (tokenize)

    Machine->>PaymentSvc: POST /payment/authorize {amount: 250}
    PaymentSvc->>PaymentSvc: Validate token, check fraud
    PaymentSvc->>Processor: Authorize payment
    Processor->>PaymentSvc: Auth approved
    PaymentSvc->>Machine: 200 OK {authorization_id: auth_xyz}

    Machine->>Machine: Trigger dispenser for product
    Machine->>Machine: Confirm item dispensed
    Machine->>TransactionSvc: POST /transaction/complete {status: success}

    TransactionSvc->>TransactionSvc: Record transaction
    TransactionSvc->>Inventory: Decrement stock
    Inventory->>Inventory: Check if low stock alert needed
    TransactionSvc->>Machine: 200 OK {receipt_id}

    Machine->>Machine: Print receipt (if applicable)
    Machine->>Customer: Display "Thank you"
```

#### Payment Processing (Offline)
```mermaid
sequenceDiagram
    participant Machine as Vending Machine
    participant LocalDB as SQLite (Local)
    participant PaymentSvc as Payment Service (Cloud)
    participant Processor as Payment Processor

    Note over Machine: No internet connection
    Customer->>Machine: Select and pay ($2.50 card)
    Machine->>Machine: Tokenize card locally
    Machine->>LocalDB: INSERT transaction {status: offline_pending}
    Machine->>Machine: Dispense product
    Machine->>Customer: Show receipt (offline)

    Note over Machine: Internet restored
    Machine->>PaymentSvc: POST /sync {offline_transactions: [...]}
    PaymentSvc->>Processor: Batch authorize pending transactions
    Processor->>PaymentSvc: Results {auth_xyz, status}
    PaymentSvc->>Machine: 200 OK {synced: true}

    Machine->>LocalDB: UPDATE transaction {status: completed}
    Machine->>PaymentSvc: POST /sync {confirmation}
```

#### Inventory Tracking & Restocking
```mermaid
sequenceDiagram
    participant Machine as Vending Machine
    participant Cloud as Cloud Backend
    participant Inventory as Inventory Service
    participant RestockApp as Restock Technician App
    participant Machine2 as Restock at Machine

    loop Every 15 minutes
        Machine->>Cloud: POST /inventory/update {slots: [A1, A2, ...]}
        Cloud->>Inventory: Record stock levels
        Inventory->>Inventory: Check alerts (qty < threshold)
    end

    alt Low stock detected
        Inventory->>Cloud: PUBLISH event "low_stock"
        Cloud->>RestockApp: Send notification "VM-12345 needs restock"
    end

    RestockApp->>RestockApp: Route technician to location
    Machine2->>RestockApp: Scan machine QR code
    RestockApp->>Machine: GET /restock/manifest {machine_id}
    Machine->>RestockApp: {items_needed: [Doritos x 20, Coke x 15]}

    RestockApp->>RestockApp: Technician scans items as loaded
    Machine2->>Machine: POST /inventory/restock {items: [...]}
    Machine->>Machine: Update local inventory
    Machine->>Cloud: Confirm restock via cloud
```

### Step-by-Step Process

**1. Customer Interaction (Machine)**
- Customer arrives at vending machine
- Display shows available products and prices
- Customer selects product using buttons or touchscreen
- Machine confirms product availability and price
- Customer inserts payment method (cash, card, or mobile)

**2. Payment Authorization**
- Machine captures and tokenizes payment (EMV chip or NFC)
- For online: Call cloud API to authorize payment (< 2 seconds)
- For offline: Store transaction locally with timestamp
- Cloud confirms authorization
- If declined: Show error, retry or select different payment method

**3. Dispensing**
- Machine triggers stepper motor for selected slot
- Physical pusher rotates to dispense product
- Sensor confirms product dispensed
- If failed: Return payment and display error

**4. Transaction Completion**
- Machine logs transaction (timestamp, product, amount, method)
- Upload to cloud backend asynchronously
- Print receipt if card payment
- Update local inventory

**5. Offline Recovery**
- If internet drops: Continue accepting cash (no risk), queue card payments
- When connection restored: Batch authorize queued card payments
- Sync inventory and transaction logs with cloud
- Retry any failed payments

**6. Stock Monitoring**
- Machine periodically reports inventory levels (every 15 min)
- Cloud tracks stock and identifies low-stock items
- Alert sent to restock team when item < threshold (e.g., 5 units)
- Technician receives mobile notification with route

**7. Restocking**
- Technician arrives at location with new inventory
- Scan machine QR code in restock app
- App displays needed items (from cloud manifest)
- Technician scans each item as loaded
- Machine confirms restock via NFC/Bluetooth
- Cloud records restock activity

---

## 6. Deep Dive

### Component 1: Payment Processing & Security

#### Payment Methods & Integration
```
Cash Payment:
- Coin acceptor: Validates coins (size, weight, magnetic properties)
- Bill acceptor: Scans denomination and validates authenticity
- Storage: Secure cash box with electronic lock
- Reporting: Cash level tracked electronically

Card Payment (EMV):
- EMV chip reader: Contactless (NFC) + chip reader
- PCI DSS Level 3 compliance
- Tokenization: Never store card data
- Transaction ID: Unique per transaction
- Processor: Stripe Connect (handles settlement)

Mobile Payment (NFC/QR):
- Apple Pay, Google Pay: Tap-to-pay via NFC
- WeChat/Alipay: QR code scan
- Lower fees (2.5% vs 3.2%)
- Instant authorization (< 500ms)

Payment Flow:
1. Machine initializes payment terminal
2. Customer presents payment method
3. Terminal captures data (never stored locally)
4. Machine generates one-time token
5. Token sent to cloud for authorization
6. Authorization ID returned
7. Transaction recorded with ID (not card data)
```

#### PCI DSS Compliance
```
Key requirements:
1. Never store full card data (no PAN storage)
2. Tokenization: Replace card with token
3. Encryption: All card data in transit (TLS 1.2+)
4. Firewalls: Restrict access to payment systems
5. Regular security testing: Penetration testing
6. Access controls: Only authorized staff access

Machine security:
- Local payment database: Encrypted with AES-256
- Tokens only (not card numbers)
- Network: VPN tunnel to cloud
- Firmware: Cryptographically signed updates
- Physical: Tamper detection on cash box

Compliance cost:
- Annual PCI assessment: ~$10K
- Compliance training: ~$5K per team
- Security audit: ~$20K per year
- Total: ~$35K per year (offset by payment processing volume)
```

#### Fraud Detection
```
Real-time fraud checks (< 100ms):
1. Card velocity check:
   - Same card used 10+ times in 1 hour
   - Alert and decline suspicious patterns

2. Geographic check:
   - Card in New York, 20 minutes later in San Francisco
   - Block impossible travel

3. Amount check:
   - Unusual for machine type or location
   - Daily limit per card: $500

4. Device fingerprinting:
   - Machine behavior (transaction patterns, network)
   - Sudden change in pattern flags suspicious activity

Example suspicious pattern:
- Card X used at 10 vending machines in 30 minutes
- All in dense urban area (normal)
- Total: $500 in 30 minutes (unusual)
- Action: Flag for manual review, potential decline

Decline handling:
- If authorized: transaction proceeds, settlement later
- If declined: refund to card or return payment method
- Log for fraud team review
- Dispute handling: 3-day chargeback window
```

---

### Component 2: Offline Operation & Resiliency

#### Offline Capabilities
```
Machine can operate for 2-3 days without internet:

Cash transactions:
- Accept cash (no risk, always valid)
- Update local inventory
- Store in SQLite database

Card transactions (offline):
- Accept card, tokenize locally (no internet)
- Store transaction as "offline_pending"
- Approximate authorization (based on local rules)
- Dispense if reasonable (not suspicious)

Machine rules (offline):
- Min card amount: $1.00
- Max card amount: $20.00
- Max daily card total: $100 per machine
- If card declined previously: reject

Recovery process (when online):
1. Queue all offline transactions
2. Send batch to cloud for authorization
3. Cloud authorizes asynchronously
4. Results returned to machine
5. Machine updates local DB
6. Retry any declined transactions

Data consistency:
- All transactions logged locally first (durability)
- Synced to cloud when online
- No data loss (transactions survive power loss)
```

#### Offline Database (SQLite)
```
Local SQL database structure:

TRANSACTIONS table (local):
- transaction_id (unique)
- timestamp
- amount
- product_id
- payment_method
- status (completed, pending_auth, failed)
- offline_timestamp (when created)

INVENTORY table (local):
- product_id
- slot
- quantity
- last_updated

Synchronization:
1. Every 15 minutes: Attempt cloud connection
2. If connected: Upload queued transactions
3. Download product catalog updates
4. Download pricing updates
5. Verify machine is still registered

Example sync:
Offline period: June 15, 3pm - June 17, 9am (42 hours)
Transactions queued: 400 (mostly cash, 50 card)
Storage used: ~100 KB (compact JSON)
On sync: 400 txns uploaded in 5 seconds
```

---

### Component 3: Inventory Optimization

#### Optimal Stocking Algorithm
```
Goal: Maximize sales while minimizing overstocking waste

Data inputs per product per machine:
- Average daily sales: 5 units
- Variance (std dev): 2 units
- Expiry date: 90 days
- Restock frequency: Every 3 days
- Lead time: 2 days (order to delivery)

Optimal stock level (safety stock formula):
Safety Stock = Z × Std Dev × √(Lead Time + Restock Interval)
            = 2 × 2 × √(2 + 3)
            = 2 × 2 × 2.24 = 8.9 ≈ 9 units

For 3-day restock cycle:
Expected use: 5 units/day × 3 days = 15 units
Safety buffer: 9 units
Total stock: 15 + 9 = 24 units

If machine capacity: 25 units (full)

Stock out risk:
- P(demand > 24) = very low (~5%)
- Cost of stockout: Lost sales (~$2.50) + dissatisfaction
- Cost of excess: Waste/spoilage (~$0.25 per unit)
- Optimal: 24 units (accept 5% stockout rate)

Seasonal adjustments:
- Weekdays: 5 units/day
- Weekends: 8 units/day
- Holidays: 12 units/day
- Summer: +20% all products
- Winter: -10% beverages
```

#### Demand Forecasting
```
Time series analysis per machine-product combo:

Historical data:
- Last 90 days sales
- Day of week pattern
- Weather (if beverage)
- Events (holidays, conferences)

Forecast method: Exponential Smoothing

Forecast = α × Recent Sales + (1-α) × Previous Forecast
α = 0.3 (weight recent sales higher)

Example (Coca-Cola at Office Machine):
Day 1: Sold 5, Forecast = 5
Day 2: Sold 7, Forecast = 0.3×7 + 0.7×5 = 5.6
Day 3: Sold 6, Forecast = 0.3×6 + 0.7×5.6 = 5.7

Accuracy:
- 60-70% accurate for normal days
- 40-50% accurate for unusual days (holidays)
- Better for high-volume machines (law of large numbers)

Recommendation:
- For high-demand products: Stock at safety level
- For low-demand products: Stock slightly under demand (reduce waste)
- Review forecast daily
- Adjust for local events (conferences, holidays)
```

---

## 7. Scalability & Performance

### Scaling per Layer

#### Machine Capacity
```
Single machine throughput: 50-100 transactions/day (10-20 RPS peak)
100K machines globally: 2M transactions/day
Peak time (lunch 12-2pm): 200-300K transactions/hour globally
Per-region peak: 40K transactions/hour
Per-machine peak: 100-200 transactions/hour

Machine limitations:
- Dispenser speed: 5 seconds per item (12 items/minute)
- Payment terminal: 10 seconds per transaction (6 transactions/minute)
- Bottleneck: Sequential operations (slow)
```

#### Cloud Service Scaling
```
Single API instance capacity: 10K requests/sec
Peak demand: 83K RPS globally (estimated)
Required instances: 83K / 10K = 8.3 minimum
Recommended: 20 instances (for redundancy and headroom)

Load balancing:
- Geographic: Route to nearest region
- Round-robin: Distribute evenly
- Rate limiting: 100 RPS per machine (prevent abuse)

Autoscaling:
- Target: 70% CPU utilization
- Scale up: +5 instances if > 70% for 2 minutes
- Scale down: -2 instances if < 30% for 10 minutes
- Min: 10 instances (for HA)
- Max: 50 instances (cost control)
```

#### Database Scaling
```
Write volume: 2M transactions/day = ~23 writes/sec
Read volume: 100K status checks/day = ~1 read/sec
Peak: 500 writes/sec (during peak hours)

Single PostgreSQL instance: 5K transactions/sec (easily handles)

Scaling strategy:
- No sharding needed (throughput is low)
- Multi-AZ replication for durability
- Read replicas for status checks
- Connection pooling: 1000 connections max

Backup strategy:
- Daily snapshots (automated)
- WAL archiving (continuous replication)
- RTO: 5 minutes (restore from snapshot)
- RPO: 1 minute (WAL replay)
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios Table

| Failure | Detection | Recovery | Impact |
|---------|-----------|----------|--------|
| **Machine offline** | 15 min heartbeat miss | Local operation mode | Can accept cash, queue card |
| **Payment processor down** | Connection timeout | Retry after 30 sec | Queue transactions |
| **Cloud API down** | 10 sec timeout | Route to backup region | Brief 30-50 sec delay |
| **Database down** | Query timeout | Fail over to replica | 2-5 min downtime |
| **Cash box full** | Sensor alert | Stop accepting cash, SMS alert | Money loss risk |
| **Dispenser jammed** | Timeout on dispense | Return payment, alert | Customer dissatisfaction |
| **Tamper detected** | Security sensor | Lock machine, alert security | Potential theft |

### High Availability Design

#### Multi-Region Deployment
```
Primary Region (US-East):
- 40,000 machines reporting
- Main API: 15 instances
- PostgreSQL primary
- Payment processor integration

Secondary Region (US-West):
- 30,000 machines reporting
- Backup API: 10 instances
- PostgreSQL read replica
- Limited payment processing

Tertiary Region (Europe):
- 30,000 machines reporting
- API: 10 instances
- PostgreSQL read replica
- Payment processor (European)

Failover:
- Primary region down: Switch to secondary
- DNS update: 10-30 seconds
- Machines reconnect: 1-5 minutes
- Payment: Queue locally until online
- No lost transactions (stored locally)
```

#### Data Durability
```
Transaction write path:
1. Machine: SQLite local write (durable on device)
2. Cloud: PostgreSQL write (primary + 2 replicas)
3. Backup: Daily snapshot to S3 (cross-region)

Guarantees:
- Zero transaction loss (stored locally first)
- Multi-AZ redundancy (survive regional outage)
- Cross-region backup (survive data center disaster)

Recovery time:
- Device failure: Restore from cloud (re-download data)
- Regional outage: Switch to other region (10-30 sec)
- Data center disaster: Restore from S3 backup (1-2 hours)
```

---

## 9. Monitoring & Observability

### Key Metrics Table

| Metric | Type | Alert Threshold | Owner | Action |
|--------|------|-----------------|-------|--------|
| **Payment success rate** | Quality | < 99% | Finance | Check processor |
| **Offline transaction queue size** | Health | > 1000 per machine | Ops | Check connectivity |
| **Machine online rate** | Availability | < 95% | Ops | Investigate machines |
| **Cash box fullness** | Maintenance | > 90% | Logistics | Schedule pickup |
| **Stock out rate** | Inventory | > 5% | Operations | Increase frequency |
| **Dispenser jam rate** | Reliability | > 1% | Maintenance | Maintenance visit |
| **Transaction latency p99** | Performance | > 5 seconds | Platform | Scale services |
| **Payment processor latency p99** | Performance | > 2 seconds | Finance | Check processor |
| **Revenue per machine** | Business | vs. target | Management | Adjust product mix |
| **Fraud chargeback rate** | Security | > 0.5% | Security | Improve fraud detection |

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Choice | Alternatives | Reasoning |
|----------|--------|--------------|-----------|
| **Payment Processing** | Stripe Connect | Square, PayPal | Stripe: best API, multi-region support |
| **Local Storage** | SQLite | RocksDB, LevelDB | SQLite: simple, proven, offline |
| **Offline Sync** | Batch upload | Real-time streaming | Batch: simpler, lower bandwidth |
| **Stock Level** | Forecasting-based | Fixed levels, ML-based | Forecasting: good balance of complexity/accuracy |
| **Connectivity** | 4G cellular + WiFi | LoRaWAN, Bluetooth | 4G: ubiquitous, reliable, 2-3 MB/day cost |
| **Database** | PostgreSQL | MongoDB, DynamoDB | PostgreSQL: ACID, good for transactions |
| **Real-time Updates** | Polling every 15 min | WebSocket, MQTT | Polling: simple, low overhead, sufficient latency |

---

## 11. Summary

A scalable vending machine system manages 100K+ machines globally while processing 2M+ daily transactions with 99.9% availability and zero payment data loss. This design combines offline-first SQLite storage with cloud-based payment authorization, enabling machines to operate during internet outages while maintaining complete transaction auditability. By implementing inventory forecasting algorithms, dynamic restocking notifications, and multi-region deployment, the system minimizes stockouts while reducing operational costs. With integrated fraud detection, PCI DSS compliance, and support for multiple payment methods (cash, card, mobile), the architecture generates $1.8B+ annual revenue at global scale while maintaining security and reliability standards suitable for high-traffic locations.

---

## 12. References

- [PCI DSS Payment Processing Standards](https://www.pcisecuritystandards.org/)
- [Vending Machine Industry Analysis - NAYDA](https://www.vending.org/)
- [IoT Payment Systems - IEEE Standards](https://ieeexplore.ieee.org/)
- [Offline-First Software Design](https://offlinefirst.org/)
- [Stripe Payments API Documentation](https://stripe.com/docs/payments)
- [Real-time Inventory Management - APICs](https://www.apics.org/)
- [Smart Vending Technologies - RetailMeNot](https://www.digitalretaildecisions.com/)
