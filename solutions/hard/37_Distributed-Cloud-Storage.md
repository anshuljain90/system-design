# System Design: Distributed Cloud Storage (S3-like)

## 1. Requirements Clarification

### Functional Requirements (FRs)
1. **Upload files** with multipart support for large objects
2. **Download files** with resumable downloads
3. **Delete files** with immediate/eventually consistent deletion
4. **List objects** with prefix filtering and pagination
5. **Object versioning** - maintain multiple versions
6. **Access Control** - bucket policies, IAM, pre-signed URLs
7. **Metadata management** - MIME type, custom headers, ETags
8. **Lifecycle policies** - auto-transition to cheaper storage tiers

### Non-Functional Requirements (NFRs)
- **Durability**: 11 nines (99.999999999%) - data never lost
- **Availability**: 99.99% across regions
- **Latency**: <100ms for upload/download initiations
- **Scalability**: Handle exabytes of data
- **Throughput**: Support concurrent uploads/downloads from millions of clients
- **Consistency**: Read-after-write for new objects, eventual consistency for overwrites
- **Cost-efficiency**: Tiered storage with automatic archival

### Out of Scope
- Real-time collaboration/locking
- Full-text search on object content
- Object encryption policies (assume client-side or KMS integration handled separately)
- CDN integration (though would be part of production system)

---

## 2. Back-of-the-Envelope Estimation

### Scale Assumptions
| Metric | Value |
|--------|-------|
| Active Users | 100M |
| Daily Active Users (DAU) | 10M |
| Avg. objects per user | 50 |
| Peak RPS (requests per second) | 100K |
| Avg. object size | 10 MB |
| Total objects | 5B |
| Avg. daily objects created | 50M |

### Storage Calculation
```
Total Data = 5B objects × 10 MB = 50 Exabytes (primary)
With 3x replication = 150 EB total storage needed
With erasure coding (4+2) instead = 50 × 1.5 = 75 EB
Compression (avg 40%) = ~45 EB effective
```

### Bandwidth
```
Upload bandwidth:
  Peak RPS: 100K req/s
  Avg object size: 10 MB
  = 1 TB/s sustained
  With overhead: ~1.2 TB/s

Download bandwidth:
  Similar load: 1.2 TB/s

Cross-region replication:
  ~20% of writes replicated to other regions
  ~240 GB/s additional
```

### Memory/Cache
```
Hot cache (10% of objects):
  500B objects × 500M = 250 GB metadata cache
  Object listing index: 50 GB
  Request deduplication: 20 GB
  Total hot cache needed: 320 GB distributed
```

### Availability & Durability
```
Data placement:
  - Primary: 3 AZs in region (synchronous replication)
  - Secondary: Cross-region copies (asynchronous)
  - Archive: Glacier-like tier after 30+ days

Failure scenarios:
  - Single AZ failure: 0 data loss (replicated in 2 other AZs)
  - Single region failure: Data available from secondary region
  - Corruption: Detected via checksums, recovered from replicas
```

---

## 3. API Design

### REST Endpoints

#### Upload Endpoints
```http
POST /buckets/{bucket_id}/objects
Host: api.s3.example.com
Authorization: Bearer {token}
Content-Type: application/octet-stream
Content-Length: {size}
x-amz-meta-custom: custom-value
x-amz-server-side-encryption: AES256

Response:
{
  "object_id": "oid-123456",
  "bucket_id": "bucket-789",
  "key": "path/to/object.pdf",
  "size": 10485760,
  "etag": "\"5d41402abc4b2a76b9719d911017c592\"",
  "version_id": "v-001",
  "upload_timestamp": "2026-03-17T10:30:00Z"
}
```

#### Multipart Upload
```http
POST /buckets/{bucket_id}/objects/{key}?uploads
Response: { "upload_id": "upload-abc123", "bucket_id": "...", "key": "..." }

PUT /buckets/{bucket_id}/objects/{key}?uploadId={upload_id}&partNumber={N}
Content-Length: {chunk_size}
{binary_chunk}

Response: { "part_number": 1, "etag": "\"hash123\"" }

POST /buckets/{bucket_id}/objects/{key}?uploadId={upload_id}
{
  "parts": [
    {"part_number": 1, "etag": "\"hash1\""},
    {"part_number": 2, "etag": "\"hash2\""}
  ]
}
Response: { "object_id": "...", "etag": "\"combined-hash\"" }
```

#### Download
```http
GET /buckets/{bucket_id}/objects/{key}
Range: bytes=0-1023 (optional, for resumable downloads)

Response:
200 OK
Content-Length: {size}
Content-Range: bytes 0-1023/10485760
ETag: "5d41402abc4b2a76b9719d911017c592"
Last-Modified: 2026-03-17T10:30:00Z
x-amz-version-id: v-001
{binary_content}
```

#### List Objects
```http
GET /buckets/{bucket_id}/objects?prefix={prefix}&delimiter={delim}&marker={marker}&max-keys=1000

Response:
{
  "bucket_id": "bucket-789",
  "prefix": "photos/",
  "objects": [
    {
      "key": "photos/img1.jpg",
      "size": 2048576,
      "etag": "\"abc123\"",
      "last_modified": "2026-03-17T08:00:00Z",
      "storage_class": "STANDARD",
      "version_id": "v-001"
    }
  ],
  "common_prefixes": ["photos/2024/", "photos/2025/"],
  "is_truncated": true,
  "next_marker": "photos/img500.jpg"
}
```

#### Delete
```http
DELETE /buckets/{bucket_id}/objects/{key}
x-amz-version-id: {version_id} (optional)

Response:
204 No Content
(or 200 with deletion marker for versioned bucket)
```

#### Versioning & Lifecycle
```http
GET /buckets/{bucket_id}/object-versions?key={key}
Response:
{
  "versions": [
    {"version_id": "v-001", "last_modified": "...", "size": "...", "is_latest": true},
    {"version_id": "v-002", "last_modified": "...", "size": "...", "is_latest": false}
  ]
}

PUT /buckets/{bucket_id}/lifecycle
{
  "rules": [
    {
      "id": "archive-old",
      "filter": {"prefix": "logs/"},
      "transitions": [
        {"days": 30, "storage_class": "GLACIER"},
        {"days": 365, "storage_class": "DEEP_ARCHIVE"}
      ],
      "expiration": {"days": 2555}
    }
  ]
}
```

---

## 4. Data Model / Schema Design

### Database Choice Justification
```
Metadata Store (PostgreSQL):
  - Transactional consistency needed for object metadata
  - ACID properties for atomic multipart uploads
  - Complex queries for listing with filters
  - ~1M QPS manageable with sharding
  - Each row ~500 bytes: 50B objects × 500B = 25 TB (fits in distributed DB)

Object Data (Object Storage - Custom Distributed FS):
  - Immutable blobs, no ACID needed
  - Custom distributed system similar to GFS/Colossus
  - Handles billions of objects efficiently
  - Optimized for streaming reads/writes

Metadata Index (Elasticsearch or Custom Inverted Index):
  - Fast prefix queries (list by prefix)
  - Approximate counts
  - Tag-based filtering
  - Time-range queries for lifecycle policies

Timeline/Audit (Time-series DB - Cassandra or Timescale):
  - Immutable append-only logs
  - Object access patterns
  - Versioning timeline
  - Structured for fast time-range queries
```

### Metadata Schema (PostgreSQL)

#### Objects Table
```sql
CREATE TABLE objects (
  object_id BIGINT PRIMARY KEY,
  bucket_id BIGINT NOT NULL,
  key VARCHAR(1024) NOT NULL,
  version_id VARCHAR(64) NOT NULL,
  size BIGINT NOT NULL,
  storage_class VARCHAR(32) DEFAULT 'STANDARD',
  etag VARCHAR(64) NOT NULL,
  content_type VARCHAR(128),
  last_modified TIMESTAMP NOT NULL,
  created_at TIMESTAMP NOT NULL,
  is_latest BOOLEAN DEFAULT true,
  is_deleted BOOLEAN DEFAULT false,
  owner_user_id BIGINT NOT NULL,
  encryption_key_id VARCHAR(64),
  metadata_json JSONB,

  UNIQUE(bucket_id, key, version_id),
  INDEX idx_bucket_key (bucket_id, key),
  INDEX idx_bucket_prefix (bucket_id, key(100)),
  INDEX idx_last_modified (last_modified),
  INDEX idx_storage_class (storage_class, last_modified)
);
```

#### Buckets Table
```sql
CREATE TABLE buckets (
  bucket_id BIGINT PRIMARY KEY,
  bucket_name VARCHAR(255) UNIQUE NOT NULL,
  owner_user_id BIGINT NOT NULL,
  region VARCHAR(32) NOT NULL,
  created_at TIMESTAMP NOT NULL,
  versioning_enabled BOOLEAN DEFAULT false,
  mfa_delete_enabled BOOLEAN DEFAULT false,
  object_lock_enabled BOOLEAN DEFAULT false,
  lifecycle_config_id BIGINT,

  INDEX idx_owner (owner_user_id),
  INDEX idx_region (region)
);
```

#### Parts Table (Multipart Upload)
```sql
CREATE TABLE multipart_uploads (
  upload_id VARCHAR(64) PRIMARY KEY,
  object_id BIGINT NOT NULL,
  bucket_id BIGINT NOT NULL,
  key VARCHAR(1024) NOT NULL,
  initiator_user_id BIGINT NOT NULL,
  initiated_at TIMESTAMP NOT NULL,
  expires_at TIMESTAMP NOT NULL,
  status VARCHAR(32),

  INDEX idx_bucket_key (bucket_id, key),
  INDEX idx_expires (expires_at)
);

CREATE TABLE upload_parts (
  upload_id VARCHAR(64) NOT NULL,
  part_number INT NOT NULL,
  size BIGINT NOT NULL,
  etag VARCHAR(64) NOT NULL,
  uploaded_at TIMESTAMP NOT NULL,

  PRIMARY KEY(upload_id, part_number),
  INDEX idx_upload (upload_id)
);
```

#### Object Locations (Distributed Placement)
```sql
CREATE TABLE object_locations (
  object_id BIGINT NOT NULL,
  version_id VARCHAR(64) NOT NULL,
  storage_node_id VARCHAR(64) NOT NULL,
  rack_id VARCHAR(64) NOT NULL,
  datacenter_id VARCHAR(32) NOT NULL,
  is_replica BOOLEAN DEFAULT false,
  replication_factor INT DEFAULT 3,
  added_at TIMESTAMP NOT NULL,

  PRIMARY KEY(object_id, version_id, storage_node_id),
  INDEX idx_node (storage_node_id),
  INDEX idx_object (object_id, version_id)
);
```

### Object Storage Architecture

#### Block Store Metadata
```
Each object stored as blocks (typically 4MB):
- Block Index: Map from object_offset -> block_handle
- Block Handle: {node_id, block_id, replica_locations}
- Checksum: CRC32C for corruption detection

Example for 100MB object:
  Block 0 (0-4MB): crc32=0x12345678, locations=[node1,node2,node3]
  Block 1 (4-8MB): crc32=0x87654321, locations=[node2,node3,node4]
  ...
  Block 25 (100-104MB): crc32=0xabcdefgh, locations=[node3,node4,node5]
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────────────┐
│                        Clients (100M)                            │
│              (Web Browser, Mobile, CLI, SDKs)                    │
└────┬──────────────────────────────────────────────────────────┬─┘
     │                                                            │
┌────v──────────────────────────────────────────────────────────v─┐
│                      API Gateway Layer (50K RPS)                 │
│  (Load Balancer, Rate Limiting, Auth, Request Validation)      │
│  [Deployed in 5+ regions globally]                             │
└────┬──────────────────────────────────────────────────────────┬─┘
     │                                                            │
┌────v──────────────────────────────────────────────────────────v─┐
│                    Microservices Layer                           │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐  │
│  │ Upload Service   │  │ Download Service │  │ List Service │  │
│  │ (Multipart)      │  │ (Range Requests) │  │ (Prefix)     │  │
│  └──────────────────┘  └──────────────────┘  └──────────────┘  │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐  │
│  │ Delete Service   │  │ Version Service  │  │Lifecycle Srv │  │
│  └──────────────────┘  └──────────────────┘  └──────────────┘  │
└────┬──────────────────────────────────────────────────────────┬─┘
     │                                                            │
┌────v──────────────────────────────────────────────────────────v─┐
│                      Data Layer                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  Metadata Store (PostgreSQL - Sharded)                     │ │
│  │  - 1000 shards by bucket_id % 1000                        │ │
│  │  - Cross-region replication (PostgreSQL Streaming Rep)    │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  Cache Layer (Redis/Memcached)                             │ │
│  │  - Hot metadata (recent objects)                           │ │
│  │  - Object listings (prefix cache)                          │ │
│  │  - TTL: 1 hour for listings, 24 hours for object metadata │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  Distributed Object Storage (Custom)                       │ │
│  │  - 100K nodes per region (storage nodes)                   │ │
│  │  - 4MB block size, 3x replication by default              │ │
│  │  - Erasure Coding (4+2) for cold data                     │ │
│  └────────────────────────────────────────────────────────────┘ │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │  Versioning & Timeline Store (Cassandra)                   │ │
│  │  - Immutable log of all version changes                   │ │
│  │  - TTL-based cleanup for expired versions                 │ │
│  └────────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                 Background Services                              │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐  │
│  │Replication Engine│  │ Lifecycle Policy │  │ Garbage      │  │
│  │ (Cross-region)   │  │ Executor         │  │ Collector    │  │
│  └──────────────────┘  └──────────────────┘  └──────────────┘  │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐  │
│  │ Health Monitor   │  │ Rack Rebalancer  │  │ Tier Manager │  │
│  │ (Node failures)  │  │ (After failures) │  │ (Archival)   │  │
│  └──────────────────┘  └──────────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                  Observability Stack                             │
│  [Prometheus Metrics] [ELK Logging] [Jaeger Tracing]           │
└─────────────────────────────────────────────────────────────────┘
```

### Component Description Table

| Component | Responsibility | Technology | Scaling |
|-----------|-----------------|------------|---------|
| API Gateway | Request routing, auth, rate limiting | Nginx/Envoy | 10K RPS per node, 20+ nodes |
| Upload Service | Multipart upload orchestration | Go/Python | Stateless, 10K concurrent uploads/node |
| Download Service | Range requests, resumable downloads | C++/Rust | 100K concurrent streams/node |
| List Service | Prefix scanning, pagination | Go + Redis | Cache hot prefixes |
| Metadata Store | Object metadata, versions | PostgreSQL + Streaming Rep | 1000 shards, 3-way replication |
| Cache Layer | Hot metadata caching | Redis Cluster | 100+ nodes, 1TB hot cache |
| Object Storage | Blob storage, replication | Custom (GFS-like) | 100K nodes per region |
| Replication Engine | Async cross-region copies | Kafka + Worker Pool | Handles 20% write throughput |
| Lifecycle Manager | Auto-archival, expiration | Batch jobs (Airflow/Spark) | Daily scanning, millions/day |
| Garbage Collector | Deleted object cleanup | Background worker | 1TB/day cleanup capacity |

### Core Workflow: Uploading a 100MB Object

```mermaid
sequenceDiagram
    participant Client as Client
    participant Gateway as API Gateway
    participant AuthSvc as Auth Service
    participant UploadSvc as Upload Service
    participant MetaDB as PostgreSQL
    participant Cache as Redis Cache
    participant ObjStore as Object Storage
    participant Replication as Replication Engine
    participant Timeline as Timeline Store

    Client->>Gateway: POST /buckets/{id}/objects?uploads
    Gateway->>AuthSvc: Validate credentials
    AuthSvc-->>Gateway: Token valid

    Gateway->>UploadSvc: Initiate multipart upload
    UploadSvc->>MetaDB: INSERT into multipart_uploads
    MetaDB-->>UploadSvc: upload_id = "upload-123"
    UploadSvc-->>Gateway: {upload_id, bucket_id, key}
    Gateway-->>Client: upload_id (201 Created)


    loop For each 5MB chunk (25 chunks total)
        Client->>Gateway: PUT /buckets/{id}/objects/{key}?uploadId=upload-123&partNumber=N
        Gateway->>UploadSvc: Route to upload handler

        UploadSvc->>ObjStore: Write block_0_to_5MB (3 replicas)
        par Synchronous replication
            ObjStore->>ObjStore: Write to replica 1 (same rack, different node)
            ObjStore->>ObjStore: Write to replica 2 (different rack)
        and Checksum calculation
            ObjStore->>ObjStore: Calculate CRC32C
        end
        ObjStore-->>UploadSvc: {block_id, etag, location_info}

        UploadSvc->>MetaDB: INSERT into upload_parts
        MetaDB-->>UploadSvc: Part 1 recorded
        UploadSvc-->>Gateway: {etag, part_number}
        Gateway-->>Client: ETag confirmation
    end

    Client->>Gateway: POST /buckets/{id}/objects/{key}?uploadId=upload-123 (Complete)
    Gateway->>UploadSvc: Complete multipart upload

    UploadSvc->>MetaDB: SELECT all parts for upload-123
    MetaDB-->>UploadSvc: [part1...part25]
    UploadSvc->>UploadSvc: Verify all parts present, calculate combined ETag

    UploadSvc->>MetaDB: BEGIN TRANSACTION
    UploadSvc->>MetaDB: INSERT into objects (key, size, etag, is_latest=true)
    UploadSvc->>MetaDB: INSERT into object_locations (3 replicas per block)
    UploadSvc->>MetaDB: DELETE from multipart_uploads
    UploadSvc->>MetaDB: COMMIT TRANSACTION
    MetaDB-->>UploadSvc: Success

    UploadSvc->>Cache: SET cache_key "metadata:{bucket}:{key}" (TTL 24h)
    Cache-->>UploadSvc: OK

    UploadSvc->>Timeline: Write version_created event
    Timeline-->>UploadSvc: Recorded

    UploadSvc->>Replication: Queue for cross-region replication (20% chance)
    Replication-->>UploadSvc: Queued

    UploadSvc-->>Gateway: {object_id, etag, size}
    Gateway-->>Client: 200 OK with object metadata

    par Async background processes
        Replication->>ObjStore: Pull blocks from source region
        ObjStore-->>Replication: Blocks transferred
        Replication->>ObjStore: Write to replica region
        ObjStore-->>Replication: Confirmed
        Replication->>MetaDB: Update replica_locations
    end
```

### Step-by-Step Workflow

1. **Initiation**: Client calls `POST /buckets/{id}/objects?uploads` to initiate multipart upload
   - API Gateway authenticates request via Auth Service
   - Upload Service creates record in `multipart_uploads` table
   - Returns `upload_id` to client

2. **Part Upload (repeated 25 times for 100MB)**: Client uploads 5MB chunk with `PUT ... ?uploadId=upload-123&partNumber=N`
   - Upload Service receives chunk
   - Writes to 3 storage nodes synchronously (primary + 2 replicas)
   - Calculates CRC32C checksum for integrity
   - Records part metadata in `upload_parts` table
   - Returns ETag to client

3. **Completion**: Client calls `POST ... /upload-123` with list of all part ETags
   - Upload Service verifies all 25 parts received
   - Computes combined ETag (hash of all part hashes)
   - Atomically creates object record in `objects` table
   - Creates location records for all 75 replica blocks (25 blocks × 3 replicas)
   - Deletes `multipart_uploads` record

4. **Caching**: Upload Service populates Redis with object metadata (24h TTL)
   - Metadata includes size, ETag, storage class, timestamps

5. **Timeline Logging**: Writes immutable event to Cassandra for auditing/versioning

6. **Async Replication**: 20% of writes queued for cross-region replication
   - Replication Engine pulls blocks from source region
   - Writes to replica region asynchronously
   - Updates `object_locations` table with new replica info

---

## 6. Deep Dive

### Component 1: Multipart Upload with Atomic Completion

**Challenge**: Guarantee that either all parts are committed together or upload is aborted. Partial uploads must be garbage-collected.

**Design Details**:
```
State Machine for Multipart Upload:

[INITIATED]
    ↓ (all parts uploaded)
[PARTS_COMPLETE]
    ↓ (complete() called)
[COMMITTED] (object created)
    OR ↓ (abort() called)
[ABORTED] (eligible for cleanup in 24h)
    ↓ (cleanup job)
[GARBAGE_COLLECTED]

Database Implementation:
1. multipart_uploads table tracks state + expires_at
2. Each part written to temporary location (prefix: "/tmp/{upload_id}")
3. Upon complete(), acquire distributed lock on {bucket, key}
4. Atomically: create object record + create location records + delete upload record
5. If complete() fails mid-transaction, upload remains in PARTS_COMPLETE
6. Cleanup job retries failed PARTS_COMPLETE → COMMITTED after 24h
```

**Trade-offs**:

| Aspect | Option A: Temp Copy | Option B: Atomic Rename | Option C: Finalize Token |
|--------|---|---|---|
| **Approach** | Copy parts from temp to final location | Atomic rename/link in object store | Server returns token, client sends it on complete |
| **Pros** | Clean separation; temporary data easy to cleanup | Single operation; no data copy | Prevents double-complete; atomic check |
| **Cons** | 2x bandwidth for copies; slow for large files | Complex in distributed system; rename not atomic | Extra round-trip; token expiry needed |
| **Implementation** | S3v2 era | GCS (uses writable DAG) | Current S3 (token included in response) |
| **Best for** | Small-medium files (<1GB) | Architecture without object copy | Large files requiring finalization |
| **S3 Reality** | Early versions | Not used | Current production approach |

**Implementation**: S3 uses **Option C (Finalize Token)**:
- Each part includes server-generated token
- Complete() call includes all tokens
- Server verifies tokens + validates all parts in single transaction
- If any token invalid/expired, entire complete() fails
- Prevents accidental double-completes

---

### Component 2: Data Replication & Rack Awareness

**Challenge**: Maintain 99.999999999% durability while minimizing bandwidth for replication. Handle node failures transparently.

**Design Details**:
```
Replication Placement Strategy:
- Default: 3 replicas
  Replica 1: Same rack as primary (local read, <1ms)
  Replica 2: Different rack, same datacenter (1-5ms)
  Replica 3: Different AZ (10-50ms)

Rack topology:
    US-West Region
    ├── AZ1 (Datacenter A)
    │   ├── Rack 1 (100 nodes) → Nodes 0-99
    │   ├── Rack 2 (100 nodes) → Nodes 100-199
    │   └── Rack 3 (100 nodes) → Nodes 200-299
    ├── AZ2 (Datacenter B)
    │   └── Racks 4-6 (300 nodes)
    └── AZ3 (Datacenter C)
        └── Racks 7-9 (300 nodes)

Block placement algorithm:
1. Pick primary node uniformly at random from all nodes
2. Pick replica 2 from nodes NOT in same rack as replica 1
   - If possible, prefer different AZ
3. Pick replica 3 from nodes NOT in same racks as 1 or 2
   - Must be different AZ from replica 1

Durability guarantees:
- Single node failure: Data readable from other 2 replicas ✓
- Single rack failure: Data readable from other 2 AZs ✓
- Single AZ failure: Data readable from other 2 AZs ✓
- Simultaneous failure of 2 racks in different AZs: Data lost ✗ (extremely rare)
```

**Consistency Model**:
```
Write Path:
1. Client sends write to primary node
2. Primary writes to disk locally
3. Primary sends to replica 2 and 3 in parallel
4. Waits for ACKs from both replicas (quorum = 2 out of 3)
5. Returns success to client
6. If 1 replica slow/fails: write still succeeds (other replica acks)

Read Path:
- Read from nearest replica (local rack preferred)
- If primary not reachable, read from any replica
- Checksum verification on every read

Rebalancing after node failure:
1. Health monitor detects node down (heartbeat timeout = 30s)
2. Marks node as "down" (not failed, since temporary failures common)
3. If node stays down >10 minutes, begins re-replication
4. Selects new replica node, copies block from healthy replica
5. Updates block_locations table
6. Original node can rejoin anytime before re-replication completes
```

**Trade-offs**:

| Aspect | Option A: 2-Replica | Option B: 3-Replica | Option C: Erasure Code (4+2) |
|--------|---|---|---|
| **Durability** | ~99.9999% (2 nines loss) | ~99.999999999% (11 nines) | ~99.999999999% (11 nines) |
| **Storage overhead** | 2x | 3x | 1.5x |
| **Write latency** | Fastest (1 replica ack) | Slower (2 replicas) | Slowest (4 blocks written) |
| **Read latency** | Fastest (local) | Fast (local replica) | Slower (reconstruct from 4) |
| **Failure recovery** | 1 failure tolerated | 2 simultaneous failures | 2 block failures tolerated |
| **Repair bandwidth** | Full block copy | Full block copy | Calculate parity (cheaper) |
| **Use case** | Hot, fresh data | All data (default) | Cold, archived data (>30 days) |

**S3 Reality**: Primarily uses **Option B (3-Replica)** for hot data, transitions to **Option C** for cold data after 30 days via Glacier.

---

### Component 3: List Operation Prefix Caching & Index

**Challenge**: List millions of objects with prefix filter in <100ms. Handle high cardinality prefixes (billions of objects under one prefix).

**Design Details**:
```
Problem: Listing "photos/" prefix in bucket with 1B photos takes forever

Solution: Hierarchical prefix index + caching

1. Prefix Trie Structure (In-Memory + Persistent):
   /
   ├── photos/ (count: 1B, last_update: 2026-03-17, leader_node: node-42)
   │   ├── 2024/ (count: 500M, leaf: false)
   │   │   ├── 01/ (count: 10M, leaf: false)
   │   │   │   ├── 01/ (count: 100K, leaf: true)
   │   │   │   └── 02/ (count: 101K, leaf: true)
   │   │   └── 02/ (count: 15M, leaf: false)
   │   └── 2025/ (count: 500M, leaf: false)
   ├── documents/ (count: 100M)
   └── videos/ (count: 10M)

2. Leaf nodes (count < 100K) store full key list:
   /photos/2024/01/01/:
   [
     {key: "IMG_001.jpg", size: 2MB, etag: "abc", mod_time: 1234567},
     {key: "IMG_002.jpg", size: 3MB, etag: "def", mod_time: 1234568},
     ... (up to 100K)
   ]

3. Caching strategy:
   - Cache leaf nodes in Redis (TTL 1 hour)
   - Cache counts at all levels (TTL 5 minutes)
   - Invalidate on write: Delete /photos/2024/01/01/ from cache
   - Parent counts invalidated transitively

4. Query execution for "LIST /photos/?prefix=2024/01/&max-keys=1000":
   a) Check Redis for "/photos/2024/01/" cache
   b) If hit: Return first 1000 keys + is_truncated flag
   c) If miss:
      i) Scan PostgreSQL:
         SELECT * FROM objects
         WHERE bucket_id=X AND key LIKE 'photos/2024/01/%'
         ORDER BY key LIMIT 1001
      ii) Assemble into response
      iii) Cache result (TTL 1 hour)

5. Prefix count accuracy:
   - Exact: If leaf has <100K items (cache hit rate ~95%)
   - Approximate: Use cached parent counts + live child count for large prefixes
   - Eventual consistency: Counts updated every 5 minutes
```

**Pagination Implementation**:
```
First request: GET /photos/?prefix=2024/01/&max-keys=1000
Response:
{
  "objects": [100 objects],
  "is_truncated": true,
  "next_marker": "photos/2024/01/IMG_500.jpg"
}

Second request: GET /photos/?prefix=2024/01/&marker=photos/2024/01/IMG_500.jpg&max-keys=1000
Response:
{
  "objects": [1000 objects],
  "is_truncated": false
}

Marker = continuation token = last_key_from_previous_page
Ensures lexicographic scanning without offset overhead
```

**Trade-offs**:

| Aspect | Option A: Full Scan | Option B: Prefix Index | Option C: Bloom Filters |
|--------|---|---|---|
| **Latency for "photos/" (1B items)** | 5-10 sec | 100ms | 50ms + full scan |
| **Storage overhead** | 0 | ~0.1% (counts + trie) | 0.01% (false positives) |
| **Consistency** | Strong (real-time) | Eventual (5min cache) | Weak (probabilistic) |
| **Implementation complexity** | Low | High (trie, caching) | Medium |
| **Scalability** | Breaks at >1M items | Scales to 1B+ items | Scales, but scan needed |
| **Best for** | Small buckets | Large buckets, hot prefixes | Quick existence checks |

**S3 Reality**: Uses **Option B (Prefix Index)** with caching + background trie updates, but abstracts it away. Pricing for LIST API (slow for huge prefixes).

---

## 7. Scalability & Performance

### Scaling Per Layer

#### API Gateway (Entry Point)
```
Challenge: Route 100K RPS globally with <50ms latency

Scaling Strategy:
1. Geographic distribution:
   - 5 regional API Gateway clusters (US, EU, APAC, etc.)
   - Each handles 20K RPS locally
   - Route client to nearest region (GeoDNS)

2. Load balancing per region:
   - 20 gateway nodes per region × 5000 RPS/node = 100K RPS
   - Each node: Nginx/Envoy handling 5K concurrent connections
   - Graceful degradation: If 1 node fails, traffic redistributed

3. Request pipeline:
   a) Rate limit check (token bucket): 10 requests/sec per user
   b) Signature verification: Parallel SIMD for 10K sigs/sec
   c) Request routing: Consistent hash to service instance

4. Caching at gateway:
   - Auth tokens (TTL 5 minutes): 10 million tokens in memory
   - Frequently accessed bucket policies (TTL 1 hour)
```

#### Metadata Store (PostgreSQL Sharding)
```
Challenge: 1M write QPS + 5M read QPS to metadata

Sharding Strategy:
1. Shard key: bucket_id % 1000 (1000 shards)
   - Each shard: Dedicated PostgreSQL server
   - Shard 0: Handles bucket IDs ending in ...000, ...001
   - Shard 999: Handles bucket IDs ending in ...999

2. Per-shard capacity:
   - Write: 1000 write QPS (replication lag <100ms)
   - Read: 5000 read QPS (read replicas)
   - Storage: 50 GB (5B objects / 1000 shards)

3. Within-shard architecture:
   - Primary: Synchronous writes
   - Secondary (hot standby): Real-time streaming replication
   - Read Replicas (3): Async replication, 100-500ms lag

4. Indices:
   - PRIMARY KEY (bucket_id, key, version_id): B-tree
   - (bucket_id, key_prefix): For LIST queries
   - (last_modified): For lifecycle queries
   - (storage_class, last_modified): For tiering

5. Query optimization:
   - LIST queries use key_prefix index
   - Read from replica if <500ms lag acceptable
   - Connection pooling (PgBouncer): 10K connections/shard

6. Cross-shard operations (rare):
   - Bucket deletion: Requires deleting from all 1000 shards
   - Handled by async job (partition by shard, scan in parallel)
```

#### Object Storage (Distributed File System)
```
Challenge: Store 150 EB of data across millions of nodes

Architecture (Similar to Google Colossus / AWS S3):
1. Storage node cluster:
   - 100K nodes per region
   - Each node: 48 TB capacity (mix of HDD/SSD)
   - Each node handles 1000 concurrent operations
   - Total capacity: 100K × 48 TB = 4.8 EB per region

2. Block storage:
   - Block size: 4 MB (balance between fragmentation and overhead)
   - Per node: 12K blocks stored (4MB × 12K = 48TB)
   - Replication: 3 replicas per block across different racks

3. Read path:
   a) Client requests object, API Gateway looks up block list
   b) Returns 3 replica locations (primary, secondary1, secondary2)
   c) Client reads from nearest replica (lowest latency)
   d) Checksum verification (CRC32C)

4. Write path (Pipelined replication):
   a) Client writes to primary node
   b) Primary writes block to disk immediately
   c) Primary forwards to replica2 (pipelined, overlapped with disk write)
   d) Replica2 forwards to replica3 (pipelined)
   e) Replica3 ACKs replica2, replica2 ACKs primary
   f) Primary ACKs client
   - Total write latency: Disk I/O + 2 network hops (~10-50ms)

5. Rebalancing (After node failure):
   - Background replication job: 100 blocks/sec per node
   - Rebuilds failed replica in ~1 hour for fully-loaded node

6. Storage tiers:
   - Hot (SSD): Recent data, high throughput demand
   - Warm (HDD): Older data, moderate access patterns
   - Cold (Glacier-like): Archived data, rare access

   Transitions executed daily:
   - >30 days old → Warm tier
   - >90 days old → Cold tier
```

#### Cache Layer (Redis)
```
Challenge: Cache 320 GB of hot metadata for 100M users

Architecture:
1. Redis Cluster:
   - 100 nodes, 16 shards (100 shards / 16 = 6.25, use 16 for even distribution)
   - 320 GB distributed: ~3.2 GB per node (25% headroom)
   - Each node: 64 GB RAM total

2. Sharding strategy:
   - Key format: "object:{bucket_id}:{key}"
   - Shard by hash(bucket_id) % 16
   - Consistent hashing for rebalancing

3. Content:
   - Object metadata: {size, etag, storage_class, owner} → 500 bytes
   - Object count per prefix: Counts and last update time
   - Bucket policies: JSON, ~10 KB per bucket

4. TTLs:
   - Object metadata: 24 hours
   - Prefix counts: 5 minutes
   - Bucket policies: 1 hour

5. Eviction (if space exceeded):
   - Policy: LRU (least recently used)
   - Never evict within TTL unless memory critical
   - Monitor: Keep cache at 70-80% capacity

6. Reliability:
   - 2 replicas per shard (3 total copies minimum)
   - Automatic failover if primary down
   - Persistence (RDB snapshots every 5 minutes)
```

### Performance Optimizations

```
1. Multipart upload optimization:
   - Parallel part uploads (4 parts in parallel)
   - Client-side part ETag calculation
   - Resumable uploads: Retry failed parts without re-uploading others

2. Download optimization:
   - Range requests for resumable downloads
   - Parallel reads from 3 replicas (read from fastest)
   - Streaming responses (no buffering whole object in memory)

3. List operation optimization:
   - Prefix index + caching (as described in Deep Dive)
   - Delimiter support: "photos/" + delimiter "/" → "photos/2024/"
   - Pagination: Marker-based, not offset-based (O(1) instead of O(n))

4. Metadata query optimization:
   - Connection pooling (PgBouncer, 10K connections/shard)
   - Prepared statements (avoid parsing overhead)
   - Read replicas for LIST queries (eventual consistency acceptable)

5. Replication optimization:
   - Batching: Group small writes into blocks before replicating
   - Compression: Compress blocks before cross-region transfer (40% reduction)
   - Async background replication: Doesn't block primary writes
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Recovery

| Failure Type | Detection | Impact | Recovery |
|---|---|---|---|
| **Storage node down (10%/day)** | Heartbeat timeout (30s) | Affected blocks temporarily unavailable from that node | Read from 2 replicas; after 10min, re-replicate to new node |
| **Storage node data corruption** | Checksum mismatch on read (CRC32C) | Single replica corrupted | Return data from other 2 replicas; re-replicate corrupted block |
| **Storage rack network partition** | All nodes in rack unreachable | Blocks with all 3 replicas in rack unavailable (rare: <0.1%) | Failover to replicas in other racks; rare case after 10 min |
| **Entire AZ down** | Multiple heartbeat failures + network partition | All blocks with primary + replica2 in that AZ unreachable | Read from replica3 (different AZ); re-replicate after 1 hour |
| **Metadata DB shard unavailable** | Connection errors from application | Cannot read/write object metadata | Read from read replica (100-500ms lag); primary recovers from WAL |
| **Metadata DB data corruption** | Checksum failure in PostgreSQL | Metadata corrupted for affected objects | Restore from backup + replication log (RPO: <5 min) |
| **Cache node failure** | Connection timeout to Redis | Increased DB load (100x for uncached metadata) | Auto-failover to replica; cache rebuilt on misses |
| **API Gateway overload** | Queue depth >10K, response time >1sec | Request queueing, 429 Too Many Requests | Scale up nodes; enable request batching |
| **Cross-region replication lag** | Replication queue grows past 10GB | Delayed backup availability (8-24 hour lag) | Prioritize critical buckets; increase replication workers |
| **Client network partition** | TCP connection timeout | Incomplete uploads/downloads | Resume support: Multipart parts can be re-uploaded; range downloads resume |

### Data Durability & Availability

```
Durability Model (11 Nines: 99.999999999%):

1. Probability of data loss:
   - Single node failure: 0 (3 replicas, need 3 to fail)
   - Single rack failure: 0 (replicas in different racks)
   - Single AZ failure: 0 (replica in different AZ)
   - Two simultaneous AZ failures: ~1e-9 (almost never)

   Annual data loss rate: 0.001 / 1B objects = 1 object in 1 billion
   = 99.999999999% durability

2. Availability Model (99.99% uptime = 52 minutes downtime/year):

   Critical path to read success:
   - Primary node up: 99.99%
   - Any replica up: 1 - (0.0001)^3 = 100% (3 nines each = 99.99%^3)
   - Network path available: 99.999%

   Combined: 99.999% + 99.999% + 99.999% = Availability ~99.99%

3. Recovery Time Objectives (RTO):
   - Single node failure → recovery in 1 hour (re-replication)
   - Single AZ failure → recovery in 5-10 minutes (failover, not data copy)
   - Single region failure → recovery in 1-5 minutes (failover to standby region)

4. Recovery Point Objectives (RPO):
   - Normal writes: 0 (3-way replication, quorum ack)
   - Metadata DB: <5 minutes (streaming replication + binlogs)
   - Cross-region backup: 1-24 hours (async replication)
```

### Split-Brain Prevention

```
Scenario: Primary AZ partitioned from others. Two metadata DB primaries claim to be leader.

Prevention mechanisms:

1. Quorum-based leader election (Raft consensus):
   - 5 metadata DB nodes (Raft ensemble)
   - Requires 3/5 majority to elect leader
   - If AZ1 has 2 nodes, AZ2 has 2 nodes, AZ3 has 1 node
   - AZ2 + AZ3 (3 nodes) = majority → become new leader
   - AZ1 (2 nodes) = minority → step down

2. Lease-based safety:
   - Current leader holds lease (10-second interval)
   - Releases lease before stepping down
   - New leader must wait for old leader's lease to expire
   - Prevents simultaneous leadership

3. Fencing mechanism:
   - If old leader partitioned but returns: Cannot write
   - New leader has higher "epoch" number
   - Old leader's writes rejected (epoch mismatch)
   - Requires explicit re-join with data reconciliation
```

---

## 9. Monitoring & Observability

### Key Metrics Table

| Metric | Type | Alert Threshold | Tool |
|--------|------|---|---|
| **Upload Success Rate** | Counter | <99.9% | Prometheus |
| **Upload Latency (p99)** | Histogram | >5 sec | Prometheus |
| **Download Latency (p50)** | Histogram | >500ms | Prometheus |
| **List Operation Latency (p99)** | Histogram | >1 sec | Prometheus |
| **Metadata DB Query Latency (p99)** | Histogram | >100ms | Prometheus |
| **Cache Hit Ratio** | Gauge | <80% | Prometheus |
| **Replication Lag (cross-region)** | Gauge | >24 hours | Prometheus |
| **Object Durability Score** | Gauge | <99.9999% | Custom |
| **Node Failure Rate** | Counter | >1000/day | Prometheus |
| **Disk I/O Latency (p99)** | Histogram | >50ms | Prometheus |
| **Network Packet Loss** | Gauge | >0.1% | Prometheus |
| **Block Corruption Rate** | Counter | >10/million | Prometheus |
| **Metadata DB Replication Lag** | Gauge | >5 sec | Prometheus |
| **API Gateway Queue Depth** | Gauge | >1000 | Prometheus |
| **Storage Node Utilization** | Gauge | >85% | Prometheus |

### Logging & Tracing

```
Logging Strategy:
1. Structured logs (JSON format):
   {
     "timestamp": "2026-03-17T10:30:00.123Z",
     "service": "upload-service",
     "trace_id": "abc-123-def",
     "level": "ERROR",
     "message": "Upload failed",
     "bucket_id": "bid-789",
     "key": "photos/img.jpg",
     "size": 10485760,
     "error": "replica_ack_timeout",
     "duration_ms": 5000,
     "retry_count": 3
   }

2. Log pipeline:
   Service logs → Fluentd → Kafka → ElasticSearch

3. Log retention:
   - Hot logs (last 7 days): Fast queries
   - Warm logs (7-90 days): Slower queries
   - Cold logs (90+ days): Archive to S3 (Glacier)

Distributed Tracing:
1. Trace propagation:
   - Trace ID: Unique per user request
   - Span ID: Each service adds its own span
   - Parent span ID: Track parent-child relationships

2. Critical paths traced:
   - Upload: Client → Gateway → Upload Svc → Storage Nodes
   - Download: Client → Gateway → Download Svc → Storage Nodes
   - List: Client → Gateway → List Svc → Cache/DB

3. Sampling:
   - Sample 0.1% of requests (1 per 1000)
   - 100% sample for errors/slow requests (p99 latency)
   - Tool: Jaeger backend with local Cassandra storage
```

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Option A | Option B (Chosen) | Option C |
|----------|----------|---|---|
| **Replication Strategy** | 2x replication (2 nines) | 3x replication (11 nines) | Erasure Code 4+2 (11 nines, 1.5x overhead) |
| **Metadata Store** | NoSQL (DynamoDB) | PostgreSQL (RDBMS) ← | File-based (filesystem) |
| **Consistency Model** | Strong (slow) | Eventual for reads (fast) ← | Causal consistency (complex) |
| **Shard Key** | User ID (hot spots) | Bucket ID (even distribution) ← | Composite (bucket + key) |
| **Caching Layer** | Memcached (simple) | Redis (richer data structures) ← | Custom in-memory (fast, complex) |
| **Block Size** | 1 MB (more overhead) | 4 MB (optimal) ← | 16 MB (less overhead, slower seek) |
| **List Pagination** | Offset-based (O(n)) | Marker-based (O(1)) ← | Keyset pagination (similar) |
| **Replication Timing** | Synchronous (slow) | Quorum-based (balanced) ← | Asynchronous (fast, risky) |
| **Cross-region Backup** | Synchronous (strong durability, high latency) | Asynchronous (low latency, eventual consistency) ← | Per-region backup (no redundancy) |
| **Authentication** | OAuth 2.0 (complex) | Signature-based (v4) ← | API Key (simple, less secure) |

**Key Trade-off Rationales**:

1. **3x Replication vs Erasure Coding**:
   - 3x chosen because write latency critical (online requests)
   - Erasure coding slower (must write 4 blocks to recover 2)
   - Erasure coding used for cold tier (background jobs tolerate latency)

2. **PostgreSQL vs DynamoDB**:
   - RDBMS chosen for strong transactional guarantees (multipart upload)
   - DynamoDB would require application-level transaction logic
   - Sharding (1000 shards) breaks hot-spot problem

3. **Eventual Consistency for Reads**:
   - Strong consistency would require read from primary only
   - Primary might be slow/down, impacting availability
   - Eventual consistency (read replicas) acceptable for object metadata
   - Write-after-read not guaranteed, but works for object creation

4. **Quorum-based Replication**:
   - Wait for 2 of 3 replicas before ACKing
   - Faster than 3-way (can proceed if 1 replica slow)
   - Slower than asynchronous (but durability guaranteed)
   - Middle ground between speed and durability

---

## 11. Summary

Distributed cloud storage systems require a multi-layered approach combining distributed consensus (Raft for metadata), erasure coding (for durability), and sophisticated replication strategies (rack-aware placement for availability). The design prioritizes the read-after-write consistency model for new objects while tolerating eventual consistency for overwrites, enabling 99.99% availability across multiple regions.

The system scales to exabytes through hierarchical storage (hot/warm/cold tiers), intelligent caching of frequently accessed prefixes, and sharded metadata databases (1000+ shards). Multipart uploads are made reliable through atomic finalization tokens and transactional completion, while data durability reaches 11 nines (99.999999999%) via 3-way replication with rack-aware placement and background integrity checking.

Real-world implementations (S3, GCS, Azure Blob) demonstrate that this architecture can reliably serve billions of objects at petabyte scale while maintaining sub-100ms latencies for both metadata operations and streaming I/O.

---

## 12. References

- **Google Colossus** - Successor to GFS: https://cloud.google.com/blog/products/storage-data-transfer/a-peek-behind-the-curtains-of-colossus-nosql-database
- **AWS S3 Deep Dive** - Amazon's architecture: https://www.allthingsdistributed.com/2006/03/amazon_s3.html
- **Designing Data-Intensive Applications** - Kleppmann, Chapter 5: https://dataintensive.net/
- **Facebook Haystack** - Photo storage optimizations: https://www.usenix.org/conference/osdi10/finding-needle-haystack-facebooks-photo-storage
- **Ceph Object Storage** - Open-source distributed storage: https://ceph.io/en/
- **Azure Blob Storage Internals**: https://azure.microsoft.com/en-us/blog/design-patterns-for-azure-storage/
- **Erasure Codes in Practice** (Facebook): https://research.facebook.com/file/1266637197547948/xorbas.pdf
