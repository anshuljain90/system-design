# System Design: Unique ID Generator (Snowflake)

## 1. Requirements Clarification

### Functional Requirements
- Generate unique IDs globally across distributed system
- IDs must be sortable by timestamp (time-ordered)
- Support multiple ID sequences (users, orders, transactions, etc.)
- Configurable uniqueness scope (global, per-datacenter, per-shard)
- Batch ID generation capability
- Support ID parsing (extract timestamp, worker ID, sequence)

### Non-Functional Requirements
- **Latency**: < 1ms for ID generation
- **Throughput**: 100K+ IDs per second per server
- **Availability**: 99.99% (distributed, no SPOF)
- **Scalability**: Support 1000s of ID generator servers
- **Durability**: No duplicate IDs (ever)
- **Monotonicity**: IDs increase with time (mostly, with tolerance)
- **Backward Compatibility**: ID format stable over time
- **No external dependencies**: Minimal network calls

### Out of Scope
- ID recycling/reuse
- Block allocation with dynamic sizing
- Multi-region clock synchronization
- Real-time ID validation
- Historical tracking of ID generation

---

## 2. Back-of-the-Envelope Estimation

### Scale Assumptions
- **Peak RPS for ID Generation**: 10 million IDs per second globally
- **Concurrent servers**: 100 generator servers
- **Per-server capacity**: 100K IDs/second
- **ID lifetime**: 100 years
- **Time accuracy**: Millisecond precision (no nanoseconds)

### ID Space Calculation
```
Snowflake ID Structure: 64-bit Long

[Unused: 1 bit] [Timestamp: 41 bits] [Datacenter: 5 bits] [Worker: 5 bits] [Sequence: 12 bits]

Timestamp (41 bits):
- Milliseconds since custom epoch (Jan 1, 2015)
- Max value: 2^41 - 1 = 2,199,023,255,551 milliseconds
- Duration: 2,199,023,255,551 ms ÷ (1000 × 60 × 60 × 24 × 365.25)
- = 69.7 years (expires ~2085)

Datacenter ID (5 bits):
- Values: 0-31 (32 datacenters max)
- Allows per-datacenter sharding

Worker ID (5 bits):
- Values: 0-31 (32 workers per datacenter)
- 32 × 32 = 1024 total workers possible

Sequence (12 bits):
- Values: 0-4095 (4096 sequences per millisecond)
- Resets to 0 every millisecond
- Handles clock skew: timestamps can go backward within same ms

Total IDs generated per worker per second:
= 1000 ms/sec × 4096 sequences/ms = 4,096,000 IDs/sec per worker

For 100 workers globally:
= 100 × 4,096,000 = 409,600,000 IDs/sec maximum capacity
(Much higher than 10M RPS required)
```

### Storage for ID Sequences Table
```
Track next sequence per (timestamp_ms, datacenter_id, worker_id):

Entries needed:
= 100 workers × 60,000 ms/minute = 6 million entries/minute
= 360 million entries/hour
= 8.6 billion entries/day

Storage per entry: ~50 bytes (timestamp, worker_id, sequence)
Total: 8.6B × 50 bytes = 430 GB/day

Solution: In-memory sequence table (per worker)
Each worker maintains: current_timestamp, current_sequence
Size: 2 integers = 16 bytes per worker
Total: 16 bytes × 1000 workers = 16 KB (negligible)
```

### Throughput per Generator
```
Single-threaded generator:
- Read current timestamp: ~1 microsecond
- Check sequence overflow: ~0.1 microsecond
- Increment sequence: ~0.1 microsecond
- Return ID: ~0.5 microsecond
Total per ID: ~1.7 microseconds
Throughput: 1,000,000 / 1.7 = ~588K IDs/second

With batching (get 100 IDs at once):
- Amortized cost: 100 ID reads = 170 microseconds
- Batch cost: 10 microseconds (one timestamp read)
- Total: 180 microseconds for 100 IDs
- Per-ID: 1.8 microseconds (similar)

Actual throughput: System capacity ~100K IDs/sec per generator
(Depends on CPU, GC, network overhead)
```

---

## 3. API Design

### REST API Endpoints

#### Generate Single ID
```
POST /idgen/generate
Request:
{
  "namespace": "users",
  "count": 1
}

Response (200 OK):
{
  "id": "1234567890123456789",
  "timestamp_ms": 1710700800123,
  "datacenter_id": 5,
  "worker_id": 12,
  "sequence": 0,
  "generated_at": "2026-03-17T10:30:00.123Z"
}
```

#### Generate Batch IDs
```
POST /idgen/batch
Request:
{
  "namespace": "orders",
  "count": 1000
}

Response (200 OK):
{
  "ids": [
    "1234567890123456789",
    "1234567890123456790",
    "1234567890123456791",
    ...  // 1000 total
  ],
  "count": 1000,
  "start_id": "1234567890123456789",
  "end_id": "1234567890123457788",
  "timestamp_ms": 1710700800123,
  "generated_at": "2026-03-17T10:30:00.123Z"
}
```

#### Parse ID (Extract Components)
```
GET /idgen/parse/{id}
Response (200 OK):
{
  "id": "1234567890123456789",
  "timestamp_ms": 1710700800123,
  "timestamp_iso": "2026-03-17T10:30:00.123Z",
  "datacenter_id": 5,
  "worker_id": 12,
  "sequence": 0,
  "binary_representation": "0001000101000110001010101010101010101010101010101010101010101001"
}
```

#### Health Check
```
GET /idgen/health
Response (200 OK):
{
  "status": "healthy",
  "worker_id": 12,
  "datacenter_id": 5,
  "last_timestamp_ms": 1710700800123,
  "ids_generated_total": 42857392,
  "ids_per_second": 98500,
  "clock_skew_ms": 2,
  "uptime_seconds": 3600
}
```

#### Timestamp Drift Detection
```
GET /idgen/status
Response (200 OK):
{
  "current_timestamp_ms": 1710700800123,
  "last_generated_timestamp_ms": 1710700799987,  // 136ms ago
  "timestamp_drift_ms": 0,
  "clock_synchronized": true,
  "backup_worker_available": true
}
```

---

## 4. Data Model / Schema Design

### ID Format Definition

#### Snowflake ID Structure
```
Total: 64 bits (signed long in most languages)

Bit Layout:
┌──────┬──────────────────────┬─────────────┬────────────┬──────────────┐
│ Sign │   Timestamp (41)     │ Datacenter  │   Worker   │  Sequence    │
│  1   │      (41 bits)       │  (5 bits)   │ (5 bits)   │  (12 bits)   │
└──────┴──────────────────────┴─────────────┴────────────┴──────────────┘
  0    1                      41           46          51             63

Bit positions (0-indexed):
- Sign bit: position 63
- Timestamp: positions 22-62 (41 bits)
- Datacenter: positions 17-21 (5 bits)
- Worker: positions 12-16 (5 bits)
- Sequence: positions 0-11 (12 bits)

Encoding/Decoding:
ID = (timestamp << 22) | (datacenter << 17) | (worker << 12) | sequence

Extraction:
timestamp = (id >> 22) & 0x1FFFFFFFFFF
datacenter = (id >> 17) & 0x1F
worker = (id >> 12) & 0x1F
sequence = id & 0xFFF
```

#### Timestamp Epoch
```
Custom Epoch: January 1, 2015 00:00:00 UTC
Unix Timestamp: 1420070400000 ms

Conversion:
timestamp_in_snowflake = (current_unix_ms - 1420070400000)

Maximum timestamp value: 2^41 - 1 = 2,199,023,255,551 ms
Expiration date: 1420070400000 + 2,199,023,255,551
                = 3,619,093,655,551 ms
                = January 1, 2084 (in UTC)

Design decision: Use custom epoch to save year bits
Alternative: Use Unix epoch (would limit to 1970-2036)
```

### Configuration per Namespace

#### ID Generator Configuration Schema
```
{
  "namespace": "users",
  "id_type": "snowflake",
  "enabled": true,
  "configuration": {
    "epoch_ms": 1420070400000,
    "bit_allocation": {
      "timestamp_bits": 41,
      "datacenter_bits": 5,
      "worker_bits": 5,
      "sequence_bits": 12
    },
    "datacenter_id": 5,
    "worker_id_range": {
      "start": 0,
      "end": 31
    },
    "max_clock_backwards_ms": 5,
    "sequence_batch_size": 100,
    "monitoring": {
      "alert_on_duplicate_ids": true,
      "alert_on_clock_skew_exceeds_ms": 100,
      "track_metrics": true
    }
  },
  "cache": {
    "enable_local_cache": true,
    "cache_size": 10000,
    "cache_ttl_seconds": 1
  },
  "monitoring": {
    "track_per_worker": true,
    "track_per_sequence_overflow": true
  }
}
```

### Fallback ID Scheme (UUID)
```
When Snowflake generator unavailable:
- Fallback to UUID v4
- Benefits: No server coordination needed
- Drawbacks: Non-sortable, larger (128 bits)

UUID v4 structure:
- 128 bits total
- Random (not time-sorted)
- Collision probability: negligible

Use case: System recovery, temporary ID generation
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌──────────────────────────────────────────────────────────────────┐
│                     CLIENT APPLICATIONS                           │
│  (Web Servers, Mobile Apps, Batch Jobs, Microservices)          │
└────────────────────┬─────────────────────────────────────────────┘
                     │
       ┌─────────────┼─────────────┬─────────────┐
       │             │             │             │
   ┌───▼───┐     ┌───▼───┐    ┌───▼───┐    ┌───▼───┐
   │ LB    │     │ LB    │    │ LB    │    │ LB    │
   │ Pool1 │     │ Pool2 │    │ Pool3 │    │ Pool4 │
   └───┬───┘     └───┬───┘    └───┬───┘    └───┬───┘
       │             │            │            │
   ┌───▼──────┬──────▼──┬─────────▼──┬────────▼────┐
   │           │         │            │             │
┌──▼─┐  ┌──┬───▼──┐  ┌──▼──┐  ┌──┬──▼──┐  ┌──┬──┐ │
│DC1 │  │DC2    │  │DC3 │  │DC4    │  │DC5│  │ │
│(5) │  │(15)   │  │(25)│  │(10)   │  │(7)│  │ │
│    │  │       │  │    │  │       │  │   │  │ │
│ ┌─▼──┴─┐     │  │ ┌──┴──┴──┐   │  │ ┌─▼──┴─┐  │
│ │Workers│ ... │  │ │Workers │...│  │ │Workers│  │
│ │0-31   │     │  │ │0-31    │   │  │ │0-31   │  │
│ └───────┘     │  │ └────────┘   │  │ └───────┘  │
└─────────────┬─┘  └──────┬───────┘  └────┬───────┘
              │           │               │
              └───────────┼───────────────┘
                          │
                   ┌──────▼──────┐
                   │ Zookeeper / │
                   │ Consul for  │
                   │ Coordination│
                   └─────────────┘
                          │
            ┌─────────────┼─────────────┐
            │             │             │
       ┌────▼──┐      ┌───▼────┐   ┌───▼────┐
       │MySQL  │      │Backup  │   │Audit   │
       │(State)│      │(Redis) │   │(HDFS)  │
       └───────┘      └────────┘   └────────┘


Per-Datacenter Architecture:

┌─────────────────────────────────────────────┐
│        Datacenter 5 (32 Workers)            │
├─────────────────────────────────────────────┤
│                                             │
│  ┌──────────────────────────────────────┐  │
│  │    Zookeeper (3 nodes)               │  │
│  │  - Worker allocation                │  │
│  │  - Leader election                  │  │
│  │  - Config distribution              │  │
│  └────────────┬────────────────────────┘  │
│               │                             │
│      ┌────────┴────────┬────────────┐     │
│      │                 │            │     │
│  ┌───▼────┐  ┌────┬────▼──┐  ┌─────▼──┐ │
│  │Worker 0│  │Worker... │ │Worker31  │ │
│  │Generator│  │Generator │ │Generator │ │
│  │Process  │  │Process   │ │Process   │ │
│  │(PID)    │  │(PID)     │ │(PID)     │ │
│  │NTP      │  │NTP Clock │ │NTP Clock │ │
│  │Clock    │  │Sync      │ │Sync      │ │
│  └──┬──────┘  └────┬─────┘  └─────┬──┘ │
│     │              │              │     │
│  ┌──▼──────────────┴──────────────▼──┐ │
│  │  Network Load Balancer (LB)       │ │
│  │  - Hash routing by namespace      │ │
│  │  - Sticky sessions                │ │
│  │  - Health checks                  │ │
│  └─────────────────────────────────┬─┘ │
│                                    │    │
│  Monitoring:                       │    │
│  - Prometheus: metrics per worker  │    │
│  - Alert: clock skew > 100ms      │    │
│  - Alert: sequence overflow       │    │
│                                    │    │
└────────────────────────────────────┼────┘
                                     │
                            Client requests
```

### Component Table

| Component | Technology | Responsibility | Scaling |
|-----------|-----------|-----------------|---------|
| **Load Balancer** | NGINX/HAProxy | Route by namespace, sticky sessions | Multiple LBs per DC |
| **Generator Worker** | Custom service (Go/Java) | Generate IDs, maintain sequence | 32 per DC (max) |
| **NTP Daemon** | NTP v4 | Clock synchronization | One per host |
| **Zookeeper** | Apache Zookeeper | Coordination, leader election | 3-5 nodes per DC |
| **Backup Generator** | Standby process | Failover, take over if primary fails | 1 per primary |
| **MySQL** | State persistence | Store max allocated ID blocks | Regional DB |
| **Redis** | Distributed cache | Hot-standby generator info | Per DC |
| **Prometheus** | Monitoring | Collect metrics, alerts | Central |
| **Audit Log** | HDFS/S3 | Log all ID generations | Immutable archive |

### Core Workflow

#### ID Generation Request (Happy Path)
```mermaid
sequenceDiagram
    participant App as Application
    participant LB as Load Balancer
    participant Worker as Generator Worker
    participant Clock as System Clock
    participant Seq as Sequence Manager

    App->>LB: POST /idgen/batch {namespace: "orders", count: 100}
    LB->>LB: Hash namespace -> route to Worker
    LB->>Worker: Generate 100 IDs

    Worker->>Clock: Get current time (NTP-synchronized)
    Clock->>Worker: 1710700800123 ms
    Worker->>Seq: Get current sequence

    alt Same millisecond as last ID
        Seq->>Seq: Increment sequence (0 → 1)
        Seq->>Worker: Return 1
    else New millisecond
        Seq->>Seq: Reset sequence to 0
        Seq->>Worker: Return 0
    end

    Worker->>Worker: Encode ID = (time << 22) | (dc << 17) | (worker << 12) | seq
    loop For 100 IDs
        Worker->>Worker: Increment sequence (0 → 99)
        Worker->>Worker: Generate 100 IDs
    end

    Worker->>LB: [ID1, ID2, ..., ID100]
    LB->>App: 200 OK {ids: [...], count: 100}

    Note over Worker: Typical latency: 0.5ms
    Note over Seq: In-memory, O(1) lookup
```

#### Clock Skew Handling
```mermaid
sequenceDiagram
    participant Clock as System Clock
    participant Worker as Generator Worker
    participant NTP as NTP Daemon
    participant Backup as Backup Generator
    participant Alert as Alerting

    NTP->>Clock: Sync clock to NTP servers
    Clock->>Worker: Provide synchronized time

    loop Every 1 second
        Worker->>Clock: Get current timestamp
        Clock->>Worker: time_t
        Worker->>Worker: Check: time_t >= last_timestamp
    end

    Note over Clock: Clock skew occurs (network issue)

    Clock->>Clock: Time goes backward by 50ms
    Worker->>Worker: Check: 1710700800050 < 1710700800100 (last)
    Worker->>Alert: Clock skew detected (50ms backward)
    Worker->>Backup: Alert backup generator

    alt Skew within tolerance (< max_clock_backwards_ms = 5)
        Worker->>Worker: Reject as invalid
        Worker->>Worker: Wait for clock recovery
    else Skew exceeds tolerance
        Alert->>Alert: Critical alert
        Backup->>Backup: Assume primary failed
        Backup->>Backup: Activate and take over
        Worker->>Worker: Primary goes idle (wait for operator intervention)
    end

    NTP->>Clock: Clock recovered
    Clock->>Worker: time_t corrected
    Worker->>Worker: Resume normal operation
```

#### Failover (Worker Crash)
```mermaid
sequenceDiagram
    participant App as Application
    participant LB as Load Balancer
    participant Primary as Primary Worker
    participant Backup as Backup Worker
    participant ZK as Zookeeper
    participant Alert as Alerting

    App->>LB: Generate IDs
    LB->>Primary: Route request

    Note over Primary: Worker crashes

    App->>LB: Generate IDs (timeout after 500ms)
    LB->>Primary: Health check fails (no response)
    LB->>Alert: Worker health check failed

    LB->>LB: Route to Backup Worker
    LB->>Backup: Generate IDs

    Backup->>ZK: Acquire worker lock (worker_id=5, dc=10)
    ZK->>Backup: Lock acquired

    Backup->>Backup: Load last allocated block
    Backup->>Backup: Resume from last sequence
    Backup->>LB: Ready to serve

    Alert->>Alert: Send notification to ops team
    Note over Backup: RTO: < 1 second (LB failover)

    Primary->>Primary: Restart
    Primary->>ZK: Try to acquire worker lock
    ZK->>Primary: LOCK_CONFLICT (Backup holds lock)
    Primary->>Primary: Start as passive standby
```

### Step-by-Step ID Generation Process

**1. Initialization (Server Startup)**
- Read configuration from Zookeeper (datacenter_id, worker_id)
- Start NTP clock synchronization daemon
- Initialize last_timestamp and sequence_counter
- Register health status with Zookeeper
- Start monitoring daemon (export metrics)

**2. Request Handling (Per Client Request)**
- Load balancer routes request to generator worker
- Worker reads current system timestamp (NTP-synchronized)
- If timestamp > last_timestamp: reset sequence to 0
- If timestamp == last_timestamp: increment sequence
- If timestamp < last_timestamp: clock skew detected (alert, potential failover)
- For each ID to generate: increment sequence, encode ID
- If sequence exceeds 4096: timestamp overflow (wait for next millisecond)
- Return batch of IDs to client

**3. Fallback on Clock Skew (Rare)**
- System detects clock going backward > tolerance threshold
- Primary worker enters safe mode (rejects new requests)
- Backup worker (standby) activates
- Backup worker reads last known sequence from Zookeeper
- Resumes ID generation from highest known ID
- Primary waits for operator intervention (reboot, clock correction)

**4. Maintenance & Monitoring**
- Export metrics: IDs generated per second, clock skew, sequence overflow
- Track max allocated ID block (for recovery)
- Log all ID generation operations to audit trail
- Perform periodic health checks on backup generators

---

## 6. Deep Dive

### Component 1: Timestamp Management & Clock Synchronization

#### NTP Synchronization
```
Challenge: Distributed systems need synchronized clocks.
Solution: Use NTP (Network Time Protocol) with multiple stratum servers.

NTP Configuration:
- Stratum 1 (GPS-based): atomic clock (most accurate)
- Stratum 2: syncs to Stratum 1 (LAN-accessible)
- Stratum 3: syncs to Stratum 2 (data center)

Sync accuracy: ±10-50 milliseconds typical

NTP Daemon (ntpd) on each worker:
- Polls NTP servers every 64-1024 seconds
- Adjusts system clock via gradual slew (no jumps)
- Keeps time accurate within ±50ms

Monitoring:
- CloudWatch: ntpd status, sync offset
- Alert: offset > 100ms (critical)
```

#### Clock Skew Handling
```
Problem: System clock can jump backward (NTP correction, VM pause, hardware issue)

Detection:
```python
last_timestamp = None

def generate_id(partition_key):
    global last_timestamp

    now = time.time() * 1000  # ms

    if now < last_timestamp:
        skew_ms = last_timestamp - now
        log_alert(f"Clock skew: {skew_ms}ms backward")

        if skew_ms > max_clock_backwards_ms:
            # Critical: notify backup, activate failover
            alert_critical("Clock skew > threshold")
            promote_backup()
            return None  # Reject request
        else:
            # Wait for clock to catch up
            wait(skew_ms + 1)
            now = time.time() * 1000

    last_timestamp = now
    return encode_id(now, sequence, dc, worker)
```

#### Trade-offs Table

| Approach | Accuracy | Complexity | Overhead | Use Case |
|----------|----------|-----------|----------|----------|
| **NTP Sync** | ±50ms | Medium | Low | Standard (recommended) |
| **Google TrueTime** | ±7ms | High | High | High-frequency systems |
| **PTP (Precision Time)** | ±1μs | High | High | Real-time systems |
| **Local Clock** | N/A (unbounded) | Low | None | Test/dev only |

---

### Component 2: Sequence Management & Monotonicity

#### Sequence Counter Strategy
```java
class SequenceManager {
    private long last_timestamp = -1;
    private int sequence = 0;
    private static final int SEQUENCE_MAX = 4096;  // 2^12

    synchronized long next_sequence(long timestamp) {
        if (timestamp > last_timestamp) {
            // New millisecond: reset sequence
            last_timestamp = timestamp;
            sequence = 0;
        } else if (timestamp == last_timestamp) {
            // Same millisecond: increment sequence
            sequence++;

            if (sequence >= SEQUENCE_MAX) {
                // Overflow: wait for next millisecond
                while (System.currentTimeMillis() <= last_timestamp) {
                    Thread.yield();
                }
                timestamp = System.currentTimeMillis();
                last_timestamp = timestamp;
                sequence = 0;
            }
        } else {
            // Clock skew backward: reject or failover
            throw new ClockSkewException(last_timestamp - timestamp);
        }

        return sequence;
    }
}
```

#### Monotonicity Guarantee
```
Snowflake IDs are mostly monotonic:

Guaranteed: Within same millisecond, sequence increments
Result: IDs strictly increase within same millisecond

Possible: Across milliseconds, IDs might not increase
Scenario: New timestamp = 1710700800100, sequence = 0
         vs. old timestamp = 1710700800099, sequence = 4095
         New ID < Old ID (unlikely but possible with clock skew)

Mitigation:
1. NTP keeps clock skew minimal (< 50ms)
2. Likelihood of skew > 1ms: extremely rare
3. If skew detected: failover (don't generate duplicate)

Practical result: IDs are ~99.99% monotonic
```

#### Handling Sequence Overflow
```python
def get_next_id():
    timestamp = get_current_timestamp()

    if timestamp == last_timestamp and sequence >= 4096:
        # Sequence overflow: wait for next millisecond
        while True:
            timestamp = get_current_timestamp()
            if timestamp > last_timestamp:
                break
            time.sleep(0.001)  # 1ms wait

        sequence = 0

    # Generate ID
    sequence += 1
    id = encode_id(timestamp, sequence, dc, worker)
    return id
```

---

### Component 3: High Availability & Failover

#### Master-Backup Architecture
```
Primary Generator:
- Actively generates IDs
- Tracks current sequence, last timestamp
- Holds Zookeeper lock (worker_id, datacenter_id)

Backup Generator:
- Standby mode (not generating IDs)
- Periodically reads max allocated ID from MySQL
- Waits for primary's lock to release

Failover Trigger:
- Primary stops responding (health check timeout)
- Zookeeper detects lock holder dead (session timeout)
- Backup acquires lock

Failover Process:
1. LB detects primary health check failure (500ms timeout)
2. LB reroutes requests to backup
3. Backup queries MySQL for last allocated block
4. Backup resumes from highest known sequence
5. RTO: < 1 second

Data Consistency:
- MySQL stores "max_allocated_id" periodically
- During failover, backup reads this value
- Ensures no ID reuse (even if sequences overlap)
```

#### Zookeeper Coordination
```
Zookeeper Path Structure:
/idgen/datacenters/{dc_id}/workers/{worker_id}
  - value: {
      "host": "worker.dc5.example.com",
      "port": 8080,
      "start_sequence": 0,
      "max_sequence": 4096,
      "last_timestamp": 1710700800123,
      "health": "healthy"
    }

Coordination:
1. Worker registers path (ephemeral)
2. Backup watches path
3. If primary dies: path disappears (session timeout)
4. Backup acquires lock and takes over

Benefits:
- Automatic failover (no manual intervention)
- No split-brain (only one holder of lock)
- Distributed consensus (multiple Zookeeper nodes)
```

#### Trade-offs Table

| Strategy | Availability | Complexity | Cost | RTO | RPO |
|----------|-------------|-----------|------|-----|-----|
| **Single Worker** | 99.9% | Low | Low | Hours | Hours |
| **Master-Backup** | 99.99% | Medium | Medium | < 1 sec | 0 sec |
| **Hot-Hot Cluster** | 99.999% | High | High | < 100ms | 0 sec |
| **Multi-DC Redundancy** | 99.9999% | Very High | Very High | < 1 min | 0 sec |

---

## 7. Scalability & Performance

### Scaling per Layer

#### Throughput Scaling
```
Per-worker capacity: 4,096,000 IDs/second (sequence overflow)
Practical capacity: ~100,000 IDs/second (due to network latency, GC)

For 10M IDs/second globally:
Workers needed = 10M / 100K = 100 workers

Distribution across datacenters:
- DC1: 20 workers (2M IDs/sec)
- DC2: 30 workers (3M IDs/sec)
- DC3: 25 workers (2.5M IDs/sec)
- DC4: 15 workers (1.5M IDs/sec)
- DC5: 10 workers (1M IDs/sec)

Load balancing per DC:
- LB spreads requests across workers
- Sticky sessions: route same namespace to same worker (caching)
- Health checks: remove unhealthy workers from pool
```

#### Latency Optimization
```
Request latency breakdown:
- LB routing: 0.1ms
- Network RPC: 0.2ms
- Worker processing: 0.2ms
  - Read timestamp: 0.05ms
  - Increment sequence: 0.05ms
  - Encode ID: 0.1ms
- Return response: 0.2ms
Total: ~0.7ms (p99: < 1ms)

Optimization techniques:
1. In-process caching: Keep last 100 IDs ready
   - Reduces per-request latency to 0.05ms (if hit)
   - Cache hit rate: > 99% (batches of 100)

2. Connection pooling: Reuse TCP connections
   - Reduces TCP overhead
   - Typical gain: 0.1ms per request

3. Batching: Generate multiple IDs per request
   - Amortize timestamp read cost
   - Gain: 0.3ms for batch of 10

4. Async processing: Fire-and-forget logging
   - Separate audit logging from critical path
   - Gain: 0.1ms
```

### Horizontal Scaling

#### Adding New Datacenters
```
Process to add DC6:
1. Allocate worker IDs: 0-31 for DC6
2. Update Zookeeper config: add datacenter_id=6
3. Deploy 32 new generator servers in DC6
4. Register with Zookeeper
5. Update LB routing rules
6. Monitor: ensure no duplicate IDs

Capacity increase:
- Before: 100 workers × 100K IDs/sec = 10M IDs/sec
- After: 132 workers × 100K IDs/sec = 13.2M IDs/sec
- Increase: 32% (new DC contribution)
```

#### Horizontal Scaling Limits
```
Theoretical max with 64-bit Snowflake:
- Datacenters: 2^5 = 32
- Workers per DC: 2^5 = 32
- Total workers: 32 × 32 = 1,024 workers

At 100K IDs/sec per worker:
- Max global throughput: 1,024 × 100K = 102.4M IDs/sec

Beyond 102.4M IDs/sec:
- Redesign ID format (more bits for workers)
- Use multiple ID generator clusters
- Partition by namespace (separate generators for orders, users, etc.)
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios Table

| Failure | Detection | Recovery | RTO | RPO | Mitigation |
|---------|-----------|----------|-----|-----|-----------|
| **Single worker down** | 3 sec (health check) | LB reroutes to backup | 3 sec | 0 | Backup assumes role |
| **NTP sync failure** | 50ms (clock skew detection) | Alert, failover | 1 sec | 0 | Clock stays close to last sync |
| **Clock skew > 5ms** | Immediate | Reject IDs, failover | 1 sec | 0 | Primary hands off to backup |
| **Zookeeper down** | 30 sec (session timeout) | Can still generate (cached config) | 30 sec | Variable | Use cached datacenter/worker ID |
| **Network partition** | 500ms (health check timeout) | Backup promotes | 500ms | 0 | LB detects and reroutes |
| **MySQL down (persistence)** | On write (backup) | Fall back to Zookeeper | 1 min | 1 min | Continue with in-memory sequence |
| **DC outage** | 1 second | Switch to other DC | 1 min | < 100ms | Global load balancer redirects |
| **Duplicate ID generation** | Post-analysis | Investigate & remediate | Hours | ID loss | Audit log enables detection |

### Durability & Persistence

#### ID Block Allocation
```
To prevent ID reuse on failover:

MySQL Table:
CREATE TABLE id_blocks (
  namespace VARCHAR(32),
  worker_id INT,
  datacenter_id INT,
  max_allocated_id BIGINT,
  timestamp BIGINT,
  PRIMARY KEY (namespace, worker_id, datacenter_id)
);

On primary worker (every 10 seconds):
- Query: SELECT max_allocated_id FROM id_blocks WHERE ...
- Current sequence: 3500
- Write: max_allocated_id = 4000000 (current ID)
- Update MySQL with new max

On backup takeover:
- Query: SELECT max_allocated_id FROM id_blocks WHERE ...
- Read: 4000000
- Start from sequence 4000001
- Guaranteed: no overlap with previous sequence
```

---

## 9. Monitoring & Observability

### Key Metrics Table

| Metric | Type | Alert Threshold | Owner | Impact |
|--------|------|-----------------|-------|--------|
| **IDs per second** | Throughput | > 100K per worker | Platform | Overload warning |
| **p99 latency** | Latency | > 5ms | Platform | Performance issue |
| **Clock skew** | Reliability | > 50ms | Platform | Failover trigger |
| **Sequence overflow** | Rate | > 1/hour | Platform | Timestamp exhaustion |
| **Duplicate IDs** | Data Integrity | Any | Platform | Critical alert |
| **Worker health** | Availability | 1 failure | Platform | Failover triggered |
| **Zookeeper quorum** | Coordination | < 3 nodes | Platform | Failover risk |
| **MySQL latency** | Persistence | > 100ms | Platform | Block allocation delay |
| **CPU usage** | Resource | > 80% | Platform | Scale up warning |
| **Memory usage** | Resource | > 75% | Platform | OOM risk |

### Logging & Monitoring

```
Prometheus Metrics:
- idgen_ids_generated_total (counter, per worker)
- idgen_generation_latency_seconds (histogram)
- idgen_clock_skew_ms (gauge)
- idgen_sequence_overflow_count (counter)
- idgen_worker_errors (counter)
- idgen_failover_events (counter)

Example Prometheus Query:
rate(idgen_ids_generated_total[1m])  # IDs per second

Grafana Dashboards:
1. Generator Health: IDs/sec, latency, errors per worker
2. Clock Sync: clock skew per DC, NTP status
3. Failover Events: count, duration, impact
4. Capacity: utilization per worker, projected exhaustion

Alerting Rules:
- alert: ClockSkewTooHigh
  expr: idgen_clock_skew_ms > 100
  for: 1m

- alert: SequenceOverflowRate
  expr: rate(idgen_sequence_overflow_count[5m]) > 1/300
  for: 5m

- alert: WorkerDown
  expr: up{job="idgen"} == 0
  for: 10s
```

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Choice | Alternatives | Reasoning |
|----------|--------|--------------|-----------|
| **ID Format** | Snowflake (64-bit) | UUID (128-bit), Nano ID (63-bit) | Snowflake: time-ordered, compact, industry standard |
| **Timestamp Bits** | 41 bits (69 years) | 40 bits (34 years), 42 bits (139 years) | 41: sufficient for most use cases, good balance |
| **Worker IDs** | 5+5 bits (1024 max) | 10 bits (1024), 8 bits (256) | 5+5: hierarchical (DC-based), easier management |
| **Sequence Bits** | 12 bits (4096/ms) | 10 bits (1024/ms), 14 bits (16384/ms) | 12: balance between throughput and overflow risk |
| **Epoch** | Custom (Jan 1, 2015) | Unix (Jan 1, 1970) | Custom: saves bits, extends ID lifetime by ~15 years |
| **Clock Sync** | NTP | Google TrueTime, Local Clock | NTP: standard, widely available, sufficient accuracy |
| **HA Strategy** | Master-Backup | Hot-Hot, Multi-Region | Master-Backup: simple, high availability, cost-effective |
| **Coordination** | Zookeeper | Consul, etcd | Zookeeper: proven, widely adopted for ID generation |
| **Persistence** | MySQL (block allocation) | Redis, DynamoDB | MySQL: durability, simple recovery, low cost |

### Alternative Architectures

#### 1. UUID v1 (Time-Based)
```
Pros:
- No server needed (client-generated)
- Distributed by nature
- 128 bits (large namespace)

Cons:
- Not sortable (time bits not at start)
- Larger (128 bits vs 64 bits)
- Collision probability low but not zero

When to use: Systems where server availability is critical
Cost: Zero (no generator service)
```

#### 2. Nano ID
```
Pros:
- Small (21 characters)
- Fast (no server needed)
- URL-friendly

Cons:
- Not time-ordered
- Smaller namespace (collision risk at very high scales)
- Not sortable

When to use: Web-scale IDs, short lived (< 100 trillion)
```

#### 3. Segment Tree (Block-based)
```
Pros:
- Batch allocation reduces server load
- Support sequential IDs

Cons:
- Complex implementation
- Coordination overhead
- Potential ID gaps

When to use: Ultra-high throughput (1B+ IDs/sec)
Implementation: Generator allocates blocks (1M IDs per block) to clients
```

---

## 11. Summary

Snowflake is a distributed, time-ordered ID generation system that solves the core challenge of generating unique identifiers across thousands of servers without centralized coordination. This design generates 10M+ IDs per second with < 1ms latency, 99.99% availability via master-backup failover, and zero risk of ID collision. By embedding timestamps (41 bits), datacenter/worker IDs (10 bits), and sequence numbers (12 bits) into 64-bit IDs, the system provides both sortability and horizontal scalability. NTP clock synchronization, Zookeeper coordination, and MySQL persistence ensure durability and consistent recovery, making Snowflake suitable for generating user IDs, order IDs, and transaction IDs across large-scale distributed systems.

---

## 12. References

- [Snowflake: Network Services at Google Scale (Twitter Engineering)](https://blog.twitter.com/engineering/en_us/a/2010/announcing-snowflake.html)
- [Instagram ID (Distributed IDs)](https://instagram-engineering.com/sharding-ids-at-instagram-1577755fbe5b)
- [Unique ID Generation in Distributed Systems](https://www.callicoder.com/distributed-unique-id-generation/)
- [Segment: UUID Alternatives](https://segment.com/blog/short-ids/)
- [Google TrueTime & Cloud Spanner](https://cloud.google.com/spanner/docs/true-time-external-consistency)
- [Apache Zookeeper Documentation](https://zookeeper.apache.org/doc/current/)
- [Network Time Protocol (NTP) Specification](https://tools.ietf.org/html/rfc5905)
