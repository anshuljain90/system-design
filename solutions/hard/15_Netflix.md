# System Design: Netflix (Video Streaming + Recommendation Engine)

## 1. Requirements Clarification

### Functional Requirements
- Users can browse and search for movies/TV shows
- Play video with adaptive bitrate streaming (480p, 720p, 1080p, 4K)
- Real-time personalized recommendations based on viewing history
- Support for multiple user profiles per account
- Ability to pause, resume, and continue watching
- Offline download capability for select content
- Parental controls with content ratings
- Bookmark/watchlist management
- View detailed metadata (cast, synopsis, ratings)

### Non-Functional Requirements
- **Scale**: 250M+ subscribers globally, 30M concurrent viewers during peak
- **Latency**: <500ms for page load, <2s to start video playback
- **Availability**: 99.99% uptime (four 9s)
- **Video Quality**: Support 480p to 4K with adaptive bitrate (ABS)
- **Recommendation Accuracy**: >85% CTR on recommendations
- **Geographic Distribution**: Global CDN coverage (190+ countries)
- **Security**: DRM (Digital Rights Management), HDCP compliance

### Out of Scope
- Payment and billing system
- Social features (sharing, comments)
- Live sports streaming
- Interactive narratives beyond basic branching

---

## 2. Back-of-the-Envelope Estimation

### Scale
- **DAU**: 100M daily active users
- **Peak Concurrent Viewers**: 30M simultaneous streams
- **Average Session Duration**: 2 hours
- **Requests Per Second (RPS)**:
  - Browse/Search API: ~1M RPS (100M DAU × 10 requests/session)
  - Video playback requests: ~30M RPS (concurrent streams)
  - Recommendation engine: ~2M RPS (fetch on app load)
  - Metadata queries: ~500K RPS

### Storage
- **Video Library**: 10,000 titles with 5 versions each (480p-4K) = 50,000 video files
- **Per Title Storage**: Average 2 hours × 5 Mbps (4K bitrate) = 4.5 GB
- **Total Video Storage**: 50,000 × 4.5 GB = 225 TB per data center (replicate across 3 = 675 TB)
- **User Data**: 250M users × 5 KB (profile, preferences, watch history) = 1.25 TB
- **Recommendation Cache**: 250M users × 100 recommendations × 20 bytes = 500 GB

### Bandwidth
- **Peak Streaming Bandwidth**: 30M concurrent × 5 Mbps average = 150 Tbps egress
- **Recommendation API**: 1M RPS × 10 KB response = 10 Tbps
- **Total Egress**: ~160+ Tbps at peak

### Cache
- **CDN Cache**: 225 TB (100% of video library in edge nodes)
- **Redis for Recommendations**: 500 GB (user profiles, personalized feeds)
- **Session Cache**: 50 GB (user state, playback positions)

---

## 3. API Design

### Video Playback
```
POST /api/v1/playback/start
Request:
{
  "title_id": "netflix:title:12345",
  "device_id": "device:uuid",
  "profile_id": "user:profile:5",
  "resume_from_seconds": 1234,
  "client_capabilities": {
    "max_resolution": "4K",
    "supports_hdr": true,
    "supported_codecs": ["h264", "vp9", "av1"]
  }
}

Response:
{
  "session_id": "session:uuid",
  "mpd_url": "https://cdn.netflix.com/manifests/video-12345.mpd",
  "encryption_key": "base64-encoded-key",
  "license_url": "https://widevine.netflix.com/license",
  "bitrate_ladder": [
    {"resolution": "480p", "bitrate": 2500},
    {"resolution": "720p", "bitrate": 5000},
    {"resolution": "1080p", "bitrate": 8000},
    {"resolution": "4K", "bitrate": 15000}
  ],
  "cdn_endpoints": [
    "cdn-region1.netflix.com",
    "cdn-region2.netflix.com"
  ]
}
```

### Recommendations
```
GET /api/v1/recommendations?profile_id=user:profile:5&context=homepage&count=20

Response:
{
  "recommendations": [
    {
      "title_id": "netflix:title:67890",
      "rank": 1,
      "score": 0.92,
      "reason": "Because you watched Breaking Bad",
      "metadata": {
        "title": "Better Call Saul",
        "rating": 8.9,
        "match_percentage": 92
      }
    }
  ],
  "personalization_model": "collaborative-filtering-v3"
}
```

### Metadata
```
GET /api/v1/titles/{title_id}

Response:
{
  "title_id": "netflix:title:12345",
  "title": "Breaking Bad",
  "type": "series",
  "description": "...",
  "rating": 9.5,
  "genres": ["crime", "drama"],
  "cast": ["Bryan Cranston", "Aaron Paul"],
  "available_regions": ["US", "CA", "UK", ...],
  "release_date": "2008-01-20",
  "seasons": 5,
  "total_episodes": 62,
  "content_rating": "TV-MA"
}
```

### Watchlist
```
POST /api/v1/watchlist
Request: {"title_id": "netflix:title:12345", "action": "add"}

DELETE /api/v1/watchlist/{title_id}

GET /api/v1/watchlist?profile_id=user:profile:5
Response: {"titles": [...], "count": 50}
```

---

## 4. Data Model / Schema Design

### Database Choice
- **Primary DB**: Multi-shard **DynamoDB** (or Cassandra) for user data (write-optimized, low-latency)
- **Metadata DB**: **PostgreSQL** with read replicas for title information (ACID, complex queries)
- **Graph DB**: **Neo4j** or **ArangoDB** for recommendation features (relationship traversal)
- **Time-Series DB**: **InfluxDB** for analytics and viewing patterns
- **Cache**: **Redis** for session state and recommendation cache

### Entity Schemas

**Users Table (DynamoDB)**
```
PK: user:id | SK: profile:id
Attributes:
- user_id (String, PK)
- profile_id (String, SK)
- profile_name (String)
- language (String, default: "en")
- subtitle_preference (Boolean)
- content_rating_restriction (String: TV-MA, PG-13, etc.)
- created_at (Timestamp)
- updated_at (Timestamp)
```

**Titles Table (PostgreSQL)**
```
CREATE TABLE titles (
  title_id UUID PRIMARY KEY,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  type ENUM('movie', 'series'),
  rating FLOAT,
  release_date DATE,
  content_rating VARCHAR(10),
  total_duration_seconds INT,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  available_regions TEXT[] -- ARRAY of region codes
);

CREATE INDEX idx_titles_type_rating ON titles(type, rating DESC);
CREATE INDEX idx_titles_available_regions ON titles USING GIN(available_regions);
```

**Episodes Table (PostgreSQL, for series)**
```
CREATE TABLE episodes (
  episode_id UUID PRIMARY KEY,
  title_id UUID REFERENCES titles(title_id),
  season_number INT,
  episode_number INT,
  episode_title VARCHAR(255),
  duration_seconds INT,
  release_date DATE,
  UNIQUE(title_id, season_number, episode_number)
);
```

**Watch History (DynamoDB, time-series optimized)**
```
PK: user:id#profile:id | SK: timestamp#title:id
Attributes:
- user_id (String, PK)
- profile_id (String)
- title_id (String, SK)
- timestamp (Timestamp, SK)
- seconds_watched (Int)
- total_duration (Int)
- device_id (String)
- completion_status (String: "watching", "completed", "abandoned")
- last_position_seconds (Int)
- watch_date (Date, GSI key for range queries)
```

**Watchlist (DynamoDB)**
```
PK: user:id#profile:id | SK: title:id
Attributes:
- user_id (String, PK)
- profile_id (String)
- title_id (String, SK)
- added_at (Timestamp)
- priority (Int, 1-100)
```

**User Embeddings (Vector DB like Pinecone/Weaviate)**
```
{
  "user_id": "user:uuid",
  "embedding": [0.234, -0.432, 0.876, ...],  // 512-dimensional
  "model_version": "v3",
  "last_updated": "2024-03-15T10:30:00Z",
  "metadata": {
    "genres_watched": ["drama", "crime"],
    "avg_rating_given": 8.2
  }
}
```

**Video Segments (for HLS/DASH manifest, stored in S3/Object Storage)**
```
{
  "title_id": "netflix:title:12345",
  "resolution": "1080p",
  "bitrate": 8000,
  "segment_id": 0,
  "duration_ms": 2000,
  "s3_path": "s3://netflix-video/12345/1080p/segment-0.m4s",
  "checksum": "sha256:abc123...",
  "encryption_key_id": "key:12345:version:1"
}
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────────────┐
│                         CDN Layer (Global)                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐            │
│  │ Edge USA     │  │ Edge EU      │  │ Edge APAC    │            │
│  │ 225 TB Cache │  │ 225 TB Cache │  │ 225 TB Cache │            │
│  └──────────────┘  └──────────────┘  └──────────────┘            │
└────────────────────────────┬──────────────────────────────────────┘
                             │
         ┌───────────────────┼───────────────────┐
         │                   │                   │
    ┌────▼─────┐    ┌────────▼────────┐  ┌──────▼──────┐
    │ API LB   │    │ Streaming LB     │  │ Ingest/     │
    │           │    │                 │  │ Encoding LB │
    └────┬─────┘    └────────┬────────┘  └──────┬──────┘
         │                   │                   │
    ┌────▼──────────────────────────────────────▼────┐
    │      Microservices (K8s Cluster)               │
    │                                                 │
    │ ┌─────────────┐  ┌────────────────┐           │
    │ │Recommendation│  │Video Playback  │           │
    │ │Service      │  │Service         │           │
    │ └─────────────┘  └────────────────┘           │
    │                                                 │
    │ ┌──────────────┐ ┌────────────────┐           │
    │ │Metadata      │ │Watch History   │           │
    │ │Service       │ │Service         │           │
    │ └──────────────┘ └────────────────┘           │
    │                                                 │
    │ ┌──────────────┐ ┌────────────────┐           │
    │ │Auth Service  │ │Search Service  │           │
    │ └──────────────┘ └────────────────┘           │
    │                                                 │
    │ ┌──────────────┐ ┌────────────────┐           │
    │ │Transcoding   │ │Encoding Job    │           │
    │ │Coordinator   │ │Manager         │           │
    │ └──────────────┘ └────────────────┘           │
    └────┬──────────────────────────────────────────┬─────┘
         │                                          │
    ┌────▼──────────────────────────────────────────▼────┐
    │         Data Layer                                  │
    │                                                     │
    │ ┌────────────────┐  ┌──────────────┐              │
    │ │DynamoDB        │  │PostgreSQL    │              │
    │ │(User Data,     │  │(Titles,      │              │
    │ │Watch History)  │  │Episodes)     │              │
    │ └────────────────┘  └──────────────┘              │
    │                                                     │
    │ ┌────────────────┐  ┌──────────────┐              │
    │ │Redis Cache     │  │Pinecone/     │              │
    │ │(Sessions,      │  │Vector DB     │              │
    │ │Recommendations)│  │(User Emb.)   │              │
    │ └────────────────┘  └──────────────┘              │
    │                                                     │
    │ ┌────────────────┐  ┌──────────────┐              │
    │ │S3/Object Store │  │InfluxDB      │              │
    │ │(Video Segments)│  │(Analytics)   │              │
    │ └────────────────┘  └──────────────┘              │
    └─────────────────────────────────────────────────────┘
         │                       │                  │
    ┌────▼──────┐          ┌─────▼──────┐    ┌─────▼─────┐
    │Kafka       │          │Message      │    │Spark      │
    │(Real-time  │          │Queue        │    │(Batch     │
    │Events)     │          │(Job Queue)  │    │Analytics) │
    └────────────┘          └─────────────┘    └───────────┘
```

### Component Table

| Component | Technology | Responsibility | Scaling |
|-----------|------------|-----------------|---------|
| **CDN** | OpenConnect (Netflix custom) / Cloudflare | Video segment delivery, regional cache | Global edge nodes (1000+) |
| **Load Balancer** | GSLB + Local LB (HAProxy/Envoy) | Traffic distribution, health check | ~200 RPS per instance |
| **API Servers** | Java/Go microservices (Docker/K8s) | API handling, business logic | Horizontal: 100,000 pods |
| **Recommendation Engine** | ML service (Python/TensorFlow) | Personalized recommendations | Batch + real-time hybrid |
| **Video Playback** | Streaming service (C++/Rust) | Manifest generation, DRM licensing | ~10K concurrent per instance |
| **Watch History** | DynamoDB | User viewing data, resumption | Partitioned by user_id |
| **Metadata DB** | PostgreSQL | Title info, cast, ratings | Read replicas (5-10 per region) |
| **Cache Layer** | Redis Cluster | Session state, hot recommendations | 100 GB+ per region |
| **Message Queue** | Apache Kafka | Event streaming (play/pause/resume) | 1M events/sec partition |
| **Transcoding** | Distributed encoder fleet | Convert content to multiple formats | Hundreds of worker nodes |
| **Object Storage** | AWS S3 / GCS | Video segments, backups | Multi-region replication |

### Core Workflow

#### User Opens Netflix → Starts Playback

```mermaid
sequenceDiagram
    participant Client as Client App
    participant LB as Load Balancer
    participant AuthSvc as Auth Service
    participant RecSvc as Recommendation Service
    participant MetaSvc as Metadata Service
    participant PlaybackSvc as Playback Service
    participant CDN as CDN
    participant Redis as Redis Cache
    participant DynamoDB as DynamoDB

    Client->>LB: GET /api/v1/home (auth_token, profile_id)
    LB->>AuthSvc: Verify token + profile
    AuthSvc->>DynamoDB: Check user permissions, subscription
    DynamoDB-->>AuthSvc: Active subscription
    AuthSvc-->>LB: Token valid

    LB->>RecSvc: GET /recommendations (profile_id, context=home)
    RecSvc->>Redis: Check cached recommendations
    Redis-->>RecSvc: Cache miss
    RecSvc->>RecSvc: Load user embedding from vector DB
    RecSvc->>MetaSvc: Get metadata for top candidates
    MetaSvc->>DynamoDB: Query popular titles in user region
    DynamoDB-->>MetaSvc: Return titles
    MetaSvc-->>RecSvc: Title metadata
    RecSvc->>RecSvc: Rank using collaborative filtering
    RecSvc->>Redis: Cache recommendations (TTL: 1 hour)
    RecSvc-->>LB: [Title1, Title2, Title3, ...] with scores

    LB-->>Client: Homepage with personalized recommendations

    Client->>PlaybackSvc: POST /playback/start (title_id, device_id)
    PlaybackSvc->>DynamoDB: Get watch history for resumption point
    DynamoDB-->>PlaybackSvc: last_position = 1234 sec
    PlaybackSvc->>PlaybackSvc: Determine adaptive bitrate ladder
    PlaybackSvc->>PlaybackSvc: Generate HLS/DASH manifest with DRM
    PlaybackSvc-->>Client: MPD URL, encryption key, CDN endpoints

    Client->>CDN: GET manifest (HLS/DASH)
    CDN->>CDN: Check local cache
    CDN->>S3: If miss, fetch segments from origin
    S3-->>CDN: Video segments
    CDN-->>Client: Stream segments at adaptive bitrate

    Client->>DynamoDB: POST /watch-history (title_id, position_sec)
    DynamoDB-->>Client: Position saved

    Client->>Kafka: Emit event (play_event: user, title, timestamp)
    Kafka-->>RecSvc: Consume for ML retraining
```

#### Step-by-Step Text Flow
1. **Client Authentication**: App sends auth token to Auth Service which validates against DynamoDB user records
2. **Homepage Load**: Recommendation Service fetches user embedding from vector DB and applies collaborative filtering + content-based filtering
3. **Metadata Enrichment**: Metadata Service joins with PostgreSQL title information and regional availability
4. **Cache Hit Optimization**: Recent recommendations cached in Redis for 1 hour to reduce latency
5. **Playback Initiation**: Client selects title → Playback Service queries watch history for resume point
6. **Manifest Generation**: Server generates HLS/DASH manifest with multiple bitrate options and DRM encryption
7. **Adaptive Streaming**: Client downloads segments from CDN, switching bitrates based on available bandwidth
8. **Progress Tracking**: Every 30 seconds, position pushed to DynamoDB; events emitted to Kafka for analytics
9. **Offline Sync**: Downloaded content synced to Kafka for billing + recommendation updates

---

## 6. Deep Dive: Critical Components

### Component 1: Adaptive Bitrate Streaming (ABR) Strategy

**Challenge**: Deliver optimal video quality given variable network conditions across 30M concurrent users

**Architecture**:
```
┌──────────────────────────────────────────────────────┐
│         Client (Smart ABR Algorithm)                  │
│  ┌────────────────────────────────────────────────┐  │
│  │ 1. Measure available bandwidth every 2 sec     │  │
│  │ 2. Monitor buffer level                        │  │
│  │ 3. Predict next 10 segments' bitrate           │  │
│  │ 4. Select optimal quality from ladder          │  │
│  │ 5. Adjust based on CPU/thermal conditions      │  │
│  └────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
         │ (Segment requests with DASH/HLS)
         ▼
┌──────────────────────────────────────────────────────┐
│              CDN Edge Node                            │
│  ┌────────────────────────────────────────────────┐  │
│  │ • Cache hot segments (4K, 1080p, 720p)         │  │
│  │ • Serve segments from local cache (1-5ms)      │  │
│  │ • Fall back to origin on cache miss            │  │
│  │ • Transcode on-the-fly for rare bitrates       │  │
│  └────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

**Bitrate Ladder Design** (Netflix standard):
| Resolution | Codec | Bitrate | Use Case |
|-----------|-------|---------|----------|
| 360p | VP9 | 800 Kbps | Mobile 3G |
| 480p | H.264 | 2.5 Mbps | Mobile 4G |
| 720p | VP9 | 5 Mbps | Tablet, HD |
| 1080p | H.264 | 8 Mbps | Desktop, Full HD |
| 1080p | VP9 | 6 Mbps | Desktop (better compression) |
| 4K | VP9 | 15 Mbps | Premium, stable WiFi |
| 4K | AV1 | 8 Mbps | Premium (next-gen codec) |

**Manifest Generation** (DASH/HLS):
```xml
<!-- DASH Manifest Example -->
<MPD>
  <Period>
    <AdaptationSet id="1" mimeType="video/mp4">
      <Representation id="480p" bandwidth="2500000" width="854" height="480">
        <BaseURL>segment-480p-init.mp4</BaseURL>
        <SegmentList>
          <SegmentURL media="segment-480p-1.m4s" />
          <SegmentURL media="segment-480p-2.m4s" />
        </SegmentList>
      </Representation>
      <Representation id="1080p" bandwidth="8000000" width="1920" height="1080">
        ...
      </Representation>
    </AdaptationSet>
    <AdaptationSet id="2" mimeType="audio/mp4">
      <Representation id="audio-aac" bandwidth="128000">
        ...
      </Representation>
    </AdaptationSet>
  </Period>
</MPD>
```

**Trade-offs**:
| Approach | Pros | Cons |
|----------|------|------|
| **Client-side ABR** | Adaptive to real conditions, smooth switches | Complex algorithm, device CPU overhead |
| **Server-side ABR** | Centralized control, consistent policy | High latency decision-making, doesn't see client state |
| **Hybrid (Netflix)** | Best of both: client optimizes, server hints | Higher engineering complexity |
| **Predictive ML** | Learn user network patterns | Requires historical data collection |

**Recommendation**: Netflix uses **hybrid ABR** with client-side optimization guided by server hints (bandwidth predictions from server ML models).

---

### Component 2: Recommendation Engine (Collaborative Filtering + Content-Based)

**Challenge**: Generate 100 personalized recommendations per user, serving 1M requests/sec with <100ms latency

**Two-Tier Recommendation System**:

```
┌──────────────────────────────────────────────────────┐
│         Tier 1: Batch Recommendations (Offline)      │
│  ┌────────────────────────────────────────────────┐  │
│  │ • Run nightly on Spark cluster                 │  │
│  │ • Compute for all 250M users (~6 hours)       │  │
│  │ • Generate top 1000 candidates per user       │  │
│  │ • Store in Redis and DynamoDB                 │  │
│  │ • Cost: $50K/month compute                    │  │
│  └────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────┐
│      Tier 2: Real-Time Ranking (Online)              │
│  ┌────────────────────────────────────────────────┐  │
│  │ • Fetch 1000 candidates from cache            │  │
│  │ • Re-rank based on:                           │  │
│  │   - Latest viewing history (last 7 days)      │  │
│  │   - Current context (time of day, device)     │  │
│  │   - Trending titles (refresh every 10 min)    │  │
│  │ • Return top 20-50 within 50ms                │  │
│  │ • Run 2M times/day on recommendation service  │  │
│  └────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
```

**Algorithms Used**:

1. **Collaborative Filtering** (User-User + User-Item)
   - User-User: Find similar viewers, recommend what they watched
   - User-Item: Matrix factorization (ALS, SGD) to learn latent factors
   - Input: 250M × 10K sparse watch matrix
   - Output: 512-dimensional user/title embeddings in vector DB

2. **Content-Based Filtering**
   - Map titles to embeddings using metadata: genre, cast, director, plot keywords
   - Recommend titles similar to ones user rated highly
   - Cold-start solution for new users/titles

3. **Contextual Bandits** (Real-time exploration)
   - Balance exploitation (show high-confidence recs) vs exploration (test new content)
   - Thompson sampling to avoid local optima
   - A/B test different ranking strategies continuously

**Feature Engineering**:
```python
# Example user feature vector
user_features = {
    'avg_rating_given': 7.8,                    # What ratings user gives
    'genre_affinity': {
        'drama': 0.92,
        'crime': 0.87,
        'sci-fi': 0.34
    },
    'recency_decay': 0.85,                      # Weight recent vs old watches
    'completion_rate': 0.78,                    # % of titles completed
    'watch_time_per_day': 120,                  # In minutes
    'time_since_last_watch': 3600,              # Seconds (recomm after gaps)
    'device_preference': {
        'mobile': 0.4,
        'tablet': 0.3,
        'tv': 0.3
    },
    'language_preference': 'en',
    'subtitle_user': True,
    'premium_tier': True,                       # Subscription level
    'in_trial': False
}
```

**Bias Handling**:
- **Popular bias**: New/unknown titles under-recommended. Use Thompson sampling to explore.
- **Recency bias**: Older classics deprioritized. Use temporal weighting in features.
- **Long-tail problem**: 80% recommendations come from top 20% of content. Inject long-tail recs.

**Metrics & Feedback Loop**:
```
Day 1: Show recommendation → User action (click/watch/skip/add-to-list)
       ↓
Kafka Stream: Event logged with impression_id
       ↓
Day 2-7: Aggregate feedback (CTR, watch completion, rating, skip rate)
       ↓
Weekly: Retrain models with reinforcement learning signal
       ↓
Next batch run: Improved recommendations
```

**Trade-offs**:
| Strategy | Pros | Cons |
|----------|------|------|
| **Pure Collaborative** | Works for active users, captures complex patterns | Cold-start for new users/content, sparsity |
| **Pure Content-Based** | Handles new content, transparent | Similar recommendations, less serendipity |
| **Hybrid (Netflix approach)** | Handles cold-start, diversity | Complex, requires constant tuning |
| **Real-time MLP ranking** | Fresh context incorporated | High latency, compute cost |
| **Contextual bandits** | Exploration-exploitation balance | Slow convergence, needs A/B test infrastructure |

**Recommendation**: Netflix uses **ensemble** of collaborative filtering, content-based, and contextual bandits, with careful diversity weighting and long-tail injection.

---

### Component 3: Video Ingestion & Transcoding Pipeline

**Challenge**: Ingest 50+ new titles/week, transcode to 15+ formats/bitrates, with sub-hour turnaround

**Architecture**:
```
┌─────────────────────────────────────────────────────────┐
│              Content Partner Upload                      │
│           (Studio delivers master file, 2-50 GB)        │
└────────────┬────────────────────────────────────────────┘
             │
      ┌──────▼───────┐
      │  S3 Upload   │
      │  (Direct API)│
      └──────┬───────┘
             │
      ┌──────▼──────────────────────────────────┐
      │  Transcoding Job Coordinator (Python)    │
      │  ┌────────────────────────────────────┐  │
      │  │ 1. Analyze: duration, codecs, AR   │  │
      │  │ 2. Generate job specs for each     │  │
      │  │    resolution/bitrate/codec combo  │  │
      │  │ 3. Submit ~50 jobs to queue        │  │
      │  │ 4. Monitor progress, retry on fail │  │
      │  └────────────────────────────────────┘  │
      └──────┬──────────────────────────────────┘
             │
      ┌──────▼──────────────────────────────┐
      │  Transcoding Worker Fleet (100s)     │
      │  ┌────────────────────────────────┐  │
      │  │ Job: Transcode to 720p VP9     │  │
      │  │ ffmpeg -i input.mov \          │  │
      │  │   -vf scale=1280:720 \        │  │
      │  │   -c:v libvpx-vp9 \           │  │
      │  │   -b:v 5M \                    │  │
      │  │   -c:a aac output.mp4          │  │
      │  │ (Takes ~10 min for 2-hr video)│  │
      │  └────────────────────────────────┘  │
      └──────┬──────────────────────────────┘
             │ (50 parallel jobs per title)
      ┌──────▼──────────────────────────────┐
      │  Segment & Package (ffmpeg/MP4Box)   │
      │  • Split into 2-second segments     │  │
      │  • Generate HLS/DASH manifests      │  │
      │  • Add DRM encryption (Widevine)    │  │
      │  • Create thumbnail spritesheet     │  │
      └──────┬──────────────────────────────┘
             │
      ┌──────▼──────────────────────────────┐
      │  Push to S3 Multi-Region (3 regions) │
      │  • Primary: us-east-1                │  │
      │  • Secondary: eu-west-1              │  │
      │  • Tertiary: ap-southeast-1          │  │
      └──────┬──────────────────────────────┘
             │
      ┌──────▼──────────────────────────────┐
      │  Populate CDN Cache (OpenConnect)    │
      │  • Proactively push to edge nodes    │  │
      │  • Batch push (not per-segment)      │  │
      │  • Regional distribution at 9 AM UTC│  │
      └──────┬──────────────────────────────┘
             │
      ┌──────▼──────────────────────────────┐
      │  Update Metadata & Search Index      │
      │  • PostgreSQL: title, cast, rating   │  │
      │  • Elasticsearch: full-text search   │  │
      │  • Redis: cached metadata            │  │
      └──────┬──────────────────────────────┘
             │
      ┌──────▼──────────────────────────────┐
      │  Publish (Internal QA confirmed)     │
      │  • Available to all subscribed users │  │
      │  • Mark in recommendation system     │  │
      │  • Notify content team               │  │
      └──────────────────────────────────────┘
```

**Transcoding Job Specification** (per title):
```json
{
  "title_id": "netflix:title:12345",
  "source_s3_path": "s3://netflix-uploads/source/12345.mov",
  "jobs": [
    {
      "job_id": "job:12345:480p:h264",
      "output_resolution": "854x480",
      "codec": "h264",
      "bitrate": "2500k",
      "audio_bitrate": "128k",
      "priority": 1,
      "estimated_duration_sec": 300
    },
    {
      "job_id": "job:12345:1080p:vp9",
      "output_resolution": "1920x1080",
      "codec": "vp9",
      "bitrate": "8000k",
      "audio_bitrate": "192k",
      "priority": 2,
      "estimated_duration_sec": 600
    },
    ...
  ],
  "segmentation": {
    "segment_duration_sec": 2,
    "generate_manifests": ["hls", "dash"]
  },
  "drm": {
    "enable_drm": true,
    "drm_type": "widevine",
    "key_id": "key:12345:version:1"
  },
  "deadline": "2024-03-20T06:00:00Z"
}
```

**Resource Allocation**:
- Transcoding workers: ~1000 EC2 instances with GPU (c5.9xlarge + A100 GPU)
- Cost: ~$300K/month for 24/7 transcoding
- Queue depth: ~100 titles in progress (each with 50 parallel jobs)
- Total throughput: ~500 titles/day → handles 50 new titles/week easily

**Trade-offs**:
| Approach | Pros | Cons |
|----------|------|------|
| **On-demand transcoding** | No storage waste | High latency (2-4 hours), higher cost per GB |
| **Pre-computed all formats** | Fast playback, optimized bitrates | 3-4x storage cost, inflexible for new codecs |
| **Netflix hybrid** | 95% pre-computed + 5% on-demand for new devices | Complexity, storage overhead |
| **Server-side transcoding** | Adapt to device capabilities | Unacceptable latency (500ms+) |
| **GPU transcoding vs CPU** | 10x speedup, better quality | Higher cost, requires hardware investment |

**Recommendation**: Netflix uses **GPU-accelerated H.264/VP9 transcoding** with regional transcoding farms and caching of segment index for fast retrieval.

---

## 7. Scalability & Performance

### Scaling Per Layer

#### Compute Layer (Microservices)
- **Horizontal Scaling**: Auto-scale Kubernetes pods based on CPU/memory
  - Recommendation Service: 10K pods during peak, 2K during off-peak
  - Playback Service: 50K pods (handles ~10K concurrent per instance)
  - Metadata Service: 5K pods
- **Vertical Scaling**: Upgrade node types (c5.2xlarge → c6i.4xlarge) for CPU-bound services
- **Load Balancing**:
  - GSLB (GeoDNS) directs traffic to nearest region (3-5 regions globally)
  - Envoy/HAProxy for local load balancing across 100+ instances per service

#### Data Layer
**DynamoDB** (User Data, Watch History):
- Partition key: user_id (250M users spread across millions of partitions)
- Sort key: profile_id or timestamp (enables range queries)
- Provisioned capacity: 500K RPS (30M concurrent × 1% active write rate)
- DynamoDB Streams: Forward changes to Kafka for real-time analytics
- TTL: Watch history older than 90 days auto-purged

**PostgreSQL** (Metadata):
- Primary-replica setup: 1 primary (write) + 5-10 read replicas
- Connection pooling: PgBouncer (50K max connections)
- Sharding by title_id (horizontal): 100 shards for 10K titles
- Index strategy:
  ```sql
  CREATE INDEX idx_titles_type_rating ON titles(type, rating DESC);
  CREATE INDEX idx_titles_region ON titles USING GIN(available_regions);
  CREATE INDEX idx_episodes_title_season ON episodes(title_id, season_number);
  ```

**Redis Cache**:
- Cluster mode: 100+ nodes in each region
- Data replication: 3x (master + 2 replicas for high availability)
- Eviction policy: LRU with per-user quota
- Memory: ~500 GB per region for recommendations + sessions

**Vector DB** (User Embeddings):
- Pinecone or Weaviate for 512-dim user embeddings
- 250M vectors × 512 dim × 4 bytes = 512 GB
- Indexing: IVF (Inverted File) for ~1ms nearest-neighbor search
- Replicas: 3 for read availability

#### Storage Layer
**S3 Multi-Region**:
- 675 TB total video (225 TB × 3 regions)
- S3 Object Lock for compliance (videos immutable after 30 days)
- Cross-region replication: 15-minute RTO
- Request rate: 1M GET/sec → use S3 Transfer Acceleration

**CDN (OpenConnect)**:
- Edge cache size: 225 TB (100% of video library)
- Cache TTL: 30 days for popular, 7 days for long-tail
- Invalidation: Can push new versions in <2 minutes
- Bandwidth capacity: 160 Tbps aggregated

### Sharding Strategy

**DynamoDB** (User Data):
```
Partition Key: user_id
Sort Key: profile_id or timestamp

PK Distribution:
- user_1, user_2, ..., user_250M spread across DynamoDB partitions
- DynamoDB automatically rebalances hot partitions (users who watch 10 hours/day)
- Max throughput per partition: ~40K RPS
```

**PostgreSQL** (Titles, Episodes):
```
Manual sharding by title_id hash:
- Shard 1: title_hash_mod(title_id, 100) == 0-9
- Shard 2: title_hash_mod(title_id, 100) == 10-19
- ...
- Shard 100: title_hash_mod(title_id, 100) == 90-99

Connection String Router:
if hash(title_id) % 100 < 10:
    connect to pg-shard-1.netflix.com
else if hash(title_id) % 100 < 20:
    connect to pg-shard-2.netflix.com
```

### Performance Optimizations

1. **Client-Side Caching**:
   - Mobile app: Cache 10 latest titles' metadata locally
   - Reduce API calls by 30%

2. **Request Batching**:
   - Batch 5 metadata requests into 1 API call
   - Reduce RPS by 80%

3. **GraphQL Fragment Caching**:
   - Cache partial query responses (cast, rating, not availability)
   - Availability changes frequently, other fields rarely change

4. **Predictive Prefetching**:
   - Recommendation Service predicts which title user will click next
   - Prefetch metadata + first segment in background
   - Reduces perceived load time by 500ms

5. **Gzip Compression**:
   - Compress API responses (JSON) → 60% reduction
   - Manifest files (XML) → 70% reduction

6. **Database Query Optimization**:
   - Materialized views for trending titles (refresh every 10 min)
   - Pre-compute recommendation candidates in batch (avoid real-time ML)

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Mitigation

| Failure Scenario | Impact | Detection | Mitigation |
|------------------|--------|-----------|-----------|
| **CDN edge node fails** | Users in that region see buffering (1-5M users) | Health check fails, traffic rerouted | Auto-reroute to next-nearest edge within 10s |
| **DynamoDB partition hot** | Throttling for power users (1K users) | Monitoring CloudWatch latency p99 | DynamoDB auto-scaling, or shard split |
| **PostgreSQL replica lag** | Inconsistent metadata (milliseconds) | Monitor replication lag >1s | Read from primary on lag >5s, warn team |
| **Redis cache failure** | Recommendation latency spikes to 500ms | 5 nodes fail in cluster | Other replicas serve (3x replication) |
| **Video transcoding job fails** | Title delayed by 24 hours | Job timeout after 2 hours | Retry 3x with exponential backoff, alert team |
| **Kafka broker fails** | Loss of ~5 minutes of events | Broker down >30s | Rebalance to other brokers (3+ per cluster) |
| **Region entire datacenter outage** | 30M concurrent users lose service (1/6th of peak) | Regional health check fails | Failover to secondary region in <1 minute |
| **DRM license service down** | Playback fails for encrypted content | License server returns 503 | Fall back to unencrypted preview (30s sample) |
| **Search index corruption** | Search returns incorrect results | Consistency check fails | Rebuild from PostgreSQL in <1 hour |

### Durability & Availability

**Replication Strategy**:
- **DynamoDB**: Automatic 3x replication within region (AWS-managed)
- **PostgreSQL**: Synchronous replication to secondary (RPO = 0)
- **Redis**: Async replication across 3 nodes per region
- **Kafka**: Replication factor 3 across brokers (RPO = 0)
- **S3**: Cross-region replication (15-min RTO)

**Disaster Recovery**:
- **RTO** (Recovery Time Objective): <2 minutes for any single service failure
- **RPO** (Recovery Point Objective): <1 hour for data loss
- **Backup**: Daily snapshots of DynamoDB, PostgreSQL, Elasticsearch to S3
- **Failover**: Active-passive cross-region setup for critical services

**Circuit Breakers**:
```python
# Example: Recommendation Service → Vector DB circuit breaker
class CircuitBreaker:
    def __init__(self, failure_threshold=5, timeout=30):
        self.failure_count = 0
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.last_failure_time = None
        self.state = "CLOSED"  # CLOSED, OPEN, HALF_OPEN

    def call(self, func, *args, **kwargs):
        if self.state == "OPEN":
            if time.time() - self.last_failure_time > self.timeout:
                self.state = "HALF_OPEN"
            else:
                raise CircuitBreakerOpenException()

        try:
            result = func(*args, **kwargs)
            self.on_success()
            return result
        except Exception as e:
            self.on_failure()
            raise

    def on_success(self):
        self.failure_count = 0
        self.state = "CLOSED"

    def on_failure(self):
        self.failure_count += 1
        self.last_failure_time = time.time()
        if self.failure_count >= self.failure_threshold:
            self.state = "OPEN"

# Usage
cb = CircuitBreaker()
try:
    embeddings = cb.call(vector_db.search, user_id=user_id)
except CircuitBreakerOpenException:
    embeddings = fallback_get_popular_titles()  # Fallback to popular content
```

**Monitoring & Alerting**:
- Alert if error rate > 1% in any service
- Alert if p99 latency > 500ms
- Alert if cache hit ratio < 80%
- Alert if DynamoDB consumed capacity > 80% provisioned

---

## 9. Monitoring & Observability

### Key Metrics Table

| Metric | Target | Collection Method | Purpose |
|--------|--------|-------------------|---------|
| **Streaming** | | | |
| Video Start Time (VST) | <2s | Client SDK timestamp | UX critical |
| Plays per View | >85% | Kafka event count | Engagement |
| Bitrate Ladder Distribution | 30% 1080p+ | Video manifest logs | CDN optimization |
| Rebuffering Rate | <1% | Client event log | QoS indicator |
| Concurrent Streams per Region | Monitor | CloudWatch | Capacity planning |
| **Recommendation** | | | |
| CTR (Click-Through Rate) | >15% | Impression tracking | Relevance |
| Diversity (% long-tail) | >20% | Recommendation logs | Serendipity |
| Cold-start accuracy | >70% | A/B test new users | New user experience |
| Recommendation latency p99 | <100ms | Service logs | Performance |
| **Data** | | | |
| DynamoDB latency p99 | <50ms | CloudWatch | Database health |
| PostgreSQL replica lag | <1s | Replication monitoring | Consistency |
| Cache hit ratio | >85% | Redis stats | Cost efficiency |
| API error rate | <0.1% | Application logs | Reliability |
| **Infrastructure** | | | |
| Pod restart rate | <1/day | Kubernetes metrics | Stability |
| CPU utilization | 40-70% | Prometheus | Right-sizing |
| Network packet loss | <0.01% | ISP monitoring | Network health |
| Disk I/O latency | <10ms | Storage monitoring | Bottleneck detection |

### Logging & Tracing

**Structured Logging** (JSON format):
```json
{
  "timestamp": "2024-03-15T10:30:45.123Z",
  "level": "INFO",
  "service": "recommendation-service",
  "request_id": "req:uuid",
  "user_id": "user:12345",
  "profile_id": "profile:5",
  "message": "Recommendations fetched",
  "metrics": {
    "latency_ms": 87,
    "cache_hit": true,
    "recommendation_count": 20
  },
  "context": {
    "device_type": "mobile",
    "region": "us-west-2",
    "api_version": "v1"
  }
}
```

**Centralized Log Aggregation**:
- ELK Stack or Datadog for log ingestion
- 100M+ log entries/day from all services
- Retention: 30 days hot, 365 days archive to S3
- Query latency: <1s for time-range queries

**Distributed Tracing** (Jaeger/Zipkin):
```
Client Request (trace_id: abc123)
  ├─ API Gateway (span_id: 1)
  │   └─ Auth Service (span_id: 1.1) [50ms]
  ├─ Recommendation Service (span_id: 2) [87ms]
  │   ├─ Vector DB lookup (span_id: 2.1) [30ms]
  │   ├─ Metadata Service call (span_id: 2.2) [45ms]
  │   └─ Cache write (span_id: 2.3) [5ms]
  └─ Return response [total: 137ms]
```

Trace sampling: 0.1% of requests (10K/sec) to reduce overhead

**Alerting Rules**:
```yaml
groups:
  - name: video_streaming
    rules:
      - alert: HighRebufferingRate
        expr: rebuffering_rate > 0.02
        for: 5m
        annotations:
          summary: "Rebuffering rate {{ $value | humanizePercentage }} exceeds 2%"

      - alert: HighVideoStartTime
        expr: video_start_time_p99_ms > 3000
        for: 10m
        annotations:
          summary: "VST p99 is {{ $value }}ms, target <2000ms"

  - name: recommendation
    rules:
      - alert: LowCTR
        expr: recommendation_ctr < 0.10
        for: 1h
        annotations:
          summary: "Recommendation CTR dropped to {{ $value | humanizePercentage }}"
```

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Chosen | Alternatives | Reason |
|----------|--------|--------------|--------|
| **Video Streaming Protocol** | DASH + HLS | RTMP, HTTP Progressive | DASH/HLS adaptive, encrypted, broad device support |
| **DRM Technology** | Widevine | FairPlay, PlayReady | Widevine most platform-agnostic (Android, Web, TV) |
| **Recommendation Algo** | Collaborative + Content-Based | Pure Neural Network, Contextual Bandits | Hybrid handles cold-start, explainability, fast inference |
| **Cache Layer** | Redis Cluster | Memcached, In-Memory DB | Redis supports complex data types, Cluster mode for HA |
| **User Data DB** | DynamoDB | PostgreSQL, Cassandra | DynamoDB auto-scales writes (watch history 30M/sec peak) |
| **Metadata DB** | PostgreSQL | MongoDB, Elasticsearch | PostgreSQL strong ACID, good for relational data |
| **Search Index** | Elasticsearch | Solr, Native DB search | Elasticsearch fast full-text, faceted search, geo-queries |
| **Event Stream** | Kafka | RabbitMQ, AWS Kinesis | Kafka high throughput (1M msgs/sec), durability, replay |
| **Transcoding** | GPU-accelerated | CPU-only, Hardware (ASIC) | GPU 10x faster, cost-effective at scale (not ASIC ROI) |
| **CDN Strategy** | Custom OpenConnect + Partner CDNs | Third-party CDN only, Origin-served | OpenConnect owns cost + delivery, reduces ISP bandwidth |
| **Region Replication** | 3 regions active | Active-passive, Single region | 3-region active provides better disaster tolerance |
| **Monitoring** | Prometheus + Grafana + Datadog | CloudWatch only, ELK only | Multi-tool best coverage (metrics, logs, traces) |

### Trade-off Analysis Examples

#### Video Quality vs Latency
```
Higher Bitrate (4K 15Mbps)
  ✓ Better user experience
  ✗ Requires 15 Mbps stable network
  ✗ Longer buffering on poor network

Lower Bitrate (480p 2.5Mbps)
  ✓ Fast playback on slow networks
  ✗ Poor visual quality
  ✗ User dissatisfaction on HD screens

Netflix Solution: ADAPTIVE BITRATE STREAMING
  - Start low (480p), ramp up as buffer fills
  - Monitor bandwidth, switch dynamically
  - Balance quality and startup latency
```

#### Recommendation Freshness vs Latency
```
Real-time ML Ranking (Process request live)
  ✓ Incorporates latest viewing data
  ✗ 500ms+ latency per request
  ✗ High compute cost

Pre-computed Batch (Update nightly)
  ✓ <100ms latency (cache lookup)
  ✓ Low compute cost
  ✗ Stale for users with new watches

Netflix Solution: TWO-TIER HYBRID
  - Batch: Compute nightly, store 1000 candidates
  - Online: Re-rank top 100 based on last 7 days
  - Balance freshness (recent watches) + latency (cached)
```

#### Storage Cost vs Startup Latency
```
All Formats Pre-computed (100% bitrates, all codecs)
  ✓ Instant playback selection
  ✗ 3-4x storage cost ($300K/month extra)

On-demand Transcoding (Only as requested)
  ✓ Minimal storage cost
  ✗ 1-2 hour delay for new device/codec

Netflix Solution: 95% PRE-COMPUTED, 5% ON-DEMAND
  - Pre-compute all standard formats
  - On-demand transcode only experimental codecs (AV1)
  - Hybrid balances cost + UX
```

---

## 11. Summary

Netflix is a distributed video streaming platform serving 250M+ users globally. The architecture uses adaptive bitrate streaming (DASH/HLS) with a custom CDN (OpenConnect) to minimize ISP costs and ensure low-latency delivery. User data and watch history leverage DynamoDB for auto-scaling writes, while metadata is stored in PostgreSQL with read replicas. The recommendation engine uses a hybrid collaborative filtering + content-based approach with a two-tier system: batch computation nightly for 1000 candidates per user, and online re-ranking within 100ms based on fresh viewing data. Video transcoding is GPU-accelerated across distributed worker farms (1000s of instances) to support 50+ new titles/week in 15+ bitrates. Reliability is achieved through 3-region active-active deployment, circuit breakers for graceful degradation, and comprehensive monitoring (Prometheus + Datadog + Jaeger).

---

## 12. References

1. **Netflix Tech Blog**: [Chaos Engineering & Hystrix Circuit Breaker](https://netflix.github.io/hystrix/) — Real-world failure injection and fault tolerance
2. **Netflix Tech Blog**: [Adaptive Bitrate Streaming Performance](https://netflixtechblog.com/) — ABR algorithm tuning and optimization
3. **Paper**: [The Netflix Recommender System: Algorithms, Business Value, and Innovation](https://dl.acm.org/doi/10.1145/1639714.1639748) — Overview of recommendation architecture
4. **Netflix Open Connect**: [How Netflix Delivers Content to You](https://openconnect.netflix.com/) — Custom CDN infrastructure
5. **AWS Whitepaper**: [Netflix Cloud Architecture](https://aws.amazon.com/solutions/case-studies/netflix/) — AWS adoption patterns
6. **Video Codec Comparison**: [VP9 vs H.264 vs AV1 Efficiency](https://www.vcodex.com/av1-vp9-hevc-h264-comparison/) — Codec selection trade-offs
7. **DASH/HLS Standards**: [MPEG-DASH ISO 23009-1](https://www.iso.org/standard/79329.html) & [RFC 8216 (HLS)](https://tools.ietf.org/html/rfc8216) — Streaming protocol specs
8. **Distributed Systems**: [Designing Data-Intensive Applications](https://dataintensive.fund/) — Scalability patterns, consistent hashing, sharding
