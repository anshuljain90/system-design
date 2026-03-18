# System Design: Twitter / X

## 1. Requirements Clarification

### Functional Requirements
1. **Post/Tweet Management**: Users can create, read, update, delete tweets (CRUD)
2. **Timeline**: Retrieve user's home timeline (tweets from followers)
3. **Search**: Full-text search across tweets
4. **Trending**: Display trending topics/hashtags globally or by region
5. **Like/Retweet**: Users can engage with tweets
6. **Follow/Unfollow**: User relationship management
7. **Notifications**: Real-time notifications for follows, likes, mentions
8. **Media Attachments**: Support for images, videos in tweets

### Non-Functional Requirements
- **Availability**: 99.99% uptime (4 nines)
- **Latency**: Timeline feed <500ms, Search <1s, Trending <200ms
- **Consistency**: Eventual consistency acceptable for timeline, strong for user data
- **Scalability**: Support 500M+ users, 100M+ DAU, billions of tweets
- **Data Durability**: 99.999999% (8 nines) - no data loss

### Out of Scope
- Direct messaging / DMs
- Video streaming (assume CDN for media)
- Advanced analytics / user analytics dashboards
- Machine learning recommendations (basic trending only)
- Payment/monetization features

---

## 2. Back-of-the-Envelope Estimation

### Scale
- **Total Users**: 500 million
- **Daily Active Users (DAU)**: 100 million
- **Monthly Active Users (MAU)**: 300 million
- **Tweets per day**: 500M (tweet rate varies, avg 5-10 tweets/user/day for DAU)
- **Requests per second**:
  - Read (timeline, search): ~50K RPS
  - Write (tweets): ~5K RPS
  - Total: ~100K RPS peak

### Storage
- **Tweet Data** (per tweet: ~300 bytes avg):
  - 500M tweets/day × 300 bytes = 150 GB/day
  - 1-year retention: 150 GB/day × 365 = 54.75 TB
  - With replication (3x): ~164 TB

- **User Data** (per user: ~1 KB):
  - 500M users × 1 KB = 500 GB

- **Index for Search** (tweets):
  - Elasticsearch/Lucene overhead: 2-3x data size
  - 164 TB × 2.5 = ~410 TB

- **Timeline Cache** (Redis):
  - Cache top 1000 tweets per user for 100M DAU
  - 100M users × 1000 tweets × 200 bytes = 20 TB (too large)
  - Cache only top 100 for active users: 100M × 100 × 200 bytes = 2 TB

### Bandwidth
- **Outbound**: 50K RPS × 200 KB (tweet with media metadata) = 10 TB/s (for CDN, not main service)
- **Inbound**: 5K RPS × 1 KB (tweet creation) = 5 MB/s
- **Peak**: 15 MB/s outbound (after CDN caching)

### Cache
- **Tweet Cache** (Redis/Memcached): 2 TB (hot tweets)
- **User Cache**: 100 GB (user profiles, follower counts)
- **Trending Cache**: 1 GB (continuously updated)

---

## 3. API Design

### REST Endpoints

#### Timeline
```
GET /api/v1/timeline/home?limit=20&cursor=<cursor_id>
Response:
{
  "tweets": [
    {
      "id": "tweet_123",
      "author_id": "user_456",
      "author": { "id": "user_456", "username": "john_doe", "name": "John Doe" },
      "text": "Hello world!",
      "created_at": "2026-03-17T10:30:00Z",
      "media": [
        { "type": "image", "url": "https://media.twitter.com/...", "width": 800, "height": 600 }
      ],
      "metrics": { "likes": 1000, "retweets": 200, "replies": 50 },
      "liked_by_me": false,
      "retweeted_by_me": false
    }
  ],
  "next_cursor": "cursor_abc123"
}
```

#### Create Tweet
```
POST /api/v1/tweets
Request:
{
  "text": "My first tweet!",
  "media_ids": ["media_123"],
  "reply_to_id": "tweet_456" (optional)
}
Response: { "id": "tweet_789", "created_at": "2026-03-17T10:30:00Z", ... }
```

#### Search Tweets
```
GET /api/v1/search/tweets?q=<query>&limit=20&cursor=<cursor>&filter=latest|top|people
Response:
{
  "tweets": [...],
  "next_cursor": "..."
}
```

#### Trending Topics
```
GET /api/v1/trends?region=US&limit=20
Response:
{
  "trends": [
    {
      "trend_id": "trend_123",
      "name": "#SystemDesign",
      "volume": 50000,
      "rank": 1,
      "url": "https://twitter.com/search?q=%23SystemDesign"
    }
  ]
}
```

#### Like/Retweet
```
POST /api/v1/tweets/{tweet_id}/like
DELETE /api/v1/tweets/{tweet_id}/like

POST /api/v1/tweets/{tweet_id}/retweet
DELETE /api/v1/tweets/{tweet_id}/retweet
```

#### Follow/Unfollow
```
POST /api/v1/users/{user_id}/follow
DELETE /api/v1/users/{user_id}/follow

GET /api/v1/users/{user_id}/following?limit=20
GET /api/v1/users/{user_id}/followers?limit=20
```

---

## 4. Data Model / Schema Design

### Database Choice Justification
- **Primary DB**: PostgreSQL (user data, relationships) + Cassandra (tweets, timeline)
  - PostgreSQL: ACID guarantees for user/follow data, strong consistency
  - Cassandra: Distributed, write-optimized, excellent for time-series tweets

- **Search**: Elasticsearch (full-text search on tweets)
- **Cache**: Redis (timeline, trending, session)
- **Graph DB**: Optional Neo4j for advanced social graph features

### Schema Design

#### Users Table (PostgreSQL)
```sql
CREATE TABLE users (
  id BIGINT PRIMARY KEY,
  username VARCHAR(50) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  full_name VARCHAR(255),
  bio TEXT,
  profile_picture_url VARCHAR(500),
  follower_count INT DEFAULT 0,
  following_count INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  is_verified BOOLEAN DEFAULT FALSE
);

CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_created_at ON users(created_at);
```

#### Tweets Table (Cassandra)
```sql
CREATE TABLE tweets (
  tweet_id BIGINT PRIMARY KEY,
  author_id BIGINT,
  text TEXT,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  media_ids LIST<TEXT>,
  reply_to_id BIGINT,
  like_count INT,
  retweet_count INT,
  reply_count INT
) WITH CLUSTERING ORDER BY (created_at DESC);

CREATE INDEX idx_tweets_author_id ON tweets(author_id);
CREATE INDEX idx_tweets_created_at ON tweets(created_at);
```

#### User Follow Relationships (PostgreSQL)
```sql
CREATE TABLE follows (
  follower_id BIGINT,
  following_id BIGINT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (follower_id, following_id)
);

CREATE INDEX idx_follows_following_id ON follows(following_id);
```

#### User Engagements - Likes (Cassandra)
```sql
CREATE TABLE likes (
  user_id BIGINT,
  tweet_id BIGINT,
  created_at TIMESTAMP,
  PRIMARY KEY ((tweet_id), created_at, user_id)
) WITH CLUSTERING ORDER BY (created_at DESC);
```

#### Retweets (Cassandra)
```sql
CREATE TABLE retweets (
  user_id BIGINT,
  original_tweet_id BIGINT,
  retweet_id BIGINT,
  created_at TIMESTAMP,
  PRIMARY KEY ((user_id, original_tweet_id), created_at)
);
```

#### Hashtags/Trending (Redis + PostgreSQL)
```sql
CREATE TABLE hashtags (
  hashtag_id BIGINT PRIMARY KEY,
  name VARCHAR(255) UNIQUE NOT NULL,
  tweet_count INT,
  updated_at TIMESTAMP
);

-- Redis structure for real-time trending:
ZSET trends:global:US -> { "#SystemDesign": 50000, "#Tesla": 45000, ... }
```

#### Timeline Feed (Cassandra)
```sql
CREATE TABLE timeline_feed (
  user_id BIGINT,
  tweet_id BIGINT,
  author_id BIGINT,
  created_at TIMESTAMP,
  PRIMARY KEY ((user_id), created_at, tweet_id)
) WITH CLUSTERING ORDER BY (created_at DESC);
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────────────┐
│                        Clients (Web/Mobile/API)                 │
└──────────────┬──────────────────────────────────────────────────┘
               │
        ┌──────▼─────┐
        │ CDN / Cache │ (CloudFront, Cloudflare)
        └──────┬─────┘
               │
        ┌──────▼─────────┐
        │ Load Balancer  │ (HAProxy / AWS ALB)
        └──────┬─────────┘
               │
    ┌──────────┼──────────┐
    │          │          │
┌───▼──┐  ┌──▼───┐  ┌───▼──┐
│API-1 │  │API-2 │  │API-N │ (Stateless, Horizontal Scaling)
└───┬──┘  └──┬───┘  └───┬──┘
    │       │        │
    └───────┼────────┘
            │
    ┌───────▼──────────┐
    │  Service Layer   │
    │ ┌──────────────┐ │
    │ │Timeline Svc  │ │
    │ │Search Svc    │ │
    │ │Trend Svc     │ │
    │ │Engagement Svc│ │
    │ └──────────────┘ │
    └───┬──────────────┘
        │
    ┌───┴───────────────────┬──────────────┬──────────────┐
    │                       │              │              │
┌───▼──┐            ┌──────▼──┐  ┌────────▼──┐  ┌───────▼──┐
│Cache │            │ Postgres │  │ Cassandra │  │Elasticse │
│Redis │            │(Users,   │  │(Tweets,   │  │arch      │
│      │            │ Follows) │  │ Timeline) │  │(Search)  │
└──────┘            └──────────┘  └───────────┘  └──────────┘
                           │
                    ┌──────▼──────┐
                    │ Replication │
                    │ (RTO: 5m,   │
                    │  RPO: 1min) │
                    └─────────────┘

    │
    └──────────────────────────────────────────┐
                                               │
                   ┌──────────────────────────▼────┐
                   │  Message Queue (Kafka)        │
                   │  - Tweet Events               │
                   │  - Like/Retweet Events        │
                   │  - Follow Events              │
                   └──────────────┬─────────────────┘
                                  │
                   ┌──────────────▼────────────────┐
                   │  Real-Time Processors         │
                   │  - Trending Counter           │
                   │  - Notification Engine        │
                   │  - Analytics                  │
                   └───────────────────────────────┘
```

### Component Table

| Component | Purpose | Technology | Scale |
|-----------|---------|-----------|-------|
| **Load Balancer** | Distribute traffic | HAProxy / AWS ALB | 100K+ concurrent |
| **API Gateway** | Rate limiting, auth | NGINX / Kong | 50K RPS |
| **Timeline Service** | Fanout tweets to followers | Node.js / Go | 30K RPS |
| **Search Service** | Full-text search | Elasticsearch | 15K RPS |
| **Trend Service** | Compute trending topics | Custom service (Kafka + Redis) | 5K RPS |
| **Engagement Service** | Like/Retweet logic | Go / Java | 10K RPS |
| **Cache Layer** | Hot data caching | Redis Cluster | 2 TB |
| **Primary DB** | User/follow data | PostgreSQL (Multi-master) | 50K RPS |
| **Tweet DB** | Immutable tweets | Cassandra Ring | 30K RPS |
| **Search Index** | Inverted index | Elasticsearch Cluster | 15K RPS |
| **Message Queue** | Event streaming | Kafka | 100K msg/s |
| **CDN** | Media/static files | CloudFront / Akamai | Multi-PB |

### Core Workflow - Home Timeline with Sequence Diagram

#### Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant User as User Client
    participant LB as Load Balancer
    participant API as API Gateway
    participant TS as Timeline Service
    participant Cache as Redis Cache
    participant Cassandra as Cassandra DB
    participant ES as Elasticsearch

    User->>LB: GET /timeline/home
    LB->>API: Forward request
    API->>TS: Request timeline (user_id=123, limit=20)

    TS->>Cache: CHECK recent_timeline:123
    alt Cache Hit
        Cache-->>TS: Return 20 tweets (50ms)
    else Cache Miss
        TS->>Cassandra: Query timeline_feed WHERE user_id=123 LIMIT 100
        Cassandra-->>TS: Return tweet_ids with metadata (200ms)
        TS->>Cache: SET recent_timeline:123 + TTL=5min
    end

    TS->>Cassandra: Batch fetch tweet details for missing engagement metrics
    Cassandra-->>TS: Tweet details

    TS->>Cache: Get user_likes:123 (which tweets user liked)
    Cache-->>TS: Liked tweet IDs

    TS->>API: Return 20 tweets with engagement state
    API->>User: JSON response (total latency: ~300ms)

    User->>LB: GET /search/tweets?q=SystemDesign
    LB->>API: Forward request
    API->>ES: Search inverted index for "SystemDesign"
    ES-->>API: Top 20 tweet_ids ranked by relevance (400ms)

    API->>Cassandra: Fetch full tweet data for search results
    Cassandra-->>API: Tweet objects
    API->>User: JSON response (total: ~600ms)
```

#### Step-by-Step Workflow

1. **User requests home timeline**:
   - Client sends `GET /api/v1/timeline/home?limit=20`
   - Load balancer routes to one of N API servers

2. **Timeline Service queries cache**:
   - Check Redis for `recent_timeline:{user_id}`
   - If hit (TTL=5min), return 20 cached tweets (~50ms)
   - If miss, proceed to database

3. **Query Cassandra timeline table**:
   - `SELECT tweet_id, author_id FROM timeline_feed WHERE user_id=? ORDER BY created_at DESC LIMIT 100`
   - Cassandra returns tweet IDs in ~200ms (denormalized)

4. **Fetch tweet details**:
   - Batch query Cassandra for full tweet objects
   - Enrich with engagement metrics (like_count, retweet_count from aggregate tables)

5. **Check user engagement state**:
   - Query Redis `user_likes:{user_id}` for which tweets user liked
   - Query Redis `user_retweets:{user_id}` for retweets

6. **Cache result**:
   - Store in Redis with 5-minute TTL for repeated access

7. **Return to client**:
   - Serialize to JSON with cursor for pagination
   - Total latency: ~300ms (p99)

---

## 6. Deep Dive

### Component 1: Timeline Feed Generation (Fanout)

#### Problem
- **Pull Model**: When user requests timeline, query all followers' tweets (slow, O(n) followers)
- **Push Model**: When user tweets, write to all followers' timelines (write amplification)

#### Solution: Hybrid Approach
- **Push to Redis cache** for active users (fanout on write)
- **Pull from Cassandra** for inactive users (batch queries)

#### Trade-offs

| Approach | Pros | Cons | Use Case |
|----------|------|------|----------|
| **Push (Fanout on Write)** | Fast reads (50ms) | Write amplification; popular users kill the system | Regular users, < 1M followers |
| **Pull** | No write amplification | Slow reads (500ms+) | Celebrities, high-follower users |
| **Hybrid** | Balanced | More complex | Twitter/X standard approach |
| **Time-based Feeds** | Simple, no fanout | Stale data, missed tweets | Not viable for Twitter |

#### Implementation Detail
```
On tweet creation:
1. Write tweet to Cassandra tweets table
2. Add tweet_id to Redis timeline:follower_id for all followers
3. If follower_count > 1M, skip Redis push

On timeline request:
1. Check Redis timeline:user_id
2. If < 20 results, backfill from Cassandra (merge)
3. Return sorted, paginated results
```

---

### Component 2: Full-Text Search (Elasticsearch)

#### Problem
- Cassandra doesn't support efficient full-text search
- Need to find tweets by keyword, hashtag, user mention

#### Solution: Elasticsearch Indexing
- All tweets indexed in real-time via Kafka
- Index sharded by tweet creation date (month)
- Queries hit relevant shards only

#### Architecture
```
Tweet created → Cassandra (primary)
             → Kafka topic:tweets
             ↓
        Logstash / Custom Consumer
             ↓
        Elasticsearch Cluster (5 shards, 2 replicas)
             ↓
        Search Service queries ES → returns tweet_ids → fetches from Cassandra
```

#### Trade-offs

| Choice | Pros | Cons |
|--------|------|------|
| **Elasticsearch** | Real-time, powerful queries, ranking | Extra infra, eventual consistency, storage (2-3x) |
| **PostgreSQL FTS** | Native, simpler | Limited scaling, slower on billions of tweets |
| **Solr** | Similar to ES | Older, less community support |
| **Custom Inverted Index** | Control, minimal infra | High engineering cost, hard to scale |

---

### Component 3: Trending Topics

#### Problem
- Need to compute trending hashtags globally and by region in real-time
- Millions of hashtags, constantly updated metrics

#### Solution: Kafka + Redis + Custom Service
```
Tweet created → Kafka
              → Trend Counter Service (multiple instances)
              → Redis ZSET: trends:global, trends:region:US, etc.
              → UI queries Redis (200ms latency)
```

#### Trend Algorithm
```python
def compute_trends(window_size=15_minutes, top_k=20):
    # In Kafka Consumer:
    for tweet in kafka_stream:
        hashtags = extract_hashtags(tweet)
        for hashtag in hashtags:
            redis.zincr(f"trends:global:{timestamp}", hashtag, 1)
            redis.zincr(f"trends:region:{tweet.region}:{timestamp}", hashtag, 1)

    # Every 60 seconds, compute top trends:
    def refresh_trends():
        current_window = round(time.time() / 900) * 900  # 15min window
        for region in regions:
            trends = redis.zrevrange(f"trends:region:{region}:{current_window}", 0, top_k)
            redis.set(f"top_trends:{region}", json.dumps(trends))
```

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Kafka + Redis** | Real-time (1-2min delay), horizontal scaling | Additional components, eventual consistency |
| **Cassandra TTL** | Simpler, ACID | Slower queries on billions, expensive scans |
| **HyperLogLog + Redis** | Memory efficient | Approximate counts, less accurate |
| **Flink/Spark Streaming** | Advanced, window functions | Heavy, overkill for Twitter scale |

---

## 7. Scalability & Performance

### Scaling Per Layer

#### API Layer (Horizontal)
- Stateless API servers behind load balancer
- Scale to 100+ servers for 100K RPS
- Auto-scaling: CPU > 70% → add instance
- Regional distribution: US-East, US-West, EU, Asia

#### Cache Layer (Vertical + Horizontal)
- **Redis Cluster** with 32 nodes (sharding)
  - Consistent hashing: key → node mapping
  - Each node: 64 GB RAM
  - Replication factor: 2 (total capacity: 1 TB)
- **TTL Strategy**:
  - Hot timelines: 5 minutes
  - Trending: 1 minute
  - User profiles: 24 hours

#### Database Layer (Sharding + Replication)

**PostgreSQL** (User/Follow data):
- **Sharding Key**: user_id (hash mod 256)
- **256 shards**: each handles 2M users
- **Read replicas**: 2-3 replicas per shard for read scaling
- **Master-Slave replication**: async, RPO = 1 second

**Cassandra** (Tweets):
- **Partition Key**: user_id (tweet author)
- **Clustering Key**: created_at DESC (time-series ordering)
- **Ring topology**: 256 nodes across 5 data centers
- **Replication Factor**: 3 (RF=3)
- **Write quorum**: 2 (strong durability)
- **Read quorum**: 1 (fast reads)

**Elasticsearch** (Search):
- **Shards**: 10 shards per index (monthly indices)
- **Replicas**: 2 (HA)
- **Refresh interval**: 1 second (near real-time)
- **Shard allocation**: balanced across nodes

### Query Optimization

#### Timeline Query
```
Timeline_feed table structure:
PRIMARY KEY ((user_id), created_at, tweet_id) WITH CLUSTERING ORDER BY (created_at DESC)

Query: SELECT tweet_id FROM timeline_feed WHERE user_id=? LIMIT 20
Performance: O(1) lookup + O(20) scan (fast because of clustering order)
Index: Partition key automatically indexed
```

#### Search Query
```
Elasticsearch inverted index:
{
  "tweet_text": "Hello world",
  "hashtags": ["#hello", "#world"],
  "mentions": ["@user1", "@user2"]
}

Query: POST /tweets/_search?q=#SystemDesign
Performance: BKD tree traversal, ~100ms for billions of docs
```

#### Follower Feed (Timeline Fanout)
```
Instead of: SELECT tweet_id FROM tweets WHERE author_id IN (
  SELECT following_id FROM follows WHERE follower_id=?
)
-- This would require joining with follows table (slow)

Use Redis:
SET timeline:{user_id} [tweet1, tweet2, ..., tweet100]
GET timeline:{user_id} (O(1) in-memory, 50ms)
```

### Caching Strategy

#### Cache-Aside Pattern
```python
def get_timeline(user_id, limit=20):
    cache_key = f"timeline:{user_id}"
    tweets = redis.get(cache_key)

    if not tweets:  # Cache miss
        tweets = cassandra.query(f"""
            SELECT * FROM timeline_feed
            WHERE user_id={user_id} LIMIT {limit}
        """)
        redis.set(cache_key, tweets, ex=300)  # 5-min TTL

    return tweets[:limit]
```

#### Invalidation Strategy
- **TTL-based**: Passive invalidation (5-minute window)
- **Event-based**: On like/retweet, invalidate engagement cache
- **Manual**: Admin purge for misinformation

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|-----------|
| **API server down** | None (LB redirects to healthy) | Health check every 1s, remove in 10s |
| **Redis node fails** | Cluster rebalancing, 1-2 req failures | Replication factor=2, 99.9% HitRate |
| **Cassandra node fails** | Slower queries, consistency still OK | RF=3, quorum=2, self-healing |
| **Elasticsearch down** | Search unavailable | Failover to secondary cluster (async reindex) |
| **PostgreSQL master dies** | 5-10s downtime | Automatic failover to replica (Patroni) |
| **Data center fails** | Brief unavailability | Multi-region replication, cross-DC quorum |
| **Network partition** | Split-brain risk | Quorum-based decisions, prefer availability |

### Durability & Consistency

#### Write Path Guarantees
```
Tweet creation:
1. Write to Cassandra primary (RF=3, quorum=2) → durable in 2 replicas
2. Acknowledge to client (RTO=200ms)
3. Write to Kafka (durability=all replicas)
4. Async: Update Elasticsearch, Redis

Durability: 99.999999% (8 nines)
Consistency: Eventual (5-second window for ES/Redis)
```

#### Read Path Guarantees
```
Read from Cassandra:
1. Query with CL=ONE (fast reads, accept eventual consistency)
2. If stale read, client refreshes

Timeline reads:
1. Read from Redis (cache) → if hit, return (consistency = eventual, but within 5min)
2. If miss, read from Cassandra (slower but fresh)
```

### Availability Targets

| Component | Availability | RTO | RPO |
|-----------|--------------|-----|-----|
| **API Servers** | 99.99% | <10s | N/A |
| **Cassandra** | 99.999% | <30s (self-heal) | 0 (RF=3) |
| **PostgreSQL** | 99.99% | <5s (failover) | <1s |
| **Redis** | 99.9% | <1min | <1min |
| **Elasticsearch** | 99.99% | <5min | <1min |
| **Overall System** | 99.99% | <30s | <1s |

### Disaster Recovery

#### Backup Strategy
- **Cassandra**: Snapshots every 6 hours, replicated to S3
- **PostgreSQL**: WAL archiving to S3, point-in-time recovery possible
- **Elasticsearch**: Index snapshots daily
- **Redis**: RDB snapshots to S3 (non-critical, can rebuild)

#### Recovery Procedures
1. **Data corruption**: Restore from snapshot (Cassandra: 2-hour RPO)
2. **Data center failure**: Activate standby DC (15-min RTO)
3. **Human error (delete)**: Recover from WAL archives (PostgreSQL)

---

## 9. Monitoring & Observability

### Key Metrics Table

| Metric | Target | Alert Threshold | Tool |
|--------|--------|-----------------|------|
| **API Latency (p99)** | <500ms | >1s | Prometheus + Grafana |
| **Search Latency (p99)** | <1s | >2s | Prometheus |
| **Cache Hit Rate** | >80% | <70% | Redis INFO |
| **Cassandra Read Latency (p99)** | <50ms | >100ms | DataStax OpsCenter |
| **Elasticsearch Query Time (p99)** | <400ms | >1s | Kibana monitoring |
| **Error Rate** | <0.1% | >0.5% | Prometheus + AlertManager |
| **Kafka Consumer Lag** | <5s | >30s | Burrow / Prometheus |
| **DB Connection Pool Usage** | <70% | >80% | Custom metrics |
| **Disk Usage** | <70% | >85% | Prometheus node_exporter |
| **Network I/O** | Track trends | Saturation >70% | Prometheus |

### Logging & Tracing

#### Structured Logging
```json
{
  "timestamp": "2026-03-17T10:30:00Z",
  "level": "INFO",
  "service": "timeline-service",
  "trace_id": "12345abcde",
  "user_id": "user_456",
  "event": "timeline_fetched",
  "latency_ms": 250,
  "tweet_count": 20
}
```
- **Aggregation**: ELK stack (Elasticsearch, Logstash, Kibana)
- **Retention**: 30 days hot, 90 days cold storage

#### Distributed Tracing
```
Request: GET /timeline/home
Spans:
  - API Gateway (10ms)
    → Cache lookup (5ms)
    → Cassandra query (150ms)
    → Data enrichment (50ms)
    → Serialization (15ms)
  Total: 230ms
```
- **Tool**: Jaeger / Datadog APM
- **Sampling**: 1% of requests, 100% of errors

#### Key Logs to Emit
- User actions (tweet, like, follow)
- Error events (DB failures, timeouts)
- Performance anomalies (latency spikes)
- Security events (rate limit exceeded, malicious patterns)

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Choice | Rationale | Alternative |
|----------|--------|-----------|-------------|
| **Primary DB** | PostgreSQL (users) + Cassandra (tweets) | Separation of concerns; each optimized | MongoDB (no, lacks ACID for users) |
| **Cache Layer** | Redis Cluster | In-memory, fast, proven at scale | Memcached (no replication), DynamoDB (high latency) |
| **Search Engine** | Elasticsearch | Full-text, distributed, community support | Solr (older), custom index (high cost) |
| **Timeline Model** | Hybrid push/pull | Balance between speed and write cost | Pure push (write amplification), pure pull (slow) |
| **Trend Computation** | Kafka + Redis | Real-time, scalable | HyperLogLog (approximate), Cassandra (slow) |
| **Message Queue** | Kafka | High throughput, durability, replay capability | RabbitMQ (slower), SQS (limits) |
| **Replication** | Multi-master (Postgres), RF=3 (Cassandra) | High availability | Single master (single point of failure) |
| **Consistency Model** | Eventual (timeline), Strong (user data) | Best of both worlds | Full strong consistency (slow), eventual everywhere (confusing) |

### Alternative Architectures Considered

#### 1. **Graph Database (Neo4j) for Social Graph**
- Pros: Natural representation of follows/relationships
- Cons: Overkill for Twitter scale, added latency, cost
- Verdict: Use PostgreSQL with proper indexing instead

#### 2. **Stream Processing (Flink) for Trending**
- Pros: Advanced windowing, joins, complex analytics
- Cons: Operational overhead, overkill for simple aggregation
- Verdict: Custom Kafka consumer + Redis is sufficient

#### 3. **Denormalization vs Normalization**
- Chosen: Heavy denormalization in Cassandra (denormalize tweet author info in timeline table)
- Reason: Read performance > storage (storage is cheap, latency is expensive)
- Cost: Data consistency burden (eventual)

---

## 11. Summary

Twitter is a large-scale, write-heavy social network supporting 500M users and billions of tweets. The system uses **PostgreSQL for user/follow data** (strong consistency), **Cassandra for tweets and timeline** (distributed writes), and **Elasticsearch for search** (full-text indexing). A **hybrid push/pull timeline model** balances fast reads with manageable write amplification. **Redis caching** reduces database load, and **Kafka** enables real-time trending and event processing. Multi-region replication across 5 data centers ensures 99.99% availability with <500ms latency for timeline queries.

---

## 12. References

1. [Twitter Architecture (High Scalability Blog)](http://highscalability.com/blog/2013/7/8/the-architecture-twitter-uses-to-deal-with-150m-active-users.html)
2. [Facebook's Timeline Reconstruction](https://www.facebook.com/notes/facebook-engineering/)
3. [Cassandra at Scale (Netflix)](https://netflixtechblog.com/cassandra-at-netflix-8a1cd6e3c0e6)
4. [Elasticsearch at Scale](https://www.elastic.co/guide/en/elasticsearch/guide/current/scale.html)
5. [Designing Twitter-like Systems (System Design Interview)](https://systemdesign.one/twitter-design/)
6. [Kafka at LinkedIn Scale](https://kafka.apache.org/documentation/)
