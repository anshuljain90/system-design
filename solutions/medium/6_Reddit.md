# System Design: Reddit

## 1. Requirements Clarification

### Functional Requirements (FRs)
1. Users can create communities (subreddits) with moderation rules
2. Users can post content (text, links, images, videos) to communities
3. Users can comment on posts and create comment threads (nesting support)
4. Users can upvote/downvote posts and comments (voting system)
5. Users can subscribe to communities and see personalized feed
6. Search posts and communities by keywords
7. Community mods can manage posts, comments, users
8. User profiles showing post history, karma, achievements
9. Real-time notification of upvotes/downvotes on user's content
10. Admin moderation tools for policy violations

### Non-Functional Requirements (NFRs)
1. **Scale**: 430M monthly active users, 100K QPS peak, 500M posts/month
2. **Latency**: Feed load <200ms, post creation <100ms, search <500ms
3. **Consistency**: Strong consistency for voting counts, eventual consistency for feeds
4. **Availability**: 99.99% uptime (52 seconds downtime/month)
5. **Data Durability**: Zero post loss, audit trail for moderation actions
6. **Concurrency**: Handle voting race conditions safely

### Out of Scope
- Video transcoding & streaming (use CDN)
- Real-time video chat features
- Advanced ML-based content recommendations
- OAuth integrations

---

## 2. Back-of-the-Envelope Estimation

### Scale Calculation
- **Monthly Active Users (MAU)**: 430M
- **Daily Active Users (DAU)**: 170M (40% of MAU)
- **Hourly requests**: 170M DAU × 12 requests/hour = 2.04B requests/day
- **QPS (Peak)**: 2.04B / 86,400 seconds × 5 (peak multiplier) ≈ **118,000 QPS**

### Breakdown by Operation
- **Feed reads**: 50% of traffic = 59K QPS
- **Post creation**: 5% of traffic = 5.9K QPS
- **Comments**: 25% of traffic = 29.5K QPS
- **Voting**: 15% of traffic = 17.7K QPS
- **Search**: 5% of traffic = 5.9K QPS

### Storage Estimation
- **Posts**: 500M posts/month × 12 months × 2KB avg = 12TB/year
- **Comments**: 2B comments/month × 12 months × 500B avg = 12TB/year
- **Vote records**: 10B votes/month × 12 months × 8B per vote = 10TB/year
- **User data**: 430M users × 2KB = 860GB
- **Total (3 years)**: ~100TB

### Cache Estimation
- **Hot posts** (last 7 days): 100M posts × 2KB = 200GB
- **User session cache**: 50M active sessions × 1KB = 50GB
- **Feed cache** (170M users, cached for 1hr): 170M × 5KB = 850GB
- **Total Cache (Redis)**: ~1TB across multiple clusters

### Bandwidth
- **Outbound (reads)**: 59K QPS × 5KB avg = 295 MB/s
- **Inbound (writes)**: 6K QPS × 3KB avg = 18 MB/s
- **Peak total**: ~350 MB/s (roughly 2.8 Tbps monthly requirement)

---

## 3. API Design

### Create Post
```
POST /api/v1/communities/{communityId}/posts
Authorization: Bearer {token}

{
  "title": "Interesting Python Tips",
  "content": "Here are some...",
  "type": "text|link|image|video",
  "mediaUrls": ["https://..."],
  "tags": ["python", "programming"]
}

Response (201):
{
  "id": "post_abc123",
  "authorId": "user_xyz",
  "communityId": "sub_python",
  "title": "Interesting Python Tips",
  "createdAt": "2026-03-17T10:30:00Z",
  "upvotes": 0,
  "downvotes": 0,
  "commentCount": 0,
  "url": "/r/python/comments/abc123"
}
```

### Vote on Post
```
POST /api/v1/posts/{postId}/vote
Authorization: Bearer {token}

{
  "direction": "up|down|cancel"
}

Response (200):
{
  "postId": "post_abc123",
  "direction": "up",
  "voteCount": 1540,
  "userVote": "up"
}
```

### Get Feed
```
GET /api/v1/feed?limit=20&after=post_xyz&sort=hot|top|new
Authorization: Bearer {token}

Response (200):
{
  "posts": [
    {
      "id": "post_abc123",
      "authorId": "user_xyz",
      "communityId": "sub_python",
      "title": "Interesting Python Tips",
      "score": 1540,
      "commentCount": 234,
      "createdAt": "2026-03-17T10:30:00Z",
      "userVote": "up|down|null"
    }
  ],
  "after": "post_next"
}
```

### Create Comment
```
POST /api/v1/posts/{postId}/comments
Authorization: Bearer {token}

{
  "content": "Great post!",
  "parentCommentId": "comment_parent_xyz" // optional, for nested replies
}

Response (201):
{
  "id": "comment_abc123",
  "authorId": "user_xyz",
  "postId": "post_abc123",
  "content": "Great post!",
  "parentCommentId": "comment_parent_xyz",
  "upvotes": 0,
  "downvotes": 0,
  "createdAt": "2026-03-17T10:35:00Z",
  "depth": 1
}
```

### Get Comments for Post
```
GET /api/v1/posts/{postId}/comments?limit=20&sort=best|top|new&after=comment_xyz
Authorization: Bearer {token}

Response (200):
{
  "comments": [
    {
      "id": "comment_abc123",
      "authorId": "user_xyz",
      "content": "Great post!",
      "score": 450,
      "replies": [
        {
          "id": "comment_reply_123",
          "authorId": "user_abc",
          "content": "Thanks!",
          "score": 120,
          "depth": 2
        }
      ],
      "depth": 1,
      "createdAt": "2026-03-17T10:35:00Z"
    }
  ]
}
```

### Subscribe to Community
```
POST /api/v1/communities/{communityId}/subscribe
Authorization: Bearer {token}

{}

Response (200):
{
  "communityId": "sub_python",
  "subscribed": true,
  "subscriberCount": 5234000
}
```

### Search
```
GET /api/v1/search?q=python+tips&type=posts|communities|users&limit=20&after=offset
Authorization: Bearer {token}

Response (200):
{
  "type": "posts",
  "results": [
    {
      "id": "post_abc123",
      "title": "Advanced Python Tips",
      "score": 3400,
      "communityId": "sub_python",
      "createdAt": "2026-03-15T14:22:00Z"
    }
  ]
}
```

---

## 4. Data Model / Schema Design

### Database Choice
**Primary**: PostgreSQL (strong ACID, transactional voting, post/comment consistency)
**Cache**: Redis (session, hot posts, user feeds)
**Full-Text Search**: Elasticsearch (post/comment search with relevance scoring)
**Time-Series**: InfluxDB (trending scores, community activity metrics)
**Document Store**: S3 (large media metadata, post archives)

### Core Entities

#### Users Table
```sql
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  username VARCHAR(50) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  passwordHash VARCHAR(255) NOT NULL,
  profileImage VARCHAR(255),
  bio TEXT,
  karma BIGINT DEFAULT 0,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updatedAt TIMESTAMP,
  isModerator BOOLEAN DEFAULT FALSE,
  isBanned BOOLEAN DEFAULT FALSE,

  INDEX idx_username (username),
  INDEX idx_email (email),
  INDEX idx_createdAt (createdAt DESC)
);
```

#### Communities Table
```sql
CREATE TABLE communities (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(100) UNIQUE NOT NULL,
  displayName VARCHAR(255) NOT NULL,
  description TEXT,
  bannerImage VARCHAR(255),
  iconImage VARCHAR(255),
  creatorId BIGINT NOT NULL,
  isPublic BOOLEAN DEFAULT TRUE,
  isBanned BOOLEAN DEFAULT FALSE,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  subscriberCount BIGINT DEFAULT 0,

  FOREIGN KEY (creatorId) REFERENCES users(id),
  INDEX idx_name (name),
  INDEX idx_subscriberCount (subscriberCount DESC)
);
```

#### Posts Table
```sql
CREATE TABLE posts (
  id BIGSERIAL PRIMARY KEY,
  authorId BIGINT NOT NULL,
  communityId BIGINT NOT NULL,
  title VARCHAR(300) NOT NULL,
  content TEXT,
  type VARCHAR(20) NOT NULL, -- 'text', 'link', 'image', 'video'
  mediaUrls TEXT[], -- JSON array
  score BIGINT DEFAULT 0,
  upvotes BIGINT DEFAULT 0,
  downvotes BIGINT DEFAULT 0,
  commentCount BIGINT DEFAULT 0,
  isPinned BOOLEAN DEFAULT FALSE,
  isRemoved BOOLEAN DEFAULT FALSE,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updatedAt TIMESTAMP,

  FOREIGN KEY (authorId) REFERENCES users(id),
  FOREIGN KEY (communityId) REFERENCES communities(id),
  INDEX idx_communityId_createdAt (communityId, createdAt DESC),
  INDEX idx_authorId_createdAt (authorId, createdAt DESC),
  INDEX idx_score (score DESC),
  INDEX idx_createdAt (createdAt DESC)
);
```

#### Comments Table
```sql
CREATE TABLE comments (
  id BIGSERIAL PRIMARY KEY,
  postId BIGINT NOT NULL,
  authorId BIGINT NOT NULL,
  parentCommentId BIGINT, -- NULL for top-level, references comments(id) for nested
  content TEXT NOT NULL,
  score BIGINT DEFAULT 0,
  upvotes BIGINT DEFAULT 0,
  downvotes BIGINT DEFAULT 0,
  depth INT DEFAULT 0,
  isRemoved BOOLEAN DEFAULT FALSE,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updatedAt TIMESTAMP,

  FOREIGN KEY (postId) REFERENCES posts(id) ON DELETE CASCADE,
  FOREIGN KEY (authorId) REFERENCES users(id),
  FOREIGN KEY (parentCommentId) REFERENCES comments(id) ON DELETE CASCADE,
  INDEX idx_postId_createdAt (postId, createdAt DESC),
  INDEX idx_parentCommentId (parentCommentId),
  INDEX idx_authorId (authorId),
  INDEX idx_score (score DESC)
);
```

#### Votes Table
```sql
CREATE TABLE votes (
  id BIGSERIAL PRIMARY KEY,
  userId BIGINT NOT NULL,
  postId BIGINT,
  commentId BIGINT,
  direction SMALLINT NOT NULL, -- 1 (up), -1 (down), 0 (cancel)
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updatedAt TIMESTAMP,

  FOREIGN KEY (userId) REFERENCES users(id),
  FOREIGN KEY (postId) REFERENCES posts(id) ON DELETE CASCADE,
  FOREIGN KEY (commentId) REFERENCES comments(id) ON DELETE CASCADE,
  CHECK ((postId IS NOT NULL AND commentId IS NULL) OR (postId IS NULL AND commentId IS NOT NULL)),
  UNIQUE (userId, postId, commentId),
  INDEX idx_userId (userId),
  INDEX idx_postId (postId),
  INDEX idx_commentId (commentId)
);
```

#### Subscriptions Table
```sql
CREATE TABLE subscriptions (
  id BIGSERIAL PRIMARY KEY,
  userId BIGINT NOT NULL,
  communityId BIGINT NOT NULL,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (communityId) REFERENCES communities(id) ON DELETE CASCADE,
  UNIQUE (userId, communityId),
  INDEX idx_userId (userId),
  INDEX idx_communityId (communityId)
);
```

#### Moderators Table
```sql
CREATE TABLE moderators (
  id BIGSERIAL PRIMARY KEY,
  userId BIGINT NOT NULL,
  communityId BIGINT NOT NULL,
  permissions TEXT[], -- JSON array: 'ban', 'remove_posts', 'remove_comments', 'sticky'
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (userId) REFERENCES users(id),
  FOREIGN KEY (communityId) REFERENCES communities(id) ON DELETE CASCADE,
  UNIQUE (userId, communityId),
  INDEX idx_communityId (communityId)
);
```

### Relationships Diagram
```
users (1) ---> (N) posts
users (1) ---> (N) comments
users (1) ---> (N) votes
users (1) ---> (N) subscriptions
users (1) ---> (N) moderators

communities (1) ---> (N) posts
communities (1) ---> (N) subscriptions
communities (1) ---> (N) moderators

posts (1) ---> (N) comments
posts (1) ---> (N) votes
comments (1) ---> (N) comments (self-referential, parent-child)
comments (1) ---> (N) votes
```

---

## 5. High-Level Design

### Architecture Diagram
```
                        ┌─────────────────────────────────┐
                        │     CDN (CloudFront)            │
                        │  (Images, Videos, Static)       │
                        └──────────────┬──────────────────┘
                                       │
        ┌──────────────────────────────┼──────────────────────────────┐
        │                              │                              │
   ┌────▼────┐                  ┌─────▼──────┐              ┌────────▼───────┐
   │  Web    │                  │   Mobile   │              │   WebSocket    │
   │ Clients │                  │   Apps     │              │ Real-time Gate │
   └────┬────┘                  └─────┬──────┘              └────────┬───────┘
        │                              │                              │
        └──────────────────────────────┼──────────────────────────────┘
                                       │
                        ┌──────────────▼──────────────┐
                        │  API Gateway / Load Balancer│
                        │  (nginx / ALB)              │
                        │  Rate Limiting, Auth Cache  │
                        └──────────────┬──────────────┘
                                       │
        ┌──────────────────────────────┼──────────────────────────────┐
        │                              │                              │
   ┌────▼──────────┐          ┌────────▼────────┐        ┌───────────▼──────┐
   │   Read API    │          │   Write API     │        │  Comment Service │
   │   Servers     │          │   Servers       │        │  (Separate Pool) │
   │ (Stateless)   │          │  (Stateless)    │        │                  │
   │               │          │                 │        │                  │
   │ - Feed Logic  │          │ - Post Creat.   │        │ - Thread Logic   │
   │ - Search      │          │ - Voting Engine │        │ - Nesting Mgmt   │
   │ - Comments    │          │ - Auth Service  │        │ - Comment Score  │
   └────┬──────────┘          └────────┬────────┘        └───────────┬──────┘
        │                              │                              │
        └──────────────────────────────┼──────────────────────────────┘
                                       │
        ┌──────────────────────────────┼──────────────────────────────┐
        │                              │                              │
   ┌────▼──────────┐          ┌────────▼────────┐        ┌───────────▼──────┐
   │    Redis      │          │   PostgreSQL    │        │  Elasticsearch   │
   │    Cache      │          │   (Primary DB)  │        │  (Full-Text)     │
   │               │          │                 │        │                  │
   │ - Sessions    │          │ Sharded by:     │        │ - Post index     │
   │ - Hot Posts   │          │ - communityId   │        │ - Comment index  │
   │ - User Feeds  │          │ - userId        │        │ - User profiles  │
   │ - Auth Tokens │          │ - postId        │        │                  │
   │ - Voting Locks│          │                 │        │                  │
   └────┬──────────┘          └────────┬────────┘        └───────────┬──────┘
        │                              │                              │
        └──────────────────────────────┼──────────────────────────────┘
                                       │
        ┌──────────────────────────────┼──────────────────────────────┐
        │                              │                              │
   ┌────▼──────────┐          ┌────────▼────────┐        ┌───────────▼──────┐
   │   Message     │          │   InfluxDB      │        │      S3 / GCS    │
   │   Queue       │          │   (Metrics)     │        │   (Media Store)  │
   │  (Kafka)      │          │                 │        │                  │
   │               │          │ - Trending      │        │ - Post images    │
   │ - Vote events │          │ - Community     │        │ - User avatars   │
   │ - Post events │          │   growth        │        │ - Video metadata │
   │ - Comment     │          │ - Feed latency  │        │                  │
   │   events      │          │                 │        │                  │
   └─────┬─────────┘          └────────────────┘        └──────────────────┘
         │
    ┌────▼──────────┐
    │ Real-time     │
    │ Service       │
    │ (Feeds, Push) │
    └───────────────┘
```

### Component Responsibility Table

| Component | Responsibility | Technology | Scale |
|-----------|-----------------|-----------|-------|
| API Gateway | Request routing, rate limiting, TLS termination | nginx/ALB | 120K QPS |
| Read API Servers | Feed, search, read-heavy operations | Node.js/Python | 50 instances |
| Write API Servers | Post/comment creation, voting | Java/Go | 30 instances |
| Comment Service | Thread logic, nesting, comment trees | Go | 20 instances |
| Redis Cluster | Session, hot data, distributed locks | Redis Cluster | 500GB total |
| PostgreSQL | Authoritative data store, ACID transactions | PostgreSQL (Sharded) | 10 shards |
| Elasticsearch | Full-text search on posts/comments | Elasticsearch | 50 nodes |
| Kafka | Event streaming for async processing | Apache Kafka | 10 brokers |
| Real-time Service | WebSocket connections, push notifications | Node.js | 20 instances |
| InfluxDB | Time-series metrics, trending algorithms | InfluxDB | 20GB/day |
| S3/GCS | Media storage, post archives | S3/GCS | 500TB |
| CDN | Image/video delivery, static assets | CloudFront | Global |

### Core Workflow: Creating a Post and Voting

```mermaid
sequenceDiagram
    actor User
    participant Client
    participant APIGateway
    participant WriteAPI
    participant Redis
    participant PostgreSQL
    participant Kafka
    participant Cache

    User->>Client: Create post with title, content
    Client->>APIGateway: POST /api/v1/communities/{communityId}/posts
    APIGateway->>APIGateway: Rate limit check, auth validation
    APIGateway->>WriteAPI: Route to Write API Server

    WriteAPI->>PostgreSQL: INSERT into posts table
    PostgreSQL-->>WriteAPI: post_id = 12345

    WriteAPI->>PostgreSQL: UPDATE communities SET subscriberCount+1
    WriteAPI->>Redis: SET post:12345:data (2hr TTL)
    WriteAPI->>Redis: ZADD community:python:posts:hot 0 post:12345

    WriteAPI->>Kafka: Emit PostCreatedEvent {postId, authorId, communityId}

    WriteAPI-->>APIGateway: {id: post_12345, score: 0, ...}
    APIGateway-->>Client: 201 Created
    Client-->>User: Show post on feed

    Note over Kafka: Event triggers async tasks
    Kafka->>Cache: Update community feed scores
    Kafka->>PostgreSQL: Update user karma
    Kafka->>Elasticsearch: Index post for search

    par Voting Flow
        User->>Client: Click upvote on post
        Client->>APIGateway: POST /api/v1/posts/12345/vote {direction: "up"}
        APIGateway->>APIGateway: Verify user auth

        APIGateway->>WriteAPI: Route voting request
        WriteAPI->>Redis: SET vote:user_456:post_12345 "up" (distributed lock)

        alt Vote doesn't exist
            WriteAPI->>PostgreSQL: INSERT into votes (user_456, post_12345, 1)
            WriteAPI->>PostgreSQL: UPDATE posts SET upvotes+1, score+1 WHERE id=12345
        else Vote exists (direction change)
            WriteAPI->>PostgreSQL: UPDATE votes SET direction=1 WHERE user_456, post_12345
            WriteAPI->>PostgreSQL: UPDATE posts SET score +/- diff
        end

        WriteAPI->>Redis: DEL vote:user_456:post_12345 (release lock)
        WriteAPI->>Redis: ZADD post:12345:voters user_456 timestamp
        WriteAPI->>Kafka: Emit VoteEvent {postId, userId, direction}

        WriteAPI-->>APIGateway: {postId: 12345, direction: "up", voteCount: 1540}
        APIGateway-->>Client: 200 OK
        Client-->>User: Show updated score (1540)
    end

    par Real-time Updates
        Kafka->>RealTimeService: VoteEvent received
        RealTimeService->>RedisCache: Update hot post cache
        RealTimeService->>WebSocket: Broadcast score update to subscribed clients
    end
```

### Step-by-Step Workflow Explanation

**Post Creation Flow:**
1. User submits post via mobile/web client
2. API Gateway authenticates request and rate-limits by user
3. Request routed to Write API Server
4. Write API validates content (XSS check, length validation)
5. Post record inserted into PostgreSQL with transaction lock
6. Post ID returned immediately
7. Hot post cached in Redis with 2-hour TTL
8. Post indexed in Elasticsearch asynchronously
9. PostCreatedEvent published to Kafka
10. Community subscribers notified in real-time via WebSocket

**Voting Flow:**
1. User clicks upvote/downvote on post
2. API Gateway validates user is authenticated and not banned
3. Write API acquires distributed lock in Redis (vote:userId:postId)
4. Check if vote already exists for this user on this post
5. If new vote: INSERT into votes table, UPDATE post score atomically
6. If changing vote: UPDATE direction and adjust score
7. Redis lock released after DB transaction commits
8. Vote event published to Kafka for async processing
9. Real-time service broadcasts score update to all viewers via WebSocket
10. User sees updated score in real-time

---

## 6. Deep Dive: Critical Components

### Component 1: Voting System & Race Condition Handling

**Challenge**: Multiple concurrent votes on same post must atomically update score; prevent double-voting

**Solution**: Distributed locks + transactional database

```
Distributed Lock Strategy:
1. Redis SET vote:{userId}:{postId} "locked" NX EX 5 (5 second timeout)
2. If SET succeeds: proceed with vote
3. If SET fails: another process is voting, retry with exponential backoff
4. PostgreSQL ACID ensures vote insert/update + score update are atomic
5. Lock released after transaction completes

Vote Direction Changes:
- Old vote: +1 (up), New vote: -1 (down)
- Score difference: -2 points
- ACID ensures no race condition where intermediate state is visible

Kafka Event:
- If vote fails, we emit VoteFailedEvent instead
- Real-time service won't update UI if Kafka event is about failure
```

| Aspect | Trade-off | Choice | Rationale |
|--------|-----------|--------|-----------|
| Lock Implementation | Redis SETNX vs Zookeeper | Redis SETNX | Low latency, exists in stack |
| Lock Timeout | 5sec vs 10sec vs 30sec | 5 seconds | Covers 99.9% of DB write latencies |
| Retry Strategy | Exponential backoff vs polling | Exponential backoff | Reduces lock contention |
| Database | PostgreSQL vs MySQL vs TiDB | PostgreSQL | Better JSON support, sharding key flexibility |

### Component 2: Feed Generation & Caching

**Challenge**: 170M DAU × 20 feed items = 3.4B feed reads/day; real-time updates with eventual consistency

**Solution**: Multi-tier caching + event-driven updates

```
Feed Generation Pipeline:

1. User requests GET /api/v1/feed
2. Check Redis: feed:{userId}:hot:page_0
   - If hit (< 1 hour old): return from cache
   - If miss: proceed to step 3

3. Query PostgreSQL:
   - SELECT posts WHERE communityId IN (user_subscriptions)
   - ORDER BY (score × time_decay) DESC
   - LIMIT 20
   - Estimated latency: 50ms

4. Build feed response with vote status:
   - SELECT votes WHERE postId IN (returned_posts) AND userId = {userId}
   - Populate userVote field in response

5. Cache result in Redis:
   - SET feed:{userId}:hot:page_0 (JSON blob) EX 3600

6. Return to client

Feed Invalidation Strategy:
- When user subscribes to community: invalidate their feed cache
- When post voted beyond threshold: update sorted set, re-rank
- Time-based: feeds older than 1 hour stale and regenerated

Real-time Updates:
- Kafka event PostCreatedEvent in subscribed community
- Real-time service checks if post score high enough for feed
- WebSocket push to connected clients: {type: "new_post", post: {...}}
- Client inserts new post at top of feed
```

| Aspect | Trade-off | Choice | Rationale |
|--------|-----------|--------|-----------|
| Cache TTL | 30min vs 1hr vs 24hr | 1 hour | Balances freshness vs cache hit rate |
| Feed Size | 10 items vs 20 items vs 50 items | 20 items | Matches mobile scroll behavior |
| Consistency | Strong vs eventual | Eventual | Feeds < 1min old is acceptable |
| Ranking Algo | Trending vs Hot vs New | Trending (Hot) | Drives engagement, shows community activity |

### Component 3: Comment Threading & Nested Replies

**Challenge**: Deep nested comments (10+ levels) slow down queries; need efficient traversal and score propagation

**Solution**: Adjacency list model + denormalized depth + materialized path

```
Comment Schema:
CREATE TABLE comments (
  id BIGINT,
  postId BIGINT,
  parentCommentId BIGINT, -- NULL for top-level
  authorId BIGINT,
  content TEXT,
  depth INT, -- 0 for top-level, 1 for first reply, 2 for second, etc.
  score BIGINT,
  createdAt TIMESTAMP,
  path VARCHAR(255) -- e.g., "12345/67890/11111" for materialized path
);

Query for comment thread:
SELECT * FROM comments
WHERE postId = {postId} AND parentCommentId IS NULL
ORDER BY score DESC
LIMIT 20;

For nested replies:
SELECT * FROM comments
WHERE postId = {postId} AND parentCommentId = {commentId}
ORDER BY score DESC
LIMIT 5;

Return Structure (Recursive):
{
  id: 123,
  content: "Great post",
  score: 450,
  replies: [
    {
      id: 124,
      content: "Thanks!",
      score: 120,
      replies: [
        {
          id: 125,
          content: "You're welcome",
          score: 50,
          replies: []
        }
      ]
    }
  ]
}

Scoring Strategy:
- Parent comment score = sum(direct_replies.score)
- Materialized path allows efficient ranking:
  SELECT * WHERE path LIKE '123/124/%' -- all descendants of 124
- Update parent score when child comment voted:
  UPDATE comments SET score = score + {delta} WHERE id IN (
    SELECT DISTINCT SUBSTRING_INDEX(path, '/', N)
    FROM comments WHERE path LIKE CONCAT('{childPath}/%')
  );
```

| Aspect | Trade-off | Choice | Rationale |
|--------|-----------|--------|-----------|
| Nesting Limit | 5 levels vs 10 levels vs unlimited | 10 levels | Most discussions don't exceed 5, allows flexibility |
| Materialized Path | Required vs optional | Required | Reduces query complexity from O(n) to O(log n) |
| Score Propagation | Real-time vs eventual | Eventual (async via Kafka) | Reduces write latency, acceptable 30-sec delay |
| Storage | Normalized vs Denormalized | Denormalized depth | Avoids recursive queries on critical path |

---

## 7. Scalability & Performance

### Horizontal Scaling Per Layer

#### API Servers (Read/Write Separation)
```
Read API:
- Stateless, auto-scales based on CPU/latency
- Load: 59K QPS
- Instances: 50 (avg 1,200 QPS/instance)
- Scaling metric: latency > 200ms or CPU > 70%
- Recovery: +10% capacity every 30 seconds

Write API:
- Stateless, but more CPU-intensive (voting logic, DB writes)
- Load: 23.6K QPS (post creation + voting + commenting)
- Instances: 30 (avg 787 QPS/instance)
- Scaling metric: DB write latency > 100ms
- Recovery: +5 instances every 60 seconds

Comment Service:
- Specialized service for comment tree operations
- Load: 29.5K QPS
- Instances: 20 (avg 1,475 QPS/instance)
- Dedicated to prevent comment service from blocking other operations
```

#### Database Sharding Strategy
```
Primary Sharding Key: communityId (hot communities isolated)
Secondary Sharding Key: userId (user-specific queries isolated)

Shard Distribution:
- 10 PostgreSQL shards
- Shard 0-3: Large communities (r/all, r/news, r/funny)
  - Replica: 3 read replicas each
  - Load: 40% of total traffic

- Shard 4-9: Medium/small communities
  - Replica: 1-2 read replicas each
  - Load: 60% of total traffic

Consistency:
- Writes: Primary shard only
- Reads: Read replicas (eventual consistency ~100ms)
- Strongly consistent reads: Query primary shard (for vote counts)

Example routing:
hash(communityId) % 10 = shard_id
hash(userId) % 10 = shard_id for cross-community queries

Cross-shard aggregation:
- Feed query with multiple subscribed communities
- Query all shards in parallel
- Merge results at application layer
```

#### Redis Caching Strategy
```
Cache Topology: Redis Cluster with 3 masters, 3 replicas
Consistent hashing ensures same post always maps to same node

Cache Hierarchy:
L1: In-memory application cache (5 min TTL)
L2: Redis cluster (1-24 hour TTL depending on hotness)
L3: PostgreSQL (infinite, source of truth)

Hot Data in Redis:
- feed:{userId}:hot:page_{n} - 1 hour TTL
- feed:{userId}:new:page_{n} - 30 min TTL
- post:{postId}:data - 2 hours TTL
- post:{postId}:score - 15 min TTL (frequent updates)
- user:{userId}:profile - 4 hours TTL
- session:{sessionId} - user session, 30 days

Memory optimization:
- Post data: 2KB per post × 100M hot posts = 200GB
- User feeds: 5KB per user × 50M active = 250GB
- Sessions: 1KB per session × 50M = 50GB
- Total: ~500GB Redis, distributed across cluster
```

#### Elasticsearch Scaling
```
Index Sharding:
- posts_index: 50 shards (allow 1000x growth)
- comments_index: 30 shards
- users_index: 10 shards

Replica Configuration:
- posts_index: 2 replicas (3 copies total)
- comments_index: 1 replica (2 copies total)
- users_index: 1 replica

Index Refresh:
- Near real-time: 1 second refresh interval
- Allows search of posts created 1-2 seconds ago

Query Optimization:
- Search API: filter query → must + should queries
- Range query on createdAt to limit index size
- Query timeout: 500ms (if slower, return cached results)
```

### Performance Optimizations

**Database Query Optimization**:
- Index posts by (communityId, createdAt DESC) for feed queries
- Covering index on comments: (postId, score DESC, id)
- Composite index on votes: (userId, postId) UNIQUE
- Avoid SELECT * queries; select only needed fields

**Network Optimization**:
- Compress API responses with gzip (3:1 ratio)
- HTTP/2 Server Push for common requests
- Batch API: POST /api/v1/batch to fetch 10 posts in 1 request

**Caching Strategy**:
- Cache user subscriptions in Redis (not in DB) - update via Kafka event
- Lazy loading: fetch comments only when user expands thread
- Preload hot posts for authenticated users (predictable pattern)

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Recovery

| Failure Scenario | Impact | Detection | Recovery |
|-----------------|--------|-----------|----------|
| PostgreSQL Primary Down | Writes blocked, reads from replica | Health check fail | Automatic failover (10-30sec) |
| Redis Cache Node Down | 10% cache misses on that node | Cluster detects | Auto-rebalance, L3 fallback to DB |
| API Server Crash | 1/50 requests fail (2% error rate) | Health check timeout | Auto-restart, traffic rerouted to healthy |
| Kafka Broker Down | Async events delayed, not lost | Broker health check | Replica broker takes over |
| Network Partition | Split-brain potential, data inconsistency | Health monitoring | Prefer availability over consistency |
| Elasticsearch Down | Search feature unavailable | Query timeout | Fall back to MySQL LIKE queries |

### Data Durability Strategy

```
Write Path for Post Creation:
1. Synchronous: Write to PostgreSQL primary (fsync=on)
2. Acknowledgment returned to client
3. Asynchronous: Replicate to PostgreSQL replica (WAL)
4. Backup: Continuous replication to S3 (daily snapshots)
5. Audit: Write audit log to separate replica for compliance

Recovery RTO (Recovery Time Objective):
- Primary DB failure: 10-30 seconds (automatic failover)
- Entire region failure: 5-10 minutes (promote read replica from another region)
- Data corruption: 24 hours (restore from daily S3 snapshot)

RPO (Recovery Point Objective):
- Data loss < 1 second (synchronous replication to replica)
- Acceptable: < 5 minutes (Kafka event reprocessing if DB loss)
```

### High Availability Configuration

```
Multi-Region Setup:
- Primary: us-east-1 (3 AZ: 2 active DB, 1 standby)
- Secondary: us-west-2 (read-only replicas for DR)
- Tertiary: eu-west-1 (read-only replicas for compliance)

Failover Logic:
- Health check every 10 seconds
- If primary unresponsive: wait 30 seconds (transient failure)
- Promote standby to primary, update DNS (Route53)
- Users experience 30-second downtime
- Switch client connections to secondary region (automatic via DNS)

Availability Targets:
- Database: 99.99% (52 minutes/month downtime)
- API layer: 99.99% (52 minutes/month)
- Overall: 99.95% (2.2 hours/month)
```

### Concurrency & Consistency

```
Strong Consistency:
- Voting: Atomic transaction (vote + score update)
- Post creation: Transaction with community subscriber count
- Comment nesting: SERIALIZABLE isolation level for thread operations

Eventual Consistency:
- Feed: Cache can be stale by 1 hour
- User karma: Updated asynchronously by Kafka consumer
- Comment scores: Propagated to parent 30 seconds after vote
- Search indexes: Indexed within 5 seconds

Conflict Resolution:
- Vote conflicts: Highest userId wins (deterministic)
- Comment creation conflicts: Timestamps determine order
- Post edits: Last-write-wins with version tracking

Isolation Levels:
- Posts/Votes: SERIALIZABLE (prevent phantom reads)
- Comments: READ_COMMITTED (faster, eventual consistency)
- Feed: READ_UNCOMMITTED (cache, don't need fresh data)
```

---

## 9. Monitoring & Observability

### Key Metrics

| Category | Metric | Alert Threshold | Tool |
|----------|--------|-----------------|------|
| Latency | API p99 latency (post creation) | > 200ms | Datadog |
| Latency | Feed load p99 latency | > 500ms | Datadog |
| Latency | Search p99 latency | > 1000ms | Datadog |
| Throughput | Requests/sec (API) | < 80K QPS (below 67% capacity) | Prometheus |
| Error Rate | 5xx errors | > 0.5% | Datadog |
| Error Rate | Vote failures | > 0.1% | Custom |
| Database | Query latency p99 | > 100ms | RDS CloudWatch |
| Database | Replication lag | > 5 seconds | Custom metric |
| Cache | Redis memory usage | > 80% of allocated | Redis CLI |
| Cache | Cache hit ratio | < 70% | Redis stats |
| Queue | Kafka consumer lag | > 10 minutes | Kafka monitoring |
| Business | Daily Active Users | Down > 10% | Custom dashboard |
| Business | Votes/minute | Down > 5% | Custom dashboard |
| Business | Search success rate | < 90% | Search logs |

### Logging Strategy

```
Structured Logging (ELK Stack):
- Log Level: INFO for normal ops, DEBUG for troubleshooting
- Every request: trace_id for end-to-end tracking

Critical Events to Log:
{
  "timestamp": "2026-03-17T10:30:00Z",
  "trace_id": "xyz-123",
  "user_id": "user_456",
  "event_type": "post_created",
  "post_id": "post_12345",
  "community_id": "sub_python",
  "latency_ms": 45,
  "status": "success"
}

{
  "timestamp": "2026-03-17T10:35:00Z",
  "trace_id": "abc-789",
  "user_id": "user_456",
  "event_type": "vote",
  "post_id": "post_12345",
  "direction": "up",
  "db_latency_ms": 23,
  "cache_hit": true,
  "status": "success"
}

{
  "timestamp": "2026-03-17T10:40:00Z",
  "trace_id": "def-000",
  "event_type": "vote_failure",
  "error": "lock_timeout",
  "retry_count": 3,
  "user_id": "user_789",
  "status": "failed"
}

Retention:
- Production logs: 30 days in Elasticsearch
- Audit logs: 7 years in S3 (compliance)
- Debug logs: 3 days in Elasticsearch
```

### Distributed Tracing

```
Tool: Jaeger
Sampling: 10% of requests in prod, 100% in staging

Trace Example (Post Creation):
- API Gateway (1ms) → validates auth token
  - Write API (45ms) → processes post
    - PostgreSQL (23ms) → INSERT post
    - PostgreSQL (5ms) → UPDATE community stats
    - Redis (2ms) → SET hot posts cache
    - Kafka (8ms) → emit PostCreatedEvent
  - Client response sent

Trace Example (Feed Load):
- API Gateway (2ms) → validate user
  - Read API (150ms) → build feed
    - Redis (5ms) → cache hit on feed:{userId}:hot
    - Return response

Alarms:
- If any span > 1s: alert on service
- If trace end-to-end > 2s: alert on API layer
- If Kafka latency > 100ms: alert on message queue
```

---

## 10. Trade-offs & Alternatives

### Major Design Decisions

| Decision | Choice | Alternative | Trade-off |
|----------|--------|------------|-----------|
| **Sharding Key** | communityId | userId | Community-based: isolates hot communities, simpler queries |
| **Feed Cache TTL** | 1 hour | 24 hours | 1hr: fresher data, 24hr: better cache ratio (71% vs 85%) |
| **Voting Consistency** | Strong (transactional) | Eventual (async) | Strong: prevents double voting, slightly higher latency (+10ms) |
| **Comment Nesting** | 10 levels with adjacency list | Unlimited depth with CTE | Adjacency list: O(1) depth queries, limits discourse depth |
| **Search Implementation** | Elasticsearch | MySQL FULLTEXT | ES: relevance scoring, 50x faster, costs 3x more |
| **Real-time Updates** | WebSocket + Kafka | Polling every 5s | WebSocket: real-time, 90% bandwidth savings |
| **Video Storage** | S3 + CloudFront | Self-hosted | S3: operational simplicity, costs 2.5x video encoding |
| **Database** | PostgreSQL sharded | MongoDB | PG: ACID, complex queries; MongoDB: higher throughput, eventual consistency |
| **Cache Invalidation** | Event-driven + TTL | Explicit invalidation | Event-driven: easier maintenance, occasional stale reads |

### Alternative Architectures

**Option 1: Monolithic Database (No Sharding)**
- Single PostgreSQL primary with 3 replicas
- Simpler operations, no cross-shard joins
- Trade-off: Max 10K QPS bottleneck, expensive vertical scaling
- Suitable for: Early stage (100K DAU), not for Reddit scale

**Option 2: Graph Database for Comments (Neo4j)**
- Model comments as nodes, relationships as edges
- Natural tree queries, easy traversal
- Trade-off: Slower writes, harder to scale, overkill for this use case
- Suitable for: Complex relationship queries, not comment threading

**Option 3: Pull-Based Feed (vs. Push)**
- Compute feed on-demand when user requests
- No pre-computed feed cache
- Trade-off: 200ms→500ms latency increase, no spike handling
- Suitable for: Small communities, not 170M DAU

**Option 4: Redis as Primary Store**
- Store posts/comments in Redis with persistence
- Cache + DB combined
- Trade-off: Limited query flexibility, data loss on corruption, costs 10x
- Suitable for: Leaderboards, not permanent content

---

## 11. Summary

Reddit's system design requires handling 430M users with 118K peak QPS across posts, comments, and voting. The solution uses PostgreSQL sharding by communityId with Redis caching for hot data, Elasticsearch for full-text search, and Kafka for event-driven asynchronicity. Critical to the design is strong consistency for voting through distributed locks and transactional isolation, while feeds leverage eventual consistency with 1-hour cache TTL. Comment threading uses denormalized depth and materialized paths to handle 10-level nesting efficiently. Multi-region setup with automatic failover ensures 99.99% availability. Scalability is achieved through stateless API servers (50 read, 30 write, 20 comment instances), horizontal database sharding, and Redis clustering. Comprehensive monitoring via Datadog, Prometheus, and ELK tracks latency, error rates, and cache performance.

---

## 12. References

- [Designing Data-Intensive Applications](https://dataintensive.fund/) - Martin Kleppmann (Chapters 5-7: Replication, Partitioning)
- [Reddit's System Architecture (2018)](https://redditblog.com/) - Site Reliability Engineering approaches
- [Elastic Search Guide](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html) - Full-text search at scale
- [PostgreSQL Replication & Sharding](https://wiki.postgresql.org/wiki/Replication,_Clustering,_and_Connection_Pooling)
- [Kafka Documentation](https://kafka.apache.org/documentation/) - Event streaming
- [Redis Cluster Tutorial](https://redis.io/docs/management/scaling/) - Horizontal scaling with consistent hashing
- [Distributed Locking with Redis](https://redis.io/commands/set/) - NX/EX patterns
- [Twitter's Snowflake ID Generation](https://blog.twitter.com/engineering/en_us/a/2010/announcing-snowflake) - Distributed ID generation
- [Google File System](https://research.google/pubs/the-google-file-system/) - Replication and durability
