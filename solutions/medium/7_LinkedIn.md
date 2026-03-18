# System Design: LinkedIn

## 1. Requirements Clarification

### Functional Requirements (FRs)
1. Users can create professional profiles with work history, education, skills
2. Users can search for other users/jobs/companies by keywords
3. Users can send connection requests and manage connections
4. Users can view personalized feed (posts from connections, company updates)
5. Users can post content (text, articles, images) to their profile/feed
6. Users can endorse skills of connections
7. Users can apply for job postings with resume/cover letter
8. Users can message connections (1:1 chat with persistence)
9. Users can view profile recommendations ("People You May Know")
10. Companies can post job listings and view applicant profiles

### Non-Functional Requirements (NFRs)
1. **Scale**: 900M registered users, 300M MAU, 30K QPS peak
2. **Latency**: Profile load <300ms, feed <500ms, search <1000ms
3. **Consistency**: Strong consistency for profile data, eventual consistency for feed/recommendations
4. **Availability**: 99.95% uptime
5. **Data Privacy**: GDPR/SOC2 compliance, end-to-end encryption for messages
6. **Durability**: Zero message/profile loss

### Out of Scope
- Video streaming (use CDN)
- Real-time video calling
- ML recommendation models
- Payment processing

---

## 2. Back-of-the-Envelope Estimation

### Scale Calculation
- **Monthly Active Users (MAU)**: 300M
- **Daily Active Users (DAU)**: 120M (40% of MAU)
- **Typical DAU behavior**: 20 requests/hour = 240 requests/day
- **Total requests/day**: 120M × 240 = 28.8B requests/day
- **QPS (Peak)**: 28.8B / 86,400 × 5 (peak multiplier) ≈ **1,667 QPS**

### Breakdown by Operation
- **Profile/Search reads**: 40% of traffic = 667 QPS
- **Feed reads**: 30% of traffic = 500 QPS
- **Messaging**: 15% of traffic = 250 QPS
- **Connections/Actions**: 10% of traffic = 167 QPS
- **Job search**: 5% of traffic = 83 QPS

### Storage Estimation
- **User profiles**: 900M users × 5KB = 4.5TB
- **Connections**: 900M users × avg 500 connections × 8B = 3.6TB
- **Posts/Articles**: 50M posts/month × 12 months × 3KB = 1.8TB
- **Messages**: 100M users × avg 1000 messages × 1KB = 100TB
- **Jobs**: 10M job postings × 10KB = 100GB
- **Total (5 years)**: ~600TB

### Cache Estimation
- **Hot profiles** (accessed profiles): 100M profiles × 5KB = 500GB
- **User session cache**: 100M active sessions × 2KB = 200GB
- **Feed cache**: 120M users × 10KB = 1.2TB
- **Message index**: 500GB (recent conversations)
- **Total Cache**: ~2.5TB Redis

### Bandwidth
- **Outbound (reads)**: 667 QPS × 10KB avg = 6.7 MB/s
- **Inbound (writes)**: 500 QPS × 5KB avg = 2.5 MB/s
- **Peak total**: ~10 MB/s

---

## 3. API Design

### Create/Update Profile
```
PUT /api/v1/users/{userId}/profile
Authorization: Bearer {token}

{
  "firstName": "John",
  "lastName": "Doe",
  "headline": "Senior Software Engineer at Google",
  "bio": "Passionate about...",
  "location": "San Francisco, CA",
  "profileImage": "https://...",
  "coverImage": "https://...",
  "workHistory": [
    {
      "companyId": "google_123",
      "title": "Senior Engineer",
      "startDate": "2020-01",
      "endDate": "2025-03",
      "description": "Led..."
    }
  ],
  "education": [
    {
      "schoolId": "mit_001",
      "degree": "BS",
      "field": "Computer Science",
      "startYear": 2014,
      "endYear": 2018
    }
  ],
  "skills": [
    {"name": "Python", "endorsementCount": 150},
    {"name": "System Design", "endorsementCount": 89}
  ]
}

Response (200):
{
  "userId": "user_xyz",
  "profile": {...},
  "updatedAt": "2026-03-17T10:00:00Z"
}
```

### Get Profile
```
GET /api/v1/users/{userId}/profile
Authorization: Bearer {token}

Response (200):
{
  "userId": "user_xyz",
  "firstName": "John",
  "lastName": "Doe",
  "headline": "Senior Software Engineer at Google",
  "profileImage": "https://...",
  "connections": 523,
  "followers": 1200,
  "workHistory": [...],
  "education": [...],
  "skills": [
    {
      "name": "Python",
      "endorsementCount": 150,
      "endorsedByViewer": true
    }
  ],
  "connectionStatus": "connected|pending|not_connected",
  "mutualConnections": 45
}
```

### Send Connection Request
```
POST /api/v1/users/{userId}/connections
Authorization: Bearer {token}

{
  "message": "Hi John, I'd like to connect!"
}

Response (201):
{
  "connectionRequestId": "request_123",
  "status": "pending",
  "createdAt": "2026-03-17T10:00:00Z"
}
```

### Get Feed
```
GET /api/v1/feed?limit=10&after=post_xyz
Authorization: Bearer {token}

Response (200):
{
  "posts": [
    {
      "id": "post_abc123",
      "authorId": "user_xyz",
      "authorName": "John Doe",
      "authorImage": "https://...",
      "headline": "Senior Engineer at Google",
      "content": "Excited to announce...",
      "timestamp": "2026-03-17T10:00:00Z",
      "likes": 523,
      "comments": 45,
      "shares": 12,
      "userInteraction": "liked|commented|null"
    }
  ],
  "after": "post_next"
}
```

### Search Users
```
GET /api/v1/search/users?q=john+doe&limit=10
Authorization: Bearer {token}

Response (200):
{
  "results": [
    {
      "userId": "user_xyz",
      "name": "John Doe",
      "headline": "Senior Software Engineer at Google",
      "profileImage": "https://...",
      "location": "San Francisco, CA",
      "connectionStatus": "connected|pending|not_connected",
      "mutualConnections": 12
    }
  ]
}
```

### Send Message
```
POST /api/v1/conversations/{conversationId}/messages
Authorization: Bearer {token}

{
  "content": "Hey, how are you?",
  "mediaUrl": "https://..." // optional
}

Response (201):
{
  "messageId": "msg_abc123",
  "senderId": "user_xyz",
  "conversationId": "conv_123",
  "content": "Hey, how are you?",
  "timestamp": "2026-03-17T10:05:00Z",
  "status": "sent|delivered|read"
}
```

### Get Conversation
```
GET /api/v1/conversations/{conversationId}?limit=20&before=msg_xyz
Authorization: Bearer {token}

Response (200):
{
  "conversationId": "conv_123",
  "participants": ["user_xyz", "user_abc"],
  "messages": [
    {
      "messageId": "msg_abc123",
      "senderId": "user_xyz",
      "content": "Hey, how are you?",
      "timestamp": "2026-03-17T10:05:00Z",
      "status": "read"
    }
  ],
  "hasMore": true,
  "before": "msg_prev"
}
```

### Get Recommendations (People You May Know)
```
GET /api/v1/users/me/recommendations?limit=10&type=people|jobs|articles
Authorization: Bearer {token}

Response (200):
{
  "recommendations": [
    {
      "userId": "user_new",
      "name": "Jane Smith",
      "headline": "Product Manager at Meta",
      "profileImage": "https://...",
      "mutualConnections": 5,
      "mutualInterests": ["AI", "Product"]
    }
  ]
}
```

---

## 4. Data Model / Schema Design

### Database Choice
**Primary**: PostgreSQL (strong consistency for profiles, connections)
**Cache**: Redis (sessions, hot profiles, message index)
**Full-Text Search**: Elasticsearch (user/job/article search)
**Message Queue**: Kafka (feed events, notification events)
**Graph Database**: Neo4j (optional, for connection recommendations)
**Document Store**: S3 (resumes, cover letters, articles)

### Core Entities

#### Users Table
```sql
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  passwordHash VARCHAR(255) NOT NULL,
  firstName VARCHAR(50) NOT NULL,
  lastName VARCHAR(50) NOT NULL,
  headline VARCHAR(255),
  bio TEXT,
  location VARCHAR(100),
  profileImage VARCHAR(255),
  coverImage VARCHAR(255),
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updatedAt TIMESTAMP,
  lastSeenAt TIMESTAMP,
  isPremium BOOLEAN DEFAULT FALSE,
  isVerified BOOLEAN DEFAULT FALSE,

  INDEX idx_email (email),
  INDEX idx_firstName_lastName (firstName, lastName),
  INDEX idx_createdAt (createdAt DESC)
);
```

#### Profiles Table
```sql
CREATE TABLE profiles (
  id BIGSERIAL PRIMARY KEY,
  userId BIGINT UNIQUE NOT NULL,
  summary TEXT,
  website VARCHAR(255),
  phoneNumber VARCHAR(20),
  birthday DATE,
  pronouns VARCHAR(20),
  isPublic BOOLEAN DEFAULT TRUE,

  FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE,
  INDEX idx_userId (userId)
);
```

#### Work History Table
```sql
CREATE TABLE work_history (
  id BIGSERIAL PRIMARY KEY,
  userId BIGINT NOT NULL,
  companyId BIGINT,
  companyName VARCHAR(255) NOT NULL,
  title VARCHAR(255) NOT NULL,
  employmentType VARCHAR(50), -- 'Full-time', 'Part-time', etc.
  location VARCHAR(100),
  description TEXT,
  startDate DATE NOT NULL,
  endDate DATE,
  isCurrent BOOLEAN DEFAULT FALSE,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE,
  INDEX idx_userId_isCurrent (userId, isCurrent),
  INDEX idx_companyId (companyId)
);
```

#### Connections Table
```sql
CREATE TABLE connections (
  id BIGSERIAL PRIMARY KEY,
  userId1 BIGINT NOT NULL,
  userId2 BIGINT NOT NULL,
  status VARCHAR(20) NOT NULL, -- 'connected', 'blocked'
  connectedAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (userId1) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (userId2) REFERENCES users(id) ON DELETE CASCADE,
  UNIQUE (userId1, userId2),
  CHECK (userId1 < userId2), -- Prevent duplicate edges
  INDEX idx_userId1 (userId1),
  INDEX idx_userId2 (userId2)
);
```

#### Connection Requests Table
```sql
CREATE TABLE connection_requests (
  id BIGSERIAL PRIMARY KEY,
  senderUserId BIGINT NOT NULL,
  receiverUserId BIGINT NOT NULL,
  message TEXT,
  status VARCHAR(20) NOT NULL, -- 'pending', 'accepted', 'rejected', 'withdrawn'
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  respondedAt TIMESTAMP,

  FOREIGN KEY (senderUserId) REFERENCES users(id) ON DELETE CASCADE,
  FOREIGN KEY (receiverUserId) REFERENCES users(id) ON DELETE CASCADE,
  UNIQUE (senderUserId, receiverUserId),
  INDEX idx_receiverUserId_status (receiverUserId, status),
  INDEX idx_senderUserId (senderUserId)
);
```

#### Posts Table
```sql
CREATE TABLE posts (
  id BIGSERIAL PRIMARY KEY,
  authorId BIGINT NOT NULL,
  content TEXT NOT NULL,
  mediaUrls TEXT[], -- JSON array
  visibility VARCHAR(20) NOT NULL, -- 'public', 'connections_only', 'private'
  likeCount BIGINT DEFAULT 0,
  commentCount BIGINT DEFAULT 0,
  shareCount BIGINT DEFAULT 0,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updatedAt TIMESTAMP,
  isDeleted BOOLEAN DEFAULT FALSE,

  FOREIGN KEY (authorId) REFERENCES users(id) ON DELETE CASCADE,
  INDEX idx_authorId_createdAt (authorId, createdAt DESC),
  INDEX idx_createdAt_visibility (createdAt DESC, visibility),
  INDEX idx_likeCount (likeCount DESC)
);
```

#### Messages Table
```sql
CREATE TABLE messages (
  id BIGSERIAL PRIMARY KEY,
  conversationId BIGINT NOT NULL,
  senderId BIGINT NOT NULL,
  content TEXT NOT NULL,
  mediaUrl VARCHAR(255),
  status VARCHAR(20) NOT NULL, -- 'sent', 'delivered', 'read'
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  readAt TIMESTAMP,

  FOREIGN KEY (conversationId) REFERENCES conversations(id) ON DELETE CASCADE,
  FOREIGN KEY (senderId) REFERENCES users(id),
  INDEX idx_conversationId_createdAt (conversationId, createdAt DESC),
  INDEX idx_senderId (senderId),
  INDEX idx_status (status)
);
```

#### Conversations Table
```sql
CREATE TABLE conversations (
  id BIGSERIAL PRIMARY KEY,
  participant1Id BIGINT NOT NULL,
  participant2Id BIGINT NOT NULL,
  lastMessageAt TIMESTAMP,
  lastMessageSenderId BIGINT,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (participant1Id) REFERENCES users(id),
  FOREIGN KEY (participant2Id) REFERENCES users(id),
  UNIQUE (participant1Id, participant2Id),
  INDEX idx_participant1Id_lastMessageAt (participant1Id, lastMessageAt DESC),
  INDEX idx_participant2Id_lastMessageAt (participant2Id, lastMessageAt DESC)
);
```

#### Skills Table
```sql
CREATE TABLE skills (
  id BIGSERIAL PRIMARY KEY,
  userId BIGINT NOT NULL,
  skillName VARCHAR(100) NOT NULL,
  endorsementCount BIGINT DEFAULT 0,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE,
  UNIQUE (userId, skillName),
  INDEX idx_userId (userId),
  INDEX idx_endorsementCount (endorsementCount DESC)
);
```

#### Skill Endorsements Table
```sql
CREATE TABLE skill_endorsements (
  id BIGSERIAL PRIMARY KEY,
  endorserId BIGINT NOT NULL,
  skillId BIGINT NOT NULL,
  createdAt TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

  FOREIGN KEY (endorserId) REFERENCES users(id),
  FOREIGN KEY (skillId) REFERENCES skills(id) ON DELETE CASCADE,
  UNIQUE (endorserId, skillId),
  INDEX idx_skillId (skillId)
);
```

---

## 5. High-Level Design

### Architecture Diagram
```
                        ┌──────────────────────────────┐
                        │     CDN (CloudFront)         │
                        │ (Profile images, Articles)   │
                        └──────────────┬────────────────┘
                                       │
        ┌──────────────────────────────┼──────────────────────────────┐
        │                              │                              │
   ┌────▼────┐                  ┌─────▼──────┐              ┌────────▼────────┐
   │  Web    │                  │   Mobile   │              │   WebSocket     │
   │ Clients │                  │   Apps     │              │ Real-time Gate  │
   └────┬────┘                  └─────┬──────┘              └────────┬────────┘
        │                              │                              │
        └──────────────────────────────┼──────────────────────────────┘
                                       │
                        ┌──────────────▼────────────────┐
                        │  API Gateway / Load Balancer  │
                        │  (nginx / ALB)                │
                        │  Rate Limiting, Auth Cache    │
                        └──────────────┬────────────────┘
                                       │
        ┌──────────────────────────────┼──────────────────────────────┐
        │                              │                              │
   ┌────▼──────────┐          ┌────────▼────────┐        ┌───────────▼──────┐
   │   Profile     │          │   Messaging     │        │   Feed Service   │
   │   Service     │          │   Service       │        │                  │
   │               │          │                 │        │ - Feed algorithm │
   │ - Profile GET │          │ - 1:1 messaging │        │ - Cache mgmt     │
   │ - Search      │          │ - Delivery stat │        │ - Post ranking   │
   │ - Connections │          │ - Read receipts │        │                  │
   │ - Recommend   │          │ - Encryption    │        │                  │
   └────┬──────────┘          └────────┬────────┘        └───────────┬──────┘
        │                              │                              │
        └──────────────────────────────┼──────────────────────────────┘
                                       │
        ┌──────────────────────────────┼──────────────────────────────┐
        │                              │                              │
   ┌────▼──────────┐          ┌────────▼────────┐        ┌───────────▼──────┐
   │    Redis      │          │   PostgreSQL    │        │  Elasticsearch   │
   │    Cluster    │          │   (Primary DB)  │        │  (Full-Text)     │
   │               │          │                 │        │                  │
   │ - Sessions    │          │ Sharded by:     │        │ - User index     │
   │ - Hot Profiles│          │ - userId        │        │ - Job index      │
   │ - User Feeds  │          │ - companyId     │        │ - Article index  │
   │ - Messages    │          │ - conversationId│        │                  │
   │ - Ranking     │          │                 │        │                  │
   └────┬──────────┘          └────────┬────────┘        └───────────┬──────┘
        │                              │                              │
        └──────────────────────────────┼──────────────────────────────┘
                                       │
        ┌──────────────────────────────┼──────────────────────────────┐
        │                              │                              │
   ┌────▼──────────┐          ┌────────▼────────┐        ┌───────────▼──────┐
   │   Message     │          │   Graph DB      │        │    S3 / GCS      │
   │   Queue       │          │   (Neo4j)       │        │  (Document Store)│
   │  (Kafka)      │          │                 │        │                  │
   │               │          │ - Connections   │        │ - Resumes        │
   │ - Feed events │          │ - Recommendations│       │ - Articles       │
   │ - Post events │          │ - Network graph │        │ - Attachments    │
   │ - Messages    │          │                 │        │                  │
   └─────┬─────────┘          └────────────────┘        └──────────────────┘
         │
    ┌────▼──────────┐
    │ Real-time     │
    │ Service       │
    │ (Messages,    │
    │  Notifications)
    └───────────────┘
```

### Component Responsibility Table

| Component | Responsibility | Technology | Scale |
|-----------|-----------------|-----------|-------|
| API Gateway | Request routing, rate limiting | nginx/ALB | 1.67K QPS |
| Profile Service | Profile CRUD, search, recommendations | Node.js/Python | 10 instances |
| Messaging Service | 1:1 messaging, delivery tracking, encryption | Go | 15 instances |
| Feed Service | Feed generation, post ranking, caching | Java | 10 instances |
| Redis Cluster | Session, profiles, messages, feed cache | Redis Cluster | 2.5TB total |
| PostgreSQL | Authoritative data, profiles, connections | PostgreSQL (Sharded) | 5 shards |
| Elasticsearch | User/job/article search with relevance | Elasticsearch | 30 nodes |
| Neo4j | Connection graph, PYMK recommendations | Neo4j | 10GB working set |
| Kafka | Feed events, messaging events, notifications | Apache Kafka | 5 brokers |
| Real-time Service | WebSocket connections, live notifications | Node.js | 10 instances |
| S3/GCS | Resumes, articles, media files | S3/GCS | 50TB |

### Core Workflow: Profile View & Connection Request

```mermaid
sequenceDiagram
    actor User
    participant Client
    participant APIGateway
    participant ProfileService
    participant Redis
    participant PostgreSQL
    participant Neo4j
    participant Kafka

    User->>Client: Navigate to profile (user_target)
    Client->>APIGateway: GET /api/v1/users/{userId}/profile

    APIGateway->>APIGateway: Validate auth, rate limit

    APIGateway->>ProfileService: Route to Profile Service

    ProfileService->>Redis: GET profile:{userId}:data
    alt Cache Hit (< 1 hour old)
        Redis-->>ProfileService: Profile cached
    else Cache Miss
        ProfileService->>PostgreSQL: SELECT * FROM users, profiles, work_history...
        Note over PostgreSQL: Single shard query using userId hash
        PostgreSQL-->>ProfileService: User profile data

        ProfileService->>PostgreSQL: SELECT * FROM skills WHERE userId
        PostgreSQL-->>ProfileService: Skills with endorsement counts

        ProfileService->>PostgreSQL: SELECT * FROM skill_endorsements WHERE skillId IN (...)
        PostgreSQL-->>ProfileService: Endorsements by viewer
    end

    ProfileService->>PostgreSQL: Check connection status between viewer and target
    PostgreSQL-->>ProfileService: Status (connected, pending, not_connected)

    ProfileService->>Neo4j: Count mutual connections (MATCH path)
    Neo4j-->>ProfileService: Mutual count = 45

    ProfileService->>Redis: SET profile:{userId}:data (cache) EX 3600
    ProfileService-->>APIGateway: Complete profile object

    APIGateway-->>Client: 200 OK {profile data}
    Client-->>User: Render profile view

    par Connection Request Flow
        User->>Client: Click "Connect" button
        Client->>APIGateway: POST /api/v1/users/{userId}/connections

        APIGateway->>ProfileService: Route to Profile Service

        ProfileService->>PostgreSQL: Check for existing request/connection
        PostgreSQL-->>ProfileService: None exists

        ProfileService->>PostgreSQL: INSERT connection_request (pending)
        PostgreSQL-->>ProfileService: request_id_123

        ProfileService->>Neo4j: Add temporary edge (viewer, target) weight=0.5

        ProfileService->>Redis: SET connection_request:request_123 (cache)

        ProfileService->>Kafka: Emit ConnectionRequestEvent
        Kafka-->>ProfileService: Event published

        ProfileService-->>APIGateway: {status: pending}
        APIGateway-->>Client: 201 Created
        Client-->>User: Show "Pending" button
    end

    par Async Processing (Kafka)
        Kafka->>NotificationService: Send notification to target user
        Kafka->>RealTimeService: Push notification via WebSocket
        Kafka->>Neo4j: Update connection graph weights
    end
```

### Step-by-Step Workflow Explanation

**Profile View Flow:**
1. User clicks on another user's profile
2. Client sends GET request with viewer's auth token
3. API Gateway validates token and rate-limits by user
4. Profile Service checks Redis for cached profile (1 hour TTL)
5. If cache miss: query PostgreSQL shard using userId hash for profile data
6. Fetch skills table and endorsements for viewer
7. Check connection status in connections table
8. Query Neo4j for mutual connection count (graph operation)
9. Cache complete profile in Redis with 1-hour expiry
10. Return rich profile object with connection recommendations

**Connection Request Flow:**
1. User clicks "Connect" button
2. Profile Service verifies no pending/existing connection
3. INSERT into connection_requests table with "pending" status
4. Add temporary edge in Neo4j with low weight (affects PYMK scoring)
5. Cache request ID in Redis
6. Emit ConnectionRequestEvent to Kafka
7. Target user receives notification via real-time WebSocket
8. Target user can accept/reject within 7 days

---

## 6. Deep Dive: Critical Components

### Component 1: Messaging System & Delivery Guarantees

**Challenge**: Ensure every message delivered in order; handle millions of concurrent conversations; end-to-end encryption

**Solution**: Ordered Kafka topics + transactional writes + encryption at rest/in-transit

```
Message Delivery Architecture:

Ordering Guarantee:
- Kafka topic: messages_{conversationId % 32}
- Partition key: conversationId (ensures same conversation on same partition)
- All messages for conversation in order
- Consumer group: messaging-service-{instance_id}

Delivery Status Tracking:
1. SENT (0-100ms): Message inserted into DB, queued to Kafka
2. DELIVERED (1-2s): Recipient server confirms receipt, updates DB
3. READ (variable): Recipient opens message, triggers read receipt

Message Processing:
1. Client sends POST /messages with encrypted payload
2. Messaging Service receives, validates sender auth
3. INSERT message with status=SENT
4. Publish to Kafka (conversationId partition)
5. Consumer reads from Kafka immediately (< 1ms)
6. Attempt delivery to recipient:
   - If online (WebSocket connected): send via WebSocket, wait for ACK
   - If offline: store in queue, mark as queued
7. Update status to DELIVERED once ACK received
8. When recipient opens conversation: mark all as READ

Encryption:
- Data at rest: AES-256 in PostgreSQL (application-level)
- Data in transit: TLS 1.3 between client & server
- Keys: Per-conversation key, stored in secure key management service

Double Opt-Out on Delete:
- Mark message as deleted in DB (soft delete)
- Don't actually remove from table (audit trail)
- Client-side filtering to hide deleted messages
```

| Aspect | Trade-off | Choice | Rationale |
|--------|-----------|--------|-----------|
| Delivery Guarantee | At-least-once vs Exactly-once | At-least-once with dedup | Simpler, acceptable for messaging |
| Encryption | Client-side vs Server-side | Both | Defense in depth |
| Message Retention | 30 days vs 1 year vs unlimited | 1 year | Balance storage vs retention requirements |
| Ordering | Kafka partition per conversation vs shared | Per-conversation | Guarantees message order for users |
| Soft Delete | Yes vs Hard Delete | Soft delete | Enables recovery, audit trail |

### Component 2: People You May Know (PYMK) Recommendations

**Challenge**: Generate quality recommendations for 300M users; avoid recommending blocked users or duplicate suggestions; handle 500K PYMK requests/day

**Solution**: Graph-based similarity scoring + caching + batch processing

```
PYMK Algorithm:

Scoring Factors:
1. Mutual Connections (weight: 50%):
   - COUNT(connections(viewer) ∩ connections(target)) / total_connections(viewer)
   - More mutual friends = higher score

2. Shared Skills (weight: 20%):
   - Jaccard similarity: |viewer_skills ∩ target_skills| / |viewer_skills ∪ target_skills|

3. Work History Overlap (weight: 20%):
   - Both worked at same company (current or past)
   - Both attended same school

4. Location Similarity (weight: 5%):
   - Same city/region

5. Network Distance (weight: 5%):
   - Shortest path in connection graph (preferring length 2)

Scoring Query (Neo4j):
MATCH (viewer:User {id: $viewerId})
MATCH (target:User {id: $targetId})
MATCH path_mutual = (viewer)-[:CONNECTED_TO]-(mutual)-[:CONNECTED_TO]-(target)
WHERE target NOT IN viewer.blocked AND target.id != viewer.id
WITH target,
     COUNT(DISTINCT mutual) AS mutual_count,
     size((target)-[:CONNECTED_TO]-()) AS target_connection_count
WITH target,
     toFloat(mutual_count) / target_connection_count AS mutual_score,
     0 // Other factors added here
RETURN target, mutual_score ORDER BY mutual_score DESC
LIMIT 10

Caching Strategy:
- PYMK results cached for 7 days in Redis
- Key: pymk:{userId}:list
- Updated in batch job (runs every 6 hours)
- Batch job for each user:
  a) Query Neo4j with above algorithm
  b) Filter: no pending requests, not blocked, not already connected
  c) Cache top 50 recommendations
  d) Periodic (every 24 hrs): refresh with fresh data

Performance:
- Batch job on 300M users: 2 hours using 100 Neo4j instances
- Recommendation latency: < 100ms (from Redis cache)
- Neo4j sharding: By userId (ensure locality)
```

| Aspect | Trade-off | Choice | Rationale |
|--------|-----------|--------|-----------|
| Update Frequency | Real-time vs Batch | Batch (6hr) | Recommendations don't need real-time updates |
| Algorithm | Simple similarity vs ML | Simple (Jaccard, mutual) | Explainable, lower latency |
| Storage | Neo4j vs GraphQL | Neo4j | Native graph queries, better performance |
| Scoring Factors | 5 vs 10 vs 20 | 5 major factors | 95% of quality from top factors |

### Component 3: Message Delivery at Scale (Sharding)

**Challenge**: 300M users × 1000 avg messages = 300B messages total; need fast retrieval for conversation view

**Solution**: Conversation-based sharding + indexed message storage

```
Conversation Sharding Strategy:

Primary Index:
- Conversations table: hash(participant1Id, participant2Id) % 10 shards
- Ensures both participants' conversations on same shard
- Simplifies consistency (both read from same shard)

Example:
- Conversation(user_100, user_200)
- hash(100_200) % 10 = 5
- Stored on PostgreSQL shard 5

Message Storage:
- Separate messages table: keyed by conversationId
- Partitioned: messages_{hash(conversationId) % 32}
- Allows scaling beyond conversation table

Query Optimization:
SELECT m.* FROM messages m
JOIN conversations c ON m.conversationId = c.id
WHERE c.participant1Id = {userId} OR c.participant2Id = {userId}
ORDER BY c.lastMessageAt DESC
LIMIT 20

Index: (participant1Id, lastMessageAt DESC), (participant2Id, lastMessageAt DESC)
Result: < 50ms for conversation list

GET single conversation:
SELECT * FROM messages
WHERE conversationId = {conversationId}
ORDER BY createdAt DESC
LIMIT 20 OFFSET {offset}

Index: (conversationId, createdAt DESC)
Result: < 20ms

Retention Policy:
- Active conversations (last message < 90 days): Keep all messages
- Inactive conversations (last message > 90 days): Archive to S3, delete from hot DB
- User deletion: Soft-delete messages (don't show in UI, keep in audit log)
```

| Aspect | Trade-off | Choice | Rationale |
|--------|-----------|--------|-----------|
| Sharding Key | userId vs conversationId | conversationId | Better query performance, less JOIN |
| Message Retention | 30 days vs 1 year vs unlimited | 1 year | Regulatory requirement (GDPR) |
| Archival | S3 vs DynamoDB | S3 | Cost-effective, rare access pattern |
| Soft Delete | Yes vs Hard Delete | Soft delete | Compliance, recovery, audit trail |
| Duplication | Dedup on read vs write | Write dedup | Lower read latency |

---

## 7. Scalability & Performance

### Horizontal Scaling Per Layer

#### Profile Service
```
Load: 667 QPS
Instances: 10 (avg 67 QPS/instance)
Scaling: +2 instances if latency > 200ms or CPU > 70%

Auto-scaling Policy:
- Scale up: p99 latency > 200ms OR CPU > 70%
- Scale down: p99 latency < 100ms AND CPU < 30%
- Cooldown: 5 minutes before next scale action
```

#### Messaging Service
```
Load: 250 QPS (send), 500 QPS (receive)
Instances: 15 (avg 50 QPS send + 33 QPS receive)
Scaling: +3 instances if Kafka consumer lag > 30 seconds

Kafka Consumer Configuration:
- Partitions: 32 (allow 32 parallel consumers)
- Consumer group: messaging-service-group
- Lag monitoring: Alert if > 5 minutes
```

#### Feed Service
```
Load: 500 QPS
Instances: 10 (avg 50 QPS/instance)
Scaling: +2 instances if feed generation latency > 500ms

Feed Generation Bottleneck:
- Typically: Redis cache hit (< 50ms)
- Cache miss: Query sharded PostgreSQL + Neo4j (200-300ms)
- Recommend: Keep cache TTL at 1 hour
```

#### Database Sharding
```
Primary: PostgreSQL (sharded by userId)
- 5 shards (can scale to 10 if needed)
- Replication: 2 read replicas per shard
- Load: ~300 QPS per shard
- Scaling: Add replica if replication lag > 1 second

Sharding Key:
- Users, profiles, work_history: hash(userId) % 5
- Conversations: hash(participant1, participant2) % 5
- Cross-shard query example: "search all users by name"
  - Query all 5 shards in parallel
  - Merge at application layer
  - Latency: 50ms per shard, total ~100ms
```

#### Redis Caching
```
Topology: Redis Cluster with 6 nodes (3 master, 3 replica)
Consistent hashing: hash(key) % 6

Hot Data (eviction: LRU):
- Profiles: 100M profiles × 5KB = 500GB
- Conversations: 50M × 1KB = 50GB
- Messages: 500GB (recent messages)
- Feed cache: 200GB
- Total: 1.25TB used / 1.5TB allocated = 83% utilization

Memory pressure:
- If > 85% utilization: increase cluster by 2 nodes
- LRU eviction kicks in at 100%
```

### Performance Optimizations

**Caching Strategy**:
- User profiles: 4-hour TTL (not as time-sensitive as feed)
- Conversations: 1-hour TTL (message list frequently checked)
- PYMK recommendations: 7-day TTL (batch updated every 6 hours)
- Search results: 30-minute TTL (less relevant after time passes)

**Query Optimization**:
- Composite indexes: (userId, createdAt DESC) for feed queries
- Covering indexes: all needed columns in index to avoid table lookups
- Pagination: use keyset pagination instead of OFFSET for large datasets
- Lazy loading: fetch additional details (work history, education) on demand

**Batch Operations**:
- Bulk message insertion during peak hours
- Batch notifications (send 1000 together instead of 1 each)
- Offline indexing in Elasticsearch (don't block reads)

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Recovery

| Failure Scenario | Impact | Detection | Recovery |
|-----------------|--------|-----------|----------|
| PostgreSQL Primary Down | Profile writes blocked | Health check fail | Auto-failover to replica (30-60sec) |
| Redis Node Down | 1/6 cache misses (17% loss) | Cluster detects | Rebalance, query PostgreSQL |
| Messaging Service Crash | 1/15 active connections drop | Health check timeout | Automatic restart, reconnect via WebSocket |
| Kafka Broker Down | Event processing delayed | Broker health check | Replica broker takes over |
| Elasticsearch Down | Search unavailable | Query timeout | Fallback to PostgreSQL LIKE query |
| Network Partition | Temporary message loss risk | Health monitoring | Prefer availability, reconcile on recovery |

### Data Durability

```
Profile Data Durability:
1. Synchronous: Write to PostgreSQL primary (fsync=on)
2. Replication: Async replica (< 100ms lag)
3. Backup: Daily snapshot to S3
4. RTO: 30-60 seconds (failover to replica)
5. RPO: < 1 minute (acceptable for profiles)

Message Data Durability:
1. Synchronous: Write to messages table + Kafka queue
2. Kafka replication: 3 brokers
3. Backup: Archive to S3 after 30 days
4. RTO: < 5 seconds (read from replica)
5. RPO: 0 seconds (synchronous)
6. GDPR compliance: 1-year retention in hot storage

Multi-Region:
- Primary: us-east-1 (write operations)
- Standby: us-west-2 (read replicas)
- DR: eu-west-1 (read-only backups)
- Failover: Promote standby to primary (5-10 minutes)
```

### High Availability Configuration

```
Service Availability Targets:
- Profile Service: 99.95% (2.16 hours/month downtime)
- Messaging Service: 99.99% (4.32 minutes/month downtime)
- Feed Service: 99.95%
- Database: 99.99%
- Overall: 99.9% (43 minutes/month)

Redundancy:
- No single point of failure
- All critical services: 10+ instances
- Database: replicated across 3+ zones
- Kafka: 5 brokers across zones
- Redis: 3 master nodes + 3 replicas

Graceful Degradation:
- Profile service down: Redirect to read replica (eventual consistency)
- Messaging down: Queue in Kafka, retry on recovery
- Feed down: Serve cached feed (< 1 hour old)
- Search down: Disable search feature (not critical path)
```

---

## 9. Monitoring & Observability

### Key Metrics

| Category | Metric | Alert Threshold | Tool |
|----------|--------|-----------------|------|
| Latency | Profile load p99 | > 300ms | Datadog |
| Latency | Feed generation p99 | > 500ms | Datadog |
| Latency | Message send p99 | > 100ms | Datadog |
| Latency | Search p99 | > 1000ms | Datadog |
| Throughput | QPS | < 1.5K (90% capacity) | Prometheus |
| Error Rate | API 5xx errors | > 0.1% | Datadog |
| Error Rate | Message delivery failures | > 0.01% | Custom |
| Database | Query latency p99 | > 100ms | RDS CloudWatch |
| Database | Replication lag | > 5 seconds | Custom metric |
| Cache | Redis memory usage | > 85% of allocated | Redis CLI |
| Cache | Hit ratio | < 75% | Redis stats |
| Queue | Kafka consumer lag | > 10 minutes | Kafka monitoring |
| Connections | Active WebSocket | < 1M (capacity: 2M) | Custom |
| Business | New connections/day | Trending down > 10% | Custom dashboard |
| Business | Message send volume | Down > 5% | Custom dashboard |

### Logging Strategy

```
Structured Logging (ELK Stack):

Critical Events:
{
  "timestamp": "2026-03-17T10:00:00Z",
  "trace_id": "xyz-123",
  "user_id": "user_456",
  "event_type": "profile_view",
  "target_user_id": "user_789",
  "latency_ms": 45,
  "cache_hit": true,
  "status": "success"
}

{
  "timestamp": "2026-03-17T10:05:00Z",
  "trace_id": "abc-789",
  "sender_id": "user_456",
  "receiver_id": "user_789",
  "event_type": "message_sent",
  "conversation_id": "conv_123",
  "delivery_status": "delivered",
  "latency_ms": 50,
  "status": "success"
}

{
  "timestamp": "2026-03-17T10:10:00Z",
  "trace_id": "def-000",
  "event_type": "message_delivery_failed",
  "error": "recipient_offline",
  "retry_count": 3,
  "message_id": "msg_abc123",
  "status": "failed"
}

Retention: 30 days in Elasticsearch, 1 year in S3
```

### Distributed Tracing

```
Tool: Jaeger
Sampling: 5% of requests in prod, 100% in staging

Trace Example (Profile View):
- API Gateway (2ms) → validate auth
  - Profile Service (45ms) → build profile
    - Redis (5ms) → cache hit on profile data
    - PostgreSQL (20ms) → fetch connections
    - Neo4j (15ms) → count mutual connections
  - Client response sent

Trace Example (Message Send):
- API Gateway (1ms) → validate auth
  - Messaging Service (50ms) → process message
    - PostgreSQL (20ms) → INSERT message
    - Kafka (10ms) → publish event
    - Redis (5ms) → cache conversation
  - Async: Real-time service pushes to recipient

Critical Alarms:
- Trace p99 > 2 seconds
- Any service span > 1 second
- Database query > 500ms
```

---

## 10. Trade-offs & Alternatives

### Major Design Decisions

| Decision | Choice | Alternative | Trade-off |
|----------|--------|------------|-----------|
| **Sharding Key** | userId | conversationId | userId: simpler queries, eventual consistency |
| **Message Delivery** | At-least-once | Exactly-once | At-least-once: simpler, acceptable duplicate tolerance |
| **Encryption** | Client-side + Server-side | Server-side only | Both: defense in depth, 10% latency overhead |
| **Feed Cache TTL** | 1 hour | 24 hours | 1hr: fresher, 24hr: better ratio (75% vs 90%) |
| **Recommendations** | Batch (6hr) | Real-time | Batch: cheaper, 6-hour staleness acceptable |
| **Search** | Elasticsearch | PostgreSQL LIKE | ES: 50x faster, costs 3x more |
| **Graph DB** | Neo4j | PostgreSQL (nested) | Neo4j: natural graphs, PostgreSQL: simpler |

### Alternative Architectures

**Option 1: No Sharding (Single PostgreSQL)**
- Single primary + replicas
- Simpler operations, no cross-shard joins
- Trade-off: Max 1000 QPS bottleneck, not suitable for LinkedIn scale
- Suitable for: Early stage (10M users)

**Option 2: Event Sourcing for Messages**
- Store all message mutations as events (sent, delivered, read)
- Replay events to reconstruct state
- Trade-off: 3x storage, complex operational model, slower reads
- Suitable for: Compliance-heavy systems, not real-time messaging

**Option 3: Pull-Based Notifications (vs. WebSocket Push)**
- Clients poll for new messages every 5 seconds
- No persistent connections
- Trade-off: 500ms latency increase, no real-time feel
- Suitable for: Reduced infrastructure, not messaging focus

**Option 4: Single Database (No Sharding) with Read Replicas**
- PostgreSQL primary + 10 read replicas
- Route all reads to replicas, writes to primary
- Trade-off: Write bottleneck at primary, eventual consistency issues
- Suitable for: Read-heavy system (80/20 read/write)

---

## 11. Summary

LinkedIn's system design serves 300M MAU with 1.67K peak QPS across profiles, messaging, feed, and search. The architecture uses PostgreSQL sharding by userId with Redis caching for hot profiles and conversation data, Neo4j for connection graph and PYMK recommendations, and Elasticsearch for full-text search. Critical components include at-least-once message delivery with Kafka ordering guarantees, batch-processed PYMK recommendations (updated every 6 hours), and profile caching with 4-hour TTL. The system employs 10+ instances per critical service with auto-scaling on latency thresholds, supports 99.99% availability through multi-region replication and automated failover, and encrypts messages end-to-end. Monitoring via Datadog, Prometheus, and ELK provides observability into profile load latency, message delivery, cache hit ratios, and business metrics.

---

## 12. References

- [Designing Data-Intensive Applications](https://dataintensive.fund/) - Martin Kleppmann
- [Building Real-time Applications with WebSockets](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket) - MDN
- [PostgreSQL Sharding Patterns](https://wiki.postgresql.org/wiki/Replication,_Clustering,_and_Connection_Pooling)
- [Neo4j Graph Database Tutorial](https://neo4j.com/docs/operations-manual/current/)
- [Kafka Event Sourcing](https://kafka.apache.org/documentation/)
- [Elasticsearch Full-Text Search Guide](https://www.elastic.co/guide/en/elasticsearch/reference/current/)
- [End-to-End Encryption Best Practices](https://signal.org/docs/) - Signal Protocol
- [Redis Cluster Setup](https://redis.io/docs/management/scaling/)
- [Facebook Messaging Infrastructure](https://engineering.fb.com/2014/10/09/production-engineering/under-the-hood-building-timeline/) - Facebook Engineering
- [Twitter's Personalization Architecture](https://blog.twitter.com/engineering/en_us/topics/infrastructure/2019/our-approach-to-building-a-scalable-realtime-feed-with-better-relevance.html)
