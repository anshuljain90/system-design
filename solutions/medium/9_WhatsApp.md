# System Design: WhatsApp / Messaging App

## 1. Requirements Clarification

### Functional Requirements (FRs)
1. Users can send 1:1 text messages (real-time)
2. Users can send group messages (2-N participants)
3. Messages support media (images, videos, documents, audio)
4. Delivery status: sent, delivered, read receipts
5. Message search by keywords within conversations
6. User status updates (online, offline, last seen)
7. Typing indicators ("user is typing...")
8. User can block other users
9. Messages are encrypted end-to-end (E2EE)
10. Message history persistence (stored server-side)

### Non-Functional Requirements (NFRs)
1. **Scale**: 2B registered users, 100M DAU, 1M concurrent connections peak
2. **Latency**: Message delivery <100ms p99, delivery receipt <1sec, typing indicator <500ms
3. **Consistency**: Strong consistency for message ordering within conversation
4. **Availability**: 99.99% uptime (52 seconds/month downtime)
5. **Security**: E2EE using Double Ratchet Algorithm (Signal Protocol)
6. **Data Durability**: Zero message loss, persistent storage
7. **Throughput**: 250K messages/second peak, 4.6M concurrent connections target

### Out of Scope
- Voice/video calling
- Group video calling
- Message reactions (emoji reactions)
- AI chatbots integration
- Payment/money transfer

---

## 2. Back-of-the-Envelope Estimation

### Scale Calculation
- **Daily Active Users (DAU)**: 100M
- **Average messages per user per day**: 50
- **Total messages/day**: 100M × 50 = 5B messages/day
- **QPS (average)**: 5B / 86,400 = 57,870 QPS
- **QPS (peak, 5x multiplier)**: 57,870 × 5 = **289,350 QPS ≈ 250K QPS target**

### Message Breakdown
- **1:1 messages**: 70% = 175K QPS
- **Group messages**: 20% = 50K QPS
- **Media messages**: 30% (mixed with text) = extra bandwidth
- **Delivery receipts**: 50% = 145K QPS
- **Typing indicators**: 40% = 116K QPS

### Concurrent Connections
- **DAU**: 100M
- **Concurrent at peak (1M)**: 1% of DAU
- **WebSocket/TCP connections**: 1M active
- **Message queue per user**: avg 10-100 messages if offline

### Storage Estimation
- **Messages**: 5B messages/day × 500B per message = 2.5TB/day
- **Daily storage (1 year)**: 2.5TB × 365 = 912TB messages
- **Media references**: 2.5TB/day ÷ 2 = 1.25TB metadata/day
- **Total (5 years)**: ~5 PB (messages + media metadata)

### Cache Estimation
- **Hot conversations** (active chats): 10M × 100KB = 1TB
- **User session cache**: 1M concurrent × 2KB = 2GB
- **Undelivered messages** (queue): 100M users × 100 pending = 10GB
- **Total Cache**: ~1.2TB Redis

### Bandwidth
- **Outbound**: 175K QPS × 1.5KB avg message = 262 MB/s
- **Inbound**: 175K QPS × 1.5KB avg message = 262 MB/s
- **Peak total**: ~500 MB/s bidirectional

---

## 3. API Design

### Send Message
```
POST /api/v1/messages
Authorization: Bearer {token}

{
  "conversationId": "conv_123",
  "content": "Hey, how are you?",
  "contentType": "text|image|video|audio|document",
  "mediaUrls": [], // Optional for media messages
  "messageId": "msg_client_uuid", // Client-generated for deduplication
  "encryptedContent": "base64_encrypted_payload", // E2EE
  "timestamp": 1710682800000
}

Response (202 Accepted - async):
{
  "messageId": "msg_server_abc123",
  "status": "sent",
  "timestamp": 1710682800123,
  "serverTimestamp": 1710682800150
}
```

### Receive Messages (WebSocket)
```
WebSocket: wss://messaging.whatsapp.com/v1/ws
Connection: Bearer {token}

Incoming Message:
{
  "type": "message",
  "messageId": "msg_server_abc123",
  "conversationId": "conv_123",
  "senderId": "user_xyz",
  "content": "Hey, how are you?",
  "contentType": "text",
  "timestamp": 1710682800123,
  "encryptedContent": "base64_payload"
}

Send Delivery Receipt:
{
  "type": "delivery_receipt",
  "messageId": "msg_server_abc123",
  "status": "delivered",
  "timestamp": 1710682800500
}

Send Read Receipt:
{
  "type": "read_receipt",
  "messageId": "msg_server_abc123",
  "status": "read",
  "timestamp": 1710682801000
}
```

### Get Message History
```
GET /api/v1/conversations/{conversationId}/messages?limit=50&before=msg_xyz
Authorization: Bearer {token}

Response (200):
{
  "messages": [
    {
      "messageId": "msg_abc123",
      "senderId": "user_xyz",
      "content": "Hi there!",
      "contentType": "text",
      "timestamp": 1710682700000,
      "status": "read",
      "deliveredAt": 1710682700100,
      "readAt": 1710682700500
    }
  ],
  "before": "msg_prev"
}
```

### Typing Indicator
```
POST /api/v1/conversations/{conversationId}/typing
Authorization: Bearer {token}

{
  "isTyping": true
}

Response (200):
{
  "status": "acknowledged"
}

WebSocket Incoming:
{
  "type": "typing_indicator",
  "conversationId": "conv_123",
  "userId": "user_xyz",
  "isTyping": true
}
```

### User Status
```
GET /api/v1/users/{userId}/status
Authorization: Bearer {token}

Response (200):
{
  "userId": "user_xyz",
  "isOnline": true,
  "lastSeenAt": 1710682800000
}

WebSocket Incoming (Status Update):
{
  "type": "status_update",
  "userId": "user_xyz",
  "isOnline": true,
  "lastSeenAt": 1710682800000
}
```

### Create Group
```
POST /api/v1/groups
Authorization: Bearer {token}

{
  "name": "Weekend Trip",
  "memberIds": ["user_1", "user_2", "user_3"],
  "profileImage": "https://..."
}

Response (201):
{
  "groupId": "group_xyz",
  "name": "Weekend Trip",
  "creatorId": "user_abc",
  "memberIds": ["user_abc", "user_1", "user_2", "user_3"],
  "createdAt": 1710682800000
}
```

---

## 4. Data Model / Schema Design

### Database Choice
**Primary**: Cassandra (distributed, fault-tolerant message log with eventual consistency)
**Cache**: Redis (hot conversations, session state, message queue)
**Real-time Transport**: WebSocket + TCP (custom protocol)
**Encryption**: Signal Protocol (Double Ratchet Algorithm)
**Search**: Elasticsearch (message search within conversation)
**Archive**: S3 (long-term message storage, retention compliance)

### Core Entities

#### Users Table (PostgreSQL for account management)
```sql
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  phoneNumber VARCHAR(20) UNIQUE NOT NULL,
  passwordHash VARCHAR(255) NOT NULL,
  displayName VARCHAR(100),
  profileImage VARCHAR(255),
  bio TEXT,
  isBlocked BOOLEAN DEFAULT FALSE,
  lastSeenAt BIGINT, -- Milliseconds since epoch
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

  INDEX idx_phoneNumber (phoneNumber),
  INDEX idx_lastSeenAt (lastSeenAt DESC)
);
```

#### Conversations Table (Cassandra for scalability)
```
CREATE TABLE conversations (
  conversationId TEXT PRIMARY KEY,
  type TEXT, -- '1:1' or 'group'
  participantIds LIST<TEXT>,
  groupName TEXT, -- NULL for 1:1
  creatorId TEXT,
  createdAt BIGINT,
  lastMessageAt BIGINT,
  lastMessageId TEXT,
  isArchived BOOLEAN
);
```

#### Messages Table (Cassandra, partitioned by conversationId)
```
CREATE TABLE messages (
  conversationId TEXT,
  messageId TEXT,
  senderId TEXT,
  contentType TEXT, -- 'text', 'image', 'video', 'audio', 'document'
  content BLOB, -- Encrypted payload
  mediaUrl TEXT,
  timestamp BIGINT,
  serverTimestamp BIGINT,
  status TEXT, -- 'sent', 'delivered', 'read'

  PRIMARY KEY (conversationId, timestamp, messageId)
) WITH CLUSTERING ORDER BY (timestamp DESC);
```

#### Message Status Table (Cassandra)
```
CREATE TABLE message_status (
  messageId TEXT,
  userId TEXT,
  status TEXT, -- 'sent', 'delivered', 'read'
  statusTimestamp BIGINT,

  PRIMARY KEY (messageId, userId)
);
```

#### Blocking Table (PostgreSQL)
```sql
CREATE TABLE blocks (
  id BIGSERIAL PRIMARY KEY,
  blockerId BIGINT NOT NULL,
  blockedUserId BIGINT NOT NULL,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (blockerId) REFERENCES users(id),
  FOREIGN KEY (blockedUserId) REFERENCES users(id),
  UNIQUE (blockerId, blockedUserId),
  INDEX idx_blockerId (blockerId),
  INDEX idx_blockedUserId (blockedUserId)
);
```

#### Group Members Table (PostgreSQL)
```sql
CREATE TABLE group_members (
  id BIGSERIAL PRIMARY KEY,
  groupId VARCHAR(50) NOT NULL,
  userId BIGINT NOT NULL,
  joinedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  isAdmin BOOLEAN DEFAULT FALSE,

  FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE,
  UNIQUE (groupId, userId),
  INDEX idx_groupId (groupId),
  INDEX idx_userId (userId)
);
```

#### Encryption Keys (Redis + PostgreSQL)
```sql
-- User Session Keys (Signal Protocol)
CREATE TABLE session_keys (
  id BIGSERIAL PRIMARY KEY,
  userId BIGINT NOT NULL,
  otherUserId BIGINT NOT NULL,

  -- Signal Protocol keys
  chainKey BYTEA NOT NULL,
  rootKey BYTEA NOT NULL,
  senderMessageNumber INT DEFAULT 0,
  receiverMessageNumber INT DEFAULT 0,
  previousChainLength INT DEFAULT 0,

  FOREIGN KEY (userId) REFERENCES users(id),
  FOREIGN KEY (otherUserId) REFERENCES users(id),
  UNIQUE (userId, otherUserId),
  INDEX idx_userId (userId)
);

-- Redis Cache (session keys for active users)
session_key:{userId}:{otherUserId} = {
  chainKey: "...",
  rootKey: "...",
  senderMessageNumber: 100
}
```

---

## 5. High-Level Design

### Architecture Diagram
```
        ┌────────────────────────────────────────┐
        │     Mobile Clients (iOS/Android)       │
        │     Web Client (Browser)                │
        └────────────┬─────────────────────────────┘
                     │ WebSocket + TCP
        ┌────────────▼──────────────────────────┐
        │   Connection Gateway Layer             │
        │   - WebSocket Server (Nginx + Lua)    │
        │   - Load Balancer (Round-robin)       │
        │   - SSL/TLS termination                │
        │   - Keep-alive management              │
        └────────────┬──────────────────────────┘
                     │
        ┌────────────▼──────────────────────────┐
        │     Messaging Service Tier             │
        │   (20-50 instances, stateless)        │
        │ - Message validation & encryption     │
        │ - Delivery status tracking             │
        │ - Offline message queueing             │
        │ - Group message broadcasting           │
        └────────────┬──────────────────────────┘
                     │
    ┌────────────────┼────────────────────┐
    │                │                    │
┌───▼────┐    ┌─────▼─────┐    ┌─────────▼───┐
│ Kafka  │    │  Cassandra│    │   Redis     │
│ Cluster│    │  Message  │    │   Cache     │
│        │    │  Log      │    │             │
│ - Real │    │ (ordered) │    │ - Sessions  │
│   time │    │           │    │ - Hot data  │
│   msg  │    │ - Partition│    │ - Queue    │
│ - Event│    │   by conv │    │   mgmt      │
│  stream│    │ - Tunable │    │ - Presence  │
└────────┘    │   repl.  │    └─────────────┘
              └───────────┘

        ┌──────────────────────────────────┐
        │   Presence & Status Service       │
        │  (Track online/offline state)     │
        └──────────────────────────────────┘

        ┌──────────────────────────────────┐
        │     Encryption Key Store          │
        │  (Signal Protocol Session Keys)   │
        └──────────────────────────────────┘

        ┌──────────────────────────────────┐
        │  PostgreSQL (User accounts,       │
        │   relationships, blocking)        │
        └──────────────────────────────────┘

        ┌──────────────────────────────────┐
        │  S3 (Media, long-term archive)    │
        └──────────────────────────────────┘
```

### Component Responsibility Table

| Component | Responsibility | Technology | Scale |
|-----------|-----------------|-----------|-------|
| Connection Gateway | WebSocket routing, keep-alive | Nginx + Lua/Node.js | 250K concurrent connections |
| Messaging Service | Message processing, encryption | Go/Java | 50 instances, 250K QPS |
| Presence Service | User status, online tracking | Go | 10 instances |
| Kafka Cluster | Event streaming, message log | Apache Kafka | 10 brokers |
| Cassandra | Durable message storage | Apache Cassandra | 50+ nodes |
| Redis Cluster | Session cache, queue, presence | Redis | 50GB working set |
| PostgreSQL | User accounts, relationships | PostgreSQL | Primary + replicas |
| S3 | Media files, long-term archive | S3 | Multi-PB |

### Core Workflow: Sending a Message

```mermaid
sequenceDiagram
    actor User1
    participant Client1
    participant ConnectionGateway
    participant MessagingService
    participant Redis
    participant Cassandra
    participant Kafka
    participant User2Client
    participant PresenceService

    User1->>Client1: Type message, press send
    Client1->>Client1: Generate UUID for message
    Client1->>Client1: Encrypt with Signal Protocol
    Client1->>ConnectionGateway: WebSocket: {messageId, conversationId, encryptedPayload}

    ConnectionGateway->>ConnectionGateway: Route to MessagingService
    ConnectionGateway-->>Client1: ACK (immediate, lightweight)

    ConnectionGateway->>MessagingService: Forward encrypted message

    MessagingService->>MessagingService: Validate signature, rate limit
    MessagingService->>Redis: Check user online status
    alt User2 Online
        Redis-->>MessagingService: isOnline=true
        MessagingService->>MessagingService: Prepare delivery
    else User2 Offline
        Redis-->>MessagingService: isOnline=false
        MessagingService->>Redis: Queue message:{conversationId}:{userId}
    end

    MessagingService->>Cassandra: INSERT message (async)
    Cassandra-->>MessagingService: Write acknowledged

    par Message Broadcasting
        MessagingService->>Kafka: Emit MessageSentEvent {messageId, conversationId}
    end

    MessagingService->>Redis: SET message_status:{messageId} "sent"
    MessagingService-->>ConnectionGateway: Response (HTTP 202)

    alt User2 is Online
        MessagingService->>ConnectionGateway: Route to User2's WebSocket
        ConnectionGateway->>User2Client: WebSocket: {messageId, content, sender}

        User2Client->>User2Client: Decrypt payload
        User2Client->>User2Client: Display message
        User2Client->>ConnectionGateway: Send delivery receipt
        ConnectionGateway->>MessagingService: deliveryReceipt:{messageId}

        MessagingService->>Cassandra: UPDATE message_status "delivered"
        MessagingService->>Kafka: Emit DeliveredEvent

        MessagingService->>ConnectionGateway: Route receipt to User1
        ConnectionGateway->>Client1: WebSocket: {messageId, status: "delivered"}
    else User2 is Offline
        Kafka->>PresenceService: MessageSentEvent received
        PresenceService->>Redis: Queue message for when user comes online
    end

    User2->>User2Client: Open app / Focus conversation
    User2Client->>ConnectionGateway: WebSocket reconnect
    ConnectionGateway->>MessagingService: Check for queued messages
    MessagingService->>Redis: GET message:{conversationId}:{userId}
    Redis-->>MessagingService: Return queued messages
    MessagingService-->>User2Client: Deliver queued messages (bulk)
    User2Client->>User2Client: Decrypt and display all

    par Read Receipt
        User2Client->>ConnectionGateway: readReceipt:{messageId}
        ConnectionGateway->>MessagingService: Forward read receipt
        MessagingService->>Cassandra: UPDATE message_status "read"
        MessagingService->>Kafka: Emit ReadEvent
        Kafka->>PresenceService: User2 has read message
        MessagingService->>ConnectionGateway: Route receipt to User1
        ConnectionGateway->>Client1: WebSocket: {messageId, status: "read"}
    end
```

### Step-by-Step Workflow Explanation

**Message Send Flow:**
1. User types message in client and presses send
2. Client generates UUID locally for message ID (deduplication key)
3. Client encrypts message using Signal Protocol with recipient's public key
4. Client sends encrypted payload via WebSocket to Connection Gateway
5. Gateway acknowledges receipt immediately (< 50ms) to client
6. Gateway routes to Messaging Service instance
7. Messaging Service validates sender authentication and rate limit
8. Check Redis for recipient's online status
9. If recipient online: prepare for delivery; else: queue in Redis
10. Asynchronously insert message into Cassandra (durable write)
11. Emit MessageSentEvent to Kafka (triggers delivery)
12. Update message status in Redis to "sent"
13. Return HTTP 202 to client

**Delivery Flow (Recipient Online):**
1. Messaging Service sends encrypted message to recipient's WebSocket
2. Connection Gateway routes to recipient's client
3. Recipient client decrypts using Signal Protocol
4. Message displayed in UI
5. Client sends delivery receipt via WebSocket
6. Messaging Service updates message status to "delivered"
7. Delivery receipt routed back to sender's client in real-time

**Delivery Flow (Recipient Offline):**
1. Message queued in Redis with conversation ID and user ID
2. When recipient reconnects (opens app or unlocks phone)
3. Messaging Service checks Redis for queued messages
4. Bulk delivery: all queued messages sent in batch
5. Client decrypts all messages locally
6. Delivery receipts sent for entire batch

---

## 6. Deep Dive: Critical Components

### Component 1: End-to-End Encryption (Signal Protocol)

**Challenge**: Encrypt all messages; prevent server from reading; enable forward/backward secrecy; manage key rotation

**Solution**: Signal Protocol (Double Ratchet Algorithm) with pre-shared keys

```
Signal Protocol Overview:

Key Exchange (Initial Setup):
1. User registers: generates long-term identity key pair (X25519)
2. User publishes public key to server (identity_key_public)
3. Server maintains lookup: userId → public_key

Message Encryption (First Message):
1. Sender requests recipient's public key from server
2. Sender generates ephemeral key pair (sender_ephemeral)
3. Sender computes shared secret: DH(sender_private, recipient_public)
4. Derive symmetric encryption key from shared secret (HKDF-SHA256)
5. Encrypt message content using AES-256-GCM
6. Send: {sender_ephemeral_public, encrypted_message}

Recipient Decryption:
1. Receive: {sender_ephemeral_public, encrypted_message}
2. Compute shared secret: DH(recipient_private, sender_ephemeral_public)
3. Derive same symmetric key (HKDF-SHA256)
4. Decrypt message using AES-256-GCM

Double Ratchet for Multiple Messages:
- First message establishes shared root key
- For each subsequent message:
  a) Sender generates new ephemeral key pair
  b) DH ratchet: derives new message key from previous
  c) Sender ratchet: message key used once, then discarded
  d) Receiver ratchet: updates state to prepare for next message

- Key rotation: Every message has new key
- Forward secrecy: Previous message keys not recoverable
- Backward secrecy: Future messages not decryptable with old key

Implementation (Redis Cache):
session_key:{userId}:{conversationId} = {
  version: 1,
  rootKey: <hex>,
  chainKey: <hex>,
  senderMessageNumber: 150,
  receiverMessageNumber: 148,
  senderChainKey: <hex>,
  receiverChainKey: <hex>,
  previousChainLength: 3,
  sentKeyList: [
    {messageNumber: 149, key: <hex>, expiresAt: +30days},
    {messageNumber: 148, key: <hex>, expiresAt: +30days}
  ]
}

Group Messages:
- For group of 100 members: sender encrypts once, each recipient decrypts separately
- Overhead: 1 encryption + 100 decryptions (client-side, parallelizable)
- Alternative: group key (weaker security) - not recommended

Out-of-Order Message Handling:
- Messages may arrive out of order (network, mobile)
- Store previous chain keys (30 days, limited to 1000)
- Recipient can decrypt any message from last 30 days
- After 30 days: message no longer decryptable (forward secrecy)

Key Rotation (Monthly):
- Server initiates key rotation event
- Client generates new identity key pair
- Publish new public key to server
- Existing sessions remain valid (no disruption)
- New messages use rotated key
```

| Aspect | Trade-off | Choice | Rationale |
|--------|-----------|--------|-----------|
| Algorithm | Signal vs AES-GCM only | Signal | Provides forward/backward secrecy, industry standard |
| Key Storage | Server vs Client only | Both (hybrid) | Server: recovery if client loses; Client: never expose server |
| Rotation Frequency | Weekly vs Monthly vs Yearly | Monthly | Balance security vs key management complexity |
| Group Encryption | Per-user vs Group key | Per-user | Better security, acceptable overhead |

### Component 2: Cassandra Message Store & Ordering

**Challenge**: Store billions of messages; guarantee ordering within conversation; handle 250K QPS writes; ensure durability

**Solution**: Cassandra with time-based partitioning + strong consistency

```
Cassandra Schema:

Partition Key: conversationId
Clustering Key: (timestamp, messageId)
Result: All messages for conversation stored together, ordered by time

CREATE TABLE messages (
  conversationId TEXT,
  timestamp BIGINT,
  messageId TEXT,
  senderId TEXT,
  content BLOB,

  PRIMARY KEY (conversationId, timestamp, messageId)
) WITH CLUSTERING ORDER BY (timestamp DESC);

Query Pattern (Get last 50 messages):
SELECT * FROM messages
WHERE conversationId = 'conv_123'
LIMIT 50;
Result: Returns 50 most recent messages (timestamp DESC)

Insert Pattern (New message):
INSERT INTO messages (conversationId, timestamp, messageId, senderId, content)
VALUES ('conv_123', 1710682800123, 'msg_abc', 'user_xyz', encrypted_blob)
USING TIMESTAMP 1710682800123;

Replication:
- Replication factor: 3 (tolerate 1 node failure)
- Consistency level on writes: QUORUM (2 of 3 acks before responding)
- Consistency level on reads: ONE (fast reads, eventual consistency)
- Read repair: Background thread fixes inconsistencies

Ordering Guarantee:
- Client timestamp: message timestamp (from client device)
- Server timestamp: server time when received
- Use server timestamp for ordering (more reliable than client clock)
- Cassandra orders by timestamp (millisecond precision not sufficient)
- Add tie-breaker: include messageId in clustering key

Partition Scale:
- Conversation with 1M messages
- Cassandra default page size: 10KB per partition
- Seeks into partition: O(log n) with page size, acceptable
- Hot partition optimization:
  a) If one conversation very active: shard manually by date
  b) Create conversationId_date as key: 'conv_123_2026_03'

TTL (Time-to-Live) for Message Deletion:
- User deletes message: mark as deleted (don't hard delete)
- Set TTL: 90 days
- After 90 days: Cassandra auto-deletes from disk
- Reason: GDPR right to be forgotten, recovery period

Backup Strategy:
- Cassandra snapshots: daily full backup
- Incremental: commit log replay (point-in-time recovery)
- Backup location: S3 with cross-region replication
- RTO: < 1 hour (restore from snapshot)
```

| Aspect | Trade-off | Choice | Rationale |
|--------|-----------|--------|-----------|
| Partition Key | userId vs conversationId | conversationId | Co-locate all conversation messages |
| Consistency | QUORUM vs LOCAL_QUORUM | QUORUM | Guarantee no data loss across replicas |
| Read Consistency | ONE vs QUORUM | ONE | Real-time messaging prioritizes latency |
| TTL | 30 days vs 90 days vs never | 90 days | GDPR compliance + legal hold period |

### Component 3: Presence Service & Real-time Status

**Challenge**: Track 100M+ users' online status; update in real-time; handle millions of status changes/minute

**Solution**: Redis presence bitmap + heartbeat mechanism + eventual consistency

```
Presence Tracking:

User Online State:
- WebSocket connected: user is online
- WebSocket disconnected OR no heartbeat for 30s: user is offline
- Last activity timestamp tracked in Redis

Redis Data Structure:
user_presence:{userId} = {
  isOnline: true|false,
  lastSeenAt: 1710682800000,
  deviceType: "mobile|web|desktop",
  ipAddress: "192.168.1.1" (hashed)
}

Heartbeat Mechanism:
- Client sends heartbeat every 15 seconds (keep-alive)
- Server updates lastSeenAt in Redis
- If no heartbeat for 30 seconds: mark offline

Example Timeline:
- T=0s: User opens app, WebSocket connects
- T=15s: Client sends heartbeat
- T=30s: Client sends heartbeat
- T=45s: Network interruption
- T=75s: Server detects no heartbeat for 45s, marks offline
- T=90s: User opens app again, WebSocket reconnects, marked online
- Total latency to detect offline: 45s

Optimization: Lazy Heartbeat
- Mobile: send heartbeat only when screen on (save battery)
- Web: send heartbeat every 15s
- Desktop: send heartbeat every 10s (user likely present)

Status Broadcast:
- When user comes online: emit StatusUpdateEvent to Kafka
- Subscribe contacts (followers) receive update
- Kafka: group by userId → send to 500 contacts in parallel
- Update all connected clients via WebSocket (< 1 second)

Redis Memory:
- 100M users × 200B per entry = 20GB
- Compressed with Hashes: 5GB
- Eviction: None (LRU), pre-allocate 10GB

Typing Indicator:
- User types: emit TypingIndicatorEvent
- Store in Redis with 3-second TTL
- typing:{conversationId}:{userId} = {isTyping: true, expiresAt: T+3s}
- When TTL expires: Cassandra returns false
- Update UI: show "User is typing..." for 3 seconds

Broadcast Optimization:
- Typing indicators not persistent (not stored in Cassandra)
- Only for real-time notification
- If user A typing, user B offline: user C sees "A typing" when they connect
```

| Aspect | Trade-off | Choice | Rationale |
|--------|-----------|--------|-----------|
| Heartbeat Frequency | 5s vs 15s vs 30s | 15s | Balance freshness vs network overhead |
| Offline Detection | 15s vs 30s vs 60s | 30s | Account for network latency jitter |
| Status Broadcast | Real-time vs Batched (5s) | Real-time | Users expect immediate online status |
| Memory | Compressed vs Uncompressed | Compressed (Hashes) | 4x reduction, acceptable latency |

---

## 7. Scalability & Performance

### Horizontal Scaling Per Layer

#### Messaging Service
```
Load: 250K QPS
Instances: 50 (avg 5K QPS/instance)
Scaling: +5 instances if latency > 100ms or CPU > 75%

Load Breakdown:
- Message send: 175K QPS (CPU-intensive: encryption)
- Delivery receipts: 145K QPS (lightweight)
- Typing indicators: 116K QPS (lightweight)
- Status updates: 80K QPS

Stateless Service: Can scale horizontally without session affinity
Encryption: Parallelizable (encrypt N messages concurrently)
```

#### Connection Gateway
```
Load: 1M concurrent connections (WebSocket)
Instances: 100 (avg 10K connections/instance)
Scaling: +10 instances if memory > 80% or connection latency > 50ms

Nginx + Lua Configuration:
- Worker processes: 4 per instance
- Connection backlog: 10K
- Keep-alive timeout: 30 seconds
- Message queue depth: 1000 per connection

Load Balancing: Round-robin with health checks
```

#### Kafka Cluster
```
Load: 250K messages/second (+ receipts, statuses)
Brokers: 10
Partitions: 1000 (100 per broker)
Replication factor: 3

Topic partitioning:
- topic_messages: 1000 partitions (hash by conversationId)
- topic_receipts: 500 partitions
- topic_status: 100 partitions

Consumer groups:
- MessagingService (message processing): 50 consumers
- PresenceService (status updates): 10 consumers
- AnalyticsService (logging): 5 consumers

Scaling: Add broker if throughput approaches capacity
```

#### Cassandra Cluster
```
Load: 250K writes/second (messages)
Nodes: 50 (distributed globally)
Replication factor: 3

Node distribution:
- Region 1 (us-east-1): 20 nodes
- Region 2 (us-west-2): 20 nodes
- Region 3 (eu-west-1): 10 nodes

Scaling: Add nodes if disk > 80% or latency increases
```

#### Redis Cluster
```
Topology: 6 master nodes + 6 replica (12 total)
Memory: 5GB per node = 30GB total
Consistent hashing: Hash key → node

Data stored:
- User sessions: 100M × 100B = 10GB (eviction: LRU after 7 days)
- Presence data: 100M × 200B = 20GB (no eviction)
- Message queues (offline): 10M × 1KB = 10GB
- Encryption keys: 10M × 500B = 5GB

Scaling: If > 85% utilization, add 2 master + 2 replica nodes
```

### Performance Optimizations

**Connection Optimization**:
- TCP_NODELAY: disable Nagle's algorithm (lower latency)
- SO_KEEPALIVE: detect dead connections early
- MTU size: 1500B (standard), no fragmentation
- Buffer size: 64KB send/receive (balance latency vs throughput)

**Encryption Optimization**:
- Hardware acceleration: AES-NI (50% faster)
- Batching: encrypt 100 messages together (better CPU cache utilization)
- Pre-computed keys: cache derived keys for 30 days

**Message Ordering**:
- Single-threaded processing per conversation (ensure order)
- Partition messages by conversationId (Kafka partitions)
- Server timestamp for ordering (not client clock)

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Recovery

| Failure Scenario | Impact | Detection | Recovery |
|-----------------|--------|-----------|----------|
| Cassandra Node Down | 1/3 replicas lost | Health check fail | Read from other replicas, rebuild node |
| Kafka Broker Down | 1/10 brokers lost | Broker health check | Leader election, partition rebalance |
| Messaging Service Down | 1/50 requests fail (2%) | Health check timeout | Auto-restart, traffic rerouted |
| Connection Gateway Down | 1/100 connections drop | WebSocket close | Client auto-reconnect with backoff |
| Redis Node Down | 8% cache loss | Cluster health check | Rebalance, query Cassandra for data |
| Network Partition | Message delivery delayed | Latency spike | Store in local queue, retry on recovery |

### Data Durability

```
Message Durability Guarantee:

Write Path:
1. Client encrypts message with Signal Protocol
2. Send to Messaging Service via WebSocket
3. Messaging Service validates & rate limits
4. Cassandra write: QUORUM consistency (2 of 3 replicas ack)
5. Kafka emit: fire-and-forget (async, tolerates loss)
6. Return 202 Accepted to client

Recovery (if Cassandra primary fails):
- 2 of 3 replicas have message
- Cassandra leader election (< 30 seconds)
- Failed node restored from snapshot
- Message never lost (QUORUM write guarantee)

RPO (Recovery Point Objective):
- Message loss: 0 (QUORUM writes)
- Metadata loss: 1 minute (Kafka eventual consistency)
- RTO (Recovery Time Objective):
- Single node failure: < 30 seconds (read from replicas)
- Region failure: 5-10 minutes (promote secondary region)

Backup Strategy:
- Cassandra snapshots: daily full backup
- Incremental backup: commit log + SSTable snapshots
- Off-site replication: daily export to S3
- Point-in-time recovery: up to 7 days
```

### High Availability Configuration

```
Global Architecture:
- Primary Region: us-east-1 (active, 40% traffic)
- Secondary Region: us-west-2 (active, 30% traffic)
- Tertiary Region: eu-west-1 (active, 20% traffic)
- Backup Region: ap-southeast-1 (warm standby, 10% traffic)

Service Availability Targets:
- Message delivery: 99.99% (4.3 minutes/month downtime)
- Message receipts: 99.95% (21 minutes/month)
- Status updates: 99.9% (43 minutes/month)
- Overall: 99.95% (21 minutes/month)

Failover Mechanism:
- Health check: every 10 seconds
- If primary region > 100ms latency: reroute 10% traffic to secondary
- Gradual traffic shift: +10% every 30 seconds
- Full failover: 5 minutes to move 100% traffic
- No data loss (messages in queue, retried on recovery)

Disaster Recovery:
- Regional failure: switch DNS to secondary (< 1 minute)
- Cassandra cluster: 3 replicas across regions (automatic replication)
- Kafka: cross-region mirroring (7-day retention)
- RTO: < 5 minutes (DNS + traffic reroute)
```

---

## 9. Monitoring & Observability

### Key Metrics

| Category | Metric | Alert Threshold | Tool |
|----------|--------|-----------------|------|
| Latency | Message send p99 | > 100ms | Datadog |
| Latency | Delivery receipt p99 | > 1000ms | Datadog |
| Latency | Typing indicator p99 | > 500ms | Datadog |
| Throughput | Messages/second | < 200K (80% capacity) | Prometheus |
| Error Rate | Failed sends | > 0.1% | Datadog |
| Error Rate | Encryption failures | > 0.01% | Custom |
| Connections | Active WebSockets | < 900K (90% capacity) | Prometheus |
| Connections | Connection drop rate | > 1% | Custom |
| Database | Cassandra latency p99 | > 50ms | CloudWatch |
| Database | Replication lag | > 1 second | Custom metric |
| Cache | Redis memory usage | > 85% of allocated | Redis CLI |
| Cache | Cache hit ratio | < 85% | Redis stats |
| Queue | Kafka consumer lag | > 5 minutes | Kafka monitoring |
| Queue | Message queue depth | > 100K | Custom |
| Business | Message delivery rate | < 99.9% | Custom |
| Business | User online count | Trending down > 10% | Custom dashboard |

### Logging Strategy

```
Structured Logging (ELK Stack):

Message Send Event:
{
  "timestamp": "2026-03-17T10:00:00Z",
  "trace_id": "xyz-123",
  "user_id": "user_456",
  "event_type": "message_send",
  "message_id": "msg_abc123",
  "conversation_id": "conv_123",
  "recipient_id": "user_789",
  "content_type": "text",
  "encryption_latency_ms": 12,
  "cassandra_latency_ms": 8,
  "kafka_latency_ms": 3,
  "total_latency_ms": 45,
  "status": "success"
}

Message Delivery Event:
{
  "timestamp": "2026-03-17T10:00:01Z",
  "trace_id": "abc-789",
  "message_id": "msg_abc123",
  "sender_id": "user_456",
  "recipient_id": "user_789",
  "event_type": "message_delivered",
  "delivered_at_ms": 1000,
  "status": "success"
}

Connection Event:
{
  "timestamp": "2026-03-17T10:00:02Z",
  "user_id": "user_456",
  "event_type": "websocket_connect",
  "connection_id": "conn_xyz",
  "device_type": "mobile",
  "ip_address_hash": "sha256_hash",
  "queue_depth": 50,
  "status": "success"
}

Retention: 30 days in Elasticsearch, 1 year in S3
```

---

## 10. Trade-offs & Alternatives

### Major Design Decisions

| Decision | Choice | Alternative | Trade-off |
|----------|--------|------------|-----------|
| **Message Store** | Cassandra | DynamoDB | Cassandra: self-hosted, lower cost; DynamoDB: managed |
| **Encryption** | Signal Protocol | Homomorphic (no read) | Signal: industry standard, proven; Homomorphic: new, slower |
| **Consistency** | Eventual (low latency) | Strong (slow) | Eventual: < 100ms, 1M concurrent; Strong: < 300ms |
| **Ordering** | Server timestamp | Client timestamp | Server: reliable; Client: drift issues |
| **Presence** | Heartbeat (30s) | Immediate (WebSocket) | Heartbeat: low overhead; Immediate: high overhead |
| **Offline Queue** | Redis | Database | Redis: 50ms retrieval; Database: 500ms |

### Alternative Architectures

**Option 1: Peer-to-Peer Messaging (no server)**
- Messages sent directly between peers (Signal app style)
- Trade-off: No persistence, no offline delivery, harder multi-device
- Suitable for: Privacy-first, not business use case

**Option 2: Strong Consistency (no eventual)**
- All writes go through primary with strict ordering
- Trade-off: 300ms+ latency, capacity bottleneck at primary
- Suitable for: Financial transactions, not real-time messaging

**Option 3: Store Only Metadata (no message content)**
- Messages stored on client devices only
- Server stores: message ID, timestamp, status
- Trade-off: No search, no history sync, limited feature set
- Suitable for: Ephemeral messaging (Snapchat style)

**Option 4: Synchronous E2EE (verify on server)**
- Server verifies encryption keys before sending
- Trade-off: 500ms+ latency, server-side key escrow
- Suitable for: Government/regulated industry

---

## 11. Summary

WhatsApp's system design handles 100M DAU with 250K QPS for real-time messaging across 1M concurrent connections. The architecture uses Cassandra as the distributed message log, partitioned by conversationId for strong ordering, with QUORUM consistency for durability. Messages are encrypted end-to-end using the Signal Protocol (Double Ratchet Algorithm), with keys cached in Redis. The Connection Gateway manages 1M concurrent WebSocket connections using Nginx, routing to 50 stateless Messaging Service instances. Presence tracking uses Redis heartbeats (30-second detection latency) with broadcast via Kafka to connected followers. Offline messages are queued in Redis, delivered in bulk upon reconnection. High availability is achieved through 3-replica Cassandra across 3 regions, automatic failover, and eventual consistency for feed operations. Monitoring via Datadog tracks message latency, delivery success rates, and connection health.

---

## 12. References

- [Signal Protocol Documentation](https://signal.org/docs/) - End-to-End Encryption
- [Cassandra: The Definitive Guide](https://cassandra.apache.org/doc/latest/) - Distributed Data Store
- [WhatsApp Architecture (Erlang)](https://www.erlang-solutions.com/blog/20-years-of-erlang/) - Technical Background
- [Google Cloud Messaging Architecture](https://cloud.google.com/pubsub/architecture)
- [Kafka Event Streaming Guide](https://kafka.apache.org/documentation/)
- [Redis Cluster Setup & Scaling](https://redis.io/docs/management/scaling/)
- [Double Ratchet Algorithm](https://signal.org/docs/specifications/doubleratchet/) - Key Rotation
- [WebSocket Performance Optimization](https://www.nginx.com/blog/scaling-websockets-on-the-web/)
- [Distributed Consensus (Cassandra Quorum)](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html)
- [Facebook Messages (2010 Scale)](https://www.facebook.com/notes/facebook-engineering/the-underlying-architecture-of-facebook-messages/)
