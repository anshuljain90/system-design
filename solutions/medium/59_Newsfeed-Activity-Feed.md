# System Design: Newsfeed / Activity Feed System (Facebook, LinkedIn)

## 1. Requirements Clarification

### Functional Requirements (FRs)
- Real-time feed generation showing relevant posts from followed users
- Support multiple content types: text, images, videos, shares
- Engagement features: likes, comments, shares with real-time counts
- Chronological and algorithmic ranking (mix of both)
- Notifications on likes/comments/mentions
- Full-text search across feed content
- Cursor-based pagination for infinite scroll
- User-generated activity tracking (follows, joins groups)

### Non-Functional Requirements (NFRs)
- **Availability**: 99.9% uptime
- **Latency**: <200ms p99 for feed fetch, <50ms for post submission
- **Scale**: 1B users, 500M daily active users, 100M posts/day, 10B feeds served/day
- **Consistency**: Eventual consistency (5-10 sec delay acceptable)
- **Cost**: Optimize per-user cost at massive scale
- **Data Retention**: Keep posts for 2 years

### Out of Scope
- Machine learning ranking algorithms
- Spam/hate speech detection
- Video transcoding and streaming
- Complex privacy/permissions management

---

## 2. Back-of-the-Envelope Estimation

### Traffic Estimates
- **Daily Active Users (DAU)**: 500M
- **Total Users**: 1B
- **Posts/day**: 100M (1B users × 100 posts per user per year ÷ 365)
- **Feed Requests/day**: 10B (500M DAU × 20 feed requests/day)
- **Feed Requests/sec**: 115k RPS
- **Post Submissions/sec**: 1.2k RPS (100M posts/day ÷ 86,400s)
- **Engagement/sec**: 10k likes/sec, 2k comments/sec, 1k shares/sec

### Storage Estimation
- **User Profiles**: 1B × 2KB = 2 TB
- **Posts**: 100M/day × 365 days × 2 years = 73B posts × 5KB = 365 TB
- **Post Index**: 73B posts × 100 bytes = 7.3 TB
- **Engagement Data**: 73B posts × avg 100 engagements × 50 bytes = 365 TB
- **Activity Log**: 500M DAU × 1000 events/day × 500 bytes × 365 days = 92 TB/year
- **User Graphs** (followers): 1B users × 500 followers × 8 bytes = 4 TB
- **Total Storage**: ~1.2 PB (with replication and archives)

### Bandwidth Estimation
- **Feed Fetch**: 115k RPS × 100KB (20 posts × 5KB) = 11.5 Gbps outbound
- **Post Submission**: 1.2k RPS × 10KB = 12 Mbps inbound
- **Engagement**: (10k + 2k + 1k) RPS × 500 bytes = 6.5 Gbps inbound
- **Total**: 18 Gbps (outbound dominated)

### Cache Requirements
- **Feed Cache**: 500M users × 1 cached feed × 100KB = 50 TB (hot)
- **Post Cache** (trending): 10M hot posts × 10KB = 100 GB
- **User Timeline**: 500M × 50 latest posts × 500 bytes = 12.5 TB
- **Engagement Cache**: 100M active posts × 50 bytes = 5 GB

---

## 3. API Design

### Feed & Post APIs

```
# Get User Feed (Personalized)
GET /api/v1/feed
Query Parameters:
  - type: "home" | "explore" | "following"
  - limit: 20 (posts per request)
  - cursor: "cursor_abc123" (for pagination)
  - sort: "chronological" | "algorithmic"

Response:
{
  "posts": [
    {
      "post_id": "post_1",
      "author_id": "user_123",
      "author_name": "John Doe",
      "author_avatar": "https://cdn.example.com/avatars/123.jpg",
      "content": "Just launched my new project!",
      "images": ["https://cdn.example.com/images/1.jpg"],
      "created_at": 1710704400000,
      "updated_at": 1710704400000,

      "engagement": {
        "likes": 1500,
        "comments": 200,
        "shares": 50,
        "liked_by_me": true,
        "comment_count_recent": 3
      },

      "visibility": "public",
      "type": "text"
    }
  ],
  "next_cursor": "cursor_def456"
}

# Submit a Post
POST /api/v1/posts
Content-Type: application/json

Request:
{
  "content": "Just launched my new project!",
  "images": ["image_1_id", "image_2_id"],
  "visibility": "public",
  "tags": ["#startup", "#innovation"],
  "mentioned_users": ["user_456"]
}

Response:
{
  "post_id": "post_1",
  "status": "published",
  "created_at": 1710704400000,
  "url": "https://example.com/posts/1"
}

# Like a Post
POST /api/v1/posts/{post_id}/like
Request: { }
Response: { "likes": 1501, "liked": true }

# Add Comment
POST /api/v1/posts/{post_id}/comments
Request:
{
  "content": "Great project!",
  "mentioned_users": ["user_123"]
}
Response:
{
  "comment_id": "comment_1",
  "created_at": 1710704450000
}

# Get Comments for Post
GET /api/v1/posts/{post_id}/comments
Query: { limit: 20, cursor: "cursor_xyz" }
Response:
{
  "comments": [
    {
      "comment_id": "comment_1",
      "author_id": "user_456",
      "content": "Great project!",
      "likes": 10,
      "created_at": 1710704450000
    }
  ],
  "total": 200,
  "next_cursor": "cursor_next"
}

# Get User Timeline (Posts by user)
GET /api/v1/users/{user_id}/timeline
Query: { limit: 20, cursor: "cursor_xyz" }
Response:
{
  "posts": [...],
  "next_cursor": "cursor_def456"
}
```

### Activity & Notifications APIs

```
# Get Activity Feed (What my friends did)
GET /api/v1/activities
Query: { limit: 50, cursor: "cursor_xyz" }

Response:
{
  "activities": [
    {
      "activity_id": "act_1",
      "type": "post", -- post, like, comment, follow, share
      "actor_id": "user_123",
      "object_id": "post_1",
      "timestamp": 1710704400000,
      "message": "John Doe posted a photo"
    }
  ]
}

# Get Notifications
GET /api/v1/notifications
Query: { unread_only: true, limit: 50 }

Response:
{
  "notifications": [
    {
      "notification_id": "notif_1",
      "type": "like", -- like, comment, follow, mention
      "actor_id": "user_456",
      "post_id": "post_1",
      "message": "Someone liked your post",
      "read": false,
      "created_at": 1710704450000
    }
  ],
  "unread_count": 15
}
```

---

## 4. Data Model / Schema Design

### Technology Choices
- **User Data**: PostgreSQL (profiles, relationships, accounts)
- **Posts & Content**: PostgreSQL with full-text search or Elasticsearch
- **User Feed**: Cassandra or DynamoDB (write-optimized time-series)
- **Engagement**: Redis (real-time likes/comments counters)
- **User Graphs**: Graph DB (Neo4j) or adjacency lists in PostgreSQL
- **Search**: Elasticsearch (full-text search)

### Core Schema

#### Users Table (PostgreSQL)
```sql
CREATE TABLE users (
  user_id BIGINT PRIMARY KEY,
  username VARCHAR(255) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE,
  full_name VARCHAR(255),
  avatar_url VARCHAR(512),
  bio TEXT,
  follower_count INT DEFAULT 0,
  following_count INT DEFAULT 0,
  post_count INT DEFAULT 0,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  INDEX idx_username (username),
  INDEX idx_created_at (created_at)
);
```

#### Posts Table (PostgreSQL)
```sql
CREATE TABLE posts (
  post_id BIGINT PRIMARY KEY,
  author_id BIGINT NOT NULL,
  content TEXT NOT NULL,
  media_ids TEXT[], -- array of image/video IDs
  visibility VARCHAR(50), -- public, friends, private
  like_count INT DEFAULT 0,
  comment_count INT DEFAULT 0,
  share_count INT DEFAULT 0,
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP,
  deleted_at TIMESTAMP NULL,
  FOREIGN KEY (author_id) REFERENCES users(user_id),
  INDEX idx_author_created (author_id, created_at DESC),
  INDEX idx_created_at (created_at DESC)
) PARTITION BY RANGE (YEAR(created_at));

-- Full-text search index
CREATE INDEX idx_content_fts ON posts USING GIN (to_tsvector('english', content));
```

#### Engagement Tables (PostgreSQL)
```sql
CREATE TABLE likes (
  like_id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL,
  post_id BIGINT NOT NULL,
  created_at TIMESTAMP,
  UNIQUE(user_id, post_id),
  FOREIGN KEY (user_id) REFERENCES users(user_id),
  FOREIGN KEY (post_id) REFERENCES posts(post_id),
  INDEX idx_post_created (post_id, created_at)
) PARTITION BY RANGE (YEAR(created_at));

CREATE TABLE comments (
  comment_id BIGINT PRIMARY KEY,
  post_id BIGINT NOT NULL,
  author_id BIGINT NOT NULL,
  content TEXT NOT NULL,
  like_count INT DEFAULT 0,
  created_at TIMESTAMP,
  FOREIGN KEY (post_id) REFERENCES posts(post_id),
  FOREIGN KEY (author_id) REFERENCES users(user_id),
  INDEX idx_post_created (post_id, created_at DESC)
) PARTITION BY RANGE (YEAR(created_at));
```

#### User Graph (Followers) - PostgreSQL
```sql
CREATE TABLE followers (
  user_id BIGINT NOT NULL,
  follower_id BIGINT NOT NULL,
  created_at TIMESTAMP,
  PRIMARY KEY (user_id, follower_id),
  FOREIGN KEY (user_id) REFERENCES users(user_id),
  FOREIGN KEY (follower_id) REFERENCES users(user_id),
  INDEX idx_follower_id (follower_id)
);
```

#### User Feed (Cassandra - Denormalized)

```
# Cassandra Table: User Feed
CREATE TABLE user_feeds (
  user_id BIGINT,
  date DATE,
  post_id BIGINT,
  author_id BIGINT,
  content TEXT,
  like_count INT,
  comment_count INT,
  created_at TIMESTAMP,

  PRIMARY KEY ((user_id, date), created_at)
) WITH CLUSTERING ORDER BY (created_at DESC)
AND caching = {'keys': 'ALL', 'rows_per_partition': '100'};

# Index for recency
CREATE INDEX ON user_feeds(author_id);

# Materialized View for trending posts
CREATE MATERIALIZED VIEW trending_posts AS
  SELECT like_count, post_id, author_id, created_at
  FROM user_feeds
  WHERE created_at > NOW() - INTERVAL '24 hours'
  PRIMARY KEY (like_count, post_id)
  WITH CLUSTERING ORDER BY (like_count DESC);
```

#### Engagement Counters (Redis - Real-time)
```
# Redis Data Structure
Hash: post:{post_id}:engagement
  - "likes": 1500
  - "comments": 200
  - "shares": 50

Set: post:{post_id}:liked_by
  - user_456
  - user_789
  - ... (limited to top 1000 for memory)

# Activity Log
Stream: activities:recent
  - timestamp
  - type (post, like, comment, follow)
  - actor_id
  - object_id
```

---

## 5. High-Level Design

### Architecture Diagram

```
┌────────────────────────────────────────────────────────────────┐
│              USERS (500M DAU, 1B total)                        │
│  Web, Mobile, Tablets, Smart Watches                           │
└────────────────┬───────────────────────────────────────────────┘
                 │
        ┌────────▼──────────────┐
        │ API Gateway / LB       │
        │ - Rate limiting       │
        │ - User routing        │
        └────────┬───────────────┘
                 │
        ┌────────┴─────────────────────────────────┐
        │                                          │
        ▼                                          ▼
    ┌──────────────┐                    ┌──────────────┐
    │Feed Service  │                    │Post Service  │
    │(Read-heavy)  │                    │(Write-heavy) │
    │100 instances │                    │50 instances  │
    └────┬─────────┘                    └────┬─────────┘
         │                                   │
    ┌────┴────────────────────┐      ┌──────▼──────────────┐
    │ Cassandra Cluster       │      │Kafka Topic          │
    │ (User Feeds)            │      │(Post Events)        │
    │ - Denormalized          │      │- 100 partitions     │
    │ - Timestamp ordered     │      │- 1M messages/sec    │
    │ - Per-user table        │      └──────┬───────────────┘
    │ - 100 nodes             │             │
    └────┬────────────────────┘      ┌──────▼──────────────┐
         │                           │Stream Processor     │
    ┌────▼──────────────┐            │(Flink / Spark)      │
    │PostgreSQL Cluster │            │- Fan-out posts      │
    │(Posts, Users)     │            │- Update feeds       │
    │- Primary + 5      │            │- Index posts        │
    │  replicas         │            │- 100 task mgrs      │
    │- 100B posts       │            └──────┬───────────────┘
    │- 1B users         │                   │
    └────┬──────────────┘       ┌───────────┼──────────────┐
         │                      │           │              │
    ┌────▼──────────────┐   ┌───▼──────┐┌──▼──────┐┌─────▼────┐
    │Elasticsearch      │   │Redis     ││Activity ││Engagement│
    │(Search)           │   │Engagement││Log      ││Counters  │
    │- 50 shards        │   │Cache     ││(Kafka)  ││(Redis)   │
    │- 100GB index      │   │          │└─────────┘└──────────┘
    └───────────────────┘   └──────────┘

┌─────────────────────────────────────────────────────────────┐
│         CACHING STRATEGY (Hierarchical)                     │
│ - CDN: Media (images, videos)                              │
│ - Redis: Engagement counters, trending posts               │
│ - Memcached: User timelines (per-user cache)               │
│ - Cassandra: Full user feed (hot storage)                  │
│ - PostgreSQL: Archive and strong consistency               │
└─────────────────────────────────────────────────────────────┘
```

### Component Table

| Component | Purpose | Tech | Scale |
|-----------|---------|------|-------|
| **Feed Service** | Fetch & rank user feed | Node.js (100) | 50k RPS |
| **Post Service** | Submit, edit, delete posts | Node.js (50) | 2k RPS |
| **User Service** | Profile, follow, unfollow | Node.js (30) | 1k RPS |
| **Message Queue** | Buffer post events | Kafka (100 partitions) | 1M events/sec |
| **Stream Processor** | Fan-out posts to followers | Flink (100 tasks) | 10k posts/sec |
| **User Feed Storage** | Denormalized feed data | Cassandra (100 nodes) | 500M DAU |
| **Post Storage** | Posts and engagement | PostgreSQL (6 nodes) | 100B posts |
| **Search Engine** | Full-text search | Elasticsearch (50 nodes) | 100G index |
| **Engagement Cache** | Real-time counters | Redis Cluster (32 shards) | 3.2M ops/sec |
| **Search Index** | Search results | Elasticsearch | 100B docs |

### Core Workflow

#### Mermaid Sequence Diagram

```mermaid
sequenceDiagram
    actor User as User (Mobile)
    participant Feed as Feed Service
    participant Cassandra as Cassandra
    participant Cache as Redis Cache
    participant Post as Post Service
    participant Kafka as Kafka
    participant Processor as Stream Processor
    participant PG as PostgreSQL

    User->>Feed: GET /feed?cursor=...
    Feed->>Cache: GET user:{user_id}:feed (if hot)
    alt Cache Hit
        Cache-->>Feed: Return cached posts (recent 100)
    else Cache Miss
        Feed->>Cassandra: SELECT from user_feeds WHERE user_id=?
        Cassandra-->>Feed: Return 20 posts with engagement data
        Feed->>Cache: SET user:{user_id}:feed (TTL: 5min)
    end
    Feed-->>User: Return feed JSON (200ms p99)

    User->>Post: POST /posts (submit new post)
    Post->>PG: INSERT INTO posts
    Post-->>User: 201 Created (50ms)
    Post->>Kafka: Publish post_created event

    Processor->>Kafka: Consume post_created
    Processor->>PG: SELECT followers WHERE user_id = author_id
    Processor->>Cassandra: Batch insert into user_feeds (for each follower)
    Processor->>Cache: INVALIDATE feed caches for followers

    User->>Post: POST /posts/{post_id}/like
    Post->>Redis: INCR post:{post_id}:engagement:likes
    Post->>Redis: SADD post:{post_id}:liked_by user_id
    Post-->>User: 200 OK (engagement counter)
    Post->>Kafka: Publish like_event (async)

    Processor->>Kafka: Consume like_event
    Processor->>PG: INSERT INTO likes (eventual consistency)
    Processor->>PG: UPDATE posts.like_count (batch every 1min)
```

#### Step-by-Step Workflow

1. **Feed Generation (Read Path)**
   - User opens feed
   - Service checks Redis cache for pre-built feed
   - If miss: Query Cassandra for user's feed (denormalized)
   - Cassandra returns 20 posts with engagement counts
   - Service enriches with author profiles (from cache)
   - Return paginated response with cursor

2. **Post Submission (Write Path)**
   - User submits post
   - Post Service validates and inserts into PostgreSQL
   - Publish post_created event to Kafka immediately
   - Return 201 to user

3. **Fan-out (Stream Processing)**
   - Stream processor consumes post_created event
   - Query PostgreSQL for user's followers (indexed)
   - For each follower: insert post into Cassandra user_feeds table
   - Invalidate Redis cache for followers
   - Emit activity_created event (for activity feed)

4. **Engagement (Likes/Comments)**
   - Like event increments Redis counter (real-time)
   - Like also saved to Kafka for eventual consistency
   - Stream processor batches and writes to PostgreSQL (1 min)
   - Post counters stay fresh via Redis, periodic sync to PG

5. **Search**
   - User searches for keywords
   - Elasticsearch returns top posts
   - Results enriched with engagement data from Redis
   - Return to user

---

## 6. Deep Dive: Critical Components

### Component 1: Cassandra User Feed Table (Denormalization)

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Denormalization** | Full post vs Reference | Full post (avoid JOIN, faster reads) |
| **Replication** | RF=2 vs RF=3 | RF=3 (99.99% availability) |
| **Partition Key** | (user_id) vs (user_id, date) | (user_id, date) (limit partition size) |
| **Clustering** | created_at DESC vs ASC | DESC (recent posts first) |
| **TTL** | 2 years vs Permanent | 2 years (reduce storage, automatic cleanup) |
| **Data Volume** | Store all vs Sample | Store all (accept 100B rows) |

**Query Optimization:**
```
SELECT * FROM user_feeds
WHERE user_id = ? AND date >= ? AND date <= ?
ORDER BY created_at DESC
LIMIT 20

Execution:
1. Partition key lookup: O(1) find user_id bucket
2. Range scan: Clustering order already DESC (no sorting needed)
3. Limit 20: Return first 20 rows
4. Total: < 5ms
```

### Component 2: Stream Processing Fan-out

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Fan-out Timing** | Synchronous vs Asynchronous | Async via Kafka (decouple from write) |
| **Follower Fetch** | Cache vs Query | Cache in Cassandra (user's follower list) |
| **Batch Size** | 100 vs 10,000 | 10,000 (reduce network calls) |
| **Parallelism** | 10 vs 100 tasks | 100 tasks (1M posts/day ÷ 100 = 10k/task/day = manageable) |
| **Ordering** | Timeline order vs Activity order | Timeline (reverse chronological) |

**Fan-out Logic:**
```python
def fan_out_post(post_event):
    post_id = post_event.post_id
    author_id = post_event.author_id
    followers = cassandra.get_followers(author_id)  # Batch query

    for follower_batch in batch(followers, 10000):
        # Prepare batch insert for all followers
        inserts = []
        for follower_id in follower_batch:
            inserts.append({
                'user_id': follower_id,
                'date': today,
                'post_id': post_id,
                'author_id': author_id,
                'content': post_event.content,
                'created_at': post_event.created_at
            })

        cassandra.batch_insert(inserts)  # Single batch write

        # Invalidate cache
        redis.delete(f"user:{follower_id}:feed")

# Latency: 10M followers × 10k batch size = 1,000 batches = 100 sec (but parallelized with 100 tasks = 1 sec)
```

### Component 3: Redis Engagement Counter Management

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Counter Type** | Real-time vs Eventual | Hybrid: real-time in Redis, periodic sync to PG |
| **Sync Frequency** | Every like vs Batch | Batch every 1 minute (reduce PG load) |
| **Data Loss** | Acceptable vs Not | Acceptable (< 1 min of likes lost on crash) |
| **Memory Management** | Keep all vs Evict | Keep hot 100M posts, evict cold ones |
| **Liked-by List** | Keep all users vs Limit | Keep top 1000 (for UI display) |

**Implementation:**
```python
def like_post(user_id, post_id):
    # Real-time update in Redis
    likes = redis.incr(f"post:{post_id}:engagement:likes")
    redis.sadd(f"post:{post_id}:liked_by", user_id)

    # Publish event for eventual consistency
    kafka.publish({
        'type': 'like',
        'user_id': user_id,
        'post_id': post_id,
        'timestamp': now()
    })

    return {'likes': likes}

# Background job (every 1 min):
def sync_engagement_to_db():
    posts_with_updates = redis.keys('post:*:engagement:likes')
    for post_key in posts_with_updates:
        post_id = extract_id(post_key)
        likes = redis.get(post_key)

        postgresql.update(f"UPDATE posts SET like_count = {likes} WHERE post_id = {post_id}")
```

---

## 7. Scalability & Performance

### Scaling Per Layer

#### Feed Service (100 instances)
- **RPS per instance**: 500
- **Total capacity**: 50k RPS
- **Memory**: 32GB (Redis hot data)
- **Latency**: <200ms p99

#### Cassandra (100 nodes)
- **Throughput**: 500M users × 20 reads/day ÷ 86,400s = 115k reads/sec
- **Replication**: RF=3 (3 copies distributed)
- **Node capacity**: 115k RPS ÷ 100 nodes = 1.15k RPS/node
- **Storage**: 500M DAU × 20 posts × 5KB = 50 TB (with RF=3 = 150 TB)

#### PostgreSQL (6 nodes)
- **Reads**: 50k RPS → 1 primary, 5 replicas (10k RPS each)
- **Writes**: 1.2k RPS post submissions + engagement sync
- **Storage**: 100B posts × 5KB = 500 TB

#### Kafka Message Queue
- **Partitions**: 100 (1M posts/day = 11.6 RPS, but burst to 1k RPS)
- **Brokers**: 12
- **Retention**: 7 days (for replay)

### Optimization Strategies

**Feed Cache Strategy:**
```
Tiered Caching:
1. Redis: Top 500M DAU (active) × 100KB each = 50TB (expensive)
   Alternative: Keep last 100 posts per user = 500M × 100 × 500B = 25TB

2. Memcached: Top 100M DAU × 1MB (detailed timeline) = 100TB
   TTL: 5 minutes

3. Cassandra: Full feed (all users, all posts)
   TTL: 2 years

Query Path:
  1. Check Redis (1ms hit or 10ms miss)
  2. Check Memcached (5ms hit, 20ms miss)
  3. Query Cassandra (100ms, then cache result)
  4. Return to user

Hit rates:
  - Redis: 5% (only recently active users)
  - Memcached: 50% (active users in past 24h)
  - Cassandra: 100% (always have the data)
```

**Engagement Batching:**
```
Old approach: Write every like to PostgreSQL immediately
  - 10k likes/sec × 200 bytes = 2 Mbps to DB
  - 10k SQL writes/sec (expensive)

Better approach: Batch in Redis, sync every 60s
  - Redis INCR: microsecond
  - Batch update: 1 SQL per 60 posts = 160 SQLs/sec
  - 60x reduction in DB load

Latency impact: 60sec eventual consistency (acceptable)
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Mitigation

| Failure | Impact | Detection | Recovery |
|---------|--------|-----------|----------|
| **Feed Service Down** | Users can't view feed | Health check <10s | Scale up new instances |
| **Cassandra Node Fails** | 1/100 nodes down, RF=3 → 2 replicas | Gossip protocol <1s | Rebalance cluster (auto) |
| **PostgreSQL Replica Lag** | Stale engagement counts | Lag monitor >1s | Use primary for reads |
| **Kafka Broker Down** | 1/12 brokers down (RF=3 → 2 replicas) | ISR shrinks | Elect new leader <5s |
| **Redis Eviction** | Old posts removed from cache | Memory threshold >90% | Accept slower reads |
| **Network Partition** | Split-brain scenario | Quorum voting | Minority partition RO |
| **Elasticsearch Shard Fails** | Search results incomplete | Replica compensates | Rebalance shards |

### Data Durability

| Component | Durability | RPO | RTO |
|-----------|-----------|-----|-----|
| **Posts (PG)** | 99.99999% (11-9s, sync replicas) | 0 | <5 min |
| **Feeds (Cassandra)** | 99.999% (RF=3) | <1 min | <1 min |
| **Engagement (Redis)** | 95% (can lose < 1 min) | <1 min | immediate |
| **Engagement (PG)** | 99.9999% (async sync) | 1 min | <5 min |

---

## 9. Monitoring & Observability

### Key Metrics Table

| Category | Metric | Threshold | Alert |
|----------|--------|-----------|-------|
| **Latency** | Feed fetch p99 | <200ms | >300ms for 2min |
| | Post submission | <50ms p99 | >100ms for 1min |
| | Engagement (like) | <100ms p99 | >200ms for 1min |
| **Throughput** | Feed requests/sec | 115k | >130k (overload) |
| | Post submissions/sec | 1.2k | >1.5k (overload) |
| | Engagement/sec | 13k | >15k (overload) |
| **Cache** | Redis hit rate | >80% | <70% for 5min |
| | Cassandra read latency | <100ms | >200ms for 5min |
| **Consistency** | PG engagement lag | <1 min | >5 min for 5min |
| | Feed stale data | <10 sec | >30 sec for 1min |

### Logging & Tracing

**Feed Request Log:**
```json
{
  "timestamp": "2026-03-17T14:32:45.123Z",
  "user_id": "user_123",
  "request_type": "feed_fetch",
  "posts_returned": 20,
  "total_posts_in_feed": 5000,
  "latency_ms": 185,
  "cache_hit": true,
  "cache_source": "cassandra",
  "engagement_data_age_sec": 5,
  "trace_id": "trace_xyz"
}
```

---

## 10. Trade-offs & Alternatives

| Decision | Chosen | Alternative | Rationale |
|----------|--------|-------------|-----------|
| **Feed Storage** | Cassandra (denormalized) | PostgreSQL (normalized) | Cassandra: faster reads; PG: better consistency |
| **Fan-out Timing** | Async (Kafka) | Sync (immediate) | Async: faster writes, decoupled; Sync: simpler but slower |
| **Engagement** | Redis cache + PG sync | Real-time PG writes | Cache: 100x faster; PG: consistent but slower |
| **Feed Ranking** | Chronological + algorithmic | Pure algorithmic | Hybrid: simpler + some ML |
| **Search Engine** | Elasticsearch | PostgreSQL full-text | ES: faster aggregations; PG: simpler setup |
| **Friend Feed Type** | Separate table | Filter main feed | Separate: faster queries; Filter: less storage |

---

## 11. Summary

This newsfeed system serves 500M DAU with <200ms p99 latency using a denormalized Cassandra feed table per user, asynchronous fan-out via Kafka/Flink stream processors, and Redis-cached engagement counters. The architecture separates read (Cassandra) and write (PostgreSQL) paths for optimization, with eventual consistency (1-10 seconds) and 99.9% availability. Scalability is achieved through horizontal scaling at every layer (100 feed servers, 100 Cassandra nodes, Kafka partitioning) with automatic failover. The system handles 100M posts/day with 10B feed requests/day and 13k engagement operations/sec through careful cache layering and batch processing.

---

## 12. References

- "Scaling Memcache at Facebook": https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala
- "The Instagram Database Story": https://instagram-engineering.com/
- "Timeline Architecture": https://www.slideshare.net/jaehun1/linkedin-system-design
- Cassandra Data Model: https://cassandra.apache.org/doc/latest/cassandra/data_modeling/
- "Denormalization in Distributed Systems": https://dataintensive.dev/
- "Real-Time Event Processing": https://kafka.apache.org/
- Apache Flink: https://flink.apache.org/
- "Designing Event Sourcing Architecture": https://martinfowler.com/eaaDev/EventSourcing.html
