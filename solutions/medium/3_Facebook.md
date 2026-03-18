# System Design: Facebook

## 1. Requirements Clarification

### Functional Requirements
1. **User Profiles**: Create, edit, view user profiles with basic info
2. **Friend Requests**: Send, accept, reject friend requests
3. **Friends List**: Manage connections, view friends
4. **Posts**: Create, edit, delete text and link posts
5. **Engagement**: Like, comment on posts
6. **News Feed**: Personalized feed of friends' posts
7. **Search**: Search users by name, find friends
8. **Notifications**: Real-time notifications (friend requests, likes, comments)
9. **Groups**: Create, join, post in groups (basic)

### Non-Functional Requirements
- **Availability**: 99.99% uptime
- **Latency**: Feed <1s, Friend requests <500ms, Search <1s
- **Scalability**: 3B+ users, 1.9B+ DAU
- **Consistency**: Eventually consistent for feed, strong for user data
- **Data Durability**: 99.9999%

### Out of Scope
- Video streaming (assume CDN)
- Advanced recommendation ML
- Ads/monetization
- Payments
- Marketplace features
- Detailed privacy controls

---

## 2. Back-of-the-Envelope Estimation

### Scale
- **Total Users**: 3 billion
- **Daily Active Users (DAU)**: 1.9 billion
- **Average friends per user**: 150
- **Posts per day**: 1.5 billion (0.8 per DAU)
- **Requests per second**:
  - Feed reads: 100K RPS
  - Engagement (likes, comments): 50K RPS
  - Posts: 20K RPS
  - Friend operations: 10K RPS
  - Total: ~200K RPS peak

### Storage

#### Posts Storage
- **Posts/day**: 1.5B × 500 bytes (text, metadata) = 750 GB/day
- **1-year retention**: 750 GB × 365 = 274 TB
- **Replication (3x)**: 822 TB

#### User Data
- **3B users × 2 KB (profile, friends list)**: 6 TB

#### Engagement (Likes/Comments)
- **Likes/day**: 20B × 30 bytes = 600 GB/day
- **Comments/day**: 5B × 200 bytes = 1 TB/day
- **Total engagement/day**: 1.6 TB/day
- **1-year**: 584 TB

#### Total Primary Storage
- Posts: 274 TB
- Engagement: 584 TB
- Users: 6 TB
- **Total**: ~900 TB
- **With replication (3x)**: 2.7 PB

### Bandwidth
- **Outbound**: 1.9B DAU × 50 posts/day × 500 bytes = 47.5 PB/day
  - Peak: 47.5 PB / 86400s = 546 Gbps (compressed)
- **Inbound**: 200K RPS × 500 bytes = 100 MB/s

### Cache
- **Hot feed cache**: 1M active users × 100 posts × 1 KB = 100 TB (too large)
- **Practical**: 100M hot users × 20 posts × 500 bytes = 1 TB
- **User cache**: 1B active users × 2 KB = 2 TB

---

## 3. API Design

### REST Endpoints

#### User Profile
```
GET /api/v1/users/{user_id}
Response:
{
  "user_id": "user_123",
  "username": "john_doe",
  "full_name": "John Doe",
  "profile_picture_url": "...",
  "bio": "Software engineer, coffee lover",
  "friend_count": 250,
  "created_at": "2020-01-15T00:00:00Z"
}

PUT /api/v1/users/{user_id}
{ "bio": "Updated bio", "profile_picture_url": "..." }
```

#### Friend Operations
```
POST /api/v1/users/{user_id}/friend-requests
{ "to_user_id": "user_456" }

GET /api/v1/users/{user_id}/friend-requests?pending=true&limit=20
Response:
{
  "requests": [
    {
      "request_id": "req_123",
      "from_user": { "user_id": "user_456", "name": "Jane Smith" },
      "created_at": "2026-03-17T10:30:00Z"
    }
  ]
}

POST /api/v1/friend-requests/{request_id}/accept
POST /api/v1/friend-requests/{request_id}/reject
```

#### Posts
```
POST /api/v1/posts
{
  "text": "Just finished a great book!",
  "link_url": "https://example.com/article",
  "link_title": "Amazing Article",
  "privacy": "PUBLIC|FRIENDS|PRIVATE"
}

GET /api/v1/posts/{post_id}
Response:
{
  "post_id": "post_789",
  "author_id": "user_123",
  "author": { "user_id": "user_123", "name": "John Doe" },
  "text": "Just finished a great book!",
  "link_url": "...",
  "created_at": "2026-03-17T10:30:00Z",
  "likes": 150,
  "comments": 25,
  "liked_by_me": false,
  "comments": [
    {
      "comment_id": "comment_123",
      "author_id": "user_456",
      "text": "Awesome!",
      "created_at": "2026-03-17T10:35:00Z",
      "likes": 10
    }
  ]
}

DELETE /api/v1/posts/{post_id}
```

#### News Feed
```
GET /api/v1/feed?limit=20&cursor=<cursor>
Response:
{
  "posts": [
    { /* post object */ },
    ...
  ],
  "next_cursor": "cursor_abc123"
}
```

#### Engagement
```
POST /api/v1/posts/{post_id}/like
DELETE /api/v1/posts/{post_id}/like

POST /api/v1/posts/{post_id}/comments
{ "text": "Great post!" }

GET /api/v1/posts/{post_id}/comments?limit=20
```

#### Search
```
GET /api/v1/search/users?q=john&limit=20
GET /api/v1/search/posts?q=coffee&limit=20&filter=latest|top

Response:
{
  "results": [
    {
      "type": "user",
      "user_id": "user_123",
      "name": "John Doe",
      "friend_count": 250
    }
  ]
}
```

---

## 4. Data Model / Schema Design

### Database Choice Justification
- **Primary DB**: PostgreSQL (users, friend relationships, strong consistency)
- **Timeline DB**: Cassandra (posts, timeline feed, write-optimized)
- **Cache**: Redis (feed cache, user profiles, hot data)
- **Search**: Elasticsearch (full-text search on posts)
- **Graph DB**: Neo4j optional (friend recommendations using collaborative filtering)

### Schema Design

#### Users Table (PostgreSQL)
```sql
CREATE TABLE users (
  user_id BIGINT PRIMARY KEY,
  username VARCHAR(100) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  full_name VARCHAR(255),
  bio TEXT,
  profile_picture_url VARCHAR(500),
  friend_count INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_username ON users(username);
```

#### Friends Table (PostgreSQL)
```sql
CREATE TABLE friendships (
  user_id BIGINT,
  friend_id BIGINT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (user_id, friend_id)
);

CREATE INDEX idx_friendships_friend_id ON friendships(friend_id);
```

#### Friend Requests Table (PostgreSQL)
```sql
CREATE TABLE friend_requests (
  request_id BIGINT PRIMARY KEY,
  from_user_id BIGINT NOT NULL REFERENCES users(user_id),
  to_user_id BIGINT NOT NULL REFERENCES users(user_id),
  status VARCHAR(20) DEFAULT 'PENDING',  -- PENDING, ACCEPTED, REJECTED
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(from_user_id, to_user_id)
);

CREATE INDEX idx_friend_requests_to_user ON friend_requests(to_user_id, status);
```

#### Posts Table (Cassandra)
```sql
CREATE TABLE posts (
  post_id BIGINT PRIMARY KEY,
  author_id BIGINT,
  text TEXT,
  link_url VARCHAR(500),
  link_title VARCHAR(255),
  privacy VARCHAR(20),  -- PUBLIC, FRIENDS, PRIVATE
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  like_count INT DEFAULT 0,
  comment_count INT DEFAULT 0
) WITH CLUSTERING ORDER BY (created_at DESC);

CREATE INDEX idx_posts_author_id ON posts(author_id);
CREATE INDEX idx_posts_created_at ON posts(created_at);
```

#### User Feed (Timeline) - Cassandra
```sql
CREATE TABLE user_timeline (
  user_id BIGINT,
  post_id BIGINT,
  author_id BIGINT,
  created_at TIMESTAMP,
  PRIMARY KEY ((user_id), created_at, post_id)
) WITH CLUSTERING ORDER BY (created_at DESC);

CREATE INDEX idx_timeline_author_id ON user_timeline(author_id);
```

#### Comments Table (Cassandra)
```sql
CREATE TABLE comments (
  post_id BIGINT,
  comment_id BIGINT,
  author_id BIGINT,
  text TEXT,
  created_at TIMESTAMP,
  like_count INT DEFAULT 0,
  PRIMARY KEY ((post_id), created_at, comment_id)
) WITH CLUSTERING ORDER BY (created_at DESC);
```

#### Likes Table (Cassandra)
```sql
CREATE TABLE likes (
  post_id BIGINT,
  user_id BIGINT,
  created_at TIMESTAMP,
  PRIMARY KEY ((post_id), user_id, created_at)
);

CREATE INDEX idx_likes_user_id ON likes(user_id);
```

#### Notifications Table (Cassandra + Redis)
```sql
CREATE TABLE notifications (
  user_id BIGINT,
  notification_id BIGINT,
  actor_id BIGINT,
  type VARCHAR(50),  -- LIKE, COMMENT, FRIEND_REQUEST, POST
  related_id BIGINT,  -- post_id, comment_id, or request_id
  created_at TIMESTAMP,
  read_at TIMESTAMP,
  PRIMARY KEY ((user_id), created_at, notification_id)
) WITH CLUSTERING ORDER BY (created_at DESC)
   AND default_time_to_live = 2592000;  -- 30 days TTL
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────────┐
│         Clients (Web/Mobile/API)                    │
└──────────────┬──────────────────────────────────────┘
               │
        ┌──────▼────────┐
        │ Load Balancer │ (AWS ALB)
        └──────┬────────┘
               │
    ┌──────────┼──────────┐
    │          │          │
 ┌──▼──┐   ┌──▼──┐   ┌──▼───┐
 │API-1│   │API-2│   │API-N │ (Stateless, auto-scaled)
 └──┬──┘   └──┬──┘   └──┬───┘
    │         │        │
    └─────────┼────────┘
              │
    ┌─────────▼───────────┐
    │ Service Layer       │
    │ - Feed Service      │
    │ - Post Service      │
    │ - Friend Service    │
    │ - Search Service    │
    │ - Notification Svc  │
    └─────┬───────────────┘
          │
    ┌─────┴──────────────┬─────────────┬──────────┬──────────┐
    │                    │             │          │          │
┌───▼──┐        ┌────────▼──┐  ┌──────▼──┐  ┌──▼───────┐┌───▼────┐
│Redis │        │PostgreSQL  │  │Cassandra│  │Elasticse ││RabbitMQ/
│Cache │        │(Users,     │  │(Posts,  │  │arch      ││Kafka
│      │        │Friends,    │  │Timeline)│  │          ││
└──────┘        │Requests)   │  │         │  │          ││
                └────────────┘  └─────────┘  └──────────┘└────────┘
                       │
                ┌──────▼──────┐
                │Replication  │
                │(RTO: 10min) │
                └─────────────┘
                       │
        ┌──────────────┼────────────────┐
        │              │                │
   ┌────▼────┐  ┌─────▼────┐  ┌───────▼─┐
   │Processor │  │Analytics │  │Real-time│
   │Fanout    │  │Service   │  │Notif    │
   └──────────┘  └──────────┘  └─────────┘
```

### Component Table

| Component | Purpose | Technology | Throughput |
|-----------|---------|-----------|-----------|
| **Load Balancer** | Distribute traffic | AWS ALB | 200K+ concurrent |
| **API Gateway** | Authentication, rate limit | NGINX / Kong | 200K RPS |
| **Feed Service** | Fanout timeline | Go / Node.js | 100K RPS |
| **Post Service** | Create, retrieve posts | Go | 20K RPS |
| **Friend Service** | Friend operations | Go | 10K RPS |
| **Search Service** | Search posts, users | Go | 20K RPS |
| **Notification Service** | Real-time notifications | Go + WebSocket | 50K RPS |
| **Cache Layer** | Hot data caching | Redis Cluster | 3 TB |
| **User DB** | Users, friends, requests | PostgreSQL (sharded) | 100K RPS |
| **Timeline DB** | Posts, timeline | Cassandra | 100K RPS |
| **Search Index** | Full-text search | Elasticsearch | 20K RPS |
| **Message Queue** | Event streaming | Kafka / RabbitMQ | 200K msg/s |
| **Notifications DB** | User notifications | Cassandra | 50K RPS |

### Core Workflow - Feed Generation with Sequence Diagram

#### Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant User as User Client
    participant LB as Load Balancer
    participant API as API Gateway
    participant Feed as Feed Service
    participant Cache as Redis
    participant PG as PostgreSQL
    participant Cassandra as Cassandra

    User->>LB: GET /api/v1/feed?limit=20
    LB->>API: Forward request
    API->>Feed: Get feed (user_id=123, limit=20)

    Feed->>Cache: GET feed:123
    alt Cache Hit
        Cache-->>Feed: 20 post_ids (30ms)
    else Cache Miss
        Feed->>PG: SELECT friend_id FROM friendships WHERE user_id=123
        PG-->>Feed: [friend1, friend2, ...] (80ms)

        Feed->>Cassandra: SELECT post_id FROM user_timeline WHERE user_id IN (...) LIMIT 100
        Cassandra-->>Feed: Post_ids (150ms)

        Feed->>Cache: SET feed:123 (20 posts, TTL=5min)
    end

    Feed->>Cassandra: Batch fetch post details
    Cassandra-->>Feed: Posts with like/comment counts (100ms)

    Feed->>Cache: Get user_names for rendering
    Cache-->>Feed: User info or miss

    Feed->>PG: Batch fetch author user info for missing users (50ms)
    PG-->>Feed: Author profiles

    Feed->>API: Return 20 posts with engagement
    API->>User: JSON response (total: ~350ms)
```

#### Step-by-Step Workflow

1. **User requests feed**:
   - Client sends `GET /api/v1/feed?limit=20&cursor=<cursor>`
   - Load balancer routes to API server

2. **Check cache**:
   - Redis: `GET feed:{user_id}` (TTL=5 min)
   - If hit, return cached post IDs (~30ms)

3. **Query friends list** (cache miss):
   - PostgreSQL: `SELECT friend_id FROM friendships WHERE user_id=?`
   - Get list of friends (~80ms)

4. **Fetch posts from timeline**:
   - Cassandra: `SELECT post_id FROM user_timeline WHERE user_id IN (...) LIMIT 100`
   - Cassandra returns post IDs in reverse chronological order (~150ms)

5. **Fetch post details**:
   - Batch query Cassandra for post text, links, like/comment counts
   - ~100ms for all data

6. **Fetch author info**:
   - Cache hit for most authors → ~20ms
   - Cache miss → PostgreSQL batch query → ~50ms

7. **Cache result**:
   - Store feed in Redis with 5-minute TTL
   - Return top 20 posts

8. **Return to client**:
   - Serialize JSON with pagination cursor
   - Total latency: ~350ms (p99)

---

## 6. Deep Dive

### Component 1: Friend Request & Acceptance Flow

#### Problem
- Friend requests need to be stored, retrieved, and managed
- Accepting/rejecting should update both users' friend lists
- Must maintain consistency

#### Solution: Two-Phase Commit with Rollback

```python
def send_friend_request(from_user_id, to_user_id):
    """Create friend request"""
    request_id = generate_id()

    # Insert into friend_requests table
    postgres.execute(
        """INSERT INTO friend_requests
           (request_id, from_user_id, to_user_id, status, created_at)
           VALUES (?, ?, ?, 'PENDING', now())""",
        (request_id, from_user_id, to_user_id)
    )

    # Emit event for notification
    kafka.produce('friend-events', {
        'event': 'friend_request_sent',
        'from_user_id': from_user_id,
        'to_user_id': to_user_id,
        'request_id': request_id
    })

    return request_id

def accept_friend_request(request_id):
    """Accept friend request and create bidirectional friendship"""
    # Get request details
    request = postgres.query("SELECT * FROM friend_requests WHERE request_id=?", (request_id,))
    from_user_id, to_user_id = request.from_user_id, request.to_user_id

    try:
        # Start transaction
        with postgres.transaction():
            # 1. Update request status
            postgres.execute(
                "UPDATE friend_requests SET status='ACCEPTED' WHERE request_id=?",
                (request_id,)
            )

            # 2. Insert friendship both ways
            postgres.execute(
                "INSERT INTO friendships (user_id, friend_id, created_at) VALUES (?, ?, now())",
                (from_user_id, to_user_id)
            )
            postgres.execute(
                "INSERT INTO friendships (user_id, friend_id, created_at) VALUES (?, ?, now())",
                (to_user_id, from_user_id)
            )

            # 3. Update friend counts
            postgres.execute("UPDATE users SET friend_count = friend_count + 1 WHERE user_id=?", (from_user_id,))
            postgres.execute("UPDATE users SET friend_count = friend_count + 1 WHERE user_id=?", (to_user_id,))

        # 4. Invalidate caches
        redis.delete(f"friends:{from_user_id}")
        redis.delete(f"friends:{to_user_id}")
        redis.delete(f"feed:{from_user_id}")
        redis.delete(f"feed:{to_user_id}")

        # 5. Emit event
        kafka.produce('friend-events', {
            'event': 'friend_request_accepted',
            'from_user_id': from_user_id,
            'to_user_id': to_user_id
        })

        return True

    except Exception as e:
        # Rollback happens automatically in transaction
        logging.error(f"Failed to accept friend request: {e}")
        return False
```

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **ACID Transaction** | Atomicity guaranteed, no partial updates | Slower writes, locks required |
| **Saga Pattern** | Distributed, no locks | Complex failure handling, eventual consistency |
| **Eventual Consistency** | Fast writes | Risk of inconsistency, complex recovery |
| **2PC with Rollback** | Consistent, handles failures | Slower, requires careful implementation |

---

### Component 2: Timeline Fanout (Push vs Pull)

#### Problem
- When user posts, need to deliver to followers' feeds
- User with 1M followers: fanout to 1M timeline entries
- Regular user with 100 followers: cheap fanout

#### Solution: Hybrid with Threshold

```python
def create_post(author_id, text, link_url, privacy):
    """Create post and fanout to followers"""
    post_id = generate_id()

    # 1. Write post to Cassandra
    cassandra.execute(
        """INSERT INTO posts
           (post_id, author_id, text, link_url, privacy, created_at)
           VALUES (?, ?, ?, ?, ?, ?)""",
        (post_id, author_id, text, link_url, privacy, datetime.now())
    )

    # 2. Get follower count
    follower_count = postgres.query_one(
        "SELECT COUNT(*) FROM friendships WHERE user_id=?",
        (author_id,)
    ).count

    # 3. Fanout based on follower count
    if follower_count < 10_000:
        # Small fanout: synchronous
        fanout_to_followers(author_id, post_id)
    else:
        # Large fanout: asynchronous via Kafka
        kafka.produce('post-events', {
            'event': 'post_created',
            'author_id': author_id,
            'post_id': post_id,
            'privacy': privacy
        })

    return post_id

def fanout_to_followers(author_id, post_id):
    """Push post to all followers' timelines"""
    # Get all followers
    followers = postgres.query(
        "SELECT user_id FROM friendships WHERE friend_id=?",
        (author_id,)
    )

    # Batch write to Cassandra
    with cassandra.batch():
        for follower in followers:
            cassandra.execute(
                """INSERT INTO user_timeline
                   (user_id, post_id, author_id, created_at)
                   VALUES (?, ?, ?, ?)""",
                (follower.user_id, post_id, author_id, datetime.now())
            )

    # Invalidate feed caches
    for follower in followers:
        redis.delete(f"feed:{follower.user_id}")
```

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Push (Fanout on Write)** | Fast reads (30ms) | Write amplification, celebrities kill system |
| **Pull** | No write amp | Slow reads (500ms+), expensive joins |
| **Hybrid** | Balanced (350ms read, manageable write) | More complex logic |
| **Fan-out Service** | Decouples from post creation | Extra infra, eventual consistency |

---

### Component 3: Notification System (Real-time Delivery)

#### Problem
- Billions of notifications daily (likes, comments, friend requests)
- Users expect real-time push
- Must handle spikes (celebrity posts get millions of likes instantly)

#### Solution: Kafka + WebSocket + Fallback

```
When user1 likes user2's post:
1. Write like to Cassandra (durable)
2. Emit event to Kafka topic:notifications
3. Notification Service consumes event
4. If user2 is online (WebSocket), push immediately
5. If offline, store in Cassandra and deliver on next login
```

#### Implementation
```python
# When like is created:
def like_post(user_id, post_id):
    cassandra.execute(
        "INSERT INTO likes (post_id, user_id, created_at) VALUES (?, ?, ?)",
        (post_id, user_id, datetime.now())
    )

    # Get post author
    post = cassandra.query_one("SELECT author_id FROM posts WHERE post_id=?", (post_id,))
    author_id = post.author_id

    # Don't notify if user liked their own post
    if user_id == author_id:
        return

    # Emit notification event
    kafka.produce('notifications', {
        'event': 'like',
        'actor_id': user_id,
        'target_user_id': author_id,
        'post_id': post_id,
        'timestamp': datetime.now().isoformat()
    })

# Notification Service (Kafka Consumer):
def process_notification(event):
    notification_id = generate_id()
    target_user_id = event['target_user_id']
    actor_id = event['actor_id']
    post_id = event['post_id']

    # Store notification in Cassandra (durable)
    cassandra.execute(
        """INSERT INTO notifications
           (user_id, notification_id, actor_id, type, related_id, created_at)
           VALUES (?, ?, ?, ?, ?, ?)""",
        (target_user_id, notification_id, actor_id, 'LIKE', post_id, datetime.now())
    )

    # Try to push to user if online
    if is_user_online(target_user_id):
        websocket_push(target_user_id, {
            'type': 'notification',
            'id': notification_id,
            'actor': get_user(actor_id),
            'event': 'like',
            'post_id': post_id
        })
    # Otherwise, user will fetch on next login via GET /notifications
```

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Push (WebSocket)** | Real-time, instant | Connections per server limited, connection overhead |
| **Pull (Poll)** | Simple, scalable | Latency, higher read load |
| **Kafka + WebSocket** | Real-time for online, durable for offline | More complex, operational burden |
| **FCM/SNS** | Simple, native mobile | Vendor lock-in, extra cost |

---

## 7. Scalability & Performance

### Scaling Per Layer

#### API Layer
- **Servers**: 100-200 API servers
- **Auto-scale**: CPU > 70%
- **Capacity**: 200K RPS with 2-core servers

#### Cache Layer (Redis Cluster)
- **Nodes**: 64 nodes (sharding by user_id)
- **Capacity**: 5 TB (80 GB per node)
- **Replication**: RF=2
- **Eviction**: LRU

#### Database Layer

**PostgreSQL** (Users, Friends):
- **Sharding**: 256 shards by user_id
- **Read replicas**: 3 per shard
- **Scaling**: Add shards on demand (consistent hashing)

**Cassandra** (Posts, Timeline):
- **Ring**: 512 nodes across 5 data centers
- **Replication Factor**: 3
- **Write quorum**: 2 (fast writes)
- **Read quorum**: 1 (fast reads)

**Elasticsearch** (Search):
- **Shards**: 20 shards per index
- **Replicas**: 2
- **Indices**: Monthly (auto-create)

### Query Optimization

#### Timeline Query (Optimized)
```sql
-- Using Cassandra denormalization:
CREATE TABLE user_timeline (
  user_id BIGINT,
  created_at TIMESTAMP,
  post_id BIGINT,
  author_id BIGINT,
  PRIMARY KEY ((user_id), created_at, post_id)
) WITH CLUSTERING ORDER BY (created_at DESC);

-- Query:
SELECT post_id, author_id FROM user_timeline
WHERE user_id=? ORDER BY created_at DESC LIMIT 20;
-- Performance: O(1) partition lookup + O(20) scan = ~150ms
```

#### Friend List Query
```sql
-- Denormalized in PostgreSQL:
CREATE TABLE friendships (
  user_id BIGINT,
  friend_id BIGINT,
  created_at TIMESTAMP,
  PRIMARY KEY (user_id, friend_id)
);

CREATE INDEX idx_friendships_friend_id ON friendships(friend_id);

-- Query:
SELECT friend_id FROM friendships WHERE user_id=? LIMIT 100;
-- Performance: Index scan, ~50ms
```

### Caching Strategy

#### Multi-Level Caching
```
1. Browser cache (30 days, static assets)
2. CDN cache (24 hours, profile pictures)
3. Redis cache (5-60 min, feed, friends, user profiles)
4. Database (disk)
```

#### Cache Invalidation
```python
def handle_post_engagement(event):
    """Update post engagement count and invalidate cache"""
    post_id = event['post_id']

    # Update post stats in Cassandra
    cassandra.execute(
        "UPDATE posts SET like_count = like_count + 1 WHERE post_id=?",
        (post_id,)
    )

    # Invalidate post cache
    redis.delete(f"post:{post_id}")

    # Invalidate feed caches for all followers of post author
    author = cassandra.query_one("SELECT author_id FROM posts WHERE post_id=?", (post_id,))
    followers = postgres.query(
        "SELECT user_id FROM friendships WHERE friend_id=?",
        (author.author_id,)
    )
    for follower in followers:
        redis.delete(f"feed:{follower.user_id}")
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|-----------|
| **API server down** | None (load balancer redirects) | Health check every 1s |
| **Redis node fails** | Feed cache miss, fallback to DB | Replication RF=2 |
| **PostgreSQL shard fails** | Brief write unavailability | Failover replica (10-30s RTO) |
| **Cassandra node fails** | None (RF=3, quorum=2) | Self-healing |
| **Entire data center fails** | ~30s downtime | Failover to standby DC |
| **Kafka fails** | Fanout delayed | Broker replication RF=3 |
| **Elasticsearch fails** | Search unavailable | Fallback to tag-based filtering |

### Durability & Consistency

#### Post Creation Durability
```
1. Write to Cassandra (RF=3) → durable after 2 replicas ACK
2. Return to user
3. Async: Fanout via Kafka, index in Elasticsearch

Durability: 99.9999%
Consistency: Strong for post creation, eventual for timeline
```

#### Friend Relationship Consistency
```
ACID transaction in PostgreSQL:
- Insert friend_request record
- Accept request: update status + insert 2 friendship records + update friend counts
- All-or-nothing: consistent state guaranteed
```

### Availability Targets

| Component | Availability | RTO | RPO |
|-----------|--------------|-----|-----|
| **API Servers** | 99.99% | <10s | N/A |
| **PostgreSQL** | 99.99% | <30s (failover) | <1s |
| **Cassandra** | 99.999% | <5min (self-heal) | 0 (RF=3) |
| **Redis** | 99.9% | <1min | <1min |
| **Overall System** | 99.99% | <30s | <1s |

---

## 9. Monitoring & Observability

### Key Metrics Table

| Metric | Target | Alert Threshold | Tool |
|--------|--------|-----------------|------|
| **Feed Latency (p99)** | <500ms | >1s | Prometheus + Grafana |
| **Post Creation Latency (p99)** | <1s | >2s | Prometheus |
| **Search Latency (p99)** | <1s | >2s | Prometheus |
| **Cache Hit Rate** | >85% | <75% | Redis INFO |
| **Friend Request Latency (p99)** | <500ms | >1s | Prometheus |
| **Cassandra Read Latency (p99)** | <50ms | >100ms | Cassandra metrics |
| **Error Rate** | <0.1% | >0.5% | Prometheus |
| **Kafka Consumer Lag** | <5s | >30s | Burrow |
| **Database Connection Pool** | <70% | >80% | Custom metrics |

### Logging & Tracing

#### Structured Logs
```json
{
  "timestamp": "2026-03-17T10:30:00Z",
  "level": "INFO",
  "service": "feed-service",
  "trace_id": "abc123",
  "user_id": "user_123",
  "event": "feed_generated",
  "latency_ms": 320,
  "post_count": 20
}
```

#### Distributed Tracing (Jaeger)
```
GET /api/v1/feed
├─ Auth Check (10ms)
├─ Cache lookup (25ms)
├─ PostgreSQL query (80ms)
├─ Cassandra query (150ms)
├─ Data enrichment (30ms)
└─ Serialization (25ms)
Total: 320ms
```

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Choice | Rationale | Alternative |
|----------|--------|-----------|-------------|
| **Primary DB** | PostgreSQL (users) + Cassandra (posts) | Separation; each optimized | MongoDB (lacks ACID for users) |
| **Cache** | Redis Cluster | Fast, distributed, proven | Memcached (no replication) |
| **Search** | Elasticsearch | Full-text, distributed, ranked results | Solr (older), PostgreSQL FTS (limited) |
| **Message Queue** | Kafka | High throughput, replay, durability | RabbitMQ (slower), SQS (limited) |
| **Timeline Model** | Hybrid push/pull | Balances speed and write cost | Pure push (celebrities), pure pull (slow) |
| **Replication** | Multi-master (Postgres), RF=3 (Cassandra) | High availability, no SPOF | Single master (SPOF), RF=2 (less durable) |
| **Consistency** | Strong for friends, eventual for feed | Best of both | All eventual (confusing), all strong (slow) |

---

## 11. Summary

Facebook is a massive social network serving 3B+ users with 1.9B+ DAU. The system uses **PostgreSQL for users and friend relationships** (strong consistency), **Cassandra for posts and timeline** (distributed writes), and **Redis for feed caching**. A **hybrid push/pull timeline fanout** balances read speed with manageable write amplification. **Elasticsearch** enables searching posts and users. **Kafka-driven event streaming** powers real-time notifications and asynchronous fanout for large-follower accounts. The architecture achieves 99.99% availability with <500ms feed latency and <1s post creation times.

---

## 12. References

1. [Facebook's TAO Graph Database](https://www.usenix.org/system/files/osdi14-paper-bronson.pdf)
2. [Facebook's Timeline Reconstruction (High Scalability Blog)](http://highscalability.com/blog/2013/4/5/the-architecture-twitter-uses-to-deal-with-150m-active-users.html)
3. [Cassandra at Scale (Yelp)](https://engineeringblog.yelp.com/2013/01/scaling-cassandra-at-yelp.html)
4. [Designing Facebook Feed (System Design One)](https://systemdesign.one/facebook-news-feed/)
5. [Real-time Notifications at Scale](https://www.infoq.com/presentations/real-time-mobile-notification)
6. [Kafka for Event Streaming](https://kafka.apache.org/documentation/)
