# System Design: Email / Mail Server (Gmail, Outlook, ProtonMail)

## 1. Requirements Clarification

### Functional Requirements (FRs)
1. Send and receive emails (SMTP, POP3, IMAP)
2. User authentication and account creation
3. Store and retrieve emails with full-text search
4. Organize emails into folders and labels
5. Support attachments (files, inline images)
6. Spam and phishing detection
7. Email forwarding and auto-reply
8. Address book and contact management
9. Multi-device sync (mobile, desktop, web)
10. Email signatures and templates

### Non-Functional Requirements (NFRs)
1. **Latency**: Send/receive < 2s, search < 500ms P99
2. **Availability**: 99.95% uptime
3. **Durability**: Zero message loss (permanent storage)
4. **Scale**: 1 billion users, 10 million DAU, 500 million emails/day
5. **Storage**: 100 GB/user average (15 PB total)
6. **Throughput**: 5,787 RPS (emails/sec) average
7. **Scalability**: Horizontal scaling across regions
8. **Compliance**: GDPR, PCI-DSS (for integrations)

### Out of Scope
- Advanced ML-based spam filtering (basic rules)
- Calendar/task integration (separate system)
- Advanced email encryption (basic TLS)
- Mobile app-specific optimizations
- Video conferencing integration

---

## 2. Back-of-the-Envelope Estimation

### Scale Metrics
- **Total Users**: 1 billion
- **DAU**: 10 million (1% of users)
- **Emails/Day**: 500 million (avg 50 per user/day)
- **Emails/Second**: 500M / 86,400 ≈ 5,787 RPS
- **Peak RPS**: 5,787 × 2 = 11,574 RPS
- **Attachments**: 10% of emails have attachments

### Storage Estimation

**Email Data**:
- 500M emails/day × 365 days × 10 years = 1.825 trillion emails
- Average email size: 75 KB (with headers, body, minimal inline)
- Total: 1.825T × 75 KB ≈ 136.9 PB (before replication)
- With replication (3x): ~410 PB

**Practical**: Compression (gzip ~60% ratio) → 55 PB compacted

**Attachments Storage**:
- 500M × 10% = 50M attachments/day
- Average size: 2 MB (mix of small docs, images, rarely large files)
- Daily: 50M × 2 MB = 100 TB/day
- Yearly: 100 TB × 365 = 36.5 PB/year
- 10 years: 365 PB (mostly for archive)

**User Metadata** (contacts, labels, settings):
- 1B users × 100 KB (50 contacts, 20 labels, settings) = 100 TB

**Index Data** (for full-text search)**:
- 1.825T emails × 500 bytes index = 912.5 PB (unfeasible)
- **Solution**: Index only recent 2 years (730B emails × 500 bytes = 365 TB)

**Total Storage**:
- Emails (10 years): 55 PB (compressed)
- Attachments (10 years): 365 PB
- Metadata: 100 TB
- Indices: 365 TB
- **Total**: ~420 PB (with replication already factored in)

### Bandwidth Estimation

**Inbound (receive)**:
- 5,787 RPS × 75 KB = 434 MB/s

**Outbound (send)**:
- 5,787 RPS × 75 KB = 434 MB/s

**IMAP Sync**:
- 10M DAU × 2 sync ops/hour = 5,555 syncs/sec
- 5,555 × 50 KB (message list) = 277 MB/s

**Search Queries**:
- 10M DAU × 1 search/hour = 2,777 searches/sec
- 2,777 × 100 KB (results) = 277 MB/s

**Total**: ~1.4 GB/s average bandwidth

### Cache Requirements

**Email Index Cache** (recent emails, 1-week hot):
- 500M × 7 days = 3.5B emails
- Per email: 1 KB metadata = 3.5 TB

**User Session Cache**:
- 10M DAU × 1 KB = 10 GB

**Folder/Label Cache**:
- 1B users × 10 KB = 10 TB

**Search Result Cache**:
- Cache top 100 searches: 100 × 10 MB = 1 GB

**Total Cache**: ~15-20 TB (Redis)

---

## 3. API Design

### REST/IMAP Endpoints

#### Authentication & Account
```
POST /api/v1/auth/signup
  Request: { email, password, name }
  Response: { user_id, access_token, refresh_token }

POST /api/v1/auth/login
  Request: { email, password }
  Response: { access_token, refresh_token, expires_in }

POST /api/v1/auth/refresh
  Request: { refresh_token }
  Response: { access_token, expires_in }

GET /api/v1/users/profile
  Response: { user_id, email, name, storage_used, storage_limit }
```

#### Email Send/Receive
```
POST /api/v1/emails/send
  Request: {
    to: ["recipient@example.com"],
    cc: [...],
    bcc: [...],
    subject: "...",
    body: "...",
    attachments: [{ filename, size, mime_type }]
  }
  Response: { message_id, timestamp, status: "sent" }

GET /api/v1/emails/{folder}?limit=50&offset=0
  Query params: folder=inbox, sent, drafts, spam
  Response: {
    emails: [{
      message_id, from, to, subject, timestamp,
      is_read, has_attachments, snippet
    }],
    total_count
  }

GET /api/v1/emails/{message_id}
  Response: {
    message_id, from, to, subject, body, attachments,
    timestamp, is_read, labels, thread_id
  }

PUT /api/v1/emails/{message_id}
  Request: { is_read, labels: [...], archive: false, delete: false }
  Response: { message_id, updated_at }

DELETE /api/v1/emails/{message_id}
  Response: { message_id, deleted_at }
```

#### Folder & Label Management
```
GET /api/v1/labels
  Response: [{ label_id, name, color, unread_count }]

POST /api/v1/labels
  Request: { name, color }
  Response: { label_id, name, color }

POST /api/v1/emails/{message_id}/labels
  Request: { label_ids: [...] }
  Response: { message_id, labels: [...] }
```

#### Search
```
GET /api/v1/search?q={query}&folder={folder}&from_date={date}&to_date={date}
  Response: {
    results: [{
      message_id, from, subject, snippet, timestamp
    }],
    total_count
  }
```

#### Contacts
```
GET /api/v1/contacts
  Response: [{ contact_id, email, name, phone }]

POST /api/v1/contacts
  Request: { email, name, phone }
  Response: { contact_id, created_at }
```

#### IMAP Protocol (Simplified)
```
IMAP4rev1 (RFC 3501)
- AUTHENTICATE LOGIN (OAuth2)
- SELECT INBOX
- FETCH 1:10 (FLAGS BODY STRUCTURE)
- SEARCH SINCE 1-Jan-2026
- APPEND INBOX {500} (message data)
```

---

## 4. Data Model / Schema Design

### Database Choice Justification
- **Primary Store**: Sharded PostgreSQL for emails and metadata
  - Partitioned by user_id (hash sharding) to scale horizontally
  - Time-partitioned within each shard
  - ACID for consistency

- **Cache**: Redis for session, recent emails, search results

- **Search Engine**: Elasticsearch for full-text email search

- **Blob Storage**: S3 for attachments, large backups

- **Archive Store**: Glacier/cold storage for emails > 2 years old

### Schema Design

#### Users Table
```sql
CREATE TABLE users (
  user_id BIGINT PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(256) NOT NULL,
  full_name VARCHAR(255),
  profile_picture_url VARCHAR(512),
  recovery_email VARCHAR(255),
  phone_number VARCHAR(20),
  storage_limit_bytes BIGINT DEFAULT 15000000000, -- 15 GB default
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP,
  last_login_at TIMESTAMP,
  is_active BOOLEAN DEFAULT true,
  is_verified BOOLEAN DEFAULT false
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_created ON users(created_at DESC);
```

#### Contacts Table
```sql
CREATE TABLE contacts (
  contact_id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL REFERENCES users(user_id),
  email VARCHAR(255) NOT NULL,
  name VARCHAR(255),
  phone VARCHAR(20),
  notes TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP,
  UNIQUE(user_id, email)
);

CREATE INDEX idx_contacts_user ON contacts(user_id);
```

#### Labels Table
```sql
CREATE TABLE labels (
  label_id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL REFERENCES users(user_id),
  name VARCHAR(255) NOT NULL,
  color VARCHAR(7),
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(user_id, name)
);

CREATE INDEX idx_labels_user ON labels(user_id);
```

#### Emails Table (Sharded by user_id, Partitioned by date)
```sql
CREATE TABLE emails_shard_0 (
  message_id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL,
  thread_id BIGINT,
  from_address VARCHAR(255) NOT NULL,
  to_addresses TEXT[] NOT NULL, -- array of emails
  cc_addresses TEXT[],
  bcc_addresses TEXT[],
  subject VARCHAR(500),
  body TEXT,
  html_body TEXT,
  timestamp TIMESTAMP NOT NULL,
  received_at TIMESTAMP DEFAULT NOW(),
  is_read BOOLEAN DEFAULT false,
  is_archived BOOLEAN DEFAULT false,
  is_deleted BOOLEAN DEFAULT false,
  deleted_at TIMESTAMP,
  labels BIGINT[], -- array of label IDs
  has_attachments BOOLEAN DEFAULT false,
  size_bytes BIGINT,
  FOREIGN KEY (user_id) REFERENCES users(user_id)
) PARTITION BY RANGE (timestamp);

-- Partition by month
CREATE TABLE emails_shard_0_2026_01 PARTITION OF emails_shard_0
  FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');

CREATE INDEX idx_emails_user_timestamp ON emails_shard_0(user_id, timestamp DESC);
CREATE INDEX idx_emails_thread ON emails_shard_0(thread_id);
CREATE INDEX idx_emails_from ON emails_shard_0(from_address);

-- Create shards 1-63 with same schema
CREATE TABLE emails_shard_1 (...) PARTITION BY RANGE (timestamp);
-- ... shard_2, shard_3, ... shard_63
```

#### Email Content Table (For Large Body Storage)
```sql
CREATE TABLE email_content (
  content_id BIGINT PRIMARY KEY,
  message_id BIGINT NOT NULL UNIQUE REFERENCES emails_shard_0(message_id),
  body TEXT,
  html_body TEXT,
  size_bytes BIGINT,
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_content_message ON email_content(message_id);
```

#### Attachments Table
```sql
CREATE TABLE attachments (
  attachment_id BIGINT PRIMARY KEY,
  message_id BIGINT NOT NULL,
  filename VARCHAR(512) NOT NULL,
  mime_type VARCHAR(100),
  size_bytes BIGINT,
  s3_key VARCHAR(1024), -- path in S3
  s3_etag VARCHAR(128),
  uploaded_at TIMESTAMP DEFAULT NOW(),
  FOREIGN KEY (message_id) REFERENCES emails_shard_0(message_id)
);

CREATE INDEX idx_attachments_message ON attachments(message_id);
```

#### Threads Table
```sql
CREATE TABLE threads (
  thread_id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL REFERENCES users(user_id),
  subject VARCHAR(500),
  last_message_id BIGINT,
  message_count INT DEFAULT 1,
  has_unread BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(user_id)
);

CREATE INDEX idx_threads_user ON threads(user_id, updated_at DESC);
```

#### Storage Usage Table
```sql
CREATE TABLE storage_usage (
  usage_id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL UNIQUE REFERENCES users(user_id),
  emails_bytes BIGINT DEFAULT 0,
  attachments_bytes BIGINT DEFAULT 0,
  total_bytes BIGINT DEFAULT 0,
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_usage_user ON storage_usage(user_id);
```

#### Sessions Table
```sql
CREATE TABLE sessions (
  session_id VARCHAR(256) PRIMARY KEY,
  user_id BIGINT NOT NULL REFERENCES users(user_id),
  device_type VARCHAR(50), -- web, mobile, desktop
  ip_address VARCHAR(45),
  user_agent TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  expires_at TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(user_id)
);

CREATE INDEX idx_sessions_user ON sessions(user_id);
CREATE INDEX idx_sessions_expires ON sessions(expires_at);
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌──────────────────────────────────────────────────────────────┐
│                    CLIENT LAYER                              │
│    Web (React), Mobile (iOS/Android), Desktop (Electron)     │
└─────────────────────────┬──────────────────────────────────┘
                          │
      ┌───────────────────┼───────────────────┐
      │                   │                   │
      ▼                   ▼                   ▼
  ┌─────────┐        ┌──────────┐      ┌──────────┐
  │  SMTP   │        │  IMAP    │      │ REST API │
  │ (Send)  │        │(Sync)    │      │ Gateway  │
  └────┬────┘        └────┬─────┘      └────┬─────┘
       │                  │                  │
       └──────────────┬───┴──────────────────┘
                      ▼
        ┌─────────────────────────────────┐
        │    Mail Server Cluster          │
        │ (SMTP, IMAP, API Handlers)      │
        └──────────────┬──────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
        ▼              ▼              ▼
    ┌────────┐    ┌───────┐    ┌──────────┐
    │ Sharded│    │ Cache │    │Search    │
    │Postgres│    │(Redis)│    │(ES)      │
    │        │    │       │    │          │
    └────────┘    └───────┘    └──────────┘
        │
        └──────────────┬──────────────┐
                       │              │
                       ▼              ▼
                  ┌────────┐    ┌──────────┐
                  │S3      │    │Archive   │
                  │(Active)│    │(Glacier) │
                  └────────┘    └──────────┘
```

### Component Table

| Component | Technology | Purpose | Instances |
|-----------|-----------|---------|-----------|
| **SMTP Handler** | Postfix, Haraka | Receive emails | 50+ |
| **IMAP Server** | Dovecot, custom | Email sync | 100+ |
| **REST API Server** | Express, Go | Web/mobile API | 100+ |
| **Mail Router** | Custom service | Route emails to shards | 10+ |
| **Spam Filter** | SpamAssassin, ML | Detect spam/phishing | 20+ |
| **Database (Sharded)** | PostgreSQL | Email storage | 64+ shards |
| **Cache** | Redis Cluster | Hot emails, sessions | 100+ nodes |
| **Search** | Elasticsearch | Full-text search | 20-node cluster |
| **Blob Storage** | AWS S3 | Attachments | Multi-region |
| **Archive** | AWS Glacier | Cold storage | Multi-region |
| **Monitoring** | Prometheus, Grafana | Metrics | Centralized |

### Core Workflow & Sequence Diagram

**Workflow: User sends and receives an email**

```mermaid
sequenceDiagram
    participant Sender as Sender<br/>(User A)
    participant SMTP as SMTP<br/>Handler
    participant Router as Mail<br/>Router
    participant DBShard as DB<br/>Shard<br/>(User B)
    participant Cache as Redis<br/>Cache
    participant Recipient as Recipient<br/>(User B)
    participant IMAP as IMAP<br/>Server

    Sender->>SMTP: SMTP RCPT TO: user_b@example.com
    activate SMTP

    SMTP->>SMTP: Validate sender, check spam
    SMTP->>Router: Forward email (to: user_b@example.com)
    activate Router

    Router->>Router: Hash user_b_id % 64 = shard_42
    Router->>DBShard: INSERT email<br/>(message_id, user_id, from, to, subject, body)
    activate DBShard
    DBShard-->>Router: message_id, timestamp
    deactivate DBShard

    Router->>Cache: SET recent_emails:{user_b_id}
    Router->>Cache: INCR unread_count:{user_b_id}

    Router-->>SMTP: OK (250 message accepted)
    deactivate Router

    SMTP-->>Sender: OK (250 message queued)
    deactivate SMTP

    par Async processing
        Router->>ES: Index email (full-text search)
        Router->>Cache: Update folder counts (inbox: +1)
    end

    Recipient->>IMAP: IMAP IDLE (wait for new messages)
    activate Recipient
    activate IMAP

    IMAP->>Cache: GET unread_count:{user_b_id}
    Cache-->>IMAP: unread: 1

    IMAP->>DBShard: SELECT message_id, subject, from<br/>WHERE user_id = user_b_id<br/>AND timestamp > last_sync
    activate DBShard
    DBShard-->>IMAP: [{ message_id, subject, from, ... }]
    deactivate DBShard

    IMAP-->>Recipient: * X EXISTS (1 new message)
    IMAP-->>Recipient: * X RECENT

    Recipient->>IMAP: FETCH 1 (BODY.PEEK[])
    activate IMAP

    IMAP->>DBShard: SELECT body, attachments<br/>WHERE message_id = X
    activate DBShard
    DBShard-->>IMAP: { body, attachments: [...] }
    deactivate DBShard

    IMAP-->>Recipient: Message body + attachments

    Recipient->>Recipient: Display email in client
    deactivate Recipient

    Recipient->>IMAP: STORE 1 +FLAGS (\Seen)
    IMAP->>DBShard: UPDATE emails SET is_read = true
    DBShard-->>IMAP: OK

    IMAP->>Cache: DECR unread_count:{user_b_id}

    deactivate IMAP
```

**Step-by-Step Workflow for Send**:

1. **Sender connects**: User A sends email via SMTP (`MAIL FROM: user_a@example.com`)
2. **SMTP validates**: Check authentication (PLAIN LOGIN), verify domain
3. **Route to recipient**: Parse `RCPT TO: user_b@example.com`
4. **Route to shard**: Hash `user_b_id % 64` to determine target shard (e.g., shard_42)
5. **Insert email**: Write to `emails_shard_42` with message_id, timestamp, user_id
6. **Update cache**:
   - Cache recent emails in Redis: `recent_emails:{user_b_id}`
   - Increment unread count: `INCR unread_count:{user_b_id}`
7. **Acknowledge**: Return `250 OK` to SMTP (message accepted for delivery)
8. **Async indexing**: Elasticsearch indexes email for search
9. **Notification**: Send push notification if User B is offline

**Step-by-Step Workflow for Receive (IMAP)**:

1. **Client connects**: User B connects via IMAP (`AUTHENTICATE LOGIN`)
2. **Select folder**: `SELECT INBOX`
3. **Server checks cache**: Query Redis for unread count
4. **Sync new messages**:
   - Query database: `SELECT * FROM emails_shard_X WHERE user_id = B AND timestamp > last_sync`
   - If new messages, notify client: `* X EXISTS`
5. **Fetch message**: `FETCH 1 (BODY.PEEK[])`
   - Query database for body and attachments
   - Return to client
6. **Mark as read**: `STORE 1 +FLAGS (\Seen)`
   - Update database: `UPDATE emails SET is_read = true`
   - Decrement Redis unread counter
7. **Cache update**: Recent emails stay in Redis for fast subsequent loads

---

## 6. Deep Dive: Critical Components

### A. Email Sharding & Routing Strategy

| Aspect | Challenge | Solution |
|--------|-----------|----------|
| **Scalability** | 1B users, 500M emails/day to single DB | Shard by user_id (consistent hashing), 64 shards |
| **Hot Spots** | Celebrity accounts have 1M emails | Shard further by thread_id within shard if needed |
| **Replication** | Each shard must be replicated | 3-way replication (primary + 2 replicas) |
| **Failover** | Shard primary down | Automatic failover to replica (< 30s) |
| **Resharding** | Need to add capacity | Double shards (64 → 128), re-hash and migrate (online) |

**Shard Distribution**:
```
shard_id = user_id % 64

Shard 0: users 0, 64, 128, 192, ...
Shard 1: users 1, 65, 129, 193, ...
...
Shard 63: users 63, 127, 191, 255, ...

Each shard:
├─ Primary: 64 vCPU, 256 GB RAM
├─ Replica 1: Same spec
└─ Replica 2: Same spec (cross-AZ)
```

### B. Full-Text Search at Scale

| Aspect | Challenge | Solution |
|--------|-----------|----------|
| **Index Size** | 1.8T emails × 500B index = 900 PB | Index only 2-year window (730B emails = 365 TB) + old index archives |
| **Query Latency** | < 500ms P99 | Sharded ES cluster (by user_id), filter before aggregating |
| **Index Updates** | Lag between email insert and searchability | Kafka → ES consumer, 100ms refresh interval |
| **Cost** | ES storage expensive | Tiered indices: hot (0-3 months, fast), warm (3-12 months), cold (1-2 years) |
| **Concurrent Searches** | 10M DAU, 1 search/hour = 2777 searches/sec | ES cluster load-tested for 5k qps |

**ES Index Schema**:
```json
{
  "mappings": {
    "properties": {
      "message_id": { "type": "keyword" },
      "user_id": { "type": "keyword" },
      "from": { "type": "keyword" },
      "to": { "type": "keyword", "ignore_above": 256 },
      "subject": { "type": "text", "analyzer": "standard" },
      "body": { "type": "text", "analyzer": "standard" },
      "timestamp": { "type": "date" },
      "labels": { "type": "keyword" },
      "is_read": { "type": "boolean" }
    }
  }
}
```

### C. Storage Optimization & Tiering

| Aspect | Challenge | Solution |
|--------|-----------|----------|
| **Active Storage** | Recent emails (1-2 years) accessed frequently | SSD in PostgreSQL, indexed in ES |
| **Warm Storage** | Older emails (2-5 years) accessed occasionally | Compressed in S3 Standard |
| **Cold Storage** | Very old emails (5+ years) for compliance | AWS Glacier (cheap, slow access) |
| **Compression** | Reduce storage cost | gzip emails to 60% original size |
| **Deduplication** | Same email to multiple recipients | Store once per shard, reference via pointer |
| **Attachment Storage** | Large files consume space | Store in S3 with versioning, link from DB |

**Storage Tiers**:
```
PostgreSQL (Hot - 1 year of emails):
├─ SSD: 55 PB (3 replicas of compressed)
├─ IOPS: 100k per shard
└─ Cost: $100k/month

S3 Standard (Warm - 1-2 years):
├─ Storage: 55 PB
├─ Access: 100ms latency
└─ Cost: $50k/month

S3 Glacier (Cold - 2+ years):
├─ Storage: 110 PB
├─ Access: 1-5 hour retrieval
└─ Cost: $10k/month
```

---

## 7. Scalability & Performance

### Per-Layer Scaling

#### SMTP Handler
- **Throughput**: 200 emails/sec per instance
- **11,574 RPS peak** → 60+ SMTP instances
- **Load balancing**: Round-robin with sticky sessions (SMTP state)
- **Scaling**: Add instance if CPU > 70%

#### IMAP Server
- **Connections**: 5,000 concurrent per instance
- **10M DAU** → 2,000 instances (5M / 2500 per instance)
- **Scaling**: Add instance if memory > 80%
- **IDLE optimization**: Keep-alive every 29 min (RFC)

#### REST API
- **Throughput**: 1000 RPS per instance
- **11,574 RPS** → 15+ instances
- **Caching**: Redis for user profile, recent emails
- **CDN**: Static assets via CloudFlare

#### Database Shards (64 shards)
- **Throughput per shard**: 200 writes/sec, 500 reads/sec
- **Peak**: 11,574 writes / 64 = 180 writes/shard (ok)
- **Per shard**: 64 vCPU, 256 GB RAM
- **Replication**: 3-way (primary + 2 replicas)
- **Partitioning**: By month (emails_shard_X_2026_01, ...)

#### Elasticsearch
- **Cluster size**: 20-30 data nodes
- **Per node**: 16 vCPU, 64 GB RAM, 2 TB NVMe
- **Shards**: 64 (one per user shard)
- **Replicas**: 2 per shard (3 copies total)
- **Indexing throughput**: 10,000 docs/sec per node

#### Redis Cache
- **Cluster size**: 100+ nodes
- **Per node**: 64 GB memory
- **Keyspace**: Partition by user_id (consistent hashing)
- **Hit ratio target**: > 80%

### Query Optimization

```sql
-- Get inbox (cache-hit 90% of time)
SELECT message_id, from, subject, timestamp, is_read
FROM emails_shard_42
WHERE user_id = 12345 AND is_archived = false AND is_deleted = false
ORDER BY timestamp DESC LIMIT 50;
-- Index: idx_emails_user_timestamp

-- Get unread count
SELECT COUNT(*) FROM emails_shard_42
WHERE user_id = 12345 AND is_read = false;
-- Serve from Redis cache: unread_count:{user_id}

-- Get thread
SELECT message_id, from, subject, timestamp FROM emails_shard_42
WHERE thread_id = 999
ORDER BY timestamp ASC;
-- Index: idx_emails_thread
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Failure | Impact | Detection | Recovery |
|---------|--------|-----------|----------|
| **Shard Primary Down** | Cannot write to shard | Connection fails | Failover to replica (< 30s) |
| **Shard Replica Down** | Reduced read capacity | Replica heartbeat fails | Promote secondary, spin new |
| **ES Cluster Degraded** | Search slow/unavailable | Query timeout | Query fallback to database (slower) |
| **IMAP Server Down** | Users cannot sync | Connection drop | Reconnect to another IMAP instance |
| **SMTP Down** | Cannot receive emails | Inbound queue backs up | Queue in local Postfix, retry when available |
| **Cache Down** | Slow folder load, expensive DB queries | Cache miss spike | Fallback to database, rebuild cache |
| **S3 Down** | Cannot upload/download attachments | S3 API errors | Use secondary region, retry |

### Durability Guarantees

1. **Email Durability**: Write-acknowledged only after committed to primary + 1 replica (synchronous replication)
2. **Attachment Durability**: Uploaded to S3 with 3-AZ replication (99.999999999% durability)
3. **Backup Strategy**:
   - Automated daily snapshots per shard
   - Cross-region backup copy (different region)
   - Point-in-time recovery for 30 days
   - Tape archive for legal holds

4. **Availability SLA**:
   - **Target**: 99.95% uptime (< 22 min downtime/month)
   - **Multi-region**: Primary (US-East), secondary (US-West), DR (EU)
   - **RTO**: < 5 minutes
   - **RPO**: < 1 minute

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Type | Target | Tool |
|--------|------|--------|------|
| **Email Delivery Latency** (P99) | Latency | < 2s | DataDog |
| **IMAP Sync Latency** | Latency | < 500ms | DataDog |
| **Search Query Latency** (P99) | Latency | < 500ms | Elasticsearch |
| **SMTP RPS** | Throughput | 11,574 peak | Prometheus |
| **Database Write Latency** (P99) | Latency | < 50ms | RDS metrics |
| **Cache Hit Ratio** | % | > 80% | Redis metrics |
| **Shard Replication Lag** | Latency | < 100ms | PostgreSQL WAL monitoring |
| **Storage Usage per User** | Gauge | < 100 GB avg | Custom metrics |
| **Error Rate (5xx)** | % | < 0.05% | DataDog |
| **Spam Detection Rate** | % | > 95% | Custom metrics |

### Logging & Tracing

**Structured Logs**:
```json
{
  "timestamp": "2026-03-17T14:23:45Z",
  "level": "INFO",
  "service": "smtp-handler",
  "user_id": "user_123",
  "message_id": "msg_456",
  "action": "email_sent",
  "from": "user_a@example.com",
  "to": "user_b@example.com",
  "latency_ms": 120,
  "shard_id": 42,
  "trace_id": "trace_abc"
}
```

**Distributed Tracing** (Jaeger):
- Trace from SMTP → Mail Router → Database → Cache
- Sample 5% in production, 100% for errors

**Alerts**:
- Email delivery latency P99 > 2s for 2 min
- Database replication lag > 500ms for 5 min
- Shard failover event
- Cache hit ratio < 70% for 10 min
- Disk usage on shard > 80%

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Alternative | Trade-off |
|----------|--------|-------------|-----------|
| **Sharding** | Hash by user_id (64 shards) | Range-based, directory-based | Hash simple & balanced; range needs rebalancing; directory needs lookup |
| **Storage** | PostgreSQL (hot) + S3 (warm/cold) | MongoDB, DynamoDB | SQL for complex queries; Mongo flexible; DynamoDB expensive at scale |
| **Search** | Elasticsearch | PostgreSQL FTS, Solr | ES scales better; Postgres simpler; Solr older |
| **Email Sync** | IMAP | Exchange API, Caldav | IMAP standard; Exchange proprietary; Caldav for calendar |
| **Caching** | Redis | Memcached, local | Redis persistent + rich types; Memcached simpler; local single-instance |
| **Attachment Storage** | S3 | GCS, Azure Blob | S3 dominant; GCS/Blob equivalent; local FS not fault-tolerant |
| **Replication** | 3-way sync | 2-way, async | 3-way safer; 2-way faster; async more latency |
| **Multi-region** | Active-Passive | Active-Active | Simpler failover; active-active complex consistency |

---

## 11. Summary

Gmail-scale email system architecture is built on **sharded PostgreSQL** (64 shards by user_id) for horizontal scalability, with each shard handling ~15M users' emails. **Durability** is ensured through 3-way synchronous replication and cross-region backups. **Performance** targets 2s send latency, < 500ms search, and 80%+ cache hit ratio via Redis caching of user preferences and recent email metadata. **Search capability** at 1.8 trillion emails is achieved through Elasticsearch with time-based tiering (hot 2 years, cold 2+ years). **IMAP/SMTP** servers scale independently, with 2000+ IMAP instances handling 10M concurrent sync requests. **Reliability** via multi-region failover, automated shard replication, and graceful degradation ensures 99.95% uptime.

---

## 12. References

- [PostgreSQL Sharding Strategies](https://www.postgresql.org/docs/current/ddl-partitioning.html)
- [IMAP Protocol (RFC 3501)](https://tools.ietf.org/html/rfc3501)
- [SMTP Protocol (RFC 5321)](https://tools.ietf.org/html/rfc5321)
- [Elasticsearch Guide for Email Search](https://www.elastic.co/guide/en/elasticsearch/guide/current/index.html)
- [AWS S3 Storage Classes](https://aws.amazon.com/s3/storage-classes/)
- [Designing Data-Intensive Applications (DDIA)](https://dataintensive.net/) - Martin Kleppmann
- [Building Gmail's Architecture](https://www.youtube.com/watch?v=nSZkgRHc2Ow) - Google I/O talks
- [Dovecot IMAP Server Performance](https://doc.dovecot.org/)
- [SpamAssassin Configuration](https://spamassassin.apache.org/)
- [Database Replication and Sharding at Scale](https://engineering.linkedin.com/)
