# System Design: Load Balancer

## 1. Requirements Clarification

### Functional Requirements (FRs)
- Distribute incoming requests across multiple backend servers
- Support multiple load balancing algorithms (round-robin, least connections, weighted round-robin, IP hash)
- Health checks for backend servers (detect and exclude failed servers)
- Session affinity / sticky sessions for stateful applications
- Support HTTP and HTTPS (SSL/TLS termination)
- Support multiple protocols (HTTP/1.1, HTTP/2, WebSocket)
- Request routing based on hostname, path, headers
- Graceful shutdown (drain connections before stopping)
- Failover and redundancy of load balancers themselves

### Non-Functional Requirements (NFRs)
- Latency: <10ms per request (minimal overhead)
- Availability: 99.99% (high availability required)
- Support 1M RPS (requests per second) peak load
- Throughput: 100 Gbps network capacity
- Support 1M concurrent connections
- Low memory footprint per connection
- Fault-tolerant (survive server failures)
- Zero connection drops during failover

### Out of Scope
- Advanced analytics / traffic analysis
- Machine learning-based routing
- Compression (handled by backend)
- Rate limiting (separate service)
- Logging and access logs
- WAF (Web Application Firewall)

---

## 2. Back-of-the-Envelope Estimation

### Scale
- **Peak RPS**: 1M requests/second
- **Concurrent connections**: 1M (assuming 1 req/sec per connection)
- **Average request size**: 2KB
- **Average response size**: 10KB
- **Throughput**: (1M × 10KB) = 10 Gbps outbound

### Load Balancer Instances
- **Throughput per instance**: 100K RPS (modern hardware)
- **Instances needed**: 1M / 100K = **10 load balancers**
- **Connections per instance**: 100K concurrent
- **Total capacity**: 10 × 100K = 1M concurrent

### Backend Servers
- **Backend throughput**: 10K RPS per server
- **Servers needed**: 1M / 10K = **100 backend servers**
- **Healthy mix**: 20-30 servers per LB for redundancy

### Memory
- **Per-connection state**: ~4KB (headers, session, etc.)
- **For 1M connections**: 1M × 4KB = **4GB per load balancer**
- **Total memory**: 10 LBs × 4GB = 40GB (headroom for buffering)

### Bandwidth
- **Incoming traffic**: 1M × 2KB = **2 Gbps**
- **Outgoing traffic**: 1M × 10KB = **10 Gbps**
- **Total**: ~12 Gbps per LB
- **Network cards**: 2× 10 Gbps (20 Gbps capacity)

---

## 3. API Design

### Health Check API (Backend Server)

#### GET /health (Simple Health Check)
```
Request:
  GET /health
  (No authentication needed)

Response (Healthy):
  HTTP 200 OK
  Content-Type: application/json

  {
    "status": "healthy",
    "timestamp": "2026-03-17T10:30:15Z",
    "checks": {
      "database": "ok",
      "cache": "ok",
      "disk_space": "ok"
    }
  }

Response (Unhealthy):
  HTTP 503 Service Unavailable

  {
    "status": "unhealthy",
    "reason": "database_connection_failed"
  }
```

#### GET /ready (Readiness Check)
```
Request:
  GET /ready

Response (Ready):
  HTTP 200 OK
  {
    "status": "ready",
    "start_time": "2026-03-17T10:00:00Z",
    "uptime_seconds": 1815
  }

Response (Not Ready):
  HTTP 503 Service Unavailable
  {
    "status": "not_ready",
    "reason": "still_warming_up"
  }
```

### Configuration API (for Load Balancer Control Plane)

#### PUT /api/backends (Configure Backend Pool)
```
Request:
  PUT /api/backends
  {
    "pool_name": "api-servers",
    "backends": [
      {
        "host": "10.0.1.10",
        "port": 8080,
        "weight": 100,
        "max_connections": 5000
      },
      {
        "host": "10.0.1.11",
        "port": 8080,
        "weight": 100,
        "max_connections": 5000
      }
    ],
    "health_check": {
      "path": "/health",
      "interval_seconds": 10,
      "timeout_seconds": 2,
      "unhealthy_threshold": 3
    },
    "algorithm": "least_connections"
  }

Response:
  HTTP 200 OK
  {
    "status": "success",
    "updated_backends": 2
  }
```

---

## 4. Data Model / Schema Design

### In-Memory Configuration (No Persistent Store Needed)

**Load Balancer State** (per instance):
```
Backend Pool:
  {
    "api-servers": {
      "algorithm": "least_connections",
      "backends": [
        {
          "id": "backend-1",
          "host": "10.0.1.10",
          "port": 8080,
          "weight": 100,
          "status": "healthy",
          "active_connections": 234,
          "total_requests": 50000,
          "last_check": 1710681015,
          "consecutive_failures": 0
        },
        {
          "id": "backend-2",
          "host": "10.0.1.11",
          "port": 8080,
          "weight": 100,
          "status": "healthy",
          "active_connections": 245,
          "total_requests": 49800,
          "last_check": 1710681015,
          "consecutive_failures": 0
        }
      ]
    }
  }

Session Affinity (sticky sessions):
  {
    "session:session_id_abc": {
      "backend_id": "backend-1",
      "expiry": 1710681615
    }
  }

Connection Tracking:
  {
    "backend-1": {
      "active_connections": 234,
      "open_connections": [
        {connection_id: 1, client_ip: "203.0.113.5", created_at: ...},
        {connection_id: 2, client_ip: "203.0.113.6", created_at: ...},
        ...
      ]
    }
  }
```

### Configuration Persistence (ZooKeeper / Consul)

For distributed load balancers, sync configuration via:
```
/loadbalancer/pools/api-servers:
  {
    "backends": [...],
    "algorithm": "least_connections",
    "version": 5
  }

/loadbalancer/health-checks/api-servers:
  {
    "path": "/health",
    "interval": 10,
    "timeout": 2
  }

Watches:
  - Each LB watches znode for changes
  - On change: reload configuration
  - Leader election for control plane
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌────────────────────────────────────┐
│   Incoming Client Requests         │
│   (1M RPS)                         │
└────────────────┬───────────────────┘
                 │
         ┌───────▼────────┐
         │  Global Load   │
         │  Balancer      │
         │  (DNS / GeoDNS)│
         └───────┬────────┘
                 │
    ┌────────────┼────────────┐
    │            │            │
┌───▼──┐    ┌───▼──┐    ┌───▼──┐
│ LB1  │    │ LB2  │    │ LB3  │
│ (L4) │    │ (L4) │    │ (L4) │
└───┬──┘    └───┬──┘    └───┬──┘
    │           │           │
    └───────────┼───────────┘
                │
    ┌───────────┴────────────────────┐
    │                                │
    ├──────────────────────────────┤
    │  Backend Server Pool         │
    │  (100 servers)               │
    │                              │
    ├──────────┬────────┬────────┤
    │          │        │        │
  ┌─▼─┐  ┌─▼─┐  ┌─▼─┐  ┌─▼─┐
  │ B1│  │ B2│  │B3 │  │B100
  └───┘  └───┘  └───┘  └────┘
```

### Component Table

| Component | Purpose | Technology | Scaling |
|-----------|---------|-----------|---------|
| Global LB | DNS routing, geographic distribution | GeoDNS / Route53 | Zone failover |
| Load Balancer (L4) | TCP/UDP routing, connection multiplexing | Nginx / HAProxy / custom | Horizontal (10 instances) |
| Load Balancer (L7) | HTTP routing, path/hostname-based | Nginx / Envoy / custom | Add more instances |
| Health Check | Periodic server availability check | Custom thread per LB | Every 10 seconds |
| Configuration Sync | Distribute config changes | ZooKeeper / Consul / Etcd | Leader-based |
| Monitoring | Metrics and alerting | Prometheus / DataDog | Scrape every 15s |
| Backend Pool | Pool of application servers | Docker / VMs | Auto-scale per load |

### Core Workflow

```mermaid
sequenceDiagram
    participant Client
    participant DNS as GeoDNS
    participant LB as Load Balancer
    participant HC as Health Checker
    participant B1 as Backend-1
    participant B2 as Backend-2

    Client->>DNS: Resolve loadbalancer.com
    activate DNS
    DNS-->>Client: IP of nearest LB (e.g., 203.0.113.1)
    deactivate DNS

    Note over HC,B2: Periodic Health Checks (every 10s)
    HC->>B1: GET /health
    activate B1
    B1-->>HC: 200 OK (healthy)
    deactivate B1

    HC->>B2: GET /health
    activate B2
    B2-->>HC: 503 (unhealthy)
    deactivate B2

    HC->>LB: Update: B1 healthy, B2 unhealthy
    activate LB
    LB->>LB: Mark B2 as unhealthy
    deactivate LB

    Client->>LB: HTTP GET /api/resource
    activate LB

    LB->>LB: Apply algorithm (least_connections)
    LB->>LB: Select B1 (B2 unhealthy)
    LB->>LB: Create backend connection
    LB->>B1: Forward request
    activate B1
    B1-->>LB: HTTP 200 + response body
    deactivate B1

    LB->>LB: Add response headers
    LB-->>Client: HTTP 200 + body
    deactivate LB

    Note over Client,LB: Connection closes (HTTP/1.1) or kept alive (HTTP/2)
```

### Step-by-Step Workflow

**Request Routing**:
1. Client DNS query → GeoDNS resolves to nearest LB
2. Client TCP connection to load balancer (3-way handshake)
3. Load balancer accepts connection, buffers request
4. Parse HTTP headers (hostname, path, cookies)
5. Apply routing rules (path-based, header-based, etc.)
6. Select backend using algorithm:
   - **Round-robin**: next server in list
   - **Least connections**: server with fewest active connections
   - **Weighted round-robin**: account for server capacity
   - **IP hash**: same client always routes to same server
7. Create backend connection (TCP handshake)
8. Forward request to backend
9. Backend processes, sends response
10. LB forwards response to client
11. Close connection or keep-alive

**Health Checking**:
1. Background thread: every 10 seconds
2. GET /health from each backend
3. If 200 OK and body valid: mark healthy
4. If 5xx, timeout, or connection refused: increment failure counter
5. If consecutive failures >= threshold (3): mark unhealthy
6. Exclude unhealthy backends from routing until recovery

**Connection Draining** (graceful shutdown):
1. Admin marks server as "draining"
2. LB stops routing new connections to server
3. Existing connections continue to completion
4. After timeout or all closed: server removed
5. No request loss

---

## 6. Deep Dive

### Component 1: Load Balancing Algorithms

**Algorithm 1: Round-Robin** (Simplest)
```
Concept:
  - Maintain pointer to current server
  - Send next request to next server in list
  - Wrap around after last server

Implementation:
  current_index = 0
  def select_backend():
    backend = backends[current_index]
    current_index = (current_index + 1) % len(backends)
    return backend

Trade-offs:
  - Simple, fair distribution
  - Assumes all servers equal capacity
  - Ignores current load (might overload slow server)
  - Good for homogeneous servers
```

**Algorithm 2: Least Connections** (Chosen for production)
```
Concept:
  - Select server with fewest active connections
  - Spreads load dynamically

Implementation:
  def select_backend():
    return min(backends, key=lambda b: b.active_connections)

Trade-offs:
  - Adapts to server load in real-time
  - More complex (track connections per server)
  - Requires atomic updates (lock-free or atomic ops)
  - Best for long-lived connections
```

**Algorithm 3: Weighted Round-Robin**
```
Concept:
  - Assign weight to each server (e.g., 100, 50)
  - Server gets more requests proportional to weight

Implementation:
  backends = [
    {id: 1, weight: 100},
    {id: 2, weight: 50},
    {id: 3, weight: 50}
  ]
  total_weight = 200

  requests per backend:
    - Backend 1: 100/200 = 50%
    - Backend 2: 50/200 = 25%
    - Backend 3: 50/200 = 25%

Trade-offs:
  - Accounts for server heterogeneity
  - More flexible than round-robin
  - Still static (doesn't adapt to runtime load)
```

**Algorithm 4: IP Hash** (Sticky Sessions)
```
Concept:
  - Hash client IP to determine backend
  - Same client always routes to same server

Implementation:
  def select_backend():
    hash_value = hash(client_ip) % len(backends)
    return backends[hash_value]

Trade-offs:
  - Enables session affinity without cookies
  - Prevents server overload from single client
  - But: if backend fails, session lost (cache misses)
  - Good for stateful applications
```

**Trade-offs**:

| Algorithm | Fairness | Latency | State Tracking | Best Use |
|-----------|----------|---------|----------------|----------|
| **Round-robin** | ⭐⭐⭐⭐ Equal | ⭐⭐⭐⭐⭐ O(1) | None | Homogeneous servers |
| **Least connections** | ⭐⭐⭐⭐⭐ Dynamic | ⭐⭐⭐ O(n) | Per-server counter | Real-world (adaptive) |
| **Weighted RR** | ⭐⭐⭐ Custom | ⭐⭐⭐⭐ O(1) | Per-server weight | Heterogeneous capacity |
| **IP hash** | ⭐⭐ Sticky | ⭐⭐⭐⭐⭐ O(1) | Hash function | Stateful apps |

**Chosen: Least Connections** for adaptive load balancing.

### Component 2: Connection Pooling & Reuse

**Problem**: Creating new connection to backend for every request is slow

**Solution: Connection Pooling**
```
Concept:
  - Maintain pool of pre-opened TCP connections
  - Reuse connections across multiple requests

Implementation:
  class ConnectionPool:
    def __init__(self, host, port, pool_size=100):
      self.host = host
      self.port = port
      self.available = Queue(maxsize=pool_size)
      self.in_use = set()

      for _ in range(pool_size):
        conn = TCP.connect(host, port)
        self.available.put(conn)

    def get_connection(self):
      conn = self.available.get(timeout=5s)
      self.in_use.add(conn)
      return conn

    def return_connection(self, conn):
      self.in_use.remove(conn)
      if conn.is_alive():
        self.available.put(conn)
      else:
        conn.close()
        self.available.put(TCP.connect(self.host, self.port))

Benefits:
  - Eliminates TCP handshake (3-way, ~10ms)
  - Reuses SSL/TLS session (save ~100ms)
  - Keeps connection warm (kernel buffers tuned)
  - Throughput improvement: 2-5x

Trade-offs:
  - Memory overhead: pool_size × 4KB = ~400KB per backend
  - Connection timeout handling (idle connections)
  - Stale connection detection
```

### Component 3: Health Checking Strategy

**Passive Health Checks**:
```
Concept:
  - Monitor request success/failure
  - Mark unhealthy only after failures

Implementation:
  if backend_response.status_code >= 500:
    backend.failure_count += 1
  else:
    backend.failure_count = 0
    backend.healthy = true

  if backend.failure_count >= threshold:
    backend.healthy = false

Trade-offs:
  - Real-world feedback (actual errors)
  - Delayed detection (waits for failures)
  - Reduces false positives
```

**Active Health Checks** (Chosen):
```
Concept:
  - Proactively ping each backend periodically
  - GET /health endpoint

Implementation:
  every 10 seconds:
    for backend in backends:
      response = GET backend:8080/health with timeout 2s
      if response.status == 200:
        backend.consecutive_failures = 0
      else:
        backend.consecutive_failures += 1

      if backend.consecutive_failures >= 3:
        backend.healthy = false
        notify_monitoring()

Trade-offs:
  - Early detection (before requests fail)
  - Extra overhead (health check traffic)
  - Network dependent (false positives possible)
  - Fast recovery (immediate when backend recovers)

Tuning:
  - Interval: 10 seconds (balance: detection speed vs. overhead)
  - Timeout: 2 seconds (should fail fast)
  - Unhealthy threshold: 3 consecutive failures
  - Healthy threshold: 1 success (immediate recovery)
```

---

## 7. Scalability & Performance

### Scaling Per Layer

#### Load Balancers (L4/L7)
- **Throughput per instance**: 100K-500K RPS depending on hardware
- **Typical**: 100K RPS per instance for L7 (HTTP), 500K+ for L4 (TCP)
- **Current need**: 1M RPS / 100K per instance = **10 instances**
- **Scaling strategy**: Add 2-4 instances when approaching 80% capacity
- **Auto-scaling**: Monitor CPU, connections, RPS

#### Backend Server Selection
- **Hash-based selection**: O(1) lookup
- **Least connections**: O(n) scan, but usually <100 backends
- **Optimization**: Keep sorted list, use binary heap for least connections

#### Connection Reuse
- **Connection pool**: 100-500 connections per backend per LB
- **Total connections**: 10 LBs × 50 backends × 100 conns = 50K backend connections
- **Memory**: 50K × 4KB = 200MB (minimal)

### Optimization Techniques

1. **Keep-Alive**: Reuse HTTP connections
   - HTTP/1.1: Connection: keep-alive header
   - HTTP/2: Multiplexed streams on single connection
   - Reduces latency: 10ms → 2-5ms per request

2. **Connection Pooling**: Pre-opened backend connections
   - Eliminate 3-way TCP handshake (10ms)
   - Warm kernel buffers, tuned TCP window size
   - Latency savings: 10-20ms per request

3. **Zero-Copy**: Avoid data copying
   - Splice system call (Linux) transfers data kernel-to-kernel
   - Saves CPU, reduces latency by 5-10%
   - Supported by nginx, HAProxy

4. **CPU Affinity**: Pin LB processes to CPU cores
   - Avoid context switches, maintain cache locality
   - Throughput improvement: 10-15%

5. **Batch Processing**: Process multiple packets in single syscall
   - Reduce system call overhead
   - Network optimization

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Cause | Detection | Recovery | Impact |
|----------|-------|-----------|----------|--------|
| **Backend Server Down** | Hardware/software failure | Health check timeout (2s) | Remove from pool, drain connections | 5-10% request reroute |
| **Load Balancer Instance Fails** | OOM / crash | Heartbeat timeout (3s) | Failover to standby LB | Temporary 429s (graceful) |
| **Network Partition** | Split-brain | Quorum detection | Minority partition shuts down | <1s interruption |
| **Connection Leak** | Unclosed connections | Monitor pool size | Periodic cleanup of idle conns | Memory growth (if not managed) |
| **Client Connection Flood** | DDoS attack | Connection rate spike | Rate limiting, connection limits | Graceful rejection (429) |

### High Availability

**Active-Active Setup**:
```
Two load balancers, both serve traffic:

┌─────────────┐
│ GeoDNS      │
│ Round-robin │
└──────┬──────┘
       │
    ┌──┴──┐
    │     │
  ┌─▼─┐ ┌─▼─┐
  │LB1│ │LB2│ (both active)
  └───┘ └───┘

Advantages:
  - 2x throughput
  - No failover latency
  - Load distributed
  - Fault tolerant (1 LB down = 50% capacity)

Disadvantages:
  - Both must be in sync (config changes)
  - Connection affinity harder (client could route to different LB)
```

**Active-Passive Setup**:
```
One active, one standby:

┌─────────────┐
│ Heartbeat   │
│ VIP (Virtual IP)
└──────┬──────┘
       │
  ┌────┴────┐
  │  VIP    │ (currently on LB1)
  │ 203.0.113.1
  │
┌─▼─┐     ┌───┐
│LB1│     │LB2│ (cold standby)
│act│     │stb│
└───┘     └───┘

Failover:
  - LB1 stops heartbeating
  - LB2 detects (3s timeout)
  - LB2 claims VIP
  - Clients reconnect to LB2

Advantages:
  - Simpler (only 1 LB active)
  - Fast failover (3-5s)
  - Single config source

Disadvantages:
  - 50% resource waste (LB2 idle)
  - Failover delay (~3s)
```

**Chosen: Active-Active** for better resource utilization.

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Alert | Tool |
|--------|--------|-------|------|
| **Request Latency (p99)** | <10ms | >20ms | DataDog |
| **Throughput (RPS)** | 100K+ per LB | <80K | Prometheus |
| **Active Connections** | <100K per LB | >120K | Prometheus |
| **Backend Availability** | >99.9% | <99% | Custom |
| **Health Check Success Rate** | >99% | <95% | Prometheus |
| **Connection Pool Exhaustion** | <5% | >10% | DataDog |
| **CPU Utilization** | <60% | >80% | Prometheus |
| **Memory Usage** | <50% | >75% | Prometheus |

### Logging & Tracing

**Access Logs** (optional, usually disabled for performance):
```
2026-03-17 10:30:15.123 | 203.0.113.5 | GET /api/resource | 200 | 5ms | 10KB | backend-1
```

**Metrics** (Prometheus):
```
lb_requests_total{instance="lb1", method="GET", status="200"} 15000000
lb_request_duration_seconds_bucket{instance="lb1", le="0.01"} 14850000
lb_active_connections{instance="lb1"} 95000
lb_backend_healthy{instance="lb1", backend="backend-1"} 1
```

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Pros | Cons | Alternative |
|----------|--------|------|------|-------------|
| **Algorithms** | Least connections | Adaptive, fair | O(n) complexity | Round-robin (O(1), less fair) |
| **Redundancy** | Active-Active | Full utilization, fast | Config complexity | Active-Passive (simpler, slower) |
| **Health Checks** | Active (periodic) | Early detection | Extra traffic | Passive (from failures, simpler) |
| **Connection Pooling** | Yes | Low latency | Memory overhead | No (simple, slower) |
| **Sticky Sessions** | Cookie-based | Works across LBs | Extra bytes | IP hash (simpler, LB-dependent) |
| **Layer** | L4 + L7 | Full control, flexible | Complexity | L4 only (simpler, less control) |

---

## 11. Summary

This load balancer design handles 1M RPS with <10ms latency using the least-connections algorithm for adaptive load distribution across 10 load balancer instances and 100+ backend servers. Active-active redundancy with geographic DNS ensures 99.99% availability and eliminates single points of failure. Connection pooling, HTTP keep-alive, and zero-copy data transfer minimize latency. Active health checks with 10-second intervals detect backend failures within seconds, automatically excluding unhealthy servers from routing. Graceful degradation techniques like connection draining ensure zero data loss during maintenance or failover. The architecture supports multiple protocols (HTTP/1.1, HTTP/2, WebSocket) and routing strategies (path-based, hostname-based, header-based).

---

## 12. References

- [Nginx Architecture - How It Works](https://nginx.org/en/docs/)
- [HAProxy Configuration Guide](http://www.haproxy.org/)
- [Load Balancing Algorithms Explained](https://en.wikipedia.org/wiki/Load_balancing_(computing))
- [AWS ELB Health Checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-health-checks.html)
- [Google Cloud Load Balancing](https://cloud.google.com/load-balancing/docs/https)
- [System Design Interview - Load Balancer](https://www.designgurus.io/course-play/grokking-system-design)
- [Connection Pooling Best Practices](https://www.postgresql.org/docs/current/runtime-config-connection.html)
