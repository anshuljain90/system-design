# System Design: URL Shortener (TinyURL / Bitly)

## 1. Requirements Clarification

### Functional Requirements (FRs)
- Users can shorten long URLs into short aliases (6-8 characters)
- Redirect short URL to original long URL with HTTP 301/302
- Track click statistics (view count, referrer, timestamp)
- API to get analytics for a shortened URL
- Custom alias support (optional, user-provided)
- Expiration time for short URLs (optional)
- Delete shortened URL functionality

### Non-Functional Requirements (NFRs)
- Latency: <100ms for redirect, <200ms for shorten
- Availability: 99.99%
- Support 100M DAU with 1M shortened URLs/day
- Support 100K QPS for redirects at peak
- URL slug length: 6-8 characters
- Support 1 billion shortened URLs
- Read-heavy (100:1 redirect-to-shorten ratio)

### Out of Scope
- API authentication and authorization
- URL validation and spam detection
- Advanced analytics (geographic distribution, device type)
- URL preview before redirect
- QR code generation

---

## 2. Back-of-the-Envelope Estimation

### Scale
- **DAU (Daily Active Users)**: 100M
- **Shortened URLs created per day**: 1M
- **QPS for shorten**: 1M / 86400s = **~12 QPS avg, 50 QPS peak**
- **QPS for redirect**: Assume 100:1 read-to-write = **~5000 QPS peak**
- **Total QPS**: ~5000 QPS (redirect-heavy)
- **5-year total URLs**: 1M × 365 × 5 = **1.825 billion URLs**

### Storage
- **Per short URL entry**: ~500 bytes
  - Short code: 8 bytes
  - Original URL: 200 bytes (average)
  - Metadata: 50 bytes
  - Stats: 50 bytes
- **Total database storage**: 1.825B × 500 bytes = **~912.5GB**
- **With replication (3x)**: ~2.7TB

### Bandwidth
- **Write**: 50 QPS × 200 bytes = **10KB/s**
- **Read**: 5000 QPS × 50 bytes = **250KB/s**
- **Total**: ~260KB/s (minimal)

### Cache
- **Hot URLs** (80/20 rule): Top 20% of URLs get 80% traffic
- **Cache size**: 1.825B × 20% × 500 bytes = **182.5GB**
- **Practical cache**: Top 100M URLs × 500 bytes = **50GB** (80% traffic)
- **Cache hit ratio target**: 85-90%

---

## 3. API Design

### REST Endpoints

#### POST /shorten (Create Short URL)
```
Request:
{
  "original_url": "https://example.com/very/long/path/article?id=123&utm_source=twitter",
  "custom_alias": "myurl",  // optional
  "expiration_days": 365,   // optional, default: never
  "tags": ["news", "tech"]   // optional
}

Response:
{
  "status": "success",
  "short_code": "abc123",
  "short_url": "https://short.io/abc123",
  "original_url": "https://example.com/very/long/path/...",
  "expires_at": "2027-03-17T10:30:15Z",
  "created_at": "2026-03-17T10:30:15Z",
  "qr_code": "https://api.short.io/qr/abc123"
}

Status: 201 Created
Status: 409 Conflict (custom alias already exists)
```

#### GET /:short_code (Redirect)
```
Request:
  GET /abc123

Response:
  HTTP 301 Moved Permanently
  Location: https://example.com/very/long/path/article?id=123&utm_source=twitter

Status: 301 (permanent), 302 (temporary), or 307
Status: 404 Not Found (if expired/deleted)
```

#### GET /api/analytics/:short_code (Get Analytics)
```
Request:
  GET /api/analytics/abc123?period=7days
  Authorization: Bearer {user_token}

Response:
{
  "status": "success",
  "short_code": "abc123",
  "original_url": "...",
  "total_clicks": 15234,
  "unique_visitors": 10321,
  "created_at": "2026-03-17T10:30:15Z",
  "clicks_by_day": [
    {
      "date": "2026-03-17",
      "clicks": 2000,
      "unique": 1500
    }
  ],
  "top_referrers": [
    {"referrer": "twitter.com", "clicks": 5000},
    {"referrer": "facebook.com", "clicks": 3000}
  ]
}
```

#### DELETE /:short_code (Delete Short URL)
```
Request:
  DELETE /abc123
  Authorization: Bearer {user_token}

Response:
{
  "status": "success",
  "message": "Short URL deleted"
}

Status: 204 No Content
```

---

## 4. Data Model / Schema Design

### Database Choice: **PostgreSQL + Redis + Cassandra**
- **PostgreSQL**: Master data (frequently updated)
- **Redis**: Redirect cache (hot paths)
- **Cassandra**: Append-only analytics log (time-series)

### Schema

#### PostgreSQL: Shortened URLs Table
```sql
CREATE TABLE shortened_urls (
  id BIGSERIAL PRIMARY KEY,
  short_code VARCHAR(8) UNIQUE NOT NULL,
  original_url TEXT NOT NULL,
  user_id UUID REFERENCES users(id) ON DELETE SET NULL,
  created_at TIMESTAMP NOT NULL DEFAULT now(),
  expires_at TIMESTAMP,
  is_active BOOLEAN DEFAULT TRUE,
  click_count BIGINT DEFAULT 0,
  unique_visitors BIGINT DEFAULT 0,
  tags VARCHAR(100),  -- comma-separated
  custom_alias BOOLEAN DEFAULT FALSE,
  ip_address INET,
  user_agent VARCHAR(500),
  CONSTRAINT expires_future CHECK (expires_at > created_at OR expires_at IS NULL)
);

CREATE INDEX idx_short_code ON shortened_urls(short_code);
CREATE INDEX idx_user_created ON shortened_urls(user_id, created_at DESC);
CREATE INDEX idx_expires_at ON shortened_urls(expires_at) WHERE is_active = TRUE;
```

#### PostgreSQL: Original URL Mapping (Dedup)
```sql
CREATE TABLE url_mappings (
  id BIGSERIAL PRIMARY KEY,
  url_hash BIGINT UNIQUE NOT NULL,  -- murmurhash(original_url)
  original_url TEXT NOT NULL,
  normalized_url TEXT,  -- lowercase, no fragment
  created_at TIMESTAMP DEFAULT now()
);

CREATE INDEX idx_url_hash ON url_mappings(url_hash);
-- Dedup check: SELECT * FROM url_mappings WHERE url_hash = ?
```

#### Cassandra: Click Events (Time-Series)
```cql
CREATE TABLE click_events (
  short_code VARCHAR,
  event_date DATE,
  event_time TIMESTAMP,
  referrer VARCHAR,
  country VARCHAR,
  device_type VARCHAR,
  browser VARCHAR,
  ip_hash VARCHAR,
  user_id UUID,
  PRIMARY KEY ((short_code, event_date), event_time)
) WITH CLUSTERING ORDER BY (event_time DESC);

-- Partition by (short_code, date) for efficient queries
-- Retention: 1 year (TTL: 31536000 seconds)
CREATE INDEX idx_short_code ON click_events(short_code);
```

### Redis Data Structure
```
KEY: url:{short_code}
VALUE: {
  "original_url": "https://example.com/...",
  "expires_at": "2027-03-17T10:30:15Z",
  "is_active": true
}
TTL: 24 hours (refresh on hit)

KEY: stats:{short_code}:day:{YYYY-MM-DD}
VALUE: {
  "clicks": 1000,
  "unique_visitors": 750,
  "top_referrers": {"twitter.com": 300, "facebook.com": 200}
}
TTL: 7 days

KEY: visitor:{short_code}:{user_hash}
VALUE: 1 (set membership, HyperLogLog)
TTL: 24 hours (for unique visitor counting)
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌──────────────────┐
│  Client Browser  │
└────────┬─────────┘
         │
         │ GET /abc123
         │ (HTTP 301 redirect)
    ┌────▼────────────────┐
    │ Global CDN / Edge    │
    │ (CloudFlare, Akamai) │
    └────┬─────────────────┘
         │ (Cache miss)
         │
    ┌────▼─────────────┐
    │ Load Balancer    │
    │ (Geographic)     │
    └────┬─────────────┘
         │
    ┌────┴────┬──────────┬──────────┐
    │          │          │          │
┌───▼──┐  ┌───▼──┐  ┌───▼──┐  ┌───▼──┐
│Server│  │Server│  │Server│  │Server│
│ (1)  │  │ (2)  │  │ (3)  │  │ (N)  │
└───┬──┘  └───┬──┘  └───┬──┘  └───┬──┘
    │         │         │        │
    └─────────┼─────────┼────────┘
              │         │
          ┌───▼─────────▼───┐
          │  Redis Cluster  │
          │  (Redirect cache)
          └───┬─────────────┘
              │
    ┌─────────┼──────────────┬──────────┐
    │         │              │          │
┌───▼──┐  ┌──▼───┐      ┌───▼──┐  ┌───▼────┐
│ PG   │  │Replica│     │Cassandra│ Message │
│Master│  │(read) │     │ (Events)│ Queue   │
└──────┘  └───────┘     └────────┘  └────────┘
                             │
                         ┌───▼──┐
                         │Batch │
                         │Job   │
                         └──────┘
```

### Component Table

| Component | Purpose | Technology | Scaling |
|-----------|---------|-----------|---------|
| Edge/CDN | Cache redirects globally | CloudFlare / Akamai | 200+ PoPs |
| Load Balancer | Route requests by geo | Nginx / HAProxy + GeoDNS | Geographic distribution |
| Web Servers | Handle shorten + redirect | Go / Rust | 5000 QPS per server |
| Redis Cache | Cache redirect data | Redis Cluster | 8 shards, 16 instances |
| PostgreSQL | Store URL mappings | PostgreSQL 14+ | 1 master + 2 read replicas |
| Cassandra | Append-only event log | Cassandra 4.0 | Distributed, 6 nodes |
| Message Queue | Async click logging | Kafka / SQS | Decouple writes |
| Batch Jobs | Analytics aggregation | Spark / Airflow | Daily run |

### Core Workflow

```mermaid
sequenceDiagram
    participant User
    participant CDN as Edge/CDN
    participant LB as Load Balancer
    participant Server
    participant Redis as Redis Cache
    participant PG as PostgreSQL
    participant Kafka
    participant Cassandra

    User->>CDN: GET /abc123
    activate CDN
    alt Cache Hit
        CDN-->>User: HTTP 301 (original URL)
    else Cache Miss
        deactivate CDN
        CDN->>LB: Route to server
        activate LB
        LB->>Server: Request forwarded
        deactivate LB

        activate Server
        Server->>Redis: GET url:abc123
        activate Redis
        alt Redis Hit
            Redis-->>Server: Original URL
        else Redis Miss
            Redis-->>Server: nil
            Server->>PG: SELECT * FROM shortened_urls WHERE short_code = ?
            activate PG
            PG-->>Server: Row + original_url
            deactivate PG
            Server->>Redis: SET url:abc123 (TTL 24h)
            activate Redis
            Redis-->>Server: OK
            deactivate Redis
        end
        deactivate Redis

        Server-->>User: HTTP 301 + Location header
        deactivate Server

        CDN->>CDN: Cache redirect (TTL 24h)
    end

    Note over User,Cassandra: Log click event (async)
    Server->>Kafka: Publish click event
    activate Kafka
    Kafka-->>Server: Acknowledged
    deactivate Kafka

    Kafka->>Cassandra: Batch insert clicks (every 5 seconds)
    activate Cassandra
    Cassandra-->>Kafka: OK
    deactivate Cassandra

    Note over Server,Cassandra: Async: increment counters
    Server->>Redis: INCR stats:abc123:day:2026-03-17
    activate Redis
    Redis-->>Server: New count
    deactivate Redis

    Note over Server,PG: Batch: update click_count (hourly)
    Kafka->>PG: Sync click totals from Cassandra
```

### Step-by-Step Workflow

**Create Short URL**:
1. User submits original URL
2. Check for custom alias; if provided, verify uniqueness
3. Generate random 6-8 char short code (or use custom)
4. Check URL deduplication: hash original URL, query url_mappings
5. If duplicate, reuse existing entry; else insert new mapping
6. Store short_code → original_url in PostgreSQL
7. Populate Redis cache
8. Return short URL (https://short.io/abc123)

**Redirect (Read-Heavy)**:
1. CDN checks cache first (hit rate ~85-90%)
2. If miss, route to nearest server
3. Server checks Redis (hit rate ~90%)
4. If Redis miss, query PostgreSQL
5. Check if URL expired; if yes, return 404
6. Return HTTP 301 redirect with original URL
7. Asynchronously log click to Kafka
8. CDN caches response for 24 hours

**Analytics (Async)**:
1. Click events batched in Kafka (retention: 1 hour)
2. Kafka producer sends to Cassandra every 5 seconds
3. Cassandra partitions by (short_code, date)
4. Batch job aggregates hourly: update click_count in PostgreSQL
5. API queries Cassandra for detailed analytics

---

## 6. Deep Dive

### Component 1: Short Code Generation & Collision Handling

**Challenge**: Generate unique, collision-free codes for 1B+ URLs

**Approach: Distributed Sequence + Base62 Encoding**
```
ID Assignment:
  ├─ Sequence DB: Central ID generator (Zookeeper + custom service)
  ├─ Each server gets range: [1M-2M], [2M-3M], etc.
  ├─ Local counter increments for O(1) generation
  └─ No collisions (monotonic ordering)

Encoding:
  1. Get next ID: id = 1000000
  2. Base62 encode: (0-9, a-z, A-Z) = 62^8 ≈ 218 trillion
  3. Result: "f42fr8" (6 characters)
  4. Store in PostgreSQL with uniqueness index

Collision handling:
  - Index ensures uniqueness
  - Collision probability: ~0 (sequential ID)
  - If someone guesses: random salt + hash
```

**Trade-offs**:

| Aspect | Distributed Sequence | Random UUID |
|--------|------------------|-----------|
| **Collision Risk** | 0% | 0.0001% per 1B |
| **Sequential Pattern** | Detectable (2,3,4,5...) | Random (unpredictable) |
| **Centralized Dependency** | ID server (SPOF) | None |
| **Code Length** | 6 chars (dense) | 8 chars (sparse) |
| **Recoverability** | Can rebuild from sequence | Can't predict |
| **Implementation** | Complex (distributed) | Simple (UUID + Base62) |

**Chosen: Distributed Sequence** for density and collision guarantee.

### Component 2: Redis Caching & Eviction Strategy

**Problem**: 1B URLs but cache only 50GB (100M URLs)

**Solution: LRU Eviction with Hit-Rate Optimization**
```
Configuration:
  maxmemory: 50GB
  maxmemory-policy: allkeys-lru  -- Evict LRU keys

Behavior:
  - New redirect hits Redis
  - If hit: key refreshed (moved to top of LRU)
  - If miss: load from PostgreSQL, cache in Redis
  - Evict least recently used key if at capacity
  - Expected eviction rate: ~5% per hour
  - Cache hit ratio: ~88% (measured)

TTL Strategy:
  - Set TTL = 24 hours (lazy expiration)
  - Redis auto-deletes expired keys
  - Refresh on every hit (moving to top of LRU)

Problem: Least-popular URLs evicted but still accessed
Solution: Bloom Filter for "popular" URLs
  - Track URLs with >100 clicks/day
  - Bloom filter keeps them in cache preferentially
  - Reduces eviction churn
```

**Trade-offs**:

| Aspect | LRU Eviction | TTL-only | Bloom Filter |
|--------|-------------|---------|-------------|
| **Memory Efficient** | Yes (bounded) | Yes | Yes |
| **Hit Ratio** | 88% | 75% (staleness) | 92% |
| **Complexity** | Simple | Simple | Medium |
| **Eviction Storms** | Possible (hot URLs) | None | Minimal |

### Component 3: Analytics & Click Attribution

**Problem**: 5000 QPS clicks, need sub-100ms redirect

**Solution: Async Logging + Cassandra Time-Series**
```
Synchronous Path (fast):
  1. Redirect returned immediately (~5ms)
  2. Click logged asynchronously to Kafka
  3. User perceives no delay

Asynchronous Pipeline:
  1. Application logs click event:
     {short_code, timestamp, referrer, ip, user_agent}
  2. Kafka producer batches (1000 msgs/batch or 5s timeout)
  3. Kafka broker persists (replication factor 3)
  4. Consumer reads and batch-inserts to Cassandra
  5. Cassandra stores with TTL = 1 year

Cassandra Partitioning:
  - Partition key: (short_code, event_date)
  - Clustering key: event_time DESC
  - Per-day partition ~50MB (for popular URLs)
  - Query example: "Get clicks for abc123 on 2026-03-17"
  - Response time: <100ms

Analytics Aggregation:
  - Batch job queries Cassandra hourly
  - Aggregates: total clicks, unique visitors (HyperLogLog)
  - Updates click_count in PostgreSQL
  - Invalidates Redis cache entry
```

**Trade-offs**:

| Aspect | Async Cassandra | Sync PostgreSQL | Real-time Stream |
|--------|--------------|-----------------|---------|
| **Latency** | <5ms (unblocked) | 50-100ms (extra DB call) | <50ms |
| **Accuracy** | 1-2 min delay | Immediate | Real-time |
| **Scalability** | 10K+ events/sec | ~500 events/sec | ~1K events/sec |
| **Cost** | Low (Cassandra cheap) | High (DB writes) | Medium (streaming infra) |
| **Complexity** | Medium | Low | High |

---

## 7. Scalability & Performance

### Scaling Per Layer

#### Web Servers (Stateless)
- **Current capacity**: 5000 QPS = ~20 servers at 250 QPS each
- **CPU utilization**: ~50% per server
- **Scaling**: Add servers when CPU > 70%
- **Auto-scaling**: 3-minute scale-up, 15-minute scale-down

#### Redis Cluster
- **Single instance bottleneck**: ~10K QPS (read-heavy)
- **Sharding strategy**: 8 shards (hash(short_code) % 8)
- **Capacity**: 8 × 10K = 80K QPS (headroom for spikes)
- **Replication**: 1 master + 1 slave per shard = 16 instances
- **Memory per shard**: 6GB (48GB total)

#### PostgreSQL
- **Write load**: 50 QPS (new URLs) + hourly batch (100 QPS) = manageable
- **Read load**: Analytics queries (low volume)
- **Scaling**: 1 master + 2 read replicas
- **Connection pool**: 500 connections across servers
- **Max capacity**: ~5K QPS write

#### Cassandra
- **Write load**: 5000 clicks/sec (after batching: ~100 batches/sec)
- **Cluster size**: 6 nodes (replication factor 3)
- **Throughput**: 50K writes/sec (plenty of headroom)
- **Storage**: ~500GB/year (10^9 clicks × 500 bytes)

#### Edge CDN
- **Cache hit ratio**: 85-90%
- **Reduces origin load**: 8-9x
- **Latency**: 50ms → 5ms globally
- **Bandwidth**: ~10 Gbps at peak (distributed across PoPs)

### Optimization Techniques

1. **Consistent Hashing for Short Codes**: Same code always routes to same server
   - Reduces cache misses from server restarts
   - Enables local caching per server

2. **Bloom Filter for Non-Existent URLs**: Quick negative lookup
   - 1% false positive rate
   - Saves 50ms DB query for invalid codes
   - Memory: ~10MB per server

3. **Batch Click Updates**: Instead of 1 write per click
   - Aggregate in Redis (incr stats)
   - Flush to PostgreSQL hourly (1 write per URL)
   - Reduction: 5000 QPS → 1 QPS

4. **HTTP/2 Server Push**: Preload common resources
   - Push QR code image with redirect response
   - Saves 100ms client round-trip

5. **Geohashing for Analytics**: Identify click geographic origin
   - MaxMind GeoIP2 lookup (local cache)
   - Minimal latency (< 1ms)
   - Enable regional insights

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Cause | Detection | Recovery | Impact |
|----------|-------|-----------|----------|--------|
| **Redis Shard Down** | Hardware failure | Sentinel heartbeat (1s) | Failover to slave | Latency +100ms; 10-15% requests slower |
| **PostgreSQL Replica Lag** | High write volume | Replication monitor | Query master for analytics | Stale data <1 second |
| **Cassandra Node Down** | Hardware failure | Gossip timeout (3s) | Rebalance (10 minutes) | No user impact (RF=3) |
| **Kafka Broker Fails** | Network/disk | ZooKeeper detection | Partition rebalance | Clicks delayed 1-2 minutes |
| **Web Server Crash** | OOM / seg fault | LB health check | Remove from pool, restart | 1-2K QPS rerouted to others |
| **Cassandra Disk Full** | Log bloat | Monitoring | Archive + compress old data | Write rate drops if >90% |

### Durability & Availability

**Durability**:
- PostgreSQL: WAL + PITR (30 days)
- Cassandra: Commit log (disk-based)
- S3 backups: Daily snapshots, 1-year retention
- RTO: <5 minutes
- RPO: <1 minute

**Availability**:
- SLA: 99.99% (52 minutes downtime/year)
- Multi-region active-active (US-EAST, US-WEST)
- Automatic failover via GeoDNS
- Master-slave replication for all stores

**Redundancy**:
```
Redis: 8 shards × 2 replicas = 16 instances
  - Failure of 1 replica: no impact (slave takeover)
  - Failure of 1 master: <30 seconds to failover

PostgreSQL: 1 master + 2 replicas
  - Master failure: promote replica in 30 seconds
  - Replica failure: no impact (still 1 backup)

Cassandra: 6 nodes, RF=3
  - 1 node failure: 100% availability
  - 2 node failures: 2/3 data available
  - 3 node failures: potential data loss
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Alert | Tool |
|--------|--------|-------|------|
| **Redirect Latency (p99)** | <100ms | >150ms | DataDog |
| **Cache Hit Ratio** | >85% | <70% | Prometheus |
| **Shorten Latency (p99)** | <200ms | >400ms | DataDog |
| **Redis Memory Usage** | 40GB | >45GB | Prometheus |
| **PostgreSQL Replication Lag** | <1s | >5s | CloudWatch |
| **Cassandra Write Latency (p99)** | <10ms | >20ms | DataDog |
| **Error Rate (5xx)** | <0.01% | >0.1% | DataDog |
| **URL Shortening QPS** | ~50 | Alert if >200 | Grafana |

### Logging & Tracing

**Application Logs** (structured JSON):
```json
{
  "timestamp": "2026-03-17T10:30:15.123Z",
  "level": "INFO",
  "event": "redirect",
  "short_code": "abc123",
  "original_url": "https://example.com/...",
  "cache_hit": true,
  "latency_ms": 8,
  "status_code": 301,
  "referrer": "twitter.com",
  "country": "US",
  "trace_id": "abc123def456"
}
```

**Distributed Tracing** (Jaeger):
```
Trace: redirect_request
├─ CDN lookup (1ms hit) OR
├─ LB routing (1ms)
├─ Redis lookup (3ms)
├─ PG query (0ms if cache hit, 50ms if miss)
├─ Kafka publish (1ms async)
└─ Response serialization (2ms)
Total: 7ms (cache hit) or 56ms (cache miss)
```

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Pros | Cons | Alternative |
|----------|--------|------|------|-------------|
| **Code Generation** | Distributed Sequence | Zero collisions, dense | Centralized dependency | UUID (simple, sparse codes) |
| **Redirect Cache** | Redis LRU | High hit rate, fast | Eviction storms possible | Memcached (simpler, no persistence) |
| **Click Storage** | Cassandra | Distributed, scalable | Operational overhead | MongoDB (easier, slower) |
| **Analytics** | Async + batch | Fast redirects, scalable | 1-2 minute delay | Sync writes (immediate, bottleneck) |
| **Multi-region** | Active-active | Low latency, resilient | Complexity, consistency | Active-passive (simple, higher latency) |
| **Click Attribution** | IP + referrer | Deterministic | Privacy concerns | Cookies (user control) |

---

## 11. Summary

This URL Shortener design handles 5000 QPS redirects with <100ms latency using a distributed sequence ID generator for collision-free short codes, Redis caching for 85%+ hit ratio, and PostgreSQL for durable metadata storage. Analytics use an asynchronous pipeline: Kafka queues click events, Cassandra stores time-series data, and batch jobs aggregate counts hourly, eliminating redirect-path latency. Multi-region active-active deployment with CDN edge caching reduces latency to <5ms for 85% of requests globally. The system optimizes for read-heavy traffic (100:1 redirect-to-shorten ratio) by keeping hot URLs in memory and using lazy consistency for analytics.

---

## 12. References

- [Google URL Shortener (goo.gl) Architecture](https://web.archive.org/web/20190101000000*/goo.gl)
- [Bitly's Engineering Blog - Scaling Real-Time Systems](https://blog.bitly.com/)
- [Design of a Real URL Shortener (Grokking System Design)](https://www.designgurus.io/)
- [Cassandra Documentation - Time-Series Data](https://cassandra.apache.org/doc/latest/cassandra/data_modeling/index.html)
- [Redis as a Cache - Eviction Policies](https://redis.io/topics/lru-cache)
- [Distributed ID Generation at Scale](https://www.youtube.com/watch?v=xZxcNQqN4Mc) (Twitter Snowflake)
