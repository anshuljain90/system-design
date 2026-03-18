# System Design: Discord (Real-Time Voice + Text Chat)

## 1. Requirements Clarification

### Functional Requirements (FRs)
1. Create servers (communities) and voice/text channels
2. Send text messages with formatting (markdown, mentions, embeds)
3. Real-time voice communication (peer-to-peer or group)
4. Screen sharing during voice calls
5. User presence (online/idle/do-not-disturb)
6. Voice activity detection (VAD) and noise suppression
7. Message reactions, pinned messages, edits
8. Roles and permissions per channel
9. Direct messages between users
10. Voice recording/playback archive

### Non-Functional Requirements (NFRs)
1. **Latency**: Text < 100ms P99, Voice < 150ms P99 (one-way)
2. **Availability**: 99.95% uptime
3. **Consistency**: Eventual consistency acceptable for presence; strong for messages
4. **Scale**: 150 million registered users, 10 million DAU concurrent
5. **Throughput**: 100k text RPS, 500k concurrent voice sessions
6. **Bandwidth**: 64 kbps per voice stream (Opus codec)
7. **Scalability**: Global deployment with regional data centers
8. **Audio Quality**: 48kHz stereo, Opus codec

### Out of Scope
- Video calls (requires RTC integration)
- Custom emoji upload/CDN
- Bot framework deep dive
- Moderation AI
- Advanced analytics

---

## 2. Back-of-the-Envelope Estimation

### Scale Metrics
- **Registered Users**: 150 million
- **DAU Concurrent**: 10 million
- **Text Messages/Day**: 5 billion
- **Voice Sessions**: 500k concurrent, avg 30 min duration
- **Text RPS**: 5B / 86,400s ≈ 57,900 RPS
- **Peak Text RPS**: 57,900 × 1.5 = 87k RPS
- **Servers**: ~50 million
- **Channels per Server**: avg 10
- **Members per Server**: avg 100

### Storage Estimation

**Message Storage** (90-day retention for free, unlimited for premium):
- 5 billion messages/day × 90 days = 450B messages for free tier
- Average message: 500 bytes
- Total: 450B × 500 bytes = 225 TB (free tier retention)
- With replication (3x): 675 TB
- Premium unlimited archive: ~50 PB (estimated)

**Voice Recording Archive** (if stored):
- 500k concurrent sessions × 30 min avg × 64 kbps = enormous data
- Typically not stored (audio transcoded in real-time)
- Optional feature: store on user request → S3

**User & Metadata**:
- 150M users × 10 KB each = 1.5 TB
- Servers, channels, roles: ~100 GB

### Bandwidth Estimation

**Inbound (Text)**:
- 87k RPS × 500 bytes = 43.5 MB/s

**Voice Streams**:
- 500k concurrent × 64 kbps inbound × 64 kbps outbound
- Inbound: 500k × 64k = 32 Gbps
- Outbound: multiplied by avg listeners/session (5-10 users) = 160-320 Gbps
- **Reality**: Peer-to-peer with SFU (Selective Forwarding Unit) for groups
  - Users send once (64 kbps up), receive N-1 streams (64 kbps × 4 = 256 kbps down for 5-person call)
  - Total: 500k × (64k + 256k) ≈ 160 Gbps

**Cache Requirements**:
- Active message cache (last 1K per channel): 50M channels × 1K msgs × 500 bytes = 25 TB
- User sessions/presence: 10M × 1 KB = 10 GB
- **Total**: 30-50 TB Redis cache

---

## 3. API Design

### REST Endpoints for Text

#### Server & Channel APIs
```
POST /api/v1/servers
  Request: { name, icon_url }
  Response: { server_id, owner_id, created_at }

GET /api/v1/servers/{server_id}
  Response: { server_id, name, channels: [...], roles: [...] }

POST /api/v1/servers/{server_id}/channels
  Request: { name, type: "text" | "voice", nsfw: false }
  Response: { channel_id, server_id, created_at }

GET /api/v1/channels/{channel_id}/messages?limit=50&before_id=
  Response: { messages: [...], has_more: boolean }
```

#### Message APIs
```
POST /api/v1/channels/{channel_id}/messages
  Request: { content, embeds?: [...], mentions?: [user_ids] }
  Response: { message_id, timestamp, author_id }

PUT /api/v1/messages/{message_id}
  Request: { content }
  Response: { message_id, edited_at }

DELETE /api/v1/messages/{message_id}
  Response: { deleted_at }

POST /api/v1/messages/{message_id}/reactions
  Request: { emoji }
  Response: { reactions: { emoji: count } }
```

#### Voice WebRTC Signaling
```
POST /api/v1/voice/channels/{channel_id}/join
  Request: { user_id }
  Response: { session_id, sfus: [{ sfu_id, region, endpoint }] }

POST /api/v1/voice/sessions/{session_id}/offer
  Request: { session_description_protocol, candidate_list }
  Response: { answer_sdp, ice_candidates: [...] }

POST /api/v1/voice/sessions/{session_id}/ice-candidate
  Request: { candidate }
  Response: { ack }

DELETE /api/v1/voice/sessions/{session_id}/leave
  Response: { left_at }
```

#### WebSocket Real-Time Events
```
WS /ws?token={jwt}
  Subscribe: { op: "subscribe", channel_id }
  Events:
    - message_create { message_id, content, author }
    - message_update { message_id, content, edited_at }
    - message_delete { message_id }
    - presence_update { user_id, status }
    - voice_state_update { user_id, channel_id, muted, deafened }
    - typing { user_id, channel_id }
```

---

## 4. Data Model / Schema Design

### Database Choice Justification
- **Primary Store**: PostgreSQL
  - Strong consistency for messages
  - ACID for critical operations
  - Full-text search integration
  - User, channel, role management

- **Cache**: Redis Cluster
  - Message cache (hot channels)
  - User presence/sessions
  - Voice session state
  - Rate limiting

- **Time-Series DB**: TimescaleDB for metrics

- **Search**: Elasticsearch for full-text message search

- **Object Storage**: S3 for user avatars, server icons, voice backups

### Schema Design

#### Users Table
```sql
CREATE TABLE users (
  user_id BIGINT PRIMARY KEY,
  username VARCHAR(100) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  avatar_url VARCHAR(512),
  avatar_hash VARCHAR(64),
  status VARCHAR(20) DEFAULT 'offline', -- online, idle, do_not_disturb, invisible
  custom_status VARCHAR(128),
  verified BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP
);

CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_status ON users(status);
```

#### Servers Table
```sql
CREATE TABLE servers (
  server_id BIGINT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  owner_id BIGINT NOT NULL REFERENCES users(user_id),
  icon_url VARCHAR(512),
  icon_hash VARCHAR(64),
  description TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP,
  FOREIGN KEY (owner_id) REFERENCES users(user_id)
);

CREATE INDEX idx_servers_owner ON servers(owner_id);
```

#### Channels Table
```sql
CREATE TABLE channels (
  channel_id BIGINT PRIMARY KEY,
  server_id BIGINT NOT NULL REFERENCES servers(server_id),
  name VARCHAR(100) NOT NULL,
  type VARCHAR(20) NOT NULL, -- 'text' or 'voice'
  position INT DEFAULT 0, -- order in sidebar
  nsfw BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(server_id, name),
  FOREIGN KEY (server_id) REFERENCES servers(server_id)
);

CREATE INDEX idx_channels_server ON channels(server_id);
CREATE INDEX idx_channels_type ON channels(type);
```

#### Text Messages Table (Partitioned)
```sql
CREATE TABLE text_messages (
  message_id BIGINT PRIMARY KEY,
  channel_id BIGINT NOT NULL REFERENCES channels(channel_id),
  author_id BIGINT NOT NULL REFERENCES users(user_id),
  content TEXT NOT NULL,
  edited_at TIMESTAMP,
  deleted_at TIMESTAMP,
  created_at TIMESTAMP NOT NULL,
  embeds JSONB, -- array of embed objects
  mentions BIGINT[], -- array of user IDs mentioned
  FOREIGN KEY (channel_id) REFERENCES channels(channel_id),
  FOREIGN KEY (author_id) REFERENCES users(user_id)
) PARTITION BY RANGE (created_at);

CREATE TABLE text_messages_2026_01 PARTITION OF text_messages
  FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');

CREATE INDEX idx_text_messages_channel_created ON text_messages(channel_id, created_at DESC);
```

#### Voice Sessions Table
```sql
CREATE TABLE voice_sessions (
  session_id BIGINT PRIMARY KEY,
  channel_id BIGINT NOT NULL REFERENCES channels(channel_id),
  user_id BIGINT NOT NULL REFERENCES users(user_id),
  sfu_id VARCHAR(64) NOT NULL, -- SFU instance ID
  joined_at TIMESTAMP DEFAULT NOW(),
  left_at TIMESTAMP,
  duration_seconds INT,
  muted BOOLEAN DEFAULT false,
  deafened BOOLEAN DEFAULT false,
  FOREIGN KEY (channel_id) REFERENCES channels(channel_id),
  FOREIGN KEY (user_id) REFERENCES users(user_id)
);

CREATE INDEX idx_voice_sessions_channel ON voice_sessions(channel_id);
CREATE INDEX idx_voice_sessions_user ON voice_sessions(user_id, joined_at DESC);
```

#### Message Reactions Table
```sql
CREATE TABLE text_message_reactions (
  reaction_id BIGINT PRIMARY KEY,
  message_id BIGINT NOT NULL REFERENCES text_messages(message_id),
  user_id BIGINT NOT NULL REFERENCES users(user_id),
  emoji VARCHAR(10) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(message_id, user_id, emoji)
);

CREATE INDEX idx_reactions_message ON text_message_reactions(message_id);
```

#### Server Membership Table
```sql
CREATE TABLE server_members (
  member_id BIGINT PRIMARY KEY,
  server_id BIGINT NOT NULL REFERENCES servers(server_id),
  user_id BIGINT NOT NULL REFERENCES users(user_id),
  roles BIGINT[], -- array of role IDs
  joined_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(server_id, user_id),
  FOREIGN KEY (server_id) REFERENCES servers(server_id),
  FOREIGN KEY (user_id) REFERENCES users(user_id)
);

CREATE INDEX idx_server_members_server ON server_members(server_id);
```

#### Roles Table
```sql
CREATE TABLE roles (
  role_id BIGINT PRIMARY KEY,
  server_id BIGINT NOT NULL REFERENCES servers(server_id),
  name VARCHAR(100) NOT NULL,
  permissions BIGINT, -- bitfield of permissions
  color INT,
  position INT,
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(server_id, name),
  FOREIGN KEY (server_id) REFERENCES servers(server_id)
);

CREATE INDEX idx_roles_server ON roles(server_id);
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌────────────────────────────────────────────────────────────────┐
│                     CLIENT LAYER                               │
│  Web (React), Desktop (Electron), Mobile (Native), Console     │
└──────────────────────────┬─────────────────────────────────────┘
                           │
        ┌──────────────────┴──────────────────┐
        ▼                                      ▼
┌──────────────────┐              ┌──────────────────────┐
│  WebSocket GW    │              │  REST API Gateway    │
│  (Text + Events) │              │  (HTTP, GraphQL)     │
└────────┬─────────┘              └──────────┬───────────┘
         │                                   │
         └──────────────┬────────────────────┘
                        ▼
        ┌───────────────────────────────────────┐
        │    Message & State Services Layer      │
        ├───────────────────────────────────────┤
        │ • Message Service (text)               │
        │ • Voice Signaling Service (WebRTC)     │
        │ • Presence Service                     │
        │ • Server/Channel Service               │
        │ • Permission Service                   │
        │ • User Service                         │
        └──────────────┬────────────────────────┘
                       │
      ┌────────────────┼────────────────┐
      │                │                │
      ▼                ▼                ▼
   ┌────────┐    ┌──────────┐     ┌───────────┐
   │Database│    │ Cache    │     │   SFU     │
   │Postgres│    │ Redis    │     │ Cluster   │
   │        │    │ Cluster  │     │(Voice)    │
   └────────┘    └──────────┘     └───────────┘
      │               │                 │
      └───────────────┼─────────────────┘
                      │
            ┌─────────┴─────────┐
            │                   │
            ▼                   ▼
        ┌────────┐         ┌──────────┐
        │ Kafka  │         │   S3     │
        │ Queue  │         │ (Files)  │
        └────────┘         └──────────┘
```

### Component Table

| Component | Technology | Purpose | Instances/Capacity |
|-----------|-----------|---------|-------------------|
| **WebSocket Gateway** | Node.js, Socket.io | Real-time text/events | 200+ servers |
| **REST API Gateway** | Nginx, AWS ALB | Request routing, rate limit | 50+ servers |
| **Message Service** | Go, gRPC | Text message CRUD | 40+ instances |
| **Voice Signaling Service** | Node.js | WebRTC negotiation | 50+ instances |
| **Presence Service** | Go | User online status | 20+ instances |
| **Permission Service** | Go | Role-based access control | 15+ instances |
| **SFU Cluster** | Janus, Medooze, or custom | Voice forwarding | 100+ per region |
| **Database** | PostgreSQL (RDS) | Primary data | Multi-AZ |
| **Cache** | Redis Cluster | Sessions, presence, messages | 100+ nodes |
| **Message Queue** | Kafka | Event streaming | 10+ brokers |
| **Search** | Elasticsearch | Full-text search | 15-node cluster |
| **Object Storage** | AWS S3 | User files, voice archives | Multi-region |

### Core Workflow & Sequence Diagram

**Workflow 1: User sends text message**

```mermaid
sequenceDiagram
    participant Client as User (Client)
    participant WS as WebSocket<br/>Gateway
    participant MsgSvc as Message<br/>Service
    participant Cache as Redis<br/>Cache
    participant DB as PostgreSQL
    participant Subscribers as Other<br/>Users

    Client->>WS: send_message(channel_id, content)<br/>[WS frame]
    activate WS
    WS->>MsgSvc: POST /messages (auth, channel_id, content)
    activate MsgSvc

    MsgSvc->>MsgSvc: Validate auth, check channel perms
    MsgSvc->>Cache: Check dedup key (idempotency)

    MsgSvc->>DB: INSERT text_message
    activate DB
    DB-->>MsgSvc: message_id, timestamp
    deactivate DB

    MsgSvc->>Cache: Cache message (channel:{id}:messages)
    MsgSvc->>Cache: SET dedup_key

    MsgSvc-->>WS: { message_id, timestamp, status: "sent" }
    deactivate MsgSvc

    WS-->>Client: ACK { message_id }<br/>[WS]
    deactivate WS

    par Broadcast & async
        WS->>Cache: Get channel subscribers
        Cache-->>WS: [user_ids]

        loop For each subscriber
            WS->>Subscribers: message_create event<br/>{ message_id, content, author }<br/>[WS broadcast]
            activate Subscribers
            Subscribers-->>Subscribers: Render new message
            deactivate Subscribers
        end

        MsgSvc->>Kafka: Emit message.created event
    end
```

**Workflow 2: User joins voice channel**

```mermaid
sequenceDiagram
    participant Client as User (Client<br/>with WebRTC)
    participant VS as Voice Signaling<br/>Service
    participant SFU as SFU<br/>(Selective<br/>Forwarder)
    participant Cache as Redis<br/>Cache
    participant DB as PostgreSQL
    participant Subscribers as Other<br/>Voice Users

    Client->>VS: POST /voice/channels/{id}/join
    activate VS

    VS->>Cache: Get active voice sessions in channel
    Cache-->>VS: [session_ids]

    VS->>Cache: GET available SFU (region: us-east)
    Cache-->>VS: { sfu_id, endpoint: sfu1.discord.io:5000 }

    VS->>DB: INSERT voice_session (user_id, channel_id, sfu_id)
    activate DB
    DB-->>VS: session_id
    deactivate DB

    VS->>Cache: SET voice_session (session_id, sfu_id)

    VS-->>Client: { session_id, endpoint, sfus: [...] }
    deactivate VS

    Client->>SFU: WebRTC SDP offer (over DTLS)
    activate SFU
    SFU-->>Client: SDP answer + ICE candidates
    deactivate SFU

    Client->>SFU: Send media stream (Opus 48kHz)

    par Broadcast presence
        VS->>Cache: Notify subscribers of voice_state_update
        Cache->>Subscribers: { user_id, channel_id, joined }
        activate Subscribers
        Subscribers-->>Subscribers: Update UI (user in voice)
        deactivate Subscribers

        VS->>Cache: Add user to channel voice list
    end

    par SFU forwarding
        SFU->>SFU: Decode Opus audio
        SFU->>Subscribers: Re-encode & forward to other peers
    end
```

**Step-by-Step Workflow for Text Message**:

1. **Client sends message** via WebSocket with `send_message(channel_id, content, idempotency_key)`
2. **WebSocket Gateway** authenticates user and forwards to Message Service
3. **Message Service** validates:
   - User is authenticated
   - User has permission to post in channel
   - Content < 2000 characters
   - Check dedup key in Redis
4. **Insert to Database**: Atomic INSERT with database-assigned timestamp
5. **Cache message**: Store in Redis for instant subsequent loads
6. **Return to client**: Send ACK with message_id and timestamp
7. **Broadcast**: Query Redis for all subscribers to that channel
8. **Deliver to peers**: Send `message_create` event via WebSocket to all subscribers
9. **Async processing**: Publish to Kafka for search indexing, notifications, analytics

**Step-by-Step Workflow for Voice Join**:

1. **Client calls** `POST /voice/channels/{id}/join` with JWT
2. **Voice Signaling Service** finds nearest SFU server in user's region
3. **Insert to database**: Record voice_session (user_id, channel_id, sfu_id, joined_at)
4. **Query active peers**: Get list of other users in voice channel from Redis
5. **Return SFU endpoint** to client with list of peer session IDs
6. **Client initiates WebRTC**: Sends SDP offer to SFU server
7. **SFU accepts**: Returns SDP answer + ICE candidates, begins listening for media
8. **Client sends audio**: Opus-encoded stream to SFU over DTLS
9. **SFU forwards**: Decodes and re-encodes audio, sends to each active peer
10. **Broadcast presence**: WebSocket sends `voice_state_update` to all users in server
11. **UI updates**: Other users see this user is now in voice channel

---

## 6. Deep Dive: Critical Components

### A. Voice over IP (VoIP) - SFU Architecture

| Aspect | Challenge | Solution |
|--------|-----------|----------|
| **Real-Time Latency** | P99 one-way < 150ms across globe | Regional SFU clusters, CDN-like endpoints, optimized Opus encoding |
| **Bandwidth Efficiency** | 500k concurrent × 64 kbps = massive | Selective Forwarding Unit (SFU) instead of MCU; peer-to-peer for 2 users |
| **Audio Quality** | Maintain intelligibility at low bitrate | Opus codec (IETF standard), 64 kbps sweet spot, adaptive bitrate |
| **Noise Suppression** | Background noise degrades UX | Client-side VAD (voice activity detection), noise cancellation, echo cancellation |
| **Dropped Packets** | Network drops cause audio artifacts | FEC (forward error correction), packet redundancy, jitter buffer |
| **Codec Negotiation** | Clients may support different codecs | Offer Opus primary, fall back to PCM; handle via SDP |
| **Scalability per SFU** | Single SFU can handle ~500 concurrent users | Deploy 100+ SFU per region, load balance by channel |

**SFU Architecture**:
```
┌─────────────────────────────────────────────┐
│         SFU (Selective Forwarder)            │
├─────────────────────────────────────────────┤
│ Incoming Media (RTP/SRTP)                   │
│  ├─ User A: 64 kbps Opus                    │
│  ├─ User B: 64 kbps Opus                    │
│  ├─ User C: 64 kbps Opus                    │
│  └─ ...                                      │
│                                              │
│ Outgoing Media (RTP/SRTP)                   │
│  ├─ To User A: [B, C, D, ...] mixed         │
│  ├─ To User B: [A, C, D, ...] mixed         │
│  ├─ To User C: [A, B, D, ...] mixed         │
│  └─ ...                                      │
│                                              │
│ Control Plane                                │
│  ├─ DTLS-SRTP for encryption                │
│  ├─ RTCP for quality reporting               │
│  └─ Jitter buffer, FEC, PLC                  │
└─────────────────────────────────────────────┘
```

**Deployment Strategy**:
- **Regional SFU Clusters**: US-East, US-West, EU, APAC, Brazil, India
- **Each region**: 10-20 SFU instances per cluster
- **Per SFU**: ~500 concurrent users max
- **Load balancing**: Route users to nearest SFU by latency (via Anycast or GeoDNS)
- **Failover**: If SFU fails, drain users to neighboring SFU (causes brief reconnect)

### B. Message Consistency & Ordering

| Aspect | Challenge | Solution |
|--------|-----------|----------|
| **Ordering** | Users expect message sequence | Database assigned timestamp, client-side sequence validation |
| **Edit/Delete** | Must reflect immediately for all users | Version field, broadcast edit event, client diff merge |
| **Mentions** | Ensure mention notifications fire | Scan content for @username, insert into mentions array, trigger notification |
| **Thread Replies** | Maintain parent-child relationships | parent_message_id FK, query replies separately, denormalize count |
| **Deleted Messages** | Preserve thread integrity | Soft delete (set deleted_at), return { message_id, deleted: true } to UI |

**Implementation**:
```sql
-- Message edit/delete handling
UPDATE text_messages
SET content = $1, edited_at = NOW(), version = version + 1
WHERE message_id = $2 AND author_id = $3
RETURNING message_id, version, edited_at;

-- Broadcast edit event with new version
-- Clients: if msg.id == edited_msg.id then update; else ignore (stale)
```

### C. Presence & Typing Indicators

| Aspect | Challenge | Solution |
|--------|-----------|----------|
| **Presence Flapping** | User appears offline/online repeatedly | Heartbeat mechanism (every 30s), expiring Redis key (2 min TTL) |
| **Scaling Presence** | 10M users, 100+ servers each → massive subscription | Only track presence for servers user is in, use Redis pub/sub per server |
| **Typing Indicators** | Broadcast "X is typing" to channel | Ephemeral event, 3-sec visibility, clear on message send |
| **Status Message** | Custom status text with emoji | Store in user_profile, update infrequently (< 1/min) |
| **Inactive Cleanup** | Remove stale presence entries | Periodic cleanup job, use Redis SCAN + TTL |

**Redis Presence Schema**:
```
presence:{server_id}:{user_id} = "online|idle|do_not_disturb|offline"
  TTL: 2 minutes (auto-expire)

typing:{channel_id}:{user_id}
  TTL: 3 seconds (auto-clear)

user_status:{user_id} = "I'm gaming 🎮"
  TTL: None (persistent)
```

**Broadcast on Presence Change**:
```
Server has 100 members subscribed to voice
User A comes online → Redis sets presence key
→ Pub/Sub publishes to server:123:presence channel
→ All 100 members receive "user_a is online" event
→ Each client updates UI (show user in member list)
```

---

## 7. Scalability & Performance

### Per-Layer Scaling

#### Voice (SFU) Layer
- **Scaling metric**: 500 concurrent users per SFU instance
- **500k concurrent sessions** → 1000 SFU instances globally
- **Distribution**:
  - NA: 300 SFU
  - EU: 200 SFU
  - APAC: 200 SFU
  - Others: 300 SFU

- **Scaling trigger**: If avg SFU load > 80%, spin up new instances
- **Failover**: Graceful shutdown (drain) when scaling down

#### Message Service (Text)
- **Throughput**: 3000-4000 RPS per instance
- **87k peak RPS** → 25-30 instances
- **Auto-scale**: Kubernetes HPA based on CPU/latency

#### WebSocket Gateway
- **Connections per instance**: 50k connections × 8 GB RAM limit
- **10M concurrent** → 200 instances
- **Message fanout**: Batch delivery in 10ms windows (reduce context switching)

#### Database (PostgreSQL)
- **Write capacity**: ~5000 TPS for message inserts
- **Partitioning**: By date (monthly) for messages table
- **Sharding**: Not needed (messages append-only, reads cache-hit)
- **Replication**: 3 read replicas, < 100ms lag
- **Capacity**: 64 vCPU, 256 GB RAM, 2 TB SSD

#### Redis Cache
- **Cluster**: 100+ nodes, 3-region replication
- **Per-node**: 64 GB memory, 100k ops/sec
- **Keyspace**: Partition by server_id (consistent hashing)
- **Eviction**: LRU for message cache, persist for sessions

### Query Optimization

```sql
-- Fetch 50 recent messages (cache hits 70% of time)
SELECT message_id, content, author_id, created_at, embeds
FROM text_messages
WHERE channel_id = $1 AND deleted_at IS NULL
ORDER BY created_at DESC LIMIT 50;
-- Index: idx_text_messages_channel_created

-- Find user's servers
SELECT server_id FROM server_members
WHERE user_id = $1
ORDER BY joined_at DESC;
-- Index on user_id

-- Voice sessions in channel (real-time query)
SELECT user_id, muted, deafened FROM voice_sessions
WHERE channel_id = $1 AND left_at IS NULL;
-- Serve from Redis cache (channel:{id}:voice_users)
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Failure | Impact | Detection | Recovery |
|---------|--------|-----------|----------|
| **SFU Down** | Voice call drops for ~200 users | Connection fails | Graceful reconnect, clients failover to next SFU |
| **Message Service Crash** | Cannot post messages | Health check fails | Restart service, replay from Kafka |
| **Database Down** | Cannot write new messages | Connection pool exhausts | Read-only cache mode, queue writes, failover to replica |
| **Redis Down** | Slow message load, presence delay | Cache miss spike | Multi-AZ replication, fallback to DB (slower) |
| **WebSocket Gateway Down** | 50k users disconnected | Connection drop spike | Reconnect to alternate gateway, buffered messages |
| **Kafka Down** | No async processing (search lag) | Producer errors | Queue in-process, retry when available |
| **Network Partition** | Split-brain risk | Latency spike, request timeouts | Prefer write consistency, read from local replica |

### Durability & Availability

**Message Durability**:
- Write-ahead logging (WAL) on PostgreSQL
- Synchronous replication to 2 followers before ACK
- Backup: Automated snapshots every 6 hours, cross-region copy

**Voice Session State**:
- Stored in Redis (not critical; user can reconnect)
- Logged to database for analytics

**Availability Targets**:
- **Text messaging**: 99.95% uptime (< 22 min downtime/month)
- **Voice**: 99.9% uptime (users can reconnect quickly)
- **Multi-region failover**: < 30s to detect primary region failure
- **RTO (Recovery Time Objective)**: < 2 minutes
- **RPO (Recovery Point Objective)**: < 1 minute

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Type | Target | Tool |
|--------|------|--------|------|
| **Text Message Latency** (P99) | Latency | < 100ms | DataDog |
| **Voice One-Way Latency** (P99) | Latency | < 150ms | Janus/SFU metrics |
| **WebSocket Connected Users** | Gauge | 10M | Prometheus |
| **Message RPS** | Throughput | 87k peak | DataDog |
| **Voice Sessions Concurrent** | Gauge | 500k | Prometheus |
| **SFU CPU per instance** | % | < 70% | Prometheus |
| **Audio Quality (MOS)** | Score | > 4.0 | Custom metrics |
| **Presence Update Latency** | Latency | < 500ms | DataDog |
| **Error Rate (5xx)** | % | < 0.05% | DataDog |
| **Cache Hit Ratio** | % | > 75% | Redis metrics |
| **Database Replication Lag** | Latency | < 100ms | PostgreSQL monitoring |

### Logging & Tracing

**Structured Logs** (ELK Stack):
```json
{
  "timestamp": "2026-03-17T14:23:45Z",
  "level": "INFO",
  "service": "message-service",
  "user_id": "user_123",
  "channel_id": "ch_456",
  "message_id": "msg_789",
  "action": "message_created",
  "duration_ms": 45,
  "trace_id": "abc-def-ghi"
}
```

**Voice Metrics** (WebRTC Stats):
- Inbound audio bitrate, packet loss, jitter
- Outbound audio bitrate, RTT (round-trip time)
- MOS (Mean Opinion Score) calculation
- Sample every 1 second during call

**Alerts**:
- Text latency P99 > 100ms for 2 min
- Voice latency P99 > 150ms for 1 min
- Error rate > 0.1% for 2 min
- SFU CPU > 80% for 5 min
- Cache hit ratio < 60% for 10 min

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Alternative | Trade-off |
|----------|--------|-------------|-----------|
| **Voice Architecture** | SFU (Selective Forwarder) | MCU (Mixer), P2P mesh | SFU scales better; MCU has lower latency but centralizes; P2P can't scale >8 users |
| **Audio Codec** | Opus | AAC, PCM | Opus most efficient (48kHz, VBR); PCM uncompressed (high bandwidth); AAC less optimal for speech |
| **Message Storage** | PostgreSQL partitioned | DynamoDB, MongoDB | SQL better for consistency + querying; DynamoDB cost-prohibitive; Mongo less durable |
| **Cache Layer** | Redis Cluster | Memcached, local in-memory | Redis has persistence + data structures; Memcached simpler; local can't share across instances |
| **Real-Time** | WebSocket | Polling, gRPC streaming | WebSocket best for bidirectional; polling inefficient; gRPC+streaming overkill |
| **Presence Sync** | Redis Pub/Sub | Kafka, direct unicast | Pub/Sub low-latency; Kafka adds complexity; unicast doesn't scale |
| **File Storage** | S3 | GCS, local | S3 dominant; GCS/Blob equivalent; local unreliable |
| **Search** | Elasticsearch | Postgres FTS, Solr | ES scales; Postgres simpler; Solr older |

---

## 11. Summary

Discord's architecture separates **text messaging** (PostgreSQL + WebSocket) from **voice** (SFU cluster + WebRTC), allowing independent scaling. Text achieves < 100ms latency through caching (70%+ hit ratio) and efficient database partitioning, while voice maintains < 150ms one-way latency via regional SFU endpoints and Opus codec optimization. The system scales to 10 million concurrent users by deploying 200+ WebSocket gateways, 1000+ voice SFU instances, and 100+ Redis cache nodes across 5 global regions. **Reliability** is ensured through multi-AZ database replication, graceful SFU failover, and Redis persistence. **Observability** via distributed tracing and voice metrics tracking (MOS scores, jitter) enables rapid issue detection.

---

## 12. References

- [WebRTC SFU Explained](https://webrtchacks.com/sfu-select-forwarding-unit/)
- [Opus Audio Codec Specification](https://tools.ietf.org/html/rfc6716)
- [Building Discord Voice](https://discord.engineering/) - Discord Engineering Blog
- [PostgreSQL Partitioning Guide](https://www.postgresql.org/docs/current/ddl-partitioning.html)
- [Redis Cluster Tutorial](https://redis.io/topics/cluster-tutorial)
- [Designing Data-Intensive Applications (DDIA)](https://dataintensive.net/) - Martin Kleppmann
- [WebRTC in the Real World](https://www.webrtcbook.com/)
- [Latency Numbers Every Programmer Should Know](https://gist.github.com/jboner/2841771)
