# System Design: Tinder / Dating App (Matching + Proximity)

## 1. Requirements Clarification

### Functional Requirements (FRs)
- Discover potential matches based on location and preferences
- Swipe right (like) and left (pass) on profiles
- Match system when two users swipe right on each other
- Messaging between matched users
- User profiles with photos, bio, age, location
- Filter by age, distance, interests, education
- Real-time location updates
- Undo/rewind recent swipes (premium feature)
- Report and block users

### Non-Functional Requirements (NFRs)
- **Availability**: 99.5% uptime
- **Latency**: <500ms p99 for discovering profiles, <100ms for swipes
- **Scale**: 100M users, 50M DAU, 10M new swipes/day, 1M new matches/day
- **Consistency**: Eventual consistency acceptable (5-10 sec)
- **Privacy**: User location never leaked, encryption for messages
- **Scalability**: Support peak surge (10x normal load during events)

### Out of Scope
- Payment processing and subscriptions
- Advanced ML-based matching algorithm
- Video calls and streaming
- Detailed behavioral analytics
- Complex privacy regulations (GDPR enforcement)

---

## 2. Back-of-the-Envelope Estimation

### Traffic Estimates
- **Daily Active Users (DAU)**: 50M
- **Total Users**: 100M
- **Daily Swipes**: 500M (50M DAU × 10 swipes/day)
- **Swipes/sec**: 5.8k RPS (500M ÷ 86,400s)
- **Profile Requests/sec**: 2k (users opening profiles)
- **Match Rate**: 2% (500M swipes × 2% = 10M matches/day = 116 matches/sec)
- **Messages/sec**: 20k (1M matches × 20 messages/day ÷ 86,400s)
- **Location Updates/sec**: 1k (logged-in users updating location)

### Storage Estimation
- **User Profiles**: 100M users × 10KB (bio, photos URLs, preferences) = 1 TB
- **Photos**: 100M users × 50 photos × 500KB = 5 PB (use CDN)
- **Swipe History**: 500M swipes/day × 365 × 2 years × 100 bytes = 36.5 TB
- **Matches**: 10M matches/day × 365 × 2 years × 200 bytes = 730 GB
- **Messages**: 20k msg/sec × 30 bytes × 365 × 2 years = 18 TB
- **Location Index**: 100M users × 16 bytes (lat, long) = 1.6 GB

### Bandwidth Estimation
- **Profile Fetch**: 2k RPS × 200KB (photos, details) = 400 Mbps
- **Swipe Submit**: 5.8k RPS × 1KB = 5.8 Mbps
- **Message Send/Receive**: 20k RPS × 10KB = 200 Mbps
- **Location Update**: 1k RPS × 1KB = 1 Mbps
- **Total**: 600 Mbps

### Cache Requirements
- **Hot Profiles** (Recently active users): 1M × 500KB = 500 GB
- **Match Cache** (User's matches): 50M × 50 matches × 100 bytes = 250 GB
- **Message Cache** (Recent convos): 1M × 100 messages × 100 bytes = 10 GB
- **Location Index** (Geo-spatial): 100M × 16 bytes = 1.6 GB

---

## 3. API Design

### Discovery & Swiping APIs

```
# Get Discovery Feed (Stack of Profiles)
GET /api/v1/discovery
Query Parameters:
  - latitude: 37.7749 (user's current location)
  - longitude: -122.4194
  - age_min: 25
  - age_max: 35
  - distance_miles: 30
  - interests: ["travel", "fitness"] (optional)
  - limit: 10 (profiles per request)

Response:
{
  "profiles": [
    {
      "user_id": "user_123",
      "name": "Alice",
      "age": 28,
      "photos": [
        "https://cdn.tinder.com/photos/user_123/photo_1.jpg",
        "https://cdn.tinder.com/photos/user_123/photo_2.jpg"
      ],
      "bio": "Adventure seeker, loves hiking and coffee",
      "distance_miles": 2.1,
      "interests": ["travel", "fitness", "art"],
      "education": "Stanford University",
      "job_title": "Software Engineer"
    },
    {
      "user_id": "user_456",
      "name": "Bob",
      "age": 30,
      "photos": [...],
      "bio": "Looking for someone fun",
      "distance_miles": 5.3
    }
  ]
}

# Submit Swipe
POST /api/v1/swipes

Request:
{
  "user_id": "user_123", -- current user
  "profile_id": "user_456", -- swiped user
  "swipe_direction": "right" | "left",
  "timestamp": 1710704400000
}

Response:
{
  "status": "ok",
  "swipe_id": "swipe_xyz",
  "is_match": false
}

# Alternative: Quick Batch Swipes
POST /api/v1/swipes/batch

Request:
{
  "swipes": [
    { "profile_id": "user_456", "swipe_direction": "right" },
    { "profile_id": "user_789", "swipe_direction": "left" },
    { "profile_id": "user_999", "swipe_direction": "right" }
  ]
}

Response:
{
  "results": [
    { "profile_id": "user_456", "is_match": false },
    { "profile_id": "user_789", "status": "ok" },
    { "profile_id": "user_999", "is_match": true, "match_id": "match_abc" }
  ]
}

# Get Matches
GET /api/v1/matches
Query: { limit: 20, cursor: "cursor_xyz" }

Response:
{
  "matches": [
    {
      "match_id": "match_abc",
      "user_id": "user_456",
      "username": "Alice",
      "avatar_url": "...",
      "matched_at": 1710704400000,
      "last_message_time": 1710704500000
    }
  ],
  "total_unread": 5
}

# Undo Last Swipe (Premium)
POST /api/v1/swipes/undo

Request: { }
Response: { "status": "ok", "swipe_reverted": true }
```

### Messaging APIs

```
# Get Chat Thread
GET /api/v1/matches/{match_id}/messages
Query: { limit: 50, cursor: "cursor_xyz" }

Response:
{
  "match_id": "match_abc",
  "other_user": {
    "user_id": "user_456",
    "username": "Alice"
  },
  "messages": [
    {
      "message_id": "msg_1",
      "from_user": "user_123",
      "content": "Hey! How's your day?",
      "sent_at": 1710704400000,
      "read": true,
      "read_at": 1710704410000
    }
  ]
}

# Send Message
POST /api/v1/matches/{match_id}/messages

Request:
{
  "content": "Let's grab coffee?",
  "timestamp": 1710704400000
}

Response:
{
  "message_id": "msg_2",
  "status": "sent",
  "sent_at": 1710704400000
}

# WebSocket for Real-Time Chat
WS /api/v1/messages/stream

Message Received:
{
  "type": "message",
  "match_id": "match_abc",
  "from_user": "user_456",
  "content": "That sounds great!",
  "timestamp": 1710704420000
}

Typing Indicator:
{
  "type": "typing",
  "match_id": "match_abc",
  "from_user": "user_456"
}
```

### Profile & Preference APIs

```
# Get User Profile
GET /api/v1/users/{user_id}

Response:
{
  "user_id": "user_123",
  "name": "Alice",
  "age": 28,
  "gender": "female",
  "location": {
    "latitude": 37.7749,
    "longitude": -122.4194,
    "city": "San Francisco",
    "updated_at": 1710704400000
  },
  "photos": [...],
  "bio": "Adventure seeker...",
  "interests": ["travel", "fitness"],
  "education": "Stanford",
  "job": "Software Engineer",
  "height_cm": 165,
  "religion": "Agnostic",
  "smoking": "never",
  "drinking": "social"
}

# Update Location
POST /api/v1/users/{user_id}/location

Request:
{
  "latitude": 37.7749,
  "longitude": -122.4194
}

Response: { "status": "ok", "location_updated": true }

# Update Preferences
PATCH /api/v1/users/{user_id}/preferences

Request:
{
  "age_min": 25,
  "age_max": 35,
  "distance_miles": 30,
  "seeking_gender": "male",
  "interests": ["travel", "fitness", "art"]
}

Response: { "status": "ok" }
```

---

## 4. Data Model / Schema Design

### Technology Choices
- **User Profiles**: PostgreSQL (strong consistency)
- **Swipes**: Cassandra (time-series, write-heavy)
- **Matches**: PostgreSQL + Redis cache
- **Messages**: Cassandra or DynamoDB (chat history)
- **Location Index**: Redis Geo-spatial data structure
- **Preferences**: PostgreSQL + Redis cache

### Core Schema

#### Users Table (PostgreSQL)
```sql
CREATE TABLE users (
  user_id BIGINT PRIMARY KEY,
  name VARCHAR(255),
  email VARCHAR(255) UNIQUE,
  phone VARCHAR(20),
  password_hash VARCHAR(255),
  gender VARCHAR(50),
  age INT,
  bio TEXT,
  interests TEXT[],
  education VARCHAR(255),
  job_title VARCHAR(255),
  photos TEXT[], -- array of photo URLs
  verification_status VARCHAR(50), -- verified, pending, rejected
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  deleted_at TIMESTAMP NULL,
  INDEX idx_age_gender (age, gender),
  INDEX idx_created_at (created_at)
);

-- User preferences
CREATE TABLE user_preferences (
  user_id BIGINT PRIMARY KEY,
  age_min INT,
  age_max INT,
  distance_miles INT,
  seeking_gender VARCHAR(50),
  interests TEXT[],
  updated_at TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(user_id)
);

-- User location (real-time, denormalized in Redis as well)
CREATE TABLE user_locations (
  user_id BIGINT PRIMARY KEY,
  latitude DECIMAL(10, 8),
  longitude DECIMAL(11, 8),
  city VARCHAR(100),
  updated_at TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(user_id),
  INDEX idx_updated_at (updated_at)
);
```

#### Swipes Table (Cassandra - Time-Series)
```
CREATE TABLE swipes (
  user_id BIGINT,
  date DATE,
  profile_id BIGINT,
  swipe_direction VARCHAR(10), -- right, left
  timestamp BIGINT,
  created_at TIMESTAMP,

  PRIMARY KEY ((user_id, date), timestamp)
) WITH CLUSTERING ORDER BY (timestamp DESC);

-- Reverse index: Who swiped on me
CREATE TABLE swipes_reverse (
  profile_id BIGINT,
  date DATE,
  user_id BIGINT,
  swipe_direction VARCHAR(10),
  timestamp BIGINT,

  PRIMARY KEY ((profile_id, date), timestamp)
) WITH CLUSTERING ORDER BY (timestamp DESC);
```

#### Matches Table (PostgreSQL + Redis)
```sql
CREATE TABLE matches (
  match_id BIGINT PRIMARY KEY,
  user1_id BIGINT NOT NULL,
  user2_id BIGINT NOT NULL,
  matched_at TIMESTAMP,
  status VARCHAR(50), -- active, unmatched, blocked
  created_at TIMESTAMP,
  UNIQUE(user1_id, user2_id), -- prevent duplicates
  FOREIGN KEY (user1_id) REFERENCES users(user_id),
  FOREIGN KEY (user2_id) REFERENCES users(user_id),
  INDEX idx_user1_created (user1_id, created_at DESC),
  INDEX idx_user2_created (user2_id, created_at DESC)
);
```

#### Messages Table (Cassandra)
```
CREATE TABLE messages (
  match_id BIGINT,
  timestamp BIGINT,
  message_id BIGINT,
  from_user_id BIGINT,
  content TEXT,
  read BOOLEAN DEFAULT false,

  PRIMARY KEY ((match_id), timestamp)
) WITH CLUSTERING ORDER BY (timestamp DESC);
```

#### Location Index (Redis Geo)
```
# Redis Geo Index
GEOADD locations 37.7749 -122.4194 user_123
GEOADD locations 37.8044 -122.2712 user_456

# Query nearby users
GEORADIUS locations 37.7749 -122.4194 30 mi WITHDIST
# Returns: (user_123, 0), (user_456, 15.3)
```

---

## 5. High-Level Design

### Architecture Diagram

```
┌────────────────────────────────────────────────────────────────┐
│              USERS (50M DAU, 100M total)                       │
│  Mobile apps (iOS, Android), Web browsers                      │
└────────────────┬───────────────────────────────────────────────┘
                 │
        ┌────────▼──────────────────┐
        │ API Gateway / LB           │
        │ - Load balancing           │
        │ - Rate limiting (5.8k RPS) │
        │ - Authentication           │
        └────────┬──────────────────┘
                 │
        ┌────────┴──────────────────────────────────┐
        │                                           │
        ▼                                           ▼
    ┌─────────────────┐                    ┌──────────────────┐
    │Discovery Service│                    │Match/Chat Service│
    │(Swipe handling) │                    │(Messaging)       │
    │50 instances     │                    │30 instances      │
    └────┬────────────┘                    └────┬─────────────┘
         │                                      │
    ┌────▼───────────────────┐       ┌─────────▼──────────────┐
    │Redis Geo Index         │       │Cassandra Cluster       │
    │- User locations        │       │(Messages, swipes)      │
    │- Geo queries           │       │- RF=3, 20 nodes        │
    │- Sorted by distance    │       │- Time-series data      │
    └────┬───────────────────┘       └─────────┬──────────────┘
         │                                     │
    ┌────▼───────────────────────┐  ┌─────────▼──────────────┐
    │PostgreSQL Cluster          │  │Elasticsearch           │
    │- User profiles             │  │(Message full-text)     │
    │- Preferences, settings     │  │- 10 shards             │
    │- Matches (denorm in Redis) │  │- Fast search           │
    │- 6 nodes (replicas)        │  └────────────────────────┘
    └────────────────────────────┘
         │
    ┌────▼────────────────────────┐
    │Redis Cache (Hot Data)       │
    │- User matches (1M users)    │
    │- Recently active users      │
    │- Preferences cache          │
    └────────────────────────────┘

┌────────────────────────────────────────────────────────────────┐
│          REAL-TIME MESSAGING (WebSocket)                       │
│  - Persistent connection for chat                              │
│  - Typing indicators                                           │
│  - Read receipts                                               │
│  - Message delivery confirmation                               │
└────────────────────────────────────────────────────────────────┘
```

### Component Table

| Component | Purpose | Tech | Scale |
|-----------|---------|------|-------|
| **Discovery Service** | Profile ranking & serving | Node.js (50 instances) | 2k RPS |
| **Swipe Service** | Process swipes, detect matches | Node.js (50 instances) | 5.8k RPS |
| **Location Index** | Geo-spatial queries | Redis Geo | 100M users |
| **User Profiles** | Profile metadata | PostgreSQL (6 nodes) | 100M users |
| **Swipe History** | Swipe records | Cassandra (20 nodes) | 500M/day |
| **Matches** | Match records | PostgreSQL + Redis cache | 1M/day |
| **Chat Service** | Messaging | Node.js (30 instances) | 20k RPS |
| **Message Storage** | Chat history | Cassandra | 18TB |

### Core Workflow

#### Mermaid Sequence Diagram

```mermaid
sequenceDiagram
    actor User as User 1 (Mobile)
    participant Discovery as Discovery Svc
    participant Geo as Redis Geo
    participant PG as PostgreSQL
    participant Cassandra as Cassandra
    participant Redis as Redis Cache
    actor Other as User 2 (Mobile)

    User->>Discovery: GET /discovery (location, preferences)
    Discovery->>Geo: GEORADIUS (lat, long, distance)
    Geo-->>Discovery: [user_456, user_789, ...] ordered by distance

    Discovery->>Redis: GET preferences:{user_id}
    Redis-->>Discovery: age_range, interests, distance_miles

    Discovery->>PG: Batch fetch profiles (user_456, user_789)
    PG-->>Discovery: Profile data (cached in Redis)

    Discovery-->>User: Return 10 profiles (discovery feed)

    User->>Discovery: POST /swipes (right on user_456)
    Discovery->>Cassandra: INSERT swipe (user_id, profile_id, direction)
    Discovery->>Cassandra: INSERT swipe_reverse (for matching)

    alt User 2 Already Swiped Right
        Discovery->>Cassandra: Check swipe_reverse for user_456 -> user_1
        Cassandra-->>Discovery: Yes, user_456 swiped right on user_1
        Discovery->>PG: INSERT match
        Discovery->>Redis: SET match:{match_id}
        Discovery-->>User: is_match: true
        Discovery-->>Other: Match notification
    else User 2 Not Swiped Yet
        Discovery-->>User: is_match: false
    end

    User->>Discovery: GET /matches
    Discovery->>Redis: SMEMBERS matches:{user_id}
    Redis-->>Discovery: [match_abc, match_def, ...]
    Discovery-->>User: List of matches

    User->>Discovery: POST /matches/match_abc/messages
    Discovery->>Cassandra: INSERT message
    Discovery-->>User: Message sent
    Discovery-->>Other: WebSocket message notification

    Other->>Discovery: GET /matches/match_abc/messages
    Discovery->>Cassandra: SELECT messages WHERE match_id ORDER BY timestamp DESC
    Cassandra-->>Discovery: Chat history (last 50 messages)
    Discovery-->>Other: Render chat thread
```

#### Step-by-Step Workflow

1. **Discovery Feed Generation**
   - User opens app with location (GPS)
   - Fetch user's preferences from cache
   - Query Redis Geo-index: find users within distance + age range
   - Filter by interests (intersection with user's interests)
   - Exclude already swiped users (check Cassandra for recent swipes)
   - Rank by distance + mutual interests
   - Fetch profiles from cache/PostgreSQL
   - Return 10-20 profiles to user

2. **Swipe Submission**
   - User swipes left/right
   - Submit to Discovery Service
   - Insert swipe record into Cassandra (user's perspective)
   - Insert reverse swipe for matching check
   - Check if swipeee already swiped right on user
   - If yes: Create match, notify both users
   - Cache match in Redis for fast retrieval

3. **Match Detection**
   - When user swipes right: Check Cassandra for reverse swipe
   - Query: `SELECT * FROM swipes_reverse WHERE profile_id = ? AND date >= today - 30`
   - If found and direction = "right": MATCH!
   - Create match record in PostgreSQL
   - Cache in Redis for 1 month (TTL)

4. **Messaging**
   - User opens match and sends message
   - Submit to Chat Service via WebSocket or HTTP
   - Insert into Cassandra message log
   - Broadcast to both users via WebSocket
   - Store read receipts (separate table)
   - Index in Elasticsearch for search

---

## 6. Deep Dive: Critical Components

### Component 1: Location-Based Discovery (Geo-Spatial Indexing)

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Index Type** | Geo-hash vs R-tree vs Geo-spatial | Redis Geo (sorted set with distance) |
| **Update Frequency** | Every move vs Every minute | On-demand + cache 5 min |
| **Distance Metric** | Haversine vs Vincenty | Haversine (simpler, <0.5% error) |
| **Exclusion List** | Check swipe history vs Bloom filter | Bloom filter (1GB for 100M users) |
| **Query Radius** | Fixed vs Dynamic | Dynamic: start with distance_pref, expand if <10 results |

**Geo-Spatial Query:**
```python
def get_nearby_profiles(user_id, latitude, longitude, distance_miles):
    # Fetch user preferences
    prefs = redis.hgetall(f"user:{user_id}:preferences")
    max_distance = int(prefs.get('distance_miles', 30))

    # Query nearby users
    nearby = redis.georadius(
        'locations',
        longitude, latitude,  # Redis uses lon, lat order
        max_distance,
        'm',  # meters
        count=1000,  # get top 1000 nearby
        withdist=True,
        sort='ASC'  # closest first
    )

    # Fetch profiles, apply filters
    candidates = []
    for user_nearby, distance in nearby:
        if should_exclude(user_id, user_nearby):  # Swiped already?
            continue

        profile = postgresql.fetch_profile(user_nearby)
        if matches_preferences(profile, prefs):  # Age, interests?
            candidates.append((user_nearby, profile, distance))

        if len(candidates) >= 20:  # Have enough
            break

    return candidates[:10]
```

### Component 2: Swipe Processing & Match Detection

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Matching Window** | Check immediately vs Batch | Immediate (real-time match notification) |
| **Cassandra Query** | Single row vs Scan | Single row (WHERE profile_id = user, date >= today) |
| **Race Conditions** | Pessimistic vs Optimistic | Optimistic (accept rare double-match creation, dedup on insert) |
| **Reverse Index** | Write-heavy but fast lookup | Write-heavy (accept extra storage) |

**Match Detection Logic:**
```python
def process_swipe(user_id, profile_id, direction):
    # Insert swipe record
    cassandra.insert_swipe(user_id, profile_id, direction)

    if direction == "right":
        # Check if profile_id already swiped right on user_id
        reverse_swipes = cassandra.query(f"""
            SELECT * FROM swipes_reverse
            WHERE profile_id = {profile_id}
            AND user_id = {user_id}
            AND date >= TODAY()
        """)

        if reverse_swipes and reverse_swipes[0]['direction'] == 'right':
            # MATCH!
            match_record = {
                'match_id': generate_id(),
                'user1_id': min(user_id, profile_id),
                'user2_id': max(user_id, profile_id),
                'matched_at': now(),
                'status': 'active'
            }

            try:
                postgresql.insert_match(match_record)
                redis.set(f"match:{match_id}", match_record)
                notify_both_users(user_id, profile_id)
            except DuplicateKey:
                # Race condition: both swiped simultaneously
                pass

        return {'is_match': False}
    else:
        return {'status': 'ok'}
```

### Component 3: Message Storage & Search

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Storage** | Cassandra vs DynamoDB | Cassandra (better for time-series) |
| **Message Replication** | RF=2 vs RF=3 | RF=3 (critical data, can afford redundancy) |
| **Indexing** | Cassandra only vs Elasticsearch | Elasticsearch for search, Cassandra for retrieval |
| **Compression** | Stored vs On-wire | On-wire compression (save bandwidth) |
| **Retention** | Forever vs 2 years | 2 years (comply with regulations, reduce storage) |

**Message Retrieval:**
```python
def get_chat_thread(match_id, limit=50, cursor=None):
    # Cursor-based pagination
    if cursor:
        start_time = decode_cursor(cursor)
    else:
        start_time = now()  # Most recent first

    # Query Cassandra (reverse chronological)
    messages = cassandra.query(f"""
        SELECT * FROM messages
        WHERE match_id = {match_id}
        AND timestamp < {start_time}
        ORDER BY timestamp DESC
        LIMIT {limit + 1}
    """)

    has_more = len(messages) > limit
    messages = messages[:limit]

    # Update read receipts
    cassandra.batch_update_reads(match_id, messages, read_by_user)

    return {
        'messages': messages,
        'has_more': has_more,
        'next_cursor': encode_cursor(messages[-1]['timestamp']) if has_more else None
    }
```

---

## 7. Scalability & Performance

### Scaling Per Layer

#### Discovery Service (50 instances)
- **RPS per instance**: 40 (2k total ÷ 50)
- **Memory**: 16GB (location cache, profile cache)
- **Geo-queries per instance**: ~40 queries/sec (efficient)

#### Cassandra Cluster (20 nodes)
- **Throughput**: 5.8k swipes/sec
- **Per-node**: 290 swipes/sec (manageable)
- **Replication**: 3x per shard
- **Storage**: 36.5 TB (swipes), 18 TB (messages)

#### Redis Geo
- **Size**: 100M users × 16 bytes = 1.6 GB
- **Query time**: <1ms per radius search
- **Throughput**: 1k location updates/sec + queries

#### PostgreSQL (6 nodes)
- **Writes**: 1M matches/day ÷ 86,400s = 11.6 writes/sec (negligible)
- **Reads**: 100k profile fetches/day = 1.2 RPS (negligible)
- **Replication**: Multi-AZ for availability

### Optimization Strategies

**Profile Caching:**
```
Instead of:
- Query PostgreSQL for every profile view
- Latency: 50-100ms per fetch

Better:
- Cache profiles in Redis (user:X:profile)
- TTL: 1 day (profile changes rarely)
- Hit rate: 80%
- Latency: <5ms

Trade-off: 1 day staleness (acceptable)
```

**Swipe Deduplication:**
```
Check if already swiped efficiently:
- Bloom filter: 100M users × 100 swipes/user = 10B entries → 1.25 GB
- False positive rate: 1% (acceptable, rare re-swipe)
- Query time: <1ms

Alternative (expensive):
- Query Cassandra every time (10-50ms)
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Mitigation

| Failure | Impact | Detection | Recovery |
|---------|--------|-----------|----------|
| **Location Service Down** | Can't fetch nearby users | Health check <10s | Show cached profiles |
| **Cassandra Node Down** | RF=3 → 2 replicas | Gossip fails <1s | Rebalance cluster |
| **PostgreSQL Replica Lag** | Stale match data | Lag monitor >1s | Route to primary |
| **Redis Geo Down** | Location queries fail | Connection timeout | Fallback to Cassandra (slow) |
| **Message Loss** | Chat message not persisted | Write timeout | Retry with exponential backoff |
| **Match Duplication** | Duplicate match created | Unique constraint violation | Dedup and merge on read |

### Data Durability

| Component | Durability | RPO | RTO |
|-----------|-----------|-----|-----|
| **Swipe Records (Cassandra)** | 99.999% (RF=3) | <1 min | <1 hour (replay) |
| **Matches (PostgreSQL)** | 99.99999% (sync replicas) | 0 | <5 min |
| **Messages (Cassandra)** | 99.999% (RF=3) | <1 min | <1 hour (replay) |
| **Location (Redis)** | 90% (ephemeral) | <5 min | immediate |

---

## 9. Monitoring & Observability

### Key Metrics Table

| Category | Metric | Threshold | Alert |
|----------|--------|-----------|-------|
| **Latency** | Discovery fetch p99 | <500ms | >1s for 2min |
| | Swipe submission ACK | <100ms p99 | >200ms for 1min |
| | Message delivery | <200ms p99 | >500ms for 2min |
| **Throughput** | Swipes/sec | 5.8k | >7k (overload) |
| | Messages/sec | 20k | >25k (overload) |
| | Location updates/sec | 1k | >2k (unusual) |
| **Quality** | Match accuracy | >95% (mutual swipes) | <90% |
| | Message delivery rate | 99.9% | <99% for 1hour |
| **Availability** | Uptime | 99.5% | Consecutive 5min down |

---

## 10. Trade-offs & Alternatives

| Decision | Chosen | Alternative | Rationale |
|----------|--------|-------------|-----------|
| **Location Index** | Redis Geo | PostgreSQL PostGIS | Redis faster (1ms vs 50ms) |
| **Geo-Hash** | Sorted Set with distance | GeoHash cells | Sorted Set simpler, more accurate |
| **Swipe Storage** | Cassandra | DynamoDB | Cassandra: better time-series, cheaper |
| **Match Detection** | Check on swipe | Batch job | Immediate: better UX; Batch: cheaper compute |
| **Caching** | Redis + PostgreSQL | PostgreSQL only | Redis: 10x faster reads |
| **Messaging** | Cassandra | PostgreSQL | Cassandra: scales better for time-series |
| **Full-Text Search** | Elasticsearch | PostgreSQL FTS | Elasticsearch: faster, better relevance |

---

## 11. Summary

This dating app supports 50M DAU with <500ms discovery latency using Redis Geo-spatial indexing for nearby user queries, Cassandra for time-series swipe/message storage (RF=3), and PostgreSQL for profile metadata. The architecture uses real-time match detection on swipe submission, asynchronous messaging via WebSocket, and multi-tier caching for performance. Scalability is achieved through horizontal scaling at every layer (50 discovery instances, 20 Cassandra nodes, 6 PostgreSQL replicas) with automatic failover and graceful degradation. The design maintains 99.5% availability with eventual consistency for non-critical operations (location updates, match notification latency).

---

## 12. References

- "Geospatial Indexing": https://redis.io/commands/geoadd/
- "Cassandra Time-Series Data": https://cassandra.apache.org/doc/
- "Dating App Architecture": https://medium.com/tinder-engineering
- "Location-Based Services": https://en.wikipedia.org/wiki/Location-based_service
- "Real-Time Matching Algorithms": https://www.researchgate.net/
- "WebSocket for Real-Time Chat": https://socket.io/
- "PostgreSQL PostGIS": https://postgis.net/
- Designing Data-Intensive Applications (Kleppmann): https://dataintensive.dev/
- "Bloom Filters for Scalability": https://en.wikipedia.org/wiki/Bloom_filter
