# System Design: CDN (Content Delivery Network)

## 1. Requirements Clarification

### Functional Requirements (FRs)
- Cache and deliver static content (HTML, CSS, JS, images, videos)
- Serve content from geographically distributed edge nodes (PoPs)
- Support TTL (time-to-live) based cache invalidation
- Purge/invalidate specific content on demand
- Support streaming (video, audio, large files)
- Compress content (gzip, brotli) for bandwidth savings
- Custom headers and security policies
- Geoblocking and access control
- Real-time performance monitoring and reporting
- Origin fallback (if edge fails, get from origin)

### Non-Functional Requirements (NFRs)
- Latency: <100ms for 95% of requests (globally)
- Availability: 99.99%
- Throughput: 100 Tbps aggregate (all PoPs)
- Support 1B+ requests/day
- 95% cache hit ratio
- Data durability: no content loss
- Support 1000+ origin servers
- Zero single points of failure

### Out of Scope
- DDoS mitigation (separate WAF/security service)
- Advanced analytics and insights
- Custom video transcoding
- Real-time communication (WebSocket streaming)
- Machine learning-based optimization

---

## 2. Back-of-the-Envelope Estimation

### Scale
- **Daily requests**: 1B requests/day
- **Average object size**: 100KB
- **Peak RPS**: 1B / 86400s × 3 (peak factor) = **~35K RPS**
- **Concurrent users**: 100M

### Storage
- **Daily content**: 1B × 100KB = **100PB per day**
- **Cache retention**: 7 days = **700PB (if caching all)**
- **Practical**: Only cache top 20% (80/20 rule)
- **Effective cache**: 700PB × 20% = **140PB**
- **With replication (2x)**: 280PB

### Bandwidth
- **Outgoing**: 35K RPS × 100KB = **3.5 Tbps**
- **Incoming** (origin updates): 35K / 100 × 100KB = 35 Gbps
- **Network capacity**: Need 4+ Tbps to handle peak

### Number of PoPs (Points of Presence)
- **Target latency**: <100ms from any user
- **Coverage**: Major cities worldwide (~200+ cities)
- **PoPs needed**: 200-500 edge nodes
- **Servers per PoP**: 10-100 (depending on traffic)
- **Total servers**: 50K-100K edge servers

---

## 3. API Design

### REST Endpoints

#### GET /content/file.js (Serve Cached Content)
```
Request:
  GET /content/file.js
  Host: cdn.example.com
  User-Agent: Mozilla/5.0...

Response (Cache Hit):
  HTTP 200 OK
  Cache-Control: public, max-age=31536000  (1 year)
  Content-Encoding: gzip
  Content-Length: 50000
  X-Cache: HIT from edge-sjc-1
  X-Cache-Age: 86400  (seconds since cached)
  ETag: "abc123def"
  Age: 86400  (HTTP cache header)

  [gzipped content body]

Response (Cache Miss + Origin Fetch):
  HTTP 200 OK
  Via: 1.1 edge-sjc-1
  X-Cache: MISS
  X-Origin-Cache: HIT  (if origin has cache)

  [content body]
```

#### PUT /api/purge (Invalidate Cache)
```
Request:
  PUT /api/purge
  Authorization: Bearer {api_key}
  {
    "paths": ["/images/logo.png", "/css/style.css"],
    "tags": ["homepage"],  // Purge all files tagged "homepage"
    "purge_all": false
  }

Response:
  HTTP 200 OK
  {
    "status": "success",
    "purge_id": "purge_12345",
    "invalidated_files": 2,
    "propagation_time": "2-5 minutes"
  }
```

#### GET /api/stats (Analytics)
```
Request:
  GET /api/stats?start_date=2026-03-10&end_date=2026-03-17
  Authorization: Bearer {api_key}

Response:
  HTTP 200 OK
  {
    "period": {
      "start": "2026-03-10T00:00:00Z",
      "end": "2026-03-17T23:59:59Z"
    },
    "metrics": {
      "total_requests": 7000000000,
      "cache_hit_ratio": 0.94,
      "bandwidth_served": "700PB",
      "bandwidth_from_origin": "42PB",
      "top_files": [
        {
          "path": "/images/banner.jpg",
          "requests": 500000000,
          "bandwidth": "50PB",
          "cache_hit_ratio": 0.98
        }
      ],
      "top_countries": [
        {"country": "US", "requests": 3500000000},
        {"country": "CN", "requests": 2100000000}
      ]
    }
  }
```

---

## 4. Data Model / Schema Design

### In-Memory Cache (Per Edge Server)

**Cache Structure**:
```
Cache Entry:
  {
    "key": "/images/logo.png",
    "content": <binary blob>,
    "content_hash": "abc123def",
    "size_bytes": 50000,
    "created_at": 1710681015,
    "expires_at": 1710767415,  (TTL-based)
    "last_accessed": 1710681015,
    "access_count": 5000,
    "origin_header_etag": "\"xyz789\"",
    "origin_header_cache_control": "max-age=31536000",
    "compression": "gzip",
    "compressed_size": 12000
  }

Metadata (Tracking):
  {
    "total_size": 47000000000,  (47GB)
    "max_size": 50000000000,  (50GB per PoP)
    "eviction_policy": "LRU",
    "hit_count": 950000000,
    "miss_count": 50000000,
    "hit_ratio": 0.95
  }
```

### PostgreSQL (Central Control Plane)

```sql
CREATE TABLE cdn_origins (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  hostname VARCHAR(255) UNIQUE NOT NULL,
  ip_address INET NOT NULL,
  port INT DEFAULT 80,
  health_status VARCHAR(20) DEFAULT 'healthy',
  max_connections INT DEFAULT 1000,
  weight INT DEFAULT 100,
  created_at TIMESTAMP DEFAULT now()
);

CREATE TABLE cache_policies (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  pattern VARCHAR(500) NOT NULL,  -- regex: /images/*, /api/*
  ttl_seconds BIGINT NOT NULL,
  compress BOOLEAN DEFAULT TRUE,
  gzip_level INT DEFAULT 6,
  cache_type VARCHAR(20) DEFAULT 'public',  -- public, private, bypass
  geo_restrictions TEXT,  -- JSON: allowed_countries, blocked_ips
  created_at TIMESTAMP DEFAULT now()
);

CREATE TABLE purge_requests (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id),
  path_pattern TEXT,
  tag TEXT,
  status VARCHAR(20) DEFAULT 'pending',  -- pending, processing, completed
  created_at TIMESTAMP NOT NULL,
  completed_at TIMESTAMP,
  INDEX idx_status_created (status, created_at DESC)
);

CREATE TABLE cdn_analytics (
  id BIGSERIAL PRIMARY KEY,
  date DATE NOT NULL,
  pop_id VARCHAR(50),
  path VARCHAR(500),
  requests BIGINT,
  bandwidth_bytes BIGINT,
  cache_hit_count BIGINT,
  cache_miss_count BIGINT,
  response_time_ms FLOAT,
  INDEX idx_date_pop (date, pop_id),
  PARTITION BY RANGE (date)  -- Monthly partitions
);
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────┐
│           Global DNS (GeoDNS)                           │
│ Resolves user to nearest PoP based on location          │
└────────┬──────────────────────────────────────────────┬─┘
         │                                              │
    ┌────▼──────┐  ┌──────────┐  ┌──────────┐  ┌──────▼──────┐
    │ PoP-SJC   │  │ PoP-NYC  │  │ PoP-LON  │  │ PoP-SYD     │
    │(US-West) │  │(US-East) │  │(Europe)  │  │(Australia)  │
    │           │  │          │  │          │  │             │
    ├─ Edge-1  │  ├─ Edge-1  │  ├─ Edge-1  │  ├─ Edge-1     │
    ├─ Edge-2  │  ├─ Edge-2  │  ├─ Edge-2  │  ├─ Edge-2     │
    ├─ Cache   │  ├─ Cache   │  ├─ Cache   │  ├─ Cache      │
    └────┬──────┘  └────┬─────┘  └────┬─────┘  └────┬────────┘
         │              │             │             │
         └──────────────┴─────────────┴─────────────┘
                        │
                    ┌───▼──────┐
                    │ Control  │
                    │ Plane    │
                    │ (Master) │
                    └───┬──────┘
                        │
         ┌──────────────┼──────────────┐
         │              │              │
    ┌────▼──┐      ┌────▼───┐    ┌───▼────┐
    │Origin │      │Analytics   │Monitoring
    │Servers│      │Database    │/Alerting
    └────────┘    └─────────┘   └────────┘
```

### Component Table

| Component | Purpose | Technology | Scaling |
|-----------|---------|-----------|---------|
| GeoDNS | Route users to nearest PoP | Route53 / Akamai DNS | Anycast routing |
| Edge Servers | Cache content | Nginx / Varnish / custom | 10-100 per PoP |
| Cache Store | Store content in memory + disk | Redis / local filesystem | LRU eviction |
| Origin Servers | Source of truth | Customer's infrastructure | Auto-scale per load |
| Control Plane | Config, purge, monitoring | Kubernetes / custom | Central management |
| Analytics DB | Traffic data aggregation | ClickHouse / TimescaleDB | Time-series |
| Purge Service | Invalidate cache | Message queue + workers | Async processing |

### Core Workflow

```mermaid
sequenceDiagram
    participant User as User (global)
    participant DNS as GeoDNS
    participant Edge as Edge Server
    participant Cache as Local Cache
    participant Origin as Origin Server
    participant Analytics as Analytics

    User->>DNS: Resolve cdn.example.com
    activate DNS
    DNS->>DNS: Geo-locate user IP
    DNS-->>User: IP of nearest PoP (e.g., edge-sjc-1)
    deactivate DNS

    User->>Edge: GET /images/logo.png
    activate Edge

    Edge->>Cache: Check cache
    activate Cache
    alt Cache HIT (94% of requests)
        Cache-->>Edge: Return cached content
        deactivate Cache
        Edge->>Edge: Add X-Cache: HIT header
        Edge-->>User: 200 OK + cached content (~10ms)
        deactivate Edge
    else Cache MISS
        deactivate Cache
        Edge->>Edge: Check cache policy for TTL
        Edge->>Origin: GET /images/logo.png (with If-None-Match)
        activate Origin
        alt Origin returns 304 Not Modified
            Origin-->>Edge: 304 (content unchanged)
            Edge->>Cache: Update expiry only
            Edge-->>User: 200 OK + cached content
        else Origin returns 200
            Origin-->>Edge: 200 + new content + Cache-Control
            deactivate Origin
            Edge->>Cache: Store new content + TTL
            activate Cache
            Cache-->>Edge: Stored
            deactivate Cache
            Edge->>Edge: Compress content (gzip)
            Edge-->>User: 200 OK + content (~100ms)
        end
        deactivate Edge
    end

    Edge->>Analytics: Log request (async)
    activate Analytics
    Analytics-->>Edge: Acknowledged
    deactivate Analytics
```

### Step-by-Step Workflow

**Content Delivery (Cache Hit)**:
1. User requests file (GET /images/logo.png)
2. DNS resolver geo-locates user, returns nearest edge server
3. User connects to edge server
4. Edge checks local cache (in-memory hash table)
5. Cache hit: found + not expired
6. Return cached content with X-Cache: HIT header
7. Log request asynchronously
8. Total latency: ~10-50ms (depends on distance to PoP)

**Content Delivery (Cache Miss)**:
1. File not in cache or expired
2. Edge server checks cache policy (TTL, patterns)
3. Fetch from origin server
4. Origin returns 304 Not Modified (if ETag matches)
   - OR returns 200 with new content
5. Store in local cache with TTL
6. Compress content (gzip/brotli)
7. Return to user
8. Latency: ~100-500ms (depends on origin distance)

**Cache Invalidation**:
1. Content owner calls PUT /api/purge with path or tag
2. Purge service queues invalidation request
3. Workers propagate to all PoPs (200+ nodes)
4. Each PoP deletes matching entries from cache
5. Next request to invalidated content fetches from origin
6. Propagation time: 2-5 minutes

**TTL Management**:
- Cache-Control headers from origin determine TTL
- If origin says max-age=31536000 (1 year): cache 1 year
- If no header: use default policy (e.g., 1 hour)
- LRU eviction: if cache full, evict least recently used

---

## 6. Deep Dive

### Component 1: Cache Hit Ratio Optimization

**Challenge**: Achieve >95% cache hit ratio with 1B daily requests

**Strategies**:

```
1. Tiered Caching:
   - Browser cache (HTTP headers)
   - Edge cache (CDN PoPs)
   - Mid-tier cache (regional)
   - Origin cache (local)

   Request path:
   Browser (1-30 days) → Edge (1-7 days) → Origin (1-24 hours)

   Hit ratio breakdown:
   - Browser: 70% (client-side)
   - Edge: 95% (what we control)
   - Origin: 80% (database caching)

2. Smart Cache Invalidation:
   - Don't invalidate everything on new version
   - Use versioned URLs: /images/logo-v2.png
   - Stale-while-revalidate: serve stale, fetch background
   - 304 Not Modified: use ETag to check if really changed

3. Hot Object Detection:
   - Track access patterns
   - Files with >1000 requests/hour: keep in cache
   - Files with <10 requests/month: evict aggressively

4. Compression:
   - Pre-compress assets (gzip, brotli)
   - 50-80% size reduction
   - Increases cache capacity (same storage, more items)
   - Bandwidth savings: 10 Tbps → 2 Tbps

5. Segmentation:
   - Split large files (videos) into chunks
   - Cache each segment independently
   - User seeking to 50% doesn't need to fetch full video
   - Hit ratio improvement: 10-20%
```

**Trade-offs**:

| Strategy | Hit Ratio | Complexity | Latency | Data Freshness |
|----------|-----------|-----------|---------|-----------------|
| **Long TTL** | 98% | Low | Low (all cached) | Stale (hours) |
| **Short TTL** | 80% | Low | Higher (more origin) | Fresh (minutes) |
| **Versioned URLs** | 99% | Medium | Low | Opt-in (explicit) |
| **Stale-while-revalidate** | 99% | High | Low | Eventually fresh |
| **Compression** | 99% | Medium | Slightly higher (decompression) | Same |

### Component 2: PoP Selection & Geographic Routing

**Problem**: Route users to best PoP (lowest latency)

**Solution: GeoDNS + Anycast**
```
GeoDNS Approach:
  1. User DNS query to cdn.example.com
  2. DNS server geo-locates user IP
  3. Returns nearest PoP IP based on geography
  4. Client connects to that PoP

  Accuracy: City-level (~99%)
  Latency: Sub-millisecond decision
  Fallback: If PoP down, return 2nd nearest

Anycast Approach:
  1. All PoPs advertise same IP (203.0.113.1)
  2. BGP routing directs packets to nearest PoP
  3. No DNS change needed
  4. Automatic failover (packet loss routed to next)

  Accuracy: Network path-based (99.9%)
  Latency: Sub-millisecond (no DNS lookup)
  Complex: Requires BGP expertise

Implementation (Chosen):
  - Primary: GeoDNS (simplicity)
  - Fallback: Second-nearest PoP (redundancy)
  - Monitoring: Latency to each PoP (active checks)
  - Adjustment: Update DNS if PoP becomes unhealthy
```

### Component 3: Purge Propagation & Stale Content

**Problem**: Invalidating content at 200+ PoPs takes time

**Solution: Eventual Consistency with Optimizations**
```
Fast Purge:
  1. Purge request received at control plane
  2. Immediately add to "purge log" (Redis)
  3. Return 200 to user (appears instant)
  4. Worker threads propagate to PoPs async

  Propagation:
  - First 10 PoPs: direct API calls (parallel)
  - Remaining: message queue (retry on failure)
  - Timeline: 2-5 minutes all PoPs

  Stale Serving:
  - During propagation window: some PoPs serve old content
  - Solution: Include "soft" TTL in purge
    - Hard TTL: cache until explicitly expired
    - Soft TTL: serve but mark stale
    - Revalidate: fetch from origin every hour

  Example:
  {
    "purge_id": "p123",
    "paths": ["/api/data.json"],
    "ttl_seconds": 3600,  -- Soft expire in 1 hour
    "immediate_expiry": true  -- Hard expire now
  }

  Trade-off:
  - Immediate expiry: some users get 100ms delay (refetch)
  - Soft expiry: some users get stale content (eventual consistency)
```

---

## 7. Scalability & Performance

### Scaling Per Layer

#### Edge Servers (Per PoP)
- **Current**: 10-50 servers per PoP, 200 PoPs = 2K-10K total
- **Throughput per server**: 10-50 Gbps (depends on hardware)
- **Scalability**: Add more servers to heavily-used PoPs
- **Auto-scaling**: Monitor PoP CPU/bandwidth, add servers if >70%

#### Cache Storage
- **Per PoP**: 50-500 GB (hot content only)
- **Memory + SSD**: Mix for latency/capacity
- **Eviction**: LRU when full
- **Replication**: Some PoPs replicate from neighbors (reduce origin load)

#### Origin Servers
- **Throughput per origin**: 10-100 Gbps (depending on size)
- **Bottleneck**: Often the origin (not the CDN)
- **Optimization**: CDN shields origin via caching
- **Expected**: 5-10% requests reach origin (95%+ cache hit)

### Optimization Techniques

1. **Object Caching at Edge**:
   - Pre-warm cache with popular objects
   - Push top 20% of content to PoPs automatically
   - Reduces first-request latency for new users

2. **Compression Strategies**:
   - Brotli (better than gzip, slower to compress)
   - Pre-compressed assets on origin (save CPU at edge)
   - Compression level tuning (level 6: balance speed/ratio)

3. **HTTP/2 Server Push**:
   - Push critical resources (CSS, JS) with main page
   - Client doesn't need separate requests
   - Latency savings: 100-200ms per resource

4. **Regional Caches**:
   - Tier 1 (Edge): Closest to users, small cache
   - Tier 2 (Regional): Aggregates from multiple PoPs
   - Tier 3 (Central): Aggregates from regions
   - Reduce origin load via multi-tier

5. **Persistent Connections**:
   - Keep connections open to origin
   - Reuse for multiple object fetches
   - Reduce handshake overhead

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Cause | Detection | Recovery | Impact |
|----------|-------|-----------|----------|--------|
| **Cache Server Down** | Hardware failure | Heartbeat timeout (5s) | Request rerouted to backup | ~1-5% requests slower (fallback) |
| **Origin Unreachable** | Network issue | Timeout on request | Use stale cache + return 503 | Stale content served (~1-2 hours old) |
| **Entire PoP Down** | Data center failure | Multiple server failures | GeoDNS routes to next nearest | Latency increase (100-200ms farther) |
| **Purge Service Fails** | Bug / overload | Queue size spike | Manual retry via API | Cache invalidation delayed (hours) |
| **Storage Disk Full** | Uncontrolled growth | Monitoring alert | LRU eviction, manual cleanup | Content evicted, miss ratio spikes |

### High Availability

**Redundancy**:
```
Per PoP:
  - 10-50 edge servers (any 1-2 failures tolerable)
  - Multiple cache servers (distribute load)
  - Upstream ISP connections (2+ carriers)

Across PoPs:
  - 200+ PoPs (lose 1 = reroute to next)
  - Each PoP independent (no shared single point)
  - If region fails: auto-route globally

Origin:
  - CDN shields origin (95% cache hits)
  - Origin failure: serve stale content from edge
  - Stale TTL: 24-72 hours (acceptable for most content)
```

**Durability**:
- Cache is ephemeral (not persistent)
- Origin is source of truth
- No data loss (cache is best-effort)
- SLA: Cache availability 99.99%, origin owns durability

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Alert | Tool |
|--------|--------|-------|------|
| **Cache Hit Ratio** | >95% | <90% | Prometheus |
| **Request Latency (p99)** | <100ms | >200ms | DataDog |
| **Origin Hit Latency** | <500ms | >1000ms | CloudWatch |
| **Bandwidth (Gbps)** | Monitor trend | Spike >20% | Prometheus |
| **PoP Availability** | >99.99% | <99.9% | Pagerduty |
| **Cache Eviction Rate** | <5% | >10% | Custom |
| **Purge Propagation Time** | <5 min | >10 min | Custom |

### Logging & Tracing

**Real-time Metrics** (per PoP, per second):
```json
{
  "timestamp": "2026-03-17T10:30:15Z",
  "pop_id": "edge-sjc-1",
  "requests_total": 15000,
  "requests_cache_hit": 14250,
  "requests_cache_miss": 750,
  "bandwidth_served_gbps": 8.5,
  "bandwidth_from_origin_gbps": 0.4,
  "avg_response_time_ms": 35,
  "p99_response_time_ms": 120,
  "status_2xx": 14900,
  "status_304": 50,
  "status_5xx": 50
}
```

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Pros | Cons | Alternative |
|----------|--------|------|------|-------------|
| **Cache TTL** | Origin-driven (Cache-Control) | Flexible, owner control | Wrong TTLs hurt hit ratio | Fixed TTL per type |
| **Purge Strategy** | Async propagation (2-5 min) | Instant response, non-blocking | Stale content possible | Sync wait (slow, blocking) |
| **Compression** | Brotli + gzip | High ratio (80%), wide support | CPU intensive | Only gzip (simpler) |
| **Caching Tiers** | 3-tier (edge/regional/central) | Hits origin 5%, scalable | Complex management | Single tier (simple, high origin load) |
| **Redundancy** | Active-active across PoPs | No failover latency | Consistency challenges | Active-passive (simpler) |
| **Storage** | RAM + SSD mix | Low latency + capacity | Cost | RAM only (expensive) |

---

## 11. Summary

This CDN design serves 1B+ daily requests with <100ms latency to users globally using 200+ geographically distributed PoPs, each with 10-50 edge servers caching hot content. GeoDNS routes users to the nearest PoP based on geo-location, with Anycast backup for failover. The architecture achieves >95% cache hit ratio through intelligent TTL management (respecting origin Cache-Control headers), pre-compression (gzip/brotli for 80% reduction), and multi-tier caching (edge → regional → central). Async cache purge propagation ensures instant invalidation while maintaining availability, with eventual consistency across PoPs within 2-5 minutes. Graceful degradation during origin outages maintains service by serving stale content (24-72 hour TTL), protecting origin servers which only see 5-10% of requests.

---

## 12. References

- [Cloudflare CDN Architecture](https://blog.cloudflare.com/how-cloudflare-runs-pingora-in-production/)
- [Akamai Edge Computing Platform](https://www.akamai.com/us/en/cdn/)
- [AWS CloudFront Documentation](https://docs.aws.amazon.com/cloudfront/)
- [GeoDNS Routing - Route53](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)
- [HTTP Caching - RFC 7234](https://tools.ietf.org/html/rfc7234)
- [Varnish Cache Documentation](https://varnish-cache.org/docs/)
- [Design of a CDN System](https://www.designgurus.io/course-play/grokking-system-design)
- [Limelight Networks CDN Architecture](https://www.limelight.com/cdn/)
