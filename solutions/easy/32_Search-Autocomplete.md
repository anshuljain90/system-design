# System Design: Search Autocomplete / Typeahead

## 1. Requirements Clarification

### Functional Requirements (FRs)
- Users type a query prefix and get 5-10 suggested completions in real-time
- Suggestions rank by popularity (frequency of past searches)
- Suggestions must be returned within 100ms
- Support for multiple languages and special characters
- Ability to filter suggestions based on category (e.g., movies, news, products)

### Non-Functional Requirements (NFRs)
- Latency: <100ms for autocomplete results
- Availability: 99.99%
- Support 500M DAU with peak QPS of 500K
- Autocomplete data updates periodically (hourly/daily)
- Support typo tolerance and fuzzy matching

### Out of Scope
- Personalization based on user history (simplified version)
- Advanced NLP/ML-based ranking
- Real-time trending topics (covered separately)
- Search result ranking algorithm

---

## 2. Back-of-the-Envelope Estimation

### Scale
- **DAU (Daily Active Users)**: 500M
- **Search queries per day**: 500M users × 5 searches/day = 2.5B
- **Autocomplete requests per day**: 2.5B searches × 8 keypresses/search = 20B
- **Peak QPS**: 20B / 86400s × 3 (peak factor) = **~700K QPS**

### Storage
- **Vocabulary size**: ~100M unique prefixes (3-10 chars)
- **Per prefix entry**:
  - Key (8 bytes prefix hash)
  - Top-10 suggestions (10 × 50 bytes = 500 bytes)
  - Frequency count (8 bytes)
  - Total per entry: ~520 bytes
- **Total prefix trie storage**: 100M × 520 bytes = **~52GB**
- **Dictionary in memory (with compression)**: ~20-30GB

### Bandwidth
- **Outgoing**: 700K QPS × 50 bytes (avg suggestion) = **35MB/s**
- **Incoming**: 700K QPS × 10 bytes (query prefix) = **7MB/s**

### Cache
- **Hot prefixes** (80/20 rule): Top 20% = 20M prefixes × 520 bytes = **10.4GB**
- **Cache hit ratio target**: 80-90%

---

## 3. API Design

### REST Endpoints

#### GET /autocomplete
```
Request:
{
  "prefix": "iphone",
  "limit": 5,
  "category": "products",  // optional
  "region": "US"           // optional
}

Response:
{
  "status": "success",
  "suggestions": [
    {
      "text": "iphone 15",
      "frequency": 125000,
      "category": "products"
    },
    {
      "text": "iphone 15 pro",
      "frequency": 95000,
      "category": "products"
    },
    {
      "text": "iphone 14",
      "frequency": 87000,
      "category": "products"
    }
  ],
  "timestamp": "2026-03-17T10:30:00Z"
}

Status Codes:
- 200: Success
- 400: Invalid request (prefix missing)
- 429: Rate limited
- 503: Service unavailable
```

#### POST /analytics/track (internal)
```
Request:
{
  "prefix": "iphone",
  "selected_suggestion": "iphone 15",
  "timestamp": "2026-03-17T10:30:15Z",
  "user_id": "user_hash"
}

Response:
{
  "status": "success"
}
```

---

## 4. Data Model / Schema Design

### Database Choice: **Trie + Redis**
- **Why Trie**: Optimal for prefix matching, O(L) lookup where L = prefix length
- **Why Redis**: In-memory, supports fast reads, pub/sub for updates
- **Why PostgreSQL**: Persistent store for analytics and periodic updates

### Schema

#### PostgreSQL: Prefixes Table
```sql
CREATE TABLE search_prefixes (
  id BIGINT PRIMARY KEY,
  prefix VARCHAR(100) NOT NULL UNIQUE,
  frequency BIGINT DEFAULT 1,
  category VARCHAR(50),
  region VARCHAR(20),
  last_updated TIMESTAMP,
  is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_prefix_category ON search_prefixes(category, frequency DESC);
CREATE INDEX idx_region_frequency ON search_prefixes(region, frequency DESC);
```

#### PostgreSQL: Suggestions Table
```sql
CREATE TABLE suggestions (
  id BIGINT PRIMARY KEY,
  prefix_id BIGINT REFERENCES search_prefixes(id),
  suggestion_text VARCHAR(200) NOT NULL,
  rank INT,  -- top 1, top 2, etc.
  frequency BIGINT,
  category VARCHAR(50),
  timestamp TIMESTAMP
);

CREATE INDEX idx_prefix_id ON suggestions(prefix_id);
```

#### PostgreSQL: Query Log (Immutable)
```sql
CREATE TABLE query_logs (
  id BIGINT PRIMARY KEY,
  query VARCHAR(200),
  selected_suggestion VARCHAR(200),
  frequency BIGINT,
  timestamp TIMESTAMP,
  user_region VARCHAR(20)
);

-- Batch insert for analytics
```

### Redis Data Structure
```
Prefix Trie stored as:
  KEY: "prefix:iphone"
  VALUE: {
    "suggestions": [
      {"text": "iphone 15", "frequency": 125000},
      {"text": "iphone 15 pro", "frequency": 95000},
      ...
    ],
    "ttl": 3600,
    "updated_at": 1234567890
  }
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────┐
│   Load Balancer │
│   (Nginx/HAProxy)│
└────────┬────────┘
         │
    ┌────┴─────┬──────────┬──────────┐
    │           │          │          │
┌───▼───┐  ┌───▼───┐ ┌───▼───┐ ┌───▼───┐
│ AC    │  │ AC    │ │ AC    │ │ AC    │
│Server │  │Server │ │Server │ │Server │
│  (1)  │  │  (2)  │ │  (3)  │ │  (N)  │
└───┬───┘  └───┬───┘ └───┬───┘ └───┬───┘
    │          │          │        │
    └──────────┬──────────┴────────┘
               │
        ┌──────▼──────┐
        │ Redis Cache │
        │ (In-Memory) │
        │  Trie Store │
        └──────┬──────┘
               │
        ┌──────▼──────────┐
        │  PostgreSQL DB  │
        │  (Persistent)   │
        └─────────────────┘
               │
        ┌──────▼──────────┐
        │ Batch Processor │
        │ (Update Prefix) │
        │   Rankings      │
        └─────────────────┘
```

### Component Table

| Component | Purpose | Technology | Scaling |
|-----------|---------|-----------|---------|
| Load Balancer | Distribute requests | Nginx / HAProxy | Layer 4 (connection) / Layer 7 (request) |
| AC Servers | Serve autocomplete | Node.js / Go | Horizontal scaling, stateless |
| Redis Cache | Fast prefix lookups | Redis Cluster | Sharding by prefix hash |
| PostgreSQL | Persistent storage | PostgreSQL | Read replicas for analytics |
| Batch Processor | Update rankings hourly | Spark / Airflow | Off-peak processing |
| Message Queue | Async analytics | Kafka | Decouple logging from serving |

### Core Workflow

```mermaid
sequenceDiagram
    participant User
    participant LB as Load Balancer
    participant AC as AC Server
    participant Redis as Redis Cache
    participant DB as PostgreSQL
    participant Batch as Batch Processor

    User->>LB: Type "iph"
    activate LB
    LB->>AC: Route request
    deactivate LB

    activate AC
    AC->>Redis: GET prefix:iph
    activate Redis
    alt Cache Hit
        Redis-->>AC: Return suggestions
    else Cache Miss
        Redis-->>AC: null
        AC->>DB: Query suggestions WHERE prefix LIKE 'iph%'
        activate DB
        DB-->>AC: Top-10 results
        deactivate DB
        AC->>Redis: SET prefix:iph (with TTL=3600)
        activate Redis
        Redis-->>AC: OK
        deactivate Redis
    end
    deactivate Redis

    AC-->>User: Return 5 suggestions in <100ms
    deactivate AC

    Note over User,AC: User selects "iphone 15"
    User->>AC: Send selection + timestamp
    activate AC
    AC->>Kafka: Publish selection event
    deactivate AC

    Batch->>DB: Aggregate hourly selections
    activate Batch
    DB->>Batch: Updated frequency counts
    Batch->>Redis: Invalidate affected prefixes
    deactivate Batch
```

### Step-by-Step Workflow

1. **User Input**: User types a character, triggering autocomplete request with prefix (e.g., "iph")
2. **Load Balancing**: Request routed to least-loaded AC server via round-robin
3. **Cache Lookup**: AC server checks Redis for prefix key
4. **Cache Hit** (80% of requests):
   - Redis returns top-10 cached suggestions instantly
   - Latency: ~1-5ms
5. **Cache Miss** (20% of requests):
   - Query PostgreSQL for suggestions matching prefix
   - Sort by frequency, take top-10
   - Cache result in Redis with 1-hour TTL
   - Return to user
   - Latency: ~50-100ms
6. **User Selection**: When user selects a suggestion, event logged asynchronously to Kafka
7. **Batch Updates** (hourly):
   - Batch processor aggregates all selections from Kafka
   - Updates frequency counts in PostgreSQL
   - Invalidates affected prefixes in Redis cache
   - Recomputes top-10 suggestions

---

## 6. Deep Dive

### Component 1: Redis Trie + Caching Strategy

**Design Choice**: In-memory prefix trie with Redis
- Prefixes stored as sorted sets for O(1) lookup
- Suggestions stored as JSON blobs
- TTL-based expiration (1 hour default)

**Trade-offs**:

| Aspect | Approach | Trade-offs |
|--------|----------|-----------|
| **Storage** | Compress suggestions as JSON | Saves 40% space vs separate keys; ~2ms serialization overhead |
| **Update Strategy** | Invalidate on selection count threshold | Cache coherency vs update latency |
| **Replication** | Redis Sentinel + RDB snapshots | High availability; ~100ms failover |
| **Consistency** | Eventual consistency (1-hour stale) | Very fast reads; updates batched hourly |

**Implementation Details**:
```
Redis Key Format: prefix:{category}:{region}:{prefix_hash}
Example: prefix:products:US:abc123def

TTL: 3600 seconds (1 hour)
Memory Limit: 30GB (eviction policy: LRU)
Backup: RDB snapshot every 30 minutes
```

### Component 2: Batch Update Pipeline

**Design**: Kafka → Spark → PostgreSQL → Redis Invalidation

**Architecture**:
```
Query Selection Event (Kafka)
    ↓
Kafka Topic: "autocomplete-selections" (1 hour retention)
    ↓
Spark Job (scheduled hourly at 0:05)
    ├─ Read last 1 hour of selections
    ├─ Group by (prefix, category, region)
    ├─ Aggregate frequency counts
    └─ Write back to PostgreSQL
    ↓
PostgreSQL Update
    ├─ UPDATE search_prefixes SET frequency = frequency + ?
    └─ REFRESH suggestions VIEW (top-10 per prefix)
    ↓
Redis Invalidation Service
    └─ Delete cache keys matching updated prefixes
    └─ Next autocomplete request rebuilds from DB
```

**Trade-offs**:

| Aspect | Approach | Trade-offs |
|--------|----------|-----------|
| **Update Frequency** | Hourly batches | Stale data (max 1 hour); high throughput |
| **Alternative** | Real-time increment | Immediate consistency; 10x write overhead |
| **Consistency Model** | Eventual (BASE) | Eventually correct; simple operation |
| **Recovery** | Rebuild from Kafka | Re-run Spark job for any period |

### Component 3: Load Balancing & Request Routing

**Design**: Consistent hashing for prefix distribution
- Hash function: CRC32(prefix) % num_servers
- Sticky routing reduces cache fragmentation
- Server health checks via heartbeat

**Trade-offs**:

| Aspect | Approach | Trade-offs |
|--------|----------|-----------|
| **Routing** | Consistent hashing | Cache locality; uneven distribution on scale-out |
| **Alternative** | Round-robin | Even distribution; cache cold-start on each request |
| **Health Checks** | TCP + HTTP GET | Fast detection; overhead ~1% CPU |
| **Session Affinity** | None (stateless) | Horizontal scaling; no server state |

---

## 7. Scalability & Performance

### Scaling Per Layer

#### Autocomplete Servers (Stateless)
- **Current**: 10 servers handling 700K QPS
- **Queries per server**: 70K QPS
- **CPU utilization**: ~40% per server
- **Scaling strategy**: Add servers when CPU > 70%
  - Each new server: +70K QPS capacity
  - Auto-scaling threshold: 5-minute average

#### Redis Cache
- **Single Redis instance bottleneck**: ~100K QPS (read-only)
- **Solution**: Redis Cluster with 8 shards
  - Shard key: CRC32(prefix) % 8
  - Each shard: 3 replicas (master + 2 slaves)
  - Capacity: 8 × 100K = 800K QPS
  - Memory per shard: 4GB (30GB total)

#### PostgreSQL Database
- **Read-only OLAP workload**: 1000s reads/hour from batch jobs
- **Write-only**: Hourly batch updates from Spark
- **Scaling**:
  - 1 master (2GB) for batch writes
  - 3 read replicas for analytics queries
  - Replication lag: <1 second

### Optimization Techniques

1. **Prefix Compression**: Dictionary encoding reduces memory 40%
   - Common prefixes stored once (e.g., "iph" → 1, "ipho" → 2)

2. **Bloom Filters**: Quick negative lookups (no valid suggestions)
   - False positive rate: 1%, saves 30% memory

3. **Request Coalescing**: Merge identical concurrent requests
   - Wait 5ms before Redis lookup if same prefix pending
   - Reduces duplicate queries by 15%

4. **Predictive Caching**: Pre-cache next likely character
   - When user types "iph", cache "ipho", "iphon", etc.
   - Reduces miss rate 5-10%

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Cause | Detection | Recovery | Impact |
|----------|-------|-----------|----------|--------|
| **Redis Shard Down** | Hardware failure | Sentinel heartbeat timeout (3s) | Failover to replica | Latency spike 50ms; degraded to 750K QPS |
| **PostgreSQL Master Down** | Replication lag | Check heartbeat | Promote replica, re-sync | No user impact; batch updates delayed 1 hour |
| **AC Server Crash** | OOM / bug | Load balancer health check | Restart + re-route traffic | Per-server capacity lost; auto-scaling adds servers |
| **Network Partition** | Split-brain | Multi-zone detection | Quorum-based decision | 30s recovery; cache inconsistency possible |
| **Kafka Broker Down** | Hardware failure | Producer acks timeout | Rebalance partitions | Batch updates delayed; no query impact |

### Durability & Availability

**Durability**:
- PostgreSQL: WAL (Write-Ahead Logging) to disk
- RTO (Recovery Time Objective): <5 minutes
- RPO (Recovery Point Objective): <1 minute

**Availability**:
- SLA: 99.99% (52 minutes downtime/year)
- Multi-region deployment: US-EAST, US-WEST, EU
- Failover: Automatic via DNS (Route53)
- Consistency: Accept eventual consistency trade-off

**Redundancy**:
```
Redis:
  - 8 shards × 3 replicas = 24 instances
  - Minimum 2 shards up = 25% capacity (sufficient)

PostgreSQL:
  - 1 master + 3 replicas
  - If master down: promote replica in 30 seconds

AC Servers:
  - 10 servers, need 8 for 90% throughput
  - Graceful degradation
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Alert Threshold | Tool |
|--------|--------|-----------------|------|
| **Autocomplete Latency (p99)** | <100ms | >150ms | DataDog / CloudWatch |
| **Cache Hit Ratio** | >85% | <75% | DataDog |
| **Redis Memory Usage** | 22GB | >25GB | Prometheus |
| **QPS per Server** | 70K | >80K | Grafana |
| **Database Replication Lag** | <1s | >5s | CloudWatch |
| **Error Rate** | <0.01% | >0.1% | DataDog |
| **Batch Job Duration** | <30 min | >45 min | Airflow Logs |

### Logging & Tracing

**Application Logs**:
```
LOG FORMAT:
{
  "timestamp": "2026-03-17T10:30:15Z",
  "level": "INFO",
  "prefix": "iph",
  "cache_hit": true,
  "latency_ms": 3,
  "suggestions_count": 10,
  "region": "US",
  "user_id": "hash",
  "trace_id": "abc123"
}

Retention: 7 days
```

**Distributed Tracing** (Jaeger):
```
Trace: user_request_id
├─ Load Balancer (0-1ms)
├─ AC Server Request Parse (0-2ms)
├─ Redis Lookup (0-5ms)
├─ DB Query (0-50ms) [if cache miss]
└─ Response Serialization (0-5ms)
```

**Metrics Collection**:
- Prometheus scrapes metrics every 15 seconds
- DataDog APM for distributed tracing
- ELK Stack for centralized logging

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Pros | Cons | Alternative |
|----------|--------|------|------|-------------|
| **Cache Store** | Redis | Fast, in-memory, sub-ms latency | Single point of failure (mitigated with replication) | Memcached (no persistence), local cache (hard to scale) |
| **Persistence DB** | PostgreSQL | ACID, complex queries, good read scaling | Write bottleneck (solved by batching) | MongoDB (eventual consistency), DynamoDB (expensive at scale) |
| **Update Strategy** | Hourly batch | Simplicity, high throughput, low cost | 1-hour staleness | Real-time streams (10x infrastructure cost) |
| **Ranking Algorithm** | Frequency only | O(1) computation, deterministic | No personalization | ML-based (latency, complexity) |
| **Multi-region** | Active-active (DNS) | Reduced latency, fault tolerance | Consistency challenges | Active-passive (faster recovery) |
| **Request Handling** | Synchronous HTTP | Simple, easy to debug | Timeout risks at high load | Async + polling (UX complexity) |

---

## 11. Summary

This system design handles 700K QPS for autocomplete with <100ms latency using a Redis Trie cache fronting PostgreSQL, with hourly batch updates to refresh rankings. The architecture scales horizontally across stateless autocomplete servers, uses Redis Cluster sharding for cache distribution, and maintains 99.99% availability through multi-region deployment and automatic failover. The key insight is trading real-time consistency for simplicity: prefixes are cached for 1 hour, updated via batch jobs processing user selections from Kafka, enabling massive scale while keeping operations simple.

---

## 12. References

- [Apache Lucene Suggester Module](https://lucene.apache.org/core/9_0_0/core/org/apache/lucene/search/suggest/package-summary.html)
- [Twitter's Typeahead Search Architecture](https://twitter.com/) (industrial practice)
- [Google Search Autocomplete: A Study of Suggestions](https://research.google/pubs/pub34797/)
- [Redis as a Trie Store for Autocomplete](https://redis.io/docs/data-types/strings/) (practical guide)
- [Designing Data-Intensive Applications - Chapter 5](https://dataintensive.net/) (consistency models)
