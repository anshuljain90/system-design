# System Design: TikTok

## 1. Requirements Clarification

### Functional Requirements
1. **Video Upload**: Users upload short videos (15 sec - 10 min)
2. **Video Playback**: Stream videos with adaptive bitrate
3. **For You Page (FYP)**: Personalized feed of recommended videos
4. **Discovery**: Search, trending videos, hashtags
5. **Engagement**: Like, comment, share videos
6. **Follow**: Follow creators, view follower feeds
7. **Duets/Stitches**: Create videos responding to other videos
8. **Sounds**: Use trending sounds in videos
9. **Notifications**: Real-time engagement notifications

### Non-Functional Requirements
- **Latency**: <100ms video recommendation, <500ms stream start
- **Availability**: 99.99%
- **Scalability**: 1B+ users, 500M+ DAU, millions of videos uploaded daily
- **Consistency**: Eventual consistency for recommendations
- **Data Durability**: 99.9999% (no video loss)
- **Video Quality**: Multi-bitrate streaming (240p - 4K)

### Out of Scope
- Live streaming (assume on-demand only)
- Advanced content moderation (ML-based)
- Detailed analytics dashboards
- Monetization (creator fund, ads)
- Payment processing

---

## 2. Back-of-the-Envelope Estimation

### Scale
- **Total Users**: 1 billion
- **Daily Active Users**: 500 million
- **Videos uploaded per day**: 1 million (low upload rate, high consumption)
- **Average watch time per user**: 30 mins/day
- **Video requests per second**:
  - Feed recommendations: 100K RPS
  - Video playback: 500K RPS (concurrent viewers)
  - Total: ~600K RPS peak

### Storage

#### Video Storage
- **Upload rate**: 1M videos/day
- **Average video size**: 50 MB (compressed, 720p)
- **Daily storage**: 1M × 50 MB = 50 TB/day
- **Annual**: 50 TB × 365 = 18.25 PB
- **Multi-bitrate** (240p, 480p, 720p, 1080p, 4K):
  - 240p: 5 MB, 480p: 15 MB, 720p: 50 MB, 1080p: 100 MB, 4K: 250 MB
  - Total per video: ~420 MB (all formats)
  - Daily: 1M × 420 MB = 420 TB/day
  - Annual: 420 TB × 365 = 153 PB (all formats)

#### Metadata Storage
- **Per video**: 1 KB (title, description, creator, timestamps)
- **1M/day × 1 KB = 1 GB/day**
- **Annual**: 365 GB

#### Engagement Data
- **Likes per day**: 10B likes × 30 bytes = 300 GB
- **Comments per day**: 1B comments × 200 bytes = 200 GB
- **Views per day**: 500B views × 20 bytes = 10 TB
- **Annual**: ~3.5 TB

#### Total Storage
- **Videos (all formats)**: 153 PB
- **Metadata**: 365 GB
- **Engagement**: 3.5 TB
- **With replication (3x)**: ~460 PB

### Bandwidth
- **Video playback**: 500K concurrent viewers × 5 Mbps avg = 2.5 Petabits/s
  - Practical (after CDN optimization): ~10 Tbps peak
- **Inbound (uploads)**: 1M videos/day ÷ 86400s × 50 MB = 580 MB/s

### Cache
- **Hot videos**: Top 100K videos × 50 MB (at CDN, not local)
- **Recommendation cache**: 500M users × 100 videos × 100 bytes = 5 TB
- **Metadata cache**: 100M active users × 1 KB = 100 GB

---

## 3. API Design

### REST Endpoints

#### Video Upload
```
POST /api/v1/videos/upload
Content-Type: multipart/form-data

Request:
{
  "video": <binary>,
  "title": "Amazing dance moves!",
  "description": "Follow for more",
  "hashtags": ["#dance", "#trending"],
  "sounds": ["sound_id_123"],
  "privacy": "PUBLIC|FRIENDS|PRIVATE",
  "allow_duets": true,
  "allow_stitches": true
}

Response:
{
  "video_id": "video_abc123",
  "status": "uploading",  -- processing, ready
  "upload_progress": 45,
  "url": "https://cdn.tiktok.com/video/abc123"
}
```

#### Get For You Page (FYP)
```
GET /api/v1/feed/recommend?limit=20&cursor=<cursor>

Response:
{
  "videos": [
    {
      "video_id": "video_123",
      "creator": {
        "user_id": "user_456",
        "username": "dancer_john",
        "display_name": "John Dancer",
        "avatar_url": "...",
        "is_following": false,
        "follower_count": 500000
      },
      "content": {
        "title": "Amazing dance!",
        "description": "...",
        "hashtags": ["#dance"],
        "sound": { "sound_id": "sound_123", "name": "Trending Beat" }
      },
      "video_urls": {
        "240p": "https://cdn.tiktok.com/video/123@240p.mp4",
        "480p": "https://cdn.tiktok.com/video/123@480p.mp4",
        "720p": "https://cdn.tiktok.com/video/123@720p.mp4"
      },
      "duration_seconds": 45,
      "cover_image": "https://cdn.tiktok.com/video/123.jpg",
      "metrics": {
        "views": 1000000,
        "likes": 50000,
        "comments": 5000,
        "shares": 1000,
        "liked_by_me": false,
        "shared_by_me": false
      },
      "created_at": "2026-03-17T10:30:00Z"
    }
  ],
  "next_cursor": "cursor_xyz"
}
```

#### Video Details
```
GET /api/v1/videos/{video_id}

Response:
{
  "video_id": "video_123",
  "creator": { /* creator info */ },
  "content": { /* content */ },
  "video_urls": { /* multi-bitrate */ },
  "metrics": { /* engagement */ },
  "comments": [
    {
      "comment_id": "comment_123",
      "user_id": "user_789",
      "text": "Amazing!",
      "likes": 100,
      "created_at": "2026-03-17T10:35:00Z"
    }
  ]
}
```

#### Search Videos
```
GET /api/v1/search/videos?q=dance&limit=20
GET /api/v1/search/hashtags?q=%23dance&limit=20
GET /api/v1/search/sounds?q=trending&limit=20
GET /api/v1/search/users?q=dancer&limit=20

Response:
{
  "results": [
    { "type": "video", "video_id": "...", "cover": "..." },
    { "type": "hashtag", "name": "#dance", "video_count": 50000 },
    { "type": "sound", "sound_id": "...", "name": "..." },
    { "type": "user", "user_id": "...", "username": "..." }
  ]
}
```

#### Trending
```
GET /api/v1/trending/videos?region=US&limit=30
GET /api/v1/trending/hashtags?region=US&limit=20
GET /api/v1/trending/sounds?region=US&limit=20

Response:
{
  "trending": [
    {
      "rank": 1,
      "video_id": "video_123",
      "title": "Amazing dance",
      "view_count": 50000000,
      "growth_rate": 0.25
    }
  ]
}
```

#### Engagement
```
POST /api/v1/videos/{video_id}/like
DELETE /api/v1/videos/{video_id}/like

POST /api/v1/videos/{video_id}/comments
{ "text": "Amazing video!" }

POST /api/v1/videos/{video_id}/share
```

#### Follow
```
POST /api/v1/users/{user_id}/follow
DELETE /api/v1/users/{user_id}/follow

GET /api/v1/users/{user_id}/videos?limit=20
GET /api/v1/feed/following?limit=20
```

---

## 4. Data Model / Schema Design

### Database Choice Justification
- **Video Metadata**: Cassandra (write-optimized, time-series)
- **User Data**: PostgreSQL (strong consistency)
- **Engagement Metrics**: Cassandra (high write volume)
- **Recommendation Data**: Redis (in-memory, fast lookup)
- **Search Index**: Elasticsearch (full-text search)
- **Video Files**: S3 / distributed blob storage
- **CDN**: Multi-region CDN for video streaming

### Schema Design

#### Users Table (PostgreSQL)
```sql
CREATE TABLE users (
  user_id BIGINT PRIMARY KEY,
  username VARCHAR(100) UNIQUE NOT NULL,
  display_name VARCHAR(255),
  avatar_url VARCHAR(500),
  bio TEXT,
  follower_count INT DEFAULT 0,
  following_count INT DEFAULT 0,
  video_count INT DEFAULT 0,
  is_verified BOOLEAN DEFAULT FALSE,
  is_creator BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_username ON users(username);
```

#### Videos Table (Cassandra)
```sql
CREATE TABLE videos (
  video_id BIGINT PRIMARY KEY,
  creator_id BIGINT,
  title VARCHAR(255),
  description TEXT,
  duration_seconds INT,
  cover_image_url VARCHAR(500),
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  status VARCHAR(20),  -- UPLOADING, PROCESSING, READY
  privacy VARCHAR(20),  -- PUBLIC, FRIENDS, PRIVATE
  allow_duets BOOLEAN DEFAULT TRUE,
  allow_stitches BOOLEAN DEFAULT TRUE,
  sound_id BIGINT,
  view_count BIGINT DEFAULT 0,
  like_count BIGINT DEFAULT 0,
  comment_count BIGINT DEFAULT 0,
  share_count BIGINT DEFAULT 0
) WITH CLUSTERING ORDER BY (created_at DESC);

CREATE INDEX idx_videos_creator_id ON videos(creator_id);
CREATE INDEX idx_videos_created_at ON videos(created_at);
CREATE INDEX idx_videos_sound_id ON videos(sound_id);
```

#### Video Files (S3 Metadata in Cassandra)
```sql
CREATE TABLE video_files (
  video_id BIGINT,
  resolution VARCHAR(20),  -- 240p, 480p, 720p, 1080p, 4K
  file_size BIGINT,
  duration_seconds INT,
  bitrate_kbps INT,
  s3_key VARCHAR(500),
  cdn_url VARCHAR(500),
  created_at TIMESTAMP,
  PRIMARY KEY ((video_id), resolution)
);
```

#### Hashtags (PostgreSQL + Cassandra)
```sql
CREATE TABLE hashtags (
  hashtag_id BIGINT PRIMARY KEY,
  name VARCHAR(100) UNIQUE NOT NULL,
  video_count BIGINT DEFAULT 0,
  trend_score FLOAT,
  region VARCHAR(20),
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);

CREATE TABLE hashtag_videos (
  hashtag_id BIGINT,
  video_id BIGINT,
  created_at TIMESTAMP,
  PRIMARY KEY ((hashtag_id), created_at DESC, video_id)
);
```

#### Sounds (PostgreSQL + Cassandra)
```sql
CREATE TABLE sounds (
  sound_id BIGINT PRIMARY KEY,
  name VARCHAR(255),
  artist VARCHAR(255),
  audio_url VARCHAR(500),
  duration_seconds INT,
  video_count BIGINT DEFAULT 0,
  trend_score FLOAT,
  created_at TIMESTAMP
);

CREATE TABLE sound_videos (
  sound_id BIGINT,
  video_id BIGINT,
  created_at TIMESTAMP,
  PRIMARY KEY ((sound_id), created_at DESC, video_id)
);
```

#### Engagement Tables (Cassandra)
```sql
CREATE TABLE video_likes (
  video_id BIGINT,
  user_id BIGINT,
  created_at TIMESTAMP,
  PRIMARY KEY ((video_id), created_at DESC, user_id)
);

CREATE TABLE video_comments (
  video_id BIGINT,
  comment_id BIGINT,
  user_id BIGINT,
  text TEXT,
  created_at TIMESTAMP,
  like_count INT DEFAULT 0,
  PRIMARY KEY ((video_id), created_at DESC, comment_id)
) WITH CLUSTERING ORDER BY (created_at DESC);

CREATE TABLE video_views (
  video_id BIGINT,
  user_id BIGINT,
  watched_at TIMESTAMP,
  watch_duration_seconds INT,
  completed BOOLEAN,
  PRIMARY KEY ((video_id), watched_at DESC, user_id)
) WITH CLUSTERING ORDER BY (watched_at DESC);
```

#### Recommendation Data (Redis + Cassandra)
```
Redis:
HASH user:123:recommendations {
  "video_1": 0.95,
  "video_2": 0.87,
  "video_3": 0.82,
  ...
}
TTL: 1 hour

Cassandra:
CREATE TABLE user_recommendations (
  user_id BIGINT,
  rank INT,
  video_id BIGINT,
  score FLOAT,
  generated_at TIMESTAMP,
  PRIMARY KEY ((user_id), rank)
);
```

#### User Engagement Signals (Cassandra)
```sql
CREATE TABLE user_signals (
  user_id BIGINT,
  video_id BIGINT,
  signal_type VARCHAR(20),  -- VIEW, LIKE, COMMENT, SHARE, SKIP
  duration_watched INT,  -- For views
  signal_timestamp TIMESTAMP,
  PRIMARY KEY ((user_id, video_id), signal_timestamp DESC)
);
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────┐
│         User Devices (Web/Mobile App)           │
└──────────────┬────────────────────────────────┘
               │
        ┌──────▼──────────────┐
        │ Global CDN Network  │
        │ (CloudFront, Akamai,│
        │ Cloudflare, PCDN)   │
        │ Edge cache (1min)   │
        └──────┬──────────────┘
               │
        ┌──────▼──────┐
        │ Load Balancer
        │ Geographic routing
        └──────┬──────┘
               │
    ┌──────────┼──────────┐
    │          │          │
 ┌──▼──┐   ┌──▼──┐   ┌──▼────┐
 │API-1│   │API-2│   │API-N  │ (Recommendation servers)
 └──┬──┘   └──┬──┘   └───┬───┘
    │         │         │
    └─────────┼─────────┘
              │
    ┌─────────▼──────────────┐
    │ Service Layer          │
    │ - Recommendation Svc   │
    │ - Video Service        │
    │ - Search Service       │
    │ - Engagement Service   │
    │ - Trending Service     │
    └──┬──────────────────────┘
       │
    ┌──┴──────────────┬────────────┬──────────┬──────────┐
    │                 │            │          │          │
┌───▼──┐    ┌────────▼─┐  ┌──────▼──┐  ┌───▼────┐ ┌──▼────┐
│Redis │    │PostgreSQL │  │Cassandra│  │Elasticse │S3 +
│Cache │    │(Users)    │  │(Videos, │  │arch      │CDN
│      │    │           │  │Signals) │  │(Search)  │
└──────┘    └───────────┘  └─────────┘  └──────────┘└──────┘
                                             │
                                    ┌────────▼──────────┐
                                    │Kafka + Processors │
                                    │- Trending Counter │
                                    │- Engagement Agg   │
                                    │- Recommendation   │
                                    │  Training         │
                                    └───────────────────┘
                                             │
                                    ┌────────▼──────────┐
                                    │ML Recommendation  │
                                    │Engine             │
                                    │- User-based CF    │
                                    │- Content-based CF │
                                    │- Hybrid Ranking   │
                                    └───────────────────┘
```

### Component Table

| Component | Purpose | Technology | Scale |
|-----------|---------|-----------|-------|
| **CDN** | Video streaming globally | CloudFront, Akamai, PCDN | 500K concurrent streams |
| **Load Balancer** | Geographic routing | Anycast + GeoDNS | 600K RPS |
| **API Gateway** | Auth, rate limit | NGINX + Lua | 600K RPS |
| **Recommendation Service** | Generate FYP | Go + ML model | 100K RPS |
| **Video Service** | Upload, metadata | Go | 1K upload RPS, 500K read RPS |
| **Search Service** | Search videos/hashtags | Go | 50K RPS |
| **Trending Service** | Compute trending | Go + Kafka | 10K RPS |
| **Engagement Service** | Like, comment, share | Go | 50K RPS |
| **Cache Layer** | Hot recommendations | Redis Cluster | 2 TB |
| **User DB** | User profiles | PostgreSQL (sharded) | 50K RPS |
| **Video DB** | Videos, metadata | Cassandra (512 nodes) | 500K RPS |
| **Search Index** | Full-text search | Elasticsearch | 50K RPS |
| **ML Engine** | Recommendation model | TensorFlow, GPU | 100K QPS |
| **Object Storage** | Video files | S3 + multi-region repl. | 500+ PB |

### Core Workflow - For You Page (FYP) Generation with Sequence Diagram

#### Mermaid Sequence Diagram
```mermaid
sequenceDiagram
    participant User as User Device
    participant CDN as CDN
    participant LB as Load Balancer
    participant API as API Gateway
    participant RecSvc as Recommendation Service
    participant Cache as Redis Cache
    participant ML as ML Model
    participant Cassandra as Cassandra DB
    participant ES as Elasticsearch

    User->>CDN: GET /api/v1/feed/recommend?cursor=null
    CDN->>LB: Cache miss, route to origin
    LB->>API: Forward request
    API->>RecSvc: Generate FYP (user_id=123, limit=20)

    RecSvc->>Cache: GET user_recs:123
    alt Cache Hit (Fresh)
        Cache-->>RecSvc: 20 video_ids (30ms)
    else Cache Miss or Stale
        RecSvc->>Cassandra: Get user_signals (likes, views, comments) - last 100 videos
        Cassandra-->>RecSvc: User signals (150ms)

        RecSvc->>ML: Score videos with ML model
        ML-->>RecSvc: Ranked videos [video_id, score] (200ms - GPU batch)

        RecSvc->>Cache: Filter muted/blocked users, apply diversity
        RecSvc->>Cache: SET user_recs:123 (20 videos, TTL=1hour)
    end

    RecSvc->>Cassandra: Batch fetch video metadata for top 20
    Cassandra-->>RecSvc: Video details (creator, title, duration, metrics) (100ms)

    RecSvc->>Cache: Fetch video engagement (cached likes, views)
    Cache-->>RecSvc: Engagement metrics (50ms or miss)

    RecSvc->>API: Return 20 videos with metadata
    API->>CDN: Return JSON response
    CDN->>User: JSON + cache in browser (total: ~600ms)

    User->>User: Render FYP with cover images

    User->>CDN: Click play on first video
    CDN->>User: Get playlist (adaptive bitrate URLs)
    User->>User: Download 480p stream (HLS/DASH)
    CDN->>User: Stream video from nearest edge (100-500ms to first byte)

    User->>API: Track view event (after 3s watch)
    API->>Cassandra: Insert view into user_signals
    API->>Kafka: Emit engagement event
    Kafka-->>Processor: Update recommendation model features
```

#### Step-by-Step Workflow

1. **User opens For You Page**:
   - Device sends `GET /api/v1/feed/recommend?limit=20`
   - Requests routed through CDN (edge cache first)
   - CDN miss → Load balancer → API server

2. **Check recommendation cache**:
   - Redis: `GET user_recs:{user_id}` (TTL=1 hour)
   - If hit, return cached video IDs (~30ms)
   - If miss, proceed to ML ranking

3. **Fetch user signals**:
   - Cassandra: Get user's recent interactions (likes, views, comments, skips)
   - Last 100 videos watched → ~150ms
   - This helps personalize recommendations

4. **ML Model Scoring**:
   - TensorFlow Serving: Score candidate videos
   - Features: user engagement history, video popularity, content similarity
   - Batch scoring: 1000+ videos in ~200ms (GPU accelerated)
   - Output: Ranked video IDs with scores

5. **Post-processing**:
   - Filter blocked/muted users
   - Apply diversity: don't show 5 dance videos in a row
   - Apply freshness: 30% from last 24 hours
   - Select top 20 for FYP

6. **Fetch video metadata**:
   - Cassandra batch query: Get title, creator, duration, metrics
   - ~100ms for 20 videos

7. **Get engagement metrics**:
   - Redis: Like counts, view counts (refreshed hourly)
   - If miss, fetch from Cassandra
   - ~50ms

8. **Cache result**:
   - Store recommendations in Redis with 1-hour TTL
   - Return to client

9. **Return to client**:
   - Serialize JSON with 20 videos + metadata
   - Include adaptive bitrate URLs for each video
   - Total latency: ~600ms (p99)

10. **User plays first video**:
    - Client requests HLS/DASH playlist
    - CDN streams from nearest edge location
    - Adaptive bitrate: starts at 480p, adjusts based on bandwidth
    - Total to first frame: 100-500ms (depends on CDN distance)

11. **Track engagement**:
    - After 3 seconds: Log view event
    - If user likes: Log like event
    - If user shares: Log share event
    - Events sent to Kafka for real-time processing

12. **Real-time model updates**:
    - Kafka processors consume engagement events
    - Update recommendation model features
    - Model retrains daily/weekly with new data

---

## 6. Deep Dive

### Component 1: ML-Based Recommendation Engine

#### Problem
- 1B+ users, 1B+ videos → need to rank from huge candidate set
- Different users have different preferences
- Must balance exploration vs exploitation
- Sparsity: new users, new videos need special handling

#### Solution: Hybrid ML with Multi-Stage Ranking

```
Stage 1: Candidate Generation (Cassandra + ES)
├─ Get popular videos (trending)
├─ Get videos from followed users
├─ Get user's watched history
└─ Result: 1000 candidates (~500ms)

Stage 2: Ranking (ML Model - TensorFlow)
├─ Feature engineering:
│  ├─ User features: age, country, watch history, interests
│  ├─ Video features: duration, topic, creator, age
│  └─ Interaction features: likes per view, comment rate, skip rate
├─ Model: LambdaMART (learning-to-rank)
└─ Score 1000 videos in parallel (GPU batch) (~200ms)

Stage 3: Re-ranking (Application)
├─ Apply business rules (diversity, freshness, etc.)
├─ Filter blocked/muted creators
├─ Personalize based on user state (time, device, location)
└─ Select top 20 for FYP (~50ms)
```

#### Implementation Detail
```python
class RecommendationEngine:
    def __init__(self, ml_model, redis_cache, cassandra_db):
        self.ml_model = ml_model  # TensorFlow model
        self.cache = redis_cache
        self.db = cassandra_db

    def generate_fyp(self, user_id: int, limit: int = 20) -> List[Video]:
        """Generate For You Page for user"""

        # Check cache first
        cached = self.cache.get(f"recs:{user_id}")
        if cached and is_fresh(cached):
            return cached

        # Stage 1: Candidate generation
        candidates = self._get_candidates(user_id)  # 1000 videos

        # Stage 2: ML ranking
        user_features = self._get_user_features(user_id)
        video_features = self._get_video_features(candidates)

        # Batch predict scores
        scores = self.ml_model.predict_batch(
            user_features=user_features,
            video_features=video_features
        )

        # Pair videos with scores
        scored_videos = list(zip(candidates, scores))

        # Stage 3: Re-ranking
        reranked = self._apply_business_rules(scored_videos, user_id)

        # Cache result
        self.cache.setex(f"recs:{user_id}", 3600, reranked)  # 1 hour

        return reranked[:limit]

    def _get_candidates(self, user_id: int) -> List[int]:
        """Get initial candidate videos"""
        candidates = []

        # Trending videos (30%)
        trending = self.db.get_trending_videos(limit=300)
        candidates.extend(trending)

        # Videos from followed creators (40%)
        following = self.db.get_following_list(user_id)
        for creator_id in following:
            videos = self.db.get_creator_videos(creator_id, limit=10)
            candidates.extend(videos)

        # Videos similar to watched (30%)
        watched = self.db.get_watched_videos(user_id, limit=10)
        for watched_id in watched:
            similar = self.db.get_similar_videos(watched_id, limit=30)
            candidates.extend(similar)

        # Deduplicate, limit to 1000
        candidates = list(set(candidates))[:1000]
        return candidates

    def _apply_business_rules(self, scored_videos, user_id) -> List[Video]:
        """Apply diversity, freshness, and filtering"""
        result = []
        topic_counts = {}

        for video_id, score in sorted(scored_videos, key=lambda x: x[1], reverse=True):
            video = self.db.get_video(video_id)

            # Skip blocked/muted creators
            if video.creator_id in self.cache.get(f"muted:{user_id}", set()):
                continue

            # Diversity: limit same topic to 2 videos
            topic = video.primary_topic
            if topic_counts.get(topic, 0) >= 2:
                continue
            topic_counts[topic] = topic_counts.get(topic, 0) + 1

            # Freshness: 30% from last 24 hours
            if len(result) < int(20 * 0.3):
                if video.age_hours < 24:
                    result.append(video)
            else:
                result.append(video)

            if len(result) >= 20:
                break

        return result
```

#### ML Features
```python
USER_FEATURES = [
    'age',                          # 18-65
    'country',                      # Embedding: 150 dim
    'device_type',                  # Mobile, Desktop, Tablet
    'watch_time_today',             # Minutes
    'num_videos_watched_today',     # Count
    'avg_watch_duration',           # Seconds
    'watch_completion_rate',        # % of videos watched to end
    'topic_interests',              # One-hot: [dance, music, comedy, ...]
    'interaction_history',          # Embeddings of past liked videos
]

VIDEO_FEATURES = [
    'duration_seconds',             # 15-600
    'creator_follower_count',       # Log scale
    'video_age_hours',              # Hours since upload
    'view_count',                   # Log scale
    'like_count',                   # Log scale
    'comment_count',                # Log scale
    'share_count',                  # Log scale
    'topic_category',               # Embedding: 50 dim
    'sound_popularity',             # Trending score of sound
    'caption_text_embedding',       # Embedding of title/description
    'image_quality_score',          # 0-1
    'engagement_rate',              # (likes + comments) / views
]

INTERACTION_FEATURES = [
    'user_watch_time_on_creator',  # Total seconds watched by user from creator
    'user_like_rate_on_topic',     # % of videos user liked in this topic
    'user_skip_rate_on_topic',     # % of videos user skipped
    'time_since_last_watch',       # Hours since user watched similar video
]
```

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **ML (LambdaMART)** | Accurate ranking, learns from feedback | Slow (500ms+), requires training data |
| **Collaborative Filtering** | User-user similarities | Sparsity problem, cold-start |
| **Content-Based** | No sparsity, handles new videos | Less accurate, ignores social signals |
| **Hybrid** | Best accuracy, handles cold-start | Complex, hard to debug |
| **Weighted Linear** | Fast (50ms), simple | Less accurate than ML |

---

### Component 2: Video Processing Pipeline

#### Problem
- 1M videos uploaded daily, each needs multi-bitrate encoding
- Processing 1M × 4 formats = 4M encoding jobs daily
- Must complete in 5-10 minutes for availability
- Video encoding is CPU-intensive

#### Solution: Distributed Transcoding Pipeline

```
Upload Flow:
1. User uploads video to API server
2. API generates presigned S3 URL → user uploads directly
3. S3 event triggers Kafka topic: video_uploads
4. Transcoding workers consume Kafka events
5. FFmpeg encodes to 4 formats (240p, 480p, 720p, 1080p)
6. Upload encoded versions back to S3
7. Update video status to READY in Cassandra
8. Emit event to Kafka: video_ready → update recommendations, trending
9. Push notification to user when ready

Scaling:
- 1M uploads/day ÷ 86400s = 11.6 uploads/second
- Each video: 2MB → 420MB (all formats)
- Encoding time: ~30 seconds per video on GPU
- Need: 11.6 × 30 / 2 = 174 GPU workers (with batch size=2)
```

#### Implementation Detail
```python
# Lambda function triggered on S3 upload:
def on_video_upload(s3_key):
    """Process video upload"""
    video_id = extract_video_id(s3_key)

    # Create video record in Cassandra
    cassandra.execute("""
        INSERT INTO videos
        (video_id, creator_id, status, created_at)
        VALUES (?, ?, 'PROCESSING', now())
    """, (video_id, creator_id))

    # Emit to Kafka for transcoding
    kafka.produce('video_uploads', {
        'video_id': video_id,
        's3_key': s3_key,
        'creator_id': creator_id
    })

# Transcoding worker (long-running job or Lambda with 15min timeout):
def transcode_video(video_id, s3_key, creator_id):
    """Transcode video to multiple formats"""

    # Download from S3
    video_file = s3.download(s3_key)

    # Get video properties (duration, resolution)
    info = ffprobe(video_file)
    original_width = info['width']
    original_height = info['height']
    duration = info['duration']

    # Define output formats
    formats = {
        '240p': {'bitrate': '300k', 'size': '426x240'},
        '480p': {'bitrate': '1000k', 'size': '854x480'},
        '720p': {'bitrate': '2500k', 'size': '1280x720'},
    }

    # Add 1080p/4K only if source supports it
    if original_width >= 1920:
        formats['1080p'] = {'bitrate': '5000k', 'size': '1920x1080'}
    if original_width >= 3840:
        formats['4K'] = {'bitrate': '15000k', 'size': '3840x2160'}

    # Encode to each format
    output_files = {}
    for resolution, config in formats.items():
        output_file = f"/tmp/video_{resolution}.mp4"
        ffmpeg_encode(
            video_file,
            output_file,
            bitrate=config['bitrate'],
            size=config['size']
        )
        output_files[resolution] = output_file

    # Upload all formats to S3
    for resolution, output_file in output_files.items():
        s3_output_key = f"videos/{creator_id}/{video_id}@{resolution}.mp4"
        s3.upload(output_file, s3_output_key)

        # Store metadata in Cassandra
        cassandra.execute("""
            INSERT INTO video_files
            (video_id, resolution, file_size, s3_key)
            VALUES (?, ?, ?, ?)
        """, (video_id, resolution, os.path.getsize(output_file), s3_output_key))

    # Generate thumbnail
    thumbnail = ffmpeg_extract_frame(video_file, frame_time='00:00:01')
    s3.upload(thumbnail, f"videos/{creator_id}/{video_id}.jpg")

    # Update video status to READY
    cassandra.execute("""
        UPDATE videos SET status='READY', duration_seconds=?, cover_image_url=?
        WHERE video_id=?
    """, (int(duration), f"cdn.tiktok.com/{creator_id}/{video_id}.jpg", video_id))

    # Emit event for recommendations
    kafka.produce('video_ready', {
        'video_id': video_id,
        'creator_id': creator_id,
        'duration': int(duration)
    })
```

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Lambda + GPU** | Serverless, auto-scaling, on-demand | Cold starts, limited execution time |
| **EC2 Worker Pool** | Persistent, lower latency | Manual scaling, higher baseline cost |
| **Kubernetes** | Fine-grained scaling, good for batch | Operational complexity |
| **Third-party Service** (Zencoder) | Managed, reliable | Cost, vendor lock-in, latency |

---

### Component 3: Adaptive Bitrate Streaming (ABR)

#### Problem
- Users have varying bandwidth: 1 Mbps (cellular) to 50 Mbps (fiber)
- Starting at wrong bitrate: buffering or low quality
- Network conditions change during playback

#### Solution: DASH/HLS with Adaptive Bitrate

```
Client-side ABR Algorithm (simplified):
1. Download first chunk at baseline quality (480p)
2. Measure bandwidth from chunk download time
3. If bandwidth > bitrate + buffer:
   - Switch to higher quality
4. If bandwidth < bitrate and buffer < threshold:
   - Switch to lower quality
5. Repeat every chunk (3-10 seconds)
```

#### Implementation Detail
```javascript
// Client-side (video player):
const videoPlayer = dashjs.MediaPlayer().create();
videoPlayer.initialize(document.getElementById('videoElement'), manifestUrl, true);

// Enable adaptive bitrate (DASH standard)
const bitrateSwitchRules = {
    minBufferTime: 8,        // 8 seconds before switching down
    maxBufferTime: 20,       // 20 seconds before switching up
};

videoPlayer.updateSettings({
    streaming: {
        bufferingTimeDefault: 8,
        bufferingTimeMax: 20,
        fragmentRequestTimeout: 5000,
        starvationDelay: 4
    }
});

// Track bandwidth and switches
videoPlayer.on(dashjs.MediaPlayer.events.QUALITY_CHANGE_REQUESTED, (data) => {
    console.log(`Switched to quality ${data.newQuality}`);

    // Track for metrics
    trackBitrateSwitch(data.oldQuality, data.newQuality);
});

// Server side (manifest generation):
def generate_dash_manifest(video_id):
    """Generate DASH manifest with available bitrates"""

    video_files = cassandra.query(f"SELECT * FROM video_files WHERE video_id={video_id}")

    manifest = f"""<?xml version="1.0"?>
    <MPD type="dynamic" mediaPresentationDuration="PT{duration}S">
      <Period>
        <AdaptationSet mimeType="video/mp4" segmentAlignment="true">
    """

    for file in video_files:
        bitrate = file['bitrate_kbps']
        resolution = file['resolution']
        s3_url = file['s3_key']
        cdn_url = f"https://cdn.tiktok.com/{file['s3_key']}"

        manifest += f"""
          <Representation id="{resolution}" mimeType="video/mp4"
                          codecs="avc1.4d401e" bandwidth="{bitrate}000"
                          width="{get_width(resolution)}" height="{get_height(resolution)}">
            <BaseURL>{cdn_url}</BaseURL>
            <SegmentBase indexRange="0-640">
              <Initialization range="0-640"/>
            </SegmentBase>
          </Representation>
        """

    manifest += """
        </AdaptationSet>
      </Period>
    </MPD>
    """

    return manifest
```

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **DASH** | Open standard, multi-codec, DRM support | Complex, larger manifests |
| **HLS** | Apple native, simpler | Limited to H.264, less flexible |
| **Progressive Download** | Simple, no manifest | Not adaptive, wasteful |
| **Custom Protocol** | Optimal for TikTok | Complex, not standard |

---

## 7. Scalability & Performance

### Scaling Per Layer

#### Recommendation Service
- **Servers**: 50-100 servers handling 100K RPS
- **ML Model**: GPU-accelerated batch scoring (200ms/1000 videos)
- **Auto-scale**: CPU > 70%

#### Video Processing
- **Encoding Workers**: 200-500 GPU instances
- **Queue depth**: Kafka topic with 10K partitions
- **Throughput**: 1K+ videos/hour per GPU instance

#### Database Layer

**Cassandra**:
- **Nodes**: 512 nodes across 3 data centers
- **RF**: 3 (cross-DC)
- **Read Quorum**: 1 (fast reads)
- **Write Quorum**: 2 (durable writes)

**PostgreSQL**:
- **Sharding**: 256 shards by user_id
- **Replicas**: 3 per shard

**Elasticsearch**:
- **Shards**: 20 shards per index
- **Replicas**: 2

### Query Optimization

#### Recommendation Query
```python
# Optimized: Cache + In-memory ranking
user_recs = redis.get(f"recs:{user_id}")  # O(1), 30ms
if not user_recs:
    candidates = cassandra.query(...)  # O(log n), 150ms
    scores = ml_model.predict(candidates)  # O(n log n), 200ms (GPU batch)
    user_recs = rerank(scores)
    redis.setex(f"recs:{user_id}", 3600, user_recs)
```

#### Video Metadata Query
```python
# Batch fetch: 20 videos in parallel
videos = cassandra.execute_batch([
    f"SELECT * FROM videos WHERE video_id={vid}" for vid in video_ids
])  # ~100ms for 20 queries (parallel)
```

### Caching Strategy

#### Multi-Level Cache
```
1. Browser Cache: User's last FYP (30 sec - 1 min)
2. Redis Cache (L1):
   - user_recs:{user_id} → 1 hour
   - video_metrics:{video_id} → 1 hour
   - hashtag_videos:{hashtag_id} → 30 min
3. Cassandra Row Cache: Disabled (application cache better)
4. Cassandra Disk: Persistent
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|-----------|
| **Video Service down** | Upload disabled, feed only | Load balancer redirects |
| **Cassandra node fails** | Temporary latency | RF=3, read quorum=1 |
| **Redis fails** | Cache miss, slight latency increase | Replication RF=2 |
| **ML model fails** | Fall back to trending videos | Fallback algorithm |
| **Transcoding queue backed up** | Video availability delayed | Auto-scale workers |
| **CDN edge down** | Users fetched from origin | Automatic failover |

### Durability & Consistency

#### Video Upload Durability
```
1. Write to Cassandra (RF=3) → durable after 2 replicas ACK
2. Emit to Kafka (RF=3 brokers) → durable
3. Async: Transcode, index in ES, update recommendations

Durability: 99.9999%
Consistency: Strong for metadata, eventual for engagement
```

### Availability Targets

| Component | Availability | RTO | RPO |
|-----------|--------------|-----|-----|
| **API Servers** | 99.99% | <10s | N/A |
| **Cassandra** | 99.999% | <30s | 0 (RF=3) |
| **Redis** | 99.9% | <1min | <1min |
| **CDN** | 99.99% | <5min | N/A |
| **Overall** | 99.99% | <30s | <1min |

---

## 9. Monitoring & Observability

### Key Metrics Table

| Metric | Target | Alert | Tool |
|--------|--------|-------|------|
| **Recommendation Latency (p99)** | <600ms | >1s | Prometheus |
| **Video Stream Start (p95)** | <500ms | >1s | Prometheus |
| **Video Upload Time** | <5min | >10min | CloudWatch |
| **Recommendation Cache Hit Rate** | >85% | <75% | Redis INFO |
| **ML Model Accuracy** | >0.75 (NDCG@5) | <0.70 | Custom metrics |
| **Engagement Rate** | >5% (likes per video) | <3% | Prometheus |
| **Error Rate** | <0.1% | >0.5% | Prometheus |
| **Transcoding Queue Depth** | <1000 videos | >5000 | Kafka metrics |
| **CDN Cache Hit Rate** | >90% | <85% | CDN logs |

### Logging & Tracing

#### Structured Logs
```json
{
  "timestamp": "2026-03-17T10:30:00Z",
  "service": "recommendation-service",
  "trace_id": "abc123",
  "user_id": "user_456",
  "event": "fyp_generated",
  "latency_ms": 520,
  "video_count": 20,
  "cache_hit": false,
  "ml_model_version": "v2.3"
}
```

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Choice | Rationale | Alternative |
|----------|--------|-----------|-------------|
| **Video DB** | Cassandra | Write-optimized, distributed | HBase, DynamoDB |
| **Recommendation Model** | LambdaMART (ML) | Accurate ranking | Collaborative filtering, linear model |
| **Caching** | Redis | In-memory, fast, proven | Memcached, DynamoDB |
| **Video Encoding** | Distributed GPU workers | Scalable, cost-efficient | Centralized (limited), third-party (expensive) |
| **Streaming** | DASH/HLS | Standard, proven, ABR | Progressive download (not adaptive) |
| **Search** | Elasticsearch | Full-text, geo-queries, aggregations | PostgreSQL FTS, Solr |
| **Replication** | RF=3 with quorum | High durability, no SPOF | RF=2 (less durable), RF=4+ (expensive) |

---

## 11. Summary

TikTok is a short-form video platform serving 1B+ users with 500M+ DAU consuming 30 minutes of content daily. The system uses **Cassandra for video metadata and user signals** (distributed, write-optimized), **PostgreSQL for user profiles** (strong consistency), and **multi-region CDN** for global video streaming. An **ML-based recommendation engine** (LambdaMART) with multi-stage ranking generates personalized FYP in <600ms. **Distributed GPU workers** transcode 1M+ daily uploads to 4 formats in parallel. **Adaptive bitrate streaming (DASH/HLS)** optimizes video quality based on user bandwidth. The architecture achieves 99.99% availability with <500ms video start time and <600ms feed generation latency.

---

## 12. References

1. [TikTok's Recommendation System (ArXiv - Jiaxi Tang et al.)](https://arxiv.org/abs/2004.07514)
2. [Learning to Rank (LambdaMART) - Microsoft Research](https://www.microsoft.com/en-us/research/publication/from-ranking-to-generation-with-neural-text-generation-for-reading-comprehension-data-augmentation/)
3. [DASH Standard (MPEG-DASH)](https://dashif.org/)
4. [Video Transcoding at Scale (Netflix)](https://netflixtechblog.com/high-quality-video-encoding-at-scale-d159f752e140)
5. [Cassandra in Production (Datastax)](https://www.datastax.com/guides/cassandra-in-production)
6. [Designing TikTok (System Design Interview)](https://systemdesign.one/tiktok-system-design/)
