# System Design: Distributed Locking Service

## 1. Requirements Clarification

### Functional Requirements (FRs)
1. **Acquire lock** - Client requests lock with timeout
2. **Release lock** - Client releases lock when done
3. **Lock expiration** - Auto-release lock if client crashes
4. **Re-entrant locks** - Same client can acquire same lock multiple times
5. **Lock ordering** - Prevent deadlocks (total ordering of locks)
6. **Watch/subscribe** - Notify when lock becomes available
7. **Distributed transactions** - Atomic operations with multiple locks
8. **Leadership election** - Single leader among multiple servers

### Non-Functional Requirements (NFRs)
- **Latency**: Lock acquisition <100ms (p99)
- **Throughput**: 100K lock operations/sec
- **Availability**: 99.99% uptime (4 nines)
- **Consistency**: Linearizability (strong consistency)
- **Scalability**: Support unlimited locks across thousands of nodes
- **Safety**: No two clients can hold same lock simultaneously
- **Fairness**: FIFO lock ordering (no starvation)
- **Durability**: Lock state survives node failures

### Out of Scope
- Read-write locks (RWLock) - only exclusive locks
- Semaphores (counting locks)
- Condition variables
- Lock debugging/deadlock detection

---

## 2. Back-of-the-Envelope Estimation

### Scale Assumptions
| Metric | Value |
|--------|-------|
| Applications/services | 1000 |
| Average locks per service | 100 |
| Total locks in system | 100K |
| Peak lock ops/sec | 100K |
| Concurrent lock holders | 10K |
| Concurrent waiters | 50K |
| Lock hold time (average) | 100ms |
| Lock wait time (average) | 50ms |

### Operations Calculation
```
Peak load breakdown:
- Acquire: 60K ops/sec (60%)
- Release: 40K ops/sec (40%)

Concurrent locks:
- Hold time: 100ms
- Concurrent holders: 100K ops/sec × 0.1s = 10K

Waiting queue:
- Wait time: 50ms
- Concurrent waiters: 100K ops/sec × 0.05s = 5K
- Queue depth: 50K (can be long during contention)
```

### Memory Requirements
```
Per lock:
- Lock ID (UUID): 16 bytes
- Owner ID: 8 bytes
- Expire timestamp: 8 bytes
- Waiters queue: ~100 bytes per waiting client (avg 10 waiters = 1KB)
- Metadata: 100 bytes
- Total: ~1.5 KB per lock

Total locks in system: 100K
Memory: 100K × 1.5 KB = 150 MB (highly compressible)

Watchers/subscribers per lock:
- Average: 5 watchers per lock
- Total watchers: 100K × 5 = 500K watch subscriptions
- Memory: 500K × 50 bytes = 25 MB
```

### Network Bandwidth
```
Inbound (from clients):
- 100K lock ops/sec × 500 bytes/request = 50 MB/sec

Outbound (to clients):
- 100K lock acks/sec × 100 bytes = 10 MB/sec
- Watch notifications: ~10K/sec × 100 bytes = 1 MB/sec
- Total: 11 MB/sec

Peer-to-peer replication (consensus):
- Raft logs: ~500 bytes per entry
- 100K/sec × 500 bytes = 50 MB/sec (replicated to other nodes)
```

### Failure & Recovery
```
Node crash recovery:
- RTO (Recovery Time Objective): <10 seconds
- RPO (Recovery Point Objective): 0 (persistent log)
- Locks re-established from persistent log

Consistency:
- Linearizability: Each operation has single ordering
- No stale locks visible (if someone holds lock, release will be seen before next acquire)
```

---

## 3. API Design

### Lock Operations (REST)

#### Acquire Lock
```http
POST /v1/locks/{lock_id}
Authorization: Bearer {token}
Content-Type: application/json
X-Client-ID: client-abc123

{
  "timeout_ms": 30000,      // Max time to wait for lock
  "lock_duration_ms": 60000, // How long to hold lock
  "acquire_timestamp": 1710675000000
}

Response (200 OK - acquired immediately):
{
  "lock_id": "resource-123",
  "owner_id": "client-abc123",
  "lease_token": "token-xyz789",
  "acquired_at": 1710675000100,
  "expires_at": 1710675060100,
  "position": 0  // Position in queue (0 = acquired)
}

Response (202 Accepted - waiting in queue):
{
  "lock_id": "resource-123",
  "owner_id": "client-abc123",
  "position": 5,  // Your position in queue
  "estimated_wait_ms": 250
}

Response (408 Timeout):
{
  "error": "lock_timeout",
  "message": "Timeout waiting for lock after 30000ms"
}
```

#### Release Lock
```http
DELETE /v1/locks/{lock_id}
Authorization: Bearer {token}
X-Client-ID: client-abc123
X-Lease-Token: token-xyz789

Response (204 No Content):
(success - lock released)

Response (403 Forbidden):
{
  "error": "not_lock_owner",
  "message": "Client abc123 does not own this lock"
}

Response (410 Gone):
{
  "error": "lock_expired",
  "message": "Lock already expired, cannot release"
}
```

#### Renew Lock (Extend expiration)
```http
POST /v1/locks/{lock_id}/renew
X-Client-ID: client-abc123
X-Lease-Token: token-xyz789

{
  "extend_ms": 30000  // Extend by 30 seconds
}

Response (200 OK):
{
  "lease_token": "token-xyz789",
  "expires_at": 1710675090100
}
```

#### Get Lock Status
```http
GET /v1/locks/{lock_id}
Authorization: Bearer {token}

Response (200 OK):
{
  "lock_id": "resource-123",
  "owner_id": "client-xyz",
  "acquired_at": 1710675000100,
  "expires_at": 1710675060100,
  "queue": [
    {"client_id": "client-abc123", "position": 1, "waited_ms": 500},
    {"client_id": "client-def456", "position": 2, "waited_ms": 400}
  ],
  "watchers_count": 10
}
```

#### Watch Lock (WebSocket)
```
WebSocket: wss://api.locking.com/v1/locks/{lock_id}/watch
X-Client-ID: client-abc123

Server-sent events:
{
  "type": "lock_released",
  "lock_id": "resource-123",
  "previous_owner": "client-xyz",
  "timestamp": 1710675050000
}

Client can then attempt to acquire without polling.
```

#### Batch Acquire Locks (Atomicity)
```http
POST /v1/locks/batch-acquire
X-Client-ID: client-abc123

{
  "locks": [
    {"lock_id": "db-1", "timeout_ms": 5000},
    {"lock_id": "db-2", "timeout_ms": 5000},
    {"lock_id": "db-3", "timeout_ms": 5000}
  ],
  "timeout_ms": 10000
}

Response (200 OK - all acquired):
{
  "acquired": [
    {"lock_id": "db-1", "lease_token": "token-1"},
    {"lock_id": "db-2", "lease_token": "token-2"},
    {"lock_id": "db-3", "lease_token": "token-3"}
  ]
}

Response (408 Timeout):
{
  "error": "batch_timeout",
  "acquired": [
    {"lock_id": "db-1", "lease_token": "token-1"}
  ],
  "failed": [
    {"lock_id": "db-2", "reason": "timeout"}
  ]
}
```

---

## 4. Data Model / Schema Design

### Core Data Structures

#### Lock State Machine
```
Per lock, maintain state:

State: FREE → LOCKED → FREE (cycle repeats)

LOCKED state transitions:
- Lock acquired by client A (owner=A, expires=T)
- Client A renews: expires=T+30s
- Client A releases: state=FREE
- If T expires: state=FREE (auto-release)

Waiting queue (FIFO):
- When lock acquired: PUT request added to queue[PENDING]
- When available: Request moves to PROCESSING
- After grant: Request moves to ACQUIRED
```

#### Lock Entry (In-Memory)
```
Lock {
  lock_id: string,           // Unique ID
  owner_id: string,          // Current owner (null if free)
  lease_token: UUID,         // Unique token per ownership
  acquired_timestamp: int64,
  expires_timestamp: int64,
  version: int,              // For optimistic locking

  queue: [
    {
      client_id: string,
      request_id: UUID,
      enqueued_timestamp: int64,
      timeout_timestamp: int64,
      status: PENDING|PROCESSING|GRANTED|TIMEOUT
    },
    ...
  ],

  watchers: Set<client_id>,  // Clients watching this lock
  state: FREE|LOCKED
}
```

#### Log Entry (Persistent, Raft)
```
LogEntry {
  index: int,              // Raft index
  term: int,               // Raft term
  timestamp: int64,

  operation: {
    type: ACQUIRE|RELEASE|RENEW|EXPIRE,
    lock_id: string,
    client_id: string,
    lease_token: UUID,
    expires_timestamp: int64
  }
}
```

### Database Schema (PostgreSQL for durability)

#### Locks Table
```sql
CREATE TABLE locks (
  lock_id VARCHAR(255) PRIMARY KEY,
  owner_id VARCHAR(255),
  lease_token UUID,
  acquired_at BIGINT,
  expires_at BIGINT,
  version INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT NOW(),

  INDEX idx_owner (owner_id),
  INDEX idx_expires (expires_at)  -- For cleanup job
);
```

#### Lock Queue Table
```sql
CREATE TABLE lock_queues (
  queue_id BIGINT PRIMARY KEY AUTO_INCREMENT,
  lock_id VARCHAR(255) NOT NULL,
  client_id VARCHAR(255) NOT NULL,
  request_id UUID NOT NULL,
  enqueued_at BIGINT NOT NULL,
  timeout_at BIGINT NOT NULL,
  status VARCHAR(32) DEFAULT 'PENDING',

  FOREIGN KEY (lock_id) REFERENCES locks(lock_id),
  INDEX idx_lock_status (lock_id, status),
  INDEX idx_timeout (timeout_at),
  UNIQUE(lock_id, request_id)
);
```

#### Lock Leases (Track ownership)
```sql
CREATE TABLE leases (
  lease_token UUID PRIMARY KEY,
  lock_id VARCHAR(255) NOT NULL,
  client_id VARCHAR(255) NOT NULL,
  acquired_at BIGINT NOT NULL,
  expires_at BIGINT NOT NULL,
  renewed_at BIGINT,

  FOREIGN KEY (lock_id) REFERENCES locks(lock_id),
  INDEX idx_client (client_id),
  INDEX idx_expires (expires_at)
);
```

#### Audit Log (Compliance)
```sql
CREATE TABLE lock_audit (
  audit_id BIGINT PRIMARY KEY AUTO_INCREMENT,
  lock_id VARCHAR(255) NOT NULL,
  client_id VARCHAR(255),
  operation VARCHAR(32),
  timestamp BIGINT NOT NULL,
  result VARCHAR(32),
  error_message TEXT,

  INDEX idx_lock_timestamp (lock_id, timestamp DESC),
  INDEX idx_client_timestamp (client_id, timestamp DESC)
);
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────────────┐
│                Clients (1000 applications)                      │
│    (Microservices, Workers, Background Jobs)                    │
└────┬────────────────────────────────────────┬───────────────────┘
     │                                        │
┌────v────────────────────────────────────────v─────────────────┐
│                      API Gateway Layer                         │
│  (Rate Limiting, Auth, Load Balancing, Connection Pooling)    │
│  Capacity: 100K requests/sec                                  │
└────┬────────────────────────────────────────┬───────────────────┘
     │                                        │
┌────v────────────────────────────────────────v─────────────────┐
│            Locking Service (Distributed)                       │
│  [Primary-Replica or Multi-Leader Setup]                       │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │ Request Handler                                          │ │
│  │ - Parse lock request                                     │ │
│  │ - Validate client token                                  │ │
│  │ - Route to lock manager                                  │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │ Lock Manager (In-Memory)                                 │ │
│  │ - Manage lock state                                      │ │
│  │ - FIFO queue per lock                                    │ │
│  │ - Handle timeouts                                        │ │
│  │ - Trigger watchers on release                            │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │ Consensus Engine (Raft)                                  │ │
│  │ - Replicate lock changes                                 │ │
│  │ - Handle leader election                                 │ │
│  │ - Persist to state machine                               │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │ State Machine                                            │ │
│  │ - In-memory lock state                                   │ │
│  │ - Durable snapshot (RocksDB/LevelDB)                     │ │
│  └──────────────────────────────────────────────────────────┘ │
└────┬────────────────────────────────────────┬───────────────────┘
     │                                        │
┌────v────────────────────────────────────────v─────────────────┐
│         Persistence & Replication Layer                        │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │ Write-Ahead Log (WAL)                                    │ │
│  │ - Raft log entries                                       │ │
│  │ - Stored on disk (SSD)                                   │ │
│  │ - Rotation every 1GB or 1 hour                           │ │
│  └──────────────────────────────────────────────────────────┘ │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │ Snapshot Storage (PostgreSQL)                            │ │
│  │ - Full state dump every 100K log entries                 │ │
│  │ - Enables faster node startup                            │ │
│  └──────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                  Cluster Topology                               │
│  [3-5 Nodes in Raft Cluster]                                    │
│                                                                 │
│  Node 1 (Leader)      Node 2 (Follower)      Node 3 (Follower) │
│  [Primary]            [Replica]               [Replica]         │
│  - Accept writes      - Accept reads          - Accept reads    │
│  - Replicate          - Sync from leader      - Sync from leader│
│  - Serve clients      - Redirect writes       - Redirect writes │
│                                                                 │
│  Heartbeat: 150ms (leader → followers)                         │
│  Election timeout: 300-600ms                                   │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│              Background Services                                │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐  │
│  │ Lock Expiration  │  │ Queue Cleaner    │  │ Health Check │  │
│  │ (Sweep Job)      │  │ (Timeout cleanup)│  │ (Heartbeat)  │  │
│  └──────────────────┘  └──────────────────┘  └──────────────┘  │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────┐  │
│  │ Snapshot Manager │  │ Audit Logger     │  │ Deadlock     │  │
│  │ (Every 100K ops) │  │ (Write history)  │  │ Detector     │  │
│  └──────────────────┘  └──────────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│               Monitoring & Observability                         │
│  [Prometheus, Grafana] [ELK Stack] [Jaeger Tracing]            │
└─────────────────────────────────────────────────────────────────┘
```

### Component Description Table

| Component | Responsibility | Technology | Latency |
|-----------|-----------------|------------|---------|
| Request Handler | Auth, format validation | Go/Rust | <1ms |
| Lock Manager | In-memory state, FIFO queue | Custom, lock-free | <1ms |
| Consensus Engine | Raft leader election, replication | etcd/Consul | <10ms |
| State Machine | Lock state persistence | RocksDB | <5ms |
| Write-Ahead Log | Durability guarantee | SSD disk | <10ms |
| Snapshot Generator | Periodic state dump | PostgreSQL | Background job |
| Expiration Sweep | Cleanup expired locks | Background job | Once per minute |
| Watch Handler | WebSocket subscriptions | WebSocket server | <1ms |

### Core Workflow: Lock Acquisition

```mermaid
sequenceDiagram
    participant Client as Client App
    participant Gateway as API Gateway
    participant Leader as Raft Leader
    participant Follower as Raft Follower (Replica)
    participant WAL as Write-Ahead Log
    participant InMem as In-Memory Lock State
    participant Queue as Lock Queue
    participant Watcher as WebSocket Watcher

    Client->>Gateway: POST /v1/locks/resource-123 (timeout=5s)
    Gateway->>Gateway: Validate format, auth token

    Gateway->>Leader: Forward lock request
    Leader->>Leader: Check if lock free

    alt Lock immediately available
        Leader->>InMem: Update lock state (owner=client, expires=T+1m)
        Leader->>WAL: Append ACQUIRE log entry
        WAL-->>Leader: Confirmed (durable)

        par Replicate to followers
            Leader->>Follower: Append entry (index=N, term=T)
            Follower->>Follower: Apply to state machine
            Follower->>WAL: Persist log entry
            Follower-->>Leader: ACK
        and Respond to client
            Leader-->>Gateway: Grant lock (lease_token=xyz)
        end

        Gateway-->>Client: 200 OK (lock acquired immediately)

    else Lock held by someone else
        Leader->>Queue: Add client to waiting queue[resource-123]
        Leader->>WAL: Append ENQUEUE log entry
        WAL-->>Leader: Confirmed

        Leader->>Follower: Replicate ENQUEUE entry
        Follower-->>Leader: ACK

        Leader-->>Gateway: 202 Accepted (position=3, wait ~500ms)
        Gateway-->>Client: 202 (lock will be yours soon)

        Note over Client,Watcher: Client waits (polling or WebSocket)

        rect Event: Current owner releases lock
            Client->>Leader: DELETE /v1/locks/resource-123 (release)
            Leader->>InMem: Update lock state (owner=null, free)
            Leader->>Queue: Get next waiter (FIFO)
            Leader->>InMem: Grant lock to next waiter

            Leader->>WAL: Append RELEASE + ACQUIRE logs
            WAL-->>Leader: Confirmed

            Leader->>Follower: Replicate
            Follower-->>Leader: ACK

            Leader->>Watcher: Broadcast notification
            Watcher-->>Watcher: Notify all watchers
        end

        Note over Client: Next waiter receives lock grant
    end
```

### Step-by-Step Workflow

1. **Client submits lock request**: `POST /locks/resource-123` with timeout (e.g., 5 seconds)
   - API Gateway validates format and auth token
   - Routes to Raft leader

2. **Leader evaluates lock state**:
   - If lock is FREE: Immediately grant
   - If lock is LOCKED: Add client to waiting queue

3. **If lock granted immediately**:
   - Leader updates in-memory lock state
   - Appends ACQUIRE entry to write-ahead log
   - Replicates log entry to followers (quorum majority)
   - Returns 200 OK with lease token to client

4. **If lock must wait**:
   - Leader enqueues client in FIFO queue
   - Appends ENQUEUE entry to log
   - Replicates to followers
   - Returns 202 Accepted with position in queue
   - Client can poll or watch via WebSocket

5. **When current owner releases lock**:
   - Client sends DELETE request with lease token
   - Leader verifies ownership (token must match)
   - Marks lock as FREE
   - Dequeues next waiter (FIFO)
   - Grants lock to next waiter
   - Appends RELEASE + ACQUIRE entries to log
   - Replicates to followers
   - Broadcasts to watchers via WebSocket

6. **Lock expiration** (if holder crashes):
   - Background job scans locks every 60 seconds
   - Finds expired locks (expires_timestamp < now)
   - Marks as FREE
   - Grants to next waiter
   - Replicates to followers

7. **Watcher notification** (optional, for efficiency):
   - Client can subscribe via WebSocket: `GET /locks/resource-123/watch`
   - Upon release, leader sends notification
   - Client receives notification, knows lock available
   - Avoids polling overhead

---

## 6. Deep Dive

### Component 1: Raft Consensus & Linearizability

**Challenge**: Guarantee strong consistency across distributed nodes. Ensure that once a lock is acquired, no other client can acquire it simultaneously (even during network partitions).

**Design Details**:
```
Raft Protocol Overview:

State: Each node maintains (on disk + in-memory):
- currentTerm: Current election term (starts at 0)
- votedFor: Candidate voted for in current term
- log[]: Array of log entries
- commitIndex: Index of highest committed entry
- lastApplied: Index of highest applied entry

Three states:
- Follower (default): Accepts RPCs from leader/candidate
- Candidate: Requests votes to become leader
- Leader: Serves client requests, replicates log

Normal operation (no failures):

1. Client sends lock request to leader
2. Leader appends entry to local log
3. Leader sends AppendEntries RPC to all followers (replicates log)
4. Followers append entry to their logs
5. Leader waits for majority (N/2 + 1 nodes including self) to ACK
6. Upon majority ACK: Entry committed, leader applies to state machine
7. Leader sends response to client

Example (5 nodes: Leader + 4 followers):
  Step 1: Leader appends entry to its log (local): [1]
  Step 2: Leader sends to 4 followers
  Step 3: Followers append: [1]
  Step 4: Leader receives 2 ACKs (3 total, including self = majority)
  Step 5: Entry committed, leader applies
  Step 6: Leader responds to client: "Lock acquired"

Linearizability guarantee:

Lock request ordering:
1. Client A requests lock @ timestamp=100
2. Client B requests lock @ timestamp=101
3. Lock acquired by A at term=5, index=100
4. Lock released by A at term=5, index=105
5. Lock acquired by B at term=5, index=106

Invariant: No two clients can hold same lock simultaneously
- If A holds lock at index=100, release at index=105
- B can acquire at index=106 (after release)
- Raft ensures total ordering: index strictly increases

Proof of safety:
- Raft guarantees logs are identical across majority
- Leader can only commit entry if replicated to majority
- New leader must contain all previously committed entries
- Therefore: No conflicting state visible to clients

Network partition handling:

Scenario: 5-node cluster, partition creates 2 + 3

Minority (2 nodes):
- Can't reach majority
- Leader steps down
- Cannot commit new entries
- Old leader rejects new lock requests (returns "not leader")

Majority (3 nodes):
- Elect new leader among 3 nodes
- Can commit new entries
- Can grant new locks
- Clients redirect to new leader

When partition heals:
- Minority nodes learn about new leader
- Apply all committed entries from majority
- Become followers of new leader
- Clients reconnect seamlessly

Total ordering example (no fencing):

Without fencing tokens, race condition:
1. Client A holds lock @ leader L1
2. L1 crashes, network partition
3. L1 isolated (can't reach majority)
4. Majority elects new leader L2
5. Client A still thinks it holds lock (L1 may have committed write)
6. L2 grants lock to client B
7. Both A and B think they hold lock (VIOLATION)

Solution: Fencing tokens (monotonic counters)

Each lock grant includes:
- Lease token: {lock_id, client_id, fencing_token}
- Fencing token: Monotonically increasing (1, 2, 3, ...)

When client uses lock (writes to resource):
- Include fencing token in write
- Resource (e.g., shared file) rejects if token < last_accepted_token

Example:
- Client A gets lock @ term=3, fencing=10
- Client A writes file with fencing=10 (accepted)
- Network partition
- Majority: A isolated, B gets lock @ term=4, fencing=11
- B writes file with fencing=11 (accepted)
- Partition heals
- A tries to write with fencing=10 (REJECTED, 10 < 11)

Consensus mechanism details:

Log entry format:
{
  term: 5,
  index: 100,
  type: "LOCK_ACQUIRE",
  lock_id: "resource-123",
  client_id: "client-A",
  fencing_token: 42
}

Replication process:
1. Leader: AppendEntries RPC to all followers
   - Include: last log index, last log term, entries to replicate
   - Followers validate: entries extend their log consistently

2. Follower: AppendEntries handler
   - If term < leader's term: Update term, become follower
   - If entries don't match log: Return false (hole in log)
   - Append entries, update commitIndex

3. Leader: Handle responses
   - Follower ACKs: nextIndex[follower] = entry.index
   - Follower rejects: nextIndex[follower]-- (retry with earlier entries)
   - If majority ACKs: Mark entry committed, apply to state machine

Election timeout:
- Each node: randomized timeout (150-300ms)
- If no heartbeat within timeout: Become candidate
- Request votes from all nodes
- Candidate that gets majority votes becomes leader

Heartbeat:
- Leader: Sends AppendEntries RPC every 50ms (empty if no entries)
- Keeps followers from timing out
- Demonstrates leader's liveness
```

**Trade-offs**:

| Aspect | Option A: Paxos | Option B: Raft ← | Option C: Zookeeper (ZAB) |
|--------|---|---|---|
| **Complexity** | High (multiple rounds) | Medium (easier to understand) | High (complex protocol) |
| **Fault tolerance** | Handles any N/2 failures | Handles (N-1)/2 failures | Handles (N-1)/2 failures |
| **Performance** | Slower (multiple phases) | Faster (single round) | Comparable to Raft |
| **Implementation** | Hard (subtleties) | Easier | Hard |
| **Worst-case latency** | High | Medium | Medium |
| **Production readiness** | Google Chubby | etcd, Consul | Hadoop YARN, Kafka |

**S3 Reality**: Raft chosen for **Option B** due to simplicity and strong consistency. Zookeeper also viable but heavier.

---

### Component 2: Lease Tokens & Fencing

**Challenge**: Prevent "zombie" clients (those that crashed but restarted) from thinking they still hold a lock. Ensure atomicity of lock + resource write.

**Design Details**:
```
Lease token approach:

Traditional lock (without fencing):
Time    Client A              Lock Service            File
t=0                          Lock: FREE
t=10    Acquire lock         GRANT (token=1)
t=20    (network partition)
t=30    Write data with      ...                      [data written]
        token=1
t=40                         (elect new leader)
t=45                                                  Lock: FREE
t=50                         (GRANT to B, token=2)
t=60    (partition heals)
        Writes again with    [REJECT: 1 < 2]         [not written]
        token=1              (file rejects old token)

With fencing:
- File server rejects writes with token < last_accepted_token
- Prevents zombie writes (writes from old epoch)
- Guarantees atomicity

Lease token structure:

Token = {
  lock_id: string,
  fencing_counter: int,  // Monotonically increases
  owner_id: string,
  issued_at: timestamp,
  expires_at: timestamp
}

Example lifecycle:
1. Client A requests lock at t=100
   - Raft appends entry: ACQUIRE(A, counter=1)
   - Raft majority commits
   - Leader responds: token={lock_id, counter=1, expires=t+60s}

2. Client A renews lock at t=150 (before expiration)
   - Raft appends entry: RENEW(A, counter=1)
   - Leader responds: token={lock_id, counter=1, expires=t+120s}
   - Counter stays same (same ownership epoch)

3. Client A releases lock at t=200
   - Raft appends entry: RELEASE(A, counter=1)
   - Leader marks lock FREE

4. Client B requests lock at t=210
   - Raft appends entry: ACQUIRE(B, counter=2)
   - Leader responds: token={lock_id, counter=2, expires=t+60s}
   - Counter increments (new ownership epoch)

Distributed algorithm for token generation:

Problem: If multiple clients request lock simultaneously, might get same token

Solution: Leader generates tokens atomically
- Each ACQUIRE entry has monotonically increasing token
- No two clients get same {lock_id, counter} pair

Guarantee:
- Token uniqueness: Each ACQUIRE increments counter
- Durability: Token stored in Raft log (survives crashes)
- Ordering: Token reflects Raft index (causal ordering)

Resource side (file server) validation:

When client writes to file with token:
  File server: {fencing_counter: 5}  // Last write had counter=5

  New write arrives with token.counter=3
  Validation: token.counter > current_counter
  Result: 3 > 5? NO → REJECT

  New write arrives with token.counter=7
  Validation: token.counter > current_counter
  Result: 7 > 5? YES → ACCEPT
  Update: current_counter = 7

This prevents zombie writes from old epochs.

Re-entrancy with fencing:

Problem: Same client might request same lock multiple times
- Need to support re-entrant locks (same owner acquires again)

Solution: Lease token renewal
1. Client A acquires lock with token={counter=5}
2. Client A acquires same lock again
   - Check: Already owner? YES
   - Action: Grant immediately (re-entrant, same counter=5)
   - No counter increment (same epoch)
3. Client A must release twice to fully release lock
   - Release count = 2
   - First release: Release count = 1 (still owned by A)
   - Second release: Release count = 0 (now FREE)

Re-entrancy example:
  ACQUIRE(A, counter=5):         Reference count = 1
  ACQUIRE(A, counter=5):         Reference count = 2 (re-entrant)
  RELEASE(A, counter=5):         Reference count = 1 (still owns)
  RELEASE(A, counter=5):         Reference count = 0 (released)
```

**Trade-offs**:

| Aspect | Option A: No Fencing | Option B: Fencing Token ← | Option C: Chubby Cell |
|--------|---|---|---|
| **Zombie write protection** | None (unsafe) | Strong (fencing_counter) | Strong (fencing_counter) |
| **Complexity** | Low | Medium | High |
| **Resource coordination** | Must implement client-side | Server validates | Server validates |
| **Performance** | Fast | Fast (<1µs per check) | Slow (requires centralized decision) |
| **Correctness guarantees** | Weak | Strong (linearizability) | Strong |
| **Real-world usage** | Dangerous (not recommended) | Google Chubby, etcd | Google internal |

**S3 Reality**: Fencing tokens used in **Option B** for safety. Resources (files, databases) validate tokens before accepting writes.

---

### Component 3: FIFO Queue & Fairness

**Challenge**: Prevent starvation. Ensure clients waiting for locks are served in FIFO order (first-come-first-served). Avoid priority inversion.

**Design Details**:
```
FIFO Queue implementation per lock:

Lock state:
{
  lock_id: "resource-123",
  owner_id: "client-A" (null if free),
  fencing_token: 5,
  queue: [
    {client_id: "B", request_id: UUID-1, timestamp: 1000, status: PENDING},
    {client_id: "C", request_id: UUID-2, timestamp: 1005, status: PENDING},
    {client_id: "D", request_id: UUID-3, timestamp: 1010, status: PENDING}
  ]
}

Semantics:
- Clients acquire in timestamp order (FIFO)
- No jumping queue (no priority)
- Timeout enforced per client (fairness: no starvation)

State transitions per queued request:

PENDING → PROCESSING → GRANTED → RELEASED
  ↓
  ├→ TIMEOUT (if timeout exceeded)
  └→ CANCELED (if client explicitly cancels)

Example timeline:

t=1000: Client B requests lock (lock free → acquired immediately)
        Queue: empty

t=1005: Client C requests lock (lock held by B → enqueued)
        Queue: [C:PENDING]

t=1010: Client D requests lock (lock held by B → enqueued)
        Queue: [C:PENDING, D:PENDING]

t=1050: Client B releases lock
        Leader: Dequeue C (FIFO order)
        Leader: Grant lock to C (fencing_token increments: 5→6)
        Queue: [D:PENDING]

t=1055: Client C renews lock (extend timeout)
        C still holds lock

t=1090: Client C releases lock
        Leader: Dequeue D (FIFO order)
        Leader: Grant lock to D (fencing_token increments: 6→7)
        Queue: []

Timeout handling:

Client requests lock with timeout=5000ms:

t=0:    Client C enqueued (timeout=5000ms)
        Queue: [C:PENDING @ t=0, timeout=t+5000]

t=3000: Client C still waiting (3 seconds elapsed)
        B releases lock
        Leader: Dequeue C (within timeout)
        Grant C the lock

Alternative (timeout exceeded):

t=0:    Client C enqueued (timeout=5000ms)
t=4000: Client B still holding lock (no release)
t=5000: C's timeout exceeded
        Leader: Remove C from queue
        Queue: [] (C marked TIMEOUT)
        Send response to C: "timeout"

Starvation prevention:

Problem: If high-priority jobs keep acquiring lock, low-priority jobs never get it

Solution: FIFO queue ensures fairness
- Each client waits in queue order
- No client can jump queue (fairness guarantee)
- Timeout prevents infinite waiting (no deadlock)

Potential issue: Client timeout too long → slow resource release

Solution: Client can renew timeout
  Client C: Request timeout=10000ms
  At t=8000: C renews timeout (extends by 10000ms)
  New timeout: t=18000
  Prevents wasting queue position due to temporary delay

Batch release optimization:

When lock released with many waiters in queue:

Option A (Naive): Grant one waiter at a time
  t=0: Release lock
  t=10ms: Grant to next waiter
  t=20ms: Grant to next waiter (if first released)
  t=30ms: ...
  Problem: Slow cascade, high latency for tail waiters

Option B (Optimized): Grant next waiter immediately
  t=0: Release lock → Dequeue next → Grant (single operation)
  t=5ms: Next waiter now holds lock
  Leader: Already preparing next grant for t+5ms
  Better latency: Reduces cascade effect

Handling network delays:

Scenario: Client C enqueued at t=1000, but network delay = 100ms

t=1000: Client C sends lock request
t=1100: Request arrives at leader
t=1100: Leader enqueues C (timestamp=1100, but request sent at t=1000)
t=1500: Client B releases lock
        Leader dequeues: C (FIFO)
t=1600: Leader sends grant to C
t=1700: C receives grant

Solution: Use server-assigned timestamp
- Client sends: request_id, timeout (not timestamp)
- Leader assigns: server_timestamp on arrival
- Queue ordered by: server_timestamp (not client timestamp)

Fairness guarantee with server timestamp:
- FIFO order determined by leader's clock (single source of truth)
- No client can game the system (claim early arrival)
- All clients ordered consistently

Example of fairness:
  t=1000: C requests → server_timestamp=1000
  t=1001: B requests → server_timestamp=1001
  Queue order: C (1000) < B (1001)
  C gets lock first (not B, even though B is faster client)
```

**Trade-offs**:

| Aspect | Option A: Priority Queue | Option B: FIFO Queue ← | Option C: Timeout-only |
|--------|---|---|---|
| **Fairness** | Unfair (priority starvation) | Fair (FIFO) | Fair (timeout prevents starvation) |
| **Latency for high-priority** | Low | Higher (wait in queue) | Variable |
| **Implementation** | Heap (log n) | Array/Queue (O(1)) | No queue needed |
| **Starvation** | Yes (low priority) | No (FIFO) | No (timeout) |
| **Predictability** | Unpredictable | Predictable (FIFO) | Somewhat predictable |
| **Real-world usage** | OS thread scheduling | File locks (POSIX) | Database locks (MySQL) |

**S3 Reality**: FIFO queue used in **Option B** for fairness. Distributed locks should not prioritize to maintain predictability.

---

## 7. Scalability & Performance

### Scaling Per Layer

#### API Gateway (100K requests/sec)
```
Challenge: Handle 100K lock ops/sec from 1000 clients

Scaling strategy:
1. Multiple gateway instances: 20 nodes
   - Each handles 5K requests/sec
   - Load balanced via round-robin DNS

2. Connection pooling:
   - Persistent TCP to leader (HTTP/2 multiplexing)
   - 1000 concurrent connections per gateway

3. Request batching (optional):
   - Batch multiple lock ops into single message
   - Reduces round trips (5-10% latency improvement)
   - Trade-off: Added complexity

4. Caching:
   - Cache recently acquired locks in gateway memory
   - TTL: 10 seconds
   - Hit rate: ~20% (if same client re-acquires)

5. Rate limiting per client:
   - Token bucket: 100 lock ops per second per client
   - Prevents client from overwhelming service
```

#### Raft Cluster (3-5 nodes)
```
Challenge: Replicate 100K operations/sec to followers

Scaling strategy:
1. Single leader model:
   - One leader, 2-4 followers
   - Leader handles all writes (serializes requests)
   - Followers apply committed entries (async)

2. Log replication:
   - Append entries RPC: 100K/sec baseline
   - With 3 followers: ~300K messages/sec (100K × 3)
   - Network overhead: ~50 MB/sec (compressed)

3. Batch log entries:
   - Don't send 1 entry per RPC
   - Batch 100 entries per RPC (1ms batching)
   - Reduces messages by 100x: 300K → 3K RPCs/sec
   - Increases latency: 1ms (acceptable trade-off)

4. Asynchronous replication:
   - Leader: ACK client immediately (quorum = 2 of 3)
   - Don't wait for all followers
   - Followers apply async (staleness: <10ms)

5. Per-node capacity:
   - Leader: 100K writes/sec (in-memory + WAL writes)
   - Followers: 100K reads/sec + apply entries
   - Each node: 1 CPU core dedicated to lock service
```

#### Lock State (In-Memory)
```
Challenge: Store 100K locks in memory (150 MB)

Data structure:
  HashMap<lock_id, Lock>
  - Lookup: O(1) average
  - Insert: O(1) average
  - Delete: O(1) average

Per-lock queue:
  Vec<WaitingClient>
  - Append: O(1)
  - Dequeue: O(1)
  - Total: 100K locks × 1KB = 100 MB

Watchers (subscriptions):
  HashMap<lock_id, Vec<client_id>>
  - Broadcast on release: O(watchers) per lock
  - Avg watchers: 5
  - Total broadcast messages per release: 5
  - Network: 5 × 100 bytes = 500 bytes per release

Memory optimization:
- Use compact representation (int32 for IDs instead of strings)
- Intern lock_id strings (avoid duplicates)
- Use slab allocator (reduces fragmentation)
- Total effective: 50 MB in-memory (compressed)
```

### Performance Optimizations

```
1. Single-round trip locking:
   - If lock free: Return immediately (avoid extra round trip)
   - Reduce common-case latency to <5ms

2. Pipelining:
   - Client: Send multiple lock requests in batch
   - Leader: Process in parallel (different locks)
   - Response: Batch reply to client

3. Batching in Raft:
   - Batch log entries: 100 entries per RPC
   - Reduce RPCs by 100x
   - Add 1ms latency (acceptable)

4. Async WAL writes:
   - Write to WAL buffer (in-memory)
   - Periodic sync to disk (10ms batches)
   - Risk: Crash between writes (tolerated)
   - Benefit: 10x faster writes

5. Read replicas:
   - Allow followers to serve lock status queries
   - Reduce leader load (eventually consistent)
   - Latency: 10-100ms (replication lag)

6. Watch optimization:
   - Instead of polling: Use WebSocket subscriptions
   - Broadcast on change (push model)
   - Reduces network overhead by 10x
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Recovery

| Failure Type | Detection | Impact | Recovery |
|---|---|---|---|
| **Leader crash** | Followers timeout (300ms) | Locks in limbo (clients get no response) | New election, new leader elected |
| **Follower crash** | Leader heartbeat timeout | Degraded replication (2 of 3 fail: majority lost) | Follower rejoins, re-syncs log |
| **Network partition** | Minority can't reach majority | Minority partition: no lock progress | Partition heals, minority catches up |
| **Disk corruption** | Checksum failure on log read | Node can't recover state | Restore from backup, re-join cluster |
| **Client crash** | Lock expiration timeout (60s) | Lock held by ghost (resources blocked) | Timeout expires, lock released automatically |
| **Double lock grant** | Token mismatch on release | Two clients think they own lock | Fencing token prevents damage on resource write |
| **WAL loss** | Crash before fsync | Committed entries lost (durability violation) | Async WAL replication mitigates (rare) |
| **Quorum failure** | Can't reach majority | Cluster can't commit new entries | Add new node, rebuild quorum (1-10 min) |

### Data Durability & Availability

```
Durability model:

Write durability:
1. Client sends lock request
2. Leader appends to in-memory log
3. Leader sends AppendEntries to followers
4. Followers append to their logs (in-memory)
5. Followers fsync to disk
6. Followers ACK to leader
7. Leader receives majority ACKs (2 of 3)
8. Leader applies to state machine
9. Leader ACKs client
10. Leader fsync to disk (delayed)

RPO (Recovery Point Objective):
- Committed entry: In log on majority (durable)
- Uncommitted entry: In leader's memory only (can be lost on crash)
- Trade-off: RPO < 1ms (quorum replication)

RTO (Recovery Time Objective):
- Node restart: 10-30 seconds (load state from disk)
- New election: 300-600ms (election timeout)
- Replication lag: <100ms (fast enough)

Availability:
- 3-node cluster: Survives 1 node failure
  - Leader down: Elect new from 2 followers
  - Follower down: 2 nodes still quorum (2 of 3)
- 5-node cluster: Survives 2 node failures
  - Leader + follower down: 3 followers still quorum
  - Availability: 99.9% (4.4 hours/year)

Consistency guarantees:
- Linearizability: Every operation has single ordering
- No stale reads: Followers must check leader (or use lease)
- No lost updates: Quorum replication ensures durability
```

### Split-Brain Prevention

```
Scenario: Leader partitioned from 2 followers

Minority (Leader alone):
- Can't reach followers
- Heartbeat timeout expires
- Followers elect new leader from 2 nodes
- Old leader steps down (no longer has quorum)

Majority (2 followers):
- Don't hear from leader
- Timeout occurs (300-600ms)
- One follower becomes candidate
- Requests votes from other follower
- Gets 2 votes (self + other)
- Becomes new leader (term increments)

When partition heals:
- Old leader (minority) learns about new leader's term
- Steps down (lower term than majority)
- Old leader: Raft ensures logs are identical
  - New leader might have entries old leader doesn't
  - Old leader applies missing entries (via catch-up)
  - Consistency maintained

Safety invariant (no lock duplicates):
- Only one leader can commit ACQUIRE(lock_id=X) per term
- If old leader committed in term=5, new leader is term=6
- New leader replicates all term=5 entries before proposing new ones
- Therefore: No conflicting ACQUIREs possible

Fencing token prevents resource corruption:
- Even if two clients briefly think they own lock
- Fencing token prevents both from writing to resource
- Higher token always wins
```

---

## 9. Monitoring & Observability

### Key Metrics Table

| Metric | Type | Alert Threshold | Tool |
|--------|------|---|---|
| **Lock Acquisition Latency (p99)** | Histogram | >100ms | Prometheus |
| **Lock Acquisition Latency (p50)** | Histogram | >20ms | Prometheus |
| **Queue Depth (max)** | Gauge | >10000 | Prometheus |
| **Raft Leader Changes** | Counter | >10/hour | Prometheus |
| **Raft Replication Lag (p99)** | Histogram | >100ms | Prometheus |
| **Lock Expiration Rate** | Counter | >100/sec | Prometheus |
| **Client Timeout Rate** | Counter | >1%/sec | Prometheus |
| **Fencing Token Violations** | Counter | >0 | Prometheus |
| **Cluster Quorum Health** | Gauge | <2 nodes alive | Prometheus |
| **WAL Write Latency (p99)** | Histogram | >50ms | Prometheus |
| **Snapshot Generation Time** | Histogram | >10s | Prometheus |
| **Lock Deadlock Detection** | Counter | >0 | Prometheus |
| **Watch Subscription Count** | Gauge | >100000 | Prometheus |
| **API Gateway Error Rate** | Counter | >0.1% | Prometheus |

### Logging & Tracing

```
Structured logs (JSON):

{
  "timestamp": "2026-03-17T09:30:00.123456Z",
  "service": "locking-service",
  "node_id": "node-1",
  "level": "INFO",
  "event": "lock_acquired",
  "lock_id": "resource-123",
  "client_id": "app-xyz",
  "fencing_token": 42,
  "latency_ms": 8,
  "trace_id": "abc-123-def"
}

Log levels:
- DEBUG: Lock state transitions (verbose, disabled in prod)
- INFO: Acquisitions, releases, elections
- WARN: Timeouts, queue depth, replication lag
- ERROR: Node failures, quorum loss, corruption
- CRITICAL: Cluster unavailable, data loss

Log retention:
- Hot: Last 7 days (ElasticSearch)
- Warm: Last 90 days (Elasticsearch)
- Cold: Archived (2 years, regulatory)

Distributed tracing:

Trace format:
- Trace ID: Unique per client request
- Span ID: Per service (Gateway, Leader, Follower)
- Parent span: Correlate dependencies

Critical paths:
1. Lock acquisition: Client → Gateway → Leader → State machine
2. Lock release: Similar
3. Election: Followers → Candidates → New leader

Sampling:
- Normal: 1% of requests
- Slow: 50% of requests with latency > p95
- Errors: 100% of failed operations
- Tool: Jaeger + local storage
```

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Option A | Option B (Chosen) | Option C |
|----------|----------|---|---|
| **Consensus Algorithm** | Paxos | Raft ← | Zookeeper (ZAB) |
| **Replication Strategy** | Eventual (fast) | Strong (Raft quorum) ← | Eventual (gossip) |
| **FIFO Queue** | Priority queue | FIFO + timeout ← | No queue (polling) |
| **Fencing** | No fencing (risky) | Fencing tokens ← | Chubby cell (heavy) |
| **Leader Failure** | Manual failover | Auto-election (Raft) ← | Chubby (manual) |
| **Clock dependence** | NTP sync | Wall-clock (timestamp) ← | Lamport clocks (simpler) |
| **Scalability** | Single leader | Raft (3-5 nodes) ← | Multi-leader (complex) |
| **Consistency model** | Eventual | Linearizable (Raft) ← | Strong (slower) |

**Key Trade-off Rationales**:

1. **Raft vs Paxos**:
   - Raft chosen for simplicity + understandability
   - Paxos more complex to implement correctly
   - Raft consensus easier to debug + maintain

2. **FIFO Queue vs Priority Queue**:
   - FIFO chosen for fairness (prevent starvation)
   - Priority queue might starve low-priority clients
   - FIFO: predictable, fair, simple

3. **Fencing Tokens**:
   - Fencing critical for safety (prevent zombie writes)
   - Without fencing: Distributed system still unsafe
   - Minimal overhead (<1µs per check)

4. **Auto-election vs Manual**:
   - Auto-election (Raft): Fast recovery, high availability
   - Manual failover: Operators must intervene (slow)
   - Auto chosen for 99.99% uptime SLA

---

## 11. Summary

Distributed locking services require strong consistency (linearizability) via consensus algorithms like Raft, enabling lock acquisition with <100ms latency across thousands of nodes. Fencing tokens prevent zombies (crashed clients) from corrupting shared resources, while FIFO queues ensure fairness and prevent starvation.

The architecture uses a 3-5 node Raft cluster with a single leader handling all writes (serializes lock operations) and followers applying committed entries asynchronously. Write-ahead logs (WAL) provide durability; lock expiration (via background sweep jobs) handles client crashes automatically, and election timeouts (300-600ms) enable fast recovery from leader failures.

Key optimizations include batching log entries (100 per RPC, reducing replication overhead), asynchronous WAL writes, and WebSocket subscriptions (vs polling). The design handles 100K operations/sec while maintaining <100ms p99 latency and 99.99% availability, suitable for critical services like Kubernetes etcd, Consul (HashiCorp), and ZooKeeper deployments.

---

## 12. References

- **Designing Data-Intensive Applications** - Kleppmann, Chapter 8-9 (Consensus): https://dataintensive.net/
- **Raft Consensus Algorithm**: https://raft.github.io/
- **etcd Documentation (Raft-based)**: https://etcd.io/docs/
- **Consul Architecture (HashiCorp)**: https://www.consul.io/docs/internals/architecture
- **Google Chubby Lock Service**: https://research.google/pubs/chubby-lock-service-distributed-systems/
- **Apache ZooKeeper (ZAB)**: https://zookeeper.apache.org/
- **In Search of an Understandable Consensus Algorithm** (Raft paper): https://raft.github.io/raft.pdf
- **Fencing Tokens in Distributed Systems** (Google: The Chubby lock service): https://research.google/pubs/the-chubby-lock-service-for-loosely-coupled-distributed-systems/
