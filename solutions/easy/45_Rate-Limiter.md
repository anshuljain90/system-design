# System Design: Rate Limiter / API Rate Limiting

## 1. Requirements Clarification

### Functional Requirements (FRs)
- Enforce rate limits on API requests (per user, per IP, per API key)
- Support multiple rate limit configurations (requests/second, requests/minute, requests/hour)
- Different limits for different user tiers (free, basic, premium)
- Return clear error responses when limit exceeded (429 Too Many Requests)
- Support distributed rate limiting across multiple servers
- Allow whitelist/blacklist of users
- Provide real-time rate limit status headers in responses
- Support different algorithms (token bucket, sliding window, fixed window)

### Non-Functional Requirements (NFRs)
- Latency: <10ms for rate limit check
- Availability: 99.9%
- Support 100M requests/day (~1.2K RPS)
- Support 100K concurrent users
- Fault-tolerant (graceful degradation if rate limiter fails)
- Accurate rate limiting with minimal false positives
- No data loss on failures

### Out of Scope
- Request queuing or priority handling
- Per-endpoint granular limits
- Machine learning-based adaptive limits
- Cost-based rate limiting (credit system)
- Geographic rate limiting

---

## 2. Back-of-the-Envelope Estimation

### Scale
- **RPS (Requests Per Second)**: 100M/day / 86400s = **~1,200 RPS avg**
- **Peak RPS**: 1,200 × 5 (peak factor) = **6,000 RPS peak**
- **Concurrent users**: 100K
- **Rate limit checks per second**: 6,000

### Storage
- **Rate limiter state per user**: ~200 bytes
  - User ID, current count, window start, tier level
- **Active users at any time**: 100K
- **Memory per check**: ~200 bytes × 100K = **20MB**
- **With 3 replicas**: 60MB

### Latency
- **Rate limit decision**: <10ms (sub-millisecond ideal)
- **Network round-trip**: ~1ms
- **Lookup time**: ~1-5ms (Redis GET)
- **Update time**: ~1-5ms (Redis INCR)
- **Total**: ~3-10ms

### Bandwidth
- **Rate limit check traffic**: 6000 RPS × 100 bytes = **600KB/s**
- **Response headers**: 6000 RPS × 50 bytes = **300KB/s**
- **Total**: ~900KB/s (minimal)

---

## 3. API Design

### REST Endpoints

#### POST /api/resource (Actual API Call with Rate Limit Check)
```
Request:
  GET /api/resource
  Authorization: Bearer {api_key}

Response:
  HTTP 200 OK
  X-RateLimit-Limit: 1000
  X-RateLimit-Remaining: 994
  X-RateLimit-Reset: 1234567890
  X-RateLimit-Retry-After: null

Response Body:
  {
    "status": "success",
    "data": {...}
  }

Status Codes:
  - 200: Success (within limit)
  - 429: Too Many Requests (rate limit exceeded)
  - 503: Service Unavailable (rate limiter down)
```

#### Response When Rate Limited
```
HTTP 429 Too Many Requests
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1234567890
X-RateLimit-Retry-After: 45

Response Body:
{
  "error": "rate_limit_exceeded",
  "message": "API rate limit of 1000 requests per minute exceeded",
  "retry_after_seconds": 45
}
```

#### GET /api/rate-limit-status (Check Rate Limit Status)
```
Request:
  GET /api/rate-limit-status
  Authorization: Bearer {api_key}

Response:
{
  "status": "success",
  "user_tier": "premium",
  "limits": {
    "requests_per_minute": 10000,
    "requests_per_hour": 100000
  },
  "current_usage": {
    "requests_this_minute": 234,
    "requests_this_hour": 4500
  },
  "remaining": {
    "this_minute": 9766,
    "this_hour": 95500
  },
  "reset_times": {
    "minute": "2026-03-17T10:31:00Z",
    "hour": "2026-03-17T11:30:15Z"
  }
}
```

---

## 4. Data Model / Schema Design

### In-Memory Store: Redis

**Redis Data Structure**:
```
User-based Rate Limiting:

KEY: rate:user:{user_id}:minute
VALUE: counter
INCR rate:user:{user_id}:minute
EXPIRE rate:user:{user_id}:minute 60

KEY: rate:user:{user_id}:hour
VALUE: counter
INCR rate:user:{user_id}:hour
EXPIRE rate:user:{user_id}:hour 3600

KEY: rate:user:{user_id}:day
VALUE: counter
INCR rate:user:{user_id}:day
EXPIRE rate:user:{user_id}:day 86400

IP-based Rate Limiting:

KEY: rate:ip:{ip_address}:minute
VALUE: counter

KEY: rate:api:{api_key}:minute
VALUE: counter

Configuration:

KEY: config:tier:{user_tier}
VALUE: {
  "requests_per_minute": 1000,
  "requests_per_hour": 50000,
  "requests_per_day": 1000000
}

Whitelist/Blacklist:

KEY: whitelist
VALUE: Set of {user_id, ip_address, api_key}
TYPE: Redis Set

KEY: blacklist
VALUE: Set of {user_id, ip_address}
TYPE: Redis Set
```

### PostgreSQL Configuration Tables

```sql
CREATE TABLE rate_limit_tiers (
  id SERIAL PRIMARY KEY,
  tier_name VARCHAR(50) UNIQUE NOT NULL,  -- free, basic, premium
  requests_per_minute BIGINT NOT NULL,
  requests_per_hour BIGINT NOT NULL,
  requests_per_day BIGINT NOT NULL,
  burst_allowance INT DEFAULT 0,  -- extra requests allowed
  created_at TIMESTAMP DEFAULT now()
);

INSERT INTO rate_limit_tiers VALUES
  (1, 'free', 10, 100, 1000, 0),
  (2, 'basic', 100, 1000, 10000, 10),
  (3, 'premium', 1000, 50000, 1000000, 100);

CREATE TABLE users (
  id UUID PRIMARY KEY,
  api_key VARCHAR(100) UNIQUE NOT NULL,
  tier_id INT REFERENCES rate_limit_tiers(id),
  created_at TIMESTAMP DEFAULT now()
);

CREATE TABLE rate_limit_overrides (
  id SERIAL PRIMARY KEY,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  requests_per_minute BIGINT,
  requests_per_hour BIGINT,
  requests_per_day BIGINT,
  expires_at TIMESTAMP,  -- NULL = permanent override
  created_at TIMESTAMP DEFAULT now()
);

CREATE TABLE rate_limit_logs (
  id BIGSERIAL PRIMARY KEY,
  user_id UUID REFERENCES users(id),
  timestamp TIMESTAMP DEFAULT now(),
  requests_count BIGINT,
  window_type VARCHAR(20),  -- minute, hour, day
  is_limited BOOLEAN DEFAULT FALSE,
  INDEX idx_user_time (user_id, timestamp DESC)
);
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────┐
│     Client Request              │
│  (with API Key or IP)           │
└────────────────┬────────────────┘
                 │
        ┌────────▼──────────┐
        │ Rate Limiter      │
        │ (Middleware)      │
        └────────┬──────────┘
                 │
    ┌────────────┼────────────────┐
    │            │                │
    │      Check whitelist        │
    │      Check blacklist        │
    │      Check limits           │
    │                             │
    └────────────┬────────────────┘
                 │
        ┌────────▼──────────┐
        │ Redis Cluster     │
        │ (Rate limit state)│
        └────────┬──────────┘
                 │
        ┌────────▼──────────────┐
        │ Allow or Reject       │
        │ (return 200 or 429)   │
        └───────────┬──────────┘
                    │
        ┌───────────┴───────────┐
        │                       │
    ┌───▼──┐            ┌──────▼─┐
    │Allow │            │ Reject │
    │Route │            │Return  │
    │to API│            │429     │
    └──────┘            └────────┘
         │
    ┌────▼──────────────┐
    │ Logging Service   │
    │ (async)           │
    └───────────────────┘
```

### Component Table

| Component | Purpose | Technology | Scaling |
|-----------|---------|-----------|---------|
| Rate Limiter | Middleware, check limits | Nginx/Kong/Custom | All servers |
| Redis Cache | Store counters | Redis Cluster | 8-16 shards |
| PostgreSQL | Config, audit logs | PostgreSQL | 1 master + replicas |
| Admin API | Update tier configs | REST API | Separate cluster |
| Metrics | Monitoring | Prometheus | Scrape rate limiter |
| Fallback | Graceful degradation | Local counters | Per server |

### Core Workflow

```mermaid
sequenceDiagram
    participant Client
    participant Middleware as Rate Limiter
    participant Redis
    participant API as Backend API
    participant Log as Logger

    Client->>Middleware: API Request + Key
    activate Middleware

    Middleware->>Middleware: Extract API Key / IP
    Middleware->>Middleware: Check whitelist
    alt Whitelisted
        Middleware->>API: Forward request
        deactivate Middleware
    else Normal user
        Middleware->>Middleware: Check blacklist
        alt Blacklisted
            Middleware-->>Client: 429 (Blocked)
        else Continue
            Middleware->>Redis: GET user:{api_key}:minute
            activate Redis
            Redis-->>Middleware: Current count (or nil)
            deactivate Redis

            Middleware->>Middleware: Lookup tier limits
            Middleware->>Middleware: Check: current >= limit?
            alt Over limit
                Middleware-->>Client: 429 (Rate limited)
                Middleware->>Log: Log rejection
            else Under limit
                Middleware->>Redis: INCR user:{api_key}:minute
                activate Redis
                Redis-->>Middleware: New count
                Redis->>Redis: Set EXPIRE (if new)
                deactivate Redis

                Middleware->>API: Forward request
                activate API
                API-->>Middleware: Response
                deactivate API

                Middleware->>Middleware: Build response headers
                Middleware->>Middleware: Add X-RateLimit-* headers
                Middleware-->>Client: 200 + headers
                deactivate Middleware

                Middleware->>Log: Log allowed request
            end
        end
    end
```

### Step-by-Step Workflow

**Rate Limit Check**:
1. Extract identifier from request (API key, user ID, or IP address)
2. Check if identifier in whitelist → allow immediately
3. Check if identifier in blacklist → reject (429)
4. Look up user's tier from Redis cache (or PostgreSQL if not cached)
5. Get current request count for minute window from Redis
6. Compare: current_count + 1 > limit?
7. If yes: return 429 with Retry-After header
8. If no: increment counter, allow request
9. Add rate limit status headers to response

**Counter Management**:
- Use Redis INCR for atomic increment
- Set TTL on key using EXPIRE (60s for minute, 3600s for hour)
- Counter auto-resets after TTL expires
- Prevent race conditions via atomic operations

**Scaling Across Servers**:
- All servers query same Redis (shared state)
- No synchronization needed (Redis handles consistency)
- Horizontal scaling: just add more servers

---

## 6. Deep Dive

### Component 1: Token Bucket Algorithm vs. Sliding Window vs. Fixed Window

**Challenge**: Choose optimal algorithm balancing accuracy, implementation, and performance

**Algorithm 1: Fixed Window Counter** (Simplest, Chosen)
```
Concept:
  - Divide time into fixed windows (e.g., 60s)
  - Count requests in current window
  - Window resets when time passes

Implementation:
  KEY: rate:user:{id}:{window_start_timestamp}
  VALUE: counter (INCR)
  EXPIRE: 60 seconds

Example:
  10:00:00 - 10:01:00: window 1 (limit 100)
  10:01:00 - 10:02:00: window 2 (limit 100)
  User sends 60 requests in window 1 (allowed)
  At 10:00:59, user sends 41 more (allowed, total 101 > 100)
  → Race condition: burst at window boundary

Accuracy: ⭐⭐ (allows burst at boundaries)
Latency: ⭐⭐⭐⭐⭐ (single Redis GET + INCR)
Memory: ⭐⭐⭐⭐ (minimal state)
```

**Algorithm 2: Token Bucket**
```
Concept:
  - Bucket has capacity N (e.g., 100 tokens)
  - Refill rate R tokens per second (e.g., 10/sec)
  - Each request costs 1 token
  - If bucket empty, reject request

Implementation:
  KEY: rate:user:{id}
  VALUE: {
    "tokens": 85,
    "last_refill": 1710681015
  }

On each request:
  1. Calculate time elapsed since last refill
  2. Add (time_elapsed × refill_rate) tokens
  3. Cap at bucket_capacity
  4. Deduct 1 token for request
  5. Update last_refill time

Example:
  Capacity: 100, Refill: 10/sec
  At 10:00:00: tokens = 100
  User sends 50 requests (tokens = 50)
  At 10:00:05: tokens += 10×5 = 100 (capped)
  User sends 90 requests (tokens = 10)
  User sends 1 more: rejected

Accuracy: ⭐⭐⭐⭐⭐ (smooth, no burst)
Latency: ⭐⭐⭐ (requires calculation)
Memory: ⭐⭐⭐ (stores timestamp + count)
```

**Algorithm 3: Sliding Window Log**
```
Concept:
  - Keep log of all request timestamps
  - For new request, count requests in last N seconds
  - If count >= limit, reject

Implementation:
  KEY: rate:user:{id}:log
  VALUE: Sorted Set of timestamps

  ZADD rate:user:{id}:log {now} {request_id}
  ZCOUNT rate:user:{id}:log {now-60} {now}
  If count >= limit: reject

Accuracy: ⭐⭐⭐⭐⭐ (perfect accuracy)
Latency: ⭐⭐ (ZADD + ZCOUNT: 2-5ms)
Memory: ⭐ (stores all timestamps: 100+ bytes per request)
```

**Trade-offs**:

| Aspect | Fixed Window | Token Bucket | Sliding Window |
|--------|-------------|-------------|----------------|
| **Accuracy** | ⭐⭐ (boundary burst) | ⭐⭐⭐⭐⭐ (smooth) | ⭐⭐⭐⭐⭐ (perfect) |
| **Latency** | <1ms | 1-2ms | 2-5ms |
| **Memory** | Minimal | Low | High |
| **Complexity** | Simple | Medium | Complex |
| **Bursty Patterns** | Possible | None | None |

**Chosen: Token Bucket** for balance of simplicity and accuracy.

### Component 2: Distributed Rate Limiting Across Multiple Servers

**Challenge**: Consistent rate limiting when requests routed to different servers

**Solution 1: Centralized Redis (Chosen)**
```
All servers share single Redis source of truth:

Server 1:
  GET rate:user:abc → 95 (from Redis)
  INCR rate:user:abc → 96

Server 2 (different request, same user):
  GET rate:user:abc → 96 (from Redis)
  INCR rate:user:abc → 97

Challenge: Redis becomes bottleneck
Solution: Partition users across Redis shards
  shard = hash(user_id) % num_shards
  Always query same shard for same user

Latency: Network RT (1-2ms) + Redis ops (1-2ms) = 2-5ms
Accuracy: 100% (atomic operations)
```

**Solution 2: Local Counters + Sync**
```
Each server maintains local cache:

Server 1:
  Local cache: {user_abc: 50}
  On request: increment local cache
  Every 5 seconds: sync with Redis
  On sync: Report 50, get global count from Redis

Problem: Out of sync between servers
Solution: Conservative approach
  - Allow request if (local_count + other_servers_count) < limit
  - Assume each of N servers has max (limit/N) requests
  - Always leave buffer for other servers

Trade-off: More conservative limits, less accurate
```

**Chosen: Centralized Redis with Sharding** for accuracy.

### Component 3: Graceful Degradation & Fallback

**Problem**: What if Redis is down?

**Graceful Degradation Strategy**:
```
Approach 1: Fail Open (Allow)
  - If Redis unavailable: allow all requests
  - Risk: no rate limiting, potential abuse
  - Use case: temporary outage (< 5 minutes)

Approach 2: Fail Closed (Block)
  - If Redis unavailable: block all requests
  - Risk: false service degradation
  - Use case: requires strict rate limiting

Approach 3: Local Fallback (Chosen)
  - If Redis unavailable: use local per-process counter
  - Accuracy: lower (each server tracks independently)
  - Availability: maintained
  - Coverage: ~99% (distributed, not 100%)

Implementation:
  if redis.is_healthy():
    use_redis_counter()
  else:
    use_local_counter()

  // Local counter
  local_counts[user_id] = (local_counts[user_id] or 0) + 1

  // Reset every minute
  if (time.now() - last_reset) > 60:
    local_counts.clear()
    last_reset = time.now()

Accuracy: Each server allows limit/num_servers per user
  - If limit = 1000, 10 servers: each allows ~100
  - Total: ~1000 (distributed accuracy)
```

---

## 7. Scalability & Performance

### Scaling Per Layer

#### Rate Limiter Servers
- **Current**: 10 servers handling 6000 RPS
- **RPS per server**: 600 RPS
- **CPU utilization**: ~30%
- **Scaling**: Add servers when CPU > 70% (new server: +600 RPS)

#### Redis Cluster
- **Sharding**: 8 shards (hash(user_id) % 8)
- **Each shard**: Master + 1 replica
- **Throughput per shard**: 50K ops/sec
- **Total capacity**: 8 × 50K = 400K ops/sec
- **Current usage**: ~6000 RPS (well within limits)

#### PostgreSQL Configuration DB
- **Read-only** (per-request tier lookup)
- **Cache in Redis**: tier config (1 minute TTL)
- **No writes** (low traffic)
- **Single instance**: sufficient

### Optimization Techniques

1. **Local Cache for Tier Config**: Cache user tier in process
   - Query PostgreSQL: 1x per hour per user
   - Query Redis tier:user:{id}:config
   - Fallback: cache in application memory
   - Reduces Redis lookups by 60%

2. **Batch Logging**: Accumulate rate limit events
   - Log to message queue asynchronously
   - Batch writes to PostgreSQL (every 5 seconds)
   - Reduces latency, maintains audit trail

3. **Connection Pooling**: Redis connection pool
   - 100-200 connections per server
   - Reuse connections (avoid handshake)
   - Reduces latency by 5-10%

4. **Pipelining**: Batch multiple Redis commands
   - Instead of: GET + INCR (2 round-trips)
   - Use: GETSET (1 round-trip + atomic)
   - Or: Lua script (multiple ops, 1 round-trip)

5. **Lazy Evaluation**: Skip limit checks for whitelisted users
   - Hash set lookup: O(1)
   - ~5% of requests whitelisted (save 5% latency)

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Cause | Detection | Recovery | Impact |
|----------|-------|-----------|----------|--------|
| **Redis Shard Down** | Hardware failure | Connection timeout (2s) | Failover to replica | Switch to local fallback |
| **PostgreSQL Unavailable** | Network issue | Timeout | Retry with cached config | Use cached tier info (might be stale) |
| **Rate Limiter Server Crash** | OOM / bug | LB health check | Restart + re-route | Requests rerouted to other servers |
| **Network Partition** | Split-brain | Multi-zone detection | Quorum decision | Local fallback activated |

### Durability & Availability

**Availability**:
- SLA: 99.9% (8.76 hours downtime/year)
- Graceful degradation: Rate limiting degrades, not fails
- Fallback: Local counters maintain ~99% availability
- Multi-zone: Survives 1 zone failure

**Redundancy**:
```
Redis:
  - 8 shards × 2 replicas = 16 instances
  - Any 1 failure: failover to replica
  - No data loss (in-memory with RDB persistence)

Rate Limiter Servers:
  - 10 servers, need 8 for 80% throughput
  - Graceful degradation: 60% throughput with 5 servers

Fallback:
  - Local counters work even if Redis down
  - Accuracy: ~99% (distributed enforcement)
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Alert | Tool |
|--------|--------|-------|------|
| **Rate Limiter Latency (p99)** | <10ms | >20ms | DataDog |
| **Redis Response Time (p99)** | <5ms | >10ms | Prometheus |
| **429 Response Rate** | <1% | >5% | DataDog |
| **Rate Limiter CPU** | <50% | >70% | Prometheus |
| **Redis Memory** | <50GB | >70GB | CloudWatch |
| **Cache Hit Ratio** | >95% | <85% | Prometheus |
| **Request Dropped (queue full)** | 0 | >0 | DataDog |

### Logging & Tracing

**Structured Logging**:
```json
{
  "timestamp": "2026-03-17T10:30:15.123Z",
  "event": "rate_limit_check",
  "user_id": "user_hash",
  "api_key": "api_key_hash",
  "tier": "premium",
  "limit": 1000,
  "current_count": 995,
  "allowed": true,
  "latency_ms": 8,
  "trace_id": "trace123"
}
```

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Pros | Cons | Alternative |
|----------|--------|------|------|-------------|
| **Algorithm** | Token Bucket | Smooth, accurate | Complexity | Fixed window (simple, bursty) |
| **Storage** | Redis | Fast, distributed | Memory-bound | PostgreSQL (durable, slower) |
| **Sharding** | Hash-based | Even distribution | Rebalancing complex | Range-based (easier rebalancing) |
| **Failover** | Local fallback | Maintains availability | Lower accuracy | Fail open (risky) / fail closed |
| **Multi-window** | All 3 (min/hour/day) | Comprehensive control | Extra lookups | Single window (simpler) |

---

## 11. Summary

This rate limiter design handles 6000 RPS with <10ms latency using a token bucket algorithm backed by Redis Cluster sharding (8 shards) for distributed, accurate rate limiting. Each server queries its respective Redis shard to atomically increment counters, enabling consistent enforcement across multiple servers. The system supports multiple rate limit windows (minute, hour, day) with per-tier customization (free/basic/premium), whitelist/blacklist, and configuration overrides. Graceful degradation with local per-process counters maintains ~99% availability even if Redis is unavailable. Audit logging to PostgreSQL enables compliance and analysis while async batching prevents latency impact.

---

## 12. References

- [Cloudflare Rate Limiting Best Practices](https://blog.cloudflare.com/rate-limiting-api-calls/)
- [Token Bucket Algorithm - Wikipedia](https://en.wikipedia.org/wiki/Token_bucket)
- [Redis INCR and Atomic Operations](https://redis.io/commands/incr)
- [Kong API Gateway - Rate Limiting Plugin](https://docs.konghq.com/hub/kong-inc/rate-limiting/)
- [AWS API Gateway Throttling](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-request-throttling.html)
- [System Design Interview - Rate Limiter](https://www.designgurus.io/course-play/grokking-system-design)
