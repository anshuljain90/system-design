# System Design: Distributed Cache (Redis / Memcached)

## 1. Requirements Clarification

### Functional Requirements
- Store arbitrary key-value data with short TTL
- Get, Set, Delete operations with O(1) average complexity
- Support for data types: strings, hashes, lists, sets, sorted sets
- Atomic operations and transactions
- Expiration/TTL support with automatic cleanup
- Pub/Sub messaging capability

### Non-Functional Requirements
- **Latency**: < 5ms for 99th percentile read operations
- **Throughput**: 100K+ ops/second per instance, 1M+ ops/second across cluster
- **Availability**: 99.99% uptime (4 nines)
- **Consistency**: Eventually consistent with strong consistency options
- **Data durability**: Optional persistence to disk
- **Scalability**: Horizontal scaling to 1000+ instances
- **Memory efficiency**: GB-scale in-memory storage

### Out of Scope
- Complex graph queries
- Full-text search indexing
- Transactions across multiple keys (basic transactions only)
- Automatic backup/disaster recovery (manual management)

---

## 2. Back-of-the-Envelope Estimation

### Scale Assumptions
- **Daily Active Users (DAU)**: 100 million
- **Peak Concurrent Users**: 10 million
- **Requests Per Second (RPS)**: 5 million total (read:write = 80:20)
  - Read RPS: 4 million
  - Write RPS: 1 million
- **Average Session**: 30 minutes
- **Data per User**: 5 KB (session data, preferences, cart)

### Storage Calculation
```
Total Storage = DAU × Data per User × Replication Factor
              = 100M × 5KB × 3 (for replication + failover)
              = 1.5 TB total
              ≈ 500 GB per node (using 3-node cluster)
```

### Memory per Node (99th percentile)
```
Peak Concurrent Users × Data per User
= 10M × 5KB
= 50 GB

Per node (assuming 3-node cluster):
= 50GB / 3 = ~16.7 GB
Recommendation: 32 GB per node (buffer for overhead)
```

### Bandwidth Calculation
```
Read Bandwidth = 4M ops/sec × 1 KB = 4 GB/sec = 32 Gbps
Write Bandwidth = 1M ops/sec × 2 KB = 2 GB/sec = 16 Gbps
Replication Bandwidth (for 3-copy replication) = 3x of writes = 48 Gbps
```

### Cache Hit Rate Impact
- Assuming 90% hit rate → 90% of reads satisfied from cache
- 10% miss rate → requests go to primary database
- Cost savings: 4M × 0.9 × $0.0001/request = ~$360/day in DB load reduction

---

## 3. API Design

### Core Endpoints

#### String Operations
```
GET /cache/{key}
Response (HIT):
{
  "status": "success",
  "value": "cached_value",
  "ttl_remaining_ms": 3600000
}

Response (MISS):
{
  "status": "not_found",
  "message": "Key does not exist"
}

PUT /cache/{key}
Request:
{
  "value": "new_value",
  "ttl_seconds": 3600,
  "options": {
    "nx": true,  // Only set if not exists
    "xx": true   // Only set if exists
  }
}

Response:
{
  "status": "success",
  "key": "user_123",
  "expiry": "2026-03-17T15:30:00Z"
}

DELETE /cache/{key}
Response:
{
  "status": "success",
  "deleted": true
}
```

#### Hash Operations
```
POST /cache/{key}/hash
Request (HSET):
{
  "operation": "hset",
  "field": "email",
  "value": "user@example.com"
}

GET /cache/{key}/hash?field=email
Response (HGET):
{
  "status": "success",
  "field": "email",
  "value": "user@example.com"
}

POST /cache/{key}/hash?operation=hgetall
Response:
{
  "status": "success",
  "hash": {
    "email": "user@example.com",
    "name": "John Doe",
    "age": "30"
  }
}
```

#### Batch Operations
```
POST /cache/batch
Request:
{
  "operations": [
    {"op": "get", "key": "user_123"},
    {"op": "set", "key": "user_456", "value": "data456", "ttl": 3600},
    {"op": "del", "key": "user_789"}
  ]
}

Response:
{
  "status": "success",
  "results": [
    {"op": "get", "value": "data123"},
    {"op": "set", "status": "ok"},
    {"op": "del", "deleted": 1}
  ]
}
```

#### Pub/Sub
```
POST /cache/subscribe
Request:
{
  "channel": "user_notifications"
}

Response (WebSocket upgrade):
Connected to channel, listening for messages

POST /cache/publish
Request:
{
  "channel": "user_notifications",
  "message": {
    "event": "order_placed",
    "order_id": "12345"
  }
}

Response:
{
  "status": "success",
  "subscribers_notified": 1500
}
```

---

## 4. Data Model / Schema Design

### Database Choice Justification
**Redis** is chosen over Memcached because:
- **Data Types**: Supports strings, hashes, lists, sets, sorted sets (Memcached = strings only)
- **Persistence**: RDB snapshots and AOF logs available
- **Replication**: Built-in master-slave replication
- **Lua Scripting**: Atomic multi-key operations
- **Cluster Support**: Redis Cluster provides sharding
- **Pub/Sub**: Native messaging without external queue

**Trade-off**: Redis uses more CPU; Memcached is simpler for string-only caches

### Core Data Structures

#### User Session Storage (Redis Hashes)
```
KEY: session:{session_id}
TYPE: Hash

Fields:
- user_id: string (UUID)
- username: string
- email: string
- created_at: timestamp
- last_activity: timestamp
- ip_address: string
- device_type: string
- permissions: JSON string
- cart_items: JSON string (serialized)

EXAMPLE:
HSET session:abc123def456 \
  user_id "usr_789" \
  username "johndoe" \
  email "john@example.com" \
  created_at "1710700200" \
  last_activity "1710700800" \
  ip_address "192.168.1.1" \
  device_type "mobile" \
  permissions '[\"read\", \"write\"]' \
  cart_items '[{\"id\": \"prod_123\", \"qty\": 2}]'

TTL: 1800 seconds (30 minutes, with sliding window on access)
```

#### User Preferences (Redis Hashes)
```
KEY: user_prefs:{user_id}
TYPE: Hash

Fields:
- theme: string (dark/light)
- language: string (en/es/fr)
- notifications_enabled: boolean (0/1)
- timezone: string (UTC)
- currency: string (USD)

TTL: 86400 seconds (24 hours)
```

#### Rate Limiting (Redis Strings / Sorted Sets)
```
KEY: rate_limit:{api_key}:{minute}
TYPE: String (counter)

EXAMPLE:
INCR rate_limit:api_key_123:202603170930
TTL: 60 seconds

Alternative (sliding window):
KEY: rate_limit_sliding:{api_key}
TYPE: Sorted Set with timestamps as scores

ZADD rate_limit_sliding:api_key_123 1710700800 "req1"
ZADD rate_limit_sliding:api_key_123 1710700801 "req2"
ZCOUNT rate_limit_sliding:api_key_123 (now-60) +inf
```

#### Leaderboard (Redis Sorted Sets)
```
KEY: leaderboard:{game_id}
TYPE: Sorted Set (member -> score)

EXAMPLE:
ZADD leaderboard:chess_2026 850 "user_123"
ZADD leaderboard:chess_2026 920 "user_456"
ZADD leaderboard:chess_2026 890 "user_789"

Query top 10:
ZREVRANGE leaderboard:chess_2026 0 9 WITHSCORES

TTL: None (persistent)
```

#### Cache-Aside Pattern (Product Data)
```
KEY: product:{product_id}
TYPE: String (JSON serialized)

VALUE:
{
  "id": "prod_123",
  "name": "Premium Headphones",
  "price": 199.99,
  "stock": 1500,
  "category": "electronics",
  "rating": 4.8,
  "reviews_count": 2500
}

TTL: 3600 seconds (1 hour)

Access Pattern:
1. GET product:prod_123 from cache
2. If MISS, fetch from DB and SET with TTL
3. If HIT, return from cache
```

#### Bloom Filter (User Email Existence)
```
KEY: email_bloom_filter
TYPE: Bit array (via Redis module or string operations)

Purpose: Quick negative check - "does this email NOT exist?"
False positive rate: < 1%
Size: 10MB for 100M users

ALTERNATIVE: Set for exact lookups
KEY: valid_emails
TYPE: Set
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────────────────┐
│                        CLIENT APPLICATIONS                           │
│  (Web Servers, Mobile Apps, Microservices, Admin Tools)             │
└───────────────────────────────┬─────────────────────────────────────┘
                                │ TCP/UDP Connection
                    ┌───────────┴────────────┐
                    │                        │
        ┌───────────────────────┐  ┌─────────────────────┐
        │   Load Balancer       │  │   Load Balancer     │
        │   (HAProxy/Nginx)     │  │   (HAProxy/Nginx)   │
        │   (Route by hash)     │  │   (Route by hash)   │
        └───────────┬───────────┘  └──────────┬──────────┘
                    │                         │
        ┌───────────────────────────────────────────────┐
        │         Redis Cluster (6-9 nodes)             │
        ├───────────────────────────────────────────────┤
        │                                               │
        │  ┌──────────────┐  ┌──────────────┐          │
        │  │  Master 1    │  │  Master 2    │  ...     │
        │  │ (Shard 0)    │  │ (Shard 1)    │          │
        │  │ 32GB RAM     │  │ 32GB RAM     │          │
        │  │ RDB + AOF    │  │ RDB + AOF    │          │
        │  │ Peer2Peer    │  │ Peer2Peer    │          │
        │  └────┬─────────┘  └──────┬───────┘          │
        │       │                   │                   │
        │  ┌────┴──────┐       ┌───┴──────┐            │
        │  │ Replica 1 │       │ Replica 1│            │
        │  │ (Shard 0) │       │ (Shard 1)│            │
        │  │ Standby   │       │ Standby  │            │
        │  └───────────┘       └──────────┘            │
        │                                               │
        │  Gossip Protocol (Port 16379)                │
        │  Cluster Slot Management                     │
        │  Automatic Failover (Sentinel)               │
        │                                               │
        └───────────────────────────────────────────────┘
                    │ Replication │ Persistence
                    ▼             ▼
        ┌──────────────────────────────────┐
        │  Backup & Persistence            │
        │  - RDB Snapshots (S3)            │
        │  - AOF Logs (EBS)                │
        │  - Cross-region Replication      │
        └──────────────────────────────────┘
```

### Component Table

| Component | Technology | Responsibility | Scaling |
|-----------|-----------|-----------------|---------|
| **Client Library** | jedis, redis-py, node-redis | Connection pooling, command buffering, retry logic | Per application |
| **Load Balancer** | HAProxy / NGINX | Hash-based routing to cluster nodes | 2-4 LBs, consistent hashing |
| **Redis Master** | Redis 7.x | Primary writes, data ownership, coordination | Horizontal sharding (16384 slots) |
| **Redis Replica** | Redis 7.x | Read replicas, failover standby, RDB generation | 2-3 replicas per shard |
| **Sentinel** | Redis Sentinel | Monitoring, automatic failover, configuration propagation | 3-5 sentinel nodes |
| **AOF Persistence** | Redis AOF | Durability, crash recovery, point-in-time recovery | 1 per master |
| **RDB Snapshots** | Redis RDB + S3 | Long-term backup, disaster recovery | Hourly snapshots to S3 |
| **Monitoring** | Prometheus + Grafana | Metrics, alerts, dashboards | Central monitoring |
| **Pub/Sub** | Redis Pub/Sub | Message broadcasting, real-time notifications | Built-in to cluster |

### Core Workflow

#### Write Operation (Set Key-Value)
```mermaid
sequenceDiagram
    participant App as Application Server
    participant LB as Load Balancer
    participant Master as Redis Master
    participant Replica as Redis Replica
    participant AOF as AOF Log
    participant Cluster as Cluster Gossip

    App->>LB: SET user_123={data}, TTL=3600
    LB->>LB: Hash(key) -> Slot -> Route to Master
    LB->>Master: SET command
    Master->>Master: Check key slot ownership
    Master->>Master: Update in-memory data structure
    par Master Replication
        Master->>Replica: REPLCONF ACK + data
        Replica->>Replica: Update replica data
    end
    par Persistence
        Master->>AOF: Write to AOF log
    end
    Master->>Master: Increment operation count
    Master->>Cluster: Gossip state update
    Master->>LB: OK response with version
    LB->>App: {status: "success", version: 1}

    Note over Master: Async replication completes
    Note over AOF: AOF fsync (every 1 sec default)
```

#### Read Operation (Get Key-Value)
```mermaid
sequenceDiagram
    participant App as Application Server
    participant LB as Load Balancer
    participant Replica as Redis Replica
    participant Master as Redis Master
    participant DB as Primary Database

    App->>LB: GET user_123
    LB->>LB: Hash(key) -> Slot -> Route to Replica (if available)
    alt Read from Replica
        LB->>Replica: GET command
        Replica->>Replica: Check if key exists
        alt Key exists in replica
            Replica->>LB: Return value + TTL
            LB->>App: {status: "hit", value: data}
        else Key missing (stale replica)
            Replica->>LB: Cache miss
            LB->>Master: GET command (fallback)
            Master->>LB: Return value
            LB->>App: {status: "hit", value: data}
        end
    else Direct read from Master
        LB->>Master: GET command
        Master->>Master: Check if key exists + TTL
        alt Key expired
            Master->>Master: Delete key
            Master->>LB: Cache miss
            LB->>DB: Query database
            DB->>LB: Return fresh data
            LB->>Master: SET for cache-aside pattern
            LB->>App: {status: "miss", fresh_value: data}
        else Key valid
            Master->>LB: Return value + TTL
            LB->>App: {status: "hit", value: data}
        end
    end
```

#### Pub/Sub Message Flow
```mermaid
sequenceDiagram
    participant Publisher as Publisher App
    participant LB as Load Balancer
    participant Master as Redis Master
    participant Channel as Channel (in-memory)
    participant Sub1 as Subscriber 1
    participant Sub2 as Subscriber 2

    Sub1->>Master: SUBSCRIBE channel:orders
    Sub2->>Master: SUBSCRIBE channel:orders
    Master->>Master: Add to channel subscription list

    Publisher->>LB: PUBLISH channel:orders {order_data}
    LB->>Master: PUBLISH command
    Master->>Channel: Add to channel message buffer
    Master->>Sub1: Push message via socket
    Master->>Sub2: Push message via socket
    Sub1->>Sub1: Process order notification
    Sub2->>Sub2: Process order notification
    Master->>LB: {status: "success", subscribers: 2}
    LB->>Publisher: Confirmation
```

#### Cluster Failover
```mermaid
sequenceDiagram
    participant Sentinel as Sentinel (3 nodes)
    participant Master as Redis Master
    participant Replica as Redis Replica
    participant Client as Client App
    participant LB as Load Balancer

    Master->>Sentinel: Heartbeat (periodic)
    Sentinel->>Sentinel: Monitor health

    Note over Master: Master node crashes

    Sentinel->>Master: Ping (no response)
    Sentinel->>Master: Ping (no response)
    Sentinel->>Sentinel: Increment failure counter

    Sentinel->>Sentinel: Quorum reached (2/3 sentinels)
    Sentinel->>Replica: SLAVEOF NO ONE
    Replica->>Replica: Promote to Master
    Sentinel->>Sentinel: Update cluster config
    Sentinel->>LB: New master is Replica (via config)

    Client->>LB: SET command
    LB->>Replica: Route to new master
    Replica->>Replica: Accept writes
    LB->>Client: OK

    Note over Master: Old master recovers
    Sentinel->>Master: SLAVEOF new_master_ip
    Master->>Master: Demote to replica
```

### Step-by-Step Workflow

**1. Write Path (Cache-Aside)**
- Application determines data is mutable
- Issues SET command through client library with TTL
- Client library hashes key to determine Redis node slot (0-16383)
- Load balancer routes to appropriate master based on slot ownership
- Master receives command, updates in-memory data structure (O(1))
- Master initiates async replication to replicas
- Master writes to AOF log for durability
- Master gossips slot information to cluster
- Returns success to client (5ms latency typical)
- Replicas asynchronously receive updates
- AOF fsyncs to disk every 1 second

**2. Read Path (Cache-Aside)**
- Application first tries cache GET
- Client library hashes key to slot
- Load balancer can route to replica for read scaling
- If key exists and not expired: cache hit (< 1ms)
- If key expired: deleted automatically, cache miss
- If cache miss: application fetches from DB
- Application populates cache with SET + TTL
- Next read returns from cache (99% of reads)

**3. Pub/Sub Notification Flow**
- Publisher calls PUBLISH channel_name message
- Master broadcasts to all subscribed clients on that channel
- Subscribers receive message via persistent connection
- No persistence (messages lost if nobody subscribed)
- Typical latency: < 10ms from publish to all subscribers

---

## 6. Deep Dive

### Component 1: Redis Cluster & Sharding

#### Architecture Details
```
Redis Cluster uses consistent hashing with 16384 slots.
Partition = CRC16(key) mod 16384

With 3 masters (6 nodes total with replicas):
- Master 1: Slots 0-5461 (shard 0)
- Master 2: Slots 5462-10922 (shard 1)
- Master 3: Slots 10923-16383 (shard 2)

Each master has 2 replicas for failover:
Master 1 + Replica 1 + Replica 2 (total 3 nodes for shard 0)
```

#### Trade-offs Table

| Aspect | Redis Cluster | Redis Sentinel + Master-Slave | Standalone Redis |
|--------|---------------|-------------------------------|------------------|
| **Sharding** | Built-in, automatic | Manual app-side or proxy | Manual (single node) |
| **Failover** | Auto (slot migration) | Auto (with Sentinel) | Manual |
| **Complexity** | High (cluster management) | Medium (external Sentinel) | Low |
| **Write scaling** | Yes (multiple shards) | No (single master) | No |
| **Read scaling** | Yes (read from replicas) | Yes (read from replicas) | No |
| **Max throughput** | 1M+ ops/sec | 100K+ ops/sec | 50K ops/sec |
| **Ops per node** | 4M ops/sec | 4M ops/sec | 4M ops/sec |
| **Multi-key ops** | Limited (all keys in same slot) | Full support | Full support |
| **Cost** | Higher (more nodes) | Medium | Low |

#### Implementation Strategy
```
1. Start with 3-node Redis Sentinel + Master-Slave (dev/test)
2. Scale to 6-node Cluster as data grows
3. Use HashTag for related keys: {user_123}:profile, {user_123}:prefs
   - All keys with same tag go to same slot
   - Enables multi-key operations on same slot

Example:
MGET {user_123}:profile {user_123}:cart {user_123}:wishlist
All three keys hash to same slot (only {user_123} part is hashed)
```

---

### Component 2: Eviction Policy & Memory Management

#### Memory Constraints
```
Per node: 32 GB
Overhead per key: ~90 bytes (metadata)
Overhead per value: varies

For 100M user sessions (5KB each):
Raw data: 500 GB
With overhead: 600+ GB
Across 3 shards: 200 GB per node (fits in 32GB with compression)
```

#### Eviction Policies

| Policy | Behavior | Use Case |
|--------|----------|----------|
| **noeviction** | Return error when memory full | Safety-first, no data loss |
| **allkeys-lru** | Remove least recently used key | General purpose caching |
| **volatile-lru** | Remove LRU key with expiry set | TTL-based cache (preferred) |
| **allkeys-lfu** | Remove least frequently used key | Hot/cold data separation |
| **volatile-lfu** | Remove LFU key with expiry | Time-aware frequency cache |
| **random** | Random eviction | Fast, low CPU |
| **volatile-ttl** | Remove key closest to expiry | Time-based priority |

**Recommendation**: `volatile-lru` with TTL on all cache keys
- Removes least recently used keys when memory exceeds limit
- Respects TTL boundaries
- Predictable behavior for session caching

#### Configuration
```
# /etc/redis/redis.conf
maxmemory 32gb
maxmemory-policy volatile-lru
maxmemory-samples 5  # Check 5 keys when evicting

# RDB Snapshot
save 900 1      # Save every 900 sec if 1+ key changed
save 300 10     # Save every 300 sec if 10+ keys changed
save 60 10000   # Save every 60 sec if 10000+ keys changed

# AOF (Append-Only File)
appendonly yes
appendfsync everysec  # Fsync once per second
```

---

### Component 3: Persistence & Durability

#### Trade-offs Table

| Persistence Type | Recovery Speed | Data Loss Risk | CPU/IO Impact | Disk Space | Use Case |
|------------------|-----------------|----------------|---------------|-----------|----------|
| **None** | Instant loss | All data lost | None | None | Dev, ephemeral cache |
| **RDB Snapshot** | Seconds (1GB/sec) | ~1 hour (last snapshot) | High (fork spike) | 1:1 with RAM | Regular backups, disaster recovery |
| **AOF Only** | Minutes (1MB/sec) | < 1 second | Medium | 3-5x data size | High durability requirement |
| **RDB + AOF** | Seconds (RDB) + seconds (AOF rewrite) | < 1 second | High (both) | 4-6x data size | Mission-critical systems |
| **Replication Only** | Instant (from replica) | Node failure loss | None (async) | None | Development, non-critical |

**Recommendation**: RDB + AOF with replication
```
Setup:
1. Async replication to 2 replicas (near-instant failover)
2. RDB snapshots every hour to S3 (disaster recovery)
3. AOF enabled with everysec fsync (durable writes)
4. AOF rewrite when file > 1GB (compaction)

RTO: < 30 seconds (failover to replica)
RPO: < 1 second (AOF fsync)
```

---

## 7. Scalability & Performance

### Scaling per Layer

#### Network Layer
```
Challenge: 5M RPS → 32 Gbps bandwidth at saturation

Solutions:
1. TCP connection pooling (2000+ concurrent connections per client)
2. Pipelining: batch 100 commands/request (5M → 50K RPS)
3. Multi-threaded clients with IO multiplexing (epoll)
4. Compression for large values (Snappy, LZ4)

Bandwidth optimization:
- Raw: 5M ops × 1 KB = 5 GB/sec
- Pipelined (100x): 5M/100 × 1 KB = 50 MB/sec
- Compressed (5x): 50 MB × 0.2 = 10 MB/sec
```

#### Redis Node Layer
```
Per-node capacity: 4M ops/sec (single-threaded main loop)
Sharding strategy:

For 5M total RPS:
- 5M / 4M = 1.25 masters needed
- Use 3 masters for redundancy: 5M / 3 = ~1.67M RPS per master

With replicas (3 replicas per shard for read scaling):
- Total nodes: 9 (3 masters + 6 replicas)
- Read scaling: 3 replicas × 1.67M = 5M RPS from replicas
- Total RPS capacity: 1.67M × 3 masters + 5M replicas = 10M+ RPS

Bottleneck mitigation:
- Redis 7.x with multi-threading (4 threads) → 16M ops/sec per node
- Reduce network round-trips (pipelining)
```

#### Memory Optimization
```
Per-key memory usage breakdown:
- Key (user_123): 8 bytes
- Key metadata: 54 bytes
- Value (5KB): 5000 bytes
- Value metadata: 100 bytes
- Total: ~5.16 KB per entry

Optimization techniques:
1. String compression: LZ4 codec reduces 5KB to ~2KB
2. Hash encoding: Ziplist for small hashes (< 512 entries)
3. Integer encoding: Numeric strings stored as integers
4. Lazy deletion: Mark expired keys, clean on access
5. Lua scripts: Multi-operation in single call (reduce overhead)

Result: 50% memory savings → 10GB per node instead of 20GB
```

### Sharding Strategy

#### Consistent Hashing vs Redis Cluster Slots
```
Redis Cluster Slots (CHOSEN):
- Fixed 16384 slots (not consistent hashing)
- Deterministic: CRC16(key) % 16384
- Easier rebalancing (slots are atomic units)
- Better for fixed node counts

Slot distribution:
Master 1: 0-5461 (1/3)
Master 2: 5462-10922 (1/3)
Master 3: 10923-16383 (1/3)

Adding 4th master:
- Rebalance ~4096 slots (25%)
- Minimal data movement
```

#### Hot Key Mitigation
```
Problem: Popular keys (trending topics, celebrity profiles)
cause uneven load distribution

Solutions:
1. Local caching in application (L1 cache)
   - Application-level cache (caffeine, lru-cache)
   - TTL: 10-30 seconds
   - Reduces 80% of hot key requests

2. Cache replication
   - REPLICATE key_name command
   - Copy popular keys to all replicas
   - Every replica can serve reads

3. Secondary read-only replicas
   - Dedicated cluster for 10% hottest keys
   - Asynchronous sync from primary
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios Table

| Failure Scenario | Detection Time | Recovery Action | RTO | RPO | Data Loss |
|-----------------|-----------------|-----------------|-----|-----|-----------|
| **Single node down** | 30 sec (Sentinel) | Promote replica to master | 30 sec | 0 sec | None |
| **Master + 1 replica down** | 30 sec | Failover to 2nd replica | 1 min | < 1 sec | Pending writes in AOF |
| **Network partition (master isolated)** | 30 sec | Demote master, promote replica | 30 sec | < 1 sec | Writes during partition lost |
| **All nodes down** | Immediate | Manual intervention | Hours | 1 hour (last RDB) | Recent data (since RDB) |
| **Entire data center down** | Immediate | Switch to replica DC | 5 min | < 1 sec | None (cross-DC replication) |
| **Disk full (RDB)** | On snapshot | Cleanup old snapshots | 1 min | Ongoing | None (AOF continues) |
| **Replication lag spike** | Visible in metrics | App-side retry with consistency | 10 sec | < 5 sec | Possible stale reads |

### Durability Guarantees

#### Strong Durability Setup (Mission Critical)
```
1. Write to primary master (in-memory)
2. Master confirms write in AOF fsync (1 sec)
3. Wait for replication to 2+ replicas (10-50ms)
4. Return success to client

Guarantee: Data survives node failure + disk failure
RPO: < 1 second (AOF fsync interval)
RTO: 30 seconds (failover)

Drawback: 2-3x latency increase (50ms vs 5ms)
```

#### Standard Durability Setup (Most Services)
```
1. Write to primary master (in-memory)
2. Master initiates replication (async)
3. Master writes to AOF (async, fsync every 1 sec)
4. Return success to client immediately

Guarantee: Data survives single node failure
RPO: < 1 second (AOF fsync interval)
RTO: 30 seconds (failover to replica)

Trade-off: Low latency (5ms), acceptable RPO/RTO
```

#### High-Performance Setup (Ephemeral Data)
```
1. Write to primary master (in-memory)
2. Return success to client immediately
3. Async replication (best effort)
4. No AOF persistence

Guarantee: Data survives single node failure (if replicated in time)
RPO: Unlimited (could lose unreplicated writes)
RTO: 30 seconds (failover, loss of in-flight data)

Trade-off: Lowest latency (< 1ms), suitable for sessions/cache
```

### Availability Strategy

#### Geo-Distributed Setup
```
Primary Cluster: Region A (3 masters + 3 replicas)
Replica Cluster: Region B (read-only)

Failover scenarios:
1. Region A minor node failure: Failover within region A (30 sec)
2. Region A majority nodes down: Switch to Region B (5 min, write loss)
3. Network partition: Write to primary, read from either region

RPO: < 1 second (replication delay)
RTO: 30 sec (same-region) / 5 min (cross-region)
Availability: 99.99%
```

---

## 9. Monitoring & Observability

### Key Metrics Table

| Metric | Type | Alert Threshold | Owner | Impact |
|--------|------|-----------------|-------|--------|
| **ops_per_sec** | Throughput | > 4M on single node | Platform | Latency increase |
| **avg_latency_p99** | Latency | > 50ms | Platform | User experience |
| **hit_rate** | Cache Quality | < 80% | App Team | DB load increase |
| **eviction_rate** | Memory Pressure | > 1000 keys/sec | Platform | Data loss risk |
| **replication_offset** | Durability | > 1MB lag | Platform | Data loss on failover |
| **memory_usage** | Resource | > 85% of maxmemory | Platform | OOM eviction |
| **connected_clients** | Connections | > 50K | Platform | Connection pool exhaustion |
| **cpu_usage** | Resource | > 80% | Platform | Slow queries |
| **rdb_save_time** | Backup | > 60 sec | Platform | Backup completion risk |
| **aof_rewrite_time** | Persistence | > 30 sec | Platform | Disk space bloat |
| **cluster_slots_assigned** | Cluster Health | < 16384 | Platform | Missing slots/data |
| **sentinel_masters_in_quorum** | HA | < 2 | Platform | Failover blocked |

### Logging & Tracing

#### Log Levels
```
DEBUG:   Key-level operations (high volume, disabled in prod)
INFO:    Server events, replica sync, cluster state changes
WARNING: Slow queries (> 10ms), low memory, high eviction
ERROR:   Replication failures, AOF corruption, persistence errors
CRITICAL: Cluster split-brain, data corruption, quorum loss
```

#### Trace Example
```json
{
  "timestamp": "2026-03-17T10:30:45.123Z",
  "trace_id": "abc123def456",
  "span_id": "span_789",
  "operation": "GET",
  "key": "user_12345",
  "client_ip": "192.168.1.100",
  "duration_ms": 3.2,
  "status": "hit",
  "node": "redis-master-1",
  "memory_delta_bytes": 0,
  "replication_offset": 1000000,
  "aof_offset": 1000000
}
```

#### Prometheus Scrape Config
```yaml
scrape_configs:
  - job_name: 'redis'
    static_configs:
      - targets:
          - 'redis-master-1:6379'
          - 'redis-master-2:6379'
          - 'redis-master-3:6379'
          - 'redis-replica-1:6379'
          - 'redis-replica-2:6379'
          - 'redis-replica-3:6379'
    metrics_path: '/metrics'
    scrape_interval: 15s
```

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Choice | Alternatives | Reasoning |
|----------|--------|--------------|-----------|
| **Cache Type** | Redis | Memcached, Hazelcast | Redis: data types, persistence, pub/sub |
| **Cluster Model** | Redis Cluster | Sentinel+Proxy, Twemproxy | Cluster: native sharding, auto-rebalancing |
| **Replication** | Async primary-replica | Synchronous, Quorum | Async: low latency, acceptable RPO/RTO |
| **Persistence** | RDB + AOF | RDB only, AOF only, None | RDB+AOF: disaster recovery + durability |
| **Eviction** | volatile-lru | allkeys-lru, volatile-ttl | volatile-lru: respects TTL, predictable |
| **Connection Pool** | Jedis with HashSlot routing | Redisson, Lettuce | Jedis: lightweight, cluster-aware |
| **Monitoring** | Prometheus + Grafana | DataDog, New Relic | Prometheus: open-source, precise |
| **Backup Strategy** | S3 snapshots + cross-region | EBS snapshots, Automated backup | S3: durability, cost-effective, cross-region |

### Alternative Architectures

#### 1. Write-Through Cache (Synchronous Replication)
```
Pros: Strong consistency, no data loss
Cons: High latency (50-100ms), complex coordination
Use Case: Financial transactions, critical data

Flow:
App → Cache Write → DB Write → Confirm to client
```

#### 2. Memcached Cluster (Strings Only)
```
Pros: Simpler, lower memory overhead
Cons: No data types, no persistence, no cluster failover
Use Case: Simple session store, read-heavy workloads
```

#### 3. Local In-Process Cache (L1 Cache)
```
Pros: Sub-millisecond latency, no network
Cons: No data sharing between processes, memory bloat
Use Case: Frequently accessed reference data
Implementation: Caffeine (Java), LRU Cache (Node.js)
```

---

## 11. Summary

A distributed cache like Redis solves critical latency and scalability challenges by storing frequently accessed data in-memory at 1000x faster speeds than databases. This design handles 5M RPS across a 9-node cluster (3 masters + 6 replicas) with sub-5ms latency, 90%+ hit rates, and automatic failover within 30 seconds. By combining cluster sharding, async replication, and AOF persistence, the system achieves 99.99% availability while maintaining < 1 second RPO. Strategic use of eviction policies, memory optimization, and Pub/Sub messaging makes Redis a versatile foundation for sessions, rate limiting, leaderboards, and real-time features.

---

## 12. References

- [Redis Official Documentation](https://redis.io/docs/)
- [Redis Cluster Specification](https://redis.io/docs/management/replication/)
- [Salvatore Sanfilippo - Redis Design Philosophy](http://antirez.com/news/51)
- [Twitter Engineering: Cache Coherence Blog](https://engineering.twitter.com/)
- [AWS ElastiCache Best Practices](https://docs.aws.amazon.com/elasticache/)
- [Scaling Memcache at Facebook](https://www.usenix.org/system/files/nsdi21-yang.pdf)
- [High Performance MySQL - Chapter 8: Caching](https://shop.oreilly.com/product/0636920022343.do)
