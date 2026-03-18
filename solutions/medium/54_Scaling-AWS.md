# System Design: Scaling to Millions on AWS

## 1. Requirements Clarification

### Functional Requirements (FRs)
- Support a web application with millions of daily active users
- Handle geographically distributed user base
- Serve dynamic and static content efficiently
- Support real-time features (notifications, live updates)
- Handle peak traffic spikes (e.g., 10x normal load)
- Enable seamless blue-green deployments with zero downtime

### Non-Functional Requirements (NFRs)
- **Availability**: 99.99% uptime (52 minutes/year max downtime)
- **Latency**: p99 < 200ms for API calls, p99 < 50ms for CDN-served content
- **Scalability**: Auto-scale from 100k to 50M DAU
- **Consistency**: Eventual consistency acceptable; strong consistency for critical transactions
- **Security**: SSL/TLS encryption, DDoS protection, PII encryption at rest/transit
- **Cost**: Optimize for cost-efficiency at scale

### Out of Scope
- Real-time machine learning model serving
- Video streaming infrastructure
- Complex payment processing systems
- On-premise deployment requirements

---

## 2. Back-of-the-Envelope Estimation

### Traffic Estimates
- **Daily Active Users (DAU)**: 50 million
- **Peak Concurrent Users**: 2 million (4% of DAU, peak hours)
- **Requests Per Second (RPS)**:
  - Average: 50M DAU × 20 requests/day ÷ 86,400s ≈ 11,600 RPS
  - Peak: 11,600 × 10 ≈ 116,000 RPS
  - With caching: 50,000 RPS to backend (55% cache hit rate)

### Storage Estimation
- **User Data**: 50M users × 2 KB (profile) = 100 GB
- **User Sessions**: 2M concurrent × 1 KB = 2 GB
- **Activity Log**: 50M DAU × 100 events/day × 500 bytes = 2.5 TB/day
- **Total Monthly**: ~75 TB (including backups)

### Bandwidth Estimation
- **Inbound**: 50,000 RPS × 50 KB (avg request) = 2.5 Gbps
- **Outbound**: 50,000 RPS × 100 KB (avg response) = 5 Gbps
- **Total Peak**: 7.5 Gbps
- **Daily Transfer**: 5 Gbps × 3600s × 8 hours ≈ 144 TB/day

### Cache Estimation
- **CDN Cache Size**: 20% of content = ~15 TB (hot content)
- **Distributed Cache (Redis)**: 5 million frequently accessed items × 5 KB = 25 GB
- **Database Query Cache**: 50 GB (20% of working set)

---

## 3. API Design

### Core REST Endpoints

```
# User Management
POST   /api/v1/users
       Request: { email, password, name, phone }
       Response: { user_id, created_at, auth_token }

GET    /api/v1/users/{user_id}
       Response: { user_id, email, name, profile_pic_url, verified }

PUT    /api/v1/users/{user_id}
       Request: { name, email, phone, settings }
       Response: { user_id, updated_at }

# Authentication
POST   /api/v1/auth/login
       Request: { email, password }
       Response: { auth_token, expires_in, refresh_token }

POST   /api/v1/auth/refresh
       Request: { refresh_token }
       Response: { auth_token, expires_in }

POST   /api/v1/auth/logout
       Request: { auth_token }
       Response: { status: "success" }

# Content Feed
GET    /api/v1/feed
       Query: { page, limit=20, after_timestamp }
       Response: { items: [{ id, type, content, created_at, reactions }], next_cursor }

POST   /api/v1/feed/items
       Request: { type, content, media_ids[] }
       Response: { item_id, created_at }

# Notifications
GET    /api/v1/notifications
       Query: { unread_only, limit=50 }
       Response: { notifications: [{ id, type, message, created_at, read }], unread_count }

PATCH  /api/v1/notifications/{notification_id}/read
       Response: { status: "success" }

# Search
GET    /api/v1/search
       Query: { q, type=all, limit=20 }
       Response: { results: [{ id, type, title, snippet }] }
```

### Error Response Format
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid email format",
    "status": 400,
    "request_id": "req_12345abc"
  }
}
```

---

## 4. Data Model / Schema Design

### Database Choice Justification
- **Primary**: PostgreSQL (RDS Multi-AZ)
  - ACID compliance for user/transaction data
  - Complex queries with JOINs
  - Strong consistency guarantees
  - Read replicas for scaling reads

- **Cache Layer**: Redis (ElastiCache)
  - Sub-millisecond access for sessions
  - Real-time leaderboards/counters
  - Pub/Sub for notifications

- **Search**: Elasticsearch
  - Full-text search across users/content
  - Aggregations for analytics

- **Time-Series**: InfluxDB / TimescaleDB
  - Metrics and analytics events
  - Time-window queries

### Core Entities & Schema

```sql
-- Users Table
CREATE TABLE users (
  user_id BIGINT PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  name VARCHAR(255),
  phone VARCHAR(20),
  profile_pic_url VARCHAR(512),
  bio TEXT,
  verified BOOLEAN DEFAULT false,
  country_code VARCHAR(2),
  timezone VARCHAR(50),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  deleted_at TIMESTAMP NULL,
  INDEX idx_email (email),
  INDEX idx_created_at (created_at)
) PARTITION BY RANGE (YEAR(created_at));

-- Sessions Table
CREATE TABLE user_sessions (
  session_id VARCHAR(255) PRIMARY KEY,
  user_id BIGINT NOT NULL,
  device_type VARCHAR(50),
  ip_address VARCHAR(45),
  user_agent TEXT,
  last_activity_at TIMESTAMP,
  expires_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (user_id) REFERENCES users(user_id),
  INDEX idx_user_id (user_id),
  INDEX idx_expires_at (expires_at)
);

-- Activity Feed Items
CREATE TABLE feed_items (
  item_id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL,
  item_type VARCHAR(50),
  content TEXT,
  media_urls JSONB,
  visibility VARCHAR(20) DEFAULT 'public',
  reaction_count INT DEFAULT 0,
  comment_count INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  deleted_at TIMESTAMP NULL,
  FOREIGN KEY (user_id) REFERENCES users(user_id),
  INDEX idx_user_created (user_id, created_at),
  INDEX idx_created_at (created_at)
) PARTITION BY RANGE (YEAR(created_at));

-- Notifications Table
CREATE TABLE notifications (
  notification_id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL,
  notification_type VARCHAR(50),
  title VARCHAR(255),
  message TEXT,
  actor_user_id BIGINT,
  related_item_id BIGINT,
  read BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW(),
  expires_at TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(user_id),
  INDEX idx_user_read (user_id, read),
  INDEX idx_created_at (created_at)
) PARTITION BY RANGE (YEAR(created_at));

-- Followers Relationship
CREATE TABLE followers (
  user_id BIGINT NOT NULL,
  follower_id BIGINT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  PRIMARY KEY (user_id, follower_id),
  FOREIGN KEY (user_id) REFERENCES users(user_id),
  FOREIGN KEY (follower_id) REFERENCES users(user_id),
  INDEX idx_follower_id (follower_id)
);

-- Events Analytics (Time Series)
CREATE TABLE events (
  event_id BIGINT PRIMARY KEY,
  user_id BIGINT,
  event_type VARCHAR(100),
  event_properties JSONB,
  client_timestamp TIMESTAMP,
  server_timestamp TIMESTAMP DEFAULT NOW(),
  INDEX idx_event_type (event_type),
  INDEX idx_user_timestamp (user_id, server_timestamp)
) PARTITION BY RANGE (YEAR(server_timestamp));
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────────────────────┐
│                           USERS (Globally Distributed)                  │
└────────────────┬────────────────────────────────┬──────────────────────┘
                 │                                │
        ┌────────▼────────┐            ┌─────────▼─────────┐
        │  CloudFront CDN │            │  Route 53 (DNS)   │
        │  (300+ PoPs)    │            │  (Geolocation)    │
        └────────┬────────┘            └─────────┬─────────┘
                 │                                │
       ┌─────────┴────────────────────────────────┴──────────┐
       │                                                       │
   ┌───▼────────────────────────┐      ┌──────────────────────▼───┐
   │   AWS Application Load      │      │   AWS WAF + Shield DDoS  │
   │   Balancer (Multi-AZ)       │      │   Protection             │
   └───┬────────────────────────┘      └──────────────────────────┘
       │
   ┌───▼─────────────────────────────────────────────────────┐
   │  ECS / Kubernetes Cluster (Multiple AZs)                │
   │                                                          │
   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
   │  │ API Service │  │ API Service │  │ API Service │    │
   │  │ (Container) │  │ (Container) │  │ (Container) │    │
   │  └─────────────┘  └─────────────┘  └─────────────┘    │
   │                                                          │
   │  ┌─────────────┐  ┌─────────────┐                      │
   │  │Websocket Svc│  │ Worker Pool │                      │
   │  └─────────────┘  └─────────────┘                      │
   └───┬────────────────────────────────────────────────────┘
       │
   ┌───┼──────────────────────────────────────────────────────────┐
   │   │                                                          │
   │   ▼                                                          ▼
   │ ┌──────────────────────────┐      ┌──────────────────────────┐
   │ │ ElastiCache Redis Cluster│      │ RDS PostgreSQL (Multi-AZ)│
   │ │ (Sessions, Cache, Pub/Sub)       │ (Replicas in 2+ regions)│
   │ │ - 4 nodes (256GB each)  │       │ - Primary: 50GB SSD      │
   │ │                          │       │ - Read Replicas: 3x     │
   │ └──────────────────────────┘       │ - Backups: Daily + PITR  │
   │                                     └──────────────────────────┘
   │
   │ ┌──────────────────────────┐      ┌──────────────────────────┐
   │ │ Elasticsearch Cluster    │      │ Kinesis Data Firehose    │
   │ │ (Full-text search)       │      │ (Event Streaming)        │
   │ │ - 12 nodes (100GB each)  │      │                          │
   │ └──────────────────────────┘      └──────────────────────────┘
   │
   │ ┌──────────────────────────┐      ┌──────────────────────────┐
   │ │ S3 (Object Storage)      │      │ SQS / SNS Queues         │
   │ │ - Profile images         │      │ (Async task processing)  │
   │ │ - Media files            │      │ - Notifications          │
   │ │ - Backups                │      │ - Email digests          │
   │ └──────────────────────────┘      └──────────────────────────┘
   │
   │ ┌──────────────────────────┐      ┌──────────────────────────┐
   │ │ CloudWatch + X-Ray       │      │ AWS Lambda               │
   │ │ (Monitoring & Tracing)   │      │ (Scheduled tasks)        │
   │ └──────────────────────────┘      └──────────────────────────┘
   │
   └───────────────────────────────────────────────────────────────┘
```

### Component Table

| Component | Purpose | Tech Stack | Scaling Strategy |
|-----------|---------|-----------|------------------|
| **CDN** | Edge caching, DDoS protection, geo-routing | CloudFront (AWS) | Automatic by CDN (300+ PoPs) |
| **DNS** | Geographic routing, failover | Route 53 | Anycast routing, multi-region |
| **Load Balancer** | Distribute traffic across instances | ALB (Application Load Balancer) | Multi-AZ, auto-scaling groups |
| **API Servers** | Request handling, business logic | Node.js/Python on ECS | Horizontal scaling (auto-scaling) |
| **Session Store** | User sessions, temporary data | Redis (ElastiCache) | Cluster mode, 4+ nodes |
| **Primary DB** | User accounts, transactions | PostgreSQL RDS | Read replicas, replication |
| **Cache Layer** | Query cache, computed data | Redis (ElastiCache) | Consistent hashing, cluster mode |
| **Search Engine** | Full-text search | Elasticsearch | Sharding, replicas per shard |
| **Object Storage** | Images, media files | S3 + CloudFront | Unlimited scaling |
| **Message Queue** | Async tasks, notifications | SQS/SNS | FIFO + Standard queues |
| **Event Stream** | Real-time analytics | Kinesis Firehose | Auto-scaling shards |
| **Monitoring** | Metrics, logs, traces | CloudWatch, X-Ray | Centralized observability |

### Core Workflow

#### Mermaid Sequence Diagram

```mermaid
sequenceDiagram
    actor User as User
    participant CF as CloudFront CDN
    participant R53 as Route 53
    participant ALB as ALB
    participant API as API Server
    participant Redis as Redis Cache
    participant RDS as PostgreSQL
    participant SQS as SQS Queue
    participant Lambda as Lambda Worker

    User->>CF: GET /api/v1/feed
    CF-->>CF: Cache hit? (1st request)
    CF->>R53: DNS Lookup (geo-aware)
    R53->>ALB: Route to nearest region
    ALB->>API: Forward request (health check OK)

    API->>Redis: GET feed:{user_id}:page:1
    alt Cache Hit
        Redis-->>API: Return cached feed
    else Cache Miss
        API->>RDS: SELECT * FROM feed_items WHERE user_id=? LIMIT 20
        RDS-->>API: Return feed rows
        API->>Redis: SET feed:{user_id}:page:1 (TTL: 5min)
        API-->>CF: Response (200 OK)
        CF->>User: Stream response
    end

    API->>SQS: Enqueue analytics event
    Lambda->>SQS: Poll for messages
    Lambda->>RDS: Batch insert analytics

    alt User Makes POST Request
        User->>CF: POST /api/v1/feed/items
        CF->>ALB: Route (no cache)
        ALB->>API: Forward request
        API->>RDS: INSERT INTO feed_items
        API->>Redis: INVALIDATE feed:{*}
        API->>SQS: Enqueue notification event
        API-->>User: 201 Created
        Lambda->>SNS: Publish "new_post" event
        SNS->>User: Send notification (WebSocket/push)
    end
```

#### Step-by-Step Workflow

1. **Request Arrives at Edge**
   - User request hits CloudFront (nearest PoP)
   - Route 53 DNS resolves to nearest ALB
   - WAF + Shield inspect for DDoS/attacks

2. **Load Balancing**
   - ALB performs health checks on API instances
   - Routes traffic using least-outstanding-requests algorithm
   - Tracks sticky sessions for stateful endpoints

3. **API Processing**
   - Authenticate using auth_token from Redis
   - Check Redis cache for frequently accessed data
   - Query PostgreSQL with read replicas for reads
   - Write operations go to primary (with replication lag)

4. **Caching Strategy**
   - Cache misses populate Redis with TTL
   - Invalidate cache on writes (cache-aside pattern)
   - CDN caches static responses

5. **Async Processing**
   - Publish events to SQS/SNS immediately
   - Lambda workers process in background
   - Send notifications via WebSocket/push

6. **Data Persistence**
   - PostgreSQL primary writes with WAL
   - Replicas lag by milliseconds
   - S3 stores media with versioning
   - Daily backups stored in separate AZ

---

## 6. Deep Dive: Critical Components

### Component 1: Redis Cluster (Session & Cache Management)

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Cluster Mode** | Standalone vs Cluster | Cluster Mode Enabled (16 shards × 3 replicas) for 99.99% availability |
| **Data Structure** | String vs Hash vs Set | Strings for sessions (atomic), Hashes for user data (smaller memory) |
| **Eviction Policy** | LRU vs LFU vs TTL | `allkeys-lru` for cache, strict TTL for sessions (no eviction) |
| **Persistence** | RDB vs AOF | AOF (fsync every 1s) for durability, RDB snapshot hourly |
| **Memory Size** | 256GB vs 512GB | 256GB per node (4 nodes = 1TB total) handles 2M sessions × 5KB |
| **Failover** | Auto-failover time | Replica takes over in <1 sec; client retries transparent |

**Configuration Example:**
```
maxmemory: 256gb
maxmemory-policy: allkeys-lru
appendonly: yes
appendfsync: everysec
timeout: 300
tcp-keepalive: 60
```

### Component 2: PostgreSQL Multi-AZ with Read Replicas

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Storage** | SSD vs Magnetic | Provisioned IOPS SSD (50,000 IOPS, gp3) |
| **Replication** | Synchronous vs Asynchronous | Asynchronous (10-100ms lag) for read replicas; sync to standby for HA |
| **Backup Strategy** | Frequency vs Storage | Continuous backups (point-in-time recovery), 35-day retention |
| **Connection Pool** | PgBouncer vs HAProxy | PgBouncer (transaction mode) to handle 50k connections |
| **Partitioning** | Range vs Hash | Range partitioning by year for time-series tables (events, notifications) |
| **Index Strategy** | B-tree vs BRIN | BRIN indexes on time-series columns (compress 100x) |

**Read Scaling Strategy:**
- Primary: 100% writes + 5% reads
- Replica 1 (us-east-1a): 32% reads (feed queries)
- Replica 2 (us-east-1b): 32% reads (analytics)
- Replica 3 (us-west-1): 31% reads + DR standby

### Component 3: API Server Auto-Scaling

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Container Runtime** | ECS vs EKS vs Fargate | ECS with EC2 (better cost control, predictable) |
| **Instance Type** | c6i.4xlarge vs r6i.2xlarge | c6i.4xlarge (16 vCPU, 32GB RAM, optimized for compute) |
| **Scaling Metric** | CPU vs Memory vs RPS | Custom metric: RPS per instance (target: 1,000 RPS/instance) |
| **Scale-up/down** | Conservative vs Aggressive | 2 min to scale-up (spike), 5 min to scale-down (cost) |
| **Min/Max Instances** | 10/500 | Min: 10 (handle 10k RPS baseline); Max: 500 (handle 500k RPS burst) |
| **Deployment** | Blue-green vs Canary | Blue-green (0-downtime), 5% canary first (5-min validation) |

**Auto-Scaling Policy:**
```
Metric: custom:api:rps_per_instance
Target: 1000 RPS/instance
Scale-up threshold: 1200 RPS/instance (20% headroom)
Scale-down threshold: 500 RPS/instance (50% utilization)
Cooldown: 120s scale-up, 300s scale-down
```

---

## 7. Scalability & Performance

### Scaling Per Layer

#### Application Layer (API Servers)
- **Horizontal Scaling**: Auto-scaling groups with ECS
- **Current Capacity**: 10 instances × 1,000 RPS = 10,000 RPS baseline
- **Peak Capacity**: 500 instances × 1,000 RPS = 500,000 RPS
- **Scaling Trigger**: CPU >70% or custom RPS metric
- **Connection Limits**: 100,000 connections per instance (tuned OS limits)

#### Database Layer (PostgreSQL)
- **Read Scaling**: 3+ read replicas across regions (no write scaling)
- **Write Optimization**: Write-through cache, batch inserts, async processing
- **Partitioning**: Time-based range partitioning reduces index size by 90%
- **Replication**: Logical replication for cross-region DR
- **Max RPS to Primary**: 50,000 writes/sec (InnoDB tuning, group commit)

#### Cache Layer (Redis)
- **Cluster Mode**: 16 shards × 3 replicas = 48 nodes
- **Sharding Strategy**: Consistent hashing (key-based)
- **Max Throughput**: 16 shards × 100k ops/sec = 1.6M ops/sec
- **Memory**: Auto-eviction using LRU when full

#### Search Layer (Elasticsearch)
- **Sharding**: 40 shards (users), 30 shards (content)
- **Replicas**: 2 replicas per shard (3x data for availability)
- **Nodes**: 12 nodes (4x data, 4x ingest, 4x master-eligible)
- **Query Optimization**: Query result caching, filter caching

### Optimization Strategies

**Database Optimization:**
```sql
-- Materialized View for Hot Data
CREATE MATERIALIZED VIEW trending_posts AS
SELECT item_id, reaction_count, comment_count
FROM feed_items
WHERE created_at > NOW() - INTERVAL '24 hours'
ORDER BY reaction_count DESC
LIMIT 1000;
CREATE INDEX ON trending_posts (reaction_count DESC);

-- Connection Pooling (PgBouncer)
-- Max connections: 10,000 (transaction mode)
-- Server-side: 500 (efficient use of DB resources)

-- Query Optimization
EXPLAIN ANALYZE SELECT * FROM feed_items
WHERE user_id = 123 AND created_at > NOW() - INTERVAL '7 days'
ORDER BY created_at DESC LIMIT 20;
```

**Caching Optimization:**
- **Cache-Aside Pattern**: Application manages cache invalidation
- **Write-Through for Critical Data**: User sessions, auth tokens
- **Cache Warming**: Pre-load trending data during off-peak hours
- **TTL Strategy**: 5min for feeds, 1hr for user profiles, 24hr for trending

**Network Optimization:**
- **Connection Keep-Alive**: HTTP/2 multiplexing reduces latency
- **Compression**: Gzip for HTML/JSON (80% reduction), Brotli for CDN
- **Batch APIs**: `/batch` endpoint for fetching 100+ items in 1 request
- **Pagination**: Cursor-based (keyset pagination) vs offset

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Mitigation

| Failure Scenario | Impact | Detection | Recovery |
|------------------|--------|-----------|----------|
| **API Server Down** | Partial traffic loss | Health check fails (10s) | ALB removes from pool, auto-scale up |
| **Redis Node Fails** | Session loss for 1/16th users | Cluster failover <1s | Replica becomes master, data loss <1s |
| **Primary DB Fails** | Write unavailability | Master promotion trigger | Failover to standby (30-60s), read-only mode until fixed |
| **Read Replica Lag** | Stale data for 100ms | Monitor replication lag | Route to primary, use cache |
| **Elasticsearch Shard Fails** | Search degradation | Shard replica compensates | Automatic shard rebalancing (5min) |
| **S3 Outage** | Image serving fails | CloudFront origin error | Fallback to CDN cache or placeholder |
| **Network Partition** | Split-brain scenario | Heartbeat timeout (10s) | Use Raft consensus for leadership |
| **DDoS Attack** | Overwhelming traffic | AWS Shield detection <1s | WAF rules auto-block, rate limiting |

### Durability Guarantees

**Data Durability Levels:**
- **Sessions (Redis)**: 99.9% (acceptable to lose, user re-logs in)
- **User Data (PostgreSQL)**: 99.99999% (11-9s, RPO=0 via sync replicas)
- **Media Files (S3)**: 99.999999999% (11-9s)
- **Analytics (Kinesis)**: 99.99% (acceptable some loss)

**Write Path Durability:**
```
Client Write → ALB → API Server → PostgreSQL Primary
                                    ↓
                         Write WAL to disk (fsync)
                                    ↓
                         Replicate to standby (sync)
                                    ↓
                         Return 200 OK to client
                                    ↓
                         Async replicate to read replicas (lag 10-100ms)
```

### Availability Targets

| Component | Availability | RTO | RPO |
|-----------|--------------|-----|-----|
| **API Servers** | 99.99% | 1 min (auto-scale) | 0 (stateless) |
| **PostgreSQL Primary** | 99.99% | 2 min (failover) | 0 sec (sync replica) |
| **Redis Cluster** | 99.99% | <1 sec (auto-failover) | <1 sec |
| **Elasticsearch** | 99.9% | 5 min (rebalancing) | <5 sec (replica) |
| **CDN** | 99.99% | N/A (global PoPs) | N/A (cached) |
| **Overall System** | 99.99% | 1-2 min (graceful degradation) | <1 sec |

---

## 9. Monitoring & Observability

### Key Metrics Table

| Category | Metric | Threshold | Alert Condition |
|----------|--------|-----------|-----------------|
| **Latency** | p50 API latency | <50ms | >100ms for 2min |
| | p99 API latency | <200ms | >500ms for 2min |
| | p99 cache latency | <10ms | >50ms for 2min |
| **Throughput** | RPS | 50k baseline | >400k (400% peak) |
| | Cache hit rate | >55% | <40% (cache degradation) |
| | DB connections | <2k | >5k (connection leak) |
| **Error Rates** | 5xx errors | <0.01% | >0.1% for 1min |
| | Cache misses | <45% | >60% (cache eviction) |
| | DB replication lag | <100ms | >1s for 5min |
| **Resource Usage** | CPU (API) | <60% | >80% for 5min |
| | Memory (Redis) | <80% | >90% for 5min |
| | Disk (DB) | <75% | >85% for 1hr |
| | Network (ALB) | <70% | >85% for 5min |
| **Availability** | Uptime | 99.99% | Consecutive 1min outage |
| | Failed health checks | 0 | Any instance down >10s |

### Logging & Tracing Strategy

**Structured Logging (CloudWatch Logs):**
```json
{
  "timestamp": "2026-03-17T14:32:45.123Z",
  "request_id": "req_abc123def",
  "user_id": 12345,
  "method": "GET",
  "path": "/api/v1/feed",
  "status": 200,
  "latency_ms": 45,
  "cache_hit": true,
  "db_queries": 2,
  "db_latency_ms": 30,
  "log_level": "INFO"
}
```

**Distributed Tracing (X-Ray):**
- Trace all requests across services
- Identify bottlenecks (API → Redis → DB)
- Visualize service dependencies
- Sample 10% of requests (1% during peak)

**Real-Time Dashboards:**
- AWS CloudWatch Dashboard (API latency, errors, RPS)
- Grafana (Database, cache, custom metrics)
- Datadog (APM, error tracking, cost optimization)

---

## 10. Trade-offs & Alternatives

| Decision | Chosen | Alternative | Rationale |
|----------|--------|-------------|-----------|
| **Container Orchestration** | ECS | Kubernetes (EKS) | ECS simpler, AWS-native, lower ops overhead for team |
| **Cache Strategy** | Cache-Aside + Redis | Write-Through | Aside pattern more flexible, less DB load, works with existing DB |
| **Replication** | Asynchronous (async) | Synchronous | Async allows higher write throughput, acceptable 100ms lag for non-critical reads |
| **Search Engine** | Elasticsearch | Algolia | ES provides more control, lower cost at scale; Algolia easier to maintain |
| **Message Queue** | SQS + SNS | Kafka | SQS/SNS simpler, managed; Kafka offers better throughput (1M msgs/s) and replay |
| **Object Storage** | S3 | GCS / Azure Blob | S3 most mature, best CDN integration (CloudFront), price-competitive |
| **Monitoring** | CloudWatch + X-Ray | Prometheus + Jaeger | CloudWatch integrated with AWS, simpler to set up; open-source offers more control |
| **Deployment** | Blue-Green | Canary | Blue-green faster for rollback; Canary safer for gradual rollout (use both) |
| **Regional Strategy** | Multi-region Active-Active | Active-Passive | Active-Active complex (write conflicts), Active-Passive simpler, RTO <5min acceptable |

---

## 11. Summary

This system design handles 50M DAU on AWS with 99.99% availability using a multi-tier architecture combining CloudFront CDN for edge caching, ECS clusters with auto-scaling for stateless API servers, Redis for session/cache management, PostgreSQL with read replicas for strong consistency, and Elasticsearch for full-text search. Scalability is achieved through horizontal scaling at every layer (load balancer, API servers, database replicas, cache shards), with monitoring via CloudWatch/X-Ray and resilience through multi-AZ deployments, automated failover, and circuit breakers. The design prioritizes read optimization via caching (55% hit rate) while supporting 50k peak RPS with <200ms p99 latency.

---

## 12. References

- AWS Well-Architected Framework: https://aws.amazon.com/architecture/well-architected/
- AWS RDS Best Practices: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_BestPractices.html
- Designing Data-Intensive Applications (Kleppmann, 2017): https://dataintensive.dev/
- High Scalability Blog: http://highscalability.com/
- AWS Elastic Load Balancing: https://aws.amazon.com/elasticloadbalancing/
- Redis Cluster Specification: https://redis.io/docs/reference/cluster-spec/
- PostgreSQL High Availability: https://www.postgresql.org/docs/current/different-replication-solutions.html
- Elasticsearch Scaling: https://www.elastic.co/guide/en/elasticsearch/reference/current/scalability.html
