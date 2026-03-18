# System Design: Instagram

## 1. Requirements Clarification

### Functional Requirements
1. **Photo Upload**: Upload, store, serve photos at scale
2. **Photo Feed**: Retrieve user's feed (photos from followed users)
3. **Stories**: Ephemeral content (24-hour TTL)
4. **Search**: Search photos by tags, location, user
5. **Discovery**: Explore page (recommended photos)
6. **Engagement**: Like, comment on photos
7. **Direct Messages**: Messaging between users
8. **User Profiles**: Profile pages with all user's posts

### Non-Functional Requirements
- **Availability**: 99.99% uptime
- **Latency**: Feed <1s, Photo load <2s, Upload <3s
- **Scalability**: 1B+ users, 500M+ DAU
- **Data Durability**: 99.9999% (no photo loss)
- **Media Storage**: Efficient image storage and CDN delivery

### Out of Scope
- Video content (assume only photos)
- Advanced recommendation ML
- Analytics dashboards
- Monetization / ads
- Payment processing

---

## 2. Back-of-the-Envelope Estimation

### Scale
- **Total Users**: 1 billion
- **Daily Active Users (DAU)**: 500 million
- **Monthly Active Users (MAU)**: 700 million
- **Photos uploaded per day**: 100M (0.2 per DAU)
- **Requests per second**:
  - Feed reads: 40K RPS
  - Photo uploads: 1K RPS
  - Engagement (likes, comments): 30K RPS
  - Total: ~100K RPS peak

### Storage Estimation

#### Photo Storage
- **Photo size**: Avg 2 MB (after compression)
- **Daily uploads**: 100M photos/day × 2 MB = 200 TB/day
- **Annual storage**: 200 TB/day × 365 = 73 PB/year
- **Retention**: 7+ years (assume users keep photos)
- **Total storage**: ~500+ PB (uncompressed, with redundancy)

#### Metadata Storage
- **Per photo metadata**: ~500 bytes (caption, timestamp, location, tags)
- **100M photos/day × 500 bytes = 50 GB/day**
- **Annual**: 50 GB × 365 = 18.25 TB
- **7 years**: ~127 TB

#### Database Size
- **User profiles**: 1B users × 2 KB = 2 TB
- **Photo metadata**: 100M/day × 365 × 7 years × 500 bytes = ~127 TB
- **Comments**: Assume 5 comments per photo, 50B per comment
  - 100M photos/day × 5 comments × 50 bytes = 25 GB/day
  - 7 years: ~64 TB
- **Likes/Engagement**: 1B likes/day × 20 bytes = 20 GB/day
  - 7 years: ~52 TB
- **Total DB size**: ~250 TB

### Bandwidth
- **Outbound (CDN)**: 500M DAU × 50 photos viewed/day × 200 KB = 5 PB/day
  - Peak: 5 PB / 86400s = 58 Gbps (but CDN handles this)
- **Inbound (Uploads)**: 1K uploads/s × 2 MB = 2 GB/s
  - Peak: 5 GB/s during peak hours

### Cache
- **Hot photos in cache**: Top 10K photos × 2 MB = 20 GB
- **User feed cache**: 100M active users × 50 photos × 100 KB (thumb) = 500 TB (impractical)
  - Practical: Cache top 1M feeds × 50 photos × 10 KB = 500 GB

---

## 3. API Design

### REST Endpoints

#### Photo Upload
```
POST /api/v1/media/upload
Content-Type: multipart/form-data

Request:
{
  "photo": <binary>,
  "caption": "Beautiful sunset!",
  "location": { "lat": 37.7749, "lng": -122.4194, "name": "San Francisco" },
  "tags": ["#sunset", "#california", "#travel"]
}

Response:
{
  "photo_id": "photo_abc123",
  "status": "uploaded",
  "url": "https://cdn.instagram.com/photo/abc123",
  "created_at": "2026-03-17T10:30:00Z"
}
```

#### Get Photo
```
GET /api/v1/media/{photo_id}

Response:
{
  "photo_id": "photo_abc123",
  "user_id": "user_456",
  "user": {
    "id": "user_456",
    "username": "john_doe",
    "profile_picture_url": "...",
    "follower_count": 10000
  },
  "url": "https://cdn.instagram.com/photo/abc123",
  "caption": "Beautiful sunset!",
  "location": { "lat": 37.7749, "lng": -122.4194, "name": "San Francisco" },
  "tags": ["#sunset", "#california"],
  "created_at": "2026-03-17T10:30:00Z",
  "metrics": {
    "likes": 50000,
    "comments": 1200,
    "shares": 300
  },
  "comments": [
    {
      "comment_id": "comment_123",
      "user_id": "user_789",
      "text": "Gorgeous!",
      "created_at": "2026-03-17T10:35:00Z",
      "likes": 150
    }
  ],
  "liked_by_me": true
}
```

#### Get Feed
```
GET /api/v1/feed?limit=20&cursor=<cursor>

Response:
{
  "photos": [
    { /* photo object */ },
    ...
  ],
  "next_cursor": "cursor_xyz"
}
```

#### Search Photos
```
GET /api/v1/search/photos?q=sunset&limit=20
GET /api/v1/search/hashtags?q=%23sunset&limit=20
GET /api/v1/search/locations?q=Paris&limit=20

Response:
{
  "results": [
    {
      "type": "photo",
      "photo_id": "...",
      "thumbnail_url": "..."
    }
  ]
}
```

#### Stories
```
POST /api/v1/stories/upload
{ "photo": <binary>, "duration_hours": 24 }

GET /api/v1/stories/{user_id}
Response:
{
  "user_id": "user_456",
  "stories": [
    {
      "story_id": "story_123",
      "url": "https://cdn.instagram.com/story/123",
      "created_at": "2026-03-17T10:30:00Z",
      "expires_at": "2026-03-18T10:30:00Z",
      "views": 5000
    }
  ]
}
```

#### Like/Comment
```
POST /api/v1/media/{photo_id}/like
DELETE /api/v1/media/{photo_id}/like

POST /api/v1/media/{photo_id}/comments
{ "text": "Amazing photo!" }

GET /api/v1/media/{photo_id}/comments?limit=20
```

---

## 4. Data Model / Schema Design

### Database Choice Justification
- **Primary DB**: PostgreSQL (user data, metadata) + S3 (actual photos)
- **Timeline/Feed**: Cassandra (denormalized feed, write-optimized)
- **Cache**: Redis (feed cache, hot photos)
- **Search**: Elasticsearch (photos by tag/location)
- **Object Storage**: AWS S3 / Google Cloud Storage (photos)

### Schema Design

#### Users Table (PostgreSQL)
```sql
CREATE TABLE users (
  id BIGINT PRIMARY KEY,
  username VARCHAR(100) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  full_name VARCHAR(255),
  bio TEXT,
  profile_picture_url VARCHAR(500),
  follower_count INT DEFAULT 0,
  following_count INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  is_verified BOOLEAN DEFAULT FALSE,
  is_private BOOLEAN DEFAULT FALSE
);

CREATE INDEX idx_users_username ON users(username);
```

#### Photos Table (PostgreSQL + S3)
```sql
CREATE TABLE photos (
  photo_id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL REFERENCES users(id),
  caption TEXT,
  location_id BIGINT REFERENCES locations(id),
  s3_key VARCHAR(500),  -- s3://bucket/user_id/photo_id
  width INT,
  height INT,
  file_size INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_photos_user_id ON photos(user_id);
CREATE INDEX idx_photos_created_at ON photos(created_at);
CREATE INDEX idx_photos_location_id ON photos(location_id);
```

#### Photo Metadata (Elasticsearch)
```json
{
  "photo_id": "photo_abc123",
  "user_id": "user_456",
  "caption": "Beautiful sunset!",
  "location": "San Francisco, USA",
  "tags": ["#sunset", "#california", "#travel"],
  "created_at": "2026-03-17T10:30:00Z",
  "like_count": 50000,
  "comment_count": 1200
}
```

#### Feed Table (Cassandra)
```sql
CREATE TABLE user_feed (
  user_id BIGINT,
  photo_id BIGINT,
  author_id BIGINT,
  created_at TIMESTAMP,
  PRIMARY KEY ((user_id), created_at, photo_id)
) WITH CLUSTERING ORDER BY (created_at DESC);
```

#### Comments Table (Cassandra)
```sql
CREATE TABLE comments (
  photo_id BIGINT,
  comment_id BIGINT,
  user_id BIGINT,
  text TEXT,
  created_at TIMESTAMP,
  PRIMARY KEY ((photo_id), created_at, comment_id)
) WITH CLUSTERING ORDER BY (created_at DESC);

CREATE INDEX idx_comments_user_id ON comments(user_id);
```

#### Likes Table (Cassandra - Fast Writes)
```sql
CREATE TABLE likes (
  photo_id BIGINT,
  user_id BIGINT,
  created_at TIMESTAMP,
  PRIMARY KEY ((photo_id), user_id, created_at)
);
```

#### Tags Table (PostgreSQL)
```sql
CREATE TABLE tags (
  tag_id BIGINT PRIMARY KEY,
  tag_name VARCHAR(100) UNIQUE NOT NULL,
  photo_count INT DEFAULT 0
);

CREATE TABLE photo_tags (
  photo_id BIGINT,
  tag_id BIGINT,
  PRIMARY KEY (photo_id, tag_id)
);

CREATE INDEX idx_photo_tags_tag_id ON photo_tags(tag_id);
```

#### Locations Table (PostgreSQL)
```sql
CREATE TABLE locations (
  location_id BIGINT PRIMARY KEY,
  name VARCHAR(255),
  lat DECIMAL(9, 6),
  lng DECIMAL(9, 6),
  city VARCHAR(100),
  country VARCHAR(100),
  photo_count INT DEFAULT 0
);

CREATE INDEX idx_locations_lat_lng ON locations(lat, lng);
```

#### Stories Table (Cassandra - TTL)
```sql
CREATE TABLE stories (
  user_id BIGINT,
  story_id BIGINT,
  s3_key VARCHAR(500),
  created_at TIMESTAMP,
  expires_at TIMESTAMP,
  view_count INT,
  PRIMARY KEY ((user_id), created_at, story_id)
) WITH CLUSTERING ORDER BY (created_at DESC)
   AND default_time_to_live = 86400;  -- 24 hours TTL
```

#### Direct Messages Table (Cassandra)
```sql
CREATE TABLE direct_messages (
  conversation_id BIGINT,
  message_id BIGINT,
  sender_id BIGINT,
  recipient_id BIGINT,
  text TEXT,
  created_at TIMESTAMP,
  PRIMARY KEY ((conversation_id), created_at, message_id)
) WITH CLUSTERING ORDER BY (created_at DESC);
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────────┐
│           Clients (Web/Mobile/API)                          │
└──────────────┬────────────────────────────────────────────┘
               │
        ┌──────▼──────┐
        │ CDN (CloudFront, Cloudflare)
        │ Caches: photos, thumbnails, stories
        └──────┬──────┘
               │
        ┌──────▼──────────────┐
        │ Load Balancer (ALB) │
        └──────┬──────────────┘
               │
    ┌──────────┼──────────┐
    │          │          │
 ┌──▼─┐    ┌──▼─┐    ┌──▼──┐
 │API1│    │API2│    │API-N│ (Stateless, horizontally scaled)
 └──┬─┘    └──┬─┘    └──┬──┘
    │         │        │
    └─────────┼────────┘
              │
    ┌─────────▼──────────┐
    │ Service Layer      │
    │ - Feed Service     │
    │ - Search Service   │
    │ - Media Service    │
    │ - Comment Service  │
    └─────┬──────────────┘
          │
    ┌─────┴─────────────────┬──────────┬──────────┬──────────┐
    │                       │          │          │          │
┌───▼──┐          ┌────────▼──┐  ┌───▼──┐  ┌──▼────┐  ┌────▼──┐
│Cache │          │Postgres   │  │Cassandra  │Elasticsearch  │S3
│Redis │          │(Users,    │  │(Feed,     │(Search Index) │Bucket
│      │          │Photos,    │  │Comments)  │               │
└──────┘          │Metadata)  │  │           │               │
                  └───────────┘  └───────────┘               │
                                                  └───────────┘
                                                      │
                                                      │
                                  ┌──────────────────┴─────────┐
                                  │                            │
                           ┌──────▼──┐              ┌────────▼───┐
                           │ Kafka   │              │Image       │
                           │(Events) │              │Processing  │
                           └──────┬──┘              │Service     │
                                  │                └────┬───────┘
                           ┌──────▼──────┐              │
                           │Processors   │              │
                           │- Trending   │              │
                           │- Analytics  │              │
                           │- Indexing   │              │
                           └─────────────┘              │
                                                        │
                                                ┌───────▼───────┐
                                                │CDN Push Service│
                                                │- Thumbnails   │
                                                │- Compression  │
                                                └───────────────┘
```

### Component Table

| Component | Purpose | Technology | Throughput |
|-----------|---------|-----------|-----------|
| **Load Balancer** | Traffic distribution | AWS ALB | 100K+ concurrent |
| **API Gateway** | Rate limiting, auth | NGINX / Kong | 100K RPS |
| **Feed Service** | Generate user feed | Go / Node.js | 40K RPS |
| **Search Service** | Tag/location search | Go | 20K RPS |
| **Media Service** | Upload, retrieve photos | Go / Java | 1K upload RPS, 40K read RPS |
| **Cache Layer** | Hot data caching | Redis Cluster | 5 TB |
| **Primary DB** | User/metadata/tags | PostgreSQL (sharded) | 50K RPS |
| **Timeline DB** | Feed denormalization | Cassandra | 40K RPS read |
| **Comment DB** | Photo comments | Cassandra | 30K RPS |
| **Search Index** | Full-text search | Elasticsearch | 20K RPS |
| **Object Storage** | Photos, stories | S3 / GCS (multi-region) | 500+ PB |
| **CDN** | Photo delivery | CloudFront / Akamai | Multi-petabyte |
| **Message Queue** | Photo events | Kafka | 100K msg/s |
| **Image Processor** | Thumbnails, compression | Lambda / Job Queue | 1K jobs/s |

### Core Workflow - Feed Generation with Sequence Diagram

#### Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant User as User Client
    participant LB as Load Balancer
    participant API as API Gateway
    participant Feed as Feed Service
    participant Cache as Redis Cache
    participant Postgres as PostgreSQL
    participant Cassandra as Cassandra
    participant CDN as CDN

    User->>LB: GET /api/v1/feed?limit=20
    LB->>API: Forward request
    API->>Feed: Fetch feed (user_id=123, limit=20)

    Feed->>Cache: GET user_feed_cache:123
    alt Cache Hit (Hot Feed)
        Cache-->>Feed: 20 photo_ids (50ms)
    else Cache Miss
        Feed->>Postgres: SELECT user_id FROM follows WHERE follower_id=123
        Postgres-->>Feed: [user_456, user_789, ...] (100ms)
        Feed->>Cassandra: SELECT photo_id FROM user_feed WHERE user_id IN (...) LIMIT 100
        Cassandra-->>Feed: Photo_ids (150ms)
        Feed->>Cache: SET user_feed_cache:123 (20 items, TTL=5min)
    end

    Feed->>Cassandra: Fetch photo details (batch query)
    Cassandra-->>Feed: Photo metadata with like/comment counts (100ms)

    Feed->>Cache: Get photo_urls (thumbnails) for display
    Cache-->>Feed: URLs or miss

    Feed->>CDN: Fetch CDN URLs for thumbnails
    CDN-->>Feed: Thumbnail URLs (cloudfront, ~50ms)

    Feed->>API: Return 20 photos with engagement metrics
    API->>User: JSON response (total: ~400ms)

    User->>CDN: Load thumbnail images
    CDN-->>User: Images (cached, <200ms via CDN)

    User->>API: POST /api/v1/media/{photo_id}/like
    API->>Cassandra: Insert like (user_id, photo_id)
    Cassandra-->>API: ACK (50ms)
    API->>User: JSON response

    API->>Kafka: Emit like_event
    Kafka-->>Processor: Consume event
    Processor->>Cassandra: Increment photo like_count
    Processor->>Cache: Invalidate photo_cache:{photo_id}
```

#### Step-by-Step Workflow

1. **User requests feed**:
   - Client sends `GET /api/v1/feed?limit=20`
   - Load balancer routes to API server

2. **Feed Service queries cache**:
   - Check Redis for `user_feed_cache:{user_id}` (TTL=5 min)
   - If hit, return cached photo IDs (~50ms)
   - If miss, proceed to database

3. **Query follower list**:
   - PostgreSQL: `SELECT user_id FROM follows WHERE follower_id=?`
   - Get list of all followed users (~100ms)

4. **Fetch timeline data from Cassandra**:
   - `SELECT photo_id FROM user_feed WHERE user_id IN (...) LIMIT 100`
   - Cassandra returns 100 photo IDs in reverse chronological order (~150ms)

5. **Batch fetch photo metadata**:
   - Query Cassandra for each photo's caption, likes, comments
   - Return with engagement metrics (~100ms)

6. **Get CDN URLs for thumbnails**:
   - Fetch thumbnail URLs from cache or construct from S3
   - CDN serves pre-generated thumbnails (~50ms)

7. **Cache result**:
   - Store feed in Redis with 5-minute TTL
   - Repeat requests hit cache

8. **Return to client**:
   - Serialize photos with engagement state
   - Total latency: ~400-500ms (p99)

9. **Client renders images**:
   - Browser fetches thumbnails from CDN (cached, <200ms)
   - Downloads full-resolution on demand

---

## 6. Deep Dive

### Component 1: Photo Upload & Storage

#### Problem
- Store 500+ PB of photos globally
- Serve photos with <200ms latency worldwide
- Efficiently compress and generate thumbnails
- Support multiple resolutions

#### Solution: Multi-Region S3 + CloudFront + Image Processing

```
Upload Flow:
1. Client uploads photo to API server
2. API generates presigned S3 URL → client uploads directly to S3 (faster)
3. S3 triggers Lambda on upload → resize to 3 formats (thumbnail, medium, full)
4. CloudFront invalidates cache
5. Return photo URL to user

Regions:
- Primary: us-east-1 (N. America)
- Secondary: eu-west-1 (Europe)
- Secondary: ap-southeast-1 (Asia)
- Replication: S3 cross-region replication (async, 15-min RPO)
```

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **S3 + CloudFront** | Global distribution, scalable, cheap storage | ~$0.023/GB/month, slight replication latency |
| **Self-hosted Blob Store** | Full control, potentially cheaper at scale | Complex, requires multi-region setup, expensive |
| **Google Cloud Storage** | Similar to S3, multi-region native | Different API, vendor lock-in |
| **Lambda for Resizing** | Serverless, auto-scaling | Cold starts (5-10s), pricing on scale, execution limits (15min) |
| **EC2 Image Processor** | Faster, cached, lower latency | Manual scaling, higher baseline cost |

#### Implementation
```python
def upload_photo(user_id, photo_file):
    # 1. Generate unique key
    photo_id = generate_id()
    s3_key = f"photos/{user_id}/{photo_id}"

    # 2. Get presigned URL (valid for 1 hour)
    presigned_url = s3_client.generate_presigned_url(
        'put_object',
        Bucket='instagram-photos',
        Key=s3_key,
        ExpiresIn=3600
    )

    # 3. Client uploads to S3 directly (faster)
    # URL returned to client for direct upload

    # 4. S3 event triggers Lambda:
    # Lambda resizes to:
    #   - Thumbnail: 150x150px, ~10KB
    #   - Medium: 640x480px, ~100KB
    #   - Full: Original, up to 2MB

    # 5. Store metadata in PostgreSQL
    insert_into_photos_table(
        photo_id=photo_id,
        user_id=user_id,
        s3_key=s3_key,
        width=original_width,
        height=original_height,
        file_size=file_size
    )

    # 6. Add to Elasticsearch for search indexing
    index_photo_in_elasticsearch(photo_id, metadata)

    # 7. Emit event to Kafka for feed fanout
    kafka.produce('photo-events', {
        'event': 'photo_created',
        'photo_id': photo_id,
        'user_id': user_id
    })

    return {
        'photo_id': photo_id,
        'url': f"https://cdn.instagram.com/{s3_key}"
    }
```

---

### Component 2: Feed Generation (Fanout vs Pull)

#### Problem
- 500M DAU, each needs top 20 photos from thousands of followed users
- Naive approach: Join with follows table, query all followers' photos → slow
- Fanout approach: Pre-compute everyone's feed → write amplification

#### Solution: Hybrid with Smart Caching

```
For celebrity (10M followers):
- Don't fanout (would write 10M feed entries)
- Instead, use pull model on read (join with follows)
- Cache result heavily

For regular user (5K followers):
- Fanout on write (write 5K feed entries)
- Cheap to read (single key lookup)
```

#### Algorithm
```python
def fanout_write(user_id, photo_id):
    """Called when user publishes a photo"""
    followers = get_followers(user_id)

    if len(followers) > 100_000:  # Celebrity threshold
        return  # Skip fanout, use pull model on read

    # Fanout to all followers
    with cassandra.batch():
        for follower_id in followers:
            cassandra.execute(
                "INSERT INTO user_feed (user_id, photo_id, author_id, created_at) VALUES (?, ?, ?, ?)",
                (follower_id, photo_id, user_id, datetime.now())
            )

    # Invalidate feed caches
    for follower_id in followers:
        redis.delete(f"user_feed_cache:{follower_id}")

def get_feed(user_id, limit=20):
    """Fetch user's feed"""
    # Try cache first
    cached = redis.get(f"user_feed_cache:{user_id}")
    if cached:
        return cached

    # Check for high-follower accounts (pull model)
    following_celebs = get_celebrity_following(user_id)

    # Merge push model (from regular follows) + pull model (from celebs)
    push_feed = cassandra.execute(
        "SELECT photo_id FROM user_feed WHERE user_id=? LIMIT ?",
        (user_id, limit * 2)
    )

    pull_feed = []
    for celeb_id in following_celebs:
        celeb_photos = cassandra.execute(
            "SELECT photo_id FROM photos WHERE user_id=? LIMIT 10",
            (celeb_id,)
        )
        pull_feed.extend(celeb_photos)

    # Merge and sort by time
    merged = merge_and_sort(push_feed, pull_feed)[:limit]

    # Cache result
    redis.setex(f"user_feed_cache:{user_id}", 300, merged)

    return merged
```

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Pure Fanout** | Fast reads (50ms) | Write amplification, celebrities kill system |
| **Pure Pull** | No write amp | Slow reads (500ms+), complex joins |
| **Hybrid** | Balanced (300ms read, manageable write) | More complex logic |
| **Cache-first** | Reduces DB load | Stale data window, cache misses |

---

### Component 3: Search Indexing (Photos by Tag/Location)

#### Problem
- Users want to search by hashtags, locations, keywords
- Cassandra doesn't support efficient full-text search
- Need to handle millions of tags, locations

#### Solution: Elasticsearch with Tag/Location Optimization

```
Photo metadata structure in Elasticsearch:
{
  "photo_id": "photo_abc123",
  "user_id": "user_456",
  "caption": "Amazing sunset in San Francisco",
  "tags": ["sunset", "california", "travel"],
  "location": {
    "name": "Golden Gate Bridge",
    "type": "point",
    "coordinates": [-122.4787, 37.8199]
  },
  "created_at": "2026-03-17T10:30:00Z",
  "like_count": 50000,
  "popularity_score": 8.5
}
```

#### Elasticsearch Queries
```json
GET /photos/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "tags": "sunset" } }
      ]
    }
  },
  "aggs": {
    "top_locations": {
      "terms": { "field": "location.name", "size": 10 }
    }
  }
}

GET /photos/_search
{
  "query": {
    "geo_distance": {
      "distance": "10km",
      "location": {
        "lat": 37.8199,
        "lon": -122.4787
      }
    }
  }
}
```

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Elasticsearch** | Full-text, geo-queries, aggregations, proven | Extra infra, 2-3x storage, eventual consistency |
| **PostgreSQL FTS** | Native, simpler | Limited scaling, slower on billions |
| **Redis Search** | Fast, in-memory | Expensive RAM, limited features |
| **Custom inverted index** | Control | Engineering cost, hard to scale |

---

## 7. Scalability & Performance

### Scaling Per Layer

#### API Layer (Horizontal Scaling)
- **Servers**: 50-100 API servers (auto-scale on CPU > 70%)
- **Per server**: 2K concurrent connections
- **Total capacity**: 100K+ RPS
- **Deployment**: Kubernetes with horizontal pod autoscaler

#### Cache Layer (Redis Cluster)
- **Nodes**: 32 nodes (consistent hashing)
- **Capacity**: 5 TB total (500 GB per node)
- **Replication**: RF=2 for high availability
- **Eviction**: LRU (least recently used) when full
- **TTLs**: Feed (5 min), Photos (24 hrs), Tags (1 hour)

#### Database Layer

**PostgreSQL** (Users, Photos metadata):
- **Sharding**: By user_id, 128 shards
- **Replication**: 2 read replicas per shard
- **Scaling**: Read replica for reads, master for writes
- **Scaling limit**: ~500K RPS per shard

**Cassandra** (Timeline/Comments):
- **Ring**: 256 nodes across 3 data centers
- **Replication Factor**: 3 (cross-DC replication)
- **Write**: Async to replica DCs (RPO = 5 min)
- **Scaling**: Add nodes, let cluster rebalance

**Elasticsearch** (Search Index):
- **Shards**: 10 shards (distributed search)
- **Replicas**: 2 (HA)
- **Indexing**: Parallel writes via Kafka
- **Scaling**: Increase shard count for indices > 50GB

#### Object Storage (S3)
- **Regions**: 3+ (us-east-1, eu-west-1, ap-southeast-1)
- **Replication**: Cross-region replication
- **Performance**: Parallel uploads (multipart) for large files
- **CDN**: CloudFront with 30-day TTL

### Query Optimization

#### Feed Query
```sql
-- Without optimization (slow):
SELECT p.photo_id, p.caption, COUNT(l.like_id) as likes
FROM photos p
JOIN follows f ON p.user_id = f.following_id
LEFT JOIN likes l ON p.photo_id = l.photo_id
WHERE f.follower_id = ? ORDER BY p.created_at DESC LIMIT 20

-- With Cassandra denormalization (fast):
SELECT photo_id FROM user_feed WHERE user_id=? LIMIT 20
```

#### Comment Query
```sql
-- Optimized for comments (time-series):
SELECT comment_id, user_id, text FROM comments
WHERE photo_id=? ORDER BY created_at DESC LIMIT 50
-- Cassandra clustering order makes this O(1) + O(50) scan
```

#### Like Count Update
- **Don't query count every time** (expensive)
- **Use aggregate table**:
  ```sql
  CREATE TABLE photo_stats (
    photo_id BIGINT PRIMARY KEY,
    like_count INT,
    comment_count INT,
    share_count INT,
    updated_at TIMESTAMP
  );

  -- Update async via Kafka consumer
  ```

### Caching Strategy

#### Multi-Level Caching
```
Client → CDN Cache (30 days, photos)
      → API Cache (5 min, feed, profiles)
      → DB Query Cache (1-100 ms, in-memory)
      → Database (200+ ms, disk I/O)
```

#### Cache Invalidation
```python
def like_photo(user_id, photo_id):
    # 1. Write like to Cassandra
    cassandra.execute("INSERT INTO likes VALUES (?, ?)", (photo_id, user_id))

    # 2. Invalidate photo stats cache
    redis.delete(f"photo_stats:{photo_id}")

    # 3. Invalidate user's feed cache (they might view their own photo)
    redis.delete(f"user_feed_cache:{user_id}")

    # 4. Emit event for async processing
    kafka.produce('engagement-events', {
        'event': 'like',
        'photo_id': photo_id,
        'user_id': user_id
    })
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|-----------|
| **API server down** | None (load balancer redirects) | Health check every 1s, remove in 10s |
| **Redis node fails** | Feed cache miss, fallback to DB | Replication RF=2, ~10% hit rate loss |
| **PostgreSQL primary fails** | Write unavailable for 30s | Failover replica via Patroni |
| **Cassandra node fails** | None (RF=3, quorum=2) | Automatic rebalance (10-30min) |
| **S3 region fails** | Photos unavailable in that region | Cross-region replication, serve from replica |
| **Elasticsearch down** | Search unavailable | Fallback to tag-based filtering in Cassandra |
| **CDN fails** | Photos load slower | Fallback to origin S3 |
| **Kafka fails** | Fanout/async processing delayed | Broker replication, 3 replicas minimum |

### Durability & Consistency

#### Photo Upload Durability
```
1. Write to S3 (replication factor = 3 within region)
2. Store metadata in PostgreSQL (WAL to disk)
3. Emit Kafka event (replication = 3 brokers)
4. Async: Index in Elasticsearch, fanout to followers

Durability: 99.9999%
Consistency: Eventual (5-10 second window for Elasticsearch)
```

#### Feed Consistency
- **Strong consistency**: Not required (users accept 5-min stale timelines)
- **Implementation**: Cache-aside with TTL
- **Edge case**: User's own photo not visible for 5 minutes (acceptable trade-off for speed)

### Availability Targets

| Component | Availability | RTO | RPO |
|-----------|--------------|-----|-----|
| **API Servers** | 99.99% | <10s | N/A |
| **PostgreSQL** | 99.99% | <30s (failover) | <1s |
| **Cassandra** | 99.999% | <5min (self-heal) | 0 (RF=3) |
| **Redis** | 99.9% | <1min | <1min |
| **S3** | 99.999% | <1min | 0 (replication) |
| **CDN** | 99.99% | <5min | N/A |
| **Overall System** | 99.99% | <30s | <1s |

---

## 9. Monitoring & Observability

### Key Metrics Table

| Metric | Target | Alert Threshold | Tool |
|--------|--------|-----------------|------|
| **Feed Latency (p99)** | <500ms | >1s | Prometheus + Grafana |
| **Photo Upload Latency (p99)** | <3s | >5s | Prometheus |
| **Search Latency (p99)** | <1s | >2s | Prometheus |
| **Cache Hit Rate** | >85% | <75% | Redis INFO |
| **Cassandra Read Latency (p99)** | <50ms | >100ms | Cassandra metrics |
| **S3 Availability** | 99.99% | Errors > 1% | CloudWatch |
| **CDN Hit Rate** | >95% | <90% | CloudFront logs |
| **Error Rate** | <0.1% | >0.5% | Prometheus |
| **Kafka Consumer Lag** | <10s | >30s | Burrow |
| **Photo Thumbnail Generation** | <5s | >10s | CloudWatch Lambda metrics |

### Logging & Tracing

#### Structured Logs
```json
{
  "timestamp": "2026-03-17T10:30:00Z",
  "level": "INFO",
  "service": "feed-service",
  "trace_id": "12345abcde",
  "user_id": "user_456",
  "event": "feed_fetched",
  "latency_ms": 350,
  "photo_count": 20,
  "cache_hit": true
}
```

#### Distributed Tracing
```
Request: GET /api/v1/feed
Spans:
  - Auth (5ms)
  - Cache lookup (15ms)
  - Cassandra query (200ms)
  - Data enrichment (50ms)
  - Serialization (20ms)
Total: 290ms
```

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Choice | Rationale | Alternative |
|----------|--------|-----------|-------------|
| **Primary DB** | PostgreSQL (users) + Cassandra (timeline) | Separation; optimal for each | MongoDB (less ACID), Dynamo (eventual) |
| **Object Storage** | S3 + CloudFront | Proven, global, cheap | GCS, Blob storage (vendor lock-in) |
| **Cache** | Redis Cluster | Fast, distributed, proven | Memcached (no persistence), DynamoDB (slow) |
| **Search** | Elasticsearch | Full-text, geo-queries, ranked results | Solr (older), PostgreSQL FTS (limited) |
| **Feed Model** | Hybrid push/pull | Balances read speed vs write cost | Pure push (celebrities break system), pure pull (slow) |
| **Timeline DB** | Cassandra | Write-optimized, distributed | HBase (harder to operate), DynamoDB (limited write throughput) |
| **Image Processing** | Lambda | Serverless, auto-scaling, cheap | EC2 (higher baseline cost), Fargate (overkill) |
| **Replication** | RF=3 with quorum | High durability, no single point of failure | RF=2 (less durable), RF=4+ (expensive) |

---

## 11. Summary

Instagram is a media-sharing platform serving 1B+ users with 500M+ DAU. The system uses **PostgreSQL for user and metadata**, **Cassandra for timeline and comments** (optimized for writes), and **S3 + CloudFront for global photo distribution**. **Elasticsearch** enables search by tags and location. A **hybrid push/pull fanout model** balances fast feed reads for regular users with manageable write amplification for celebrities. **Redis caching**, image processing via Lambda, and **Kafka-driven event streaming** handle real-time engagement and indexing. The architecture achieves 99.99% availability with <500ms feed latency and <3s photo upload times.

---

## 12. References

1. [Instagram Architecture (Hype4Academy)](https://www.youtube.com/watch?v=E708csv4Sbk)
2. [Building Instagram (blog.instagram.com)](https://blog.instagram.com/technology)
3. [Cassandra at Instagram Scale](https://www.datastax.com/blog/2015/03/cassandra-at-instagram)
4. [S3 at Scale (AWS whitepaper)](https://aws.amazon.com/s3/)
5. [Elasticsearch Photo Tagging](https://www.elastic.co/blog/how-instagram-scales-with-elasticsearch)
6. [Real-time Image Processing at Scale](https://www.infoq.com/presentations/real-time-image-processing)
