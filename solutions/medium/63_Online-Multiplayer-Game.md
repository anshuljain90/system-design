# System Design: Online Multiplayer Card Game (Hearthstone / Poker Stars)

## 1. Requirements Clarification

### Functional Requirements (FRs)
- Real-time multiplayer game sessions (2+ players)
- Turn-based or real-time action resolution
- Maintain game state consistently across players
- Handle card drawing, casting, damage resolution
- Win/loss conditions and game end detection
- Matchmaking (skill-based, ranked vs casual)
- Player progression (levels, ranks, rewards)
- Chat and emotes during gameplay
- Match history and statistics

### Non-Functional Requirements (NFRs)
- **Availability**: 99.9% uptime
- **Latency**: <100ms p99 for action submission, <500ms for state sync
- **Scale**: 1M concurrent players, 50k concurrent games, 100k new games/hour
- **Consistency**: Strong consistency for game state (no conflicts)
- **Reliability**: No lost moves or corrupted game state
- **Scalability**: Handle peak hours 10x baseline

### Out of Scope
- Fraud/cheating prevention algorithms
- Advanced AI opponents
- Marketing/monetization systems
- Detailed analytics pipelines

---

## 2. Back-of-the-Envelope Estimation

### Traffic Estimates
- **Concurrent Players**: 1M
- **Concurrent Games**: 50k (assume 20 players per game = 1M/20)
- **New Games/hour**: 100k (1M DAU × 2 games/day ÷ 24 hours)
- **Actions/game**: 100-200 (30-min game × 10 actions/min)
- **Action Rate/sec**: 50k games × 150 actions ÷ 1800s = 4.2k actions/sec
- **Matchmaking Requests/sec**: 100k games/hour ÷ 3600s = 28 requests/sec
- **Chat Messages/sec**: 1M players × 1 message/min = 16.6k RPS

### Storage Estimation
- **Player Profiles**: 10M total × 2KB = 20 GB
- **Match History**: 100k games/day × 365 days × 2 years × 10KB = 730 GB
- **Game State Snapshots**: 50k games × 10 snapshots × 100KB = 50 GB (ephemeral)
- **Chat Logs**: 16.6k RPS × 100 bytes × 365 days = 55 TB/year
- **Card Definitions**: 5k unique cards × 10KB = 50 MB

### Bandwidth Estimation
- **Action Submission**: 4.2k RPS × 2 KB = 8.4 Mbps
- **State Sync** (broadcast): 50k games × 10 players × 10KB/sec = 5 Gbps
- **Chat**: 16.6k RPS × 100 bytes = 1.6 Mbps
- **Total**: 5 Gbps (state sync dominates)

### Latency Budget
- **Target**: <500ms round-trip from action to state update
- **Network RTT**: 100ms (player to nearest server)
- **Action Processing**: 50ms (validation, computation)
- **State Broadcast**: 50ms (serialize, publish to players)
- **Network return**: 100ms
- **Buffer**: 200ms (contingency)
- **Total**: 500ms

---

## 3. API Design

### Game Session APIs

```
# Matchmaking Request
POST /api/v1/matchmaking
Content-Type: application/json

Request:
{
  "user_id": "user_123",
  "game_mode": "ranked" | "casual",
  "deck_id": "deck_456",
  "skill_level": "expert" -- for matchmaking
}

Response:
{
  "status": "queued",
  "queue_position": 15,
  "estimated_wait_sec": 45,
  "request_id": "mm_request_123"
}

# Game Found Notification (WebSocket or Polling)
{
  "type": "game_found",
  "game_id": "game_xyz",
  "opponent": {
    "user_id": "opponent_user",
    "username": "PlayerName",
    "rank": "Diamond",
    "avatar_url": "..."
  },
  "accepted_until": 1710704500000 (15 sec timeout)
}

# Accept Game
POST /api/v1/games/{game_id}/accept

Request: { "user_id": "user_123" }
Response: { "status": "accepted" }

# Submit Action
POST /api/v1/games/{game_id}/actions

Request:
{
  "user_id": "user_123",
  "action_type": "play_card",
  "card_id": "card_456",
  "target_id": "opponent_minion_id",
  "timestamp": 1710704400000,
  "sequence_number": 42 -- idempotency key
}

Response:
{
  "action_id": "action_123",
  "status": "accepted",
  "sequence_number": 42,
  "server_timestamp": 1710704400050
}

# Get Game State
GET /api/v1/games/{game_id}/state

Response:
{
  "game_id": "game_xyz",
  "state": {
    "turn_number": 5,
    "current_player": "user_123",
    "players": [
      {
        "user_id": "user_123",
        "health": 25,
        "hand": [
          { "card_id": "card_1", "cost": 3, "name": "Frostbolt" }
        ],
        "board": [
          { "id": "minion_1", "health": 3, "attack": 2 }
        ]
      },
      {
        "user_id": "opponent_user",
        "health": 28,
        "hand_size": 7,
        "board": [...]
      }
    ],
    "history": [
      {
        "action_number": 40,
        "action_type": "play_card",
        "player": "opponent_user",
        "details": {...}
      }
    ]
  },
  "last_updated": 1710704400000
}

# End Turn
POST /api/v1/games/{game_id}/end-turn

Request: { "user_id": "user_123" }
Response: { "status": "ok", "turn_passed_to": "opponent_user" }
```

### Player Profile API

```
# Get Player Stats
GET /api/v1/players/{user_id}/stats

Response:
{
  "user_id": "user_123",
  "username": "ProPlayer",
  "rank": "Legend",
  "rating": 2850,
  "wins": 1500,
  "losses": 450,
  "win_rate": 0.769,
  "favorite_deck": "Dragon Rogue",
  "total_games": 1950,
  "achievements": ["First Win", "25 Wins", "Legendary"]
}

# Get Match History
GET /api/v1/players/{user_id}/matches?limit=20

Response:
{
  "matches": [
    {
      "game_id": "game_abc",
      "opponent": "opponent_user",
      "result": "win" | "loss",
      "duration_sec": 1250,
      "played_at": 1710704400000,
      "deck_used": "Dragon Rogue"
    }
  ]
}
```

---

## 4. Data Model / Schema Design

### Technology Choices
- **Game State**: In-memory (Redis or distributed cache)
- **Player Data**: PostgreSQL (profiles, ratings, statistics)
- **Match History**: PostgreSQL (immutable log)
- **Action Log**: PostgreSQL (append-only, time-series)
- **Matchmaking Queue**: Redis (sorted by rating, skill)
- **Chat**: Kafka or Redis Streams (transient)

### Core Schema

#### Players Table (PostgreSQL)
```sql
CREATE TABLE players (
  user_id BIGINT PRIMARY KEY,
  username VARCHAR(255) UNIQUE,
  password_hash VARCHAR(255),
  level INT,
  rank VARCHAR(50), -- Bronze, Silver, Gold, Diamond, Legend
  rating INT, -- ELO rating
  wins INT DEFAULT 0,
  losses INT DEFAULT 0,
  total_games INT DEFAULT 0,
  current_streak INT DEFAULT 0,
  best_streak INT DEFAULT 0,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  INDEX idx_rating DESC (rating),
  INDEX idx_rank (rank)
);
```

#### Game Sessions Table (PostgreSQL)
```sql
CREATE TABLE game_sessions (
  game_id BIGINT PRIMARY KEY,
  player1_id BIGINT NOT NULL,
  player2_id BIGINT NOT NULL,
  game_mode VARCHAR(50), -- ranked, casual
  status VARCHAR(50), -- active, completed, abandoned
  winner_id BIGINT,
  loser_id BIGINT,
  winner_rating_change INT,
  loser_rating_change INT,
  duration_sec INT,
  start_time TIMESTAMP,
  end_time TIMESTAMP,
  created_at TIMESTAMP,
  FOREIGN KEY (player1_id) REFERENCES players(user_id),
  FOREIGN KEY (player2_id) REFERENCES players(user_id),
  INDEX idx_player1 (player1_id),
  INDEX idx_player2 (player2_id),
  INDEX idx_created_at (created_at DESC)
);
```

#### Game Actions Log (PostgreSQL - Time-Series)
```sql
CREATE TABLE game_actions (
  action_id BIGINT PRIMARY KEY,
  game_id BIGINT NOT NULL,
  player_id BIGINT NOT NULL,
  action_number INT,
  action_type VARCHAR(50), -- play_card, attack, pass
  card_id BIGINT,
  target_id BIGINT,
  sequence_number INT, -- idempotency
  created_at TIMESTAMP,
  FOREIGN KEY (game_id) REFERENCES game_sessions(game_id),
  INDEX idx_game_action_num (game_id, action_number),
  INDEX idx_player_time (player_id, created_at)
) PARTITION BY RANGE (YEAR(created_at));
```

#### Game State (Redis - Ephemeral)

```
# Redis Key: game:{game_id}:state
Hash: game:{game_id}:meta
  - "status": "active" | "completed"
  - "turn_number": 5
  - "current_player_id": "user_123"
  - "created_at": 1710704400000

# Player state
Hash: game:{game_id}:player:{player_id}
  - "health": 30
  - "mana": 10
  - "max_mana": 10

# Hand (List of card IDs)
List: game:{game_id}:player:{player_id}:hand
  - "card_1"
  - "card_2"
  - "card_3"

# Board (Set of minion IDs with attributes)
Hash: game:{game_id}:minion:{minion_id}
  - "health": 3
  - "attack": 2
  - "owner": "user_123"
  - "card_id": "card_456"

# Action history (Redis Stream)
Stream: game:{game_id}:actions
  - {action_id, player_id, action_type, details, timestamp}
```

#### Matchmaking Queue (Redis)
```
# Sorted Set by rating
ZSET: queue:ranked
  Members: user_id
  Score: rating (higher = better)

# Find opponent within rating range ±200
ZREVRANGEBYSCORE queue:ranked max min LIMIT offset count
```

---

## 5. High-Level Design

### Architecture Diagram

```
┌───────────────────────────────────────────────────────────────────┐
│              PLAYERS (1M concurrent)                              │
│  Mobile, Web, Desktop clients                                     │
└───────────────────┬──────────────────────────────────────────────┘
                    │
        ┌───────────▼──────────────┐
        │ API Gateway              │
        │ - Load balancer          │
        │ - WebSocket upgrade      │
        │ - Rate limiting          │
        └───────────┬──────────────┘
                    │
        ┌───────────┴──────────────────────────────────┐
        │                                              │
        ▼                                              ▼
    ┌──────────────┐                        ┌──────────────┐
    │Matchmaking   │                        │Game Service  │
    │Service       │                        │(Stateful)    │
    │(50 instances)│                        │(100 instances)
    └────┬─────────┘                        └────┬─────────┘
         │                                       │
    ┌────▼──────────┐              ┌────────────▼────────────┐
    │Redis Queue    │              │Redis Cluster (Game State)
    │(Rating-based) │              │- 32 shards             │
    │- 1M players   │              │- 1TB memory            │
    │               │              │- Per-game state        │
    └────────────────┘              │- Action history        │
                                    └────────┬───────────────┘
                                             │
                                    ┌────────▼──────────────┐
                                    │PostgreSQL Cluster     │
                                    │- Sessions & actions   │
                                    │- Player stats         │
                                    │- Match history        │
                                    │- 6 nodes (replicas)   │
                                    └───────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│         REAL-TIME SYNCHRONIZATION (WebSocket)                    │
│  - State broadcast to all players every 500ms                    │
│  - Action acknowledgment immediate                               │
│  - Turn notification when turn passes                            │
│  - Chat & emotes                                                 │
└──────────────────────────────────────────────────────────────────┘
```

### Component Table

| Component | Purpose | Tech | Scale |
|-----------|---------|------|-------|
| **API Gateway** | Route, authenticate, rate limit | AWS ALB + Kong | 1M users |
| **Matchmaking Service** | Queue, match players | Python (50 instances) | 100k games/hour |
| **Game Service** | Game logic, state management | Node.js (100 instances) | 50k concurrent |
| **Game State Store** | Ephemeral game data | Redis Cluster (32 shards) | 1TB |
| **Action Log** | Persistent action history | PostgreSQL (6 nodes) | 4k actions/sec |
| **Chat/Messaging** | In-game communication | Kafka or Redis Streams | 16k msg/sec |
| **Player Data** | Profiles, ratings | PostgreSQL | 10M players |
| **Match Results** | Game outcomes, ratings | PostgreSQL | 100k games/hour |

### Core Workflow

#### Mermaid Sequence Diagram

```mermaid
sequenceDiagram
    actor Player1 as Player 1 (Client)
    actor Player2 as Player 2 (Client)
    participant MM as Matchmaking Svc
    participant GS as Game Service
    participant Redis as Redis (State)
    participant PG as PostgreSQL
    participant Kafka as Kafka (Chat)

    Player1->>MM: POST /matchmaking (ranked mode)
    MM->>Redis: ZADD queue:ranked user_1_rating user_1_id
    MM-->>Player1: Queued (position 50)

    Player2->>MM: POST /matchmaking (ranked mode)
    MM->>Redis: ZADD queue:ranked user_2_rating user_2_id

    MM->>MM: Find match: ZRANGEBYSCORE queue ±200 rating
    MM->>MM: Pair Player1 (rating 1800) with Player2 (rating 1850)

    MM->>GS: Create game(player1_id, player2_id)
    MM->>Redis: Initialize game state
    MM->>PG: INSERT game_sessions

    MM-->>Player1: "Game found! Accept?"
    MM-->>Player2: "Game found! Accept?"

    Player1->>GS: POST /games/game_123/accept
    Player2->>GS: POST /games/game_123/accept

    GS->>Redis: SET game:game_123:status = "active"
    GS->>Redis: SET game:game_123:current_player = "player1_id"

    GS-->>Player1: WebSocket: Game started, your turn
    GS-->>Player2: WebSocket: Game started, opponent's turn

    Player1->>GS: POST /games/game_123/actions (play_card)
    GS->>GS: Validate action (card exists, mana available)
    GS->>Redis: Execute action (update state)
    GS->>PG: INSERT game_actions
    GS-->>Player1: Action ACK (50ms)
    GS-->>Player2: Broadcast state update (100ms)

    Player1->>GS: POST /games/game_123/end-turn
    GS->>Redis: SET current_player = "player2_id"
    GS-->>Player1: Turn ended
    GS-->>Player2: Your turn started

    Note over Player2: Takes turn, plays actions

    GS->>GS: Check win condition (health = 0?)
    alt Game Ends
        GS->>Redis: SET game:game_123:status = "completed"
        GS->>PG: UPDATE game_sessions (result, rating changes)
        GS->>PG: UPDATE players (rating, wins/losses)
        GS-->>Player1: You won! +30 rating
        GS-->>Player2: You lost! -30 rating
    end
```

#### Step-by-Step Workflow

1. **Matchmaking**
   - Players join matchmaking queue with rating
   - Matchmaking service periodically searches for matches
   - Algorithm: Find opponent within rating ±200
   - Send "Game Found" notification
   - Both players must accept within 15 seconds

2. **Game Start**
   - Game service creates game session
   - Initialize game state in Redis (health, hand, board)
   - Deal starting hands to both players
   - Determine first player (random or skill-based)
   - Notify players via WebSocket

3. **Action Submission**
   - Player submits action (play card, attack, pass)
   - Validate action (costs, legality, targeting)
   - Update Redis state atomically
   - Persist to PostgreSQL action log
   - Broadcast new state to both players
   - Check for triggered effects (chain reactions)

4. **Turn Resolution**
   - Check for pending effects/animations
   - Allow player to undo if supported (before confirm)
   - Player clicks "End Turn"
   - Current turn switches
   - Draw card for new turn player
   - Notify opponent it's their turn

5. **Game End**
   - Check win condition (0 health, no cards, etc.)
   - If game ends: calculate rating change (ELO)
   - Update player stats and ratings
   - Store match result
   - Award rewards/achievements
   - Notify both players

---

## 6. Deep Dive: Critical Components

### Component 1: Game State Management (Redis)

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Persistence** | RDB vs AOF | AOF (fsync 1s) for durability, accept 1s loss |
| **Data Structure** | Flat vs Nested | Nested (game:X:player:Y:hand) for clarity |
| **Atomic Operations** | Single vs Multi-key | Use Redis transactions (MULTI/EXEC) |
| **Memory Limit** | 512GB vs 1TB | 1TB (can hold 50k games × 20MB) |
| **Replication** | Async vs Sync | Async with 3 replicas (RF=3) for availability |

**Atomic Game Action:**
```lua
-- Redis Lua Script (atomic update)
local game_id = KEYS[1]
local player_id = ARGV[1]
local action = ARGV[2]

-- Check if action valid
local current_player = redis.call('HGET', game_id..':meta', 'current_player_id')
if current_player ~= player_id then
    return "NOT_YOUR_TURN"
end

-- Update state atomically
redis.call('HSET', game_id..':player:'..player_id, 'mana', 5)
redis.call('LPUSH', game_id..':player:'..player_id..':actions', action)
redis.call('HSET', game_id..':meta', 'last_action_time', redis.call('TIME')[1])

return "OK"
```

### Component 2: Matchmaking Algorithm

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Pairing** | Random vs Skill-based | Skill-based (rating within ±200) |
| **Queue Time** | 5s vs 30s window | 10s batching (balance wait vs match quality) |
| **Rating Range** | ±100 vs ±300 | Dynamic: ±200 initially, expand if wait >30s |
| **Fairness** | Strict vs Approximate | Approximate (±200 allows some variance) |
| **Smurf Handling** | Separate queue vs Mixed | Mixed (new players in unranked first) |

**Matchmaking Logic:**
```python
def find_match(player_id, player_rating):
    # Get all players in queue
    queue = redis.zrange('queue:ranked', 0, -1, withscores=True)

    # Find within range
    target_range = 200  # ±200 rating
    candidates = []

    for other_player, other_rating in queue:
        if other_player == player_id:
            continue
        if abs(other_rating - player_rating) <= target_range:
            candidates.append((other_player, other_rating))

    if not candidates:
        # Expand range
        if wait_time > 30s:
            target_range = 400
            candidates = [p for p in queue if abs(p[1] - player_rating) <= target_range]

    # Sort by rating closest to player
    candidates.sort(key=lambda x: abs(x[1] - player_rating))

    if candidates:
        opponent_id = candidates[0][0]
        # Remove from queue
        redis.zrem('queue:ranked', player_id, opponent_id)
        return opponent_id

    return None  # No match found yet
```

### Component 3: Rating System (ELO)

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Algorithm** | ELO vs Glicko vs TrueSkill | ELO (simple, battle-tested) |
| **K Factor** | 16 vs 32 | Adaptive: 32 for new players, 16 for 2000+ rating |
| **Rating Floors** | Allowed vs Minimum | Minimum 0 (no negative rating) |
| **Draw Handling** | Allowed vs No draws | No draws in this game (always win/loss) |
| **Rating Inflation** | Control vs Natural | Control with +30/-30 average per game |

**ELO Calculation:**
```python
def calculate_rating_change(player_rating, opponent_rating, result):
    # result: 1.0 (win), 0.5 (draw), 0.0 (loss)

    K = 32  # Base K factor
    if player_rating > 2000:
        K = 16  # Higher-rated players adjust less
    elif player_rating < 1000:
        K = 48  # Newer players adjust more

    # Expected score (probability of win)
    expected = 1 / (1 + 10 ** ((opponent_rating - player_rating) / 400))

    # Rating change
    rating_change = K * (result - expected)

    return round(rating_change)

# Example
# Player1 (1800 rating) beats Player2 (1850)
player1_change = calculate_rating_change(1800, 1850, 1.0)  # +12
player2_change = calculate_rating_change(1850, 1800, 0.0)  # -12
```

---

## 7. Scalability & Performance

### Scaling Per Layer

#### Game Service (100 instances)
- **Games per instance**: 500 (50k total ÷ 100)
- **Memory per instance**: 32GB (game state cache)
- **Network**: 10Gbps (state broadcasts)
- **Vertical scaling**: High-memory machines (r6i.4xlarge)

#### Matchmaking Service (50 instances)
- **Queue size**: 1M players
- **Matching rate**: 100k games/hour = 28 matches/sec
- **Computational load**: Minimal (just ZRANGEBYSCORE)
- **Horizontal scaling**: Add instances if queue latency >5s

#### Redis Cluster (32 shards)
- **Throughput**: 4.2k actions/sec
- **Memory**: 32GB per shard = 1TB total
- **Operations per shard**: 131 ops/sec (manageable)

#### PostgreSQL (6 nodes)
- **Writes**: 4.2k actions/sec + match results
- **Reads**: 1k RPS (player stats)
- **Storage**: 1TB (match history + actions)

### Optimization Strategies

**State Caching:**
```
Instead of:
- Query PostgreSQL for each game state request
- Latency: 100ms+

Better:
- Keep hot state in Redis
- Update on every action
- Sync to PostgreSQL asynchronously (every 10s batch)
- Latency: <5ms

Trade-off: Lose 10s of data on Redis crash (acceptable)
```

**Action Batching:**
```
Instead of:
- Sync each action to PostgreSQL immediately
- 4.2k SQL writes/sec (expensive)

Better:
- Buffer actions in Redis stream
- Batch write to PostgreSQL every 10s
- 42k actions batched into 42 SQL writes
- 100x reduction in DB load
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Mitigation

| Failure | Impact | Detection | Recovery |
|---------|--------|-----------|----------|
| **Redis Shard Down** | 1/32 games unavailable | Heartbeat timeout <5s | Failover replica takes over |
| **Game Service Crash** | Players get disconnected | Connection drop | Client auto-reconnect, game state in Redis |
| **PostgreSQL Replica Lag** | Stale ratings | Lag monitor >1s | Route reads to primary |
| **Network Partition** | Split-brain game state | Quorum voting | Minority partition read-only |
| **Action Duplication** | Double action resolved | Sequence number check | Deduplicate by seq_number + player_id |
| **Player Disconnection** | Game stalls | No heartbeat 30s | Auto-concede after 2min inactivity |
| **Rating Calculation Error** | Unfair rating change | Sanity check ±50 rating | Manual correction or revert |

### Data Durability

| Component | Durability | RPO | RTO |
|-----------|-----------|-----|-----|
| **Game State (Redis)** | 99% (lose <1 min if crash) | <1 min | immediate (from replica) |
| **Action Log (PG)** | 99.9999% (async write) | <1 sec | <5 min (replay from backup) |
| **Player Ratings (PG)** | 99.99999% (sync replicas) | 0 | <5 min |

---

## 9. Monitoring & Observability

### Key Metrics Table

| Category | Metric | Threshold | Alert |
|----------|--------|-----------|-------|
| **Latency** | Action submit to ACK | <100ms p99 | >200ms for 1min |
| | State broadcast latency | <500ms p99 | >1s for 1min |
| | Matchmaking latency | <10s p99 | >30s for 5min |
| **Throughput** | Actions/sec | 4.2k | >5k (overload) |
| | New games/sec | 28 | >35 (overload) |
| | Concurrent games | 50k | >55k (capacity) |
| **Quality** | Match accuracy | >90% (rating ±100) | <85% |
| | Game completion rate | >95% | <90% for 1hour |
| **Availability** | Uptime | 99.9% | Consecutive 1min down |
| | Redis shard health | 100% | Any shard down |

---

## 10. Trade-offs & Alternatives

| Decision | Chosen | Alternative | Rationale |
|----------|--------|-------------|-----------|
| **Game State** | Redis (ephemeral) | PostgreSQL (durable) | Redis faster (5ms vs 100ms) |
| **Action Persistence** | Async to PostgreSQL | Sync immediate | Async reduces DB load 100x |
| **Matchmaking** | ELO-based | Random | ELO: fair; Random: faster |
| **State Sync** | WebSocket broadcast | Polling | WebSocket: real-time; Polling: slower |
| **Rating System** | ELO | TrueSkill | ELO simpler; TrueSkill more accurate |
| **Turn-based** | Turn-based | Real-time | Turn-based: simpler logic; Real-time: faster-paced |

---

## 11. Summary

This multiplayer card game supports 1M concurrent players with <100ms action latency using in-memory Redis for game state, 100 stateless game service instances for action processing, and skill-based ELO matchmaking. The architecture uses async persistence to PostgreSQL for action logs and rating updates with 10s batching, maintaining strong consistency for game state via Redis replication (RF=3) and atomic Lua scripts. Scalability is achieved through horizontal scaling at every layer (50 matchmaking instances, 100 game servers, 32 Redis shards) with automatic failover and graceful player reconnection.

---

## 12. References

- "Designing a Multiplayer Game Server": https://www.gabrielgambetta.com/entity-synchronization.html
- "ELO Rating System": https://en.wikipedia.org/wiki/Elo_rating_system
- "Game Server Architecture": https://blog.blizzard.com/
- "Redis for Gaming": https://redis.io/docs/
- "State Synchronization in Multiplayer Games": https://engineering.fb.com/
- "Matchmaking in Competitive Gaming": https://www.battlenet.com/
- "WebSocket Performance": https://socket.io/docs/
- Designing Data-Intensive Applications (Kleppmann): https://dataintensive.dev/
