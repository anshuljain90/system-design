# System Design: Pinterest

## 1. Requirements Clarification

### Functional Requirements (FRs)
1. Users can create pinboards (collections) to organize pins
2. Users can pin images from web or upload new images
3. Users can search for pins by keywords, tags, visual similarity
4. Users can follow other users and pinboards
5. Users can like, comment, and save pins
6. Users can view personalized feed based on interests and follows
7. Pins can link to external URLs (source attribution)
8. Users can see trending pins and recommended content
9. Users can create private vs. public pinboards
10. Rich rich metadata: descriptions, related pins, user credits

### Non-Functional Requirements (NFRs)
1. **Scale**: 500M registered users, 200M MAU, 150K QPS peak
2. **Latency**: Image feed load <500ms, search <1000ms, pin upload <200ms
3. **Consistency**: Eventual consistency for feed, strong for user data
4. **Availability**: 99.95% uptime
5. **Storage**: Multi-PB scale (images, pins, metadata)
6. **Performance**: Image optimization, CDN delivery, visual search
7. **Data Privacy**: Remove pins on DMCA, handle private boards

### Out of Scope
- Advanced ML image recognition
- Real-time collaborative pinboarding
- Video pinning (only images)
- Payment/monetization system

---

## 2. Back-of-the-Envelope Estimation

### Scale Calculation
- **Monthly Active Users (MAU)**: 200M
- **Daily Active Users (DAU)**: 80M (40% of MAU)
- **Hourly requests**: 80M DAU × 15 requests/hour = 1.2B requests/day
- **QPS (Peak)**: 1.2B / 86,400 × 5 (peak multiplier) ≈ **69,000 QPS**

### Breakdown by Operation
- **Feed reads (image scroll)**: 45% = 31K QPS
- **Search**: 20% = 13.8K QPS
- **Pin creation**: 5% = 3.45K QPS
- **Pin interactions** (like, comment, save): 20% = 13.8K QPS
- **User/Pinboard ops**: 10% = 6.9K QPS

### Storage Estimation
- **Images**: 5B pins × average 1 source + 5 resized versions = 30B images
- **Image storage**: 30B images × 150KB average = 4.5 PB
- **Pin metadata**: 5B pins × 2KB = 10TB
- **Pinboards**: 500M users × 10 avg pinboards × 500B = 2.5TB
- **Comments**: 100B comments × 200B = 20TB
- **User data**: 500M users × 2KB = 1TB
- **Total storage (3 years)**: ~5 PB (images), ~50TB (metadata)

### Cache Estimation
- **Hot pins** (trending): 1M pins × 150KB = 150GB
- **User feeds** (in-memory): 80M users × 20KB = 1.6TB
- **Search cache**: 500GB
- **Image thumbnails**: 1B images × 10KB = 10TB
- **Total Cache**: ~15TB (distributed Redis)

### Bandwidth
- **Image outbound**: 31K QPS × 150KB avg = 4.65 GB/s
- **Metadata outbound**: 40K QPS × 5KB avg = 200 MB/s
- **Inbound**: 20K QPS × 3KB avg = 60 MB/s
- **Peak total**: ~5 GB/s (roughly 40 Tbps monthly)

---

## 3. API Design

### Create Pin
```
POST /api/v1/pins
Authorization: Bearer {token}

{
  "title": "Beautiful Kitchen Design",
  "description": "Modern minimalist kitchen with marble countertops",
  "sourceUrl": "https://example.com/design/kitchen",
  "imageUrl": "https://s3.amazonaws.com/user_uploads/image_123.jpg",
  "pinboardId": "pinboard_abc123",
  "tags": ["kitchen", "design", "modern"],
  "metadata": {
    "dominantColors": ["#ffffff", "#000000"],
    "imageWidth": 1920,
    "imageHeight": 1440
  }
}

Response (201):
{
  "id": "pin_xyz789",
  "title": "Beautiful Kitchen Design",
  "imageUrl": "https://cdn.pinterest.com/pin_xyz789.jpg",
  "pinboardId": "pinboard_abc123",
  "createdAt": "2026-03-17T10:00:00Z",
  "likes": 0,
  "comments": 0,
  "saves": 0
}
```

### Search Pins
```
GET /api/v1/pins/search?q=kitchen+design&limit=50&after=cursor
Authorization: Bearer {token}

Response (200):
{
  "pins": [
    {
      "id": "pin_xyz789",
      "title": "Beautiful Kitchen Design",
      "description": "Modern minimalist kitchen...",
      "imageUrl": "https://cdn.pinterest.com/pin_xyz789_600x400.jpg",
      "creator": {
        "id": "user_abc",
        "name": "Interior Designer",
        "profileImage": "https://..."
      },
      "pinboardId": "pinboard_abc123",
      "likes": 1240,
      "comments": 45,
      "saves": 890,
      "isLikedByViewer": false,
      "isSavedByViewer": true,
      "sourceUrl": "https://example.com/design/kitchen",
      "createdAt": "2026-03-15T14:22:00Z"
    }
  ],
  "after": "cursor_next"
}
```

### Get Feed
```
GET /api/v1/feed?limit=20&after=pin_xyz
Authorization: Bearer {token}

Response (200):
{
  "pins": [
    {
      "id": "pin_abc123",
      "title": "Sunset at Beach",
      "imageUrl": "https://cdn.pinterest.com/pin_abc123_600x400.jpg",
      "creator": {"id": "user_xyz", "name": "Travel Blogger"},
      "likes": 5000,
      "comments": 234,
      "saves": 3400,
      "isLikedByViewer": true
    }
  ],
  "after": "pin_next"
}
```

### Like/Save Pin
```
POST /api/v1/pins/{pinId}/like
Authorization: Bearer {token}

{}

Response (200):
{
  "pinId": "pin_xyz789",
  "liked": true,
  "likeCount": 1241
}

POST /api/v1/pins/{pinId}/save
Authorization: Bearer {token}

{
  "pinboardId": "pinboard_abc123"
}

Response (201):
{
  "pinId": "pin_xyz789",
  "pinboardId": "pinboard_abc123",
  "saveId": "save_xyz",
  "savedAt": "2026-03-17T10:05:00Z"
}
```

### Create Pinboard
```
POST /api/v1/pinboards
Authorization: Bearer {token}

{
  "name": "Kitchen Designs",
  "description": "My favorite kitchen inspirations",
  "privacy": "public|private",
  "coverImageUrl": "https://..."
}

Response (201):
{
  "id": "pinboard_abc123",
  "name": "Kitchen Designs",
  "privacy": "public",
  "createdAt": "2026-03-17T10:00:00Z",
  "pinCount": 0,
  "followerCount": 0
}
```

### Visual Search
```
GET /api/v1/search/visual?imageUrl={imageUrl}&limit=50
Authorization: Bearer {token}

Response (200):
{
  "similarPins": [
    {
      "id": "pin_match1",
      "title": "Similar Kitchen",
      "imageUrl": "https://cdn.pinterest.com/pin_match1.jpg",
      "similarity": 0.95,
      "creator": {...}
    }
  ]
}
```

### Get User's Pinboards
```
GET /api/v1/users/{userId}/pinboards?limit=20
Authorization: Bearer {token}

Response (200):
{
  "pinboards": [
    {
      "id": "pinboard_abc123",
      "name": "Kitchen Designs",
      "privacy": "public",
      "pinCount": 45,
      "followerCount": 234,
      "coverImageUrl": "https://...",
      "createdAt": "2026-03-17T10:00:00Z"
    }
  ]
}
```

---

## 4. Data Model / Schema Design

### Database Choice
**Primary**: PostgreSQL (user data, pin metadata, relationships)
**Cache**: Redis (hot pins, feed cache, search queries)
**Image Store**: S3/GCS (full-resolution images)
**CDN**: CloudFront (image delivery, thumbnails)
**Search**: Elasticsearch (pin search, full-text, tags)
**Vector Database**: Pinecone/Milvus (visual similarity search)
**Time-Series**: InfluxDB (trending scores)

### Core Entities

#### Users Table
```sql
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  passwordHash VARCHAR(255) NOT NULL,
  username VARCHAR(50) UNIQUE NOT NULL,
  displayName VARCHAR(100),
  profileImage VARCHAR(255),
  bio TEXT,
  location VARCHAR(100),
  website VARCHAR(255),
  followerCount BIGINT DEFAULT 0,
  followingCount BIGINT DEFAULT 0,
  pinCount BIGINT DEFAULT 0,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updatedAt TIMESTAMP,

  INDEX idx_username (username),
  INDEX idx_email (email),
  INDEX idx_followerCount (followerCount DESC)
);
```

#### Pins Table
```sql
CREATE TABLE pins (
  id BIGSERIAL PRIMARY KEY,
  creatorId BIGINT NOT NULL,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  sourceUrl VARCHAR(255),
  imageUrl VARCHAR(255) NOT NULL,
  imageThumbnailUrl VARCHAR(255),
  imageWidth INT,
  imageHeight INT,
  imageSizeBytes BIGINT,
  dominantColors TEXT[], -- JSON array of hex colors
  likeCount BIGINT DEFAULT 0,
  commentCount BIGINT DEFAULT 0,
  saveCount BIGINT DEFAULT 0,
  redownloadCount BIGINT DEFAULT 0,
  tags TEXT[], -- JSON array
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updatedAt TIMESTAMP,
  isDeleted BOOLEAN DEFAULT FALSE,

  FOREIGN KEY (creatorId) REFERENCES users(id),
  INDEX idx_creatorId_createdAt (creatorId, createdAt DESC),
  INDEX idx_likeCount_createdAt (likeCount DESC, createdAt DESC),
  INDEX idx_createdAt (createdAt DESC),
  INDEX idx_tags (tags)
);
```

#### Pinboards Table
```sql
CREATE TABLE pinboards (
  id BIGSERIAL PRIMARY KEY,
  ownerId BIGINT NOT NULL,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  coverImageUrl VARCHAR(255),
  privacy VARCHAR(20) NOT NULL, -- 'public', 'private', 'secret'
  pinCount BIGINT DEFAULT 0,
  followerCount BIGINT DEFAULT 0,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updatedAt TIMESTAMP,

  FOREIGN KEY (ownerId) REFERENCES users(id) ON DELETE CASCADE,
  INDEX idx_ownerId_privacy (ownerId, privacy),
  INDEX idx_followerCount (followerCount DESC)
);
```

#### Pin_Pinboard Junction Table
```sql
CREATE TABLE pin_pinboards (
  id BIGSERIAL PRIMARY KEY,
  pinId BIGINT NOT NULL,
  pinboardId BIGINT NOT NULL,
  position INT,
  addedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (pinId) REFERENCES pins(id) ON DELETE CASCADE,
  FOREIGN KEY (pinboardId) REFERENCES pinboards(id) ON DELETE CASCADE,
  UNIQUE (pinId, pinboardId),
  INDEX idx_pinboardId_position (pinboardId, position),
  INDEX idx_pinId (pinId)
);
```

#### Likes Table
```sql
CREATE TABLE likes (
  id BIGSERIAL PRIMARY KEY,
  userId BIGINT NOT NULL,
  pinId BIGINT NOT NULL,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (pinId) REFERENCES pins(id) ON DELETE CASCADE,
  UNIQUE (userId, pinId),
  INDEX idx_pinId_createdAt (pinId, createdAt DESC),
  INDEX idx_userId_createdAt (userId, createdAt DESC)
);
```

#### Saves Table
```sql
CREATE TABLE saves (
  id BIGSERIAL PRIMARY KEY,
  userId BIGINT NOT NULL,
  pinId BIGINT NOT NULL,
  pinboardId BIGINT NOT NULL,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (pinId) REFERENCES pins(id) ON DELETE CASCADE,
  FOREIGN KEY (pinboardId) REFERENCES pinboards(id) ON DELETE CASCADE,
  UNIQUE (userId, pinId), -- User can save pin once
  INDEX idx_userId_pinboardId (userId, pinboardId),
  INDEX idx_pinId (pinId)
);
```

#### Comments Table
```sql
CREATE TABLE comments (
  id BIGSERIAL PRIMARY KEY,
  pinId BIGINT NOT NULL,
  authorId BIGINT NOT NULL,
  content TEXT NOT NULL,
  likeCount BIGINT DEFAULT 0,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updatedAt TIMESTAMP,
  isDeleted BOOLEAN DEFAULT FALSE,

  FOREIGN KEY (pinId) REFERENCES pins(id) ON DELETE CASCADE,
  FOREIGN KEY (authorId) REFERENCES users(id),
  INDEX idx_pinId_createdAt (pinId, createdAt DESC),
  INDEX idx_authorId_createdAt (authorId, createdAt DESC)
);
```

#### Follows Table
```sql
CREATE TABLE follows (
  id BIGSERIAL PRIMARY KEY,
  followerId BIGINT NOT NULL,
  followingId BIGINT NOT NULL,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (followerId) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (followingId) REFERENCES users(id) ON DELETE CASCADE,
  UNIQUE (followerId, followingId),
  CHECK (followerId != followingId),
  INDEX idx_followerId (followerId),
  INDEX idx_followingId (followingId)
);
```

#### Pinboard Follows Table
```sql
CREATE TABLE pinboard_follows (
  id BIGSERIAL PRIMARY KEY,
  userId BIGINT NOT NULL,
  pinboardId BIGINT NOT NULL,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (pinboardId) REFERENCES pinboards(id) ON DELETE CASCADE,
  UNIQUE (userId, pinboardId),
  INDEX idx_pinboardId_createdAt (pinboardId, createdAt DESC),
  INDEX idx_userId (userId)
);
```

---

## 5. High-Level Design

### Architecture Diagram
```
                    ┌─────────────────────────────────────┐
                    │     CDN (CloudFront)                │
                    │  Images, Thumbnails, Resized Pins   │
                    │  (Global edge cache)                │
                    └──────────────┬──────────────────────┘
                                   │
        ┌──────────────────────────┼──────────────────────────┐
        │                          │                          │
   ┌────▼────┐            ┌────────▼────────┐       ┌────────▼──────────┐
   │  Web    │            │   Mobile App    │       │  WebSocket Gate   │
   │ Clients │            │  (High Volume)  │       │  (Feed streaming) │
   └────┬────┘            └────────┬────────┘       └────────┬──────────┘
        │                          │                          │
        └──────────────────────────┼──────────────────────────┘
                                   │
                    ┌──────────────▼──────────────┐
                    │  API Gateway / Load Balancer│
                    │  Rate Limiting, Auth Cache  │
                    └──────────────┬──────────────┘
                                   │
        ┌──────────────────────────┼──────────────────────────┐
        │                          │                          │
   ┌────▼──────────┐    ┌──────────▼──────────┐  ┌────────────▼────────┐
   │   Feed        │    │   Pin Service       │  │   Search Service    │
   │   Service     │    │                     │  │                     │
   │               │    │ - Create pin        │  │ - Keyword search    │
   │ - Personalize │    │ - Like/Save         │  │ - Visual search     │
   │   feed        │    │ - Delete            │  │ - Tag search        │
   │ - Rank pins   │    │ - Comment           │  │ - Trending pins     │
   │ - Trending    │    │ - Image processing  │  │                     │
   └────┬──────────┘    └────────┬────────────┘  └────────────┬────────┘
        │                        │                             │
        └────────────────────────┼─────────────────────────────┘
                                 │
        ┌────────────────────────┼──────────────────────────┐
        │                        │                          │
   ┌────▼──────────┐    ┌────────▼────────┐     ┌──────────▼────────┐
   │    Redis      │    │  PostgreSQL     │     │  Elasticsearch    │
   │    Cluster    │    │  (Primary DB)   │     │  (Pin Search)     │
   │               │    │                 │     │                   │
   │ - Hot pins    │    │ Partitioned by: │     │ - Pin index       │
   │ - User feeds  │    │ - userId        │     │ - Tag index       │
   │ - Search      │    │ - pinboardId    │     │ - Creator index   │
   │   cache       │    │ - pinId         │     │                   │
   │ - Like counts │    │                 │     │                   │
   │ - Comments    │    │                 │     │                   │
   └────┬──────────┘    └────────┬────────┘     └──────────┬────────┘
        │                        │                          │
        └────────────────────────┼──────────────────────────┘
                                 │
        ┌────────────────────────┼──────────────────────────┐
        │                        │                          │
   ┌────▼──────────┐    ┌────────▼────────┐     ┌──────────▼────────┐
   │   Message     │    │   Vector DB     │     │    S3 / GCS      │
   │   Queue       │    │   (Pinecone)    │     │  (Image Storage) │
   │  (Kafka)      │    │                 │     │                  │
   │               │    │ - Visual search │     │ - Source images  │
   │ - Pin events  │    │ - Similarity    │     │ - User uploads   │
   │ - Like events │    │ - Embeddings    │     │ - Resized images │
   │ - Save events │    │                 │     │                  │
   └─────┬─────────┘    └────────────────┘     └──────────────────┘
         │
    ┌────▼──────────┐
    │ Real-time     │
    │ Service       │
    │ (Feed, Like   │
    │  count sync)  │
    └───────────────┘
```

### Component Responsibility Table

| Component | Responsibility | Technology | Scale |
|-----------|-----------------|-----------|-------|
| API Gateway | Request routing, rate limiting, auth | nginx/ALB | 150K QPS |
| Feed Service | Personalized feed, ranking, caching | Python/Node.js | 20 instances |
| Pin Service | Pin CRUD, like/save, commenting | Java/Go | 25 instances |
| Search Service | Keyword search, visual search | Go | 15 instances |
| Redis Cluster | Hot data, feed cache, ranking data | Redis Cluster | 15TB total |
| PostgreSQL | User data, pins, interactions | PostgreSQL (Sharded) | 5 shards |
| Elasticsearch | Full-text search on pins | Elasticsearch | 50 nodes |
| Vector DB | Visual similarity, embeddings | Pinecone/Milvus | 1B embeddings |
| Kafka | Event streaming for async tasks | Apache Kafka | 8 brokers |
| Real-time Service | Feed updates, like count sync | Node.js | 15 instances |
| S3/GCS | Image storage, uploads | S3/GCS | 5 PB |
| CDN | Image delivery, resizing, caching | CloudFront | Global |
| Image Processing | Resize, thumbnail, format conversion | AWS Lambda | Auto-scaling |

### Core Workflow: Pin Creation and Feed Generation

```mermaid
sequenceDiagram
    actor User
    participant Client
    participant APIGateway
    participant PinService
    participant ImageProcessor
    participant PostgreSQL
    participant Redis
    participant S3
    participant VectorDB
    participant Elasticsearch
    participant Kafka

    User->>Client: Upload image + pin details
    Client->>APIGateway: POST /api/v1/pins
    APIGateway->>APIGateway: Validate auth, rate limit

    APIGateway->>PinService: Route to Pin Service

    PinService->>S3: Upload image (original)
    S3-->>PinService: image_url = s3://bucket/pin_abc123.jpg

    PinService->>ImageProcessor: Async task: resize + thumbnail
    ImageProcessor->>S3: Store resized versions (600x400, 300x200, etc.)
    ImageProcessor->>S3: Store thumbnail (100x100)

    PinService->>VectorDB: Extract image embedding (async)
    VectorDB-->>VectorDB: Process image → embedding vector

    PinService->>PostgreSQL: INSERT pin record
    PostgreSQL-->>PinService: pin_id = pin_abc123

    PinService->>PostgreSQL: INSERT pin_pinboards (join table)
    PostgreSQL-->>PinService: Success

    PinService->>Elasticsearch: Index pin for search (async)
    Elasticsearch-->>Elasticsearch: Index pin, tags, description

    PinService->>Redis: SET pin:abc123:data (cache metadata)
    PinService->>Redis: ZADD pinboard:xyz:pins position (for ordering)

    PinService->>Kafka: Emit PinCreatedEvent {pinId, creatorId, pinboardId}

    PinService-->>APIGateway: {pinId, imageUrl, ...}
    APIGateway-->>Client: 201 Created
    Client-->>User: Show pin in pinboard

    par Async Feed Updates
        Kafka->>FeedService: PinCreatedEvent consumed
        FeedService->>PostgreSQL: Find users following creator
        FeedService->>Redis: Update feed:{userId}:hot with new pin
        FeedService->>RealTimeService: Broadcast to connected followers
        RealTimeService->>WebSocket: Push new pin to feed
    end

    par Indexing & Search
        Kafka->>Elasticsearch: Index pin for full-text search
        Kafka->>VectorDB: Store image embedding
    end
```

### Step-by-Step Workflow Explanation

**Pin Creation Flow:**
1. User uploads image and fills pin details (title, description, pinboard)
2. Client sends multipart POST request to API Gateway
3. API Gateway validates auth token and applies rate limiting
4. Pin Service receives request and validates image (size, format)
5. Upload original image to S3, get image URL
6. Queue async image processing task (resize to multiple dimensions, create thumbnails)
7. Extract image embedding asynchronously using machine learning model
8. INSERT pin record into PostgreSQL with metadata (colors, dimensions, etc.)
9. INSERT junction record in pin_pinboards table (link pin to pinboard)
10. Cache pin metadata in Redis with hot key pattern
11. Publish PinCreatedEvent to Kafka
12. Return pin ID and metadata to client

**Feed Generation Flow:**
1. User opens Pinterest home feed
2. Client requests GET /api/v1/feed
3. API Gateway checks Redis cache for feed:{userId}
4. Cache hit (< 1 hour old): return cached feed
5. Cache miss:
   a. Query PostgreSQL: SELECT pins FROM users_following WHERE userId
   b. Get pinboards user follows
   c. Rank pins by: recency (50%), engagement (likes 30%), trending score (20%)
   d. Apply personalization: filter by user interests, topics
   e. Limit to 20 pins per page
6. Cache feed in Redis with 1-hour TTL
7. Return feed with images (CDN-optimized URLs for mobile device size)
8. Real-time service maintains WebSocket connection for live like count updates

---

## 6. Deep Dive: Critical Components

### Component 1: Image Processing & CDN Optimization

**Challenge**: 5 PB storage with 69K QPS peak = 4.65 GB/s bandwidth; need fast delivery to global users; multiple sizes for different devices

**Solution**: Multi-size generation + CDN with caching + Lambda processing

```
Image Pipeline:

1. User uploads: 4000x3000 image (5-10 MB)
2. Store original in S3: s3://pins/originals/pin_abc123.jpg
3. Queue Lambda task for processing

4. Lambda Process Task (async, parallelizable):
   - Create 600x450 (desktop feed): 150KB
   - Create 300x225 (mobile feed): 50KB
   - Create 236x236 (square thumbnail): 30KB
   - Create 100x100 (profile thumbnail): 10KB
   - Create 1000x750 (detail view): 200KB
   - Total: 5 versions per pin

5. Store all in S3 with cache headers:
   - Original: Cache-Control: private, max-age=31536000
   - Processed: Cache-Control: public, max-age=31536000
   - Format: WebP for modern browsers, JPEG fallback

6. CloudFront CDN:
   - Origin: S3 bucket
   - Edge locations: 200+ globally
   - Automatic format negotiation (WebP vs JPEG)
   - On-the-fly resizing via Lambda@Edge (500ms processing)

CDN Cache Invalidation:
- DMCA takedown: Invalidate pin_abc123_* (all sizes)
- Lazy invalidation: Remove from CDN cache, serve from origin until cache expires
- Cost: ~$0.005 per invalidation request

Storage Estimation:
- 5B pins × 5 resized versions × 150KB avg = 3.75 PB
- Plus originals (10MB avg): 50TB
- Total: ~3.8 PB

Bandwidth Optimization:
- WebP format: 30% reduction vs JPEG
- Progressive JPEGs: Show low-quality first, progressively enhance
- HTTP/2 Server Push: Push related images for feed scroll
- Compression: gzip for metadata (5:1 ratio)

Cost Analysis (AWS):
- S3 storage: 5 PB × $0.023/GB = $115K/month
- S3 GET: 4.65 GB/s × 2.6M requests/month = $10K/month
- CloudFront: 4.65 GB/s × $0.085/GB = $45K/month
- Lambda image processing: 5M pins/month × $0.0000167 = $100/month
- Total: ~$170K/month
```

| Aspect | Trade-off | Choice | Rationale |
|--------|-----------|--------|-----------|
| Original Storage | Keep vs Delete | Keep | DMCA requires source proof, legal hold |
| Resizing | CloudFront vs S3 | CloudFront | Dynamic sizing on-the-fly, no pre-compute |
| Format | JPEG vs WebP vs PNG | WebP + JPEG fallback | 30% smaller, modern browser support |
| Caching | CDN vs Origin | CDN (365 days) | Immutable URLs (hash-based), safe to cache forever |
| Processing | Synchronous vs Lambda | Lambda (async) | Doesn't block user upload, cost-effective |

### Component 2: Feed Ranking & Personalization

**Challenge**: 200M MAU viewing personalized feeds; need real-time ranking on 5B pins; balance freshness vs. engagement

**Solution**: Multi-factor ranking with Redis caching + machine learning scoring

```
Feed Ranking Algorithm:

Base Scoring Function:
score(pin) = freshness(pin) × 50% + engagement(pin) × 30% + trending(pin) × 20%

Freshness Component:
freshness = exp(-time_decay_factor × hours_since_creation)
- Recent pins (< 1 hour): score = 1.0
- 1-24 hours: score = 0.5-0.7
- > 24 hours: score = 0.2-0.3
- Ensures new content shows prominently

Engagement Component:
engagement = log(1 + likes) × 0.4 + log(1 + saves) × 0.4 + log(1 + comments) × 0.2
- Logarithmic scaling prevents dominant high-engagement pins
- Saves weighted equally to likes (indicates strong preference)
- Comments indicate discussion quality

Trending Component:
trending_score = likes_per_hour / average_likes_per_hour_for_category
- Updated every 5 minutes by batch job
- Category-specific trending (kitchen, fashion, travel, etc.)
- Prevents echo chambers

Personalization Layer:
personalization_boost = sum(user_interests ∩ pin_topics) / total_pins_shown
- If user likes "kitchen design", boost all kitchen pins by 1.2x
- Track implicit interests via saves and explicit (followed pinboards)
- A/B testing: test ranking weights on 5% of users

Redis Caching:
feed:{userId}:hot (1hr TTL) = [
  {pinId: 1, score: 8.9, freshness: 0.9, engagement: 0.95, trending: 0.85},
  {pinId: 2, score: 8.5, ...},
  ...
]

Generation Latency:
- Cache hit: < 50ms
- Cache miss (compute):
  - Get user interests from Redis: 10ms
  - Query top 500 candidate pins: 100ms
  - Rank locally (machine memory): 50ms
  - Total: 160ms (< 500ms target)

Real-time Updates:
- When pin gets like: Update engagement score in Redis
- Async batch job every 5 minutes: Recompute trending
- WebSocket broadcast: Push updated like count to viewers (< 2sec)
```

| Aspect | Trade-off | Choice | Rationale |
|--------|-----------|--------|-----------|
| Update Frequency | Real-time vs Batch (5min) vs Static (1hr) | Batch (5min) | Balance freshness vs compute cost |
| Freshness Decay | Linear vs Exponential | Exponential | Natural user behavior (recent bias) |
| Personalization | ML model vs Rule-based | Rule-based (for now) | Lower latency, explainable |
| Caching | 1 hour vs 24 hours | 1 hour | Catches trending shifts, ~80% hit rate |

### Component 3: Visual Search & Similarity

**Challenge**: Search based on image content, not just text; find similar pins for recommendation; scale to billions of images

**Solution**: Vector embeddings + FAISS/Pinecone + approximate nearest neighbor search

```
Visual Search Architecture:

1. Image Feature Extraction:
   - Use pre-trained CNN (ResNet-152 or Vision Transformer)
   - Extract 2048-dimensional embedding vector per pin image
   - Fine-tune on Pinterest's dataset (similar pins)
   - 5 seconds inference per image on GPU

2. Vector Database (Pinecone):
   - Store 5B embeddings (2048 dimensions)
   - Size: 5B × 2048 × 4 bytes = 40TB
   - Pinecone index: 40TB (distributed across shards)

3. Indexing Pipeline:
   - All historical pins (5B) indexed (offline)
   - New pins indexed within 30 minutes (batch job runs hourly)
   - Update frequency: 1x per day for reranking

4. Search Query Flow:
   User uploads image or selects existing pin:
   a) Extract embedding from image (5sec, or cache if existing pin)
   b) Query Pinecone: nearest_neighbors(embedding, k=100)
   c) Pinecone returns 100 similar pins with scores (0-1)
   d) Apply secondary ranking:
      - Filter by date (prefer recent)
      - Filter by engagement (minimum 10 likes)
      - Re-rank by combination: similarity_score × 0.7 + recency × 0.3
   e) Return top 20 as recommendations

5. Query Latency:
   - Image upload: 2sec
   - Embedding extraction: 5sec
   - Vector search (Pinecone): 200ms
   - Secondary ranking: 50ms
   - Total: 7.25sec (acceptable for search feature)

6. Embedding Space Properties:
   - Semantic similarity: "kitchen" images cluster together
   - Complementary search: search "similar to kitchen" → bedroom, living room
   - Cross-category: "modern design" spans kitchen, bedroom, furniture
   - User preference: Train separate embedding space per user segment

Advanced Features:
- Sketch search: User draws → convert to image → embed → search
- Combined search: Text + visual (blend embeddings 50/50)
- Trend filtering: Similar + trending in category
- Personalized similarity: User's past saves weighted in scoring

Cost:
- Pinecone: 1.5M vectors/month × tier pricing ≈ $5K/month
- GPU inference (Lambda): 500K images/day × $0.0001 per image = $50/month
- Model fine-tuning: 1x per quarter ≈ $2K
```

| Aspect | Trade-off | Choice | Rationale |
|--------|-----------|--------|-----------|
| Embedding Dimension | 512 vs 2048 vs 4096 | 2048 | Balance accuracy vs latency/cost |
| Update Frequency | Real-time vs Hourly vs Daily | Hourly | Catches new pins, reasonable compute |
| Model | ResNet vs Vision Transformer vs CLIP | Vision Transformer | Better semantic understanding, newer |
| Indexing Strategy | Flat vs Hierarchical | Hierarchical (IVF) | Pinecone default, 50x speedup |
| Quantization | Yes vs No | Yes (INT8) | 4x smaller index, 2% accuracy loss acceptable |

---

## 7. Scalability & Performance

### Horizontal Scaling Per Layer

#### Feed Service
```
Load: 31K QPS
Instances: 20 (avg 1.55K QPS/instance)
Scaling metric: Latency p99 > 300ms or CPU > 80%

Auto-scaling Policy:
- Scale up: +2 instances if breached
- Scale down: -1 instance if p99 < 150ms AND CPU < 30%
- Cooldown: 5 minutes
```

#### Pin Service
```
Load: 20.35K QPS (creation + interactions)
Instances: 25 (avg 814 QPS/instance)
Scaling: +3 instances if any operation latency > 200ms

Load Breakdown:
- Pin creation: 3.45K QPS (requires DB write)
- Interactions (like/save/comment): 13.8K QPS
- Profile operations: 3.1K QPS
```

#### Search Service
```
Load: 13.8K QPS
Instances: 15 (avg 920 QPS/instance)
Two modes:
- Keyword search: Elasticsearch queries (200-500ms)
- Visual search: Vector DB queries (200ms) + reranking (50ms)

Scaling: +2 instances if Elasticsearch query latency > 1 second
```

#### Image Processing
```
Load: 1.5M new pins/day
Lambda functions: Auto-scaling (0-1000 concurrent)
Processing time: 5-30 seconds per image
Cost: $0.0000167 per GB-second
Parallelism: 10 sizes processed in parallel (10 seconds total)
```

#### Database Sharding
```
PostgreSQL Sharding by userId (5 shards):
- Shard distribution: Even (20% each)
- Replication: 2 read replicas per shard
- Load per shard: ~340 QPS
- Scaling: Add replica if replication lag > 2 seconds

Cross-shard queries:
- Search by pin metadata: Query all 5 shards in parallel (100ms)
- Feed (user's following): Shard by userId (single shard, fast)
```

#### Redis Clustering
```
Topology: Redis Cluster with 12 nodes (6 master, 6 replica)
Consistent hashing for key distribution

Memory allocation:
- Hot pins: 150GB (eviction: LRU)
- Feed cache: 800GB
- Like counts: 200GB
- Comments: 100GB
- Search cache: 200GB
- Total: 1.45TB / 2TB = 72% utilization

Eviction policy: LRU (least recently used)
If > 90% memory: Redis starts evicting, performance degrades
Scaling: Add 2 master + 2 replica nodes if > 85% utilization
```

### Performance Optimizations

**Caching Strategy**:
- Hot pins (top 1M by likes): 48-hour TTL
- User feeds: 1-hour TTL (~80% hit rate)
- Like counts: 5-minute TTL (refresh as user scrolls)
- Search results: 30-minute TTL (less volatile)
- User interests: 24-hour TTL (computed offline)

**Database Query Optimization**:
- Denormalize like/comment/save counts on pins table (updated by Kafka consumer)
- Composite index: (createdAt DESC, likeCount DESC) for trending
- Query hints: Avoid full table scans
- Statement timeout: 5 seconds max per query

**Network Optimization**:
- Image URLs optimized for CDN (hash-based, immutable)
- JSON response compression: gzip 5:1 ratio
- Pagination: Keyset pagination (cursor-based, not OFFSET)
- Batch API: POST /batch to fetch 50 pins in 1 request

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Recovery

| Failure Scenario | Impact | Detection | Recovery |
|-----------------|--------|-----------|----------|
| PostgreSQL Primary Down | Writes blocked, 404 on new pins | Health check fail | Failover to replica (30-60sec) |
| Redis Node Down | 8% cache loss (1/12 nodes) | Cluster detects | Rebalance cluster, query DB |
| Pin Service Down | 1/25 requests timeout | Health check miss | Restart service, traffic rerouted |
| Image upload fails | User retry needed | Upload endpoint error | Fallback to backup S3 region |
| CDN edge down | Regional latency increase | Latency spike alert | Auto-reroute to next nearest edge |
| Elasticsearch down | Search unavailable | Query timeout | Fallback to DB full-text (slower) |
| Vector DB down | Visual search unavailable | Pinecone health check | Fallback to keyword search |

### Data Durability

```
Pin Data Durability:
1. Synchronous: Write to PostgreSQL primary (fsync=on)
2. Replication: Async replica (< 100ms lag)
3. Backup: Daily snapshot to S3
4. RTO: 30-60 seconds (failover)
5. RPO: < 1 minute

Image Data Durability:
1. S3 Multi-region replication (us-east-1 ↔ us-west-2)
2. Versioning: Keep previous versions for 30 days
3. Cross-region copy: Async (< 1 hour)
4. RTO: Immediate (replicated data available)
5. RPO: < 1 minute (multiple copies)

Metadata Durability:
- Pins table: Replicated, backed up daily
- Likes/Saves: Regenerable from Kafka (event sourcing)
- Comments: Replicated, critical data

GDPR/Privacy:
- Pin deletion: Soft-delete (mark deleted, hide from UI)
- User deletion: Hard-delete from user table, cascade delete pins
- Right to be forgotten: Remove from CDN + S3 (30-day grace period)
```

### High Availability Configuration

```
Multi-Region Setup:
- Primary: us-east-1 (3 AZ, active)
- Secondary: us-west-2 (read replicas)
- Tertiary: eu-west-1 (read-only)

Service Availability Targets:
- Feed Service: 99.95% (2.16 hours/month)
- Pin Service: 99.9% (43 minutes/month)
- Search Service: 99.99% (4 minutes/month)
- Database: 99.99%
- Image delivery: 99.99% (via CloudFront)
- Overall: 99.9% (43 minutes/month)

Graceful Degradation:
- Feed down: Serve cached feed (< 1 hour old)
- Pin creation down: Queue in Kafka, retry later
- Search down: Show "search unavailable" message
- Image delivery down: Serve lower resolution from origin
```

---

## 9. Monitoring & Observability

### Key Metrics

| Category | Metric | Alert Threshold | Tool |
|----------|--------|-----------------|------|
| Latency | Feed load p99 | > 500ms | Datadog |
| Latency | Pin creation p99 | > 200ms | Datadog |
| Latency | Search p99 | > 1000ms | Datadog |
| Latency | Image resize p95 | > 30sec | Datadog |
| Throughput | QPS (API) | < 138K QPS (90% capacity) | Prometheus |
| Error Rate | 5xx errors | > 0.1% | Datadog |
| Error Rate | Image upload failures | > 0.5% | Custom |
| Database | Query latency p99 | > 100ms | RDS CloudWatch |
| Database | Replication lag | > 2 seconds | Custom metric |
| Cache | Redis memory usage | > 85% of allocated | Redis CLI |
| Cache | Hit ratio | < 70% | Redis stats |
| Queue | Kafka consumer lag | > 30 minutes | Kafka monitoring |
| CDN | Cache hit ratio | < 80% | CloudFront logs |
| Business | Daily Active Users | Down > 10% | Custom dashboard |
| Business | Pin creation rate | Down > 5% | Custom dashboard |
| Business | Search success rate | < 95% | Custom dashboard |

### Logging Strategy

```
Structured Logging (ELK Stack):

Pin Creation Event:
{
  "timestamp": "2026-03-17T10:00:00Z",
  "trace_id": "xyz-123",
  "user_id": "user_456",
  "event_type": "pin_created",
  "pin_id": "pin_abc123",
  "pinboard_id": "pinboard_xyz",
  "image_size_bytes": 2500000,
  "image_dimensions": "3000x4000",
  "processing_latency_ms": 150,
  "s3_latency_ms": 45,
  "db_latency_ms": 25,
  "elasticsearch_latency_ms": 30,
  "status": "success"
}

Feed Load Event:
{
  "timestamp": "2026-03-17T10:05:00Z",
  "trace_id": "abc-789",
  "user_id": "user_456",
  "event_type": "feed_loaded",
  "pin_count": 20,
  "cache_hit": true,
  "cache_age_seconds": 1800,
  "latency_ms": 45,
  "algorithm_version": "ranking_v3",
  "status": "success"
}

Image Search Event:
{
  "timestamp": "2026-03-17T10:10:00Z",
  "trace_id": "def-000",
  "user_id": "user_456",
  "event_type": "visual_search",
  "query_embedding_time_ms": 5000,
  "vector_search_time_ms": 200,
  "reranking_time_ms": 50,
  "result_count": 20,
  "status": "success"
}

Retention: 30 days in Elasticsearch, 1 year in S3
```

---

## 10. Trade-offs & Alternatives

### Major Design Decisions

| Decision | Choice | Alternative | Trade-off |
|----------|--------|------------|-----------|
| **Image Storage** | S3 with CDN | Self-hosted storage | S3: operational simplicity, costs 2x self-hosted |
| **Image Resizing** | Lambda (async) | Pre-compute all sizes | Async: more flexible, faster upload experience |
| **Ranking** | Multi-factor + ML | Pure engagement | Multi-factor: more balanced, complex tuning |
| **Feed Cache TTL** | 1 hour | 24 hours | 1hr: fresher, 24hr: better hit rate (75% vs 90%) |
| **Visual Search** | Pinecone | Self-hosted FAISS | Pinecone: managed, 3x cost but 10x ops overhead saved |
| **Search Engine** | Elasticsearch | PostgreSQL FTS | ES: 50x faster, more features, 3x cost |
| **Database** | PostgreSQL sharded | MongoDB | PG: ACID, complex queries; MongoDB: simpler sharding |

### Alternative Architectures

**Option 1: No Image Resizing (store only original)**
- Serve same size to all devices
- Trade-off: 3x slower on mobile, worse user experience
- Suitable for: Budget constraints, not consumer scale

**Option 2: Cache Every Feed (vs. 1-hour TTL)**
- Pre-compute and cache feeds for all users
- Trade-off: 80M users × 20 pins × 2KB = 3.2TB cache, expensive
- Suitable for: Small user base (< 10M)

**Option 3: Real-time ML Ranking (vs. batch)**
- Run ML model on-demand for each feed request
- Trade-off: 500ms+ latency, 10x infrastructure cost
- Suitable for: When freshness is critical (news, not Pinterest)

**Option 4: Monolithic Image Processing**
- Run image processing in main Pin Service
- Trade-off: Pin creation latency 20s+ (unacceptable)
- Suitable for: Low-volume applications

---

## 11. Summary

Pinterest's system design handles 200M MAU with 69K QPS across image discovery, feed ranking, and search. The architecture uses PostgreSQL sharding by userId for pin metadata and user relationships, Redis clustering for hot data and feed caching (1.45TB), Elasticsearch for full-text search, and Pinecone vector database for visual similarity search. Images are stored in S3 across 5PB with CDN delivery and 5 resized versions per image. The feed ranking combines freshness (exponential decay), engagement (logarithmic likes/saves/comments), and trending scores (category-specific), cached for 1 hour with 80% hit rate. Image processing is asynchronous via Lambda, extracting embeddings concurrently for visual search. High availability is achieved through multi-region replication, automatic failover, and graceful degradation. Monitoring via Datadog tracks feed latency, cache hit ratios, and image processing performance.

---

## 12. References

- [Designing Data-Intensive Applications](https://dataintensive.fund/) - Martin Kleppmann
- [Pinterest Engineering Blog](https://medium.com/pinterest-engineering) - Pinterest Technical Articles
- [Vision Transformer Paper](https://arxiv.org/abs/2010.11929) - Dosovitskiy et al.
- [Pinecone Vector Database Documentation](https://www.pinecone.io/learn/)
- [Elasticsearch Full-Text Search Guide](https://www.elastic.co/guide/en/elasticsearch/reference/current/)
- [AWS Lambda Image Processing](https://aws.amazon.com/blogs/compute/using-aws-lambda-for-image-processing/)
- [CloudFront CDN Optimization](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/)
- [PostgreSQL Sharding Best Practices](https://wiki.postgresql.org/wiki/Sharding_Solutions)
- [Redis Cluster Setup Guide](https://redis.io/docs/management/scaling/)
- [FAISS Vector Similarity Search](https://github.com/facebookresearch/faiss)
