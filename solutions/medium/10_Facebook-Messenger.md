# System Design: Facebook Messenger / Chat System

## 1. Requirements Clarification

### Functional Requirements (FRs)
1. Users can send 1:1 text messages (real-time and persistent)
2. Users can create group chats (2-10,000+ members)
3. Messages support rich media (images, videos, links, documents, stickers)
4. Delivery status: sent, delivered, read receipts
5. Message search (full-text search within conversations)
6. Conversations list with last message preview
7. Thread conversations (reply to specific message)
8. Reactions (emoji reactions to messages)
9. User typing indicators and status
10. Voice messages and call logs
11. Message editing and deletion
12. Pin important messages in conversations

### Non-Functional Requirements (NFRs)
1. **Scale**: 1.3B monthly active users, 300M DAU, 500K QPS peak
2. **Latency**: Message delivery <100ms p99, search <500ms, conversations list <200ms
3. **Consistency**: Strong consistency for messages, eventual for feed/presence
4. **Availability**: 99.95% uptime
5. **Storage**: Multi-exabyte scale (images, videos, history)
6. **Throughput**: 500K messages/second peak (higher than WhatsApp)
7. **Retention**: 7+ years message history

### Out of Scope
- Video calling / group video calls
- AI chatbot integration
- Blockchain / Web3 features
- Payments via Messenger

---

## 2. Back-of-the-Envelope Estimation

### Scale Calculation
- **Monthly Active Users (MAU)**: 1.3B
- **Daily Active Users (DAU)**: 300M (23% of MAU)
- **Messages per DAU per day**: 30
- **Total messages/day**: 300M × 30 = 9B messages/day
- **QPS (average)**: 9B / 86,400 = 104,166 QPS
- **QPS (peak, 5x multiplier)**: 104,166 × 5 = **520K QPS target**

### Message Breakdown
- **1:1 messages**: 60% = 312K QPS
- **Group messages**: 30% = 156K QPS
- **Media messages**: 40% mixed, extra bandwidth
- **Delivery receipts & read**: 60% = 312K QPS
- **Typing indicators**: 50% = 260K QPS

### Concurrent Connections
- **DAU**: 300M
- **Concurrent at peak (5M)**: 1.7% of DAU
- **WebSocket/MQTT connections**: 5M active
- **Connection nodes**: need substantial gateway capacity

### Storage Estimation
- **Messages**: 9B messages/day × 500B = 4.5TB/day
- **Annual messages**: 4.5TB × 365 = 1.6PB/year
- **5-year storage**: 8PB messages
- **Media metadata**: 2TB/day
- **User data**: 1B users × 5KB = 5TB
- **Total (7 years)**: ~15 PB (messages only, plus media)

### Cache Estimation
- **Hot conversations**: 100M × 200KB = 20TB
- **User session cache**: 5M × 3KB = 15GB
- **Conversation list cache**: 300M × 10KB = 3TB
- **Search cache**: 1TB
- **Message thread cache**: 2TB
- **Total Cache**: ~26TB Redis

### Bandwidth
- **Outbound**: 312K QPS × 2KB avg = 624 MB/s
- **Inbound**: 312K QPS × 2KB avg = 624 MB/s
- **Peak total**: ~1.25 GB/s = 10 Tbps monthly bandwidth

---

## 3. API Design

### Send Message
```
POST /api/v2/messages
Authorization: Bearer {token}

{
  "threadId": "t_123",
  "conversationId": "c_456",
  "content": "Hey! How are you?",
  "stickers": [],
  "mentions": ["user_789"],
  "shareUrl": null,
  "mediaUrls": [],
  "clientGeneratedId": "msg_client_xyz", // Deduplication key
  "externalReplyId": null // Reply to message ID
}

Response (202 Accepted):
{
  "id": "msg_server_abc123",
  "threadId": "t_123",
  "conversationId": "c_456",
  "createdAt": 1710682800000,
  "status": "sent"
}
```

### Get Conversations List
```
GET /api/v2/conversations?limit=20&after=cursor
Authorization: Bearer {token}

Response (200):
{
  "conversations": [
    {
      "id": "c_456",
      "type": "1:1|group",
      "participantCount": 2,
      "lastMessage": {
        "id": "msg_abc123",
        "content": "See you later!",
        "senderId": "user_xyz",
        "timestamp": 1710682900000,
        "status": "read"
      },
      "unreadCount": 0,
      "participants": [
        {
          "id": "user_xyz",
          "name": "John Doe",
          "profileImage": "https://..."
        }
      ],
      "updatedAt": 1710682900000,
      "isPinned": false,
      "isMuted": false,
      "theme": "default"
    }
  ],
  "after": "cursor_next"
}
```

### Get Message Thread
```
GET /api/v2/conversations/{conversationId}/messages?limit=50&before=msg_xyz
Authorization: Bearer {token}

Response (200):
{
  "messages": [
    {
      "id": "msg_abc123",
      "conversationId": "c_456",
      "senderId": "user_xyz",
      "senderName": "John",
      "content": "How are you?",
      "contentType": "text|image|video|sticker|share",
      "timestamp": 1710682800000,
      "status": "read",
      "deliveredAt": 1710682800100,
      "readAt": 1710682800500,
      "editedAt": null,
      "reactions": [
        {
          "emoji": "❤️",
          "userIds": ["user_789", "user_111"]
        }
      ],
      "replyCount": 2,
      "isPinned": false
    }
  ],
  "before": "msg_prev"
}
```

### Get Message Replies (Thread)
```
GET /api/v2/messages/{messageId}/replies?limit=10
Authorization: Bearer {token}

Response (200):
{
  "message": {
    "id": "msg_abc123",
    "content": "How are you?"
  },
  "replies": [
    {
      "id": "msg_reply_123",
      "parentMessageId": "msg_abc123",
      "senderId": "user_789",
      "content": "Great! How about you?",
      "timestamp": 1710682810000,
      "reactions": []
    }
  ]
}
```

### React to Message
```
POST /api/v2/messages/{messageId}/reactions
Authorization: Bearer {token}

{
  "emoji": "❤️"
}

Response (201):
{
  "messageId": "msg_abc123",
  "emoji": "❤️",
  "userId": "user_xyz",
  "createdAt": 1710682805000
}
```

### Search Conversations
```
GET /api/v2/search/messages?q=dinner+plans&conversationId=c_456&limit=20
Authorization: Bearer {token}

Response (200):
{
  "results": [
    {
      "id": "msg_xyz789",
      "conversationId": "c_456",
      "content": "Let's plan dinner!",
      "senderId": "user_abc",
      "timestamp": 1710680000000,
      "snippet": "Let's plan <em>dinner</em>!"
    }
  ]
}
```

### Create Group
```
POST /api/v2/groups
Authorization: Bearer {token}

{
  "name": "Weekend Trip",
  "description": "Planning our trip",
  "memberIds": ["user_123", "user_456", "user_789"],
  "profileImage": "https://...",
  "theme": "default"
}

Response (201):
{
  "id": "g_xyz",
  "name": "Weekend Trip",
  "members": 4,
  "createdAt": 1710682800000
}
```

---

## 4. Data Model / Schema Design

### Database Choice
**Primary (1:1 & Group Messages)**: Cassandra (distributed, ordered log)
**User Data**: PostgreSQL + MongoDB hybrid (user profiles + flexible metadata)
**Real-time Cache**: Redis (hot conversations, presence, typing)
**Search**: Elasticsearch (full-text message search)
**File Storage**: S3/GCS (images, videos, documents)
**Message Threads**: HBase or Cassandra (secondary index)

### Core Entities

#### Users Table (PostgreSQL)
```sql
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  facebookId BIGINT UNIQUE,
  email VARCHAR(255) UNIQUE,
  displayName VARCHAR(100),
  profileImage VARCHAR(255),
  status VARCHAR(20), -- 'active', 'away', 'offline'
  statusMessage TEXT,
  lastSeenAt BIGINT,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

  INDEX idx_facebookId (facebookId),
  INDEX idx_email (email),
  INDEX idx_lastSeenAt (lastSeenAt DESC)
);
```

#### Conversations Table (Cassandra)
```
CREATE TABLE conversations (
  conversationId TEXT PRIMARY KEY,
  type TEXT, -- '1:1' or 'group'
  participantIds LIST<TEXT>,
  groupName TEXT,
  groupImage TEXT,
  createdBy TEXT,
  createdAt BIGINT,
  lastMessageId TEXT,
  lastMessageAt BIGINT,
  messageCount BIGINT,
  theme TEXT
);
```

#### Messages Table (Cassandra, partitioned by conversationId)
```
CREATE TABLE messages (
  conversationId TEXT,
  messageId TEXT,
  timestamp BIGINT,
  senderId TEXT,
  senderName TEXT,
  contentType TEXT, -- 'text', 'image', 'video', etc.
  content TEXT,
  mediaUrls LIST<TEXT>,
  mentions LIST<TEXT>,
  status TEXT,
  editedAt BIGINT,
  deletedAt BIGINT,

  PRIMARY KEY (conversationId, timestamp, messageId)
) WITH CLUSTERING ORDER BY (timestamp DESC);
```

#### Message Reactions Table (Cassandra)
```
CREATE TABLE message_reactions (
  messageId TEXT,
  emoji TEXT,
  userId TEXT,
  createdAt BIGINT,

  PRIMARY KEY (messageId, emoji, userId)
);
```

#### Message Replies Table (Cassandra, for threading)
```
CREATE TABLE message_replies (
  parentMessageId TEXT,
  replyMessageId TEXT,
  conversationId TEXT,
  timestamp BIGINT,
  senderId TEXT,
  content TEXT,

  PRIMARY KEY (parentMessageId, timestamp, replyMessageId)
) WITH CLUSTERING ORDER BY (timestamp DESC);
```

#### Read Receipts Table (Cassandra)
```
CREATE TABLE read_receipts (
  messageId TEXT,
  userId TEXT,
  readAt BIGINT,

  PRIMARY KEY (messageId, userId)
);
```

#### Group Members Table (PostgreSQL)
```sql
CREATE TABLE group_members (
  id BIGSERIAL PRIMARY KEY,
  groupId TEXT NOT NULL,
  userId BIGINT NOT NULL,
  joinedAt BIGINT,
  role VARCHAR(20), -- 'admin', 'member'

  FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE,
  UNIQUE (groupId, userId),
  INDEX idx_groupId (groupId),
  INDEX idx_userId (userId)
);
```

#### Conversation Metadata (MongoDB - flexible schema)
```json
{
  "_id": "c_456",
  "conversationId": "c_456",
  "isPinned": false,
  "isMuted": false,
  "muteExpiresAt": null,
  "customTheme": {
    "color": "#FF0000",
    "emoji": "🎉"
  },
  "pinnedMessages": ["msg_123", "msg_456"],
  "customNicknames": {
    "user_xyz": "Johnny"
  },
  "disappearingMessagesTimer": 0,
  "lastReadTimestamp": 1710682800000,
  "archivedAt": null
}
```

---

## 5. High-Level Design

### Architecture Diagram
```
        ┌──────────────────────────────────────────────┐
        │  Multiple Platforms (Web, iOS, Android, Desktop)
        └──────────────┬───────────────────────────────┘
                       │
        ┌──────────────▼──────────────────────┐
        │   Connection Gateway Layer           │
        │  (WebSocket + Long Polling)         │
        │  - Load balancing                   │
        │  - Keep-alive, reconnect logic      │
        │  - Push notifications               │
        └──────────────┬──────────────────────┘
                       │
        ┌──────────────▼──────────────────────┐
        │    Message Service Tier             │
        │  (50-100 instances, stateless)      │
        │ - Message validation                │
        │ - Deduplication                     │
        │ - Thread routing                    │
        │ - Reaction aggregation              │
        └──────────────┬──────────────────────┘
                       │
    ┌──────────────────┼──────────────────────┐
    │                  │                      │
 ┌──▼───┐       ┌──────▼────┐       ┌────────▼────┐
 │Kafka │       │ Cassandra │       │    Redis    │
 │      │       │ (Messages)│       │             │
 │Event │       │ (Ordered) │       │ - Hot data  │
 │Queue │       │           │       │ - Presence  │
 │      │       │ Sharding: │       │ - Queue     │
 │      │       │ - Conv ID │       │ - Threads   │
 └──┬───┘       └───────────┘       └─────────────┘
    │
    ├──────────────────────────────────┐
    │                                  │
┌───▼────┐              ┌──────────────▼──┐
│Indexing│              │Presence Service  │
│ for    │              │(User status)     │
│Search  │              └──────────────────┘
│        │
│- ES    │              ┌──────────────────┐
│- Index │              │ Conversation Svc │
│- New   │              │ (Metadata, list) │
│  msgs  │              └──────────────────┘
└────────┘

        ┌──────────────────────────────────┐
        │  PostgreSQL                      │
        │  (Users, Groups, Metadata)       │
        └──────────────────────────────────┘

        ┌──────────────────────────────────┐
        │  Elasticsearch                   │
        │  (Full-text search)              │
        └──────────────────────────────────┘

        ┌──────────────────────────────────┐
        │  S3 / Google Cloud Storage       │
        │  (Images, Videos, Documents)     │
        └──────────────────────────────────┘

        ┌──────────────────────────────────┐
        │  MongoDB                         │
        │  (Conversation preferences)      │
        └──────────────────────────────────┘
```

### Component Responsibility Table

| Component | Responsibility | Technology | Scale |
|-----------|-----------------|-----------|-------|
| Connection Gateway | WebSocket/MQTT routing, keep-alive | Nginx + Node.js | 5M concurrent |
| Message Service | Message CRUD, validation, dedup | Go/Java | 100 instances, 520K QPS |
| Conversation Service | Conv list, metadata, last message | Python | 30 instances |
| Presence Service | User status, online tracking | Go | 20 instances |
| Kafka Cluster | Event streaming, message fanout | Kafka | 20 brokers |
| Cassandra | Message storage, ordered log | Cassandra | 100+ nodes |
| Redis Cluster | Hot data, sessions, queue | Redis | 50GB total |
| PostgreSQL | Users, groups, relationships | PostgreSQL | Primary + replicas |
| Elasticsearch | Full-text message search | Elasticsearch | 100+ nodes |
| Search Indexer | Index new messages (async) | Kafka Consumer | 20 workers |
| S3/GCS | Media storage | S3/GCS | Multi-exabyte |

### Core Workflow: Sending Message & Conversation List

```mermaid
sequenceDiagram
    actor User1
    participant Client
    participant Gateway
    participant MessageSvc
    participant Cassandra
    participant Kafka
    participant Redis
    participant User2Client
    participant ConvSvc

    User1->>Client: Type message + send
    Client->>Client: Generate clientId UUID for dedup
    Client->>Gateway: POST /messages {clientId, content}
    Gateway->>Gateway: Auth + rate limit

    Gateway->>MessageSvc: Route to Message Service
    MessageSvc->>Redis: Check dedup key: dedup:{clientId}
    alt Duplicate Detected
        Redis-->>MessageSvc: EXISTS (message already sent)
        MessageSvc-->>Gateway: 202 {messageId from cache}
    else New Message
        MessageSvc->>Cassandra: INSERT message (timestamp=now)
        Cassandra-->>MessageSvc: Write confirmed

        MessageSvc->>Redis: SET dedup:{clientId} msg_123 (5min TTL)
        MessageSvc->>Redis: UPDATE conv:c_456:lastMessage

        MessageSvc->>Kafka: Emit MessageSentEvent

        MessageSvc-->>Gateway: 202 Accepted {messageId, status: sent}
    end

    Gateway-->>Client: Acknowledge (instant feedback)

    par Async Processing
        Kafka->>Redis: Update conversation:{conversationId}:unreadCount
        Kafka->>ConvSvc: Update last message cache
        Kafka->>Elasticsearch: Index message for search (async, 1-2sec delay)
        Kafka->>Gateway: Route to User2 if online
    end

    alt User2 Online
        Gateway->>User2Client: WebSocket: newMessage {content, sender}
        User2Client->>User2Client: Display message
        User2Client->>Gateway: deliveryReceipt {messageId}
        Gateway->>MessageSvc: Route delivery receipt
        MessageSvc->>Cassandra: UPDATE message status='delivered'
        MessageSvc->>Kafka: Emit DeliveredEvent
        MessageSvc->>Gateway: Route receipt back to User1
        Gateway->>Client: WebSocket: {messageId, status: delivered}
    else User2 Offline
        Redis->>Redis: Queue message in offline:{userId}
    end

    par Conversation List Sync
        User1->>Client: Open Messenger (conversations list)
        Client->>Gateway: GET /conversations
        Gateway->>ConvSvc: Route to Conversation Service

        ConvSvc->>Redis: GET conversations:{userId}:list (cache)
        alt Cache Hit
            Redis-->>ConvSvc: Return cached conversations
        else Cache Miss
            ConvSvc->>Cassandra: SELECT conversations WHERE userId IN (...)
            ConvSvc->>Redis: JOIN last message from message cache
            ConvSvc->>Redis: SET conversations:{userId}:list (1hr TTL)
        end

        ConvSvc->>Redis: Get unread counts per conversation
        ConvSvc-->>Gateway: Return conversations with last message
        Gateway-->>Client: 200 OK {conversations}
        Client->>Client: Render list
    end
```

### Step-by-Step Workflow Explanation

**Message Send Flow:**
1. User types message and presses send
2. Client generates UUID locally (deduplication key)
3. WebSocket sends message to Connection Gateway
4. Gateway authenticates and applies rate limiting
5. Routes to Message Service instance
6. Message Service checks Redis for deduplication key
7. If duplicate: return cached message ID (idempotency)
8. If new: insert into Cassandra with server timestamp
9. Cache deduplication key in Redis (5-min TTL)
10. Update last message cache for conversation
11. Emit MessageSentEvent to Kafka (async fanout)
12. Return 202 Accepted immediately to client
13. Async: index in Elasticsearch, route to recipient if online

**Deduplication Strategy:**
- Client generates clientId when message created
- Client sends clientId with message
- Server checks: `EXISTS dedup:{clientId}`
- If exists: return cached messageId
- If not: insert, cache key with TTL
- Handles: duplicate sends if network timeout

**Conversation List Fetch:**
1. User opens Messenger app (conversations view)
2. Client requests GET /conversations?limit=20
3. Gateway routes to Conversation Service
4. Service checks Redis for cached list (1-hour TTL)
5. If cache hit: return immediately (< 50ms)
6. If cache miss:
   - Query Cassandra for conversation metadata
   - Fetch last message ID from cache
   - Enrich with unread count (Redis)
   - Sort by lastMessageAt (most recent first)
   - Cache result in Redis
7. Return 20 conversations with previews
8. Client displays in UI

---

## 6. Deep Dive: Critical Components

### Component 1: Message Deduplication & Idempotency

**Challenge**: Ensure exactly-once delivery despite network failures; prevent double sends; support offline-first clients

**Solution**: Client-side UUID + Redis cache + Cassandra deduplication

```
Deduplication Flow:

Client Side:
1. Generate clientGeneratedId = UUID()
2. Store in local storage
3. Send message with clientGeneratedId
4. If no ACK in 5 seconds: retry with same clientGeneratedId
5. Retry up to 5 times with exponential backoff

Server Side:
1. Receive: {clientGeneratedId, content, conversationId}
2. Check Redis: EXISTS dedup:{clientGeneratedId}
3. If exists:
   a) Return cached messageId from Redis
   b) Mark as delivered in Cassandra
   c) Return 202 Accepted (idempotent)
4. If not exists:
   a) Insert into Cassandra with timestamp
   b) SET dedup:{clientGeneratedId} → {messageId, timestamp} (5min TTL)
   c) Return 202 Accepted with messageId

Why 5-minute TTL?
- Network timeout max: 30 seconds
- Client retry window: 5 minutes
- After 5 minutes: client considers send failed, regenerates clientId
- Server can safely clear cache

Distributed Dedup (Multi-region):
- Dedup key stored in Redis cluster (replicated)
- Replication lag < 100ms
- If redup key not yet replicated, rare double send possible
- Trade-off: acceptable (1 in 100M at scale)

Alternative: Distributed ID (Snowflake/UUID)
- Problem: UUID collision probability ≈ 0 but not zero
- Message ID should be unique across system
- Use Cassandra generated TimeUUID instead

Example Timeline:
T=0s: Client sends message_uuid_123
T=1s: Server inserts, caches dedup_123 → msg_server_456
T=2s: ACK received by client
T=2.5s: Network blip, client doesn't get ACK
T=3s: Client retries with same message_uuid_123
T=3.1s: Server checks dedup_123, finds msg_server_456, returns same messageId
T=3.2s: ACK sent to client
Result: Single message created despite 2 sends
```

| Aspect | Trade-off | Choice | Rationale |
|--------|-----------|--------|-----------|
| Cache TTL | 1min vs 5min vs 30min | 5 minutes | Covers network timeout + retry window |
| Identifier | clientId vs serverId | clientId | Client generates immediately (no server round-trip) |
| Storage | Redis vs Cassandra | Redis (primary) + Cassandra (fallback) | Redis: fast, Cassandra: durable |
| Dedup Scope | Per user vs global | Per conversation | Group messages: different senders, same clientId OK |

### Component 2: Conversation List Caching & Ranking

**Challenge**: 300M DAU × 20 conversations/user = 6B conversations to fetch; need < 200ms latency; frequent updates (new messages)

**Solution**: Hierarchical caching + time-decay ranking + async invalidation

```
Conversation Ranking Algorithm:

Score = recency × 80% + engagement × 20%

Recency Component:
recency = exp(-time_decay × hours_since_last_message)
- Message received now: score = 1.0
- 1 hour ago: score = 0.37
- 24 hours ago: score = 0.00001
- Ensures recent conversations at top

Engagement Component:
engagement = (unread_count > 0 ? 1.0 : 0.0) × 0.5 + is_pinned ? 1.0 : 0.0 × 0.5
- Unread messages: +50% boost
- Pinned: +50% boost
- Combined: pinned + unread = 1.0, regular = ~0.0

Muted Conversations:
- Muted: filter out unless manually scrolled
- Still updated in background
- Don't push notifications

Example Ranking:
[
  {convId: "c_1", lastMsg: 5min ago, unread: 3, pinned: false, score: 0.8},
  {convId: "c_2", lastMsg: 2hr ago, unread: 0, pinned: true, score: 0.5},
  {convId: "c_3", lastMsg: 12hr ago, unread: 0, pinned: false, score: 0.001}
]

Caching Strategy:
conversations:{userId}:list = [
  {convId, score, lastMessageId, unreadCount, lastMessageAt}
]
TTL: 1 hour

Cache Invalidation:
1. New message in conversation: invalidate cache (immediate)
2. Message read: update unread count in cache (immediate)
3. Conversation muted/pinned: update cache (immediate)
4. TTL expiry: regenerate from scratch (hourly)

Invalidation Batching:
- Collect 1000 invalidation events
- Update batch in Redis (reduce ops)
- Batch frequency: every 5 seconds or 1000 events
- Cost: 1000 cache invalidations/sec = 60K ops/min

Performance Optimization:
- Pre-compute scores every hour (batch job)
- Store pre-sorted list in Redis
- Fetch is O(1) lookup + O(20) for limit
- No sorting required at request time

Cost Analysis (Redis):
- 300M users × 20 conversations × 500B = 3TB
- Store only recent 100 conversations (cache most frequent)
- 300M × 100 × 500B = 15TB (more realistic)
- Compression: 5TB (using Hashes + compression)
```

| Aspect | Trade-off | Choice | Rationale |
|--------|-----------|--------|-----------|
| Recency Decay | Linear vs Exponential | Exponential | Matches user behavior (recent bias) |
| Engagement Factor | Like count vs unread | Unread | Drives user engagement (new messages) |
| Cache TTL | 30min vs 1hr vs 24hr | 1 hour | Balance freshness vs cache hit rate (85%) |
| Ranking Frequency | Real-time vs Batch (1hr) | Batch | Heavy computation, acceptable hourly update |

### Component 3: Group Message Fanout & Broadcast

**Challenge**: Single message to 1M-member group = broadcast to 1M users; scale to large groups; ensure all recipients eventually receive

**Solution**: Kafka fanout + per-recipient queuing + async delivery

```
Group Message Fanout:

1. User sends message to group (1M members)
2. Message inserted once into Cassandra
3. Emit GroupMessageEvent to Kafka:
{
  messageId: "msg_xyz",
  conversationId: "group_123",
  senderId: "user_abc",
  recipientIds: ["user_1", "user_2", ..., "user_1M"],
  content: "..."
}

Fanout Processing:

Option 1: Eager Fanout (broadcast immediately)
- For each recipient:
  a) Insert write in Cassandra (1M writes)
  b) Push to WebSocket if online
- Cost: 1M Cassandra writes (slow, expensive)
- Latency: 5-10 seconds for all recipients

Option 2: Lazy Fanout (store once, deliver on read)
- Message stored once (conversationId as key)
- When recipient opens chat:
  a) Query: SELECT * FROM messages WHERE conversationId
  b) Filter by permissions (if recipient is in group)
  c) Return all messages
- Cost: Query time per recipient
- Latency: instant for online, lazy for offline

Option 3: Hybrid (eager for first 100, lazy for rest)
- Top 100 members (by activity): eager push
- Rest: lazy on-demand
- Cost: 100 Cassandra writes + smart querying
- Latency: 100ms for active users, 1sec for others

Facebook's Approach (Option 3):

1. Recipient Ranking:
   - Score by: last_seen_at, engagement, device_status
   - Top 100 recipients ranked

2. Eager Delivery (top 100):
   - Write message to recipient-specific queue in Redis
   - queue:user_1:messages = [msg_xyz, ...]
   - Push WebSocket to online recipients
   - Timeout: 30 seconds (if no ACK, move to lazy)

3. Lazy Delivery (remaining 999,900):
   - Message stored in group conversation log (Cassandra)
   - When recipient reads conversation:
     - Query last 50 messages from Cassandra
     - Return immediately
     - No additional latency

4. Per-Recipient State:
   - Cassandra: recipient_message_state
   - {messageId, recipientId} → {delivered, read, deliveredAt}
   - Async update (fanout job processes in background)

Fanout Job (Kafka Consumer):
- Consumes GroupMessageEvent
- Fans out to 1M recipients asynchronously
- Process: 100 recipients/second (10 second total)
- Each consumer processes 10K QPS (100 messages/sec)
- Need 100 consumer instances for 10K messages/sec
- Cost: parallelizable

Optimization: Batch by Device Type:
- Web users: send via WebSocket
- Mobile offline: send push notification (APNs, FCM)
- Desktop: send priority queue
- Stagger delivery: don't spike at exact same time
```

| Aspect | Trade-off | Choice | Rationale |
|--------|-----------|--------|-----------|
| Fanout Strategy | Eager vs Lazy vs Hybrid | Hybrid (Option 3) | Balances UX (fast for active) vs cost (lazy for inactive) |
| Recipient Ranking | Activity vs Random | Activity | Send to engaged users first |
| Per-Recipient Write | Individual vs Batch | Batch | Cassandra bulk insert more efficient |
| State Tracking | Real-time vs Async | Async | Reduce critical path latency |

---

## 7. Scalability & Performance

### Horizontal Scaling Per Layer

#### Message Service
```
Load: 520K QPS
Instances: 100 (avg 5.2K QPS/instance)
Scaling: +10 instances if latency > 100ms or CPU > 75%

Stateless: no affinity required, can scale elastically
CPU bottleneck: encryption + validation
Memory: message buffer (10KB per message × concurrent batch)
```

#### Connection Gateway
```
Load: 5M concurrent WebSocket connections
Instances: 500 (avg 10K connections/instance)
Scaling: +50 instances if connection latency > 50ms

Nginx + Node.js:
- Worker processes: 4 per instance
- Keep-alive timeout: 30 seconds
- Message queue: 1000 per connection (memory pressure)
```

#### Conversation Service
```
Load: conversation list requests
Instances: 30 (cached most requests)
Scaling: +5 instances if latency > 200ms

Typical: cache hit rate 85%, only 15% hit Cassandra
Cache miss pattern: first user login, cache TTL expiry
```

#### Cassandra Cluster
```
Load: 520K writes/second + 300K reads/second
Nodes: 150 (distributed 3 regions)
Replication factor: 3
Consistency: QUORUM writes (2 of 3 acks)

Node distribution:
- us-east-1: 60 nodes
- us-west-2: 50 nodes
- eu-west-1: 40 nodes

Scaling: Add nodes when disk > 80% or latency increases
```

#### Redis Cluster
```
Topology: 20 master nodes + 20 replicas (40 total)
Memory: 2GB per node = 40GB total
Consistent hashing

Data stored:
- Conversation lists: 300M × 10KB = 3TB (too large!)
- Actual strategy: LRU cache most frequent 50M users = 500GB
- Message queues (offline): 10M × 1KB = 10GB
- Presence data: 5M × 200B = 1GB
- Dedup cache: 1M × 100B = 100MB

Memory management:
- Eviction: LRU for conversation lists
- No eviction for presence (permanent)
- Scaling: Add nodes if > 85% utilization
```

#### Elasticsearch Cluster
```
Load: 500K new messages/second (indexing)
Nodes: 100
Shards: 1000 (1 per shard per node, replicated)

Index per day (rolling):
- messages_2026_03_17: 43B messages indexed
- Retention: search only last 30 days (cold storage)
- Search latency: < 500ms p95

Scaling: Add shard if > 100K messages/sec per shard
```

### Performance Optimizations

**Caching Hierarchy**:
- L1: In-memory application cache (100ms TTL)
- L2: Redis cluster (1-hour TTL)
- L3: Cassandra (query latency 50ms)
- L4: Elasticsearch (query latency 300-500ms)

**Database Query Optimization**:
- Denormalize last message in conversation (faster list fetch)
- Covering index: (userId, lastMessageAt DESC)
- Pagination: keyset pagination (not OFFSET)
- Query timeout: 5 seconds max

**Network Optimization**:
- Compression: gzip 5:1 on responses
- Keep-alive: HTTP/2 Server Push for likely next fetch
- CDN: cache static assets

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Recovery

| Failure Scenario | Impact | Detection | Recovery |
|-----------------|--------|-----------|----------|
| Cassandra Node Down | 1/3 replicas lost | Node health check | Read from other replicas, rebuild |
| Redis Node Down | 8% cache loss (1/12) | Cluster detects | Rebalance, rebuild from DB |
| Message Service Down | 1/100 requests fail (1%) | Health check timeout | Auto-restart, traffic rerouted |
| Gateway Down | 1/500 connections drop | Connection close | Client auto-reconnect with backoff |
| Kafka Broker Down | Event processing delayed | Broker health | Leader election, partition rebalance |
| Elasticsearch Down | Search unavailable | Query timeout | Fallback to Cassandra LIKE query |
| Network Partition | Message delivery delayed | Latency spike | Local queue, retry on recovery |

### Data Durability

```
Message Durability:

Write Path:
1. Client sends message via WebSocket
2. Message Service receives, validates
3. Cassandra write: QUORUM (2 of 3 replicas confirm)
4. Kafka emit: async (fire-and-forget)
5. Return 202 Accepted

Recovery:
- 2 of 3 Cassandra replicas have message
- Cassandra leader election (< 30 seconds)
- Message never lost (QUORUM guarantee)

RTO: < 30 seconds (read from replica)
RPO: 0 (QUORUM writes, synchronous)

Backup Strategy:
- Daily snapshots: Cassandra → S3
- Point-in-time recovery: 7 days
- Cold storage: Messages > 30 days → Glacier

GDPR Compliance:
- User deletion: soft-delete (mark deleted)
- Message deletion: soft-delete with 90-day grace period
- Right to be forgotten: hard-delete after 90 days
- Data export: Export conversation history to JSON
```

### High Availability Configuration

```
Multi-Region:
- Primary: us-east-1 (40% traffic, active)
- Secondary: us-west-2 (35% traffic, active)
- Tertiary: eu-west-1 (20% traffic, active)
- Backup: ap-southeast-1 (5% traffic, warm standby)

Failover:
- Health check: every 10 seconds
- If latency > 200ms: shift 5% traffic to secondary
- Gradual ramp: +5% every 60 seconds
- Full failover: 10 minutes maximum

Availability Target: 99.95% (21 minutes/month)
- Messaging: 99.99% (4 minutes/month)
- Conversations: 99.95% (21 minutes/month)
- Search: 99.9% (43 minutes/month)
```

---

## 9. Monitoring & Observability

### Key Metrics

| Category | Metric | Alert Threshold | Tool |
|----------|--------|-----------------|------|
| Latency | Message send p99 | > 100ms | Datadog |
| Latency | Conversation list p99 | > 200ms | Datadog |
| Latency | Search p95 | > 500ms | Datadog |
| Latency | Delivery receipt p99 | > 1000ms | Datadog |
| Throughput | Messages/second | < 500K (capacity) | Prometheus |
| Error Rate | Failed sends | > 0.1% | Datadog |
| Error Rate | Dedup failures | > 0.01% | Custom |
| Connections | Active WebSockets | < 4.5M (90% capacity) | Prometheus |
| Connections | Drop rate | > 1% | Custom |
| Database | Cassandra latency p99 | > 50ms | CloudWatch |
| Database | Replication lag | > 1 second | Custom |
| Cache | Redis hit ratio | < 80% | Redis stats |
| Cache | Memory usage | > 85% of allocated | Redis CLI |
| Queue | Kafka consumer lag | > 5 minutes | Kafka monitoring |
| Search | Indexing lag | > 10 seconds | Custom |
| Business | Message delivery rate | < 99.9% | Custom |
| Business | Conversation list errors | < 0.01% | Custom |

---

## 10. Trade-offs & Alternatives

### Major Design Decisions

| Decision | Choice | Alternative | Trade-off |
|----------|--------|------------|-----------|
| **Fanout Strategy** | Hybrid (eager top 100, lazy rest) | Eager all | Hybrid: lower cost, slightly slower for tail users |
| **Deduplication** | Redis + Cassandra | Cassandra only | Redis: faster, Cassandra: durable |
| **Message Store** | Cassandra | DynamoDB | Cassandra: self-hosted, lower cost; DynamoDB: managed |
| **Ranking** | Time-decay + engagement | Pure engagement | Time-decay: promotes fresh conversations |
| **Cache TTL** | 1 hour | 24 hours | 1hr: fresher, 24hr: better ratio (80% vs 92%) |
| **Search** | Elasticsearch | PostgreSQL FTS | ES: 50x faster, more features |

---

## 11. Summary

Facebook Messenger's system design handles 300M DAU with 520K QPS across 1:1 and group messages. The architecture uses Cassandra as the durable message log (partitioned by conversationId for ordering), Redis for hot conversation caching (1-hour TTL with exponential decay ranking), and Elasticsearch for full-text search. Message deduplication is achieved via client-generated UUIDs cached in Redis, preventing duplicate sends on network retries. Group message fanout uses a hybrid strategy: eager delivery to top 100 active members, lazy delivery to others. Conversation lists rank by recency (exponential decay) and engagement (unread count), cached with 80% hit rate. The system supports 5M concurrent WebSocket connections through 500 gateway instances, achieving < 100ms message delivery latency and < 200ms conversation list latency. High availability through multi-region deployment with automatic failover ensures 99.95% uptime.

---

## 12. References

- [Cassandra: The Definitive Guide](https://cassandra.apache.org/doc/latest/) - Distributed Data Store
- [Facebook Messages Infrastructure](https://engineering.fb.com/2014/10/09/production-engineering/under-the-hood-building-timeline/) - Architecture Overview
- [Elasticsearch Guide](https://www.elastic.co/guide/en/elasticsearch/reference/current/) - Full-Text Search
- [Kafka for Event Streaming](https://kafka.apache.org/documentation/)
- [Redis Cluster Setup](https://redis.io/docs/management/scaling/)
- [WebSocket Performance & Scaling](https://www.nginx.com/blog/scaling-websockets-on-the-web/)
- [Distributed Systems Consistency Models](https://jepsen.io/) - Aphyr Analysis
- [Database Replication Patterns](https://en.wikipedia.org/wiki/Replication_(computing)) - Consistency Models
- [Message Ordering in Distributed Systems](https://engineering.linkedin.com/blog/2019/apache-kafka-at-linkedin-current-topics-and-future-vision) - LinkedIn's Experience
- [Large-Scale Group Chat Design](https://www.figma.com/blog/how-figmas-multiplayer-technology-works/) - Real-time Collaboration
