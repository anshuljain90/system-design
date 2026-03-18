# System Design: Dropbox / Google Drive (File Sync & Sharing)

## 1. Requirements Clarification

### Functional Requirements
1. **File upload/download** — Upload files to cloud, download files to local machine
2. **Real-time sync** — Changes on one device sync to all other devices automatically
3. **File versioning** — Keep version history (restore previous versions)
4. **Selective sync** — Choose which folders to sync locally (save disk space)
5. **Sharing** — Share files/folders with others via links or email
6. **Folder structure** — Organize files in nested folders, move/rename
7. **Offline access** — Work on files offline; sync when connection restored
8. **Conflict resolution** — Handle concurrent edits (e.g., two users edit same file)
9. **Deleted file recovery** — Restore deleted files from trash
10. **Storage quota management** — Track usage, enforce storage limits

### Non-Functional Requirements
1. **Latency** — File sync: < 5s for small files (<100KB); < 30s for large files
2. **Scale** — 100M users, 1B files, 10PB total storage, 500K uploads/min peak
3. **Availability** — 99.9% uptime; synced state must be durable
4. **Consistency** — Strong consistency for metadata; eventual for file blocks
5. **Bandwidth** — Only sync changed blocks (delta sync), not entire files
6. **Reliability** — Files never lost; automatic retries on network failure

### Out of Scope
- Photo editing capabilities
- Advanced sharing features (permission management, audit logs)
- Office file integration (Google Docs-like real-time editing)
- Advanced search (full-text search on file contents)

---

## 2. Back-of-the-Envelope Estimation

### Traffic
- **DAU**: 100M users
- **Active users uploading**: 20M DAU × 2 uploads/day ≈ **40M uploads/day**
- **Upload RPS**: 40M / 86400 ≈ **460 RPS**
- **Peak RPS**: 460 × 10 ≈ **4,600 RPS**
- **File metadata operations**: 100M DAU × 5 ops/day ≈ **5,800 RPS**
- **Sync operations**: 50M devices × 1 sync check/min ≈ **830K RPS** (sparse)

### Storage Estimation
- **Files**: 1B files × 2 MB avg ≈ **2 EB**
  - Actual storage: 2 EB / 1.3 (compression) ≈ **1.5 EB**
- **File metadata**: 1B files × 1 KB ≈ **1 TB**
- **File versions**: 1B files × 5 versions avg × 10% retention ≈ **500 GB** (delta-stored)
- **User metadata**: 100M users × 10 KB ≈ **1 TB**
- **Block store**: 1.5 EB (distributed, replicated)

### Bandwidth
- **Upload bandwidth**: 4,600 RPS × 2 MB avg ≈ **9.2 GB/s**
  - Peak: 50 GB/s (distributed across regions)
- **Download bandwidth**: 2 GB/s (estimated lower than uploads)
- **Metadata operations**: 100 MB/s
- **Total**: ~50 GB/s during peak upload surge

### Cache Strategy
- **File metadata cache**: 100M active users × files per user × 1 KB ≈ **100 GB** (Redis)
- **Hot file block index**: Top 10K files × 100 blocks × 100 bytes ≈ **100 MB** (Redis)

---

## 3. API Design

### REST Endpoints

```
# FILE OPERATIONS

POST /api/v1/files/upload
  Headers:
    - X-File-ID: unique identifier for file
    - X-Block-Offset: for chunked upload
    - Content-Range: bytes X-Y/Z (for partial upload)
  Body: Binary file data (chunk)

  Response 200:
  {
    "status": "success",
    "data": {
      "file_id": "file_123",
      "block_hash": "sha256_hash",
      "blocks_received": 5,
      "blocks_total": 10,
      "upload_status": "in_progress"  // or "completed"
    }
  }

GET /api/v1/files/{file_id}/download
  Query params:
    - version (int, optional): version number (default: latest)
    - block_offset (int, optional): for partial download

  Response 200:
  Binary file data (or stream for large files)

  Response 206 (Partial Content):
  Chunk of file with Content-Range header

DELETE /api/v1/files/{file_id}
  Body: {"permanently_delete": false}  // or true for permanent
  Response 204: File moved to trash (or deleted)

# METADATA OPERATIONS

GET /api/v1/metadata/{file_id}
  Response 200:
  {
    "status": "success",
    "data": {
      "file_id": "file_123",
      "name": "document.pdf",
      "path": "/Documents/Reports",
      "size": 2097152,
      "modified_at": "2024-03-17T10:30:00Z",
      "owner_id": "usr_123",
      "is_deleted": false,
      "versions": [
        {"version": 5, "size": 2097152, "modified_at": "2024-03-17T10:30:00Z"},
        {"version": 4, "size": 2000000, "modified_at": "2024-03-17T10:00:00Z"}
      ]
    }
  }

POST /api/v1/files/rename
  Body: {"file_id": "file_123", "new_name": "report_final.pdf"}
  Response 200: Returns updated metadata

POST /api/v1/files/move
  Body: {"file_id": "file_123", "new_parent": "folder_456"}
  Response 200: Returns updated metadata

GET /api/v1/folder/{folder_id}/contents
  Query params:
    - limit (int, default=100)
    - offset (int, default=0)
  Response 200: List of files/subfolders in folder

# SYNC OPERATIONS

GET /api/v1/sync/changes
  Query params:
    - since_cursor (string, optional): cursor for last sync
    - max_results (int, default=1000)

  Response 200:
  {
    "status": "success",
    "data": {
      "changes": [
        {
          "type": "modified",  // created, modified, deleted
          "file_id": "file_123",
          "path": "/Documents/report.pdf",
          "modified_at": "2024-03-17T10:30:00Z",
          "size": 2097152,
          "content_hash": "sha256_hash"
        }
      ],
      "cursor": "next_cursor_token",
      "has_more": true
    }
  }

POST /api/v1/sync/apply
  Body:
  {
    "changes": [
      {
        "type": "create",
        "path": "/Photos/vacation.jpg",
        "content_hash": "sha256_hash"
      },
      {
        "type": "delete",
        "path": "/Old/archive.zip"
      }
    ]
  }
  Response 200: Acknowledgement

# SHARING

POST /api/v1/files/{file_id}/share
  Body:
  {
    "shared_with": "user@example.com",  // or "public"
    "access_level": "view",  // view, comment, edit
    "expiration_date": "2024-04-17"
  }
  Response 201:
  {
    "status": "success",
    "data": {
      "share_id": "share_123",
      "share_link": "https://drive.com/share/abc123xyz",
      "access_level": "view"
    }
  }

GET /api/v1/shares/{file_id}
  Response 200: List of users/links file is shared with

# VERSIONING

GET /api/v1/files/{file_id}/versions
  Response 200:
  {
    "status": "success",
    "data": {
      "versions": [
        {"version": 5, "size": 2097152, "modified_at": "2024-03-17T10:30:00Z"},
        {"version": 4, "size": 2000000, "modified_at": "2024-03-17T10:00:00Z"}
      ]
    }
  }

POST /api/v1/files/{file_id}/restore
  Body: {"version": 4}
  Response 200: File restored to specified version
```

---

## 4. Data Model / Schema Design

### Database Choice
**Primary**: PostgreSQL (metadata, file structure, versioning)
**Secondary**:
- **S3/Blob Storage**: Block storage (1.5 EB distributed)
- **Redis**: Metadata cache, sync cursor tracking
- **Cassandra**: Audit log (immutable, write-heavy)
- **DynamoDB**: User settings, preferences (eventually consistent)

### Core Schema

```sql
-- Users Table
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  external_id VARCHAR(64) UNIQUE,
  email VARCHAR(255) UNIQUE,
  storage_quota_bytes BIGINT DEFAULT 2147483648,  -- 2GB default
  storage_used_bytes BIGINT DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  last_login TIMESTAMP,
  INDEX idx_email (email)
);

-- Files Table (Metadata)
CREATE TABLE files (
  id BIGSERIAL PRIMARY KEY,
  external_id VARCHAR(64) UNIQUE,
  owner_id BIGINT NOT NULL REFERENCES users(id),
  name VARCHAR(255) NOT NULL,
  path VARCHAR(2048) NOT NULL,  -- full path
  size BIGINT,
  mime_type VARCHAR(100),
  content_hash VARCHAR(64),  -- SHA256 of file content
  parent_id BIGINT REFERENCES files(id),  -- for folder structure
  is_folder BOOLEAN DEFAULT FALSE,
  is_deleted BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  modified_at TIMESTAMP,
  deleted_at TIMESTAMP,
  owner_id BIGINT,
  INDEX idx_owner (owner_id),
  INDEX idx_parent (parent_id),
  INDEX idx_path (owner_id, path),
  INDEX idx_modified (owner_id, modified_at),
  UNIQUE(owner_id, path)  -- enforce unique paths per user
);

-- File Blocks Table (for chunked storage)
CREATE TABLE file_blocks (
  id BIGSERIAL PRIMARY KEY,
  file_id BIGINT NOT NULL REFERENCES files(id),
  block_number INT,
  block_hash VARCHAR(64),  -- SHA256 of block
  block_size BIGINT,
  storage_key VARCHAR(500),  -- S3 key: s3://bucket/hash
  created_at TIMESTAMP,
  UNIQUE(file_id, block_number)
);

-- File Versions Table
CREATE TABLE file_versions (
  id BIGSERIAL PRIMARY KEY,
  file_id BIGINT NOT NULL REFERENCES files(id),
  version_number INT,
  size BIGINT,
  content_hash VARCHAR(64),
  created_at TIMESTAMP,
  created_by BIGINT REFERENCES users(id),
  is_deleted BOOLEAN DEFAULT FALSE,
  UNIQUE(file_id, version_number),
  INDEX idx_file (file_id),
  INDEX idx_created (created_at)
);

-- Sync Cursor Table (tracks last sync per device)
CREATE TABLE sync_cursors (
  id BIGSERIAL PRIMARY KEY,
  user_id BIGINT NOT NULL REFERENCES users(id),
  device_id VARCHAR(100),
  cursor VARCHAR(500),  -- opaque token for pagination
  last_sync TIMESTAMP,
  UNIQUE(user_id, device_id)
);

-- Sharing Table
CREATE TABLE shares (
  id BIGSERIAL PRIMARY KEY,
  file_id BIGINT NOT NULL REFERENCES files(id),
  shared_by BIGINT NOT NULL REFERENCES users(id),
  shared_with VARCHAR(255),  -- email or "public"
  access_level VARCHAR(50),  -- view, comment, edit
  share_link VARCHAR(200) UNIQUE,
  expiration_date TIMESTAMP,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_file (file_id),
  INDEX idx_shared_with (shared_with)
);

-- Block Deduplication Table (tracks blocks across files)
CREATE TABLE block_references (
  id BIGSERIAL PRIMARY KEY,
  block_hash VARCHAR(64),
  owner_id BIGINT,
  file_id BIGINT,
  reference_count INT,
  last_referenced TIMESTAMP,
  UNIQUE(block_hash, owner_id),
  INDEX idx_hash (block_hash)
);

-- Deleted Files (Trash/Recycle Bin)
CREATE TABLE deleted_files (
  id BIGSERIAL PRIMARY KEY,
  file_id BIGINT NOT NULL REFERENCES files(id),
  owner_id BIGINT NOT NULL,
  original_path VARCHAR(2048),
  deleted_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expiration_date TIMESTAMP,  -- auto-purge after 30 days
  INDEX idx_owner (owner_id),
  INDEX idx_expiration (expiration_date)
);

-- Audit Log (Cassandra)
CREATE TABLE audit_log (
  user_id BIGINT,
  file_id BIGINT,
  action VARCHAR(50),  -- upload, delete, share
  timestamp TIMESTAMP,
  device_id VARCHAR(100),
  PRIMARY KEY (user_id, timestamp)
) WITH CLUSTERING ORDER BY (timestamp DESC);
```

---

## 5. High-Level Design

### Architecture Diagram

```
┌────────────────────────────────────────────────────────────────┐
│                      Client Layer                              │
│    Desktop Client / Web Browser / Mobile App / API Client      │
└─────────────────────────────┬────────────────────────────────┘
                              │
                    ┌─────────┴──────────┐
                    │                    │
            ┌───────▼────────┐   ┌───────▼─────────┐
            │   CDN/WAF      │   │ WebSocket       │
            │ (CloudFlare)   │   │ Gateway (Sync)  │
            └───────┬────────┘   └───────┬─────────┘
                    │                    │
                    │      ┌─────────────┘
                    │      │
            ┌───────▼──────▼───┐
            │  Load Balancer   │
            │  (Round-robin)   │
            └────────┬─────────┘
                     │
        ┌────────────┼────────────┬──────────────┐
        │            │            │              │
    ┌───▼───┐ ┌─────▼────┐ ┌────▼────┐ ┌──────▼──┐
    │ API   │ │  Sync    │ │ Block   │ │ Metadata│
    │Server │ │Service   │ │Service  │ │Service  │
    └───┬───┘ └─────┬────┘ └────┬────┘ └──────┬──┘
        │           │           │            │
        │    ┌──────┴───────┬──┴────┬───────┘
        │    │              │       │
┌───────▼────▼──┬──────────▼──┬───▼────────┬──────────┐
│PostgreSQL     │   Redis     │ S3/Blob    │Cassandra │
│(Metadata)     │  (Cache,    │ Storage    │(Audit)   │
│               │  Sync)      │ (Blocks)   │          │
└───────────────┴─────────────┴────────────┴──────────┘
    │                                          │
    │                                          │
┌───▼──────────────────────────────────────────▼──────┐
│         Background Services & Workers                │
│ - Block deduplication & cleanup                     │
│ - Version retention & pruning                       │
│ - Sync queue processor                              │
│ - Notification service                              │
│ - Deleted file expiration                           │
└──────────────────────────────────────────────────────┘
```

### Component Table

| Component | Technology | Responsibility |
|-----------|-----------|-----------------|
| **API Server** | Go / Python (FastAPI) | File metadata operations, sharing |
| **Sync Service** | Go service | Track changes, manage sync cursors |
| **Block Service** | Go service | Block upload, download, deduplication |
| **Metadata Cache** | Redis | File metadata, sync cursors |
| **PostgreSQL** | PostgreSQL 14+ | File structure, versions, users |
| **S3/Blob Storage** | AWS S3 or Azure Blob | Block storage (1.5 EB distributed) |
| **Cassandra** | Cassandra 4.0 | Immutable audit log |
| **Message Queue** | Kafka | Async sync, notifications |
| **CDN** | CloudFront / Akamai | Cache downloads, reduce latency |
| **Notification** | Firebase/APNs | Real-time sync notifications |

### Core Workflow — File Upload & Sync

```mermaid
sequenceDiagram
    participant Client as Desktop Client
    participant API as API Server
    participant BlockSvc as Block Service
    participant S3 as S3 Storage
    participant PG as PostgreSQL
    participant Redis as Redis Cache
    participant Queue as Kafka Queue

    Client->>Client: User creates/edits file
    Client->>Client: Compute file hash (SHA256)

    Client->>API: POST /files/upload<br/>(metadata: name, path, hash)
    API->>PG: Check if file exists
    PG-->>API: File record found/created
    API->>Redis: Cache metadata
    API-->>Client: Upload ID + block info

    Client->>Client: Split file into 4MB blocks
    loop For each block
        Client->>BlockSvc: PUT /blocks<br/>Content-Range, block_hash
        BlockSvc->>S3: Upload block (if not deduped)
        alt Block Dedup Hit
            S3-->>BlockSvc: Block already exists
            BlockSvc-->>BlockSvc: Increment reference count
        else Block New
            S3-->>BlockSvc: Block stored
        end
        BlockSvc->>PG: Insert file_block record
        BlockSvc-->>Client: Block confirmed
    end

    Client->>API: POST /files/upload/complete
    API->>PG: Update file<br/>status=complete, size, hash
    API->>PG: Create file version
    API->>Redis: Invalidate metadata cache
    API->>Queue: Publish file.modified event
    API-->>Client: Upload complete

    Queue->>Sync: Pick up file.modified event
    Sync->>PG: Query all devices for user
    Sync->>Redis: Increment sync cursor
    Sync->>Notification: Send sync notification
    Notification-->>Other_Devices: Notify: New version available

    Other_Devices->>API: GET /sync/changes?cursor=...
    API->>PG: Query modifications since cursor
    PG-->>API: List of changes
    API-->>Other_Devices: Changes (metadata only)
    Other_Devices->>BlockSvc: Download blocks
    BlockSvc->>S3: Get blocks
    S3-->>BlockSvc: Stream blocks
    BlockSvc-->>Other_Devices: Stream blocks
    Other_Devices->>Other_Devices: Reconstruct file
```

### Step-by-Step Workflow

**Phase 1: Upload Preparation**
1. User selects file to upload (or edits existing file)
2. Client computes SHA256 hash of entire file
3. Client checks if file already uploaded (content-based dedup):
   - Query: `GET /api/v1/metadata/by_hash?hash=...`
   - If exists: Skip upload, create reference
4. Split file into 4 MB blocks
5. Compute hash for each block
6. Call `POST /files/upload` with metadata

**Phase 2: Block Upload (chunked)**
1. For each block:
   - Check if block already exists (by hash) in `GET /blocks/{block_hash}`
   - If exists: Skip (deduplication), increment reference count
   - If not: Upload with `PUT /blocks/{block_hash}`
   - Include Content-Range header for resumable upload
   - Store block in S3 at key `s3://blocks/{user_id}/{block_hash}`
2. After all blocks uploaded:
   - Call `POST /files/upload/complete` with block list
   - Create file record in PostgreSQL
   - Create file version record

**Phase 3: Metadata Sync**
1. On successful upload:
   - Publish `file.modified` event to Kafka
   - Sync service picks up event
   - Query user's devices (from sync_cursors table)
   - Increment sync cursor (opaque token)
   - Send push notifications to other devices
2. Other devices poll `GET /sync/changes?cursor=...`:
   - Returns list of modified files (metadata only)
   - Client downloads blocks in parallel
   - Reconstructs files locally

**Phase 4: Conflict Resolution**
1. If both client A and client B edit same file:
   - Both upload changes
   - Server creates versions: v1 (A), v2 (B)
   - Server marks B as "conflicted"
   - Client B receives conflict notification
   - User resolves conflict (keep A, keep B, merge)
   - Resolution creates new version

**Phase 5: Sync to Other Devices**
1. Device 2 receives sync notification
2. Fetches metadata via `GET /sync/changes`
3. Calculates which blocks are needed (local vs. remote hash)
4. Downloads only missing blocks from S3
5. Reconstructs file locally
6. Updates local sync cursor

---

## 6. Deep Dive

### Component 1: Block Deduplication & Content-Based Storage

**Challenge**: With 1B files and 2 MB avg file size, naive storage requires 2 EB. Many files are duplicated (e.g., shared documents, software installers downloaded by users). Must detect duplicates and store single copy.

**Solution**: Content-addressable storage (CAS) with block-level deduplication

**Architecture**:
```
Content Hash → Block Storage
  SHA256(block) → Unique key
  Multiple file blocks can share same content hash
  Deduplication ratio: Typically 1.3-2x (save 30-50% storage)
```

**Implementation**:
```go
type BlockService struct {
    s3Client *s3.Client
    db *sql.DB
    cache *redis.Client
}

// Upload block with deduplication
func (b *BlockService) UploadBlock(ctx context.Context,
    userID int64, fileID int64, blockNum int,
    blockData []byte, blockHash string) error {

    // Step 1: Check if block already exists (dedup)
    cacheKey := fmt.Sprintf("block:%s", blockHash)
    if exists := b.cache.Exists(ctx, cacheKey).Val() > 0 {
        // Block already stored, increment reference
        b.db.ExecContext(ctx, `
            INSERT INTO block_references
            (block_hash, owner_id, file_id, reference_count, last_referenced)
            VALUES ($1, $2, $3, 1, NOW())
            ON CONFLICT (block_hash, owner_id)
            DO UPDATE SET reference_count = reference_count + 1
        `, blockHash, userID, fileID)

        return nil  // Skip upload
    }

    // Step 2: Verify block hash (client computed)
    localHash := sha256hex(blockData)
    if localHash != blockHash {
        return fmt.Errorf("hash mismatch")
    }

    // Step 3: Upload to S3
    s3Key := fmt.Sprintf("blocks/%d/%s", userID, blockHash)
    _, err := b.s3Client.PutObject(ctx, &s3.PutObjectInput{
        Bucket: aws.String("blocks"),
        Key:    aws.String(s3Key),
        Body:   bytes.NewReader(blockData),
        ContentLength: int64(len(blockData)),
        ContentType: aws.String("application/octet-stream"),
        Metadata: map[string]string{
            "owner": strconv.FormatInt(userID, 10),
        },
    })
    if err != nil {
        return err
    }

    // Step 4: Record in database
    err = b.db.ExecContext(ctx, `
        INSERT INTO file_blocks
        (file_id, block_number, block_hash, block_size, storage_key)
        VALUES ($1, $2, $3, $4, $5)
    `, fileID, blockNum, blockHash, len(blockData), s3Key)
    if err != nil {
        return err
    }

    // Step 5: Update reference count
    b.db.ExecContext(ctx, `
        INSERT INTO block_references
        (block_hash, owner_id, file_id, reference_count)
        VALUES ($1, $2, $3, 1)
        ON CONFLICT (block_hash, owner_id)
        DO UPDATE SET reference_count = reference_count + 1
    `, blockHash, userID, fileID)

    // Step 6: Cache block reference
    b.cache.Set(ctx, cacheKey, s3Key, 24*time.Hour)

    return nil
}

// Download block (with caching)
func (b *BlockService) DownloadBlock(ctx context.Context,
    blockHash string) ([]byte, error) {

    // Check memory cache first
    cacheKey := fmt.Sprintf("block_data:%s", blockHash)
    if cached := b.cache.Get(ctx, cacheKey).Val(); cached != "" {
        return []byte(cached), nil  // Hot block in cache
    }

    // Get from S3
    cacheKey = fmt.Sprintf("block:%s", blockHash)
    s3Key := b.cache.Get(ctx, cacheKey).Val()

    obj, err := b.s3Client.GetObject(ctx, &s3.GetObjectInput{
        Bucket: aws.String("blocks"),
        Key:    aws.String(s3Key),
    })
    if err != nil {
        return nil, err
    }

    data, _ := ioutil.ReadAll(obj.Body)

    // Cache hot blocks in Redis (10 most popular blocks)
    b.cache.Set(ctx, fmt.Sprintf("block_data:%s", blockHash),
                string(data), 1*time.Hour)

    return data, nil
}

// Garbage collection: remove unreferenced blocks
func (b *BlockService) GarbageCollect(ctx context.Context) error {
    // Find blocks with reference_count = 0
    rows, err := b.db.QueryContext(ctx, `
        SELECT block_hash FROM block_references
        WHERE reference_count = 0 AND last_referenced < NOW() - INTERVAL '30 days'
    `)
    if err != nil {
        return err
    }

    for rows.Next() {
        var blockHash string
        rows.Scan(&blockHash)

        // Delete from S3
        s3Key := fmt.Sprintf("blocks/*/%s", blockHash)
        // List and delete matching objects (TODO: optimize)

        // Delete from DB
        b.db.ExecContext(ctx, `
            DELETE FROM block_references WHERE block_hash = $1
        `, blockHash)
    }

    return nil
}
```

**Deduplication Metrics**:
- **Dedup ratio**: 1.5x on average (33% savings)
- **Hot blocks**: Top 1% of blocks account for 30% of downloads
- **Cold blocks**: 80% of blocks accessed < once per day

**Trade-offs**:

| Approach | Storage | Latency | Complexity |
|----------|---------|---------|-----------|
| **Content-addressed blocks** | Very efficient (1.5x ratio) | 10-50ms (S3 latency) | High |
| **File-level dedup** | Moderate (1.2x ratio) | 5-10ms | Medium |
| **No dedup** | Worst (1x, full storage) | Fastest (local FS) | Low |

**Recommendation**: Block-level CAS with global dedup pool (all users share blocks).

### Component 2: Sync Cursor & Eventual Consistency

**Challenge**: Device A modifies file, Device B offline for 1 hour, Device C online. How do we track which changes each device sees? With 50M concurrent devices, strong consistency is prohibitively expensive.

**Solution**: Opaque cursor-based change tracking (similar to Dropbox, Google Drive, Stripe API)

**Architecture**:
```
Sync Cursor: Opaque token representing a point-in-time snapshot
  - Client stores locally
  - On sync: GET /sync/changes?cursor=ABC123
  - Server returns all changes since cursor + new cursor XYZ456
  - Client updates local cursor → idempotent

Benefits:
  - No strong consistency requirement
  - Clients can sync at their own pace
  - Handles offline scenarios naturally
  - Efficient pagination
```

**Implementation**:
```go
type SyncService struct {
    db *sql.DB
    cache *redis.Client
    queue *kafka.Producer
}

// Generate cursor (point-in-time token)
func (s *SyncService) GenerateCursor(ctx context.Context) string {
    timestamp := time.Now().UnixNano()
    return fmt.Sprintf("cursor_%d", timestamp)  // or use UUID
}

// Get changes since cursor
func (s *SyncService) GetChanges(ctx context.Context,
    userID int64, cursor string, maxResults int) ([]*Change, string, error) {

    // Parse cursor (extract timestamp)
    sinceTime, _ := parseCursor(cursor)

    // Query changes since that time
    rows, err := s.db.QueryContext(ctx, `
        SELECT file_id, name, path, size, content_hash, modified_at, is_deleted
        FROM files
        WHERE owner_id = $1 AND modified_at > $2
        ORDER BY modified_at ASC
        LIMIT $3
    `, userID, sinceTime, maxResults+1)

    changes := make([]*Change, 0)
    hasMore := false
    for rows.Next() {
        if len(changes) >= maxResults {
            hasMore = true
            break
        }

        var change Change
        rows.Scan(&change.FileID, &change.Name, &change.Path,
                  &change.Size, &change.ContentHash,
                  &change.ModifiedAt, &change.IsDeleted)
        changes = append(changes, &change)
    }

    // Generate new cursor for next sync
    newCursor := s.GenerateCursor(ctx)

    // Cache cursor mapping (for recovery)
    s.cache.Set(ctx,
        fmt.Sprintf("cursor:%s:user:%d", newCursor, userID),
        time.Now().UnixNano(),
        30*24*time.Hour,  // 30-day retention
    )

    return changes, newCursor, nil
}

// Apply changes from client (idempotent)
func (s *SyncService) ApplyChanges(ctx context.Context,
    userID int64, changes []*ClientChange) error {

    for _, change := range changes {
        // Idempotency: check if already applied
        idempotencyKey := fmt.Sprintf("change:%s:%s", userID, change.ID)
        if exists := s.cache.Exists(ctx, idempotencyKey).Val() > 0 {
            continue  // Already applied
        }

        switch change.Type {
        case "create":
            // Insert file
            s.db.ExecContext(ctx, `
                INSERT INTO files
                (owner_id, name, path, content_hash, size, created_at)
                VALUES ($1, $2, $3, $4, $5, NOW())
            `, userID, change.Name, change.Path,
               change.ContentHash, change.Size)

        case "modify":
            // Update file (create version)
            s.db.ExecContext(ctx, `
                UPDATE files SET size = $1, content_hash = $2, modified_at = NOW()
                WHERE owner_id = $3 AND file_id = $4
            `, change.Size, change.ContentHash, userID, change.FileID)

            // Create version
            s.db.ExecContext(ctx, `
                INSERT INTO file_versions
                (file_id, version_number, size, content_hash, created_by)
                SELECT id, COALESCE(MAX(version_number), 0) + 1, $1, $2, $3
                FROM files WHERE id = $4
            `, change.Size, change.ContentHash, userID, change.FileID)

        case "delete":
            // Soft delete (move to trash)
            s.db.ExecContext(ctx, `
                UPDATE files SET is_deleted = true, deleted_at = NOW()
                WHERE owner_id = $1 AND file_id = $2
            `, userID, change.FileID)
        }

        // Mark as applied (idempotency)
        s.cache.Set(ctx, idempotencyKey, "applied", 30*24*time.Hour)

        // Publish event
        s.queue.Produce(ctx, "file.changed", &FileChangeEvent{
            UserID: userID,
            FileID: change.FileID,
            Type:   change.Type,
        })
    }

    return nil
}

// Conflict detection
func (s *SyncService) HasConflict(ctx context.Context,
    fileID int64, clientHash string) (bool, error) {

    var serverHash string
    err := s.db.QueryRowContext(ctx, `
        SELECT content_hash FROM files WHERE id = $1
    `, fileID).Scan(&serverHash)

    return clientHash != serverHash, nil
}
```

**Cursor-based Sync Guarantees**:
- **Idempotent**: Same cursor returns same changes
- **Eventually consistent**: All devices eventually see all changes
- **Offline-friendly**: Works with delayed sync
- **No conflicts**: If conflict detected, create versioned copy

**Trade-offs**:

| Approach | Consistency | Latency | Complexity |
|----------|-------------|---------|-----------|
| **Cursor-based (eventual)** | Eventual | 5-10s | Low |
| **Strong consistency** | Strong | 100-500ms | Very high |
| **Vector clocks** | Causal | 20-50ms | High |
| **CRDT (like Google Docs)** | Strong | 50-100ms | Very high |

**Recommendation**: Cursor-based for file sync (sufficient for most users); use CRDT for collaborative editing (Google Docs).

### Component 3: Conflict Resolution & Versioning

**Challenge**: User A edits file on Device A, User A edits file on Device B simultaneously (both offline). Both upload changes. Server must detect conflict, notify user, allow manual resolution.

**Solution**: Automatic versioning + conflict markers

**Architecture**:
```
Conflict Detection:
  1. Client uploads: content_hash = ABC123
  2. Server checks: is content_hash == current file.content_hash?
  3. If NO: Conflict detected
  4. Create conflicted version (marked as conflict)
  5. Notify client
  6. Client shows: "File conflict - compare versions"

Resolution Options:
  - Keep my changes
  - Keep their changes
  - Merge (if possible, e.g., text files)
  - Manual merge tool
```

**Implementation**:
```go
type ConflictResolver struct {
    db *sql.DB
    queue *kafka.Producer
}

// Detect and handle conflict
func (cr *ConflictResolver) HandlePotentialConflict(ctx context.Context,
    fileID int64, uploadedHash string) error {

    // Get current file state
    var currentHash string
    var currentVersion int
    err := cr.db.QueryRowContext(ctx, `
        SELECT content_hash, COALESCE(MAX(version_number), 0)
        FROM files f
        LEFT JOIN file_versions v ON f.id = v.file_id
        WHERE f.id = $1
    `, fileID).Scan(&currentHash, &currentVersion)

    if currentHash == uploadedHash {
        return nil  // No conflict
    }

    // Conflict detected!
    // Create conflicted version with marker
    conflictMarker := fmt.Sprintf("_conflict_%s_%.8s",
        time.Now().Format("2006-01-02T15-04-05"),
        uploadedHash[:8])

    newFileName := fmt.Sprintf("%s_%s.%s",
        fileID, conflictMarker, "ext")

    // Create new file for conflicted version
    cr.db.ExecContext(ctx, `
        INSERT INTO files
        (owner_id, name, path, content_hash, size, created_at, is_conflicted)
        SELECT owner_id, $1, CONCAT(path, '/', $2), $3, size, NOW(), true
        FROM files WHERE id = $4
    `, newFileName, conflictMarker, uploadedHash, fileID)

    // Notify user
    cr.queue.Produce(ctx, "file.conflict", &ConflictEvent{
        FileID:      fileID,
        ConflictedFileName: newFileName,
        UserID:      /* from context */,
    })

    return nil
}

// User resolves conflict manually
func (cr *ConflictResolver) ResolveConflict(ctx context.Context,
    fileID int64, resolutionType string, keepVersion int) error {

    switch resolutionType {
    case "keep_mine":
        // Delete conflicted copy
        cr.db.ExecContext(ctx, `
            UPDATE files SET is_deleted = true
            WHERE is_conflicted = true AND id != $1
        `, fileID)

    case "keep_theirs":
        // Delete my version, keep their copy as current
        cr.db.ExecContext(ctx, `
            UPDATE files f
            SET content_hash = (SELECT content_hash
                                FROM file_versions
                                WHERE file_id = $1 AND version_number = $2)
            WHERE id = $1
        `, fileID, keepVersion)

    case "merge":
        // For text files: 3-way merge
        content, _ := cr.Merge3Way(ctx, fileID)
        hash := sha256hex(content)
        cr.db.ExecContext(ctx, `
            UPDATE files SET content_hash = $1 WHERE id = $2
        `, hash, fileID)
    }

    // Clear conflict marker
    cr.db.ExecContext(ctx, `
        UPDATE files SET is_conflicted = false WHERE id = $1
    `, fileID)

    return nil
}

// 3-way merge for text files
func (cr *ConflictResolver) Merge3Way(ctx context.Context, fileID int64) ([]byte, error) {
    // Get base version, their version, my version
    var baseContent, theirContent, myContent []byte
    // ... fetch from block storage ...

    // Use external merge tool (e.g., diff3)
    merged, err := diff3.Merge(baseContent, theirContent, myContent)
    return merged, err
}
```

**Conflict Markers** (in merged file):
```
<<<<<<< MINE
My changes here
=======
Their changes here
>>>>>>> THEIRS
```

**Trade-offs**:

| Approach | UX | Completeness | Complexity |
|----------|-----|--------------|-----------|
| **Auto-version conflict** | Good (transparent) | Complete (never lose data) | Low |
| **Strong consistency** | Excellent (no conflicts) | Complete | Very high |
| **Last-write-wins** | Bad (silent overwrites) | Incomplete | Low |
| **CRDT (auto-merge)** | Excellent (transparent) | Complete | Very high |

**Recommendation**: Auto-version conflicts for simplicity; CRDT for collaborative editing only.

---

## 7. Scalability & Performance

### Scaling Per Layer

**API Server Layer**:
- Stateless Go services: 1,000 RPS per instance
- At 4,600 RPS peak: 5-10 instances + 2 extra for HA
- Auto-scaling: CPU > 70% → add instance

**Block Service Layer**:
- Dedicated microservice: 10K block operations/sec per instance
- At 4,600 RPS × 10 blocks/file avg = 46K ops/sec
- Need 5-6 instances

**Database Layer**:
- **PostgreSQL**:
  - Sharding by user_id (10 shards)
  - Read replicas: 5 per shard
  - Connection pool: 10K connections
  - Query latency: < 50ms (P99)

- **S3**:
  - Distributed globally (1.5 EB across regions)
  - Partition key: user_id + block_hash
  - Request rate: 100K req/sec per prefix
  - Use multiple prefixes to avoid hot partitions

### Index Strategy

**PostgreSQL Indexes**:
```sql
CREATE INDEX idx_owner_path ON files(owner_id, path);
CREATE INDEX idx_modified ON files(owner_id, modified_at DESC);
CREATE INDEX idx_file_versions ON file_versions(file_id, version_number DESC);
CREATE INDEX idx_block_hash ON file_blocks(block_hash);
```

**Caching Strategy**:
- Metadata: Redis, 24-hour TTL (invalidate on update)
- Block references: Redis, 24-hour TTL
- Hot blocks: Redis cache (top 1% accessed blocks), 1-hour TTL
- Sync cursors: Redis, 30-day TTL

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Component | Failure | Impact | Mitigation |
|-----------|---------|--------|-----------|
| **S3 region down** | Blocks unavailable | Can't download files | Geo-replication, failover to secondary region |
| **PostgreSQL down** | Metadata unavailable | Can't list files | Read replicas + fast failover (< 1 min) |
| **Sync service down** | Sync notifications delayed | Users see stale files | Queue-based async (Kafka), retry on recovery |
| **Block dedup DB down** | Can't dedup blocks | Upload redundant blocks | Cache dedup info locally, re-sync later |

### Durability

- **RPO**: < 5 minutes (frequent backups)
- **RTO**: < 15 minutes (pre-warmed standby)
- **Replication**: 3x across availability zones (S3), synchronous for PostgreSQL

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Alert Threshold |
|--------|--------|-----------------|
| **Upload latency (P99)** | < 5s (small), < 30s (large) | > 10s, > 60s |
| **Sync latency (P99)** | < 5s | > 10s |
| **Block dedup ratio** | 1.3-1.5x | < 1.2x |
| **Storage usage** | < 70% quota | > 90% |
| **S3 request errors** | < 0.1% | > 0.5% |
| **PostgreSQL query latency (P99)** | < 50ms | > 100ms |

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Rationale | Alternative |
|----------|--------|-----------|-------------|
| **Dedup strategy** | Block-level CAS | Efficient (1.5x), flexible | File-level (slower) |
| **Sync model** | Cursor-based eventual consistency | Fast, offline-friendly | Strong consistency (slow, complex) |
| **Storage** | S3 (object storage) | Cost-effective, scalable | Local FS (not resilient) |
| **Versioning** | Automatic + manual resolution | Safe, non-destructive | Overwrite only (risky) |
| **Conflict handling** | Auto-version | Transparent, no data loss | Auto-merge with CRDT (complex) |

---

## 11. Summary

This Dropbox-like file sync system handles 1B files and 10PB storage through block-level content-addressed deduplication (1.5x compression), cursor-based eventual consistency for offline-friendly sync without strong consistency overhead, and chunked uploads with resumable transfers. The architecture separates concerns: PostgreSQL for metadata and versions, S3 for distributed block storage, and Redis for caching and sync tracking. Reliability is achieved through automatic versioning on conflicts (no data loss), geo-replication across regions, and background garbage collection of unreferenced blocks. Sync latency is sub-5-second through change pagination and push notifications.

---

## 12. References

- **Dropbox Blog**: https://dropbox.tech/
- **Content-Addressable Storage**: https://en.wikipedia.org/wiki/Content-addressable_storage
- **Delta Sync**: Dropbox "Smart Sync" technology — https://dropbox.tech/
- **S3 Best Practices**: https://docs.aws.amazon.com/AmazonS3/latest/dev/BestPractices.html
- **DDIA Book**: Chapters 3-5 (Storage, Replication, Consensus)
- **Version Control Systems**: Git as model for content-based addressing
