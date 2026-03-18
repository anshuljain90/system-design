# System Design: Facebook News Feed

## 1. Requirements Clarification

### Functional Requirements
1. **Generate Feed**: Create personalized news feed for logged-in users
2. **Ranking**: Rank posts by relevance, recency, engagement
3. **Pagination**: Support cursor-based pagination for infinite scroll
4. **Hide/Mute**: Allow users to hide/mute specific people or posts
5. **Refresh**: Support manual and auto-refresh
6. **Real-time Updates**: New posts appear without page refresh
7. **Edge Cases**: Handle private accounts, blocked users, deleted posts
8. **Trending**: Show trending topics in feed context

### Non-Functional Requirements
- **Latency**: <1s for feed generation (p99)
- **Availability**: 99.99%
- **Consistency**: Eventual (acceptable 5-10 sec delay)
- **Scalability**: 1B+ users, 500M+ DAU
- **Data Volume**: Billions of posts daily
- **Personalization**: Multi-factor ranking algorithm

### Out of Scope
- Video streaming/processing
- Advanced ML/deep learning recommendations
- Ad insertion (basic ranking only)
- Mobile-specific optimizations
- Offline functionality

---

## 2. Back-of-the-Envelope Estimation

### Scale
- **Total Users**: 3 billion
- **Daily Active Users**: 500 million (feed fetches)
- **Average friends per user**: 300
- **Posts per day**: 2 billion
- **Requests per second**:
  - Feed reads: 200K RPS (500M DAU / 2500s avg session)
  - Pagination (next page): 50K RPS
  - Total: ~250K RPS peak

### Storage for Feed Data
- **User feed cache**: 500M active users × 100 posts × 500 bytes = 25 TB (impractical)
- **Practical cache**: 10M hot users × 50 posts × 500 bytes = 250 GB
- **Feed history in DB**: Serve via pagination (don't cache all)

### Computation
- **Ranking algorithm**:
  - Per post: 50-100 features (recency, likes, comments, shares, etc.)
  - 50 posts to rank: 2500-5000 calculations per request
  - 200K RPS × 2500 = 500M calculations/s (requires distributed ranking)

### Bandwidth
- **Feed response**: 200K RPS × 100 posts × 5 KB = 100 GB/s (too large, need pagination)
- **Per-page**: 20 posts × 5 KB = 100 KB per request
- **200K RPS × 100 KB = 20 TB/s** (no, this is wrong calculation)
- **Realistic**: 200K RPS × 100 KB = 20 GB/s (after compression)

---

## 3. API Design

### REST Endpoints

#### Get News Feed
```
GET /api/v1/feed?limit=20&cursor=<cursor>

Response:
{
  "feed": [
    {
      "post_id": "post_123",
      "author_id": "user_456",
      "author": {
        "user_id": "user_456",
        "name": "John Doe",
        "profile_picture": "...",
        "is_friend": true
      },
      "content": {
        "text": "Just finished a great book!",
        "images": ["url1", "url2"],
        "links": [{"title": "...", "url": "..."}]
      },
      "metadata": {
        "created_at": "2026-03-17T10:30:00Z",
        "updated_at": "2026-03-17T10:35:00Z"
      },
      "engagement": {
        "likes": 250,
        "comments": 45,
        "shares": 12,
        "liked_by_me": true,
        "saved_by_me": false
      },
      "ranking_score": 0.85,
      "visibility": "FRIENDS"
    }
  ],
  "next_cursor": "cursor_abc123",
  "has_more": true
}
```

#### Refresh Feed
```
GET /api/v1/feed/refresh?since_timestamp=<timestamp>
-- Fetch only new posts since last fetch
Response:
{
  "new_posts": [/* new posts */],
  "new_post_count": 5
}
```

#### Hide Post
```
POST /api/v1/feed/{post_id}/hide
{ "reason": "not_interested|spam|already_seen" }
```

#### Mute User
```
POST /api/v1/users/{user_id}/mute
{ "duration_days": 30 }

DELETE /api/v1/users/{user_id}/mute
```

#### Get Trending Topics
```
GET /api/v1/feed/trending?region=US&limit=10

Response:
{
  "trends": [
    {
      "trend_id": "trend_123",
      "title": "#SystemDesign",
      "description": "Trending worldwide",
      "post_count": 50000,
      "url": "facebook.com/search/?q=%23SystemDesign"
    }
  ]
}
```

---

## 4. Data Model / Schema Design

### Database Choice Justification
- **Feed Index DB**: Cassandra (denormalized user timeline)
- **Post DB**: PostgreSQL or Cassandra (immutable posts)
- **Ranking Features DB**: Cassandra (like counts, comment counts)
- **User Signals DB**: Cassandra (user interactions: likes, views, clicks)
- **Cache**: Redis (hot feeds, user preferences)

### Schema Design

#### User Feed Timeline (Cassandra) - Denormalized for Read Speed
```sql
CREATE TABLE feed_timeline (
  user_id BIGINT,
  ranking_score FLOAT,  -- Precomputed ranking for sorting
  post_id BIGINT,
  author_id BIGINT,
  created_at TIMESTAMP,
  PRIMARY KEY ((user_id), ranking_score DESC, post_id)
) WITH CLUSTERING ORDER BY (ranking_score DESC);
```

#### Posts with Full Content (Cassandra)
```sql
CREATE TABLE posts (
  post_id BIGINT PRIMARY KEY,
  author_id BIGINT,
  text TEXT,
  images LIST<TEXT>,
  links LIST<FROZEN<link_type>>,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  visibility VARCHAR(20),  -- PUBLIC, FRIENDS, PRIVATE
  deleted_at TIMESTAMP  -- Soft delete
);

CREATE INDEX idx_posts_author_id ON posts(author_id);
CREATE INDEX idx_posts_created_at ON posts(created_at);
```

#### Post Engagement Metrics (Cassandra)
```sql
CREATE TABLE post_engagement (
  post_id BIGINT PRIMARY KEY,
  like_count INT,
  comment_count INT,
  share_count INT,
  view_count INT,
  click_count INT,
  updated_at TIMESTAMP
);
```

#### User Interactions/Signals (Cassandra)
```sql
CREATE TABLE user_interactions (
  post_id BIGINT,
  user_id BIGINT,
  interaction_type VARCHAR(20),  -- VIEW, LIKE, COMMENT, SHARE, CLICK
  timestamp TIMESTAMP,
  duration_seconds INT,  -- For views
  PRIMARY KEY ((post_id), timestamp DESC, user_id)
) WITH CLUSTERING ORDER BY (timestamp DESC);

CREATE INDEX idx_interactions_user ON user_interactions(user_id);
```

#### User Preferences (PostgreSQL)
```sql
CREATE TABLE user_preferences (
  user_id BIGINT PRIMARY KEY,
  muted_users BIGINT[] DEFAULT '{}',
  hidden_posts BIGINT[] DEFAULT '{}',
  notification_settings JSONB,
  feed_settings JSONB,  -- {"show_reels": true, "show_ads": true}
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Feed Ranking Features (Redis + Cassandra)
```
Redis (hot, frequently updated):
HASH user:123:feed_config {
  "algorithm_version": "v2.3",
  "weights": '{"recency":0.2,"engagement":0.4,"social":0.3,"quality":0.1}',
  "filters": '["no_adult","no_politics"]'
}

Cassandra (durable, historical):
CREATE TABLE ranking_features (
  post_id BIGINT,
  feature_name VARCHAR(50),  -- "likes_per_hour", "comment_sentiment", etc.
  feature_value FLOAT,
  computed_at TIMESTAMP,
  PRIMARY KEY ((post_id), feature_name, computed_at DESC)
);
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌────────────────────────────────────────────────┐
│         User (Web/Mobile Client)               │
└──────────────┬─────────────────────────────────┘
               │
        ┌──────▼──────────────┐
        │ CDN / Load Balancer │
        │ (Cloudflare, ALB)   │
        └──────┬──────────────┘
               │
    ┌──────────┼──────────┐
    │          │          │
 ┌──▼──┐   ┌──▼──┐   ┌──▼────┐
 │API-1│   │API-2│   │API-N  │ (Feed API servers)
 └──┬──┘   └──┬──┘   └───┬───┘
    │         │         │
    └─────────┼─────────┘
              │
    ┌─────────▼────────────┐
    │ Feed Service (Go)    │
    │ - Query builder      │
    │ - Ranking engine     │
    │ - Filtering          │
    │ - Pagination logic   │
    └────┬────────────────┘
         │
    ┌────┴──────────────┬─────────────┬──────────┐
    │                   │             │          │
┌───▼──┐      ┌─────────▼──┐  ┌──────▼──┐ ┌──▼────┐
│Cache │      │PostgreSQL  │  │Cassandra│ │Redis  │
│Redis │      │(Prefs,     │  │(Timeline,│ │Feed   │
│      │      │Users)      │  │Posts,    │ │Config │
└──────┘      └────────────┘  │Metrics) │ └───────┘
                               └─────────┘
                                    │
                           ┌────────▼─────────┐
                           │Ranking Pipeline  │
                           │ - Feature Eng.   │
                           │ - ML Scoring     │
                           │ - Re-ranking     │
                           └──────────────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    │               │               │
              ┌─────▼────┐   ┌──────▼──┐    ┌──────▼───┐
              │ Kafka    │   │Spark    │    │Flink     │
              │(Events)  │   │(Batch)  │    │(Streaming)
              └──────────┘   └─────────┘    └──────────┘
```

### Component Table

| Component | Purpose | Technology | Scale |
|-----------|---------|-----------|-------|
| **API Gateway** | Request routing, auth | NGINX / Kong | 250K RPS |
| **Feed Service** | Build personalized feed | Go / Scala | 200K RPS |
| **Ranking Engine** | Score and rank posts | Go (in-memory) | 200K RPS |
| **Feature Cache** | Hot ranking features | Redis | 500GB |
| **Preference Store** | User mute/hide list | PostgreSQL | 5K RPS |
| **Feed Index DB** | User feed timeline | Cassandra | 200K RPS read |
| **Post DB** | Post content | Cassandra | 100K RPS |
| **Metrics DB** | Engagement stats | Cassandra | 50K RPS |
| **Signals DB** | User interactions | Cassandra | 500K write RPS |
| **Feature Pipeline** | Compute ranking features | Spark / Flink | Batch + Stream |
| **Ranking Model** | ML model scoring | TensorFlow Serving | 200K RPS |
| **Message Queue** | Event streaming | Kafka | 500K msg/s |

### Core Workflow - Feed Generation with Sequence Diagram

#### Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant Client as User Client
    participant LB as Load Balancer
    participant API as API Gateway
    participant FS as Feed Service
    participant Cache as Redis Cache
    participant Cassandra as Cassandra DB
    participant Ranker as Ranking Engine
    participant PG as PostgreSQL

    Client->>LB: GET /api/v1/feed?limit=20&cursor=null
    LB->>API: Forward request
    API->>FS: Build feed (user_id=123, limit=20)

    FS->>Cache: GET feed:123 (check if fresh)
    alt Cache Hit & Fresh
        Cache-->>FS: 20 post_ids (30ms)
    else Cache Miss or Stale
        FS->>PG: SELECT muted_users, hidden_posts FROM user_preferences WHERE user_id=123
        PG-->>FS: Preferences (50ms)

        FS->>Cassandra: SELECT post_id, author_id, created_at FROM feed_timeline WHERE user_id=123 LIMIT 100
        Cassandra-->>FS: Candidate posts (150ms)

        FS->>Cassandra: Batch fetch post_engagement (likes, comments, shares)
        Cassandra-->>FS: Engagement metrics (100ms)

        FS->>Cache: GET ranking_features:post_123, :post_456, ... (batch)
        Cache-->>FS: Feature vectors for posts (50ms)

        FS->>Ranker: Rank 100 candidates with features
        Ranker-->>FS: Ranked list (50ms - in-memory scoring)
    end

    FS->>Cassandra: Fetch full post content for top 20
    Cassandra-->>FS: Post data (100ms)

    FS->>Cache: SET feed:123 (20 posts, TTL=2min)

    FS->>API: Return 20 posts + cursor
    API->>Client: JSON (total: ~500ms)

    Client->>Client: Render feed, show posts

    Client->>LB: GET /api/v1/feed/refresh?since_timestamp=<ts>
    LB->>API: Forward request
    API->>FS: Get new posts since timestamp
    FS->>Cassandra: SELECT post_id FROM feed_timeline WHERE user_id=123 AND created_at > ? LIMIT 10
    Cassandra-->>FS: New post_ids (100ms)
    FS->>API: Return new posts
    API->>Client: JSON (total: ~150ms)

    Client->>Client: Prepend new posts to feed
```

#### Step-by-Step Workflow

1. **User requests feed**:
   - Client sends `GET /api/v1/feed?limit=20&cursor=null`
   - Load balancer routes to Feed API server

2. **Check cache**:
   - Redis: `GET feed:{user_id}` (check TTL)
   - If hit and fresh (< 2 min old), return cached posts
   - If miss or stale, proceed to database

3. **Load user preferences**:
   - PostgreSQL: Fetch muted users and hidden posts
   - ~50ms for small lists

4. **Fetch candidate posts**:
   - Cassandra: `SELECT post_id FROM feed_timeline WHERE user_id=? LIMIT 100`
   - Returns 100 most recently published posts from friends
   - ~150ms (sorted by clustering key)

5. **Fetch engagement metrics**:
   - Batch query Cassandra for like/comment/share counts
   - ~100ms

6. **Load ranking features**:
   - Redis: Fetch precomputed features (likes/hour, sentiment, etc.)
   - ~50ms (cache lookup)

7. **Rank posts**:
   - In-memory ranking engine scores each of 100 posts
   - Factors: recency (0.2), engagement (0.4), social (0.3), quality (0.1)
   - Filter out muted users and hidden posts
   - Sort by score, select top 20
   - ~50ms (in-memory computation)

8. **Fetch full content**:
   - Cassandra: Get post text, images, links for top 20
   - ~100ms (batch)

9. **Cache result**:
   - Store in Redis with 2-minute TTL
   - Return to client with pagination cursor

10. **Client renders**:
    - Display 20 posts on mobile/web
    - Total latency: ~500ms (p99)

11. **Real-time refresh** (optional):
    - User manually refreshes or auto-refresh fires
    - Query new posts since last fetch timestamp
    - ~150ms (only new posts)

---

## 6. Deep Dive

### Component 1: Ranking Algorithm (Multi-Factor Scoring)

#### Problem
- Different posts should rank differently
- Need to balance freshness, engagement, social signals, quality
- Ranking changes as posts age and accumulate engagement

#### Solution: Weighted Scoring with Real-time Features

```python
def rank_feed(user_id, candidate_posts, preferences):
    """
    Rank posts using multi-factor algorithm.
    Factors: recency, engagement, social, quality
    """
    # Weights (tuned via A/B testing)
    WEIGHTS = {
        'recency': 0.20,
        'engagement': 0.40,
        'social': 0.25,
        'quality': 0.15
    }

    scored_posts = []

    for post in candidate_posts:
        # Skip muted users and hidden posts
        if post.author_id in preferences['muted_users']:
            continue
        if post.post_id in preferences['hidden_posts']:
            continue

        # Skip if user blocked the poster or post is private
        if post.visibility == 'PRIVATE' and post.author_id != user_id:
            continue

        # Compute recency score (1.0 for recent, decay over time)
        age_hours = (now - post.created_at).total_seconds() / 3600
        recency_score = 1.0 / (1.0 + 0.1 * age_hours)  # Decay function

        # Compute engagement score (normalized 0-1)
        engagement_score = min(1.0, (
            post.like_count * 0.5 +
            post.comment_count * 2.0 +
            post.share_count * 5.0
        ) / 1000)  # Normalize by scaling

        # Compute social score (mutual friends, connection strength)
        mutual_friends = count_mutual_friends(user_id, post.author_id)
        social_score = min(1.0, mutual_friends / 50)  # Normalize by 50 mutual friends

        # Compute quality score (user feedback, media presence, etc.)
        has_media = 1.0 if post.images or post.links else 0.5
        quality_score = has_media * (0.5 + 0.5 * post.engagement_rate)

        # Compute final score
        final_score = (
            WEIGHTS['recency'] * recency_score +
            WEIGHTS['engagement'] * engagement_score +
            WEIGHTS['social'] * social_score +
            WEIGHTS['quality'] * quality_score
        )

        scored_posts.append({
            'post_id': post.post_id,
            'score': final_score,
            'components': {
                'recency': recency_score,
                'engagement': engagement_score,
                'social': social_score,
                'quality': quality_score
            }
        })

    # Sort by score descending
    ranked = sorted(scored_posts, key=lambda x: x['score'], reverse=True)

    return ranked[:20]  # Return top 20
```

#### Feature Computation (Batch Pipeline)
```python
# Spark batch job (hourly):
def compute_ranking_features():
    """Compute expensive features and cache in Redis"""

    # Get all posts from last 7 days
    recent_posts = spark.read.cassandra(...).filter("created_at > now - 7d")

    # Compute per-post features
    features = recent_posts.select(
        "post_id",
        # Recency-adjusted engagement
        (col('like_count') / (col('age_hours') + 1)).alias('likes_per_hour'),
        (col('comment_count') / (col('age_hours') + 1)).alias('comments_per_hour'),

        # Engagement ratios
        (col('like_count') / col('view_count')).alias('like_rate'),
        (col('comment_count') / col('view_count')).alias('comment_rate'),

        # Viral potential
        ((col('share_count') + col('comment_count')) / col('like_count')).alias('virality_score'),

        # Content quality (from feedback)
        col('user_feedback_score').alias('quality_score')
    )

    # Cache in Redis for fast lookup
    for feature_row in features.collect():
        redis.set(f"post_features:{feature_row.post_id}", json.dumps(feature_row))
```

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Weighted Linear Model** | Fast, interpretable, easy to tune | Less accurate than ML models, requires manual weights |
| **ML Model (LambdaMART)** | Highly accurate, learns complex interactions | Slow (inference), harder to debug, requires labeled data |
| **Collaborative Filtering** | Learns user preferences | Sparsity problem, cold-start for new users/posts |
| **Hybrid** | Best accuracy, balances speed | Complex, more engineering effort |

---

### Component 2: Feed Refresh & Real-time Updates

#### Problem
- Users expect new posts to appear without refresh
- Can't re-compute entire feed every second (expensive)
- WebSocket connections are stateful and hard to scale

#### Solution: Long Polling + Incremental Updates + WebSocket Fallback

```
Approach 1: Periodic Fetch (Simple, stateless)
- Client polls /api/v1/feed/refresh?since_timestamp=X every 30-60s
- Server returns only NEW posts since timestamp
- Client prepends to existing feed

Approach 2: WebSocket (Real-time, stateful)
- Client opens WebSocket connection
- Server pushes new posts as they're published
- Fallback: Long polling if WebSocket unavailable

Approach 3: Server-Sent Events (Compromise)
- One-way streaming from server
- Real-time, simpler than WebSocket
```

#### Implementation
```python
# Option 1: Long Polling Endpoint
@app.get("/api/v1/feed/refresh")
def refresh_feed(user_id: int, since_timestamp: datetime):
    """Fetch posts published after since_timestamp"""

    # Query only posts created after timestamp
    new_posts = cassandra.execute(
        """SELECT post_id, author_id, created_at FROM feed_timeline
           WHERE user_id=? AND created_at > ?
           LIMIT 10""",
        (user_id, since_timestamp)
    )

    # Rank and return
    ranked = rank_feed(user_id, new_posts, get_preferences(user_id))

    return {
        "new_posts": ranked,
        "new_post_count": len(ranked),
        "next_refresh_at": datetime.now() + timedelta(seconds=60)
    }

# Option 2: WebSocket for Real-time
@app.websocket("/ws/feed/{user_id}")
async def websocket_feed(websocket: WebSocket, user_id: int):
    await websocket.accept()

    # Subscribe to user's feed events
    redis_sub = redis.subscribe(f"feed_updates:{user_id}")

    try:
        async for message in redis_sub.listen():
            if message['type'] == 'message':
                # New post published to user's followers
                post_id = message['data']
                post = get_post(post_id)
                await websocket.send_json({
                    "type": "new_post",
                    "post": post
                })
    except Exception as e:
        logging.error(f"WebSocket error: {e}")
    finally:
        await websocket.close()

# When post is published, emit event:
def publish_post(author_id, post_text, ...):
    post_id = create_post(author_id, post_text, ...)

    # Get author's followers
    followers = get_followers(author_id)

    # Emit event to Kafka
    for follower in followers:
        kafka.produce(f'feed_updates', {
            'type': 'post_created',
            'user_id': follower,
            'post_id': post_id,
            'author_id': author_id
        })

        # If follower is online via WebSocket, push immediately
        redis.publish(f"feed_updates:{follower}", post_id)
```

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Long Polling** | Stateless, simple, works everywhere | ~30-60s delay, more requests, higher latency |
| **WebSocket** | Real-time, instant updates | Stateful per connection, harder to scale |
| **Server-Sent Events** | One-way, simpler than WS | Still one connection per user |
| **Push Notifications** | Offloads to FCM/APNS, works offline | Delay (seconds), external dependency |

---

### Component 3: Handling Edge Cases & Consistency

#### Problem
- User deletes a post → remove from all feeds immediately
- User blocks another user → hide all their posts
- Post privacy changes → update visibility
- Stale read from feed cache (user sees deleted post for 2 minutes)

#### Solution: Event-Driven Invalidation + Soft Deletes

```python
def delete_post(post_id):
    """Soft delete post (mark deleted, but keep for history)"""

    # Mark post as deleted (soft delete)
    cassandra.execute(
        "UPDATE posts SET deleted_at=now() WHERE post_id=?",
        (post_id,)
    )

    # Get post's author and their followers
    post = get_post(post_id)
    author_id = post.author_id
    followers = get_followers(author_id)

    # Emit event to Kafka
    kafka.produce('feed_events', {
        'event': 'post_deleted',
        'post_id': post_id,
        'author_id': author_id
    })

    # Invalidate feed caches for all followers
    for follower in followers:
        redis.delete(f"feed:{follower}")

def block_user(user_id, blocked_user_id):
    """Block user and hide their posts from feed"""

    # Store block relationship
    postgres.execute(
        "INSERT INTO blocks (user_id, blocked_user_id) VALUES (?, ?)",
        (user_id, blocked_user_id)
    )

    # Invalidate feed cache
    redis.delete(f"feed:{user_id}")

    # Emit event
    kafka.produce('feed_events', {
        'event': 'user_blocked',
        'user_id': user_id,
        'blocked_user_id': blocked_user_id
    })

def get_feed_with_consistency(user_id, limit=20):
    """Fetch feed with additional filtering for consistency"""

    # Get feed from cache/DB
    cached_feed = redis.get(f"feed:{user_id}")

    if cached_feed:
        posts = cached_feed
    else:
        # Fetch from Cassandra
        posts = cassandra.query_feed_timeline(user_id, limit=100)

    # Filter out:
    # 1. Deleted posts
    # 2. Posts from blocked users
    # 3. Posts from muted users
    # 4. Private posts (if not authorized)

    filtered_posts = []
    for post in posts:
        if post.deleted_at is not None:
            continue  # Skip deleted

        if is_blocked(user_id, post.author_id):
            continue  # Skip if author blocked

        if is_muted(user_id, post.author_id):
            continue  # Skip if author muted

        if post.visibility == 'PRIVATE' and post.author_id != user_id:
            continue  # Skip private posts not authored by user

        filtered_posts.append(post)

        if len(filtered_posts) >= limit:
            break

    return filtered_posts
```

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Soft Delete + Filtering** | Flexible, can restore posts, preserves history | Extra filtering on read, lag to cache invalidation |
| **Hard Delete** | Fast deletes, clean | Can't restore, need careful cleanup |
| **Delete Flag + Background Job** | Deferred cleanup | Eventually consistent |
| **Event-Driven Invalidation** | Real-time, consistent | More complex logic |

---

## 7. Scalability & Performance

### Scaling Per Layer

#### API Layer (Feed Service)
- **Horizontal**: 50-100 servers, auto-scale on CPU > 70%
- **Per server**: ~3K RPS (with 2 CPU cores)
- **Total capacity**: 200K RPS

#### Ranking Layer
- **In-memory ranking**: 50-100 scoring nodes
- **Model serving**: TensorFlow Serving or similar (GPU optional)
- **Throughput**: 2-5K RPS per node

#### Data Layer

**Cassandra** (Feed Timeline):
- **Ring**: 512 nodes across 3 data centers
- **Replication Factor**: 3
- **Sharding**: By user_id (automatic)
- **Throughput**: 200K read RPS

**PostgreSQL** (Preferences):
- **Sharding**: 128 shards by user_id
- **Replicas**: 3 per shard
- **Throughput**: 10K RPS (mostly cache hits)

**Redis** (Cache):
- **Cluster**: 32 nodes
- **Capacity**: 1 TB (feed caches)
- **Throughput**: 200K RPS

### Query Optimization

#### Feed Query (Cassandra)
```sql
-- Well-optimized query:
SELECT post_id, author_id, created_at
FROM feed_timeline
WHERE user_id=? ORDER BY created_at DESC LIMIT 100

-- Performance:
-- - user_id is partition key: O(1) lookup
-- - created_at is clustering key (DESC): O(100) scan
-- - Total: ~150ms
```

#### Engagement Query (Cassandra)
```sql
-- Batch query for engagement metrics:
SELECT post_id, like_count, comment_count, share_count
FROM post_engagement
WHERE post_id IN (?, ?, ?, ...)

-- Parallel execution across nodes
-- Total: ~100ms for 100 posts
```

### Caching Strategy

#### Multi-Level Caching
```
1. Browser/App Cache: 24 hours (static assets, old feed)
2. Redis Cache (L1): 2-5 minutes (feed, user preferences)
   - Key: feed:{user_id}
   - TTL: 2 minutes (refresh on expiry)
3. Redis Cache (L2): 1 hour (ranking features)
   - Key: post_features:{post_id}
4. Cassandra Cache (built-in): Row cache disabled (prefer application cache)
5. Cassandra Disk: Permanent storage
```

#### Cache Invalidation Strategy
```python
def invalidate_feed_cache(user_id):
    """Invalidate when user's feed changes"""
    redis.delete(f"feed:{user_id}")

def invalidate_post_features(post_id):
    """Invalidate when post engagement changes"""
    redis.delete(f"post_features:{post_id}")

# On events:
# - Post created: invalidate followers' feed caches
# - Post deleted: invalidate followers' feed caches
# - Post engagement update: invalidate post_features
# - User mutes/hides post: invalidate user's feed cache
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|-----------|
| **Feed Service down** | Feed unavailable | Load balancer redirects to healthy servers |
| **Cassandra node fails** | Temporary latency spike | RF=3, read quorum=1 maintains availability |
| **Redis cache fails** | Cache miss, fallback to DB | Replication RF=2, cache-aside pattern |
| **PostgreSQL fails** | User preferences unavailable | Failover replica, default preferences |
| **Ranking model fails** | Fallback to simple recency | Fallback algorithm, no ML |
| **Kafka fails** | Feed invalidation delayed | Broker replication, catch-up processing |
| **Data center fails** | 30-60s downtime | Failover to standby DC |

### Durability & Consistency

#### Feed Data Durability
- **Cassandra RF=3**: Post data durable after 2 replicas ACK
- **PostgreSQL**: Preferences replicated via streaming replication
- **Redis**: Non-critical cache, can be rebuilt

#### Eventual Consistency Window
- **Feed cache TTL**: 2 minutes (worst-case staleness)
- **New posts appear**: Within 1 minute (polling interval)
- **Deleted posts removed**: Within 2-5 minutes (cache invalidation)
- **Engagement counts**: Within 1 minute (feature cache refresh)

### Availability Targets

| Component | Availability | RTO | RPO |
|-----------|--------------|-----|-----|
| **Feed Service** | 99.99% | <10s | N/A |
| **Cassandra** | 99.999% | <30s (self-heal) | 0 (RF=3) |
| **PostgreSQL** | 99.99% | <30s (failover) | <1s |
| **Redis** | 99.9% | <1min | <1min |
| **Overall** | 99.99% | <30s | <1min |

---

## 9. Monitoring & Observability

### Key Metrics Table

| Metric | Target | Alert | Tool |
|--------|--------|-------|------|
| **Feed Latency (p99)** | <1s | >1.5s | Prometheus + Grafana |
| **Feed Latency (p50)** | <300ms | >500ms | Prometheus |
| **Ranking Latency (p99)** | <100ms | >200ms | Prometheus |
| **Cache Hit Rate** | >80% | <70% | Redis INFO |
| **Cassandra Latency (p99)** | <100ms | >150ms | Cassandra metrics |
| **Error Rate** | <0.1% | >0.5% | Prometheus |
| **Stale Feed Rate** | <1% | >5% | Custom metrics |
| **Posts Per Feed** | 20 avg | <15 | Custom metrics |

### Logging & Tracing

#### Structured Logs
```json
{
  "timestamp": "2026-03-17T10:30:00Z",
  "service": "feed-service",
  "trace_id": "abc123",
  "user_id": "user_123",
  "event": "feed_generated",
  "latency_ms": 480,
  "post_count": 20,
  "cache_hit": false,
  "ranking_algorithm": "v2.3",
  "ranking_time_ms": 45
}
```

#### Distributed Tracing
```
GET /api/v1/feed
├─ Auth Check (8ms)
├─ Preferences Load (45ms)
├─ Cache Check (5ms)
├─ Cassandra Query (150ms)
├─ Ranking (45ms)
├─ Content Fetch (100ms)
├─ Serialization (20ms)
└─ Total: 373ms
```

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Choice | Rationale | Alternative |
|----------|--------|-----------|-------------|
| **Feed Index DB** | Cassandra (denormalized) | Write-optimized, fast reads | PostgreSQL (slower for huge datasets) |
| **Ranking Algorithm** | Weighted linear model | Fast, tunable, interpretable | ML model (slower, harder to debug) |
| **Real-time Updates** | Long polling + WebSocket fallback | Stateless + real-time | Pure WebSocket (hard to scale) |
| **Cache TTL** | 2 minutes | Balance freshness vs load | 5 min (stale), 30 sec (high hit rate) |
| **Soft vs Hard Delete** | Soft delete | Restorable, preserves history | Hard delete (fast, can't restore) |
| **Filtering** | Application-level | Flexible, handles edge cases | DB-level (harder to scale) |

---

## 11. Summary

Facebook's News Feed is the core product serving 500M+ DAU with <1s latency. The system uses **Cassandra for denormalized feed timelines** (fast reads), **PostgreSQL for user preferences** (strong consistency), and **Redis for feed caching** (2-minute TTL). A **weighted multi-factor ranking algorithm** balances recency, engagement, social signals, and quality. **Long polling with WebSocket fallback** delivers real-time updates without stateful connections. **Soft deletes, event-driven invalidation, and application-level filtering** handle edge cases and consistency. The architecture achieves 99.99% availability with <500ms p99 latency through strategic caching, denormalization, and distributed ranking.

---

## 12. References

1. [Facebook's News Feed Algorithm (Meta Engineering)](https://www.facebook.com/careers/life/the-latest-on-our-feed-algorithm)
2. [Cassandra at Facebook Scale](https://cassandra.apache.org/)
3. [Scaling Feed Generation at LinkedIn](https://engineering.linkedin.com/linkedin-feed)
4. [Real-time Ranking at Twitter](https://blog.twitter.com/engineering/)
5. [Designing News Feeds (System Design One)](https://systemdesign.one/facebook-news-feed/)
6. [Feature Engineering for ML (Uber ML)](https://eng.uber.com/machine-learning/)
