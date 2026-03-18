# System Design: Gaming Leaderboard System

## 1. Requirements Clarification

### Functional Requirements (FRs)
- Real-time leaderboard updates (within 1-5 seconds of score submission)
- Support global, regional, and friend-group leaderboards
- Rank players by score with tie-breaking (by timestamp, then user_id)
- Show top 100, around-me ranking (±50 players), and full leaderboard
- Time-based leaderboards (daily, weekly, monthly, all-time)
- Multiple game modes (casual, competitive, seasonal)
- Efficient ranking lookup (find player's position)
- Prevent duplicate/cheating (validate score submissions)

### Non-Functional Requirements (NFRs)
- **Availability**: 99.9% uptime
- **Latency**: <100ms p99 for leaderboard queries, <50ms for rank lookups
- **Scale**: 10M concurrent players, 1M score updates/sec, 100k leaderboard views/sec
- **Consistency**: Eventual consistency acceptable (5-10 sec staleness)
- **Cost**: Optimize for cost per player
- **Data Retention**: Keep leaderboards for 1 year

### Out of Scope
- Cheating detection algorithms
- Seasonal reward distribution
- Admin moderation tools
- Replay/match history detailed analysis

---

## 2. Back-of-the-Envelope Estimation

### Traffic Estimates
- **Concurrent Players**: 10M
- **Active DAU**: 50M
- **Score Updates/sec**: 1M (50M DAU × 20 updates/day ÷ 86,400s)
- **Leaderboard Queries/sec**: 100k (top 100, top 1k, around-me)
- **Rank Lookup Queries/sec**: 50k (player checks own rank)
- **Unique Leaderboards**: 1k (global, 100 regions × 10 game modes)

### Storage Estimation
- **Player Profiles**: 50M users × 2KB = 100 GB
- **Scores Per Leaderboard**: 50M users × 10 leaderboards × 8 bytes = 4 TB
- **Historical Leaderboards** (archived):
  - Daily: 365 × 1TB = 365 TB/year
  - Weekly: 52 × 1TB = 52 TB/year
  - Total: ~1.5 PB for 1-year retention

### Bandwidth Estimation
- **Score Submission**: 1M RPS × 500 bytes = 500 Mbps
- **Leaderboard Fetches**: 100k RPS × 50KB = 5 Gbps
- **Rank Lookups**: 50k RPS × 10KB = 500 Mbps
- **Total**: 6 Gbps inbound

### Cache Requirements
- **Hot Leaderboards** (top 100): 1k leaderboards × 100 users × 500 bytes = 50 MB
- **Friend Lists**: 50M users × 5 friends × 8 bytes = 2 GB
- **Player Ranking Cache**: 50M × 20 bytes (rank, score) = 1 GB
- **Total Hot Cache**: ~10 GB (Redis)

---

## 3. API Design

### Leaderboard Query API

```
# Get Top 100 Global Leaderboard
GET /api/v1/leaderboards/{leaderboard_id}/top
Query Parameters:
  - limit: 100 (default)
  - type: "global" | "regional" | "friends"
  - time_period: "daily" | "weekly" | "monthly" | "all_time"

Response:
{
  "leaderboard_id": "global_casual",
  "type": "global",
  "time_period": "weekly",
  "updated_at": 1710704400000,
  "total_players": 50000000,
  "entries": [
    {
      "rank": 1,
      "user_id": "user_1234",
      "username": "ProGamer123",
      "score": 9850000,
      "avatar_url": "https://cdn.game.com/avatars/1234.png",
      "country": "KR",
      "achievement_badges": ["Undefeated", "Speed Racer"],
      "last_updated": 1710704300000
    },
    {
      "rank": 2,
      "user_id": "user_5678",
      "username": "SkyWalker99",
      "score": 9820000,
      "avatar_url": "https://cdn.game.com/avatars/5678.png",
      "country": "CN",
      "achievement_badges": ["Speedster"],
      "last_updated": 1710704250000
    }
  ]
}

# Get Player Rank and Surrounding Players
GET /api/v1/leaderboards/{leaderboard_id}/around-me
Query Parameters:
  - user_id: "user_1234" (required)
  - range: 50 (show ±50 players)

Response:
{
  "leaderboard_id": "global_casual",
  "user_id": "user_1234",
  "player_rank": 523,
  "player_score": 8500000,
  "percentile": 98.9,
  "entries": [
    {
      "rank": 473,
      "user_id": "user_9999",
      "username": "FlashRunner",
      "score": 8502000
    },
    ...
    {
      "rank": 523,
      "user_id": "user_1234",
      "username": "ProGamer123",
      "score": 8500000,
      "is_current_user": true
    },
    ...
    {
      "rank": 573,
      "user_id": "user_2222",
      "username": "SilentAssassin",
      "score": 8498000
    }
  ]
}

# Get Friend Leaderboard
GET /api/v1/leaderboards/{leaderboard_id}/friends
Query Parameters:
  - user_id: "user_1234" (required)

Response:
{
  "leaderboard_id": "global_casual",
  "type": "friends",
  "entries": [
    {
      "rank": 1,
      "user_id": "user_1234",
      "username": "ProGamer123",
      "score": 8500000,
      "relationship": "self"
    },
    {
      "rank": 2,
      "user_id": "user_5555",
      "username": "BestFriend88",
      "score": 7500000,
      "relationship": "friend"
    }
  ]
}

# Get Player Rank (Quick Lookup)
GET /api/v1/players/{user_id}/rank
Query Parameters:
  - leaderboard_id: "global_casual"

Response:
{
  "user_id": "user_1234",
  "leaderboard_id": "global_casual",
  "rank": 523,
  "score": 8500000,
  "percentile": 98.9,
  "total_players": 50000000
}
```

### Score Submission API

```
# Submit Score
POST /api/v1/scores
Content-Type: application/json

Request:
{
  "user_id": "user_1234",
  "game_id": "game_123",
  "mode": "casual",
  "score": 150000,
  "match_id": "match_abc123",
  "timestamp": 1710704400000,
  "device": "mobile",
  "country": "US",
  "client_signature": "signature_xyz" -- anti-cheat
}

Response:
{
  "status": "accepted",
  "score_id": "score_abc123",
  "new_rank": 523,
  "rank_change": -5,
  "reward_points": 500,
  "achievements_unlocked": ["Speed Racer"]
}
```

---

## 4. Data Model / Schema Design

### Technology Choices
- **Leaderboard Ranking**: Redis Sorted Set (sorted by score, tie-break by timestamp)
- **Historical Data**: PostgreSQL (time-series partitioning)
- **Player Profiles**: PostgreSQL + Redis cache
- **Friend Relationships**: Neo4j or PostgreSQL (graph structure)
- **Time-Based Snapshots**: S3 (daily/weekly snapshots)

### Core Schema

#### Leaderboard Index (Redis Sorted Set)

```
# Global Leaderboard (Redis)
Redis Key: leaderboard:global:casual:2026-03-17
Type: ZSET (Sorted Set)
Member: user_id
Score: {score}:{timestamp_ms}:{user_id_tie_break}

Example:
  zadd leaderboard:global:casual:2026-03-17 \
    9850000.1710704400123.1234 user_1234 \
    9820000.1710704350456.5678 user_5678 \
    8500000.1710704300789.9999 user_9999

# Rank Lookup (fast, O(log N) with ZREVRANK)
zrevrank leaderboard:global:casual:2026-03-17 user_1234
>> 522 (0-indexed, so rank 523)

zrevrange leaderboard:global:casual:2026-03-17 0 99
>> Returns top 100 players
```

#### Player Scores Table (PostgreSQL - Historical)

```sql
CREATE TABLE player_scores (
  score_id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL,
  game_id BIGINT NOT NULL,
  mode VARCHAR(50), -- casual, competitive
  score BIGINT NOT NULL,
  rank INT, -- denormalized for historical queries
  match_id VARCHAR(255) UNIQUE,
  device VARCHAR(50),
  country VARCHAR(2),
  verified BOOLEAN DEFAULT false,
  created_at TIMESTAMP NOT NULL,
  INDEX idx_user_game_date (user_id, game_id, created_at),
  INDEX idx_game_score (game_id, score DESC),
  INDEX idx_created_at (created_at)
) PARTITION BY RANGE (YEAR(created_at));

-- Aggregate leaderboard snapshots (for archive)
CREATE TABLE leaderboard_snapshots (
  leaderboard_id VARCHAR(255),
  snapshot_date DATE,
  user_id BIGINT,
  rank INT,
  score BIGINT,
  PRIMARY KEY (leaderboard_id, snapshot_date, rank),
  INDEX idx_user_date (user_id, snapshot_date)
);
```

#### Leaderboard Configuration (PostgreSQL)

```sql
CREATE TABLE leaderboards (
  leaderboard_id VARCHAR(255) PRIMARY KEY,
  game_id BIGINT,
  name VARCHAR(255),
  type VARCHAR(50), -- global, regional, friends
  mode VARCHAR(50), -- casual, competitive
  time_period VARCHAR(50), -- daily, weekly, monthly, all_time
  region VARCHAR(100),
  scoring_rule VARCHAR(100), -- high_score, speed, points
  created_at TIMESTAMP,
  archived_at TIMESTAMP NULL,
  INDEX idx_game_type (game_id, type)
);

-- Example rows:
-- (global_casual_all_time, 123, "Global Casual All-Time", global, casual, all_time, null, high_score)
-- (asia_competitive_weekly, 123, "Asia Competitive Weekly", regional, competitive, weekly, asia, high_score)
-- (friends_casual_all_time, 123, "Friends Casual", friends, casual, all_time, null, high_score)
```

#### Player Profiles (PostgreSQL + Redis)

```sql
CREATE TABLE player_profiles (
  user_id BIGINT PRIMARY KEY,
  username VARCHAR(255) UNIQUE,
  avatar_url VARCHAR(512),
  country VARCHAR(2),
  total_games INT,
  total_wins INT,
  play_time_hours INT,
  level INT,
  experience BIGINT,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  INDEX idx_country (country)
);

-- Redis Cache (TTL: 1 day)
Hash: player:{user_id}:profile
  username, avatar_url, country, total_games, level
```

#### Friend Relationships (PostgreSQL)

```sql
CREATE TABLE friends (
  user_id BIGINT NOT NULL,
  friend_id BIGINT NOT NULL,
  created_at TIMESTAMP,
  PRIMARY KEY (user_id, friend_id),
  FOREIGN KEY (user_id) REFERENCES player_profiles(user_id),
  FOREIGN KEY (friend_id) REFERENCES player_profiles(user_id),
  INDEX idx_friend_id (friend_id)
);
```

---

## 5. High-Level Design

### Architecture Diagram

```
┌────────────────────────────────────────────────────────┐
│              PLAYERS (10M concurrent)                  │
│  Submit scores, view leaderboards, check ranks        │
└────────────────┬───────────────────────────────────────┘
                 │
        ┌────────▼──────────────┐
        │ API Gateway / LB       │
        │ (Rate limiting)        │
        └────────┬───────────────┘
                 │
        ┌────────┴───────────────────────────────┐
        │                                        │
        ▼                                        ▼
    ┌──────────────┐                    ┌──────────────┐
    │Score Submission Service           │Leaderboard Query Service
    │(Write-optimized)                  │(Read-optimized)
    │ 50 instances                       │ 50 instances
    └────┬─────────┘                    └────┬─────────┘
         │                                   │
    ┌────▼──────────────┐            ┌──────▼──────────┐
    │ Kafka Topic        │            │Redis Cluster    │
    │ (score-events)     │            │(Leaderboards)   │
    │ 100 partitions     │            │16 shards        │
    └────┬───────────────┘            └──────────────────┘
         │
    ┌────▼────────────────────┐
    │ Stream Processor (Flink) │
    │ - Update Redis Sorted Set│
    │ - Dedup submissions      │
    │ - Validate scores        │
    │ - 100 task managers      │
    └────┬────────────────────┘
         │
    ┌────▼──────────────────────────────────────┐
    │ Redis Cluster (Leaderboard Storage)        │
    │ - Global leaderboards (Sorted Sets)       │
    │ - Regional leaderboards                   │
    │ - Friend leaderboards                     │
    │ - Player rank cache                       │
    │ - 16 shards, 256GB total                  │
    └────┬─────────────────────────────────────┘
         │
    ┌────▼──────────────────────────────────────┐
    │ PostgreSQL Cluster                        │
    │ - Player profiles & scores (historical)   │
    │ - Friend relationships                    │
    │ - Leaderboard config                      │
    │ - Multi-AZ replicas                       │
    └────┬─────────────────────────────────────┘
         │
    ┌────▼──────────────────────────────────────┐
    │ S3 + Glacier                              │
    │ - Daily leaderboard snapshots             │
    │ - 1-year retention                        │
    └──────────────────────────────────────────┘

┌──────────────────────────────────────────────────────┐
│          CACHING & INVALIDATION                      │
│ - Cache invalidation on score update                 │
│ - Time-based cache refresh (5 min TTL)              │
│ - Dual-read strategy (Redis + PG fallback)           │
└──────────────────────────────────────────────────────┘
```

### Component Table

| Component | Purpose | Tech | Scale |
|-----------|---------|------|-------|
| **Score Submission API** | Accept score updates | Node.js (50 instances) | 500k RPS |
| **Leaderboard Query API** | Serve leaderboards | Node.js (50 instances) | 100k RPS |
| **Message Queue** | Buffer score events | Kafka (100 partitions) | 1M events/sec |
| **Stream Processor** | Update leaderboards | Apache Flink (100 tasks) | 1M updates/sec |
| **Leaderboard Cache** | Rankings storage | Redis Cluster (16 shards) | 1.6M ops/sec |
| **Historical Storage** | Score archive | PostgreSQL (replicas) | 100B scores |
| **Player Profiles** | User data | PostgreSQL + Redis cache | 50M users |
| **Snapshots** | Daily backups | S3 + Glacier | 1-year retention |

### Core Workflow

#### Mermaid Sequence Diagram

```mermaid
sequenceDiagram
    actor Player as Player (Mobile)
    participant API as Score API
    participant Kafka as Kafka Queue
    participant Processor as Flink Processor
    participant Redis as Redis Sorted Set
    participant Query as Query API
    participant PG as PostgreSQL

    Player->>API: POST /scores (score=150k)
    API->>API: Validate score (anti-cheat)
    API->>Kafka: Publish score_event
    API-->>Player: 202 Accepted

    Processor->>Kafka: Consume score events (batch)
    Processor->>Processor: Dedup by match_id
    Processor->>PG: Check for duplicates
    alt Duplicate Found
        Processor-->>Processor: Skip (idempotent)
    else New Score
        Processor->>Redis: ZADD leaderboard:global:casual user_150k_timestamp_user_id
        Processor->>PG: INSERT score into historical table
        Processor->>Redis: UPDATE player:user_id:rank (cache)
    end

    Player->>Query: GET /leaderboards/global_casual/top?limit=100
    Query->>Redis: ZREVRANGE leaderboard:global:casual 0 99
    Redis-->>Query: Return top 100 scores (10ms)
    Query->>PG: Batch fetch player profiles (if not cached)
    Query-->>Player: Return leaderboard (50ms p99)

    Player->>Query: GET /leaderboards/global_casual/around-me
    Query->>Redis: ZREVRANK leaderboard:global:casual user_id
    Redis-->>Query: Return player rank (5ms)
    Query->>Redis: ZREVRANGE around rank±50
    Redis-->>Query: Return neighbors
    Query-->>Player: Return around-me leaderboard
```

#### Step-by-Step Workflow

1. **Score Submission**
   - Player completes game, submits score
   - API validates score (e.g., not >max possible, timestamp reasonable)
   - Anti-cheat check (signature verification)
   - Publish to Kafka immediately (async)
   - Return 202 Accepted to player

2. **Stream Processing**
   - Flink consumes batches of 10,000 events
   - Deduplicates by match_id (prevent replay attacks)
   - Validates scores against game rules
   - Updates Redis Sorted Set (O(log N) operation)
   - Stores in PostgreSQL for archival
   - Updates player rank cache

3. **Leaderboard Updates**
   - Redis ZADD with composite score:
     - Primary: Score value (descending)
     - Secondary: Timestamp (ascending for tie-break)
     - Tertiary: User ID (tie-break)
   - Atomic operation, no race condition

4. **Top 100 Query**
   - Player requests leaderboard
   - Query API calls Redis ZREVRANGE (top 100)
   - Fetch player profiles from cache/DB
   - Return with avatars, badges
   - Latency: 50ms p99

5. **Around-Me Query**
   - Player requests rank ±50
   - Use ZREVRANK to find position (O(log N))
   - Use ZREVRANGE to get neighbors
   - Return with player highlighted
   - Latency: 50ms p99

6. **Friend Leaderboard**
   - Query friend list from PostgreSQL cache
   - Filter Redis leaderboard by friend IDs
   - Sort and return
   - Latency: 100ms p99 (larger dataset)

7. **Time-Based Leaderboards**
   - Daily: Reset at midnight, new Redis key
   - Weekly: Reset every Monday
   - Monthly: Reset 1st of month
   - All-time: Never reset
   - Each has separate Redis Sorted Set

---

## 6. Deep Dive: Critical Components

### Component 1: Redis Sorted Set Optimization

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Data Structure** | Sorted Set vs Bitmap | Sorted Set (supports ranking queries) |
| **Sharding** | 8 vs 16 shards | 16 shards (reduce contention, 16GB/shard) |
| **Encoding** | ziplist vs skiplist | Auto (Redis chooses; skiplist for large sets) |
| **Cluster Slots** | 16k vs Dynamic | 16k (standard, no custom sharding) |
| **Replication** | Master-slave vs Cluster | Cluster (built-in replication per slot) |

**Optimization Techniques:**
```
1. Composite Score Design:
   score = {actual_score}.{-timestamp}.{user_id_hash}
   Allows Redis to sort correctly and handle ties

2. Pipeline Queries:
   Instead of: ZREVRANGE top-100 in 1 call
   Better: ZREVRANGE top-10, ZREVRANK player, ZREVRANGE around
   (Multiple calls batched in single pipeline: <10ms)

3. Eviction Policy:
   maxmemory-policy: allkeys-lru
   (Evict least recently used if memory full)

4. Persistence:
   appendonly: yes
   appendfsync: everysec
   (Durability: 1s staleness acceptable)
```

### Component 2: Flink Stream Processing (Score Update Batching)

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Window Type** | Tumbling vs Sliding | Tumbling 10-sec windows (reduce overlap) |
| **Batch Size** | 100 vs 10,000 | 10,000 (reduce network calls, 100ms latency) |
| **Checkpointing** | 10s vs 60s | 30s (balance recovery time vs overhead) |
| **State Backend** | RocksDB vs In-Memory | RocksDB (large state: seen match_ids) |
| **Parallelism** | 100 vs 200 tasks | 100 tasks (10k RPS per task) |

**Deduplication Logic:**
```python
# Maintain state of seen match_ids (last 5 minutes)
state: seen_match_ids = State(Set[str])

def process_score(score_event):
    match_id = score_event.match_id

    # Check if seen before
    if match_id in state.get():
        return None  # Dedup, don't process

    # Add to seen set
    state.add(match_id)

    # Process score (update Redis, PostgreSQL)
    redis.zadd(leaderboard_key, score_value, user_id)
    postgresql.insert(score_event)

    return score_event
```

### Component 3: Friend Leaderboard Optimization

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Friend Storage** | PostgreSQL vs Redis | PostgreSQL (5 friends per user, rare updates) |
| **Query Approach** | Filter Redis vs Separate Leaderboard | Filter Redis (compute on-demand, lower storage) |
| **Caching** | Cache friend rankings | Cache with 5-min TTL (friend list rarely changes) |
| **Computation Cost** | O(F) where F = friends | Filter 50M set by 5-10 friends = negligible |

**Efficient Query:**
```
Friend Leaderboard Query:
1. Get friend list: SELECT * FROM friends WHERE user_id = ? (from cache)
2. Get Redis leaderboard: ZREVRANGE leaderboard:global:casual 0 49999999
3. Filter: Keep only friend IDs (in-memory filter, ~1ms)
4. Sort and return

Alternative (inefficient):
- Create separate sorted set for each (user, friend) pair (too much memory)
- Pre-compute all friend leaderboards (too expensive, 50M users × 5 friends)
```

---

## 7. Scalability & Performance

### Scaling Per Layer

#### API Servers (100 instances total)
- **Score Submission**: 50 instances × 10k RPS = 500k RPS
- **Leaderboard Queries**: 50 instances × 2k RPS = 100k RPS
- **Vertical scaling**: 32 vCPU machines

#### Kafka Message Queue
- **Partitions**: 100 (1M RPS ÷ 10k RPS per partition)
- **Brokers**: 12 (3 per AZ, RF=3)
- **Retention**: 24 hours (for replay)

#### Redis Cluster
- **Shards**: 16 (divide keyspace evenly)
- **Replicas**: 1 per shard (high availability)
- **Memory**: 256GB total (16GB per shard)
- **Throughput**: 1.6M ops/sec

#### PostgreSQL
- **Nodes**: 6 (1 primary, 5 replicas)
- **Storage**: 500GB (scores), 100GB (profiles)
- **Connections**: 10k (via PgBouncer)

### Optimization Strategies

**Score Batching:**
```
Old approach (worst):
- Each score update: immediate Redis write
- Throughput: 10k updates/sec max (network overhead)

Better approach (current):
- Batch 1,000 scores
- Single Redis pipeline call
- Throughput: 1M updates/sec

Latency: 100ms (within acceptable 5-10 sec window)
```

**Query Optimization:**
```
Top 100 Query:
1. Redis ZREVRANGE: O(log N + 100) = O(log 50M + 100) ≈ 30µs
2. Network RTT: 1ms
3. Profile fetch (Redis cache): 100 × 1µs = 100µs
4. Serialization: 10ms
Total: ~15ms (well under 50ms target)

Around-Me Query:
1. ZREVRANK: O(log N) = 20µs (find player rank)
2. ZREVRANGE: O(log N + 100) = 30µs (get neighbors)
3. Network: 1ms
4. Serialization: 5ms
Total: ~10ms (well under 50ms target)
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Mitigation

| Failure | Impact | Detection | Recovery |
|---------|--------|-----------|----------|
| **Redis Node Down** | 1/16 leaderboards unavailable | Heartbeat fail <5s | Failover replica, rebalance cluster |
| **Kafka Broker Down** | 1/12 partitions lose replica | Replica sync fails | Elect new leader <1sec |
| **Flink Task Dies** | Lag grows (scores not updated) | Task heartbeat timeout | Restore from checkpoint (1-2sec) |
| **PostgreSQL Replica Lag** | Stale rank data | Lag monitor >10s | Route to primary (slower) |
| **Network Partition** | Split-brain leaderboard | Quorum voting fails | Minority partition read-only |
| **Score Submission Spam** | Duplicate/fraudulent scores | Anomaly detection | Rate limit per user |
| **Leaderboard Corruption** | Data inconsistency | Checksum validation | Rebuild from PostgreSQL |

### Data Durability

| Component | Durability | RPO | RTO |
|-----------|-----------|-----|-----|
| **Redis (Live)** | 99% (1 replica) | 5 sec | <1 min |
| **PostgreSQL (Archive)** | 99.99999% (sync replicas) | 0 | <5 min |
| **Kafka (Buffer)** | 99.999% (RF=3) | <1 sec | <1 min |
| **S3 (Snapshots)** | 99.9999999% (11-9s) | <1 day | <1 day (restore) |

---

## 9. Monitoring & Observability

### Key Metrics Table

| Category | Metric | Threshold | Alert |
|----------|--------|-----------|-------|
| **Latency** | Score submission | <50ms p99 | >100ms for 2min |
| | Leaderboard query (top 100) | <50ms p99 | >100ms for 2min |
| | Rank lookup | <30ms p99 | >50ms for 1min |
| **Throughput** | Score updates | 1M/sec | <800k/sec (lag) |
| | Leaderboard queries | 100k/sec | >120k/sec (overload) |
| **Consistency** | Update lag (Redis vs PG) | <10 sec | >30 sec for 5min |
| | Rank accuracy | 100% | Any mismatch |
| **Availability** | Redis uptime | 99.9% | Consecutive 1min down |
| | Kafka lag | <5 min | >10 min for 5min |
| | Duplicate scores | 0 | Any detected |

### Logging & Tracing

**Score Event Structure:**
```json
{
  "event_type": "score_submitted",
  "user_id": "user_1234",
  "score": 150000,
  "rank_before": 5000,
  "rank_after": 4500,
  "rank_change": -500,
  "timestamp": 1710704400000,
  "processing_latency_ms": 250,
  "redis_latency_ms": 15,
  "trace_id": "trace_xyz"
}
```

---

## 10. Trade-offs & Alternatives

| Decision | Chosen | Alternative | Rationale |
|----------|--------|-------------|-----------|
| **Leaderboard Storage** | Redis Sorted Set | PostgreSQL with indexes | Redis O(log N) queries; PG slower for large sets |
| **Update Batching** | Kafka + Flink | Direct Redis updates | Flink batching reduces load, enables dedup |
| **Consistency Model** | Eventual (5-10 sec) | Strong consistency | Eventual acceptable; strong would add 100ms latency |
| **Historical Storage** | PostgreSQL | MongoDB | PG supports time-series partitioning better |
| **Friend Leaderboard** | Filter on-demand | Separate sorted set | On-demand cheaper (no duplicate data) |
| **Replication Strategy** | Async with RF=3 | Sync with RF=2 | Async faster; RF=3 covers for replica failures |
| **Time-Based Leaderboards** | Separate Redis keys | Single key with TTL | Separate keys allow independent resets |

---

## 11. Summary

This gaming leaderboard system serves 10M concurrent players with <50ms latency for ranking queries using Redis Sorted Sets sharded across 16 nodes, handling 1M score updates/sec via Kafka and Flink stream processing. The architecture maintains eventual consistency (5-10 sec staleness) with deduplication and validation during stream processing, and durable archival in PostgreSQL. Scalability is achieved through horizontal scaling at every layer (stateless APIs, Kafka partitions, Flink tasks, Redis shards) with automatic failover and 99.9% availability. The design supports multiple leaderboard types (global, regional, friends, time-based) and efficiently handles rank lookups via Redis's O(log N) operations.

---

## 12. References

- "Designing a Leaderboard at Scale": https://engineering.fb.com/2020/07/28/mobile-engineering/ios-privacy/
- "Redis Sorted Sets": https://redis.io/commands/zadd/
- "Leaderboard Design Pattern": https://redis.io/docs/data-types/sorted-sets/
- "Steam Leaderboard Architecture": https://partner.steamgames.com/doc/features/leaderboards
- "Building Real-Time Leaderboards": https://www.gaming-leaderboards.com/
- Apache Kafka: https://kafka.apache.org/
- Apache Flink: https://flink.apache.org/
- Designing Data-Intensive Applications (Kleppmann): https://dataintensive.dev/
- "Deduplication in Stream Processing": https://flink.apache.org/what-is-stream-processing.html
