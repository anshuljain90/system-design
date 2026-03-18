# System Design: Pastebin (Text Sharing Service)

## 1. Requirements Clarification

### Functional Requirements (FRs)
- Users can create text pastes with optional titles and descriptions
- Generate short, unique URLs for each paste
- Retrieve paste content by URL
- Set expiration time (5 min, 1 hour, 1 day, 1 week, never)
- Support password-protected pastes
- Support syntax highlighting (for code)
- Ability to list user's own pastes (if logged in)
- Delete paste functionality (by owner)

### Non-Functional Requirements (NFRs)
- Latency: <200ms for read, <500ms for write
- Availability: 99.9%
- Support 1M DAU with 10M paste creations/day
- Each paste: avg 10KB, max 1MB
- URL slug length: 6-8 characters
- Data durability: 100% (no data loss)
- Support 100K concurrent users

### Out of Scope
- Advanced syntax highlighting engines
- Paste analytics/trending
- Social features (comments, likes)
- Real-time collaboration
- API rate limiting (handled separately)

---

## 2. Back-of-the-Envelope Estimation

### Scale
- **DAU (Daily Active Users)**: 1M
- **Pastes created per day**: 10M
- **QPS for write**: 10M / 86400s = **~115 QPS avg, 500 QPS peak**
- **QPS for read**: Assume 3:1 read-to-write ratio = **~1500 QPS peak**
- **Total QPS**: ~2000 QPS peak

### Storage
- **Paste size distribution**:
  - Avg: 10KB
  - 95th percentile: 100KB
  - Max: 1MB
- **Total storage per day**: 10M × 10KB = **100GB/day**
- **Annual storage**: 100GB × 365 = **36.5TB**
- **5-year retention**: 182.5TB (account for duplication, replication)
- **Database layer** (metadata only): 10M × 500 bytes = **5GB/day metadata**

### Bandwidth
- **Write**: 500 QPS × 10KB = **5MB/s**
- **Read**: 1500 QPS × 10KB = **15MB/s**
- **Total**: ~20MB/s peak

### Cache
- **Read-heavy pattern**: Cache top 20% accessed pastes
- **Cache size**: 10M pastes × 10% (hot set) = 1M × 10KB = **10GB**
- **Expected hit ratio**: 70-80%

---

## 3. API Design

### REST Endpoints

#### POST /pastes (Create Paste)
```
Request:
{
  "content": "print('hello world')",
  "title": "Hello World Script",
  "syntax": "python",
  "expiration": "1week",  // or "5min", "1hour", "1day", "never"
  "password": "optional_password",
  "is_private": false
}

Response:
{
  "status": "success",
  "paste_id": "abc123",
  "url": "https://pastebin.example.com/abc123",
  "expires_at": "2026-03-24T10:30:15Z",
  "created_at": "2026-03-17T10:30:15Z"
}

Status: 201 Created
```

#### GET /pastes/:paste_id (Retrieve Paste)
```
Request:
  GET /pastes/abc123?password=optional_password

Response:
{
  "status": "success",
  "paste_id": "abc123",
  "content": "print('hello world')",
  "title": "Hello World Script",
  "syntax": "python",
  "created_at": "2026-03-17T10:30:15Z",
  "expires_at": "2026-03-24T10:30:15Z",
  "views": 156
}

Status: 200 OK
Status: 404 Not Found (if expired/deleted)
Status: 403 Forbidden (if password protected & wrong password)
```

#### DELETE /pastes/:paste_id (Delete Paste)
```
Request:
  DELETE /pastes/abc123
  Authorization: Bearer {user_token}

Response:
{
  "status": "success",
  "message": "Paste deleted"
}

Status: 204 No Content
```

#### GET /user/pastes (List User Pastes)
```
Request:
  GET /user/pastes?page=1&limit=20
  Authorization: Bearer {user_token}

Response:
{
  "status": "success",
  "pastes": [
    {
      "paste_id": "abc123",
      "title": "Hello World",
      "created_at": "2026-03-17T10:30:15Z",
      "views": 156
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 500
  }
}
```

---

## 4. Data Model / Schema Design

### Database Choice: **PostgreSQL + S3**
- **PostgreSQL**: Metadata (small, frequently accessed)
- **S3**: Content storage (large, less frequently accessed)
- **Redis**: Cache hot pastes for fast retrieval

### Schema

#### PostgreSQL: Pastes Table
```sql
CREATE TABLE pastes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  slug VARCHAR(8) UNIQUE NOT NULL,  -- short URL identifier
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  title VARCHAR(255),
  content_hash BIGINT NOT NULL,  -- deduplication
  content_size BIGINT NOT NULL,
  syntax_language VARCHAR(50),  -- python, javascript, sql, etc.
  is_private BOOLEAN DEFAULT FALSE,
  password_hash VARCHAR(255),  -- bcrypt hash
  created_at TIMESTAMP NOT NULL DEFAULT now(),
  updated_at TIMESTAMP NOT NULL DEFAULT now(),
  expires_at TIMESTAMP,  -- NULL if never expires
  view_count BIGINT DEFAULT 0,
  s3_path VARCHAR(255) NOT NULL,  -- s3://bucket/2026/03/17/abc123
  status VARCHAR(20) DEFAULT 'active',  -- active, expired, deleted
  CONSTRAINT expires_future CHECK (expires_at > created_at OR expires_at IS NULL)
);

CREATE INDEX idx_slug ON pastes(slug);
CREATE INDEX idx_user_created ON pastes(user_id, created_at DESC);
CREATE INDEX idx_expires_at ON pastes(expires_at) WHERE status = 'active';
CREATE INDEX idx_content_hash ON pastes(content_hash);  -- deduplication
```

#### PostgreSQL: Users Table
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  username VARCHAR(50) UNIQUE NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  created_at TIMESTAMP NOT NULL DEFAULT now(),
  updated_at TIMESTAMP NOT NULL DEFAULT now()
);

CREATE INDEX idx_email ON users(email);
```

#### PostgreSQL: View Logs Table (Time-series)
```sql
CREATE TABLE paste_views (
  id BIGSERIAL PRIMARY KEY,
  paste_id UUID REFERENCES pastes(id),
  viewed_at TIMESTAMP DEFAULT now(),
  ip_address INET,
  country VARCHAR(50)
);

CREATE INDEX idx_paste_time ON paste_views(paste_id, viewed_at DESC);
-- Retention: 90 days (partition by month)
```

### Object Storage: S3 Bucket Structure
```
s3://pastebin-bucket/
  ├── 2026/03/17/
  │   ├── abc123.txt        (10KB)
  │   ├── def456.py         (50KB)
  │   └── ghi789.sql        (100KB)
  ├── 2026/03/18/
  └── ...

Versioning: Enabled
Encryption: SSE-S3
Lifecycle: Delete after 1 year (post-expiration cleanup)
Replication: Cross-region (us-east-1 to us-west-2)
```

### Redis Cache Structure
```
KEY: paste:{slug}
VALUE: {
  "content": "...",
  "title": "...",
  "syntax": "python",
  "created_at": "2026-03-17T10:30:15Z",
  "expires_at": "2026-03-24T10:30:15Z",
  "is_protected": true
}
TTL: min(time_until_expiration, 24 hours)

KEY: paste:slug:{user_id}:1
VALUE: ["abc123", "def456", "ghi789"]  -- user's paste IDs
TTL: 1 hour
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌──────────────────┐
│  User Browser    │
└────────┬─────────┘
         │
    ┌────▼────────┐
    │Load Balancer│
    │ (Nginx)     │
    └────┬────────┘
         │
    ┌────┴─────┬───────────┬──────────┐
    │           │           │          │
┌───▼───┐  ┌───▼───┐  ┌───▼───┐  ┌───▼───┐
│Server │  │Server │  │Server │  │Server │
│  (1)  │  │  (2)  │  │  (3)  │  │  (N)  │
└───┬───┘  └───┬───┘  └───┬───┘  └───┬───┘
    │          │           │         │
    └──────────┬───────────┴─────────┘
               │
       ┌───────▼───────┐
       │  Redis Cache  │
       │  (Hot Pastes) │
       └───────┬───────┘
               │
       ┌───────┼──────────────┬──────────┐
       │       │              │          │
   ┌───▼──┐ ┌──▼───┐   ┌─────▼──┐  ┌───▼────┐
   │PG DB │ │Replica│   │S3 Store│  │Message │
   │Master│ │(read) │   │(Content)   │Queue   │
   └──────┘ └───────┘   └────────┘  └────────┘
                                        │
                                    ┌───▼──┐
                                    │Batch │
                                    │Jobs  │
                                    └──────┘
```

### Component Table

| Component | Purpose | Technology | Scaling |
|-----------|---------|-----------|---------|
| Load Balancer | Distribute requests | Nginx / HAProxy | Layer 7 routing |
| Web Servers | Handle API requests | Node.js / Go | Stateless, horizontal scale |
| Redis Cache | Cache hot pastes | Redis Cluster | Sharding by slug hash |
| PostgreSQL | Store metadata | PostgreSQL 14+ | 1 master + 2 read replicas |
| S3 Storage | Store paste content | AWS S3 | Multi-region replication |
| Message Queue | Async tasks | SQS / Kafka | Decouple operations |
| Batch Jobs | Cleanup expired pastes | Lambda / Airflow | Daily execution |

### Core Workflow

```mermaid
sequenceDiagram
    participant User
    participant LB as Load Balancer
    participant Server
    participant Redis as Redis Cache
    participant PG as PostgreSQL
    participant S3
    participant Queue as Message Queue

    User->>LB: POST /pastes (create)
    activate LB
    LB->>Server: Route to server
    deactivate LB

    activate Server
    Server->>PG: Check slug uniqueness
    activate PG
    alt Slug exists
        PG-->>Server: Error 409
    else Slug available
        PG-->>Server: OK
    end
    deactivate PG

    Server->>S3: Upload content (async)
    activate S3
    S3-->>Server: S3_PATH returned
    deactivate S3

    Server->>PG: INSERT paste metadata
    activate PG
    PG-->>Server: Row inserted, success
    deactivate PG

    Server->>Redis: SET cache with TTL
    activate Redis
    Redis-->>Server: OK
    deactivate Redis

    Server->>Queue: Enqueue analytics event
    activate Queue
    Queue-->>Server: Acknowledged
    deactivate Queue

    Server-->>User: 201 Created (URL + slug)
    deactivate Server

    Note over User,Server: User reads paste (GET /pastes/:slug)
    User->>Server: GET /pastes/abc123
    activate Server

    Server->>Redis: GET paste:abc123
    activate Redis
    alt Cache Hit
        Redis-->>Server: Return content
    else Cache Miss
        Redis-->>Server: nil
        Server->>PG: SELECT * FROM pastes WHERE slug = ?
        activate PG
        PG-->>Server: Metadata row
        deactivate PG

        alt Password protected
            Server-->>User: 403 Forbidden (need password)
        else Not protected
            Server->>S3: GET object from S3_PATH
            activate S3
            S3-->>Server: Content blob
            deactivate S3

            Server->>Redis: SET cache with TTL
            Redis-->>Server: OK
            deactivate Redis
        end
    end
    deactivate Redis

    Server->>Queue: Increment view count (async)
    activate Queue
    Queue-->>Server: Acknowledged
    deactivate Queue

    Server-->>User: 200 OK + content
    deactivate Server
```

### Step-by-Step Workflow

**Create Paste**:
1. User submits content, title, syntax, expiration
2. Server generates unique 6-8 char slug (collision-free via retry)
3. Content uploaded to S3 with metadata (hash for deduplication)
4. Paste metadata stored in PostgreSQL
5. Cache entry created in Redis with TTL = min(expiration_time, 24h)
6. View count event enqueued to message queue
7. Return short URL to user (e.g., https://pastebin.com/abc123)

**Read Paste**:
1. User requests paste via slug
2. Check Redis cache first (~5ms if hit)
3. If miss, query PostgreSQL for metadata
4. Check if password-protected; if yes, validate
5. Retrieve content from S3 if not cached
6. Populate cache for next request
7. Asynchronously increment view counter
8. Return content with syntax highlighting applied client-side

**Cleanup**:
1. Daily batch job queries PostgreSQL for expired pastes
2. Move to "deleted" status or hard delete
3. S3 lifecycle policy automatically deletes objects after 1 year
4. Archive old paste_views table (90-day rolling window)

---

## 6. Deep Dive

### Component 1: Slug Generation & Deduplication

**Challenge**: Generate unique, collision-free slugs for 10M pastes/day

**Approach 1: Distributed UUID + Base62 encoding** (Chosen)
```
UUID: 128 bits
Base62 encode: (0-9, a-z, A-Z) = 62^6 ≈ 56 trillion combinations
Slug length: 6-8 chars (practically collision-free)

Process:
1. Generate random 48-bit number
2. Encode to Base62 → 8-character slug
3. Try INSERT into database
4. If unique constraint fails: retry with next number (1% collision rate)
5. Expected retries: 1.01 attempts

Cost: ~1 DB query per paste (optimistic), 1.01 queries average
```

**Approach 2: Snowflake-like ID**
```
Alternative: 64-bit ID (timestamp + worker_id + sequence)
- Timestamp: 42 bits (69 years)
- Worker ID: 10 bits (1024 workers)
- Sequence: 12 bits (4096 per ms)
- Base62 encode → 8-char slug
- Zero DB queries needed for uniqueness check

Trade-off: Slugs less randomized (sequential pattern detectable)
```

**Trade-offs**:

| Aspect | UUID + Base62 | Snowflake ID |
|--------|---------------|-------------|
| **Collision Risk** | 1% per 10M pastes | 0% |
| **Slug Randomness** | High (unpredictable) | Medium (sequential) |
| **Database Queries** | 1 per paste | 0 |
| **Scalability** | Limited by DB throughput | Scales to any QPS |
| **Distributed Coordination** | None needed | Requires ID server |

**Chosen: UUID + Base62** due to simplicity and sufficient collision safety.

### Component 2: Content Deduplication via Hashing

**Problem**: Users paste identical content (e.g., common scripts)

**Solution: Content-Addressable Storage (CAS)**
```
1. Compute SHA256(content) when uploading
2. Query: SELECT * FROM pastes WHERE content_hash = ?
3. If found:
   - Reuse existing S3 object path
   - Store new paste metadata pointing to same S3 location
   - Save storage: 1 S3 object per unique content
4. If not found:
   - Upload to S3 with key = content_hash
   - Create paste entry with content_hash reference

Example:
Paste A: "SELECT * FROM users" → hash_A → s3://bucket/hash_A
Paste B: Same content → hash_A → s3://bucket/hash_A (reused)

Storage saved: ~5-10% (estimate: 1-2 TB/year)
```

**Trade-offs**:

| Aspect | With Dedup | Without Dedup |
|--------|-----------|--------------|
| **Storage** | 36.5TB × 0.95 | 36.5TB |
| **DB Queries** | +1 SELECT per write | Baseline |
| **Complexity** | Medium (hash tracking) | Simple |
| **Retrieval Speed** | Identical (S3 path same) | N/A |
| **Cost Savings** | ~$500K/year at AWS rates | - |

### Component 3: Cache Invalidation & Expiration

**Problem**: Pastes expire at different times; need efficient cleanup

**Solution: Lazy Deletion + Background Cleanup**
```
Lazy Deletion (on read):
  1. Client requests paste
  2. Server checks: now() > expires_at?
  3. If yes: return 404, mark as "deleted"
  4. If no: return content

Background Cleanup (daily batch):
  1. Query: SELECT * FROM pastes WHERE status='active' AND expires_at < now()
  2. Batch update status='deleted' (logical delete)
  3. S3 lifecycle policy hard-deletes objects after 1 year
  4. Partitioned table: paste_views auto-drops after 90 days

Redis TTL:
  - SET cache with TTL = min(expires_at - now(), 86400)
  - Redis auto-deletes expired keys
  - No explicit invalidation needed
```

**Trade-offs**:

| Aspect | Lazy Delete | Eager Delete |
|--------|-----------|------------|
| **Performance** | Fast (no extra ops) | Slower (immediate deletion) |
| **Storage Wasted** | ~0.1% (quick cleanup) | None |
| **Complexity** | Simple (soft delete) | Complex (cascading deletes) |
| **Recovery** | Easy (undelete) | Irreversible |
| **Disk I/O** | Minimal | High (daily sweeps) |

---

## 7. Scalability & Performance

### Scaling Per Layer

#### Web Servers (Stateless)
- **Current**: 4 servers handling 2000 QPS
- **Queries per server**: 500 QPS
- **CPU utilization**: ~30% per server
- **Scaling**: Add servers when CPU > 70%
- **Auto-scaling policy**: target = 60% average CPU

#### Redis Cache
- **Single Redis bottleneck**: ~10K QPS (read-write mixed)
- **Solution**: Redis Sentinel for HA, sharding by slug
- **Slots**: 16384 (Redis Cluster standard)
- **Capacity**: 10K QPS per instance, 3 instances = 30K QPS

#### PostgreSQL Master
- **Write throughput**: 500 QPS (INSERT + UPDATE) = manageable
- **Read replicas**: 2 for analytics queries
- **Connection pool**: 100-200 per server
- **Scaling**: Vertical (more RAM/CPU) up to ~5K QPS

#### S3 Storage
- **Request rate**: 500 PUT + 1500 GET = 2000 req/s
- **AWS limits**: 5500 PUT/s, 5500 GET/s per prefix
- **Solution**: Partition by date (2026/03/17/) to distribute
- **Storage**: 36.5TB/year at ~$23/TB/year = ~$840K/year

### Optimization Techniques

1. **Connection Pooling**: PgBouncer reduces PostgreSQL connection overhead
   - Shared pool of 200 connections across 4 servers
   - Latency reduction: ~5ms per query

2. **Batch Writes**: Accumulate view count increments, flush hourly
   - Instead of 1 query per view, batch 10K updates
   - 100x reduction in write QPS to database

3. **Read Replicas**: Distribute analytics queries
   - Main DB: production writes
   - Replica 1: /user/pastes endpoint
   - Replica 2: Admin analytics

4. **Compression**: gzip content before S3 upload
   - Average compression ratio: 3:1 (text)
   - Storage: 36.5TB → 12TB, cost: $276K/year

5. **CDN for Reads**: CloudFront caches GET responses
   - Popular pastes cached globally
   - Latency: 50ms → 5ms
   - Reduces origin load 80%

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Cause | Detection | Recovery | Impact |
|----------|-------|-----------|----------|--------|
| **Redis Down** | Hardware failure | Connection timeout (1s) | Graceful fallback to DB | Latency spike 200ms; writes unaffected |
| **S3 Upload Fails** | Network error | 5xx response | Retry with exponential backoff (3x) | If all retries fail: queue to DLQ, manual recovery |
| **PostgreSQL Replica Lag** | High write volume | Replication lag > 5s | Skip replica, use master | Stale reads possible (eventual consistency) |
| **Database Master Down** | Corruption / failure | Health check timeout | Promote replica (30s failover) | Writes blocked 30s; reads continue on replica |
| **Web Server OOM** | Memory leak / spike | Monitoring alert | Restart service, health check removes from LB | 5 second recovery; auto-scaling adds servers |
| **Slug Collision** | UUID collision | INSERT fails (1% chance) | Retry generation | User perceives <1s delay |

### Durability & Availability

**Durability**:
- WAL (Write-Ahead Logging) in PostgreSQL
- S3 default: 99.999999999% durability (11 nines)
- Cross-region replication for disaster recovery
- RTO: <5 minutes
- RPO: <1 minute

**Availability**:
- SLA: 99.9% (8.76 hours downtime/year)
- Multi-AZ deployment (same region)
- Load balancer auto-routes around failed servers
- Master-replica setup ensures read availability

**Backup Strategy**:
```
PostgreSQL:
  - Point-in-time recovery (PITR): 30-day retention
  - Daily snapshots to S3
  - Backup verification: weekly restore test

S3:
  - Object versioning enabled
  - Cross-region replication (us-east-1 → us-west-2)
  - Lifecycle: move to Glacier after 1 year
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Alert | Tool |
|--------|--------|-------|------|
| **API Latency (p99)** | <500ms | >800ms | DataDog |
| **Cache Hit Ratio** | >75% | <60% | Prometheus |
| **S3 Request Latency** | <100ms | >200ms | CloudWatch |
| **Database Replication Lag** | <1s | >5s | CloudWatch |
| **Error Rate (5xx)** | <0.1% | >0.5% | DataDog |
| **Disk Usage (S3)** | Trending | Forecast >50TB/year | Cloudwatch |
| **Paste Expiration Rate** | ~1-2% daily | Alert if >10% | Custom metric |

### Logging & Tracing

**Application Logs**:
```json
{
  "timestamp": "2026-03-17T10:30:15Z",
  "level": "INFO",
  "event": "paste_created",
  "slug": "abc123",
  "content_size_bytes": 10240,
  "syntax": "python",
  "expires_in_days": 7,
  "s3_latency_ms": 45,
  "db_latency_ms": 15,
  "user_id": "user_hash",
  "trace_id": "trace123"
}
```

**Distributed Tracing** (Jaeger):
```
Trace: paste_create_request
├─ Load Balancer routing (1ms)
├─ Slug uniqueness check (5ms)
├─ S3 upload (45ms)
├─ PostgreSQL INSERT (15ms)
├─ Redis SET (2ms)
└─ Response serialization (3ms)
Total: ~71ms
```

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Pros | Cons | Alternative |
|----------|--------|------|------|-------------|
| **Content Storage** | S3 | Durable, scalable, cheap | Network latency (100ms) | Local SSD (fast, fails at scale) |
| **Metadata DB** | PostgreSQL | ACID, complex queries | Write bottleneck at high scale | DynamoDB (auto-scale, expensive) |
| **Cache Layer** | Redis | Sub-ms latency, simple | Operational overhead | Memcached (simpler, no persistence) |
| **Slug Generation** | UUID+Base62 | Simple, random | 1% collision rate | Snowflake ID (zero collisions, more complex) |
| **Deduplication** | Content hashing | Saves storage | Extra DB query | Inline dedup (slower) |
| **Expiration** | Lazy + batch cleanup | Low overhead | ~0.1% storage wasted | Eager delete (extra work) |
| **Multi-region** | Active-passive | Simple, cost-effective | 5min failover | Active-active (immediate, complex) |

---

## 11. Summary

This Pastebin design supports 10M pastes/day with 99.9% availability by storing metadata in PostgreSQL and content in S3, with Redis caching the hot 10% of pastes for sub-100ms reads. The system uses UUID-based slug generation for collision-free short URLs, content deduplication via SHA256 hashing to save 5-10% storage, and lazy deletion with background cleanup for efficient expiration handling. Multi-AZ deployment with read replicas and S3 cross-region replication provides durability and fault tolerance, while batch view count updates reduce database write load by 100x. The design prioritizes simplicity and cost-effectiveness over real-time perfection.

---

## 12. References

- [AWS S3 Best Practices for Performance](https://docs.aws.amazon.com/AmazonS3/latest/userguide/BestPractices.html)
- [PostgreSQL PITR and Backups](https://www.postgresql.org/docs/current/continuous-archiving.html)
- [Content-Addressable Storage](https://en.wikipedia.org/wiki/Content-addressable_storage)
- [Designing Data-Intensive Applications - Chapter 7](https://dataintensive.net/) (transactions, durability)
- [GitHub Gist Architecture](https://github.blog/2011-11-21-introducing-gist/) (real-world reference)
