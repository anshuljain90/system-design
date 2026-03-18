# System Design: YouTube (Video Upload, Processing, Streaming)

## 1. Requirements Clarification

### Functional Requirements (FRs)
1. Upload video files (multiple formats, up to 256GB per file)
2. Transcode videos to multiple resolutions (360p, 480p, 720p, 1080p, 4K)
3. Generate thumbnails and subtitles
4. Stream videos in real-time (adaptive bitrate streaming - DASH/HLS)
5. Play videos with playback controls (pause, seek, speed)
6. Manage video metadata (title, description, tags, visibility)
7. Support likes, comments, and subscriptions
8. Recommendation engine (up next, suggestions)
9. Video search with filters
10. Monetization (ads, analytics)

### Non-Functional Requirements (NFRs)
1. **Latency**: Video start < 2s, seek response < 500ms P99
2. **Availability**: 99.99% uptime
3. **Throughput**: 500 hours of video uploaded/minute, 2 billion watch hours/day
4. **Storage**: 800+ million videos, 1 EB total
5. **Bandwidth**: 2 Tbps global egress (peak)
6. **Scalability**: Globally distributed, multi-CDN
7. **Video Quality**: Support up to 8K with HDR
8. **Latency Encoding**: Some formats encoded in real-time (live)
9. **Cost**: Optimize transcoding and storage costs

### Out of Scope
- Live streaming (separate system)
- Advanced ML recommendations
- Payment processing
- Creator Studio features (advanced)
- Mobile app-specific features

---

## 2. Back-of-the-Envelope Estimation

### Scale Metrics
- **Videos Uploaded/Day**: 500 hours/min × 60 min × 24 hours = 720,000 hours/day
- **Total Videos**: 800 million
- **Watch Hours/Day**: 2 billion
- **Concurrent Viewers**: 2B hours / 24 hours = 83.3 million concurrent
- **Peak QPS**: 250,000 video plays/sec
- **Avg Video Length**: 8 minutes
- **Average Bitrate**: 2 Mbps (mix of all qualities)

### Storage Estimation

**Video Content**:
- 800M videos × average 300 MB per source video = 240 EB (source)
- Transcoded files (6 resolutions): 240 EB × 6 = 1.44 EB
- With replication (3x): 4.32 EB
- Practical: 1 EB (includes only essential versions)

**Metadata** (title, description, tags, etc.):
- 800M × 5 KB = 4 TB

**Thumbnails** (1 per video + 3 preview frames):
- 800M × 4 thumbnails × 500 KB = 1.6 TB

**Comments/Metadata** (likes, views, comments):
- Assume 10% of videos get comments: 80M × 100 KB = 8 TB

**Indexes** (for search and recommendations):
- Video metadata + full-text search: ~100 TB

**Total Storage**: ~1 EB (including replication)

### Bandwidth Estimation

**Egress (Streaming)**:
- 83.3M concurrent × 2 Mbps average = 166.6 Tbps
- **Reality**: CDN caching reduces to ~2 Tbps peak

**Ingest (Upload)**:
- 720k hours/day × 60 min × 60 sec / 1 hour = 720k hours = 25.9M seconds
- At 2 Mbps average encoding: 25.9M sec × 2 Mbps = 51.8 Tbps (unrealistic)
- **Practical**: Distributed uploader, ~1 Tbps peak ingest

**Transcoding I/O**:
- 720k hours/day input × 6 output formats = 4.32M hours of processing
- At 10x real-time speed: 4.32M / 10 = 432k hours of CPU-time
- Bandwidth: 720k × 2 Mbps = 1.44 Tbps (internal)

### Cache Requirements

**Video Segment Cache** (for CDN edge nodes):
- 100k concurrent viewers × 100 segments × 1 MB = 10 TB per edge
- 1000 edge nodes globally = 10 PB total

**Metadata Cache** (hot videos):
- 10M hot videos × 5 KB = 50 GB

**Search Index Cache** (popular searches):
- 10M unique searches × 100 KB results = 1 TB

**Total Cache**: ~50-100 GB primary cache + 10 PB CDN cache

---

## 3. API Design

### REST Endpoints

#### Video Upload APIs
```
POST /api/v1/upload/initiate
  Request: { filename, size_bytes, mime_type }
  Response: { upload_id, upload_url, chunk_size }

PUT /api/v1/upload/{upload_id}
  Request: { chunk_index, chunk_data (binary) }
  Response: { chunk_index, status: "received" }

POST /api/v1/upload/{upload_id}/complete
  Request: { chunks_completed: 10 }
  Response: { video_id, processing_status: "queued" }
```

#### Video Metadata APIs
```
POST /api/v1/videos
  Request: {
    title, description, tags, category,
    visibility: "public" | "private" | "unlisted",
    thumbnail_url, recording_date
  }
  Response: { video_id, created_at }

GET /api/v1/videos/{video_id}
  Response: {
    video_id, title, description, duration, view_count,
    upload_date, creator, comment_count, like_count
  }

PUT /api/v1/videos/{video_id}
  Request: { title, description, tags, thumbnail_url }
  Response: { video_id, updated_at }

DELETE /api/v1/videos/{video_id}
  Response: { video_id, deleted_at }
```

#### Video Streaming APIs
```
GET /api/v1/videos/{video_id}/manifest.mpd
  Response: DASH manifest (XML)
  Content: Available bitrates, segment URLs, duration

GET /api/v1/videos/{video_id}/stream/{segment_id}?bitrate={bitrate}
  Response: Video segment (MP4, H.264/VP9 encoded)
  Headers: Content-Length, Cache-Control: max-age=31536000

GET /api/v1/videos/{video_id}/progress
  Query: ?timestamp={seconds}
  Response: { current_time, buffered_time, available_bitrates }
```

#### Playback Analytics APIs
```
POST /api/v1/videos/{video_id}/watch
  Request: { user_id, current_time, duration, quality }
  Response: { watch_id, recorded_at }

POST /api/v1/videos/{video_id}/engagement
  Request: { action: "like" | "unlike", comment_id? }
  Response: { like_count, engagement_recorded }

GET /api/v1/videos/{video_id}/comments?limit=20&offset=0
  Response: {
    comments: [{
      comment_id, author, text, timestamp, reply_count, like_count
    }],
    total_count
  }
```

#### Recommendation APIs
```
GET /api/v1/recommendations?video_id={id}&limit=20
  Response: [{ video_id, title, thumbnail_url, view_count }]

GET /api/v1/feed?limit=20&offset=0
  Response: [{ video_id, title, creator, view_count, upload_date }]

GET /api/v1/search?q={query}&filters={category,duration}&limit=20
  Response: { results: [...], total_count }
```

#### Live Progress / Status
```
GET /api/v1/videos/{video_id}/processing-status
  Response: {
    video_id, overall_progress: 75,
    steps: {
      upload: { status: "completed" },
      transcode: { status: "in_progress", progress: 75 },
      thumbnail: { status: "completed" },
      indexing: { status: "queued" }
    }
  }
```

---

## 4. Data Model / Schema Design

### Database Choice Justification
- **Primary Store**: PostgreSQL for metadata, users, comments
- **Video Metadata Store**: Cassandra for scalable writes (views, engagement)
- **Cache**: Redis for hot videos, user sessions, view counters
- **Search Engine**: Elasticsearch for full-text video search
- **Time-Series DB**: TimescaleDB for view analytics
- **Object Storage**: S3/GCS for video files
- **CDN**: CloudFlare, Akamai for global distribution

### Schema Design

#### Users Table
```sql
CREATE TABLE users (
  user_id BIGINT PRIMARY KEY,
  username VARCHAR(100) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(256),
  profile_picture_url VARCHAR(512),
  bio TEXT,
  verified BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP,
  subscriber_count BIGINT DEFAULT 0,
  upload_count BIGINT DEFAULT 0
);

CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_created ON users(created_at DESC);
```

#### Videos Table
```sql
CREATE TABLE videos (
  video_id BIGINT PRIMARY KEY,
  creator_id BIGINT NOT NULL REFERENCES users(user_id),
  title VARCHAR(200) NOT NULL,
  description TEXT,
  duration_seconds INT,
  source_file_key VARCHAR(512), -- S3 key to original file
  status VARCHAR(50) DEFAULT 'processing', -- processing, published, deleted
  visibility VARCHAR(50) DEFAULT 'public', -- public, private, unlisted
  uploaded_at TIMESTAMP DEFAULT NOW(),
  published_at TIMESTAMP,
  updated_at TIMESTAMP,
  view_count BIGINT DEFAULT 0,
  like_count BIGINT DEFAULT 0,
  comment_count BIGINT DEFAULT 0,
  is_monetized BOOLEAN DEFAULT false,
  category VARCHAR(50),
  tags TEXT[],
  thumbnail_url VARCHAR(512),
  created_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (creator_id) REFERENCES users(user_id)
);

CREATE INDEX idx_videos_creator ON videos(creator_id, created_at DESC);
CREATE INDEX idx_videos_published ON videos(published_at DESC) WHERE status = 'published';
CREATE INDEX idx_videos_category ON videos(category);
```

#### Video Encoding Variants Table
```sql
CREATE TABLE video_variants (
  variant_id BIGINT PRIMARY KEY,
  video_id BIGINT NOT NULL REFERENCES videos(video_id),
  resolution VARCHAR(20), -- 360p, 480p, 720p, 1080p, 4k
  codec VARCHAR(20), -- h264, vp9, hevc
  bitrate_kbps INT,
  file_size_bytes BIGINT,
  s3_key VARCHAR(512),
  segment_duration_sec FLOAT,
  created_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (video_id) REFERENCES videos(video_id)
);

CREATE INDEX idx_variants_video ON video_variants(video_id);
```

#### Segments Table (for streaming)
```sql
CREATE TABLE video_segments (
  segment_id BIGINT PRIMARY KEY,
  variant_id BIGINT NOT NULL REFERENCES video_variants(variant_id),
  segment_number INT NOT NULL,
  start_time_sec FLOAT,
  duration_sec FLOAT,
  s3_key VARCHAR(512),
  file_size_bytes BIGINT,
  FOREIGN KEY (variant_id) REFERENCES video_variants(variant_id),
  UNIQUE(variant_id, segment_number)
);

CREATE INDEX idx_segments_variant ON video_segments(variant_id, segment_number);
```

#### Views Table (Cassandra - for high write throughput)
```
CREATE TABLE views (
  video_id BIGINT,
  user_id BIGINT,
  watched_at TIMESTAMP,
  watch_duration_sec INT,
  watch_quality VARCHAR(20),
  current_time_sec INT,
  device_type VARCHAR(50),
  PRIMARY KEY (video_id, watched_at)
) WITH CLUSTERING ORDER BY (watched_at DESC);

CREATE INDEX on views(user_id);
```

#### Comments Table
```sql
CREATE TABLE comments (
  comment_id BIGINT PRIMARY KEY,
  video_id BIGINT NOT NULL REFERENCES videos(video_id),
  author_id BIGINT NOT NULL REFERENCES users(user_id),
  parent_comment_id BIGINT, -- for nested replies
  text TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP,
  like_count BIGINT DEFAULT 0,
  is_pinned BOOLEAN DEFAULT false,
  FOREIGN KEY (video_id) REFERENCES videos(video_id),
  FOREIGN KEY (parent_comment_id) REFERENCES comments(comment_id)
);

CREATE INDEX idx_comments_video ON comments(video_id, created_at DESC);
```

#### Likes Table
```sql
CREATE TABLE likes (
  like_id BIGINT PRIMARY KEY,
  video_id BIGINT NOT NULL REFERENCES videos(video_id),
  user_id BIGINT NOT NULL REFERENCES users(user_id),
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(video_id, user_id)
);

CREATE INDEX idx_likes_video ON likes(video_id);
CREATE INDEX idx_likes_user ON likes(user_id);
```

#### Subscriptions Table
```sql
CREATE TABLE subscriptions (
  subscription_id BIGINT PRIMARY KEY,
  subscriber_id BIGINT NOT NULL REFERENCES users(user_id),
  creator_id BIGINT NOT NULL REFERENCES users(user_id),
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(subscriber_id, creator_id)
);

CREATE INDEX idx_subscriptions_subscriber ON subscriptions(subscriber_id);
CREATE INDEX idx_subscriptions_creator ON subscriptions(creator_id);
```

#### Encoding Jobs Table (for tracking processing)
```sql
CREATE TABLE encoding_jobs (
  job_id BIGINT PRIMARY KEY,
  video_id BIGINT NOT NULL REFERENCES videos(video_id),
  variant_id BIGINT REFERENCES video_variants(variant_id),
  status VARCHAR(50) DEFAULT 'queued', -- queued, processing, completed, failed
  progress INT DEFAULT 0, -- percentage
  worker_node_id VARCHAR(100),
  started_at TIMESTAMP,
  completed_at TIMESTAMP,
  error_message TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_jobs_video ON encoding_jobs(video_id);
CREATE INDEX idx_jobs_status ON encoding_jobs(status) WHERE status IN ('queued', 'processing');
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌────────────────────────────────────────────────────────────────┐
│                     CLIENT LAYER                               │
│  Web (React), Mobile (iOS/Android), Smart TV, Desktop App      │
└───────────────────────────┬──────────────────────────────────┘
                            │
            ┌───────────────┼───────────────┐
            │               │               │
            ▼               ▼               ▼
    ┌──────────────┐  ┌────────────┐  ┌──────────────┐
    │ Upload       │  │ Streaming  │  │  API Server  │
    │ Handler      │  │ CDN        │  │  (Metadata)  │
    └──────┬───────┘  └────┬───────┘  └──────┬───────┘
           │                │                 │
           └────────────────┼─────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
    ┌────────┐         ┌────────────┐      ┌────────────┐
    │ Upload │         │  Encoding  │      │  API       │
    │ Queue  │         │  Service   │      │  Services  │
    │(Kafka) │         │ (Workers)  │      │            │
    └────────┘         └────────────┘      └────────────┘
        │                   │                   │
        └───────────────────┼───────────────────┘
                            │
            ┌───────────────┼───────────────┐
            │               │               │
            ▼               ▼               ▼
        ┌────────┐    ┌──────────┐    ┌─────────┐
        │Database│    │ Cache    │    │ Search  │
        │Postgres│    │(Redis)   │    │(ES)     │
        └────────┘    └──────────┘    └─────────┘
            │
    ┌───────┴───────┐
    │               │
    ▼               ▼
┌───────┐      ┌─────────┐
│S3/GCS │      │Cassandra│
│(Video)│      │(Views)  │
└───────┘      └─────────┘
    │
    ▼
┌──────────────────────────────────┐
│ Global CDN                       │
│ (CloudFlare, Akamai, Limelight) │
│ 1000+ Edge Nodes                 │
└──────────────────────────────────┘
```

### Component Table

| Component | Technology | Purpose | Instances/Capacity |
|-----------|-----------|---------|-------------------|
| **Upload Handler** | Go, multipart | Accept video uploads | 50+ |
| **Encoding Service** | FFmpeg + custom | Transcode videos | 1000+ workers |
| **Streaming API** | Go, gRPC | Stream video segments | 200+ |
| **API Server** | Node.js/Go | Metadata CRUD | 100+ |
| **Database** | PostgreSQL | Metadata storage | Multi-AZ |
| **Cache** | Redis Cluster | Hot videos, sessions | 100+ nodes |
| **Views Store** | Cassandra | High-throughput writes | 30+ nodes |
| **Search** | Elasticsearch | Video search | 20-node cluster |
| **Object Storage** | S3/GCS | Video files | Multi-region |
| **Message Queue** | Kafka | Job scheduling | 10+ brokers |
| **CDN** | CloudFlare/Akamai | Global distribution | 1000+ edge nodes |

### Core Workflow & Sequence Diagram

**Workflow: User uploads and publishes a video**

```mermaid
sequenceDiagram
    participant User as Creator<br/>(User)
    participant UploadAPI as Upload<br/>API
    participant S3 as S3<br/>(Object Store)
    participant Queue as Kafka<br/>(Job Queue)
    participant EncoderPool as Encoder<br/>Pool
    participant DB as PostgreSQL
    participant Cache as Redis
    participant Search as Elasticsearch

    User->>UploadAPI: POST /upload/initiate<br/>(filename, size)
    activate UploadAPI
    UploadAPI-->>User: { upload_id, upload_url }
    deactivate UploadAPI

    User->>UploadAPI: PUT /upload/{id}<br/>(chunk 1-10 binary data)
    activate UploadAPI
    UploadAPI->>S3: PUT /uploads/upload_id/chunk_1
    activate S3
    S3-->>UploadAPI: OK
    deactivate S3
    UploadAPI-->>User: { chunk_1: received }
    deactivate UploadAPI

    User->>UploadAPI: POST /upload/{id}/complete
    activate UploadAPI

    UploadAPI->>S3: Combine chunks into single object<br/>PUT /videos/{video_id}/original.mp4
    activate S3
    S3-->>UploadAPI: OK
    deactivate S3

    UploadAPI->>DB: INSERT video<br/>(video_id, creator_id, title, status: processing)
    activate DB
    DB-->>UploadAPI: video_id
    deactivate DB

    UploadAPI->>Queue: PUSH encoding job<br/>{ video_id, resolutions: [360p, 480p, 720p, 1080p] }
    activate Queue
    Queue-->>UploadAPI: job_queued
    deactivate Queue

    UploadAPI-->>User: { video_id, status: processing }
    deactivate UploadAPI

    par Parallel encoding
        loop For each resolution (360p, 480p, 720p, 1080p)
            Queue->>EncoderPool: Consume job
            activate EncoderPool

            EncoderPool->>S3: GET /videos/{video_id}/original.mp4
            activate S3
            S3-->>EncoderPool: video stream
            deactivate S3

            EncoderPool->>EncoderPool: FFmpeg transcode<br/>(2 Mbps, resolution)
            EncoderPool->>S3: PUT /videos/{video_id}/{resolution}/{segment_0.m4s}
            activate S3
            S3-->>EncoderPool: OK (for each segment)
            deactivate S3

            EncoderPool->>DB: INSERT video_variants<br/>(variant_id, resolution, bitrate)
            activate DB
            DB-->>EncoderPool: variant_id
            deactivate DB

            EncoderPool->>DB: INSERT video_segments<br/>(variant_id, segment_number, s3_key)
            activate DB
            DB-->>EncoderPool: segment_ids
            deactivate DB

            deactivate EncoderPool
        end

        EncoderPool->>EncoderPool: Generate thumbnail
        EncoderPool->>S3: PUT /videos/{video_id}/thumbnail.jpg
        EncoderPool->>DB: UPDATE videos SET thumbnail_url = s3_url
    end

    par Async indexing
        Queue->>Search: Index video<br/>{ video_id, title, description, tags }
        activate Search
        Search-->>Queue: OK
        deactivate Search

        Queue->>Cache: SET video_metadata:{video_id}<br/>{ duration, view_count: 0 }
        activate Cache
        Cache-->>Queue: OK
        deactivate Cache
    end

    DB->>DB: UPDATE videos SET status = 'published'
```

**Step-by-Step Upload Workflow**:

1. **Initiate upload**: User calls `POST /upload/initiate` with filename, size
2. **Get upload credentials**: API returns presigned S3 URL for direct upload
3. **Upload chunks**: Client uploads video in 10MB chunks via `PUT /upload/{id}`
4. **Store chunks**: Upload API forwards chunks to S3 under `/uploads/{upload_id}/`
5. **Combine chunks**: After all chunks received, `POST /upload/complete` triggers chunk combining
6. **Create metadata**: Insert video record in PostgreSQL (status: "processing")
7. **Queue encoding jobs**: Push 4 encoding jobs (360p, 480p, 720p, 1080p) to Kafka queue
8. **Return to user**: Response includes video_id; user can add title/description while encoding happens
9. **Parallel encoding**: Encoder pool nodes consume jobs, transcode to each resolution
10. **Segment & store**: Each variant output as HLS segments (10s duration), stored in S3
11. **Update database**: Insert video_variants and video_segments records
12. **Publish video**: Once all encodings complete, mark status as "published"
13. **Index for search**: Elasticsearch consumes Kafka event, indexes video metadata
14. **Cache warm-up**: Redis caches hot videos and metadata

**Playback Workflow** (simplified):

1. User clicks play on video
2. Browser requests `/api/v1/videos/{video_id}/manifest.mpd` (DASH manifest)
3. API returns manifest with available bitrates and segment URLs
4. Browser requests first segment: `/api/v1/videos/{video_id}/stream/{segment_0}?bitrate=720p`
5. Request routes to nearest CDN edge (CloudFlare)
6. CDN checks cache; if miss, fetch from origin S3
7. Video segment delivered to client (< 2s start time target)
8. Browser adapts bitrate based on network conditions (DASH)
9. Playback progress sent to analytics (Cassandra)

---

## 6. Deep Dive: Critical Components

### A. Video Encoding at Scale

| Aspect | Challenge | Solution |
|--------|-----------|----------|
| **Throughput** | 720k hours/day to encode | 1000+ worker nodes, parallel encoding |
| **Cost** | CPU-intensive, expensive | Use spot instances (AWS Spot, GCP Preemptible) |
| **Latency** | User expects quick availability | Priority queue (popular creators first), multi-bitrate parallel |
| **Codec Selection** | Different devices support different codecs | H.264 primary (universal), VP9 secondary (Chrome), HEVC (newer) |
| **Quality/Bitrate** | Balance quality vs bandwidth | ABR (adaptive bitrate): 360p @ 500 kbps, 720p @ 2500 kbps, 1080p @ 5000 kbps |
| **Hardware** | GPU vs CPU encoding | GPU 10x faster (NVIDIA NVENC), cost: $500/month per GPU |
| **Retry Logic** | Encoding failure recovery | Retry failed jobs with exponential backoff, mark as failed after 3 attempts |

**Encoder Architecture**:
```
Kafka Topic: encode_jobs
├─ Job: { video_id, variants: [360p, 480p, 720p, 1080p] }
│
├─ Workers: 1000+ instances
│  ├─ ffmpeg (CPU-based)
│  ├─ NVIDIA NVENC (GPU-accelerated, 4 jobs/GPU)
│  └─ Intel QuickSync (built-in GPU)
│
├─ Output: S3 segments (10-second chunks)
│  ├─ 360p @ 500 kbps
│  ├─ 480p @ 1000 kbps
│  ├─ 720p @ 2500 kbps
│  └─ 1080p @ 5000 kbps
│
└─ Metadata: PostgreSQL (variants, segments)
```

**Bitrate Selection**:
```
Resolution | Bitrate | File Size | Use Case
360p       | 500     | 300 MB    | Mobile, low bandwidth
480p       | 1000    | 600 MB    | Tablet, moderate bandwidth
720p       | 2500    | 1.5 GB    | Desktop, good bandwidth
1080p      | 5000    | 3 GB      | Desktop, high bandwidth
4K         | 20000   | 12 GB     | Premium devices
```

### B. Video Delivery (Streaming) at Scale

| Aspect | Challenge | Solution |
|--------|-----------|----------|
| **Egress Bandwidth** | 2 Tbps peak, $0.085/GB = $170M/month | CDN caching (80%+ cache hit), multi-CDN for cost negotiation |
| **Latency** | P99 < 2s video start | CDN edge caching, segment pre-fetching, origin close to user |
| **Adaptive Bitrate** | Network conditions vary | DASH/HLS protocol, client measures throughput, switch bitrates |
| **Seek Performance** | < 500ms P99 when user seeks | Index stream in 10s chunks, direct seek (no re-encode) |
| **Concurrent Viewers** | 250k concurrent plays/sec | Stateless API servers, load balance across regions |
| **Cache Invalidation** | Update video (re-encode), invalidate old segments | TTL-based expiry, versioned segment URLs |

**CDN Architecture**:
```
Origin (S3)
  ├─ Region: us-east-1
  ├─ Segments: /videos/{video_id}/{variant}/{segment_num}.m4s
  └─ Manifest: /videos/{video_id}/manifest.mpd

CDN Edge Nodes (1000+)
  ├─ Region: us-east (50 nodes)
  ├─ Region: us-west (50 nodes)
  ├─ Region: eu-central (50 nodes)
  ├─ Region: apac (50 nodes)
  └─ Cache TTL: 30 days (video permanent, segments immutable)

Cache Hit Ratio: 85%+ (most popular videos cached)
  └─ Miss Rate: 15% (origin requests to S3)
     └─ Cost: 15% × 2 Tbps × $0.085/GB = $20M/month (vs $170M without CDN)
```

### C. Search & Recommendations

| Aspect | Challenge | Solution |
|--------|-----------|----------|
| **Index Size** | 800M videos, 10 TB index | Elasticsearch with multiple shards, tiered storage |
| **Query Latency** | < 500ms P99 for search | ES query optimization, filter before aggregating |
| **Typo Tolerance** | Fuzzy matching for misspellings | ES fuzzy matching, did-you-mean suggestions |
| **Trending** | Popular searches change (dynamic) | Time-series view data → trending calculation |
| **Recommendations** | Personalized up-next, subscriptions | Collaborative filtering (lightweight), cache hot users |
| **Spam/Policy** | Remove videos violating terms | Flag in index, soft-delete, search excludes |

**Recommendation Strategy**:
```
For video viewer:
1. Immediate: Videos from subscribed channels (Redis cache)
2. Trending: Popular videos in category (cached query results)
3. Related: Videos with similar tags/category (ES search)
4. Personalized: ML model (light collaborative filtering)
5. Fallback: Most viewed videos globally

Cache: { user_id: recommendations } in Redis (1-hour TTL)
```

---

## 7. Scalability & Performance

### Per-Layer Scaling

#### Upload Handler
- **Throughput**: 100 MB/s per instance
- **720k hours/day** at 2.5 Mbps = 180 Gbps ingest bandwidth
- **Instances needed**: 180 Gbps / 100 MB/s = 1800 instances
- **Reality**: Distributed global upload (each region 50+ instances)

#### Encoder Pool
- **Hardware**: GPU-accelerated (NVIDIA V100)
- **Throughput**: 4 concurrent encodes per GPU
- **720k hours/day** → Need to encode in < 24 hours
- **At 10x real-time speed**: 720k / 10 = 72k hours CPU-time
- **At 4 jobs/GPU**: 72k / 4 = 18k GPUs (cost: $900k/month on spot instances)
- **Practical**: 5k GPUs, prioritize popular creators

#### Streaming API
- **Throughput**: 50k manifest requests/sec per instance
- **250k peak requests/sec** → 5+ instances per region
- **Cache hit ratio**: 99%+ (Redis for hot videos)

#### Database (PostgreSQL)
- **Writes**: Video upload, likes, comments metadata
- **Read-heavy**: Video details, comments
- **Sharding**: By video_id (not typically needed at this scale for metadata)
- **Capacity**: 64 vCPU, 256 GB RAM
- **Replication**: 2 read replicas per region

#### Cache (Redis)
- **Cluster size**: 100+ nodes
- **Per-node memory**: 64 GB
- **Keyspace**:
  - Video metadata: 10M × 5 KB = 50 GB
  - User sessions: 10M × 1 KB = 10 GB
  - Recommendations cache: 5M × 5 KB = 25 GB
  - View counters: 100M × 100 bytes = 10 GB

#### Search (Elasticsearch)
- **Cluster**: 20-30 data nodes
- **Per node**: 16 vCPU, 64 GB RAM, 2 TB NVMe
- **Shards**: 100 (by video_id % 100)
- **Replicas**: 1 per shard
- **Index**: 10 TB (800M videos × 12 KB avg)

### Query Optimization

```sql
-- Get video metadata (cache 99% of time)
SELECT video_id, title, description, view_count, like_count
FROM videos WHERE video_id = $1;
-- Serve from Redis: video:{video_id}

-- Get comments for video
SELECT comment_id, author_id, text, like_count FROM comments
WHERE video_id = $1 ORDER BY created_at DESC LIMIT 20;
-- Index: idx_comments_video

-- Search videos
SELECT video_id, title, view_count FROM videos
WHERE to_tsvector('english', title || ' ' || description) @@ $1
ORDER BY view_count DESC LIMIT 20;
-- Serve from Elasticsearch (not PostgreSQL FTS)
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Failure | Impact | Detection | Recovery |
|---------|--------|-----------|----------|
| **S3 Region Down** | Cannot stream/upload videos | S3 API errors | Multi-region replication, failover to secondary region |
| **Encoder Failure** | Encoding job fails | Job status timeout | Retry with exponential backoff, reassign to different worker |
| **Database Down** | Cannot read video metadata | Connection pool exhausts | Read-only from replicas, failover primary (30s) |
| **CDN Down** | Video streaming unavailable | Request timeouts, edge offline | Traffic to next-best CDN, origin serves (slow) |
| **Cache Down** | Metadata cache miss, slow queries | Cache connection timeout | Query database (slower), rebuild cache |
| **Search Down** | Cannot search videos | Timeout on search queries | Fallback to category browse (limited) |
| **Encoding Queue Down** | No new videos encoded | Kafka broker offline | Replication factor 3, elect new leader (seconds) |

### Durability Guarantees

1. **Video File Durability**: S3 with 3-AZ replication (99.999999999% durability)
2. **Metadata Durability**: PostgreSQL with WAL, 2 replicas
3. **Backup Strategy**:
   - Daily snapshots of PostgreSQL
   - Cross-region backup copy
   - Tape archive for long-term retention

4. **Availability SLA**:
   - **Target**: 99.99% uptime
   - **Multi-region**: Primary (us-east), secondary (us-west), DR (eu)
   - **RTO**: < 5 minutes for most failures
   - **RPO**: < 1 minute

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Type | Target | Tool |
|--------|------|--------|------|
| **Video Start Latency** (P99) | Latency | < 2s | DataDog |
| **Seek Latency** (P99) | Latency | < 500ms | DataDog |
| **Encoding Time** | Latency | 2x real-time avg | CloudWatch |
| **Concurrent Viewers** | Gauge | 83M | Prometheus |
| **Video Upload RPS** | Throughput | 6,944 peak | DataDog |
| **Stream RPS** | Throughput | 250k peak | DataDog |
| **CDN Cache Hit Ratio** | % | > 80% | CDN metrics |
| **Database Query Latency** (P99) | Latency | < 50ms | RDS metrics |
| **Encoding Queue Depth** | Gauge | < 10k jobs | Kafka metrics |
| **Error Rate** | % | < 0.01% | DataDog |
| **Storage Used** | GB | 1 EB | Custom metrics |

### Logging & Tracing

**Structured Logs**:
```json
{
  "timestamp": "2026-03-17T14:23:45Z",
  "level": "INFO",
  "service": "streaming-api",
  "video_id": "vid_123",
  "user_id": "user_456",
  "action": "video_play",
  "device": "chrome_desktop",
  "latency_ms": 1200,
  "bitrate": "720p",
  "cdn_edge": "us-east-1a",
  "trace_id": "trace_abc"
}
```

**Distributed Tracing** (Jaeger):
- Trace from API → CDN → Origin
- Sample 1% in production, 100% for > 5s latency

**Alerts**:
- Video start latency P99 > 2s for 2 min
- CDN cache hit ratio < 80% for 10 min
- Encoding queue depth > 50k jobs
- Database replication lag > 1s
- Storage usage approaching 1 EB + 10%

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Alternative | Trade-off |
|----------|--------|-------------|-----------|
| **Codec** | H.264 primary, VP9 secondary | HEVC only, AV1 | H.264 universal; HEVC better compression, patent issues; AV1 new |
| **Streaming** | DASH/HLS | Proprietary (Smooth, HDS) | DASH/HLS standard; others legacy |
| **Encoding** | GPU-accelerated (NVIDIA) | CPU-only, custom hardware | GPU 10x faster; CPU cheaper; custom hardware long ROI |
| **Storage** | S3 (hot) + Glacier (archive) | GCS, Azure Blob | S3 dominant; GCS/Blob equivalent; cost/performance trade |
| **CDN** | Multi-CDN (CloudFlare + Akamai) | Single CDN, self-hosted | Multi-CDN resilient but complex; single CDN cheaper; self-hosted CapEx |
| **Caching** | Redis + CDN edge | Memcached, local cache | Redis persistent; Memcached simpler; local single-point |
| **Database** | PostgreSQL (metadata) + Cassandra (views) | MongoDB, DynamoDB | SQL for consistency; Mongo flexible; Cassandra scales writes |
| **Search** | Elasticsearch | PostgreSQL FTS, Solr | ES scales; Postgres simpler; Solr older |

---

## 11. Summary

YouTube's architecture separates three concerns: **upload** (distributed, multi-region), **encoding** (GPU-accelerated, 1000+ workers), and **streaming** (CDN-distributed, 1000+ edge nodes). **Upload** is handled via chunked multipart to S3 with sequential encoding jobs queued in Kafka. **Encoding** uses GPU pools (spot instances) to transcode to 4-6 bitrates (360p-1080p) in parallel, storing segments in S3. **Streaming** is delivered via global CDN with 80%+ cache hit ratio, DASH adaptive bitrate, and manifest routing. **Metadata** (videos, comments, likes) stored in PostgreSQL with Redis caching for hot reads. **Search** powered by Elasticsearch (800M videos, 10 TB index) with tiered storage (hot 1yr, warm 2yr, cold archive). **Analytics** tracks 2B watch hours/day via Cassandra (high-throughput writes). The system targets 2s video start latency (P99) and 99.99% uptime via multi-region failover and 3-way data replication.

---

## 12. References

- [FFmpeg Documentation](https://ffmpeg.org/documentation.html)
- [DASH (Dynamic Adaptive Streaming over HTTP)](https://en.wikipedia.org/wiki/Dynamic_Adaptive_Streaming_over_HTTP)
- [HLS (HTTP Live Streaming)](https://tools.ietf.org/html/draft-pantos-http-live-streaming)
- [NVIDIA NVENC](https://developer.nvidia.com/nvidia-video-codec-sdk)
- [AWS S3 Performance](https://docs.aws.amazon.com/AmazonS3/latest/userguide/)
- [Designing Data-Intensive Applications (DDIA)](https://dataintensive.net/) - Martin Kleppmann
- [YouTube Architecture Talk](https://www.youtube.com/watch?v=ZRxQwFvXHw8) - Google Search Talk
- [Cassandra for Time-Series Data](https://cassandra.apache.org/doc/latest/)
- [Elasticsearch for Large-Scale Search](https://www.elastic.co/guide/en/elasticsearch/guide/current/index.html)
- [CDN Performance Optimization](https://www.cloudflare.com/learning/cdn/) - CloudFlare Learning
