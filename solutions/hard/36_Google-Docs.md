# System Design: Google Docs (Real-Time Collaborative Editing)

## 1. Requirements Clarification

### Functional Requirements
1. **Real-time collaborative editing** — Multiple users edit same document simultaneously; changes visible instantly
2. **Rich text formatting** — Bold, italics, colors, font sizes, lists, paragraphs
3. **Comments & suggestions** — Annotate text, suggest edits, resolve comments
4. **Revision history** — View all changes, restore to previous version
5. **Cursor awareness** — See other users' cursors and selections
6. **Presence** — Know who is viewing/editing document
7. **Conflict resolution** — Merge concurrent edits without conflicts (OT or CRDT)
8. **Offline support** — Continue editing offline; sync when reconnected
9. **Access control** — Share document, manage permissions (view, edit, comment)
10. **Document operations** — Create, rename, delete, move folders

### Non-Functional Requirements
1. **Latency** — Real-time updates: < 100ms (P99) for changes to propagate
2. **Scale** — 1B documents, 10M concurrent active documents, 100M concurrent users
3. **Availability** — 99.99% uptime (SLA)
4. **Consistency** — Strong causal consistency (all operations ordered)
5. **Concurrency** — Handle 100+ simultaneous edits per second per document
6. **Bandwidth** — Minimize ops transmitted (not full document snapshots)

### Out of Scope
- Real-time voice/video collaboration
- Advanced AI features (smart compose, suggestions)
- Offline-first mobile editing (separate sync model)
- Complex document templates
- Advanced permission management (teams, roles)

---

## 2. Back-of-the-Envelope Estimation

### Traffic
- **DAU**: 100M users
- **Concurrent users**: 100M × 0.01 (1% concurrent) ≈ **1M concurrent users**
- **Active documents**: 1M concurrent users × 10 users/doc ≈ **100K concurrent documents**
- **Edits per document**: 100 users × 2 edits/min = **200 edits/min per document**
- **Total edits RPS**: 100K docs × 200 edits/min ÷ 60 ≈ **330K RPS**
- **WebSocket connections**: 100M concurrent users = **100M WebSocket connections**

### Storage Estimation
- **Documents**: 1B documents × 50 KB avg size ≈ **50 TB**
- **Operations history**: 1B docs × 500 operations avg × 200 bytes ≈ **100 TB**
- **Snapshots**: 1B docs × 1 snapshot/day × 365 × 50 KB ≈ **18 PB** (need pruning)
  - Practical: Keep 30-day snapshots ≈ **1.5 TB**
- **Comments/annotations**: 1B docs × 10 comments avg × 500 bytes ≈ **5 TB**
- **Total**: ~170 TB hot, ~200 TB with archives

### Bandwidth
- **Operation broadcasts**: 330K RPS × 500 bytes ≈ **165 MB/s**
- **Cursor updates**: 100M concurrent × 1 cursor update/5s ≈ **20 MB/s**
- **WebSocket keep-alive**: Minimal (heartbeats only)
- **Total**: ~200 MB/s peak

### Cache Strategy
- **Document cache**: Active 100K documents × 50 KB ≈ **5 GB** (Redis)
- **Operation log cache**: Last 1000 ops per doc × 100K docs × 200 bytes ≈ **20 GB**
- **Cursor/presence cache**: 100K documents × 100 users/doc × 50 bytes ≈ **500 MB**

---

## 3. API Design

### REST Endpoints + WebSocket

```
# DOCUMENT OPERATIONS

GET /api/v1/documents/{doc_id}
  Response 200:
  {
    "status": "success",
    "data": {
      "id": "doc_abc123",
      "title": "Project Proposal",
      "content": "...",  // Full document content
      "version": 12345,
      "owner_id": "usr_123",
      "created_at": "2024-01-01T10:00:00Z",
      "modified_at": "2024-03-17T10:30:00Z",
      "collaborators": [
        {"id": "usr_456", "name": "Alice", "email": "alice@example.com"}
      ]
    }
  }

POST /api/v1/documents
  Body:
  {
    "title": "New Document",
    "content": ""
  }
  Response 201: Returns created document with id

PUT /api/v1/documents/{doc_id}/title
  Body: {"title": "New Title"}
  Response 200: Returns updated document

DELETE /api/v1/documents/{doc_id}
  Response 200: Document soft-deleted

# SHARING & PERMISSIONS

POST /api/v1/documents/{doc_id}/share
  Body:
  {
    "user_email": "alice@example.com",
    "access_level": "edit"  // view, comment, edit
  }
  Response 201: Share created

GET /api/v1/documents/{doc_id}/permissions
  Response 200: List of users and their permissions

# COMMENTS

POST /api/v1/documents/{doc_id}/comments
  Body:
  {
    "text": "Please fix typo",
    "start_index": 100,
    "end_index": 110
  }
  Response 201: Comment created

GET /api/v1/documents/{doc_id}/comments
  Response 200: All comments on document

POST /api/v1/documents/{doc_id}/comments/{comment_id}/resolve
  Response 200: Comment marked resolved

# REVISION HISTORY

GET /api/v1/documents/{doc_id}/revisions
  Query params:
    - limit (int, default=50)
    - offset (int)
  Response 200:
  {
    "status": "success",
    "data": {
      "revisions": [
        {
          "version": 12345,
          "timestamp": "2024-03-17T10:30:00Z",
          "author": "usr_456",
          "summary": "Updated section 3",
          "operation_count": 5
        }
      ]
    }
  }

GET /api/v1/documents/{doc_id}/revisions/{version}/diff
  Response 200: Diff from previous version

POST /api/v1/documents/{doc_id}/revisions/{version}/restore
  Response 200: Document restored to version

# WEBSOCKET for Real-Time Editing

WS /api/v1/documents/{doc_id}/collab

Client sends:
  {
    "type": "edit",
    "op": {
      "type": "insert",
      "index": 100,
      "text": "Hello"
    },
    "client_id": "client_123",
    "version": 12345
  }

Server broadcasts:
  {
    "type": "edit",
    "op": { ... },
    "user_id": "usr_456",
    "version": 12346,
    "timestamp": "2024-03-17T10:30:00Z"
  }

Server sends:
  {
    "type": "cursor_update",
    "user_id": "usr_456",
    "start": 100,
    "end": 105
  }

Server sends:
  {
    "type": "presence",
    "users": [
      {"id": "usr_456", "name": "Alice", "color": "#FF0000"}
    ]
  }
```

---

## 4. Data Model / Schema Design

### Database Choice
**Primary**: PostgreSQL (document metadata, permissions, comments)
**Secondary**:
- **Redis**: Real-time operation log, cursors, presence
- **Cassandra**: Immutable operation log (write-heavy, append-only)
- **Elasticsearch**: Full-text search on document content
- **S3**: Document snapshots (for efficient loading)

### Core Schema

```sql
-- Documents Table
CREATE TABLE documents (
  id BIGSERIAL PRIMARY KEY,
  external_id VARCHAR(64) UNIQUE,
  title VARCHAR(500) NOT NULL,
  owner_id BIGINT NOT NULL REFERENCES users(id),
  content TEXT,  -- JSON representation of rich text
  version BIGINT DEFAULT 0,  -- Vector clock or simple counter
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  modified_at TIMESTAMP,
  is_deleted BOOLEAN DEFAULT FALSE,
  deleted_at TIMESTAMP,
  INDEX idx_owner (owner_id),
  INDEX idx_modified (modified_at),
  FULLTEXT INDEX idx_title (title)
);

-- Operations/Edits Table (append-only log)
CREATE TABLE operations (
  id BIGSERIAL PRIMARY KEY,
  doc_id BIGINT NOT NULL REFERENCES documents(id),
  version BIGINT,  -- Operation version number
  author_id BIGINT NOT NULL REFERENCES users(id),
  operation JSONB,  -- {"type": "insert", "index": 100, "text": "..."}
  timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  client_id VARCHAR(100),  -- for deduplication
  INDEX idx_doc (doc_id, version),
  INDEX idx_author (author_id),
  UNIQUE(doc_id, version)
);

-- Snapshots Table (for efficient loading)
CREATE TABLE snapshots (
  id BIGSERIAL PRIMARY KEY,
  doc_id BIGINT NOT NULL REFERENCES documents(id),
  version BIGINT,
  content TEXT,  -- Full document content at this version
  created_at TIMESTAMP,
  s3_key VARCHAR(500),  -- S3 backup location
  UNIQUE(doc_id, version)
);

-- Comments Table
CREATE TABLE comments (
  id BIGSERIAL PRIMARY KEY,
  external_id VARCHAR(64) UNIQUE,
  doc_id BIGINT NOT NULL REFERENCES documents(id),
  author_id BIGINT NOT NULL REFERENCES users(id),
  text TEXT,
  start_index INT,  -- Text selection start
  end_index INT,    -- Text selection end
  resolved BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  resolved_at TIMESTAMP,
  resolved_by BIGINT REFERENCES users(id),
  INDEX idx_doc (doc_id),
  INDEX idx_resolved (resolved)
);

-- Comment Replies
CREATE TABLE comment_replies (
  id BIGSERIAL PRIMARY KEY,
  comment_id BIGINT NOT NULL REFERENCES comments(id),
  author_id BIGINT NOT NULL REFERENCES users(id),
  text TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_comment (comment_id)
);

-- Permissions/Sharing
CREATE TABLE document_permissions (
  id BIGSERIAL PRIMARY KEY,
  doc_id BIGINT NOT NULL REFERENCES documents(id),
  user_id BIGINT REFERENCES users(id),
  email VARCHAR(255),  -- For sharing with non-account users
  access_level VARCHAR(50),  -- view, comment, edit
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP,
  UNIQUE(doc_id, user_id),
  UNIQUE(doc_id, email),
  INDEX idx_doc (doc_id)
);

-- Cursors (Real-time tracking) - Redis backed
-- Key: "doc:{doc_id}:cursor:{user_id}"
-- Value: {"start": 100, "end": 105, "updated_at": timestamp}

-- Presence (Who is viewing) - Redis backed
-- Key: "doc:{doc_id}:presence"
-- Type: ZSET (scores = timestamp, members = user_id)
```

---

## 5. High-Level Design

### Architecture Diagram

```
┌────────────────────────────────────────────────────────────────┐
│                         Clients                                │
│    Web Browser / Desktop / Mobile (100M WebSocket conns)       │
└─────────────────────────────┬────────────────────────────────┘
                              │
                    ┌─────────┴──────────┐
                    │                    │
            ┌───────▼────────┐   ┌───────▼──────────┐
            │   CDN/WAF      │   │ WebSocket        │
            │ (CloudFlare)   │   │ Gateway (Nginx)  │
            └───────┬────────┘   └───────┬──────────┘
                    │                    │
                    │        ┌──────────┘
                    │        │
            ┌───────▼────────▼──┐
            │  Load Balancer    │
            │  (Round-robin)    │
            └────────┬──────────┘
                     │
        ┌────────────┼────────────┬────────────┬─────────────┐
        │            │            │            │             │
    ┌───▼───┐ ┌─────▼────┐ ┌────▼────┐ ┌────▼────┐ ┌──────▼──┐
    │ API   │ │ Collab   │ │ Presence │ │ Comment │ │ Snapshot│
    │Server │ │Engine    │ │Service   │ │Service  │ │Service  │
    └───┬───┘ └─────┬────┘ └────┬────┘ └────┬────┘ └──────┬──┘
        │           │           │           │             │
        │    ┌──────┴───────┬──┴───┬──────┴─────┬────────┘
        │    │              │      │            │
┌───────▼────▼──┬───────────▼──┬──▼──────┬────▼─────┐
│PostgreSQL     │ Redis Cluster│Cassandra│ S3       │
│(Documents,    │(Op log,      │(Ops     │(Snapshot)│
│Permissions)   │Cursors,      │History) │          │
│               │Presence)     │         │          │
└────────────────┴──────────────┴─────────┴──────────┘
         │                                     │
         │                                     │
         └────────────┬──────────────────────┘
                      │
          ┌───────────▼───────────┐
          │ Elasticsearch         │
          │(Full-text search)     │
          └───────────────────────┘
```

### Component Table

| Component | Technology | Responsibility |
|-----------|-----------|-----------------|
| **WebSocket Gateway** | Nginx + Node.js | Manage 100M WebSocket connections, fan-out |
| **Collab Engine** | Go service | OT/CRDT algorithm, merge operations |
| **Presence Service** | Go service | Track who is viewing, cursor positions |
| **Comment Service** | Go service | Manage comments, replies, threading |
| **Snapshot Service** | Go service | Generate periodic snapshots, cleanup |
| **PostgreSQL** | PostgreSQL 14+ | Document metadata, permissions, comments |
| **Redis Cluster** | Redis 6.0+ | Operation log (short-term), cursors, presence |
| **Cassandra** | Cassandra 4.0 | Immutable operation log (long-term) |
| **S3** | AWS S3 | Document snapshots for loading |
| **Elasticsearch** | Elasticsearch 8.x | Full-text search |

### Core Workflow — Real-Time Edit

```mermaid
sequenceDiagram
    participant UserA as User A (Client)
    participant UserB as User B (Client)
    participant WSGateway as WebSocket Gateway
    participant CollabEngine as Collaboration Engine
    participant Redis as Redis (Op Log)
    participant PG as PostgreSQL
    participant UserAOther as User A (Other Devices)

    UserA->>UserA: User types "Hello"
    UserA->>WSGateway: WS: edit op<br/>{"type": "insert", "index": 0, "text": "Hello"}
    WSGateway->>CollabEngine: Route to doc handler
    CollabEngine->>Redis: Check current version
    Redis-->>CollabEngine: version = 1000

    alt Version matches (no conflict)
        CollabEngine->>CollabEngine: Create op<br/>version = 1001
    else Version mismatch (concurrent edit)
        CollabEngine->>CollabEngine: Transform op against pending ops<br/>Using OT algorithm
        CollabEngine->>CollabEngine: Rebase to new version
    end

    CollabEngine->>Redis: Append op to log<br/>Key: "doc:abc:ops:1001"
    Redis-->>CollabEngine: Appended

    CollabEngine->>PG: Update document version<br/>(async, batched)

    CollabEngine->>WSGateway: Broadcast to subscribers
    WSGateway->>UserA: Echo op back (acknowledgement)
    WSGateway->>UserB: Broadcast op
    WSGateway->>UserAOther: Broadcast op (other devices)

    UserA->>UserA: Local state updated
    UserB->>UserB: Apply op to local state
    UserAOther->>UserAOther: Apply op to local state

    Note over CollabEngine: Every 100 ops: Create snapshot
    CollabEngine->>PG: Insert snapshot<br/>version=1100, content=full_doc
```

### Step-by-Step Workflow

**Phase 1: User Opens Document**
1. Client: `GET /api/v1/documents/{doc_id}`
2. Server:
   - Load document metadata from PostgreSQL
   - Load recent snapshot from S3 (if available)
   - Load operations since snapshot from Redis/Cassandra
   - Apply operations to snapshot → current state
   - Send document + operation log (last 100 ops) to client
3. Client:
   - Render document in editor
   - Connect WebSocket: `WS /api/v1/documents/{doc_id}/collab`
   - Send initial cursor position
4. Server:
   - Register user in presence (Redis ZADD)
   - Broadcast presence update to all users in document
   - Send cursor updates for other users

**Phase 2: Local Edit (User Types)**
1. User types text
2. Client:
   - Detect change (diff from previous state)
   - Create operation: `{type: "insert", index: 50, text: "Hello"}`
   - Increment local version
   - Send operation via WebSocket
   - Apply operation locally (optimistic update)

**Phase 3: Operation Received by Server**
1. WebSocket message arrives at server
2. Collab Engine:
   - Get current document version from Redis
   - **Check for conflict**:
     - If client version == server version: No conflict
     - If client version < server version: Apply transformation
   - **Transform operation** (if needed):
     - Replay client's local edits against server's pending ops
     - Adjust indices based on other users' insertions/deletions
   - Create server version = prev version + 1
   - **Append to operation log**:
     - Redis: RPUSH "doc:abc:ops" [operation]
     - Cassandra: INSERT operation (async)
   - **Update document version**:
     - PostgreSQL: UPDATE documents SET version = X (batched, every 100 ops)

**Phase 4: Broadcast to Other Users**
1. Server broadcasts operation to all connected clients:
   - Via WebSocket connection per user
   - Include server version and timestamp
2. Each client:
   - Receives operation
   - Checks if operation is already applied (idempotency)
   - Applies operation to local state
   - Updates DOM/view
3. **Cursor tracking**:
   - Operation includes author's cursor position
   - Send cursor update separately every 200ms (not every keystroke)
   - Other users see cursor move in real-time

**Phase 5: Snapshot Creation (Every 100 ops)**
1. Collab Engine:
   - Reconstruct full document from operations
   - Create snapshot: {version: 1000, content: full_doc}
   - Save snapshot to S3
   - Insert metadata into PostgreSQL
   - Clean up old operation logs from Redis (keep recent 200)

**Phase 6: Offline Edits & Reconnection**
1. User loses connection:
   - Client continues collecting edits locally
   - Queue operations in IndexedDB
2. Connection restored:
   - Client sends queued operations to server
   - Server transforms and applies each
   - Server sends any operations from other users since disconnect

---

## 6. Deep Dive

### Component 1: Operational Transformation (OT) for Conflict-Free Merging

**Challenge**: Two users edit same document simultaneously.
- User A: Insert "Hello" at index 0
- User B: Insert "World" at index 0

Without transformation, both would be at index 0, causing corruption.

**Solution**: Operational Transformation algorithm (similar to Google Docs)

**Algorithm**:
```
Goal: Merge concurrent operations such that all clients reach same final state
Key insight: Rebase operations to account for other users' insertions/deletions
```

**Implementation**:
```go
type Operation struct {
    Type   string  // "insert", "delete", "retain"
    Index  int
    Text   string  // for insert
    Length int     // for delete/retain
}

type OTEngine struct {
    db *sql.DB
    cache *redis.Client
}

// Apply operation with transformation
func (ot *OTEngine) ApplyOperation(ctx context.Context,
    docID string, clientOp *Operation, clientVersion int) error {

    // Get server version
    serverVersion := ot.getServerVersion(ctx, docID)

    // If client is behind, transform their operation
    if clientVersion < serverVersion {
        // Fetch all operations since client version
        pendingOps := ot.getOperationsSince(ctx, docID, clientVersion)

        // Transform client op against each pending op
        for _, pendingOp := range pendingOps {
            clientOp = ot.Transform(clientOp, pendingOp, "client")
        }
    }

    // Apply transformed operation
    newVersion := serverVersion + 1
    ot.appendOperation(ctx, docID, clientOp, newVersion)

    // Broadcast to other clients
    ot.broadcastOperation(ctx, docID, clientOp, newVersion)

    return nil
}

// Transform client operation against server operation
// This is the core of OT algorithm
func (ot *OTEngine) Transform(clientOp, serverOp *Operation, side string) *Operation {
    // Case 1: Both inserts
    if clientOp.Type == "insert" && serverOp.Type == "insert" {
        if clientOp.Index < serverOp.Index {
            // Client insert comes before server insert, no change
            return clientOp
        } else if clientOp.Index > serverOp.Index {
            // Server insert shifts client insert right
            newOp := *clientOp
            newOp.Index += len(serverOp.Text)
            return &newOp
        } else {
            // Same index: use tiebreaker (e.g., by user_id)
            if side == "client" && "client_id" < "server_id" {
                return clientOp
            } else if side == "client" {
                newOp := *clientOp
                newOp.Index += len(serverOp.Text)
                return &newOp
            }
        }
    }

    // Case 2: Client insert, server delete
    if clientOp.Type == "insert" && serverOp.Type == "delete" {
        if clientOp.Index <= serverOp.Index {
            // Client insert before deletion, no change
            return clientOp
        } else if clientOp.Index > serverOp.Index + serverOp.Length {
            // Client insert after deleted range, shift left
            newOp := *clientOp
            newOp.Index -= serverOp.Length
            return &newOp
        } else {
            // Client insert in deleted range, move to deletion start
            newOp := *clientOp
            newOp.Index = serverOp.Index
            return &newOp
        }
    }

    // Case 3: Client delete, server insert
    if clientOp.Type == "delete" && serverOp.Type == "insert" {
        if serverOp.Index >= clientOp.Index + clientOp.Length {
            // Server insert after deletion, no change
            return clientOp
        } else if serverOp.Index < clientOp.Index {
            // Server insert before deletion, shift deletion right
            newOp := *clientOp
            newOp.Index += len(serverOp.Text)
            return &newOp
        } else {
            // Server insert in deletion range, extend deletion
            newOp := *clientOp
            newOp.Length += len(serverOp.Text)
            return &newOp
        }
    }

    // Case 4: Both deletes
    if clientOp.Type == "delete" && serverOp.Type == "delete" {
        if clientOp.Index + clientOp.Length <= serverOp.Index {
            // Client delete before server delete, no change
            return clientOp
        } else if clientOp.Index >= serverOp.Index + serverOp.Length {
            // Client delete after server delete, shift left
            newOp := *clientOp
            newOp.Index -= serverOp.Length
            return &newOp
        } else {
            // Overlapping deletes, merge
            newStart := math.Min(clientOp.Index, serverOp.Index)
            newEnd := math.Max(clientOp.Index + clientOp.Length,
                              serverOp.Index + serverOp.Length)
            newOp := *clientOp
            newOp.Index = newStart
            newOp.Length = newEnd - newStart
            return &newOp
        }
    }

    return clientOp
}
```

**Example**:
```
Initial state: ""

User A edits (version 0 → 1):
  Insert "Hello" at index 0
  Result: "Hello"

User B edits (version 0 → 1):
  Insert "World" at index 0
  Result: "World"

Server receives both (transformed):
  1. User A's operation: Insert "Hello" at 0 → version 1
  2. User B's operation: Transform against A's op
     - B's insert at 0, A's insert at 0
     - Tiebreaker (A's user_id < B's user_id)
     - Transformed: Insert "World" at 5 (after "Hello")
     - version 2

Final result: "HelloWorld" (consistent on all clients)
```

**Performance**:
- Transformation: O(pending_ops) per operation
- With 200 pending ops: ~1-2ms transformation time
- Broadcast: O(connected_users) ≈ 100 users

**Trade-offs**:

| Approach | Complexity | Consistency | Performance |
|----------|-----------|-------------|-------------|
| **OT (Google Docs)** | Very High | Strong + causal | Moderate (1-2ms) |
| **CRDT (Figma)** | High | Strong + causal | Good (<1ms) |
| **Last-write-wins** | Low | Weak (conflicts) | Fastest |
| **Locking** | Medium | Strong | Poor (blocking) |

**Recommendation**: OT for simplicity; CRDT for extreme scale.

### Component 2: Presence & Cursor Tracking

**Challenge**: 100K concurrent users in documents need real-time cursor positions. Broadcasting every keystroke (100K updates/sec) overwhelms network.

**Solution**: Batched cursor updates + presence heartbeat

**Architecture**:
```
Client sends cursor every 200ms (not per keystroke)
Server batches cursors for same user
Broadcast cursors every 500ms to all users (fan-out)
Use Redis ZSET for efficient presence tracking
```

**Implementation**:
```go
type PresenceService struct {
    redis *redis.Client
    wsGateway *WebSocketGateway
}

// User joins document
func (p *PresenceService) JoinDocument(ctx context.Context,
    docID string, userID int64, clientID string) error {

    // Add to presence set (ZADD with timestamp score)
    p.redis.ZAdd(ctx,
        fmt.Sprintf("doc:%s:presence", docID),
        &redis.Z{
            Score:  float64(time.Now().Unix()),
            Member: fmt.Sprintf("user:%d", userID),
        },
    )

    // Set user metadata
    p.redis.HSet(ctx,
        fmt.Sprintf("user:%d:presence", userID),
        "doc_id", docID,
        "client_id", clientID,
        "joined_at", time.Now().Unix(),
    )

    // Broadcast presence update
    p.broadcastPresence(ctx, docID)

    // Set expiration (30s)
    p.redis.Expire(ctx, fmt.Sprintf("user:%d:presence", userID), 30*time.Second)

    return nil
}

// User updates cursor
func (p *PresenceService) UpdateCursor(ctx context.Context,
    docID string, userID int64, startIndex int, endIndex int) error {

    // Store cursor in Redis (with 1 second expiration)
    p.redis.HSet(ctx,
        fmt.Sprintf("doc:%s:cursor:%d", docID, userID),
        "start", startIndex,
        "end", endIndex,
        "updated_at", time.Now().Unix(),
    )
    p.redis.Expire(ctx, fmt.Sprintf("doc:%s:cursor:%d", docID, userID), 1*time.Second)

    // Don't broadcast immediately; batch every 500ms
    return nil
}

// Batch cursor broadcasts (runs every 500ms)
func (p *PresenceService) BroadcastCursorsRegularly(ctx context.Context) {
    ticker := time.NewTicker(500 * time.Millisecond)
    defer ticker.Stop()

    for range ticker.C {
        // Get all active documents
        docIDs := p.getActiveDocuments(ctx)

        for _, docID := range docIDs {
            // Get all cursor positions
            cursors := p.getAllCursors(ctx, docID)

            // Broadcast to all users in document
            p.broadcastCursors(ctx, docID, cursors)
        }
    }
}

// Heartbeat: keep presence alive
func (p *PresenceService) HeartbeatPresence(ctx context.Context,
    docID string, userID int64) error {

    // Extend presence expiration
    p.redis.Expire(ctx,
        fmt.Sprintf("user:%d:presence", userID),
        30*time.Second)

    // Check if user is still active
    if p.isUserActive(ctx, userID) {
        // Re-add to presence set with fresh timestamp
        p.redis.ZAdd(ctx,
            fmt.Sprintf("doc:%s:presence", docID),
            &redis.Z{
                Score:  float64(time.Now().Unix()),
                Member: fmt.Sprintf("user:%d", userID),
            },
        )
    }

    return nil
}

// Get all users currently viewing document
func (p *PresenceService) GetPresence(ctx context.Context, docID string) ([]UserPresence, error) {
    // Get all users from presence set
    members := p.redis.ZRange(ctx,
        fmt.Sprintf("doc:%s:presence", docID),
        0, -1,
    ).Val()

    presence := make([]UserPresence, len(members))
    for i, member := range members {
        // Extract user_id from "user:123"
        userID := extractUserID(member)
        presence[i] = UserPresence{UserID: userID}
    }

    return presence, nil
}

// Broadcast presence to all connected clients
func (p *PresenceService) broadcastPresence(ctx context.Context, docID string) {
    users, _ := p.GetPresence(ctx, docID)

    message := map[string]interface{}{
        "type": "presence",
        "users": users,
    }

    p.wsGateway.BroadcastToDocument(docID, message)
}

// Broadcast cursor positions
func (p *PresenceService) broadcastCursors(ctx context.Context,
    docID string, cursors map[int64]CursorPos) {

    message := map[string]interface{}{
        "type": "cursors",
        "cursors": cursors,
    }

    p.wsGateway.BroadcastToDocument(docID, message)
}
```

**Performance**:
- Cursor update storage: 1μs (Redis HSET)
- Cursor broadcast: 500ms batching ≈ 30K cursors/sec (100K users / 500ms)
- Presence heartbeat: 100ms interval ≈ 10K heartbeats/sec
- Memory: 100K docs × 100 users × 50 bytes ≈ 500 MB

**Optimization Techniques**:
- **Batching**: Send cursor updates every 500ms (not per keystroke)
- **Delta encoding**: Only send changed cursors, not all cursors
- **Selective broadcast**: Only send to users in same document
- **Presence expiration**: Auto-remove inactive users after 30s

**Trade-offs**:

| Approach | Latency | Bandwidth | Complexity |
|----------|---------|-----------|-----------|
| **Batched (500ms)** | 250ms avg | Low (batched) | Low |
| **Per-keystroke** | 50ms | Very high | Medium |
| **WebRTC P2P** | 10ms | Low | Very high |

**Recommendation**: Batched cursor updates every 500ms for low bandwidth.

### Component 3: Version History & Snapshots

**Challenge**: Store full operation log (100TB+ for 1B docs × 500 ops). Query is slow. Restoring to old version requires replaying all ops since start.

**Solution**: Snapshot + delta approach

**Architecture**:
```
Every 100 operations: Create snapshot
  - Snapshot version 1000: Full document content
  - Ops 1001-1100: Delta from snapshot

When loading version 500:
  - Find nearest snapshot (version 400)
  - Load content from snapshot
  - Apply ops 401-500
  - Return result (5ms total vs. 50ms without snapshot)

Cleanup: Keep only last 30 days of snapshots
  - 1B docs × 1 snapshot/day × 30 days × 50 KB ≈ 1.5 TB
```

**Implementation**:
```go
type SnapshotService struct {
    db *sql.DB
    s3 *s3.Client
    redis *redis.Client
}

// Create snapshot every 100 operations
func (s *SnapshotService) MaybeCreateSnapshot(ctx context.Context,
    docID string, currentVersion int64) error {

    if currentVersion % 100 != 0 {
        return nil  // Not time for snapshot yet
    }

    // Get full document content
    content := s.getDocumentContent(ctx, docID, currentVersion)

    // Create snapshot record
    snapshotID := s.db.ExecContext(ctx, `
        INSERT INTO snapshots
        (doc_id, version, content, created_at)
        VALUES ($1, $2, $3, NOW())
        RETURNING id
    `, docID, currentVersion, content)

    // Store full content in S3 (for efficient loading)
    s3Key := fmt.Sprintf("snapshots/%s/v%d.json", docID, currentVersion)
    s.s3.PutObject(ctx, &s3.PutObjectInput{
        Bucket: aws.String("snapshots"),
        Key:    aws.String(s3Key),
        Body:   bytes.NewReader([]byte(content)),
    })

    // Cache snapshot metadata
    s.redis.Set(ctx,
        fmt.Sprintf("snapshot:%s:latest", docID),
        currentVersion,
        24*time.Hour,
    )

    // Cleanup old snapshots (older than 30 days)
    s.cleanupOldSnapshots(ctx, docID)

    return nil
}

// Load document at specific version
func (s *SnapshotService) LoadAtVersion(ctx context.Context,
    docID string, version int64) (string, error) {

    // Find nearest snapshot
    snapshotVersion, _ := s.getNearestSnapshot(ctx, docID, version)

    // Load snapshot from S3
    s3Key := fmt.Sprintf("snapshots/%s/v%d.json", docID, snapshotVersion)
    obj, _ := s.s3.GetObject(ctx, &s3.GetObjectInput{
        Bucket: aws.String("snapshots"),
        Key:    aws.String(s3Key),
    })
    content, _ := ioutil.ReadAll(obj.Body)

    // Apply delta operations from snapshot to requested version
    ops := s.getOperations(ctx, docID, snapshotVersion+1, version)
    for _, op := range ops {
        content = applyOperation(content, op)
    }

    return string(content), nil
}

// Restore document to previous version
func (s *SnapshotService) Restore(ctx context.Context,
    docID string, toVersion int64) error {

    // Load content at specified version
    content, _ := s.LoadAtVersion(ctx, docID, toVersion)

    // Create new operation: "restore"
    restoreOp := Operation{
        Type: "restore",
        FromVersion: toVersion,
    }

    // Get current version
    currentVersion := s.getDocumentVersion(ctx, docID)

    // Append restore operation
    s.db.ExecContext(ctx, `
        INSERT INTO operations
        (doc_id, version, author_id, operation)
        VALUES ($1, $2, $3, $4)
    `, docID, currentVersion+1, getUserID(ctx), restoreOp)

    // Broadcast to all users
    s.broadcastOperation(ctx, docID, restoreOp, currentVersion+1)

    return nil
}

// Cleanup old snapshots
func (s *SnapshotService) cleanupOldSnapshots(ctx context.Context, docID string) error {
    cutoffTime := time.Now().AddDate(0, 0, -30)  // 30 days ago

    s.db.ExecContext(ctx, `
        DELETE FROM snapshots
        WHERE doc_id = $1 AND created_at < $2
    `, docID, cutoffTime)

    return nil
}
```

**Performance**:
- Create snapshot: 100-500ms (reconstruct full document)
- Load at version: 10-20ms (snapshot load) + 5-10ms (apply ops)
- Restore: 500ms + broadcast

**Storage Optimization**:
- **Compression**: GZIP snapshot content → 50% size reduction
- **Deduplication**: Store snapshot diffs instead of full content (XDELTA)
- **Archival**: Move 6-month+ old snapshots to Glacier (99% cost reduction)

**Trade-offs**:

| Approach | Storage | Query Latency | Complexity |
|----------|---------|---------------|-----------|
| **Snapshot + delta** | Moderate (1.5 TB) | 20ms | Medium |
| **Full log** | High (100 TB) | 50ms+ | Low |
| **Compressed deltas** | Low (500 GB) | 50ms | High |

**Recommendation**: Snapshot every 100 ops + cleanup old snapshots.

---

## 7. Scalability & Performance

### WebSocket Gateway Scaling

**Challenge**: 100M WebSocket connections is massive. Single server can handle ~100K connections (with optimization).

**Solution**: Horizontal scaling with sharding

```
Connection distribution:
  100M connections / 100K per server = 1,000 servers needed

Sharding strategy:
  Shard by document_id % NUM_SHARDS
  - Same document always routed to same shard
  - Easier connection management
  - All users on doc get same server
```

**Optimization**:
- **Connection pooling**: Keep server thread count < connection count
- **Memory per connection**: ~1 KB per WebSocket (metadata) ≈ 100 GB for 100M
- **Batch message broadcast**: Send 1000 messages in single batch
- **Load balancing**: Use consistent hashing to pin document to server

### Operation Log Scaling

**Challenge**: 330K RPS operations creates massive write load.

**Solution**: Sharded append-only log

```
Redis (Hot):
  - Recent 100 ops per document
  - Eviction after 30 minutes
  - Size: ~100 GB

Cassandra (Warm):
  - Full operation log
  - Partitioned by doc_id
  - Write throughput: 1M ops/sec across cluster
  - Size: 100 TB
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Component | Failure | Impact | Mitigation |
|-----------|---------|--------|-----------|
| **Redis down** | Recent ops unavailable | Load from Cassandra (slow) | Redis replication, auto-failover |
| **WebSocket server down** | Users lose connection | Reconnect to different server | Health checks, auto-restart |
| **Cassandra down** | Can't access old ops | Queue new ops, retry | Multi-region replication |
| **Operation lost** | Document inconsistency | Data loss | Synchronous replication to Cassandra |

### Consistency Model

- **Strong causal consistency**: All operations linearly ordered
- **Eventual consistency** for presence/cursors (acceptable staleness: 500ms)

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Alert Threshold |
|--------|--------|-----------------|
| **Edit latency (P99)** | < 100ms | > 200ms |
| **Operation broadcast latency** | < 50ms | > 100ms |
| **Cursor broadcast latency** | < 500ms | > 1s |
| **WebSocket connection errors** | < 0.1% | > 0.5% |
| **Operation loss** | 0 | Any loss = page |
| **Redis memory** | < 80% | > 90% |

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Rationale | Alternative |
|----------|--------|-----------|-------------|
| **Conflict resolution** | OT | Proven, Google Docs | CRDT (faster but complex) |
| **Operation log** | Redis + Cassandra | Speed + durability | PostgreSQL only (slower) |
| **Cursor updates** | Batched 500ms | Low bandwidth | Per-keystroke (high BW) |
| **Snapshots** | Every 100 ops | Balance storage/latency | Every 1000 ops (slower queries) |

---

## 11. Summary

This Google Docs-like real-time collaboration system handles 100M concurrent users and 100K concurrent documents through Operational Transformation (OT) for conflict-free merging of concurrent edits, batched cursor/presence updates (500ms batching) to minimize bandwidth, and snapshot+delta versioning to efficiently support revision history. The architecture uses Redis for hot operation logs (recent 100 ops) with Cassandra as immutable backup, 1,000+ horizontally-scaled WebSocket servers for connection management, and automatic failover between shards. Reliability is achieved through synchronous replication of operations to Cassandra before acknowledgment, ensuring zero operation loss even if Redis fails.

---

## 12. References

- **Google Docs Whitepaper**: Operational Transformation for collaborative editing — https://en.wikipedia.org/wiki/Operational_transformation
- **Figma's Architecture**: CRDT approach — https://www.figma.com/blog/
- **Collaborative Editing**: "Conflict-free Replicated Data Types" (CRDTs) — https://crdt.tech/
- **WebSocket Scaling**: Nginx + Node.js patterns — https://nginx.org/en/docs/
- **Cassandra Tuning**: High-throughput writes — https://cassandra.apache.org/
- **DDIA Book**: Chapters 5-7 (Replication, Consistency, Consensus)
- **Real-time Systems**: "Designing real-time collaborative systems" research papers
