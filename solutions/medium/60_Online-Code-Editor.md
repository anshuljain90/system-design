# System Design: Online Code Editor (LeetCode / Repl.it)

## 1. Requirements Clarification

### Functional Requirements (FRs)
- Write and execute code in multiple languages (Python, Java, C++, JavaScript, etc.)
- Real-time code editor with syntax highlighting and auto-complete
- Code execution with input/output capture and error handling
- Collaborative editing (multiple users editing same file)
- Save and version control (snapshots, rollback)
- Problem statement and test cases (LeetCode-style)
- Judge system to evaluate code against test cases
- Contest/submission tracking with leaderboards

### Non-Functional Requirements (NFRs)
- **Availability**: 99.9% uptime
- **Latency**: <100ms p99 for code execution start, <2s p99 for full execution
- **Scale**: 1M concurrent users, 100k concurrent edits, 50k code submissions/sec
- **Security**: Sandbox isolation, no system access, resource limits
- **Cost**: Optimize compute resource allocation (expensive)
- **Consistency**: Strong consistency for code state (no lost edits)

### Out of Scope
- Advanced IDE features (debugging, profiling)
- Full web dev environments (databases, servers)
- ML training in browser
- Mobile client implementation

---

## 2. Back-of-the-Envelope Estimation

### Traffic Estimates
- **Concurrent Users**: 1M
- **Concurrent Editors**: 100k
- **Active Coding Sessions**: 500k
- **Code Executions/sec**: 500 (50k/day submissions ÷ 86,400s, plus practice runs)
- **Collaborative Edit Events/sec**: 10k (100k editors × 100ms per keystroke)
- **Problem Views/sec**: 1k
- **Leaderboard Fetches/sec**: 500

### Storage Estimation
- **Code Submissions**: 50k/day × 365 days × 2 years × 5KB = 180 GB
- **Code Snapshots**: 1M users × 50 snapshots × 5KB = 250 GB
- **Problem Metadata**: 10k problems × 100KB = 1 GB
- **Test Cases**: 10k problems × 100 test cases × 10KB = 10 TB
- **Execution Logs**: 50k/day × 2 years × 10KB = 365 TB (archive)
- **Collaborative Diffs**: 100k editors × 100 edits/day × 200 bytes = 2 TB/year

### Bandwidth Estimation
- **Editor Updates (OT/CRDT)**: 10k RPS × 1 KB = 10 Mbps
- **Code Submission**: 500 RPS × 50 KB = 25 Mbps
- **Execution Results**: 500 RPS × 100 KB = 50 Mbps
- **WebSocket Live Updates**: 100k users × 10 KB/min = 16 Mbps
- **Total**: ~100 Mbps (not a bottleneck)

### Compute Requirements
- **Execution Sandboxes**: 500 concurrent executions
  - Each: 512MB RAM, 1 vCPU, 2s timeout
  - Total: 500 × 512MB = 250 GB RAM
  - Cost: ~$10k/month (AWS Lambda or dedicated VMs)

### Cache Requirements
- **Problem Cache**: 10k problems × 100KB = 1 GB
- **User Code Cache**: 100k active editors × 50KB = 5 GB
- **Execution Result Cache**: 100k × 1KB = 100 MB
- **Leaderboard Cache**: 1M users × 100 bytes = 100 MB

---

## 3. API Design

### Editor API

```
# Get Problem Statement
GET /api/v1/problems/{problem_id}

Response:
{
  "problem_id": "lc_1",
  "title": "Two Sum",
  "description": "Given an array of integers nums and an integer target...",
  "difficulty": "easy",
  "examples": [
    {
      "input": "nums = [2,7,11,15], target = 9",
      "output": "[0,1]",
      "explanation": "nums[0] + nums[1] == 9, return [0,1]"
    }
  ],
  "constraints": "1 <= nums.length <= 10^4",
  "topics": ["array", "hash-table"]
}

# Get User's Code (Latest)
GET /api/v1/users/{user_id}/problems/{problem_id}/code

Response:
{
  "code_id": "code_123",
  "language": "python3",
  "code": "def twoSum(nums, target):\n  ...",
  "last_saved_at": 1710704400000,
  "status": "submitted" | "accepted" | "in_progress"
}

# Save Code (Autosave + Manual)
POST /api/v1/users/{user_id}/problems/{problem_id}/code
Content-Type: application/json

Request:
{
  "language": "python3",
  "code": "def twoSum(nums, target):\n    hashmap = {}\n    for num in nums:\n        ...",
  "auto_save": true
}

Response:
{
  "code_id": "code_123",
  "saved_at": 1710704400000,
  "version": 42
}

# Execute Code
POST /api/v1/code/execute

Request:
{
  "language": "python3",
  "code": "print('hello')",
  "stdin": "" or "input from stdin"
}

Response:
{
  "execution_id": "exec_abc123",
  "status": "completed" | "error" | "timeout",
  "stdout": "hello\n",
  "stderr": "",
  "exit_code": 0,
  "execution_time_ms": 45,
  "memory_used_mb": 25
}

# Submit Code (Judge)
POST /api/v1/submissions

Request:
{
  "problem_id": "lc_1",
  "language": "python3",
  "code": "...",
  "user_id": "user_123"
}

Response:
{
  "submission_id": "sub_xyz",
  "status": "pending" | "accepted" | "wrong_answer" | "runtime_error",
  "test_passed": 47,
  "test_total": 50,
  "runtime_ms": 250,
  "memory_mb": 45
}

# Get Submission Status (Polling)
GET /api/v1/submissions/{submission_id}

Response:
{
  "submission_id": "sub_xyz",
  "status": "accepted",
  "test_details": [
    {
      "test_id": "test_1",
      "status": "passed",
      "runtime_ms": 12
    }
  ]
}
```

### Collaborative Editing API

```
# WebSocket: Real-time Code Updates
WS /api/v1/collab/{session_id}

Client Message (Edit):
{
  "type": "edit",
  "op": {
    "position": 125,
    "delete": 5,
    "insert": "new_code"
  },
  "version": 42,
  "user_id": "user_123"
}

Server Broadcast:
{
  "type": "edit",
  "from_user": "user_456",
  "op": {...},
  "version": 43,
  "timestamp": 1710704400000
}

Presence Update:
{
  "type": "presence",
  "users": [
    {
      "user_id": "user_123",
      "cursor_position": 125,
      "color": "#FF5733"
    }
  ]
}
```

---

## 4. Data Model / Schema Design

### Technology Choices
- **Code Versions**: PostgreSQL (with row versioning)
- **Problem Metadata**: PostgreSQL or MongoDB
- **User Sessions**: Redis (transient)
- **Execution Queue**: Redis or RabbitMQ
- **Collaborative Edits**: Redis Stream (operational transform)
- **Execution Sandbox**: Containerized (Docker)

### Core Schema

#### Problems Table (PostgreSQL)
```sql
CREATE TABLE problems (
  problem_id BIGINT PRIMARY KEY,
  title VARCHAR(255) UNIQUE NOT NULL,
  description TEXT NOT NULL,
  difficulty VARCHAR(50), -- easy, medium, hard
  topics TEXT[],
  constraints TEXT,
  examples JSONB, -- array of {input, output, explanation}
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  view_count INT DEFAULT 0,
  submission_count INT DEFAULT 0,
  accept_count INT DEFAULT 0,
  INDEX idx_difficulty (difficulty),
  INDEX idx_created_at (created_at)
);
```

#### Test Cases Table (PostgreSQL)
```sql
CREATE TABLE test_cases (
  test_case_id BIGINT PRIMARY KEY,
  problem_id BIGINT NOT NULL,
  input TEXT NOT NULL,
  expected_output TEXT NOT NULL,
  is_sample BOOLEAN DEFAULT false, -- visible vs hidden
  difficulty_weight INT DEFAULT 1,
  created_at TIMESTAMP,
  FOREIGN KEY (problem_id) REFERENCES problems(problem_id),
  INDEX idx_problem_sample (problem_id, is_sample)
);
```

#### Code Versions Table (PostgreSQL)
```sql
CREATE TABLE code_versions (
  version_id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL,
  problem_id BIGINT NOT NULL,
  language VARCHAR(50),
  code TEXT NOT NULL,
  auto_save BOOLEAN DEFAULT false,
  created_at TIMESTAMP,
  parent_version_id BIGINT, -- for branching
  FOREIGN KEY (user_id) REFERENCES users(user_id),
  FOREIGN KEY (problem_id) REFERENCES problems(problem_id),
  INDEX idx_user_problem (user_id, problem_id),
  INDEX idx_created_at (created_at)
);
```

#### Submissions Table (PostgreSQL)
```sql
CREATE TABLE submissions (
  submission_id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL,
  problem_id BIGINT NOT NULL,
  language VARCHAR(50),
  code TEXT NOT NULL,
  status VARCHAR(50), -- accepted, wrong_answer, runtime_error
  test_passed INT,
  test_total INT,
  runtime_ms INT,
  memory_mb INT,
  created_at TIMESTAMP,
  judged_at TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(user_id),
  FOREIGN KEY (problem_id) REFERENCES problems(problem_id),
  INDEX idx_user_problem_date (user_id, problem_id, created_at),
  INDEX idx_status (status)
);
```

#### Collaborative Session (Redis)
```
# Redis Key: session:{session_id}
Hash: { "code", "version", "language", "created_by" }

# Redis Stream: session:{session_id}:operations
Entry: { op_id, user_id, operation, version, timestamp }
- operation: { position, delete, insert }
```

---

## 5. High-Level Design

### Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│              USERS (1M concurrent)                               │
│  Browsers, Mobile, IDE plugins                                   │
└──────────────────┬───────────────────────────────────────────────┘
                   │
        ┌──────────▼─────────────┐
        │ API Gateway / LB        │
        │ - WebSocket upgrade     │
        │ - Load balancing        │
        └──────────┬──────────────┘
                   │
        ┌──────────┴────────────────────────────┐
        │                                       │
        ▼                                       ▼
    ┌──────────────┐                   ┌───────────────┐
    │Editor Service│                   │Execution Svc  │
    │(WebSocket)   │                   │(Queue mgmt)   │
    │100 instances │                   │50 instances   │
    └────┬─────────┘                   └───────┬───────┘
         │                                     │
    ┌────┴─────────────────┐          ┌───────▼────────────┐
    │Redis Cluster (Collab)│          │Redis Queue (FIFO)  │
    │- Sessions            │          │- Execution requests│
    │- Operations streams  │          │- Priority queues   │
    │- Cursor positions    │          │50k pending jobs    │
    └────┬─────────────────┘          └───────┬────────────┘
         │                                     │
    ┌────▼────────────────────┐       ┌───────▼──────────────────┐
    │PostgreSQL Cluster       │       │Execution Sandbox Pool    │
    │- Problems              │        │- Docker containers      │
    │- Code versions         │        │- 500 concurrent runners │
    │- Submissions           │        │- 512MB RAM per container│
    │- Multi-AZ replicas     │        │- 2s timeout per job     │
    └────────────────────────┘        └───────┬──────────────────┘
                                              │
                                       ┌──────▼──────────┐
                                       │Judge Results    │
                                       │(S3 + PostgreSQL)│
                                       └─────────────────┘

┌──────────────────────────────────────────────────────────┐
│          OPERATIONAL TRANSFORM / CRDT                    │
│  - Conflict-free replicated data type                    │
│  - Operational transform for edits                       │
│  - Vector clocks for causality                           │
│  - Broadcast via WebSocket                              │
└──────────────────────────────────────────────────────────┘
```

### Component Table

| Component | Purpose | Tech | Scale |
|-----------|---------|------|-------|
| **Editor Service** | Live editing, cursor sync | Node.js + Socket.io (100) | 100k concurrent |
| **Execution Service** | Job orchestration, queue mgmt | Python + Celery (50) | 500 concurrent |
| **Sandbox Pool** | Execute user code safely | Docker containers (500) | 500 concurrent |
| **Collaboration Layer** | OT/CRDT, conflict resolution | Redis streams | 100k edits/sec |
| **Problem Storage** | Problems and metadata | PostgreSQL | 10k problems |
| **Code Versions** | User code history | PostgreSQL + S3 | 100M versions |
| **Judge System** | Test execution and grading | Distributed (100 nodes) | 500 submissions/sec |
| **Results Cache** | Execution results | Redis + S3 | 100k results |

### Core Workflow

#### Mermaid Sequence Diagram

```mermaid
sequenceDiagram
    actor User1 as User 1 (Browser)
    actor User2 as User 2 (Browser)
    participant Editor as Editor Service
    participant Redis as Redis (Collab)
    participant PG as PostgreSQL
    participant Exec as Execution Service
    participant Sandbox as Sandbox
    participant Judge as Judge

    User1->>Editor: WS /collab/session_123
    User2->>Editor: WS /collab/session_123
    Editor->>Redis: Get session state
    Editor-->>User1: Load code (version 50)
    Editor-->>User2: Load code (version 50)

    User1->>Editor: Edit at pos=100 (insert "x")
    Editor->>Redis: Add operation to stream (op_51)
    Editor->>Redis: XREAD for new ops
    Redis-->>Editor: [op_51]
    Editor->>User1: ACK op_51
    Editor->>User2: Broadcast op_51 (transform for User2's cursor)
    User2->>User2: Apply transformed operation

    User1->>Editor: POST /run (manual execution)
    Editor->>PG: Save auto-backup
    Editor->>Exec: Queue execution job
    Exec->>Sandbox: Create container, run code
    Sandbox->>Sandbox: Execute user code (timeout: 2s)
    Sandbox-->>Exec: stdout, stderr, exit code
    Exec-->>Editor: Return results (100ms)
    Editor-->>User1: Display output

    User1->>Editor: POST /submit (judge)
    Editor->>Judge: Enqueue submission
    Judge->>PG: Get test cases
    Judge->>Sandbox: Run test 1
    Judge->>Sandbox: Run test 2 (parallel)
    Judge->>Sandbox: Run test N
    Judge->>PG: INSERT submission result
    Judge-->>Editor: Poll or WebSocket notification
    Editor-->>User1: Result: Accepted (47/50 tests)
```

#### Step-by-Step Workflow

1. **Editor Initialization**
   - User opens problem
   - Fetch problem statement from PostgreSQL
   - Load user's latest code (or template)
   - Initialize WebSocket connection for collaboration
   - Load other users' cursors from Redis

2. **Live Editing (Collaboration)**
   - User types character
   - Local UI updates immediately (optimistic)
   - Send operation to server (position, insert/delete)
   - Server applies operation to Redis stream
   - Broadcast to all clients in session
   - Other clients use Operational Transform to apply edit
   - Merge cursor positions

3. **Manual Execution (Run Code)**
   - User clicks "Run" button
   - Current code sent to Execution Service
   - Job enqueued to Redis with 1s timeout
   - Sandbox container started
   - Code executed with provided stdin
   - Output captured and returned (<100ms)
   - Display in output panel

4. **Code Submission (Judge)**
   - User clicks "Submit" button
   - Code saved to PostgreSQL submissions table
   - Job enqueued to Judge queue
   - Judge fetches all test cases (visible + hidden)
   - Runs code against each test case in parallel
   - Compares output with expected output
   - Collects results: pass count, time, memory
   - Updates submission status
   - Notifies user

5. **Sandbox Execution**
   - Container pulled from registry
   - Code written to /tmp/code.py
   - Process forked with resource limits
   - stdout/stderr redirected to pipe
   - Kill process if timeout exceeded
   - Return output

---

## 6. Deep Dive: Critical Components

### Component 1: Operational Transform for Collaboration

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Algorithm** | OT vs CRDT | CRDT (Yjs library, simpler for web) |
| **Conflict Resolution** | Last-write-wins vs Transform | Transform (preserve causality) |
| **Broadcast Model** | Central vs P2P | Central server (simpler, consistent) |
| **Vector Clock Size** | Per-char vs Per-op | Per-op (simpler, accept O(n) growth) |
| **Undo/Redo** | Client-side vs Server-side | Client-side (faster, no round-trip) |

**CRDT Implementation (Yjs):**
```javascript
import * as Y from 'yjs';

// Shared document
const ydoc = new Y.Doc();
const ytext = ydoc.getText('shared-text');

// Bind to editor
const binding = new MonacoBinding(ytext, editor.getModel(),
  new Set([editor]), new Set([provider]));

// Provider handles WebSocket sync
const provider = new WebsocketProvider(
  'ws://localhost:1234', 'problem-123', ydoc
);

// Update from any client automatically synced
ytext.observe(event => {
  // Someone changed the text
  console.log('Changes:', event.changes);
});
```

### Component 2: Sandbox Execution (Security)

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Isolation** | Container vs VM vs Process | Container (Docker, balance speed/safety) |
| **Resource Limits** | Memory vs CPU vs Disk | 512MB mem, 1 vCPU, 1GB disk |
| **Timeout** | Hard vs Soft | Hard (kill process at 2s, no mercy) |
| **Network** | Allowed vs Blocked | Blocked (no internet access) |
| **File System** | RW vs RO | RO base, RW /tmp only |
| **Cold Start** | Warm pool vs On-demand | Warm pool (pre-created containers) |

**Sandbox Configuration:**
```dockerfile
FROM python:3.10-slim

# Minimal system
RUN apt-get update && apt-get install -y --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*

# Non-root user
RUN useradd -m coder

# Volume mounts
VOLUME ["/tmp"]

# Resource limits (enforced by Docker daemon)
# --memory=512m --cpus=1 --pids-limit=10

USER coder
WORKDIR /tmp

ENTRYPOINT ["/usr/local/bin/python"]
```

**Execution Wrapper:**
```python
import subprocess
import signal
import os

def execute_code(code, stdin, timeout=2.0):
    # Write code to temp file
    with open('/tmp/code.py', 'w') as f:
        f.write(code)

    try:
        result = subprocess.run(
            ['python', '/tmp/code.py'],
            input=stdin,
            capture_output=True,
            timeout=timeout,
            text=True,
            cwd='/tmp'
        )
        return {
            'stdout': result.stdout[:10000],  # Limit output
            'stderr': result.stderr[:10000],
            'exit_code': result.returncode
        }
    except subprocess.TimeoutExpired:
        return {
            'stdout': '',
            'stderr': 'Time Limit Exceeded (2s)',
            'exit_code': -1
        }
    finally:
        os.remove('/tmp/code.py')
```

### Component 3: Judge System (Test Execution)

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Parallelism** | Sequential vs Parallel | Parallel (all tests at once, 500ms) |
| **Test Ordering** | Sample first vs Random | Sample first, then hidden tests |
| **Early Exit** | Stop on first failure vs All tests | All tests (full feedback) |
| **Memory Tracking** | Peak vs Average | Peak memory (more useful) |
| **Output Comparison** | Exact vs Fuzzy | Exact (except floating point ±1e-6) |

**Judge Implementation:**
```python
def judge_submission(submission_id, code, problem_id):
    # Fetch all test cases
    test_cases = db.query(f"SELECT * FROM test_cases WHERE problem_id={problem_id}")

    results = []
    passed = 0

    # Execute all tests in parallel
    with ThreadPoolExecutor(max_workers=50) as executor:
        futures = []

        for test in test_cases:
            future = executor.submit(run_test, code, test)
            futures.append((test.test_id, future))

        for test_id, future in futures:
            result = future.result()
            results.append(result)

            if result['status'] == 'passed':
                passed += 1

    # Update submission record
    db.update(f"""
        UPDATE submissions
        SET status = {'accepted' if passed == len(test_cases) else 'wrong_answer'},
            test_passed = {passed},
            test_total = {len(test_cases)},
            judged_at = NOW()
        WHERE submission_id = {submission_id}
    """)

    return {'status': 'accepted' if passed == len(test_cases) else 'wrong_answer',
            'passed': passed, 'total': len(test_cases)}
```

---

## 7. Scalability & Performance

### Scaling Per Layer

#### Editor Service (100 instances)
- **Concurrent users per instance**: 10k
- **Total capacity**: 100 × 10k = 1M concurrent
- **Memory per instance**: 32GB (cursor tracking, session state)
- **WebSocket connections**: Persistent, keep-alive every 30s

#### Execution Queue (Redis)
- **Queue capacity**: 50k pending (in-memory)
- **Throughput**: 500 submissions/sec drain rate
- **Average wait time**: 100 sec (overprovisioned for peak)

#### Sandbox Pool (Docker)
- **Containers**: 500 (warm pool)
- **Per-container**: 512MB RAM, 1 vCPU, 2s timeout
- **Total resources**: 250GB RAM, 500 vCPU
- **Cost**: ~$15k/month (AWS EC2 spot instances)

#### PostgreSQL (6 nodes)
- **Storage**: 500GB (code versions), 10TB (test cases)
- **Reads**: 10k RPS (problem fetches, past submissions)
- **Writes**: 1k RPS (submissions, auto-saves)

### Optimization Strategies

**Warm Pool for Containers:**
```
Instead of:
- Create container on demand (5s cold start)
- Pull image (1s)
- Start process (0.5s)
- Total: 6.5s per execution

Better:
- Pre-create 500 containers
- Keep running, ready to accept code
- Write code, run, reset
- Total: 100ms per execution

Trade-off: 500 containers × 512MB = 250GB RAM (expensive but acceptable)
```

**Code Caching:**
```
Cache user's latest code for 1 day in Redis:
- user:{user_id}:problem:{problem_id}:code
- TTL: 86,400 seconds
- Avoid PostgreSQL query on every load
- Hit rate: 80% (users work on same problem)
```

**Partial Judging:**
```
Instead of:
- Run all 100 test cases
- Latency: 200ms (if parallel)

Better (optional):
- Run sample tests first (5 tests, 50ms)
- Show results to user
- Run all tests in background
- Acceptable for learning, not for contests
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Mitigation

| Failure | Impact | Detection | Recovery |
|---------|--------|-----------|----------|
| **Editor Service Down** | Users can't edit | Health check <10s | Reconnect to new instance, replay ops |
| **Redis Goes Down** | Collaboration lost, sessions reset | Connection fail | Restart containers, refresh page |
| **Sandbox Crashes** | Execution fails | No response timeout | Restart container, retry |
| **PostgreSQL Replica Lag** | Stale code | Lag monitor >1s | Route to primary |
| **Judge Queue Fills** | Submissions delayed | Queue length >100k | Auto-scale sandbox pool |
| **Network Partition** | Split-brain for edits | Quorum voting | Minority partition read-only |
| **Disk Full** | Can't save code | Disk monitor >90% | Archive old versions to S3 |

### Data Durability

| Component | Durability | RPO | RTO |
|-----------|-----------|-----|-----|
| **Code (PostgreSQL)** | 99.99999% (sync replicas) | 0 | <5 min |
| **Collab Session (Redis)** | 95% (can lose edits <1s) | <1 sec | immediate |
| **Auto-saves** | 99.9% (async write) | <1 min | <1 min |
| **Execution Results** | 99.99% (stored in S3) | <1 sec | <1 min |

---

## 9. Monitoring & Observability

### Key Metrics Table

| Category | Metric | Threshold | Alert |
|----------|--------|-----------|-------|
| **Latency** | Edit apply latency | <50ms p99 | >100ms for 2min |
| | Execution start | <100ms p99 | >200ms for 2min |
| | Judge latency | <2s p99 | >5s for 1min |
| **Throughput** | Submissions/sec | 500 | >600 (queue overload) |
| | Concurrent edits | 100k | >120k (overload) |
| **Resource** | Sandbox utilization | <80% | >90% for 5min |
| | Redis queue depth | <10k | >50k for 5min |
| **Availability** | Editor uptime | 99.9% | Consecutive 1min down |
| | Sandbox pool health | 100% | Any container failed |

---

## 10. Trade-offs & Alternatives

| Decision | Chosen | Alternative | Rationale |
|----------|--------|-------------|-----------|
| **Collaboration** | CRDT (Yjs) | OT (Etherpad) | CRDT simpler for web, good performance |
| **Sandbox** | Docker | VM | Docker faster startup; VM more secure (acceptable risk) |
| **Queue System** | Redis | RabbitMQ | Redis faster; RabbitMQ more durable |
| **Judge Execution** | Parallel | Sequential | Parallel: faster (100ms per test × 50 tests = 500ms) |
| **Timeout** | Hard (kill) | Soft (graceful) | Hard: prevents DoS; Soft: cleaner (slower) |
| **Code Storage** | PostgreSQL + S3 | Just PostgreSQL | PG for fast access, S3 for cheap archive |
| **Language Support** | Via containers | JVM + Python | Containers more flexible (any language) |

---

## 11. Summary

This online code editor supports 1M concurrent users with <100ms edit latency using CRDT-based collaborative editing via Redis, <2s code execution via containerized sandboxes with 500 concurrent runners, and distributed judge system for submissions. The architecture isolates user code in Docker containers with strict resource limits (512MB, 1 vCPU, 2s timeout) for security, uses operational transform for real-time conflict resolution, and maintains 99.9% availability with automatic failover. Scalability is achieved through stateless editor services (100 instances), warm sandbox pools, and async queue processing (500 submissions/sec).

---

## 12. References

- "LeetCode System Design": https://leetcode.com/discuss/interview-question/system-design/
- "Yjs CRDT": https://github.com/yjs/yjs
- "Operational Transform": https://en.wikipedia.org/wiki/Operational_transformation
- "Docker Security": https://docs.docker.com/engine/security/
- "Code Execution Sandboxes": https://github.com/judge0/judge0
- "Real-time Collaboration": https://www.sqlite.org/draft/litestream.html
- "Resource Limits in Docker": https://docs.docker.com/config/containers/resource_constraints/
- Designing Data-Intensive Applications (Kleppmann): https://dataintensive.dev/
