# System Design: Spotify (Music Streaming + Personalization)

## 1. Requirements Clarification

### Functional Requirements (FRs)
- Users can search, browse, and stream music tracks
- Users can create, view, and manage playlists
- Users can like/unlike songs and view their library
- Personalized recommendations based on listening history
- User authentication and profile management
- Offline download support for premium users
- Real-time skip/pause tracking for analytics

### Non-Functional Requirements (NFRs)
- **Availability**: 99.99% uptime (4 nines)
- **Latency**: P99 search response < 500ms, streaming start < 2s
- **Consistency**: Eventual consistency for recommendations, strong consistency for user auth
- **Throughput**: 500M DAU, 2M concurrent users peak, 50K RPS
- **Storage**: 100M tracks, 10B playlists, metadata + user data
- **Bandwidth**: Support 320kbps average bitrate with adaptive streaming

### Out of Scope
- Payment processing (assume third-party handled)
- Podcast/video content
- Social features (shares, follows, messaging)
- Artist analytics dashboard
- Copyright/licensing management

---

## 2. Back-of-the-Envelope Estimation

### Scale & Traffic
- **DAU**: 500M users
- **Monthly Active Users (MAU)**: 800M
- **Concurrent Users (Peak)**: 2M
- **Requests Per Second (RPS)**:
  - Stream requests: 20K RPS (avg 100ms session)
  - Search requests: 5K RPS
  - Metadata requests: 10K RPS
  - Recommendation requests: 5K RPS
  - **Total: ~50K RPS**

### Storage Estimation

| Component | Quantity | Size | Total |
|-----------|----------|------|-------|
| Track Metadata | 100M tracks | 10KB | 1TB |
| Track Audio (MP3 @ 320kbps) | 100M tracks | 30MB avg | 3PB |
| User Profiles | 800M users | 5KB | 4TB |
| Playlists | 10B playlists | 50KB avg | 500TB |
| User Play History | 500M DAU * 100 songs/day | 1KB/entry | 50TB |
| Recommendation Cache | 500M users | 500KB | 250TB |
| **Total Database** | — | — | **~4.5PB** |
| **Cache (Redis/Memcached)** | — | — | **200TB** |

### Bandwidth Estimation
- **Streaming bandwidth**:
  - 500M DAU * 1 hour avg listening * 320kbps = 200M Mbps = 25 Gbps
  - Peak (2M concurrent * 5 songs/hour = 10M streams) = 3 Gbps
- **Metadata requests**: 20K RPS * 100KB = 2 Gbps
- **Total egress**: ~30 Gbps sustained, ~50 Gbps peak

### Cache Sizing
- Hot metadata: 1M tracks * 10KB = 10GB
- User session data: 2M concurrent * 10KB = 20GB
- Recommendation results: 10M users * 500KB = 5TB
- **Total: 5-10TB hot cache, 200TB warm**

---

## 3. API Design

### REST Endpoints

#### Authentication
```
POST /api/v1/auth/login
- Request: { email, password }
- Response: { access_token, refresh_token, user_id, expires_in }

POST /api/v1/auth/logout
- Request: { access_token }
- Response: { success: true }

POST /api/v1/auth/refresh
- Request: { refresh_token }
- Response: { access_token, expires_in }
```

#### Track Search & Browse
```
GET /api/v1/search?q=artist_name&type=track,artist,playlist&limit=20&offset=0
- Response: {
    tracks: [{ id, title, artist, album, duration, plays }],
    artists: [...],
    playlists: [...],
    total_results: 10000
  }

GET /api/v1/tracks/:id
- Response: {
    id, title, artist, album, duration, release_date,
    genre, play_count, popularity_score, preview_url
  }

GET /api/v1/browse/category/:category_id?limit=50
- Response: {
    category: { id, name, image_url },
    playlists: [...]
  }
```

#### Streaming
```
GET /api/v1/tracks/:id/stream?bitrate=320&format=mp3
- Response: 302 redirect to CDN signed URL
- Headers: Content-Type: audio/mpeg, Content-Length, Cache-Control: max-age=86400

GET /api/v1/tracks/:id/stream/status
- Request: { user_id, track_id, progress_ms }
- Response: { success: true }
```

#### Playlists
```
POST /api/v1/playlists
- Request: { name, description, public: true }
- Response: { id, name, created_at, playlist_url }

GET /api/v1/playlists/:id
- Response: {
    id, name, owner_id, created_at, public,
    tracks: [{ id, title, artist, added_at }],
    total_tracks: 500
  }

POST /api/v1/playlists/:id/tracks
- Request: { track_id }
- Response: { success: true, playlist_id }

DELETE /api/v1/playlists/:id/tracks/:track_id
- Response: { success: true }
```

#### Library & Favorites
```
POST /api/v1/library/liked-tracks/:track_id
- Response: { liked: true }

DELETE /api/v1/library/liked-tracks/:track_id
- Response: { liked: false }

GET /api/v1/library/liked-tracks?limit=100&offset=0
- Response: { tracks: [...], total: 5000 }
```

#### Recommendations
```
GET /api/v1/recommendations?seed_artists=1,2,3&limit=20
- Response: { tracks: [...], next_token }

GET /api/v1/recommendations/personalized?limit=50
- Response: { playlists_for_you: [...], new_releases: [...] }
```

#### User Profile
```
GET /api/v1/users/:user_id
- Response: { id, name, email, image_url, created_at, premium: true }

PUT /api/v1/users/:user_id
- Request: { name, image_url }
- Response: { success: true }
```

---

## 4. Data Model / Schema Design

### Database Choice
- **Primary DB**: PostgreSQL (strong consistency for user data, ACID transactions)
- **Time-Series DB**: ClickHouse (play events, analytics)
- **Search**: Elasticsearch (track search, full-text indexing)
- **Cache**: Redis (session, recommendations, hot metadata)
- **Audio Storage**: S3/GCS (object storage for track files)

### Schema Design

#### Users Table
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  name VARCHAR(255),
  profile_image_url TEXT,
  is_premium BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  country_code VARCHAR(2),
  INDEX idx_email(email),
  INDEX idx_created_at(created_at)
);
```

#### Tracks Table
```sql
CREATE TABLE tracks (
  id UUID PRIMARY KEY,
  title VARCHAR(500) NOT NULL,
  artist_id UUID NOT NULL,
  album_id UUID,
  duration_ms INT NOT NULL,
  release_date DATE,
  genre VARCHAR(100),
  popularity_score INT DEFAULT 0,
  total_plays BIGINT DEFAULT 0,
  s3_url TEXT NOT NULL,
  preview_url TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (artist_id) REFERENCES artists(id),
  FOREIGN KEY (album_id) REFERENCES albums(id),
  INDEX idx_artist_id(artist_id),
  INDEX idx_popularity(popularity_score DESC),
  INDEX idx_genre(genre)
);
```

#### Artists Table
```sql
CREATE TABLE artists (
  id UUID PRIMARY KEY,
  name VARCHAR(500) NOT NULL,
  bio TEXT,
  image_url TEXT,
  follower_count BIGINT DEFAULT 0,
  verified BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(name),
  INDEX idx_follower_count(follower_count DESC)
);
```

#### Playlists Table
```sql
CREATE TABLE playlists (
  id UUID PRIMARY KEY,
  owner_id UUID NOT NULL,
  name VARCHAR(500) NOT NULL,
  description TEXT,
  is_public BOOLEAN DEFAULT TRUE,
  cover_image_url TEXT,
  total_tracks INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (owner_id) REFERENCES users(id),
  INDEX idx_owner_id(owner_id),
  INDEX idx_created_at(created_at)
);
```

#### Playlist_Tracks Table
```sql
CREATE TABLE playlist_tracks (
  id UUID PRIMARY KEY,
  playlist_id UUID NOT NULL,
  track_id UUID NOT NULL,
  added_at TIMESTAMP DEFAULT NOW(),
  position INT NOT NULL,
  FOREIGN KEY (playlist_id) REFERENCES playlists(id) ON DELETE CASCADE,
  FOREIGN KEY (track_id) REFERENCES tracks(id),
  UNIQUE(playlist_id, track_id),
  INDEX idx_playlist_id(playlist_id),
  INDEX idx_position(position)
);
```

#### User_Library_Liked_Tracks Table
```sql
CREATE TABLE user_library_liked_tracks (
  id UUID PRIMARY KEY,
  user_id UUID NOT NULL,
  track_id UUID NOT NULL,
  liked_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (track_id) REFERENCES tracks(id),
  UNIQUE(user_id, track_id),
  INDEX idx_user_id(user_id),
  INDEX idx_liked_at(liked_at DESC)
);
```

#### Play_History Table (Time-Series, ClickHouse)
```sql
CREATE TABLE play_history (
  user_id UUID,
  track_id UUID,
  timestamp DateTime,
  duration_ms UInt32,
  progress_ms UInt32,
  skipped Boolean,
  device_type String,
  country_code String
) ENGINE = MergeTree()
ORDER BY (user_id, timestamp)
PARTITION BY toYYYYMM(timestamp)
TTL timestamp + INTERVAL 2 YEAR
```

#### User_Recommendations Table
```sql
CREATE TABLE user_recommendations (
  id UUID PRIMARY KEY,
  user_id UUID NOT NULL,
  track_id UUID NOT NULL,
  score FLOAT NOT NULL,
  reason VARCHAR(100),
  generated_at TIMESTAMP DEFAULT NOW(),
  expires_at TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id),
  FOREIGN KEY (track_id) REFERENCES tracks(id),
  INDEX idx_user_expires(user_id, expires_at)
);
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────────────┐
│                           CLIENTS                               │
│                  (Web, iOS, Android, Desktop)                   │
└─────────────────────────┬───────────────────────────────────────┘
                          │ HTTPS
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                      CDN LAYER (CloudFlare)                      │
│          Static assets, track metadata, recommendations          │
└─────────────────────────┬───────────────────────────────────────┘
                          │
         ┌────────────────┼────────────────┐
         │                │                │
    ┌────▼────┐      ┌────▼────┐     ┌────▼────┐
    │  API    │      │  Stream │     │  Search │
    │ Gateway │      │ Gateway │     │ Gateway │
    └────┬────┘      └────┬────┘     └────┬────┘
         │                │                │
    ┌────▼─────────────────▼────────────────▼─────────────┐
    │              Load Balancer (HAProxy)                 │
    └────┬───────────────────────────────────────────────┬─┘
         │                                               │
    ┌────▼──────────────────┐            ┌──────────────▼──────┐
    │   API Servers         │            │  Stream Servers     │
    │  (NodeJS/Python)      │            │  (Go/Rust based)    │
    │  - Auth               │            │  - Stream delivery  │
    │  - Search             │            │  - Bitrate adapt    │
    │  - Playlists          │            │  - Buffering        │
    │  30-50 instances      │            │  30-40 instances    │
    └────┬──────────────────┘            └──────────┬──────────┘
         │                                          │
    ┌────┴───────────┬─────────────────────────────┴──────┐
    │                │                                    │
┌───▼────────┐  ┌───▼─────────┐  ┌──────────────────────▼──────┐
│  Cache     │  │  Database   │  │   Object Storage (S3)        │
│  (Redis)   │  │ (PostgreSQL)│  │                              │
│ - Sessions │  │ - Users     │  │  - Audio files (3PB)         │
│ - Metadata │  │ - Playlists │  │  - 30 regions globally       │
│ - Recs     │  │ - Tracks    │  │  - Multi-part upload         │
│ 5-10 nodes │  │ - Artists   │  │  - Replicated 3x            │
└────────────┘  └─────┬───────┘  └─────────────────────────────┘
                      │
              ┌───────┴──────────┐
              │                  │
          ┌───▼────────┐    ┌────▼──────────┐
          │ Time-Series│    │  Search       │
          │  (ClickHouse)   │  (Elasticsearch)
          │ - Play events  │  - Tracks      │
          │ - Analytics    │  - Artists     │
          └────────────┘    └────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│               Background Services & Analytics                    │
│  - Recommendation Engine (Spark/TensorFlow)                      │
│  - Playlist generation                                           │
│  - Analytics aggregation                                         │
│  - Notification service                                          │
└─────────────────────────────────────────────────────────────────┘
```

### Component Table

| Component | Technology | Purpose | Scale |
|-----------|-----------|---------|-------|
| API Gateway | Kong/AWS API Gateway | Request routing, auth, rate limiting | 50K RPS |
| Web/App Servers | Node.js + Express | Business logic, auth, metadata | 50-100 instances |
| Stream Servers | Go + custom protocol | Audio delivery with adaptive bitrate | 30-40 instances |
| Cache | Redis Cluster | Session, metadata, recommendations | 10 nodes, 500GB |
| Primary DB | PostgreSQL | User data, playlists, tracks (strong consistency) | 5-node replication |
| Time-Series DB | ClickHouse | Play events, analytics, recommendations | 3-node cluster |
| Search | Elasticsearch | Full-text search tracks/artists | 5-node cluster |
| Object Storage | S3 (multi-region) | Track audio files with geo-replication | 3x replication |
| CDN | CloudFlare + custom | Static assets, metadata caching | Global 200+ POPs |
| Message Queue | Kafka | Event streaming for analytics | 3-node cluster |
| Recommendation Engine | Spark + TensorFlow | Collaborative filtering, content-based | Batch: 8h window |
| Notification | FCM/APNs | Push notifications for new releases | Event-driven |

### Core Workflow with Sequence Diagram

```mermaid
sequenceDiagram
    participant User as User
    participant Web as Web Client
    participant Gateway as API Gateway
    participant Auth as Auth Service
    participant Cache as Cache (Redis)
    participant DB as Database
    participant Search as Elasticsearch
    participant Stream as Stream Server
    participant CDN as CDN/S3

    User->>Web: Opens Spotify App
    Web->>Gateway: POST /auth/login
    Gateway->>Auth: Verify credentials
    Auth->>DB: Query user password hash
    DB-->>Auth: User record
    Auth-->>Gateway: access_token, refresh_token
    Gateway-->>Web: { access_token }

    Web->>Cache: SETEX session:{token} {user_id}

    User->>Web: Search "Taylor Swift"
    Web->>Gateway: GET /search?q=Taylor Swift
    Gateway->>Cache: GET search:taylor_swift
    alt Cache Hit
        Cache-->>Gateway: Search results
    else Cache Miss
        Gateway->>Search: Query tracks + artists
        Search-->>Gateway: Results (Elasticsearch)
        Gateway->>Cache: SETEX search:taylor_swift {results}
    end
    Gateway-->>Web: { tracks: [...], artists: [...] }

    User->>Web: Click play on "Blank Space"
    Web->>Gateway: GET /tracks/{track_id}/stream?bitrate=320
    Gateway->>Auth: Verify user can stream (check premium)
    Auth->>Cache: GET user:{user_id}:premium
    Cache-->>Auth: premium=true
    Auth-->>Gateway: ✓ Authorized

    Gateway->>Stream: Get stream session
    Stream->>CDN: Generate signed S3 URL
    CDN-->>Stream: https://s3-cf.spotify.net/track.mp3?sig=...
    Stream-->>Gateway: 302 redirect
    Gateway-->>Web: { stream_url, bitrate, duration }

    Web->>CDN: GET track.mp3 (HTTP range request)
    CDN->>S3: Fetch from object storage
    S3-->>CDN: Audio stream (chunks)
    CDN-->>Web: Audio data (adaptive bitrate)

    Web->>Gateway: POST /tracks/{id}/stream/status (every 30s)
    Gateway->>DB: INSERT INTO play_history
    DB-->>Gateway: ✓

    par Background Processing
        DB->>Message_Queue: emit_play_event
        Message_Queue->>Analytics: Aggregate play data
        Message_Queue->>RecEngine: Update user listening profile
        RecEngine->>DB: Generate recommendations
    end

    User->>Web: Click next song
    Web->>Gateway: POST /playlists/{id}/current_track
    Gateway->>DB: Log skip event
    DB-->>Gateway: ✓
```

### Core Workflow - Step by Step

1. **User Authentication**
   - Client sends credentials to API Gateway
   - Gateway routes to Auth service
   - Auth service verifies password against PostgreSQL
   - Returns JWT access token + refresh token
   - Client caches tokens locally; access_token stored in Redis for quick validation

2. **Search Flow**
   - User enters search query
   - API Gateway checks Redis cache for recent searches
   - If cache miss, queries Elasticsearch with full-text indexing
   - Results paginated (limit 50, offset 0)
   - Cache results for 1 hour (TTL)
   - Return top tracks, artists, playlists with metadata

3. **Stream Initiation**
   - User clicks play on track
   - Client requests stream URL from API Gateway
   - Gateway verifies user authorization (premium check via Cache)
   - Stream Server generates signed S3 URL with 1-hour expiry
   - Returns 302 redirect to CDN/S3
   - Client starts playback with adaptive bitrate

4. **Playback & Analytics**
   - Client periodically sends progress updates (every 30s)
   - Gateway inserts into ClickHouse time-series DB
   - If skip detected, mark event as "skipped"
   - Kafka publishes play event for async processing
   - Analytics service aggregates for trending
   - Recommendation engine updates user profile

5. **Recommendations Generation**
   - Batch job runs every 8 hours
   - Spark processes all play history from past 90 days
   - Collaborative filtering: user similarities based on listening
   - Content-based: track similarity via audio features
   - Combines scores, caches top-100 recs per user in Redis
   - Serves personalized "Daily Mix", "Release Radar" playlists

6. **Playlist Management**
   - User creates playlist (metadata in PostgreSQL)
   - User adds tracks (inserts into playlist_tracks with position)
   - Cache invalidated for user's playlists
   - On playlist view, fetch from cache or DB with pagination

---

## 6. Deep Dive

### 6.1 Search System (Elasticsearch)

#### Problem
- Full-text search across 100M tracks, 50M artists
- Must handle typos, synonyms, partial matches
- Sub-second latency required

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **PostgreSQL Full-Text** | Simple, ACID, single DB | Slow (10+ sec for 100M rows), poor relevance |
| **Elasticsearch** (chosen) | Sub-100ms, excellent relevance tuning, scaling | Extra infrastructure, eventual consistency |
| **Algolia/Meilisearch** | Managed, fast, good UX | Cost-prohibitive at scale, limited customization |

#### Implementation
```
Indexing:
- Index per type: tracks, artists, albums
- ~500M total documents (100M tracks + 50M artists + 350M album entries)
- 5-node cluster, 3 shards, 2 replicas
- Mapping: { title, artist_name, genre, release_year, popularity }

Query:
- Use "match" query with fuzziness=1 for typos
- Boost popularity field for ranking
- Filter by genre/year before scoring
- Faceted search for refinement

Refresh rate: 30 seconds (near real-time)
```

#### Indexing Pipeline
```
Track Metadata → PostgreSQL → Logstash → Elasticsearch
              (source)       (pipeline)      (sink)
```

---

### 6.2 Streaming & Adaptive Bitrate

#### Problem
- Deliver audio to 2M concurrent users
- Network conditions vary (WiFi 50Mbps to 4G 2Mbps)
- Must minimize buffering while maintaining quality

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Fixed Bitrate (320kbps)** | Simple, high quality | Constant buffering on slow networks |
| **ABR (Adaptive Bitrate)** (chosen) | Works on any network, smooth UX | Complex, requires format variants |
| **Range Requests** | User controls quality | Manual selection bad UX |

#### Implementation
```
Audio Encoding:
- Original: FLAC (lossless)
- Output: MP3, AAC, OGG at 96/128/256/320 kbps
- Store all variants in S3 separately
- File sizes: 96kbps=3.6MB, 320kbps=12MB per 3-min song

Stream Server Algorithm:
1. Client measures bandwidth every 10 seconds
2. Estimates available bitrate (moving average)
3. Selects highest bitrate ≤ available BW
4. Requests next chunk at new bitrate
5. If rebuffering needed, step down 1 level

CDN Caching:
- Cache by content hash + bitrate
- Example: s3://spotify-cdn/track/{id}/{bitrate}/chunk-{n}
- TTL: 30 days (immutable content)
- Leverage CloudFlare for geographic distribution

Prefetching:
- As chunk N plays, buffer chunk N+2 at current bitrate
- If bitrate drops, re-request unplayed chunks

Quality Metrics (OpenTelemetry):
- Avg bitrate served
- Rebuffer ratio (10% max)
- Start delay (< 2s p99)
```

---

### 6.3 Recommendation Engine

#### Problem
- Generate personalized recommendations for 500M users
- Must handle cold-start (new users)
- Balance freshness (new tracks) with relevance

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Collaborative Filtering** (chosen + hybrid) | Works for any user, discovers new music | Cold-start, popularity bias |
| **Content-Based** (chosen + hybrid) | No cold-start, interpretable | Less discovery, requires audio features |
| **Popularity-Based** | Simple | Boring, non-personalized |
| **Real-time ML** | Fresh, responsive | High latency, complex infrastructure |

#### Implementation
```
Collaborative Filtering (User-User):
- Compute user similarity using cosine distance on play vector
- For user U, find K=50 nearest neighbors
- Score = sum(neighbor_ratings * similarity) / sum(similarities)
- Top-100 tracks from neighbors not yet heard by U

Content-Based (Item-Item):
- Audio feature extraction: spectral features, BPM, danceability
- Compute track similarity using embedding distance (approx NN)
- For each liked track, find similar tracks
- Weighted by recency of listen

Hybrid (Weighted Combination):
- 60% collaborative filtering (good coverage)
- 30% content-based (freshness, new tracks)
- 10% trending (global + category trending)

Batch Processing (Spark):
```
Spark Job (Daily @ 2 AM UTC):
  Input: play_history (last 90 days)
  1. Load 500M users
  2. For each user:
     - Compute 50 nearest neighbors (cosine similarity)
     - Score candidate tracks (100K pool)
     - Filter: not heard before, exclude own plays
     - Select top-100 tracks
  3. Cache in Redis with 24h TTL
  4. Output: user_recommendations table

Metrics:
- 8 hours total runtime (parallelized across 1000 cores)
- 5TB intermediate data
- Serves 99.5% users (0.5% fallback to trending)
```

#### Cold-Start Strategy
```
New User (< 10 plays):
- Use signup country/language for regional recommendations
- Fetch trending in their country (from cache)
- Show genre discovery playlists (curated)
- After 10 plays, enable collaborative filtering

New Track (< 100 plays):
- Manual curation by editors
- Show on "New Releases" for related artists' followers
- Boost based on artist popularity
```

---

## 7. Scalability & Performance

### API Layer Scaling
```
Current: 50K RPS
Strategy: Horizontal scaling via load balancing

API Servers (Node.js):
- Stateless design (no session storage locally)
- 3 layers: Web, API, Database
- Auto-scaling: >70% CPU → +5 instances; <30% → -5 instances
- Typical: 50-100 instances during peak

Database Scaling:
- Read replicas: 3 replicas for read-heavy operations
- Query optimization: proper indexes on user_id, track_id
- Connection pooling: PgBouncer (500 connections → 10K virtual)

Cache Scaling:
- Redis Cluster: 10 nodes, 16GB each = 160GB total
- Sharding by user_id (consistent hashing)
- Replication: 1 replica per shard (HA)
```

### Storage Scaling
```
Audio Files (3PB total):
- Sharding by track_id % 1000 → 1000 buckets
- Each bucket: S3 bucket (independent scaling)
- Geo-replication: US, EU, APAC regions (3x storage)
- Lifecycle: Hot (1yr) on S3, Archive to Glacier (7yr)

Database Partitioning:
- play_history: Partition by month (time-series)
- user_library_liked_tracks: Partition by user_id % 1024 (range)
- Enables dropping old partitions without full table scan
```

### Search Scaling
```
Elasticsearch Cluster:
- 5 nodes (data), 3 nodes (master), 2 nodes (ingest)
- 3 shards per index × 2 replicas = 6 total copies
- Shard routing: track_id % 3 → consistent placement
- Index rotation: weekly for retention (100 weeks of data)
- Heap size: 30GB per node (50% of RAM)
```

### Streaming Scaling
```
Stream Servers (Custom Go binary):
- Stateless: no session state kept
- HTTP/2 with push for chunk prefetching
- Connection pooling to S3: 1000 connections per server
- Load balancing: Client IP affinity (helps with caching)

Bitrate Adaptation:
- Measure RTT, packet loss → estimate BW
- Proactive: request next chunk before current finishes
- Fallback: If buffering, immediately drop 1 bitrate level
```

### Peak Load Handling
```
Peak: 2M concurrent users

Scenario: Friday evening US (8-10 PM)
- Estimated traffic: 1.2M users in US, 0.5M EU, 0.3M APAC
- 10 concurrent streams/user peak
- Total streams: 20M → bitrate varies 96-320 kbps avg 200kbps
- Bandwidth: 20M × 200kbps = 4 Tbps (unrealistic)

More realistic: 2M users * 1 active stream * 200kbps = 400 Gbps

CDN Strategy:
- CloudFlare: 200+ POPs globally
- Cache hit ratio: 80% (most tracks cached locally)
- Origin bandwidth reduced to 80 Gbps
- S3 can handle: scale in/out with CloudFront
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|-----------|
| **PostgreSQL node down** | Read latency +20%, no writes | Automatic failover to replica (10s), read-only cache |
| **Redis cluster partition** | Cache unavailable | Fallback to DB (slower), write-through cache |
| **Elasticsearch down** | Search broken (5K RPS) | Cache top searches (80% hit), fallback to DB full-text |
| **S3 unavailable** | Streaming fails (20K RPS) | CloudFront origin failover to backup region (1min RTO) |
| **API server crash** | Drops 1/50th traffic (1K RPS) | Health checks (10s detection), immediate re-route |
| **Network partition (30s)** | Clients timeout, connection drop | Client reconnect with exponential backoff |
| **Recommendation engine failure** | Recs unavailable for 8h | Fallback to cached recs from previous day |

### Durability Strategy

```
Write Safety:
- PostgreSQL: Synchronous replication (2 nodes must ack)
- Kafka: min.insync.replicas = 2
- S3: 3x replication across AZs

Data Consistency:
- Users, Playlists: Strong consistency (PostgreSQL)
- Play history: Eventual consistency (acceptable)
- Recommendations: Eventually consistent (daily batch)

Backups:
- PostgreSQL: Continuous WAL archival to S3
- RTO: 1 hour, RPO: 1 minute
- Weekly snapshots for point-in-time recovery
- Disaster recovery tested monthly
```

### Availability
```
Target: 99.99% (52 min/year downtime)

Architecture:
- Multi-region: US-East, US-West, EU, APAC
- Active-active for reads (geo-distributed)
- Active-primary for writes (US-East)
- Async replication to other regions (< 5s lag)

Failover:
- Health checks every 10 seconds
- Detected down → 10s recovery
- 3x redundancy per component
- No single point of failure
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Tool | Alert Threshold |
|--------|--------|------|-----------------|
| **API Latency (P99)** | < 500ms | Prometheus + Grafana | > 1000ms |
| **Stream Start Time** | < 2s | Custom telemetry | > 5s |
| **Stream Rebuffer Ratio** | < 5% | OpenTelemetry | > 10% |
| **Search Latency (P95)** | < 200ms | Elasticsearch metrics | > 500ms |
| **Cache Hit Ratio** | > 80% | Redis INFO | < 70% |
| **Database Query Latency (P99)** | < 100ms | PG slow query log | > 500ms |
| **Error Rate** | < 0.1% | Application logs | > 1% |
| **Availability** | > 99.99% | Uptime monitoring | < 99.95% |

### Logging & Tracing

```
Distributed Tracing:
- Jaeger/OpenTelemetry for request path tracking
- Trace ID: injected in every request
- Spans: API → Auth → Cache → DB → Response
- Sample rate: 0.1% (5K traces/sec at 50K RPS)

Logging:
- Structured JSON logs: { timestamp, level, service, trace_id, user_id, msg }
- Log levels: DEBUG (dev only), INFO (key events), WARN (degradation), ERROR (failures)
- Aggregation: ELK Stack (Elasticsearch → Logstash → Kibana)
- Retention: 7 days hot, 30 days archived

Metrics:
- Prometheus scrapes every 15s
- Custom instrumentation: business metrics (plays, likes, recommendations)
- Cardinality: keep < 10M unique label combinations
- Alerting: PagerDuty integration for critical issues
```

### Example Monitoring Dashboard

```
Real-time Spotify Metrics:

┌─ API Gateway ────────────────────┐
│ RPS: 48.2K   Error%: 0.08%       │
│ P50: 120ms   P99: 850ms          │
└──────────────────────────────────┘

┌─ Stream Servers ─────────────────┐
│ Active Streams: 1.82M            │
│ Avg Bitrate: 210 kbps            │
│ Rebuffer%: 3.2%   Churn: 0.5%   │
└──────────────────────────────────┘

┌─ Database ───────────────────────┐
│ QPS: 12K   Connections: 450/500  │
│ Replication Lag: 50ms            │
│ Cache Hit: 82%                   │
└──────────────────────────────────┘

┌─ Search ─────────────────────────┐
│ QPS: 4.8K   P99: 180ms           │
│ Index Size: 1.2TB                │
│ Indexing Lag: 28s                │
└──────────────────────────────────┘
```

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Choice | Rationale | Alternative |
|----------|--------|-----------|-------------|
| **Primary Database** | PostgreSQL | ACID, strong consistency for user data | MongoDB (weaker consistency) |
| **Search Engine** | Elasticsearch | Sub-100ms full-text, great relevance | Solr (older), Algolia (cost) |
| **Streaming Format** | MP3 + ABR | Universal support, good efficiency | Opus (better quality/size), HLS |
| **Caching Layer** | Redis | Sub-millisecond, in-memory, clustering | Memcached (no clustering), Hazelcast |
| **Time-Series DB** | ClickHouse | Compressed, efficient for analytics | InfluxDB (higher cost), Prometheus (limited retention) |
| **Recommendations** | Batch (8h) | Scalable to 500M users, cost-effective | Real-time (lower latency, higher cost) |
| **Replication** | Multi-region async | Cost-effective, acceptable 5s lag for recommendations | Sync replication (higher latency, higher cost) |
| **Audio Storage** | S3 + CloudFront | Geo-redundant, managed by AWS, low cost | Self-managed CDN (complexity, cost) |
| **Message Queue** | Kafka | Durability, replay capability, high throughput | RabbitMQ (simpler), Redis Streams (lower durability) |

---

## 11. Summary

Spotify's architecture combines stateless API services with intelligent caching and specialized backends for search and streaming. PostgreSQL handles transactional user/playlist data with multi-region replication for disaster recovery. Elasticsearch powers sub-100ms search across 100M+ tracks using full-text indexing and relevance tuning. Stream servers deliver adaptive bitrate audio via CDN, automatically adjusting quality to network conditions while maintaining <5% rebuffering. A daily batch recommendation engine combines collaborative filtering (60%), content-based scoring (30%), and trending (10%) to serve personalized playlists to 500M users. Multi-region active-active architecture with health-check-driven failover targets 99.99% availability, while comprehensive monitoring via OpenTelemetry and Prometheus enables rapid incident response.

---

## 12. References

- Spotify Engineering Blog: https://engineering.atspotify.com/
- "Spotify: Scaling Music Streaming" (YouTube presentation)
- "Apache Kafka at Spotify" - technical blog post
- "Designing Data-Intensive Applications" - Martin Kleppmann (Chapters 5-7 on replication, partitioning)
- "Building Large-Scale Distributed Systems at Spotify" - Blog
- CDN Architecture Papers: "The Netflix CDN", "Akamai Architecture"
- Recommendation Systems: "Collaborative Filtering" survey papers
- Time-Series Databases: ClickHouse documentation and case studies
