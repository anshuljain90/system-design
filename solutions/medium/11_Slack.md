# System Design: Slack (Enterprise Messaging & Channels)

## 1. Requirements Clarification

### Functional Requirements (FRs)
1. Users can create/join workspaces (teams)
2. Create and manage channels (public/private)
3. Send direct messages (DMs) between users
4. Send messages with text, images, files, links, emoji reactions
5. Message search and history
6. User presence (online/offline/away status)
7. Notifications for new messages
8. Thread replies to organize conversations
9. User profiles with avatars and status
10. Permission management (channel access control)

### Non-Functional Requirements (NFRs)
1. **Latency**: Message delivery < 100ms (P99)
2. **Availability**: 99.99% uptime (4 nines)
3. **Consistency**: Strong consistency for message ordering
4. **Scale**: 15 million DAU, 10 billion messages/day
5. **Throughput**: 115k RPS peak (messages, presence, reactions)
6. **Storage**: 10TB+ for message history (30-year retention)
7. **Real-time**: WebSocket support for live updates
8. **Scalability**: Horizontal scaling across regions

### Out of Scope
- Video calling (separate system)
- Advanced analytics
- Workflow automation/apps
- Integration marketplace
- Mobile app details (API-driven)

---

## 2. Back-of-the-Envelope Estimation

### Scale Metrics
- **DAU**: 15 million users
- **Concurrently Active Users**: 15M * 20% = 3 million
- **Messages per Day**: 10 billion
- **Average RPS**: 10B / 86,400s ≈ 115,740 RPS
- **Peak RPS**: 115,740 * 2 = 231,480 RPS
- **Channels per Workspace**: 50-500 (avg 150)
- **Workspaces**: ~10 million
- **Users per Workspace**: 5-500 (avg 100)

### Storage Estimation
**Message Storage** (30-year retention):
- 10 billion messages/day × 365 days × 30 years = 109.5 trillion messages
- Average message size: 1KB (text) + 5KB (metadata/indexing) = 6KB
- Total: 109.5T × 6KB ≈ **657 PB** (practical limit: 10-20 years = ~20-40 PB)
- With replication (3x): ~60 PB

**File Storage**:
- 5% of messages have attachments: 500B attachments/day
- Average file size: 5MB
- Daily: 500B × 5MB = 2.5 EB/day (unrealistic)
- Practical: Images/files max 10MB, ~2% attach per message = 200B files/day
- Daily: 200B × 3MB = 600 PB/day → ~20 PB/year

**User & Metadata**:
- 15M users × 5KB each = 75 GB
- Channels, workspaces, permissions: ~200 GB
- **Total metadata**: ~300 GB

### Bandwidth Estimation
**Inbound (writes)**:
- 115k RPS × 6KB average = 690 MB/s
- Peak: 231k RPS × 6KB = 1.4 GB/s

**Outbound (reads/subscriptions)**:
- 3M active users × 10 channels subscribed = 30M subscriptions
- Activity: 3 messages/min across subscriptions = 30M × 3 = 90M message deliveries/min
- 90M/60 = 1.5M reads/sec × 6KB = 9 GB/s (highly multiplexed; mitigated by batching)

### Cache Estimation
**Hot Messages** (last 5K messages per active channel):
- 30M channels (10M workspaces × 3 active) × 5K messages × 6KB = 900 TB
- Keep top 10% in cache: 90 TB

**User Sessions/Presence**:
- 3M active × 500 bytes = 1.5 GB

**Message Metadata (indexes)**:
- 10 billion messages × 500 bytes indexing = 5 TB

**Total Cache**: ~100-150 TB (Redis cluster)

---

## 3. API Design

### REST Endpoints

#### Workspace APIs
```
POST /api/v1/workspaces
  Request: { name, email, plan }
  Response: { workspace_id, created_at }

GET /api/v1/workspaces/{workspace_id}
  Response: { workspace_id, name, members_count, channels_count }

GET /api/v1/workspaces/{workspace_id}/members
  Response: [{ user_id, name, email, role, joined_at }]

POST /api/v1/workspaces/{workspace_id}/members
  Request: { user_email, role }
  Response: { user_id, invited_at }
```

#### Channel APIs
```
POST /api/v1/channels
  Request: { workspace_id, name, is_private, description }
  Response: { channel_id, created_at, created_by }

GET /api/v1/channels/{channel_id}
  Response: { channel_id, name, is_private, members, created_at }

GET /api/v1/channels/{channel_id}/messages?limit=50&offset=0
  Response: { messages: [{ msg_id, text, author, timestamp, attachments }], has_more }

POST /api/v1/channels/{channel_id}/members
  Request: { user_id }
  Response: { channel_id, user_id, added_at }
```

#### Message APIs
```
POST /api/v1/channels/{channel_id}/messages
  Request: { text, thread_parent_id?, attachments?: [file_ids] }
  Response: { message_id, timestamp, author_id, status: "pending" }

GET /api/v1/messages/{message_id}
  Response: { message_id, text, author, timestamp, reactions, edited_at }

PUT /api/v1/messages/{message_id}
  Request: { text }
  Response: { message_id, edited_at }

DELETE /api/v1/messages/{message_id}
  Response: { message_id, deleted_at }

POST /api/v1/messages/{message_id}/reactions
  Request: { emoji }
  Response: { message_id, reactions: { emoji: count } }
```

#### Direct Message APIs
```
POST /api/v1/dm/{user_id}/messages
  Request: { text, attachments?: [file_ids] }
  Response: { message_id, timestamp, dm_channel_id }

GET /api/v1/dm/{user_id}/messages?limit=50
  Response: { messages: [...], dm_channel_id }
```

#### User Presence & Status
```
PUT /api/v1/users/me/presence
  Request: { status: "online" | "away" | "offline" }
  Response: { user_id, status, updated_at }

GET /api/v1/users/{user_id}/presence
  Response: { user_id, status, last_active_at }
```

#### Search API
```
GET /api/v1/search?q=&channel_id=&from_date=&to_date=
  Response: { results: [{ message_id, preview, channel, timestamp }], total }
```

---

## 4. Data Model / Schema Design

### Database Choice Justification
- **Primary Store**: PostgreSQL (message content, user data, channels)
  - Strong consistency for message ordering
  - ACID transactions for critical operations
  - Full-text search support
  - Established disaster recovery

- **Time-Series DB**: TimescaleDB (on PostgreSQL) for analytics/metrics

- **Cache Layer**: Redis cluster for:
  - Active message cache
  - User presence
  - Session storage
  - Message deduplication

- **Search Engine**: Elasticsearch for message full-text search

- **Object Storage**: S3 for file attachments (images, files)

### Schema Design

#### Users Table
```sql
CREATE TABLE users (
  user_id BIGINT PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  username VARCHAR(100) UNIQUE NOT NULL,
  full_name VARCHAR(255),
  avatar_url VARCHAR(512),
  status VARCHAR(20) DEFAULT 'offline', -- online, away, offline
  status_text VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  is_active BOOLEAN DEFAULT true
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);
```

#### Workspaces Table
```sql
CREATE TABLE workspaces (
  workspace_id BIGINT PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  owner_id BIGINT NOT NULL REFERENCES users(user_id),
  description TEXT,
  icon_url VARCHAR(512),
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP,
  is_archived BOOLEAN DEFAULT false,
  FOREIGN KEY (owner_id) REFERENCES users(user_id)
);

CREATE INDEX idx_workspaces_owner ON workspaces(owner_id);
```

#### Channels Table
```sql
CREATE TABLE channels (
  channel_id BIGINT PRIMARY KEY,
  workspace_id BIGINT NOT NULL REFERENCES workspaces(workspace_id),
  name VARCHAR(255) NOT NULL,
  description TEXT,
  is_private BOOLEAN DEFAULT false,
  creator_id BIGINT NOT NULL REFERENCES users(user_id),
  created_at TIMESTAMP DEFAULT NOW(),
  is_archived BOOLEAN DEFAULT false,
  UNIQUE(workspace_id, name)
);

CREATE INDEX idx_channels_workspace ON channels(workspace_id);
CREATE INDEX idx_channels_private ON channels(is_private);
```

#### Messages Table (Partitioned by Date)
```sql
CREATE TABLE messages (
  message_id BIGINT PRIMARY KEY,
  channel_id BIGINT NOT NULL,
  author_id BIGINT NOT NULL REFERENCES users(user_id),
  text TEXT,
  parent_message_id BIGINT, -- for threads
  created_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP,
  deleted_at TIMESTAMP,
  version INT DEFAULT 1,
  FOREIGN KEY (channel_id) REFERENCES channels(channel_id),
  FOREIGN KEY (parent_message_id) REFERENCES messages(message_id)
) PARTITION BY RANGE (created_at);

-- Partitions per month
CREATE TABLE messages_2026_01 PARTITION OF messages
  FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');

CREATE INDEX idx_messages_channel_created ON messages(channel_id, created_at DESC);
CREATE INDEX idx_messages_author ON messages(author_id, created_at DESC);
```

#### Attachments Table
```sql
CREATE TABLE attachments (
  attachment_id BIGINT PRIMARY KEY,
  message_id BIGINT NOT NULL REFERENCES messages(message_id),
  file_name VARCHAR(512),
  file_size BIGINT,
  mime_type VARCHAR(100),
  s3_key VARCHAR(512),
  uploaded_by BIGINT NOT NULL REFERENCES users(user_id),
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_attachments_message ON attachments(message_id);
```

#### Message Reactions Table
```sql
CREATE TABLE message_reactions (
  reaction_id BIGINT PRIMARY KEY,
  message_id BIGINT NOT NULL REFERENCES messages(message_id),
  user_id BIGINT NOT NULL REFERENCES users(user_id),
  emoji VARCHAR(10) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(message_id, user_id, emoji)
);

CREATE INDEX idx_reactions_message ON message_reactions(message_id);
```

#### Channel Membership Table
```sql
CREATE TABLE channel_members (
  channel_member_id BIGINT PRIMARY KEY,
  channel_id BIGINT NOT NULL REFERENCES channels(channel_id),
  user_id BIGINT NOT NULL REFERENCES users(user_id),
  role VARCHAR(50) DEFAULT 'member', -- owner, admin, member
  joined_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(channel_id, user_id)
);

CREATE INDEX idx_channel_members_user ON channel_members(user_id);
```

#### Workspace Membership Table
```sql
CREATE TABLE workspace_members (
  workspace_member_id BIGINT PRIMARY KEY,
  workspace_id BIGINT NOT NULL REFERENCES workspaces(workspace_id),
  user_id BIGINT NOT NULL REFERENCES users(user_id),
  role VARCHAR(50) DEFAULT 'member', -- owner, admin, member, guest
  joined_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(workspace_id, user_id)
);

CREATE INDEX idx_workspace_members_user ON workspace_members(user_id);
```

#### Direct Messages Table
```sql
CREATE TABLE dm_channels (
  dm_channel_id BIGINT PRIMARY KEY,
  user_id_1 BIGINT NOT NULL REFERENCES users(user_id),
  user_id_2 BIGINT NOT NULL REFERENCES users(user_id),
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(user_id_1, user_id_2),
  CHECK (user_id_1 < user_id_2)
);

CREATE TABLE dm_messages (
  message_id BIGINT PRIMARY KEY,
  dm_channel_id BIGINT NOT NULL REFERENCES dm_channels(dm_channel_id),
  from_user_id BIGINT NOT NULL REFERENCES users(user_id),
  text TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (dm_channel_id) REFERENCES dm_channels(dm_channel_id)
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_dm_messages_channel ON dm_messages(dm_channel_id, created_at DESC);
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────────────────┐
│                          CLIENT LAYER                               │
│  Web (React), Desktop (Electron), Mobile (Native/RN), CLI           │
└────────────────────┬────────────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       CDN & API GATEWAY                             │
│  CloudFlare CDN → AWS API Gateway / Nginx                           │
│  Rate limiting, SSL/TLS, DDoS protection                            │
└────────────────────┬────────────────────────────────────────────────┘
                     │
          ┌──────────┴──────────┐
          ▼                     ▼
    ┌──────────────┐      ┌──────────────┐
    │  WebSocket   │      │  HTTP/REST   │
    │  Gateway     │      │  Services    │
    │  (Real-time) │      │  (CRUD)      │
    └──────┬───────┘      └──────┬───────┘
           │                     │
           └──────────┬──────────┘
                      ▼
        ┌─────────────────────────────┐
        │   Microservices Layer       │
        ├─────────────────────────────┤
        │ • Message Service           │
        │ • Channel Service           │
        │ • User Service              │
        │ • Presence Service          │
        │ • Notification Service      │
        │ • File Service              │
        │ • Search Service            │
        │ • Auth Service              │
        └─────────────┬───────────────┘
                      │
        ┌─────────────┼─────────────┐
        │             │             │
        ▼             ▼             ▼
    ┌────────┐   ┌────────┐   ┌──────────┐
    │ Cache  │   │Database│   │Search    │
    │ Redis  │   │Postgres│   │Elastic   │
    │ Cluster│   │(RDS)   │   │Search    │
    └────────┘   └────────┘   └──────────┘
        │             │
        └─────────────┼────────────────┬──────────┐
                      │                │          │
                      ▼                ▼          ▼
                  ┌────────┐      ┌────────┐  ┌──────────┐
                  │Message │      │Analytic│  │  File    │
                  │Queue   │      │Queue   │  │ Storage  │
                  │Kafka   │      │Kafka   │  │(S3)      │
                  └────────┘      └────────┘  └──────────┘
```

### Component Table

| Component | Technology | Purpose | Instances |
|-----------|-----------|---------|-----------|
| **Web Frontend** | React, Redux | User interface | CDN |
| **WebSocket Gateway** | Node.js, Socket.io | Real-time messaging | 100+ |
| **API Gateway** | Nginx / AWS ALB | Request routing, rate limiting | 50+ |
| **Message Service** | Spring Boot / Go | Message CRUD, posting | 30+ |
| **Channel Service** | Spring Boot / Go | Channel management | 15+ |
| **User Service** | Spring Boot / Go | User profiles, auth | 15+ |
| **Presence Service** | Node.js | User online status | 20+ |
| **Notification Service** | Spring Boot | Push notifications | 10+ |
| **File Service** | Python Flask | File upload/download | 10+ |
| **Search Service** | Elasticsearch | Full-text search | 10-node cluster |
| **Database** | PostgreSQL (RDS) | Primary data store | Multi-AZ |
| **Cache** | Redis Cluster | Hot data caching | 50+ nodes |
| **Message Queue** | Kafka | Event streaming | 10+ brokers |
| **Object Storage** | AWS S3 | File storage | Multi-region |
| **Monitoring** | Prometheus, Grafana | Metrics/observability | Centralized |

### Core Workflow & Sequence Diagram

**Workflow: User sends a message in a channel**

```mermaid
sequenceDiagram
    participant User as User (Client)
    participant Gateway as API Gateway<br/>(WebSocket)
    participant MsgSvc as Message<br/>Service
    participant Cache as Redis<br/>Cache
    participant DB as PostgreSQL
    participant KafkaQ as Kafka<br/>Queue
    participant Receiver as Other Users<br/>(WebSocket)

    User->>Gateway: sendMessage(channel_id, text)<br/>[WS frame]
    activate Gateway
    Gateway->>MsgSvc: POST /messages/send<br/>(token, channel_id, text)
    activate MsgSvc

    MsgSvc->>MsgSvc: Validate auth, check permissions
    MsgSvc->>Cache: Check deduplication key<br/>(idempotency)
    alt Duplicate detected
        MsgSvc-->>Gateway: Return cached msgId
    else New message
        MsgSvc->>DB: INSERT message row<br/>(atomic with timestamp)
        activate DB
        DB-->>MsgSvc: message_id, timestamp
        deactivate DB

        MsgSvc->>Cache: SET message cache<br/>(channel:{id}:messages)
        MsgSvc->>Cache: SET dedup_key<br/>(ttl: 1hr)

        MsgSvc->>KafkaQ: Emit message.created event<br/>(topic: channel-events)
        activate KafkaQ
        KafkaQ-->>MsgSvc: ACK
        deactivate KafkaQ

        MsgSvc-->>Gateway: { message_id, status: "sent" }
    end
    deactivate MsgSvc

    Gateway-->>User: ACK { message_id, timestamp }<br/>[WS frame]
    deactivate Gateway

    par Async processing
        MsgSvc->>Cache: Get subscribed users<br/>(channel:{id}:subscribers)
        Cache-->>MsgSvc: [user_ids]

        loop For each subscribed user
            MsgSvc->>Receiver: WS broadcast<br/>{ message_id, text, author }<br/>[to subscribed clients]
            activate Receiver
            Receiver-->>Receiver: Render message in UI
            deactivate Receiver
        end

        KafkaQ->>KafkaQ: Consumers: index_service,<br/>notification_service, analytics
    end
```

**Step-by-Step Workflow**:

1. **Client sends message**: User types message and clicks send. WebSocket client sends `sendMessage(channel_id, text, idempotency_key)` to API Gateway.

2. **Gateway receives message**: WebSocket gateway validates token and forwards request to Message Service.

3. **Message Service validates**:
   - Check user is authenticated
   - Check user has permission to post in channel
   - Check message length limits
   - Check deduplication key in Redis (idempotency)

4. **Insert to database**:
   - INSERT message row atomically with database-assigned timestamp
   - Return message_id, timestamp to client
   - Timestamp is source of truth for message ordering

5. **Update cache**:
   - Cache the message in Redis (latest messages for channel)
   - Store deduplication key to prevent retries (1-hour TTL)

6. **Emit event**: Publish `message.created` event to Kafka for async processing (search indexing, notifications, analytics)

7. **Return to client**: ACK message with message_id and timestamp. Client shows "sent" status.

8. **Broadcast to subscribers**:
   - Query Redis for active subscribers on that channel
   - Send message via WebSocket to all connected users in real-time
   - Each client receives and renders message

9. **Async processing**:
   - Search service consumes event, indexes in Elasticsearch
   - Notification service sends push notifications (if user is offline)
   - Analytics service records metrics

---

## 6. Deep Dive: Critical Components

### A. Real-Time Message Delivery (WebSocket Gateway)

| Aspect | Challenge | Solution |
|--------|-----------|----------|
| **Connection Management** | Managing 3M concurrent connections | Connection pooling, horizontal scaling (100+ gateways), sticky sessions for load balancer |
| **Message Broadcasting** | Broadcasting to potentially 100k users per channel | Redis pub/sub for efficient fanout, channel subscription tracking, batch delivery |
| **Latency** | P99 < 100ms end-to-end | Local caching, direct memory structures, minimal serialization (binary protocol), connection multiplexing |
| **Ordering** | Ensure messages arrive in sequence | Database timestamp as source of truth, idempotent inserts, client-side sequence validation |
| **Presence Updates** | Real-time online/offline status | Dedicated Presence Service, heartbeat mechanism (every 30s), expiring Redis keys |
| **Connection Failures** | Handle disconnects gracefully | Automatic reconnect with exponential backoff, message buffering in queue, delivery guarantee via message IDs |
| **Memory Overhead** | Each connection uses 10-50KB | Connection pooling, streaming protocols, aggressive garbage collection |

**Implementation Details**:
```
WebSocket Gateway (Node.js + Socket.io)
├── Connection Handler
│   ├── Authenticate user (verify JWT)
│   ├── Track user_id → connection_id mapping in Redis
│   ├── Subscribe to user's channel rooms
│   └── Set presence = online
├── Message Router
│   ├── Receive message from Message Service (via callback queue)
│   ├── Check who subscribed to channel_id
│   ├── Emit to subscribed clients in batches
│   └── Track delivery status
├── Presence Manager
│   ├── Heartbeat receiver (user sends every 30s)
│   ├── Update Redis presence key (expiry: 2 min)
│   ├── Broadcast presence.changed events
│   └── Cleanup stale connections
└── Error Handler
    ├── Catch connection drops
    ├── Buffer messages for 5 minutes
    └── Notify client on reconnect
```

### B. Message Ordering & Consistency

| Aspect | Challenge | Solution |
|--------|-----------|----------|
| **Distributed Ordering** | Multiple writes across regions, need consistent ordering | Single leader database with replication lag handling, logical clocks (version vectors) for out-of-order writes |
| **Edit/Delete Messages** | Ensure edit visibility after eventual consistency | Version field on messages, client caches latest version, CAS (compare-and-swap) for edits |
| **Thread Replies** | Maintain parent-child relationships | parent_message_id foreign key, denormalize parent in replies for easy fetching |
| **Duplicate Detection** | Same message posted twice | Idempotency keys stored in Redis, dedup at application level |
| **Strong Consistency** | Users expect real-time updates | Leader-follower replication, read-from-leader for critical operations |

**Implementation Strategy**:
- **Write Path**: Always write to single PostgreSQL leader (single region write, multi-region read replicas)
- **Read Path**: Read from replicas when staleness acceptable (< 100ms), read from leader for user's own messages
- **Ordering Guarantee**: Use database `created_at` as immutable ordering key, increment `version` on edits
- **Deduplication**: Check Redis `dedup:{user_id}:{message_hash}` before INSERT

### C. Scalable Search & Analytics

| Aspect | Challenge | Solution |
|--------|-----------|----------|
| **Full-Text Search** | Searching 10B+ messages, complex queries (from_date, author, keywords) | Elasticsearch (sharded by channel_id), refresh interval 5s, retention by index age |
| **Indexing Pipeline** | Lag between message insertion and searchability | Kafka → Search Service consumers, parallel indexing, batch writes to ES |
| **Query Performance** | 10B documents need sub-second queries | ES field mappings (channel_id keyword, text analyzed), query DSL optimization, aggregation caching |
| **Storage Cost** | ES uses 2-3x storage vs raw data | Index only necessary fields (text, author, timestamp, channel), compress payloads, rollover old indices |
| **Multi-Tenancy** | Workspace isolation in search | Index per workspace (or field-level filtering), tenant_id in every document |

**Index Schema**:
```json
{
  "mappings": {
    "properties": {
      "message_id": { "type": "keyword" },
      "channel_id": { "type": "keyword" },
      "workspace_id": { "type": "keyword" },
      "author_id": { "type": "keyword" },
      "text": { "type": "text", "analyzer": "standard" },
      "created_at": { "type": "date" },
      "updated_at": { "type": "date" }
    }
  }
}
```

---

## 7. Scalability & Performance

### Per-Layer Scaling

#### Message Service (Stateless)
- **Horizontal Scaling**: Add/remove instances based on CPU/latency metrics
- **Target**: 2000-3000 RPS per instance → 60-100 instances for 115k RPS
- **Auto-scaling**: Scale up when P95 latency > 50ms, down when < 30ms
- **Load Balancing**: Round-robin with health checks (Kubernetes or AWS ALB)

#### Database (PostgreSQL)
- **Write Scaling**: Single-leader multi-follower architecture
  - Primary: Handles all writes
  - Followers: Read replicas for message history queries
  - Replication lag: < 100ms

- **Read Scaling**:
  - Cache hot messages in Redis (20% of queries hit cache)
  - Distribute reads across 5-10 read replicas per region
  - Read from leader only for user's own writes

- **Write Optimization**:
  - Batch inserts in transactions
  - Async index updates (use Elasticsearch)
  - Partition tables by date (monthly for messages)

- **Capacity**: AWS RDS Multi-AZ, 64 vCPU, 512 GB RAM, storage auto-scaling

#### Cache Layer (Redis)
- **Cluster Mode**: 50-100 nodes across 3 availability zones
- **Keyspace Distribution**: Partition by channel_id (consistent hashing)
- **Hot Data**:
  - Last 5K messages per active channel (90 TB total)
  - User presence (3M users, 1.5 GB)
  - Session tokens (10M active sessions, 5 GB)

- **Eviction Policy**: LRU (least recently used), max memory: 200 GB per node

#### Search (Elasticsearch)
- **Cluster**: 10-15 data nodes, 3 master nodes, 5 ingest nodes
- **Sharding**: 20 shards per index (by channel_id)
- **Replicas**: 2 replicas per shard (availability)
- **Index Rotation**: Daily indices, retain 365 days (1 year searchable)
- **Throughput**: 10k indexing requests/sec

#### WebSocket Gateway
- **Horizontal Scaling**: 100+ Node.js instances
- **Connections per Instance**: 30k connections × 100 instances = 3M total
- **CPU/Memory**: 2 vCPU, 4 GB RAM per instance
- **Deployment**: Kubernetes with auto-scaling based on connection count

### Query Optimization
```
-- Most common query: fetch last 50 messages in channel
SELECT * FROM messages
WHERE channel_id = $1 AND deleted_at IS NULL
ORDER BY created_at DESC
LIMIT 50;
-- Index: idx_messages_channel_created covers this

-- Author's recent messages
SELECT * FROM messages
WHERE author_id = $1 AND created_at > NOW() - INTERVAL '30 days'
ORDER BY created_at DESC;
-- Index: idx_messages_author covers this

-- Thread messages
SELECT * FROM messages
WHERE parent_message_id = $1
ORDER BY created_at ASC;
-- Index on parent_message_id
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Failure | Impact | Detection | Recovery |
|---------|--------|-----------|----------|
| **Message Service Down** | Cannot post messages | Health check fails | Auto-restart, drain to standby |
| **Database Primary Down** | Cannot write (stale reads ok) | Replication lag alert | Failover to read replica (< 30s) |
| **Cache Cluster Failure** | Slow message load, presence delay | Memory alert, connection drops | Multi-AZ deployment, fallback to DB |
| **WebSocket Gateway Down** | Users disconnect | Connection drop, spike in reconnects | Re-balance to other gateways, message queue buffers |
| **Kafka Broker Down** | Delayed search/notification indexing | Broker offline in cluster | Replication factor 3, pick new leader |
| **Network Partition** | Split-brain risk across regions | Latency spikes, replication lag | Quorum-based writes, consistency preferred |
| **S3 Unavailable** | Cannot upload/download files | S3 API errors | Multi-region fallback, local cache |
| **Elasticsearch Down** | Search unavailable | Query timeouts | Index on secondary ES cluster, queue indexing jobs |

### Durability Guarantees

1. **Message Durability**: Write acknowledged only after committed to primary PostgreSQL WAL (write-ahead log)
2. **Replication**: Messages replicated to 2 read replicas before client ACK (synchronous replication)
3. **Backup**:
   - Automated snapshots every 6 hours
   - Point-in-time recovery for 35 days
   - Cross-region backup copy
4. **Kafka Retention**: Messages kept for 24 hours (covers async processing latency)

### Availability Strategy
- **Target**: 99.99% uptime
- **Multi-Region**: Primary region (US-East), secondary region (US-West), DR (EU-West)
- **Database**: Primary in US-East, read replicas in US-West, continuous backup to EU-West
- **Cache**: Replicated across 3 AZs within region
- **Traffic Failover**:
  - Monitor primary region health
  - If RPS/latency spike or errors > 1%, route 5% traffic to secondary
  - If primary fully down, fail all traffic to secondary (< 2 min)

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Type | Target | Tool |
|--------|------|--------|------|
| **Message Latency** (P50, P99) | Latency | P99 < 100ms | Datadog, Prometheus |
| **WebSocket Connection Count** | Gauge | 3M active | Grafana |
| **Messages Per Second** | Throughput | 115k RPS | Datadog |
| **Database Query Latency** | Latency | P99 < 50ms | RDS Performance Insights |
| **Cache Hit Ratio** | Ratio | > 70% | Redis monitoring |
| **Error Rate** | % | < 0.1% (99.9% success) | Sentry, DataDog |
| **Replication Lag** | Latency | < 100ms | PostgreSQL monitoring |
| **Elasticsearch Indexing Lag** | Latency | < 5s | ES metrics |
| **Kafka Consumer Lag** | Lag | < 10s | Kafka monitoring |
| **API Gateway Rate Limit Hits** | Count | < 1% of traffic | API Gateway logs |
| **Availability (4xx/5xx errors)** | % | 99.99% success rate | Custom alerts |

### Logging & Tracing Strategy

**Structured Logging** (ELK Stack):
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

**Distributed Tracing** (Jaeger):
- Trace ID attached to every request
- Span per service (Message Service → Database → Redis)
- Sample 10% of requests in production, 100% in staging
- Retain traces for 7 days

**Alert Rules**:
```
- Alert: Message latency P99 > 100ms for 5 min
- Alert: Error rate > 0.5% for 2 min
- Alert: Replication lag > 500ms for 5 min
- Alert: Cache eviction rate > 5% (hot data loss)
- Alert: WebSocket connection drops > 10% in 1 min
```

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Alternative | Trade-off |
|----------|--------|-------------|-----------|
| **Primary DB** | PostgreSQL | MongoDB, DynamoDB | Strong consistency vs high throughput (Mongo); cost vs flexibility (DynamoDB) |
| **Message Ordering** | DB timestamp + version | Vector clocks, Lamport clocks | Simpler, more deterministic vs distributed consensus overhead |
| **Search Engine** | Elasticsearch | Solr, PostgreSQL FTS | ES scales better but higher operational cost |
| **Caching** | Redis Cluster | Memcached | Redis has persistence + data structures (list, set) vs Memcached simplicity |
| **Real-Time** | WebSocket | Polling, Server-Sent Events | WebSocket most efficient for bidirectional; SSE simpler but less control |
| **File Storage** | S3 | GCS, local filesystem | S3 dominant but GCS/Blob comparable; local FS not fault-tolerant |
| **Message Queue** | Kafka | RabbitMQ, SQS | Kafka for high throughput + replay; RabbitMQ simpler; SQS cost-effective but less control |
| **Multi-Region** | Active-Passive | Active-Active | Simpler failover vs geo-redundancy complexity |

---

## 11. Summary

Slack's architecture relies on **strong consistency for message ordering** through a single-leader PostgreSQL database, with **WebSocket gateways for real-time delivery** to subscribed users. The system scales horizontally by distributing channels and users across 100+ API instances, 50+ cache nodes, and 10+ search shards. **Reliability** is achieved through multi-region deployment, synchronous replication, and automated failover. **Performance** targets 115k RPS at P99 < 100ms latency through aggressive caching (70%+ hit ratio), connection pooling, and async processing via Kafka for search/notifications. The design handles 15 million DAU with 30-year message retention (20-40 PB) by partitioning messages by date and offloading expensive operations (search, analytics) to Elasticsearch and Kafka consumers.

---

## 12. References

- [PostgreSQL WAL and Durability](https://www.postgresql.org/docs/current/wal-intro.html)
- [Redis Cluster Specification](https://redis.io/topics/cluster-spec)
- [Designing Data-Intensive Applications (DDIA)](https://dataintensive.net/) - Martin Kleppmann
- [Elasticsearch: The Definitive Guide](https://www.elastic.co/guide/en/elasticsearch/guide/current/index.html)
- [Kafka: The Definitive Guide](https://kafka.apache.org/documentation/) - O'Reilly
- [Building Real-Time Features at Scale](https://stripe.com/blog/real-time-features-at-stripe)
- [How We Scale Slack](https://slack.engineering/) - Slack Engineering Blog
- [CAP Theorem and Distributed Databases](https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/)
