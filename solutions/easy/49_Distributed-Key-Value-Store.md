# System Design: Distributed Key-Value Store (DynamoDB/Dynamo)

## 1. Requirements Clarification

### Functional Requirements
- Highly scalable key-value storage (read/write)
- Single-key ACID transactions
- Range queries on sort keys
- Batch operations (GetItem, PutItem, DeleteItem)
- Conditional writes (optimistic locking)
- TTL (Time-To-Live) for automatic expiration
- Global secondary indexes for alternative query patterns
- Point-in-time recovery and backups

### Non-Functional Requirements
- **Latency**: < 10ms p99 read latency, < 50ms p99 write latency
- **Throughput**: 100K+ ops/second globally
- **Availability**: 99.999% (five nines) uptime
- **Consistency**: Eventual consistency by default, strong consistency optional
- **Durability**: 99.9999999999% durability (twelve nines)
- **Scalability**: Automatic scaling to petabyte scale
- **Fault Tolerance**: Survive simultaneous failures across multiple data centers

### Out of Scope
- Complex multi-item transactions (use application-level coordination)
- Full-text search or analytics
- SQL-style joins
- Real-time graph traversal
- ACID across multiple items without application logic

---

## 2. Back-of-the-Envelope Estimation

### Scale Assumptions
- **Daily Active Users (DAU)**: 100 million
- **Items Stored**: 1 billion (10 GB average per user in aggregate)
- **Peak RPS**: 1 million total (read:write = 70:30)
  - Peak Read RPS: 700K
  - Peak Write RPS: 300K
- **Average Item Size**: 10 KB
- **Availability Zones**: 3 (across region)
- **Global Regions**: 5 (for multi-region setup)

### Storage Calculation
```
Total Storage = Total Items × Average Item Size × Replication Factor
              = 1B items × 10 KB × 3 (replication across 3 AZs)
              = 30 TB per region
              × 5 regions = 150 TB globally

Per partition (assuming 1000 partitions):
= 30 TB / 1000 = 30 GB per partition
```

### Throughput Estimation
```
Provisioned Throughput Units:
- 1 Read Capacity Unit (RCU) = 1 strongly consistent 4KB read/sec
- 1 Write Capacity Unit (WCU) = 1 write (1KB) per second

For 700K reads/sec of 10KB items:
- RCUs needed = (700K reads/sec × 10KB) / 4KB
              = 1.75M RCUs

For 300K writes/sec of 10KB items:
- WCUs needed = (300K writes/sec × 10KB) / 1KB
              = 3M WCUs

Total Capacity = 1.75M RCUs + 3M WCUs

Cost Estimate:
- RCUs: $0.25 per 1M (on-demand) = $437/month per region
- WCUs: $1.25 per 1M (on-demand) = $3,750/month per region
- Total: ~$4,200/month per region × 5 regions = $21K/month
```

### Bandwidth Calculation
```
Peak Read Bandwidth = 700K ops/sec × 10 KB = 7 GB/sec = 56 Gbps
Peak Write Bandwidth = 300K ops/sec × 10 KB = 3 GB/sec = 24 Gbps
Total: 80 Gbps (peak)

Replication Bandwidth (3x across AZs):
- Intra-region: 80 Gbps × 3 = 240 Gbps (unlimited in AWS)
- Inter-region: 3 GB/sec × 5 regions = 15 GB/sec (billed at $0.02/GB)
```

---

## 3. API Design

### Core REST API Endpoints

#### Basic CRUD Operations
```
PUT /dynamodb/items/{table_name}/{partition_key}
Request:
{
  "partition_key": "user_123",
  "sort_key": "profile",
  "timestamp": 1710700800,
  "attributes": {
    "name": "John Doe",
    "email": "john@example.com",
    "age": 30,
    "premium": true,
    "created_at": 1710700800
  },
  "ttl": 2592000,  // 30 days in seconds
  "conditions": {
    "condition_expression": "attribute_not_exists(partition_key) OR #ts < :new_ts",
    "expression_values": {
      "#ts": "timestamp",
      ":new_ts": 1710700800
    }
  }
}

Response (201 Created):
{
  "partition_key": "user_123",
  "sort_key": "profile",
  "version": "abc123def456",
  "consumed_write_capacity": 2,
  "timestamp": "2026-03-17T10:30:00Z"
}

---

GET /dynamodb/items/{table_name}/{partition_key}/{sort_key}
Request Query:
  ?consistent_read=false
  &projection_expression=name,email,age

Response (200 OK):
{
  "item": {
    "partition_key": "user_123",
    "sort_key": "profile",
    "name": "John Doe",
    "email": "john@example.com",
    "age": 30,
    "version": "abc123def456"
  },
  "consumed_read_capacity": 2.5
}

Response (404 Not Found):
{
  "error": "NOT_FOUND",
  "message": "Item not found"
}

---

DELETE /dynamodb/items/{table_name}/{partition_key}/{sort_key}
Request:
{
  "conditions": {
    "condition_expression": "#v = :version",
    "expression_values": {
      "#v": "version",
      ":version": "abc123def456"
    }
  }
}

Response (200 OK):
{
  "deleted": true,
  "consumed_write_capacity": 1
}
```

#### Batch Operations
```
POST /dynamodb/batch
Request:
{
  "request_items": {
    "users_table": [
      {
        "put_request": {
          "item": {"user_id": "u1", "name": "Alice"}
        }
      },
      {
        "get_request": {
          "keys": [{"user_id": "u2"}]
        }
      },
      {
        "delete_request": {
          "key": {"user_id": "u3"}
        }
      }
    ]
  }
}

Response:
{
  "responses": {
    "users_table": [
      {"put": {"version": "v1"}},
      {"get": [{"user_id": "u2", "name": "Bob"}]},
      {"delete": {"success": true}}
    ]
  },
  "unprocessed_items": [],  // Retry handling
  "total_consumed_capacity": {
    "write_units": 3,
    "read_units": 1
  }
}
```

#### Query & Scan
```
POST /dynamodb/query/{table_name}
Request:
{
  "key_condition_expression": "partition_key = :pk AND #sk BETWEEN :sk1 AND :sk2",
  "expression_attribute_values": {
    ":pk": "user_123",
    ":sk1": "order_2026-01",
    ":sk2": "order_2026-12"
  },
  "expression_attribute_names": {
    "#sk": "sort_key"
  },
  "projection_expression": "order_id,amount,created_at",
  "limit": 100,
  "exclusive_start_key": "order_2026-01-100"  // pagination
}

Response:
{
  "items": [
    {"order_id": "ord_1", "amount": 99.99, "created_at": 1704067200},
    {"order_id": "ord_2", "amount": 149.99, "created_at": 1704153600}
  ],
  "count": 2,
  "scanned_count": 2,
  "last_evaluated_key": "order_2026-01-100",
  "consumed_read_capacity": 10
}

---

POST /dynamodb/scan/{table_name}
Request:
{
  "filter_expression": "#status = :status AND #amount > :threshold",
  "expression_attribute_names": {
    "#status": "status",
    "#amount": "amount"
  },
  "expression_attribute_values": {
    ":status": "completed",
    ":threshold": 1000
  },
  "limit": 1000,
  "segment": 0,  // For parallel scans
  "total_segments": 4
}

Response:
{
  "items": [...],
  "count": 523,
  "scanned_count": 1000,
  "last_evaluated_key": "item_key_999",
  "consumed_read_capacity": 250
}
```

#### Transactional Write
```
POST /dynamodb/transact-write
Request:
{
  "transact_items": [
    {
      "put": {
        "table_name": "orders",
        "item": {"order_id": "ord_123", "user_id": "u1", "amount": 99.99},
        "condition_expression": "attribute_not_exists(order_id)"
      }
    },
    {
      "update": {
        "table_name": "users",
        "key": {"user_id": "u1"},
        "update_expression": "SET #balance = #balance - :amount",
        "condition_expression": "#balance >= :amount"
      }
    },
    {
      "delete": {
        "table_name": "cart",
        "key": {"user_id": "u1"},
        "condition_expression": "attribute_exists(cart_items)"
      }
    }
  ]
}

Response (all-or-nothing):
{
  "transaction_id": "txn_abc123",
  "status": "committed",
  "consumed_capacity": {
    "write_units": 5,
    "read_units": 3
  }
}

Response (failure):
{
  "error": "TRANSACTION_CONFLICT",
  "message": "Condition check failed on item: order_id",
  "failed_item_index": 0
}
```

---

## 4. Data Model / Schema Design

### Database Choice Justification
**DynamoDB** is chosen over traditional relational databases because:
- **Horizontal Scalability**: Automatic sharding via partition key
- **Predictable Latency**: < 10ms even at massive scale
- **Multi-AZ Replication**: Automatic across availability zones
- **Global Tables**: Multi-region replication with low latency
- **Serverless**: No capacity management (with on-demand billing)
- **Durability**: 99.9999999999% (twelve nines) SLA

**Trade-offs**:
- No SQL joins (requires denormalization)
- Query flexibility limited (design for access patterns first)
- Consistency eventual by default (strong consistency available)

### Core Table Schemas

#### 1. User Profiles Table
```
Table Name: users
Billing Mode: On-demand (auto-scaling)

Key Schema:
- Partition Key (PK): user_id (String, e.g., "usr_123abc")
- Sort Key (SK): None (single item per user)

Attributes:
- user_id (String, PK)
- email (String, GSI1-PK)
- username (String, GSI2-PK)
- created_at (Number, UNIX timestamp)
- updated_at (Number, UNIX timestamp)
- name (String)
- avatar_url (String)
- bio (String)
- status (String, enum: active, suspended, deleted)
- subscription_tier (String, enum: free, premium, enterprise)
- last_login (Number, UNIX timestamp)
- features_enabled (StringSet: feature flags)
- metadata (Map: arbitrary JSON data)
- ttl (Number, UNIX timestamp for expiration)

Global Secondary Indexes (GSI):

GSI-1: email-created_at-index
- PK: email
- SK: created_at
- Projection: INCLUDE [name, status, subscription_tier]
- Purpose: Find user by email, list users by signup date

GSI-2: username-created_at-index
- PK: username
- SK: created_at
- Projection: KEYS_ONLY
- Purpose: Username lookups

GSI-3: status-updated_at-index
- PK: status
- SK: updated_at
- Projection: ALL
- Purpose: Find all active users modified recently

Example Item (JSON):
{
  "user_id": {"S": "usr_abc123def456"},
  "email": {"S": "john@example.com"},
  "username": {"S": "johndoe"},
  "created_at": {"N": "1710700800"},
  "updated_at": {"N": "1710787200"},
  "name": {"S": "John Doe"},
  "avatar_url": {"S": "https://s3.amazonaws.com/avatars/john.jpg"},
  "bio": {"S": "Software engineer from SF"},
  "status": {"S": "active"},
  "subscription_tier": {"S": "premium"},
  "last_login": {"N": "1710787200"},
  "features_enabled": {"SS": ["dark_mode", "notifications", "api_access"]},
  "metadata": {"M": {
    "referred_by": {"S": "usr_xyz"},
    "tags": {"L": [{"S": "vip"}, {"S": "early_adopter"}]},
    "preferences": {"M": {
      "language": {"S": "en"},
      "timezone": {"S": "America/Los_Angeles"}
    }}
  }},
  "ttl": {"N": "9999999999"}  // Never expire
}
```

#### 2. Orders Table (with Sort Key)
```
Table Name: orders
Billing Mode: Provisioned (1M RCU, 300K WCU for peak)

Key Schema:
- Partition Key (PK): user_id (String)
- Sort Key (SK): order_id (String, format: "ord_2026-03-17_001")

Attributes:
- user_id (String, PK)
- order_id (String, SK)
- created_at (Number, UNIX timestamp)
- updated_at (Number, UNIX timestamp)
- status (String, enum: pending, completed, shipped, cancelled)
- total_amount (Number, cents: 9999 = $99.99)
- currency (String, e.g., "USD")
- items (List of Maps):
  - product_id (String)
  - quantity (Number)
  - unit_price (Number)
  - discount (Number)
- shipping_address (Map):
  - street (String)
  - city (String)
  - zip (String)
  - country (String)
- payment_method (String)
- tracking_number (String)
- notes (String)

Global Secondary Indexes:

GSI-1: status-created_at-index
- PK: status
- SK: created_at
- Projection: INCLUDE [total_amount, user_id, order_id]
- Purpose: Find all pending orders, orders by date

GSI-2: created_at-total_amount-index
- PK: created_at (Number, day: 1710700800)
- SK: total_amount
- Projection: INCLUDE [user_id, status]
- Purpose: Revenue reports, top orders by day

LSI-1: order_id-updated_at-index
- PK: user_id (same as table)
- SK: updated_at (alternative to order_id)
- Projection: ALL
- Purpose: Get all user orders sorted by update time

Example Query Patterns:
1. Get single order by user & order_id:
   Query: PK=user_123, SK=ord_2026-03-17_001

2. Get all orders for user in date range:
   Query: PK=user_123, SK BETWEEN ord_2026-01 AND ord_2026-12

3. Get all pending orders (across users):
   Query GSI-1: PK=pending, return first 1000 items
   (For pagination across 1M pending orders)

4. Revenue for today:
   Query GSI-2: PK=1710700800, SUM(total_amount)

Item Size: ~500 bytes (varies with items array)
Estimated RCUs per day: 100M DAU × 1 order check = 100M / 4KB ~= 25M RCUs
```

#### 3. Product Catalog Table
```
Table Name: products
Billing Mode: On-demand

Key Schema:
- Partition Key (PK): product_id (String)
- Sort Key (SK): version (Number, 1, 2, 3...)

Attributes:
- product_id (String, PK)
- version (Number, SK)
- name (String, GSI-PK)
- category (String, GSI-SK)
- description (String)
- price (Number, cents)
- cost (Number, cents)
- stock_quantity (Number)
- sku (String, unique)
- tags (StringSet)
- images (List of Strings, S3 URLs)
- specifications (Map)
- active (Boolean)
- created_at (Number)
- updated_at (Number)

Global Secondary Indexes:

GSI-1: category-name-index
- PK: category
- SK: name
- Purpose: Browse products by category

GSI-2: active-updated_at-index
- PK: active
- SK: updated_at
- Purpose: Get recently updated active products

Version Strategy (Optimistic Locking):
- PK: product_id (immutable)
- SK: version (incremented on each update)
- When updating: read version V, write version V+1 with condition V == current

Example Item:
{
  "product_id": "prod_12345",
  "version": 3,
  "name": "Premium Wireless Headphones",
  "category": "electronics",
  "price": 19999,  // $199.99
  "cost": 8000,    // $80.00
  "stock_quantity": 1500,
  "sku": "WH-PREM-001",
  "tags": ["electronics", "audio", "wireless", "premium"],
  "images": ["https://s3.../img1.jpg", "https://s3.../img2.jpg"],
  "specifications": {
    "weight_grams": 250,
    "battery_hours": 30,
    "colors": ["black", "silver", "blue"]
  },
  "active": true,
  "created_at": 1710000000,
  "updated_at": 1710700800
}
```

#### 4. Global Secondary Index for Leaderboard
```
Table Name: leaderboard
Billing Mode: On-demand

Key Schema:
- Partition Key (PK): game_id (String)
- Sort Key (SK): score (Number, negative for descending sort)

Attributes:
- game_id (String, PK)
- score (Number, SK)
- user_id (String)
- username (String)
- rank (Number)
- achievements (StringSet)
- last_updated (Number)

Query: GET TOP 10 for game_chess
Query: PK=game_chess, SK ORDER BY DESC, LIMIT 10

(Note: Sort keys sort ascending by default, so use negative scores)
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌────────────────────────────────────────────────────────────────────┐
│                    CLIENT APPLICATIONS                              │
│  (Web, Mobile, Backend Services, Analytics, Admin Tools)           │
└────────────────────────────┬─────────────────────────────────────┘
                             │
                    ┌────────┴────────┐
                    │ API Gateway     │
                    │ (Auth, Throttle)│
                    │ (Route request) │
                    └────────┬────────┘
                             │
        ┌────────────────────┼──────────────────────┐
        │                    │                      │
┌───────▼────────┐  ┌────────▼────────┐  ┌─────────▼──────┐
│ DynamoDB       │  │ DynamoDB        │  │ DynamoDB       │
│ Region A       │  │ Region B        │  │ Region C       │
│ (Primary)      │  │ (Replica)       │  │ (Replica)      │
└───────┬────────┘  └────────┬────────┘  └─────────┬──────┘
        │                    │                      │
        └────────────────────┼──────────────────────┘
                             │
                    Stream Processor
                  (DynamoDB Streams)
                             │
        ┌────────────────────┼──────────────────────┐
        │                    │                      │
        ▼                    ▼                      ▼
    Lambda/Kinesis      S3 (Backups)        Elasticsearch
    (Real-time)         (Archives)          (Search Index)
        │
    SNS/SQS
    (Notifications)


Data Flow within DynamoDB Region (Multi-AZ):

┌──────────────────────────────────────────────────────┐
│          DynamoDB Table (Single Region)              │
├──────────────────────────────────────────────────────┤
│                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────┐ │
│  │  AZ-1        │  │  AZ-2        │  │  AZ-3      │ │
│  │ Partition 1  │  │ Partition 2  │  │ Partition 3│ │
│  │              │  │              │  │            │ │
│  │ Shard A      │  │ Shard B      │  │ Shard C    │ │
│  │ (Replica)    │  │ (Replica)    │  │ (Replica)  │ │
│  │              │  │              │  │            │ │
│  │ Shard A      │  │ Shard B      │  │ Shard C    │ │
│  │ (Replica)    │  │ (Replica)    │  │ (Replica)  │ │
│  └──────────────┘  └──────────────┘  └────────────┘ │
│         │                 │                  │       │
│         └─────────────────┼──────────────────┘       │
│               Consensus                             │
│          (Paxos Quorum)                             │
│                                                      │
│  Write Path:                                        │
│  1. Write to partition leader                       │
│  2. Quorum commit (2/3 replicas)                    │
│  3. Return success                                  │
│  4. Async replicate to remaining replicas          │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### Component Table

| Component | Technology | Responsibility | Scaling |
|-----------|-----------|-----------------|---------|
| **API Gateway** | AWS API Gateway | Authentication, throttling, request routing | Auto-scales |
| **DynamoDB Table** | AWS DynamoDB | Primary data storage, sharding | Up to 40K RCU/partition |
| **Partition** | Internal | Stores range of hash keys, leader-based | Auto-split at 10GB |
| **Replica** | Internal | Copies of partition for HA | 3 per partition |
| **Global Secondary Index** | DynamoDB GSI | Alternative query patterns | Separate capacity |
| **DynamoDB Streams** | Streams | Change data capture | Real-time events |
| **DynamoDB Backups** | On-demand/Scheduled | Disaster recovery | Incremental snapshots |
| **CloudWatch** | Monitoring | Metrics, alarms, logs | Central monitoring |

### Core Workflow

#### Write Path (PutItem)
```mermaid
sequenceDiagram
    participant App as Application
    participant APIGW as API Gateway
    participant DS as Request Router
    participant Partition as Partition Leader
    participant Rep1 as Replica 1
    participant Rep2 as Replica 2
    participant Stream as DynamoDB Streams

    App->>APIGW: PUT /items/users/user_123
    APIGW->>APIGW: Auth check, rate limit
    APIGW->>DS: Route request

    DS->>DS: Hash partition key: md5(user_123)
    DS->>DS: Determine partition (0-65535)
    DS->>Partition: Write item with version 1

    Partition->>Partition: Check condition expression
    Partition->>Partition: Apply update (attribute merge)
    Partition->>Partition: Increment version to 2
    Partition->>Partition: Write to local WAL (durability)

    par Quorum Replication
        Partition->>Rep1: Replicate item (version 2)
        Partition->>Rep2: Replicate item (version 2)
        Rep1->>Partition: ACK
        Rep2->>Partition: ACK
    end

    Partition->>APIGW: Success (2/3 replicas ACK)
    APIGW->>App: 200 OK {version: 2}

    par Async Operations
        Partition->>Stream: Emit MODIFY event
        Stream->>Stream: Buffer change (24 hours)
    end

    Note over Partition: Remaining replica gets eventual consistency
    Note over Stream: Subscribers consume via GetRecords
```

#### Read Path (GetItem - Eventual Consistency)
```mermaid
sequenceDiagram
    participant App as Application
    participant APIGW as API Gateway
    participant DS as Request Router
    participant RepCache as Replica Cache
    participant Partition as Partition Leader

    App->>APIGW: GET /items/users/user_123?consistent_read=false
    APIGW->>DS: Route request

    DS->>DS: Hash partition key: md5(user_123)
    DS->>DS: Determine partition (0-65535)

    alt Eventual Consistency (Read any replica)
        DS->>RepCache: Get from nearest replica
        RepCache->>RepCache: Lookup item in local index
        alt Item exists
            RepCache->>APIGW: Return item (possibly stale)
            APIGW->>App: 200 OK {item: data}
        else Item not found locally
            RepCache->>Partition: Fallback to leader
            Partition->>RepCache: Return item
            RepCache->>APIGW: Return item
            APIGW->>App: 200 OK {item: data}
        end
    else Strong Consistency (Read leader only)
        DS->>Partition: Get from partition leader
        Partition->>Partition: Lookup in index
        Partition->>DS: Return item
        DS->>APIGW: Return item
        APIGW->>App: 200 OK {item: data}
    end

    Note over RepCache: < 5ms (eventual)
    Note over Partition: < 10ms (strong consistency)
```

#### Scan with Parallel Segments
```mermaid
sequenceDiagram
    participant App as Application
    participant APIGW as API Gateway
    participant Scanner as Scan Coordinator
    participant Seg1 as Segment 1 (Partition 1)
    participant Seg2 as Segment 2 (Partition 2)
    participant Seg3 as Segment 3 (Partition 3)

    App->>APIGW: POST /scan?segments=3
    APIGW->>Scanner: Initiate parallel scan

    par Parallel Segments
        Scanner->>Seg1: Scan segment 0/3
        Scanner->>Seg2: Scan segment 1/3
        Scanner->>Seg3: Scan segment 2/3

        Seg1->>Seg1: Filter by expression
        Seg2->>Seg2: Filter by expression
        Seg3->>Seg3: Filter by expression

        Seg1->>Scanner: Results batch 1 (1000 items)
        Seg2->>Scanner: Results batch 2 (950 items)
        Seg3->>Scanner: Results batch 3 (1050 items)
    end

    Scanner->>APIGW: Merge results, check pagination
    APIGW->>App: 200 OK {items: [merged], last_key: xyz}

    Note over Seg1,Seg3: Parallel scans 3x faster
    Note over Scanner: Useful for large scans (> 1M items)
```

#### Global Table Replication
```mermaid
sequenceDiagram
    participant App as App (Region A)
    participant TableA as Table A (Primary)
    participant Replication as DynamoDB Replication
    participant TableB as Table B (Region B)
    participant AppB as App (Region B)

    App->>TableA: PUT item {version: 1}
    TableA->>TableA: Commit locally
    TableA->>Replication: Stream change (version: 1)
    Replication->>Replication: Buffer + compress

    par Region to Region Replication
        Replication->>TableB: Send replicated item (async, 100ms)
        TableB->>TableB: Apply with conflict resolution
    end

    TableA->>App: Success (5ms)

    AppB->>TableB: GET same item
    alt Item already replicated
        TableB->>AppB: Return {version: 1} (eventual consistency)
    else Still replicating
        TableB->>AppB: Return previous version (stale)
    end

    Note over Replication: Peer-to-peer replication
    Note over TableB: Eventually consistent (100-200ms)
```

### Step-by-Step Workflow

**1. Write Path (Conditional Put)**
- Application calls PutItem with condition expression
- API Gateway authenticates request and throttles
- Request router hashes partition key to determine partition (0-65535)
- Partition leader receives write request
- Leader checks condition expression (e.g., version matches, attribute not exists)
- If condition fails: return ConditionalCheckFailedException
- If condition passes: update in-memory data structure, increment version
- Write to WAL (Write-Ahead Log) on local disk for durability
- Initiate replication to 2 replica shards in other AZs (quorum model)
- Wait for 2/3 replicas to ACK (typically < 1ms)
- Return success to client immediately (< 10ms p99)
- Async replicate to any additional replicas (eventual consistency)
- Emit event to DynamoDB Streams for subscribers

**2. Read Path (Eventual Consistency)**
- Application calls GetItem with consistent_read=false
- Request router hashes partition key to partition
- Router picks nearest replica (load balanced)
- Replica performs O(1) lookup in in-memory index
- If item exists: return (< 1ms, might be stale)
- If item doesn't exist: return immediately (cache miss)
- Fallback to leader only if requested explicit strong consistency

**3. Query Path (Sort Key Range)**
- Application specifies partition key and sort key range
- Request router determines partition
- Partition (or replica) performs range scan on sort key index
- Applies filter expression to results
- Returns paginated results with last_evaluated_key
- Client uses last_evaluated_key for next page

**4. Scan Path (Full Table)**
- Application initiates scan with filter expression
- Request router parallelizes across all partitions
- Each segment (partition range) performs local scan in parallel
- Applies filter expression (server-side filtering)
- Merges results and returns with pagination
- Uses segments parameter for performance (N segments = N parallel reads)

**5. Global Table Replication**
- Write to primary region's table
- Replication stream detects change immediately
- Sends replicated item to other regions asynchronously
- Other regions apply change within 100-200ms (typical)
- All regions eventually consistent with same data
- Read from any region returns latest or near-latest data

---

## 6. Deep Dive

### Component 1: Partitioning & Sharding Strategy

#### Partition Key Design
```
The partition key determines which partition stores the item.
Hash value: md5(partition_key) mod total_partitions

Example: user_id = "user_123"
md5("user_123") = 0x abc123...
0xabc123 mod 65536 = partition 12345

Distribution:
Uniform hashing ensures even distribution across partitions.
Hot partitions arise from non-uniform keys (e.g., today's date).
```

#### Handling Hot Partitions
```
Problem: 50% of requests go to popular user (celebrity profile).

Solutions:

1. Write Sharding (Add synthetic suffix):
   Instead of: user_id = "celebrity_123"
   Use: user_id = "celebrity_123#{random 0-9}"
   Distributes writes across 10 partitions.

   Downside: On read, query all 10 shards (fan-out).

2. Global Secondary Index (Alternative key):
   Create GSI with: PK = celeb_ranking, SK = view_count
   Direct read from GSI (different partition distribution).

3. Local Caching:
   Cache hot items in application memory or Redis.
   99% of reads served from cache (not DynamoDB).

4. Read Replicas:
   DynamoDB automatically replicates across 3 AZs.
   Read from any replica (3x read capacity effectively).
```

#### Partition Lifecycle
```
1. Table Creation: 4 partitions (4 * 10GB = 40GB capacity)

2. Growth Phase:
   - Partition reaches 10GB
   - DynamoDB automatically splits into 2 partitions
   - Keys rehashed to new partition
   - No downtime (online split)

3. Partition Management:
   - Adaptive Capacity: Overloaded partition borrows capacity
   - Automatic Rebalancing: Expensive keys moved to separate partitions
   - Throughput Distribution: Spreads across healthy partitions

4. Monitoring:
   - CloudWatch: ConsumedWriteCapacityUnits per partition
   - Alert when partition throttling occurs
   - Adjust table design if hot partitions persist
```

#### Trade-offs Table

| Design Choice | Pros | Cons | When to Use |
|---------------|------|------|------------|
| **Single Partition Key** | Simple queries, efficient | Hot partition risk | Small tables, uniform access |
| **Partition + Sort Key** | Range queries, flexible | More complex | E-commerce (orders, products) |
| **Write Sharding** | Distribute hot writes | Expensive reads (fan-out) | Very hot celebrity profiles |
| **Multiple GSIs** | Different access patterns | Index storage overhead | Multi-tenant with varied queries |
| **Computed Keys** | Distribute skewed keys | Harder to query | Time-series with even distribution |

---

### Component 2: Consistency Models & Transactions

#### Consistency Options
```
1. Eventual Consistency (Default)
   - Read from any replica (fastest, cheapest)
   - May return stale data (< 1 second typically)
   - 50% less RCU cost than strong consistency
   - Read from 1 replica shard

   Use case: Product catalogs, user profiles, leaderboards

2. Strong Consistency
   - Read from partition leader only
   - Always returns latest write
   - Higher latency (5-10ms vs 1-5ms)
   - Double RCU cost
   - Read from quorum of replicas

   Use case: Financial transactions, inventory checks, balance reads

3. Transactional Read (TransactGetItems)
   - Read multiple items atomically across partitions
   - All items see consistent snapshot
   - Higher latency + cost
   - Up to 25 items per transaction

   Use case: Shopping cart checkout (verify inventory + price)

4. Transactional Write (TransactWriteItems)
   - Write multiple items atomically (all-or-nothing)
   - Condition checks on all items
   - All-or-nothing semantics
   - Up to 25 items per transaction

   Use case: Debit account, credit account, update order status
```

#### Concurrency Control (Optimistic Locking)
```
Problem: Two clients update same item simultaneously.
Solution: Version-based optimistic locking.

Example Flow:

Client A reads: {user_id: "u1", balance: 1000, version: 5}
Client B reads: {user_id: "u1", balance: 1000, version: 5}

Client A updates: balance = 900 (withdrawal $100)
  PUT item with condition: version == 5
  Success! New version = 6

Client B updates: balance = 1100 (deposit $100)
  PUT item with condition: version == 5
  FAILS! Version is now 6 (conditional check failed)
  Client B must retry: read → recalculate → write

Implementation:
- Store version in item (Number type)
- Increment version on every write
- Condition expression: #v = :old_version
- Catch ConditionalCheckFailedException and retry

Drawback: Lost updates with high contention.
Solution: Implement application-level retry with exponential backoff.
```

#### Transaction Guarantees
```
TransactWriteItems guarantees (ACID-like):

1. Atomicity: All writes succeed or all fail
   - Partial writes impossible
   - Consistency guaranteed across multiple items

2. Consistency: Condition expressions validated for all items
   - Failed conditions roll back entire transaction
   - No dirty writes

3. Isolation: Transactions isolated from concurrent operations
   - Other transactions don't see partial state
   - Implementation: Optimistic locking + conflict detection

4. Durability: On success, data durable across replicas
   - Committed items replicated immediately
   - Data survives node failures

Limitations:
- Up to 25 items per transaction
- Transaction size < 4 MB
- Items must be in same table
- Transactions across tables require application coordination

Comparison with SQL Transactions:
- DynamoDB: Item-level + cross-item with conditions
- SQL: Full ACID with complex logic, but lower throughput
```

#### Trade-offs Table

| Aspect | Eventual Consistency | Strong Consistency | Transactional |
|--------|---------------------|-------------------|---------------|
| **Latency** | 1-5ms | 5-10ms | 15-50ms |
| **Cost** | 1 RCU | 2 RCU | 4 RCU + overhead |
| **Staleness** | < 1 sec | 0 sec (always fresh) | 0 sec (atomic) |
| **Use Case** | User profile, cache | Balance, inventory | Payment, multi-step |
| **Scalability** | 3x (3 replicas) | 1x (leader only) | 1x (leader only) |

---

### Component 3: DynamoDB Streams & Change Data Capture

#### Stream Architecture
```
When item changes in DynamoDB:
1. Change recorded in table
2. Change event emitted to stream
3. Event stored in stream (24 hours retention)
4. Consumers pull events and process

Event Types:
- INSERT: New item created
- MODIFY: Item updated
- REMOVE: Item deleted

Stream Spec:
- Event format: Item image before and after change
- Ordering: Per partition (not globally ordered)
- Retention: 24 hours
- Throughput: Up to 4KB/sec per shard
```

#### Usage Patterns
```
1. Trigger Lambda Functions
   - Stream → Lambda (synchronous)
   - Update Elasticsearch for search
   - Send notifications (SNS)
   - Generate analytics

   Example:
   User updates profile → Stream event → Lambda
   → Update search index → Elasticsearch

2. Replicate to Other Systems
   - DynamoDB → Data Lake (S3) for analytics
   - DynamoDB → Cache (Redis) for invalidation
   - DynamoDB → Audit log for compliance

3. Real-time Analytics
   - Stream → Kinesis → Flink/Spark
   - Count events, compute metrics
   - Streaming aggregations

4. Event Sourcing
   - Stream is immutable event log
   - Replay events to rebuild state
   - Point-in-time recovery

Example Implementation (Lambda + SNS):

{
  "EventSource": "aws:dynamodb",
  "Records": [
    {
      "eventName": "MODIFY",
      "dynamodb": {
        "Keys": {
          "user_id": {"S": "u123"}
        },
        "OldImage": {
          "status": {"S": "inactive"},
          "last_login": {"N": "1710700800"}
        },
        "NewImage": {
          "status": {"S": "active"},
          "last_login": {"N": "1710787200"}
        },
        "SequenceNumber": "123456",
        "SizeBytes": 512
      }
    }
  ]
}

Lambda Handler:
def lambda_handler(event, context):
    for record in event['Records']:
        if record['eventName'] == 'MODIFY':
            user_id = record['dynamodb']['Keys']['user_id']['S']
            new_image = record['dynamodb']['NewImage']

            # Publish to SNS
            sns.publish(
                TopicArn='arn:aws:sns:...',
                Message=f'User {user_id} updated',
                Subject='User Status Change'
            )

            # Update search index
            elasticsearch.index(
                index='users',
                id=user_id,
                body=new_image
            )
```

---

## 7. Scalability & Performance

### Scaling per Layer

#### Throughput Scaling
```
Provisioned Capacity:
- 1 RCU = 1 strongly consistent 4KB read/sec
- 1 WCU = 1 write (1KB) per second

Auto-scaling Rules:
- Target utilization: 70% (configurable)
- Scale up: When reaching 70% capacity
- Scale down: When below 25% capacity
- Cooldown: 60 seconds (prevents thrashing)

Example:
Peak: 700K reads/sec × 10KB = 1.75M RCUs
Auto-scale to: 2.5M RCUs (at 70% utilization)

Cost impact:
- On-demand pricing: $1.25 per 1M WCU = $3,750/month per region
- Provisioned pricing: $0.47 per WCU per month = $1,410/month (lower for steady workloads)

Recommendation: Use on-demand for unpredictable workloads, provisioned for steady baseline.
```

#### Partition Scaling
```
DynamoDB automatically splits partitions when:
1. Partition reaches 10GB
2. Partition exceeds 40K RCU/40K WCU

Adaptive Capacity allows temporary overload:
- Burst up to 4x capacity for 30 minutes
- If sustained, triggers partition split
- No manual intervention needed

Scaling timeline:
- Write spike → 30 minutes of bursting → Automatic rebalancing
- No downtime, completely transparent
```

#### Connection Pooling
```
Client Library (AWS SDK):
- Maintains TCP connection pool
- Reuses connections across requests
- Default pool size: 50-100 connections
- Keep-alive: Automatically managed

Best practices:
- Single DynamoDB client per application (singleton)
- Use async clients for high throughput
- Connection pooling reduces latency (reuse vs. create)
```

### Query Optimization

#### Projection Expressions
```
Problem: Fetching full items when only specific attributes needed.
Solution: Use ProjectionExpression to fetch only required attributes.

Example:
Full item: 10 KB
Projected (name, email, status): 200 bytes
Savings: 50x reduction in bandwidth

Trade-off: Slight CPU overhead for projection filtering.

Implementation:
GET /items/users/user_123?projection_expression=name,email,created_at

Benefits:
- Reduced bandwidth (network I/O)
- Reduced RCU consumption (billed per 4KB)
- Faster response times
```

#### Batch Operations
```
GetItem: 1 request per item
BatchGetItem: Up to 100 items per request

Efficiency:
- Reduce latency: 1 round-trip vs. 100
- Reduce overhead: 1 HTTP request vs. 100
- Reduce cost: Same RCU, fewer API calls

Example:
100 items × 4KB each = 400 RCU for GetItem × 100 = 40K API calls
Batch: 100 items / 100 per batch = 1 batch = 100 API calls
Savings: 400x fewer API calls, same throughput
```

#### Index Selection
```
1. Base Table Query:
   Partition key = user_id, Sort key = order_id
   Range query: user_id = "u1" AND order_id BETWEEN "2026-01" AND "2026-12"
   Cost: 4-10 RCU (efficient)

2. GSI Query:
   If querying: status = "completed" AND order_id = "ord_123"
   Create GSI: PK = status, SK = order_id
   Cost: Same as base table (separate capacity)

3. LSI Query:
   If querying: user_id = "u1" AND updated_at BETWEEN T1 AND T2
   Create LSI: PK = user_id (same), SK = updated_at
   Cost: Shared capacity with base table

Recommendation:
- Use base table for common queries
- Add GSI for alternative access patterns
- Avoid LSI (harder to manage, shared capacity)
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios Table

| Failure | Detection | Recovery | RTO | RPO | Impact |
|---------|-----------|----------|-----|-----|--------|
| **Single replica down** | 5 seconds | Auto failover to other replica | < 1 sec | 0 | None |
| **Partition leader down** | 5 seconds | Promote replica (Paxos consensus) | 10 sec | 0 | Brief throttling |
| **Entire AZ down** | 1 second | Replicas in other AZs handle all traffic | 1 min | 0 | Capacity reduced to 2 AZs |
| **Data center partition** | 5 seconds | Minority partition becomes read-only | N/A | 0 | Possible rejected writes |
| **Disk corruption** | On write | Replica takes over, corrupted shard rebuilt | 5 min | < 1 sec | Stale data in rebuild |
| **Replication lag spike** | In metrics | Eventual consistency (1-10 sec) | N/A | 10 sec | Possible stale reads |
| **Regional outage** | 1 second | Switch to Global Table replica region | 5 min | 100 ms | Possible write loss (async replication) |
| **Table accidentally deleted** | On discovery | Restore from on-demand backup | Hours | 1 hour | Data loss since backup |

### High Availability Strategy

#### Multi-AZ Replication (Built-in)
```
Every DynamoDB table automatically replicates across 3 AZs:

AZ-1: Partition A (leader) + Partition B (replica) + Partition C (replica)
AZ-2: Partition A (replica) + Partition B (leader) + Partition C (replica)
AZ-3: Partition A (replica) + Partition B (replica) + Partition C (leader)

Write quorum: 2/3 replicas must acknowledge
Read: Can read from any replica (eventual) or leader (strong)

Failure scenarios:
1. Single node fails → Other 2 AZs handle traffic
2. Single AZ fails → Other 2 AZs handle (33% capacity impact)
3. 2 AZs fail → Read-only (cannot write without quorum)

Availability: 99.999% (five nines)
```

#### Global Tables (Multi-Region)
```
Setup: Primary table in Region A, replica in Region B, Region C

Replication:
- Write to Region A → Immediately returns
- Async replicate to Regions B, C (100-200ms)
- Read from any region (eventually consistent)

Failover:
- Region A fails → Designate Region B as primary
- Apps redirect to Region B
- RTO: 1-5 minutes (manual promotion)

Limitations:
- Eventually consistent (< 200ms)
- Write conflicts resolved by last-write-wins (LWW)
- Regional latency for reads (50-100ms)

Cost:
- Replication to N regions = (N+1) × base cost
- 5 regions = 6x cost
```

#### Backup & Disaster Recovery
```
1. On-Demand Backup:
   - Point-in-time snapshot
   - No performance impact
   - Instant creation
   - Stored in S3 (independent from table)
   - Restore to new table (different name)
   - Cost: $0.10 per GB

2. Continuous Backups (PITR):
   - Automatic hourly backups
   - 35-day retention
   - Restore to any point in past 35 days
   - Cost: $0.10 per GB + storage

3. Cross-Region Backup:
   - Copy backup to another region
   - Protects against regional outage
   - Cost: $0.10 per GB (standard rates)

Recovery Procedure:
1. Detect data loss incident
2. Restore from backup to new table (temp table)
3. Run reconciliation queries
4. Cut over to restored table
5. Delete original table (after verification)

RTO: 10-30 minutes (restore table size dependent)
RPO: 1 hour (PITR interval)
```

---

## 9. Monitoring & Observability

### Key Metrics Table

| Metric | Type | Alert Threshold | Owner | Action |
|--------|------|-----------------|-------|--------|
| **ConsumedReadCapacity** | Throughput | > 80% of provisioned | Platform | Scale up |
| **ConsumedWriteCapacity** | Throughput | > 80% of provisioned | Platform | Scale up |
| **UserErrors** | Error Rate | > 1% | App Team | Review code |
| **SystemErrors** | Error Rate | > 0.1% | Platform | Investigate |
| **SuccessfulRequestLatency** | Latency | p99 > 100ms | Platform | Investigate hot keys |
| **ReplicationLatency** | Durability | > 1 second | Platform | Check replication |
| **ConditionalCheckFailedRequests** | Contention | > 10% | App Team | Review locking strategy |
| **ItemCollectionSize** | Query Efficiency | > 100KB returned | App Team | Add filter expression |
| **StreamRecords** | Data Capture | > 1M/sec | Platform | Scale stream shards |
| **BackupDurationMinutes** | Backup Health | > 60 min | DBA | Investigate |

### CloudWatch Alarms
```yaml
Alarms:
  - ConsumedWriteCapacityUnits > 240K (on 300K provisioned):
      Action: SNS notification, auto-scale
      Threshold: 80% of capacity

  - UserErrors > 100/minute:
      Action: Page on-call, check DynamoDB service
      Threshold: Abnormal error rate

  - SuccessfulRequestLatency p99 > 100ms:
      Action: SNS notification, investigate
      Threshold: Higher than baseline (typically 10-50ms)

  - ConditionalCheckFailedRequests > 1000/minute:
      Action: SNS notification, investigate contention
      Threshold: High retry rate indicates design issue

Dashboards:
- Table overview (capacity, throughput, errors)
- Query patterns (top queries, hot partitions)
- Replication health (lag, consistency)
- Cost tracking (RCU, WCU, storage)
```

### Logging Strategy
```
DynamoDB CloudTrail Logs:
- All API calls logged (PutItem, GetItem, Query, Scan)
- Stored in S3
- Enable for audit trail

Application Logs:
- Log failed conditions (ConditionalCheckFailed)
- Log retry attempts (exponential backoff)
- Log slow operations (> 100ms)
- Structure: JSON with trace_id, user_id, operation, duration_ms

Example Log Entry:
{
  "timestamp": "2026-03-17T10:30:45.123Z",
  "trace_id": "abc123def456",
  "operation": "GetItem",
  "table_name": "orders",
  "partition_key": "user_123",
  "duration_ms": 3.5,
  "status": "success",
  "consumed_capacity": {
    "read_units": 2.5
  },
  "item_size_bytes": 8192
}
```

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Choice | Alternatives | Reasoning |
|----------|--------|--------------|-----------|
| **Database** | DynamoDB | Cassandra, MongoDB, SQL | DynamoDB: fully managed, 99.999% SLA, auto-scaling |
| **Consistency Model** | Eventual (default) + Strong (optional) | Synchronous (high latency), Quorum (complex) | Eventual: low latency, Strong: available on demand |
| **Replication** | 3-way async (multi-AZ) | 2-way (lower durability), 5-way (higher cost) | 3-way: balance of durability and cost |
| **Partitioning** | Hash-based (partition key) | Range-based (sorted), Directory-based | Hash: uniform distribution, simpler |
| **Transactions** | TransactWriteItems (up to 25 items) | Saga pattern (application logic), 2PC | TransactWrite: simple, limited to 25 items |
| **Indexing** | GSI for alternative queries | LSI (shared capacity), Denormalization | GSI: separate capacity, flexible |
| **Backup** | PITR (35-day retention) | Manual snapshots, continuous replication | PITR: automated, affordable, long retention |
| **Monitoring** | CloudWatch native | Datadog, New Relic, Prometheus | CloudWatch: integrated, free, comprehensive |

### Alternative Architectures

#### 1. Cassandra (Distributed Database)
```
Pros:
- Multi-datacenter built-in (simpler geo-distribution)
- Lower latency (Cassandra Ring topology)
- Tunable consistency per query
- Lower cost at massive scale

Cons:
- Operational overhead (self-managed cluster)
- Complex partition design
- No built-in transactions
- Requires experienced DBA team

When to use: 100TB+ scale, complex queries, multi-region native
Cost: Self-managed (cheap) vs. managed service (expensive)
```

#### 2. MongoDB (Document Database)
```
Pros:
- Flexible schema (JSON documents)
- Complex queries with aggregation pipeline
- Horizontal sharding (built-in)
- ACID transactions (4.0+, up to 16MB)

Cons:
- Higher memory footprint
- Slower for simple key-value access
- Consistency complexity (eventual by default)
- Cost can exceed DynamoDB at scale

When to use: Complex documents, flexible schema, SQL-like queries
Performance: 100K ops/sec (DynamoDB), 50K ops/sec (MongoDB)
```

#### 3. PostgreSQL (SQL Database)
```
Pros:
- ACID transactions across tables
- Complex SQL queries with joins
- Mature ecosystem
- Lower cost (open-source)

Cons:
- Vertical scaling limit (~100K ops/sec per instance)
- Manual sharding complexity
- High operational overhead
- Latency 50-100ms (vs. 10ms DynamoDB)

When to use: Complex transactions, joins, structured data
Scaling: Difficult (requires application-level sharding)
```

---

## 11. Summary

DynamoDB is a fully managed, horizontally scalable NoSQL database that solves the core challenge of building distributed systems at massive scale. This design handles 1M+ RPS globally with < 10ms p99 latency, automatic multi-AZ replication, and 99.999% availability. By leveraging partition keys for sharding, eventual consistency for performance, and TransactWriteItems for multi-item ACID guarantees, the system achieves predictable performance even at petabyte scale. The combination of GSIs for flexible queries, DynamoDB Streams for change data capture, and comprehensive backup/PITR capabilities makes it suitable for e-commerce platforms, real-time applications, and analytics workloads that demand high throughput with operational simplicity.

---

## 12. References

- [AWS DynamoDB Developer Guide](https://docs.aws.amazon.com/dynamodb/)
- [DynamoDB Consistency Models - AWS Official](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html)
- [Designing DynamoDB Tables for Scale](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html)
- [Amazon DynamoDB: A Fully Managed NoSQL Database Service](https://www.allthingsdistributed.com/files/amazon-dynamodb-sosp2012.pdf)
- [Dynamo: Amazon's Highly Available Key-value Store](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [DynamoDB Global Tables - Multi-Region Setup](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GlobalTables.html)
- [High-Performance DynamoDB Applications](https://www.youtube.com/watch?v=ouzKlf0RfgI) - re:Invent Talk
