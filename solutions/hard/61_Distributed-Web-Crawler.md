# System Design: Distributed Web Crawler

## 1. Requirements Clarification

### Functional Requirements (FRs)
1. **Crawl websites** - Visit URLs and download content (HTML, metadata)
2. **Extract links** - Parse HTML and find new URLs to crawl
3. **URL frontier management** - Efficiently queue URLs (billions)
4. **Politeness** - Respect robots.txt, rate limits, crawl delays
5. **Duplicate detection** - Don't crawl same URL twice
6. **Content storage** - Store downloaded pages for indexing
7. **Crawl metadata** - Track last crawl time, status, etag
8. **Recrawl stale content** - Periodically update outdated pages
9. **URL prioritization** - Crawl important pages first (PageRank)
10. **Multi-domain support** - Crawl across 1 billion+ domains

### Non-Functional Requirements (NFRs)
- **Throughput**: 10K pages/sec (100M pages/day)
- **Latency**: Average page fetch <1 second
- **Scalability**: Handle 1 billion+ URLs
- **Freshness**: Recrawl important pages daily
- **Politeness**: <1 request/sec per domain
- **Robustness**: Handle timeouts, errors gracefully
- **Storage**: Efficient storage of page content (compression)
- **Cost**: Minimize bandwidth (4-5TB/day @ $0.12/GB ≈ $600k/year)

### Out of Scope
- JavaScript rendering (headless browser)
- Machine learning for content classification
- Search result ranking algorithms
- User-facing search interface

---

## 2. Back-of-the-Envelope Estimation

### Scale Assumptions
| Metric | Value |
|--------|-------|
| Pages to crawl (target) | 100B (100 billion) |
| Crawl frequency (avg) | 7-30 days (refresh) |
| Pages crawled per day | 100M |
| Target throughput | 10K pages/sec |
| Avg page size (compressed) | 50 KB |
| Avg links per page | 50 |
| Unique domains | 1B |
| Concurrent crawlers | 1000 |

### Crawl Load Calculation
```
Daily crawl:
- 100M pages/day ÷ 86400 sec/day = 1157 pages/sec
- Peak (concentrated in high-traffic hours): 10K pages/sec
- With 50 concurrent crawlers: 10K ÷ 50 = 200 pages/sec per crawler

Page refresh cycle:
- Important pages (news, trending): 1 day
- Regular pages: 7 days
- Old pages: 30 days
- Mix: Average 14 days

Pages per day:
- Daily: 1B important pages ÷ 1 = 1B (not practical)
- Realistic: 100M pages/day across all priorities
```

### Network Bandwidth
```
Inbound (pages downloaded):
- 100M pages/day × 50 KB = 5 TB/day
- Peak: 10K pages/sec × 50 KB = 500 MB/sec
- Network: 500 MB/sec (manageable with 1 Gbps)

Outbound (HTTP requests):
- 100M requests/day × 2 KB (headers) = 200 GB/day
- Minimal compared to inbound

DNS lookups:
- 100M requests/day, ~30% new hosts = 30M DNS lookups
- At 10 lookups/sec per resolver: 3000 concurrent
- Local cache reduces: ~95% hit rate, only 1.5M uncached/day
```

### Storage Requirements
```
Page content (compressed):
- 100M pages/day × 50 KB = 5 TB/day
- 30-day retention: 5 TB × 30 = 150 TB
- Deduplication (mirrors, duplicates): Reduce by 20% → 120 TB
- Archive to cold storage: Move older data to Glacier

Crawl metadata:
- Per URL: {url, last_crawl_time, etag, status_code} ≈ 500 bytes
- 100B URLs × 500 bytes = 50 TB (metadata only)
- Total storage: 120 TB (pages) + 50 TB (metadata) = 170 TB
- Monthly cost: 170 TB × $0.02/GB/month ≈ $3400
```

### URL Frontier
```
Queue size:
- To crawl: 100M pages/day (at peak, 10K/sec)
- Concurrent holds: 10K pages/sec × 1 sec = 10K in flight
- Wait queue (politeness delay): 50K (1 req/sec per domain)
- Total queue: 100K URLs in memory

Memory footprint:
- Per URL: 2KB (full URL + metadata)
- 100K × 2KB = 200 MB (manageable in memory)

Persistent storage:
- Long-term frontier: 1B URLs to crawl
- Stored in distributed database (100 shards)
- Per shard: 10M URLs × 2KB = 20 GB
- Total: 100 × 20 GB = 2 TB
```

---

## 3. API Design

### Crawler API (Internal)

#### Submit URL for Crawling
```http
POST /api/v1/urls
Authorization: Bearer {crawler_token}
Content-Type: application/json

{
  "url": "https://example.com/page1",
  "priority": 8,          // 0-10 (10 = highest)
  "force_refresh": false,
  "crawl_depth": 1        // 1 = direct crawl, 2 = follow links
}

Response (202 Accepted):
{
  "url_id": "url-abc123",
  "status": "QUEUED",
  "estimated_crawl_time": "2026-03-17T09:15:00Z"
}
```

#### Get Crawl Status
```http
GET /api/v1/urls/{url_id}
Authorization: Bearer {crawler_token}

Response:
{
  "url_id": "url-abc123",
  "url": "https://example.com/page1",
  "status": "CRAWLED",     // QUEUED, CRAWLING, CRAWLED, FAILED
  "last_crawl_time": "2026-03-17T09:00:00Z",
  "http_status": 200,
  "content_hash": "abc123def456",
  "compressed_size": 51200,
  "links_found": 47,
  "next_crawl_time": "2026-03-24T09:00:00Z"
}
```

#### Batch Submit URLs
```http
POST /api/v1/urls/batch
Authorization: Bearer {crawler_token}
Content-Type: application/json

{
  "urls": [
    {"url": "https://example.com/page1", "priority": 9},
    {"url": "https://example.com/page2", "priority": 8}
  ]
}

Response (202):
{
  "queued_count": 2,
  "duplicate_count": 0,
  "invalid_count": 0
}
```

#### Get Frontier Statistics
```http
GET /api/v1/stats/frontier
Authorization: Bearer {crawler_token}

Response:
{
  "total_urls_in_frontier": 1000000000,
  "queued_for_crawl": 100000,
  "currently_crawling": 10000,
  "crawled_today": 100000000,
  "queue_depth_by_priority": {
    "10": 5000,
    "9": 10000,
    "8": 20000,
    "7": 30000
  },
  "estimated_completion": "2026-04-17T00:00:00Z"
}
```

#### Robots.txt Lookup
```http
GET /api/v1/robots/{domain}
Authorization: Bearer {crawler_token}

Response:
{
  "domain": "example.com",
  "fetch_time": "2026-03-17T08:00:00Z",
  "content": "User-agent: *\nDisallow: /admin/\nCrawl-delay: 2",
  "disallowed_paths": ["/admin/", "/private/"],
  "crawl_delay_sec": 2,
  "cache_valid_until": "2026-03-24T08:00:00Z"
}
```

### Crawler Worker API (Internal)

#### Request Work Unit
```http
GET /api/v1/crawlers/{crawler_id}/work
Authorization: Bearer {worker_token}

Response (200):
{
  "urls": [
    {
      "url": "https://example.com/page1",
      "domain": "example.com",
      "priority": 9,
      "last_crawl_time": "2026-03-10T09:00:00Z",
      "etag": "\"abc123\""
    },
    {
      "url": "https://example.org/article",
      "domain": "example.org",
      "priority": 8,
      "last_crawl_time": null,
      "etag": null
    }
  ],
  "batch_id": "batch-xyz789"
}

Response (204 No Content):
// No work available (all URLs crawled, waiting for refresh)
```

#### Submit Crawl Results
```http
POST /api/v1/crawlers/{crawler_id}/results
Authorization: Bearer {worker_token}
Content-Type: application/json

{
  "batch_id": "batch-xyz789",
  "results": [
    {
      "url": "https://example.com/page1",
      "status_code": 200,
      "content_hash": "abc123def456",
      "compressed_content": "{gzip data}",
      "headers": {
        "content-type": "text/html",
        "etag": "\"new-hash\""
      },
      "links": [
        "https://example.com/page2",
        "https://example.com/page3",
        "https://external.com/linked"
      ],
      "fetch_time_ms": 850,
      "error": null
    },
    {
      "url": "https://example.org/article",
      "status_code": 404,
      "fetch_time_ms": 250,
      "error": "Not Found"
    }
  ]
}

Response (200):
{
  "accepted": 2,
  "next_batch_id": "batch-abc456"
}
```

---

## 4. Data Model / Schema Design

### Database Schema (Distributed)

#### URLs Frontier (Sharded by domain)
```sql
CREATE TABLE url_frontier (
  url_id BIGINT PRIMARY KEY,
  url VARCHAR(4096) NOT NULL,
  domain VARCHAR(255) NOT NULL,
  priority INT DEFAULT 5,  -- 0-10
  status VARCHAR(32),      -- PENDING, CRAWLED, FAILED, SKIPPED
  last_crawl_time TIMESTAMP,
  next_crawl_time TIMESTAMP,
  crawl_count INT DEFAULT 0,
  error_count INT DEFAULT 0,

  UNIQUE(url),
  INDEX idx_domain_next_crawl (domain, next_crawl_time),
  INDEX idx_priority_next_crawl (priority DESC, next_crawl_time),
  INDEX idx_status (status)
);

-- Sharded by: hash(domain) % 100 shards
-- Each shard handles: ~10B URLs / 100 = 100M URLs
```

#### Page Content (Sharded by URL hash)
```sql
CREATE TABLE page_content (
  content_id BIGINT PRIMARY KEY,
  url_id BIGINT NOT NULL,
  url VARCHAR(4096) NOT NULL,
  content_hash VARCHAR(64) NOT NULL,
  compressed_content BYTEA,  -- gzip compressed
  content_size_original INT,
  content_size_compressed INT,
  http_status INT,
  content_type VARCHAR(128),
  crawl_time TIMESTAMP,
  headers JSONB,

  FOREIGN KEY (url_id) REFERENCES url_frontier(url_id),
  INDEX idx_url_id (url_id),
  INDEX idx_content_hash (content_hash),
  INDEX idx_crawl_time (crawl_time DESC)
);

-- Sharded by: hash(url) % 100 shards
-- Retention: 30 days (cold storage after)
```

#### URL Metadata
```sql
CREATE TABLE url_metadata (
  url_id BIGINT PRIMARY KEY,
  url VARCHAR(4096) NOT NULL,
  domain VARCHAR(255) NOT NULL,
  etag VARCHAR(256),
  last_modified TIMESTAMP,
  content_length INT,
  status_code INT,
  is_canonical BOOLEAN DEFAULT true,  -- Duplicate detection
  canonical_url VARCHAR(4096),
  links_count INT,
  crawl_attempt_count INT,
  last_error VARCHAR(256),

  FOREIGN KEY (url_id) REFERENCES url_frontier(url_id),
  UNIQUE(url),
  INDEX idx_domain_etag (domain, etag),
  INDEX idx_canonical (is_canonical)
);
```

#### Domain Metadata (For politeness)
```sql
CREATE TABLE domain_metadata (
  domain VARCHAR(255) PRIMARY KEY,
  robots_txt_content TEXT,
  robots_txt_updated TIMESTAMP,
  crawl_delay_sec INT DEFAULT 1,
  user_agent_rules JSONB,
  average_page_latency_ms INT,
  consecutive_errors INT,
  is_blocked BOOLEAN DEFAULT false,
  block_reason VARCHAR(256),

  INDEX idx_robots_updated (robots_txt_updated)
);
```

#### Link Graph (For PageRank calculation)
```sql
CREATE TABLE link_graph (
  source_url_id BIGINT NOT NULL,
  target_url_id BIGINT NOT NULL,
  link_text VARCHAR(512),
  link_type VARCHAR(32),  -- internal, external, redirect
  updated_at TIMESTAMP,

  PRIMARY KEY (source_url_id, target_url_id),
  FOREIGN KEY (source_url_id) REFERENCES url_frontier(url_id),
  FOREIGN KEY (target_url_id) REFERENCES url_frontier(url_id),
  INDEX idx_target (target_url_id)
);
```

### Cache Layer (Redis)

```
Hot data:
- Domain robots.txt: TTL 24 hours
  Key: "robots:example.com" → Content
- Domain crawl delay: TTL 1 hour
  Key: "delay:example.com" → 2 sec
- URL content hash: TTL 7 days
  Key: "hash:url:abc123" → "def456hash"
- Recent crawl time: TTL 1 day
  Key: "crawled:url:abc123" → 1710675000

Bloom filter for duplicate detection:
- Set: "urls_crawled" → 100B bits (12.5 GB)
- Probabilistic: 0.1% false positive rate
- Allows fast duplicate check without DB query
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────────────┐
│                    URL Sources                                  │
│  [Seed URLs, Link Extraction, Sitemaps, Search Engines]        │
└────┬──────────────────────────────────────────────────────────┬─┘
     │                                                            │
┌────v──────────────────────────────────────────────────────────v─┐
│                    URL Frontier Manager                          │
│  [Priority Queue, Deduplication, Politeness]                    │
│                                                                 │
│  ┌────────────────────────────────────────────────────────────┐│
│  │ Frontier Shards (100 shards by domain)                     ││
│  │ - Shard 0: Domains a-c (100M URLs each)                    ││
│  │ - Shard 1: Domains d-f (100M URLs each)                    ││
│  │ - ...                                                       ││
│  │ - Shard 99: Domains z-* (100M URLs each)                   ││
│  │                                                             ││
│  │ Each shard:                                                ││
│  │   1. Priority queue (by priority + last_crawl_time)        ││
│  │   2. Politeness queue (FIFO per domain)                    ││
│  │   3. Duplicate filter (Bloom filter + DB check)            ││
│  └────────────────────────────────────────────────────────────┘│
│                                                                 │
│  ┌────────────────────────────────────────────────────────────┐│
│  │ Work Scheduler                                              ││
│  │ - Dequeue by priority                                      ││
│  │ - Check politeness constraints                             ││
│  │ - Assign to crawler workers                                ││
│  │ - Track last access time per domain                        ││
│  └────────────────────────────────────────────────────────────┘│
└────┬──────────────────────────────────────────────────────────┬─┘
     │                                                            │
┌────v──────────────────────────────────────────────────────────v─┐
│            Distributed Crawler Workers (1000+)                  │
│  [Kubernetes Pods or Distributed Machines]                      │
│                                                                 │
│  Worker 1: Download page → Parse HTML → Extract links          │
│  Worker 2: Download page → Parse HTML → Extract links          │
│  ...                                                             │
│  Worker 1000: Download page → Parse HTML → Extract links       │
│                                                                 │
│  Per-worker:                                                    │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │ HTTP Client (connection pooling, timeouts)              │  │
│  │ - Max 10 concurrent requests per worker                 │  │
│  │ - Request timeout: 10 seconds                           │  │
│  │ - Connection timeout: 5 seconds                         │  │
│  │ - Retry failed requests: Up to 3 times                  │  │
│  ├─────────────────────────────────────────────────────────┤  │
│  │ HTML Parser (extract links)                             │  │
│  │ - Parse HTML5                                           │  │
│  │ - Extract <a href>, redirects, canonical               │  │
│  │ - Normalize URLs (resolve relative, strip fragments)    │  │
│  │ - Filter (robots.txt, duplicates)                       │  │
│  ├─────────────────────────────────────────────────────────┤  │
│  │ DNS Resolver (with caching)                             │  │
│  │ - Local cache: 10K entries (1 hour TTL)                 │  │
│  │ - Fallback to public resolver on miss                   │  │
│  │ - Timeout: 2 seconds                                    │  │
│  └─────────────────────────────────────────────────────────┘  │
└────┬──────────────────────────────────────────────────────────┬─┘
     │                                                            │
┌────v──────────────────────────────────────────────────────────v─┐
│              Content Storage & Processing                        │
│  ┌────────────────────────────────────────────────────────────┐│
│  │ Content Deduplication                                      ││
│  │ - Hash content (SHA256)                                    ││
│  │ - Check bloom filter (in-memory)                           ││
│  │ - Only store if new                                        ││
│  │ - Saves 20% storage                                        ││
│  └────────────────────────────────────────────────────────────┘│
│  ┌────────────────────────────────────────────────────────────┐│
│  │ Page Content Database (100 shards)                         ││
│  │ - Compressed storage (gzip, 10:1 ratio)                    ││
│  │ - 30-day hot storage (fast access)                         ││
│  │ - Older: Move to cold storage (S3/Glacier)                 ││
│  └────────────────────────────────────────────────────────────┘│
│  ┌────────────────────────────────────────────────────────────┐│
│  │ Link Extraction & Graph Updates                            ││
│  │ - Extract links from HTML                                  ││
│  │ - Normalize URLs                                           ││
│  │ - Enqueue to frontier                                      ││
│  │ - Update link graph (for PageRank)                         ││
│  └────────────────────────────────────────────────────────────┘│
└────┬──────────────────────────────────────────────────────────┬─┘
     │                                                            │
┌────v──────────────────────────────────────────────────────────v─┐
│             Background Jobs & Maintenance                        │
│  ┌────────────────────────────────────────────────────────────┐│
│  │ Robots.txt Updater (daily)                                 ││
│  │ - Refresh robots.txt for domains                           ││
│  │ - Update crawl-delay, disallow-paths                       ││
│  │ - Cache for 24 hours                                       ││
│  └────────────────────────────────────────────────────────────┘│
│  ┌────────────────────────────────────────────────────────────┐│
│  │ PageRank Calculator (weekly)                               ││
│  │ - Compute importance scores                                ││
│  │ - Adjust crawl priority based on score                     ││
│  │ - Identify trending topics                                 ││
│  └────────────────────────────────────────────────────────────┘│
│  ┌────────────────────────────────────────────────────────────┐│
│  │ URL Deduplication Cleaner (hourly)                         ││
│  │ - Find duplicate URLs                                      ││
│  │ - Mark canonical vs duplicate                              ││
│  │ - Consolidate crawl history                                ││
│  └────────────────────────────────────────────────────────────┘│
│  ┌────────────────────────────────────────────────────────────┐│
│  │ Old Data Archival (daily)                                  ││
│  │ - Move pages older than 30 days to cold storage             ││
│  │ - Compress further (brotli)                                ││
│  │ - Keep metadata in hot DB                                  ││
│  └────────────────────────────────────────────────────────────┘│
└────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                 Observability & Monitoring                       │
│  [Prometheus, Grafana] [ElasticSearch Logs] [Jaeger Tracing]   │
└─────────────────────────────────────────────────────────────────┘
```

### Component Description Table

| Component | Responsibility | Technology | Latency |
|-----------|-----------------|------------|---------|
| URL Frontier | Queue & prioritize URLs | Distributed DB + Redis | <1ms |
| Work Scheduler | Assign work to crawlers | Go/Python | <10ms |
| HTTP Client | Fetch pages | Go net/http | 500-1500ms |
| HTML Parser | Extract links | HtmlParser (C) | 10-100ms |
| Deduplicator | Detect duplicates | Bloom filter + DB | <1ms |
| Content Store | Store pages | Distributed DB | <10ms |
| Link Graph | Track relationships | GraphDB (Neo4j/proprietary) | <5ms |
| Politeness Checker | Enforce rate limits | In-memory state | <1ms |

### Core Workflow: Crawl & Extract

```mermaid
sequenceDiagram
    participant Frontier as URL Frontier
    participant Scheduler as Work Scheduler
    participant Crawler as Crawler Worker
    participant DNS as DNS Resolver
    participant Web as Web Server
    participant Parser as HTML Parser
    participant Dedup as Deduplicator
    participant Storage as Content Store
    participant LinkGraph as Link Graph

    Scheduler->>Frontier: Request work unit (10 URLs)
    Frontier->>Frontier: Check politeness (1 req/sec per domain)
    Frontier->>Frontier: Select top priority URLs
    Frontier-->>Scheduler: Return 10 URLs with metadata

    Scheduler->>Crawler: Assign work (batch_id, URLs)
    Crawler-->>Scheduler: Acknowledged

    par Parallel fetches (10 concurrent)
        Crawler->>DNS: Resolve example.com
        DNS-->>Crawler: 93.184.216.34

        Crawler->>Web: GET https://example.com/page1 HTTP/1.1
        Web-->>Crawler: 200 OK (HTML content)

        Note over Crawler: Timeout: 10 sec, Retries: 3
    end

    Crawler->>Crawler: Check HTTP status (200 OK)
    Crawler->>Crawler: Check content-type (text/html)

    Crawler->>Parser: Parse HTML
    Parser->>Parser: Extract <a href> tags
    Parser->>Parser: Extract <link rel=canonical>
    Parser->>Parser: Extract <meta> tags
    Parser->>Parser: Normalize URLs (resolve relative)
    Parser-->>Crawler: Links found: 50

    Crawler->>Dedup: Check duplicates (50 new URLs)
    Dedup->>Dedup: Bloom filter check (fast, probabilistic)
    Dedup->>Dedup: Verify in DB (canonical URL check)
    Dedup-->>Crawler: 48 new, 2 duplicates

    Crawler->>Storage: Store content
    Storage->>Storage: Compress (gzip)
    Storage->>Storage: Calculate hash (SHA256)
    Storage-->>Crawler: Stored (content_id=xyz)

    Crawler->>LinkGraph: Update links
    LinkGraph->>LinkGraph: Add edges (source → target)
    LinkGraph-->>Crawler: Updated

    Crawler->>Frontier: Submit new URLs (48)
    Frontier->>Frontier: Check robots.txt (cached)
    Frontier->>Frontier: Update priority (lower for external)
    Frontier->>Frontier: Enqueue (politeness: sorted by domain)
    Frontier-->>Crawler: Enqueued

    Crawler->>Crawler: Prepare batch results

    Crawler->>Scheduler: Submit results
    Scheduler->>Frontier: Update crawl metadata
    Frontier->>Frontier: Mark URLs as CRAWLED
    Frontier->>Frontier: Schedule re-crawl (next_crawl_time = now + refresh_interval)
    Frontier-->>Scheduler: Confirmed

    Scheduler-->>Crawler: Confirmed, next_batch_id=abc456

    Note over Crawler: Crawl complete: 10 URLs, 50 new links, 850ms total
```

### Step-by-Step Workflow

1. **URL Frontier Management**: Prioritized queue of 100B URLs
   - Frontier sharded by domain (100 shards)
   - Each shard maintains: Priority queue + Politeness queue

2. **Work Scheduling**: Scheduler selects 10 URLs per crawler batch
   - Respects politeness: Max 1 request/sec per domain
   - Prioritizes: High priority + stale content (refresh needed)
   - Deduplicates: Don't crawl same URL twice

3. **DNS Resolution**: Resolve hostname to IP
   - Local cache (10K entries, 1 hour TTL)
   - Timeout: 2 seconds
   - Fallback to public resolver

4. **HTTP Fetch**: Download page content
   - Timeout: 10 seconds
   - Retry: Up to 3 times
   - Connection pooling (reduce overhead)
   - Follow redirects (up to 3)

5. **HTML Parsing**: Extract links from content
   - Parse HTML5 (handle malformed HTML)
   - Extract `<a href>` tags
   - Extract `<link rel=canonical>` (for deduplication)
   - Normalize URLs (resolve relative, strip fragments)

6. **Duplicate Detection**: Check if URL already crawled
   - Bloom filter check (fast, O(1))
   - False positive rate: 0.1%
   - Verify in DB (canonical URL resolution)
   - Only store new content

7. **Content Storage**: Persist page content
   - Compress (gzip, 10:1 ratio)
   - Calculate hash (SHA256) for deduplication
   - Store metadata (etag, last-modified)
   - Sharded by URL hash (100 shards)

8. **Link Graph Update**: Record relationships
   - Add edges: source_url → target_urls
   - Used for PageRank calculation
   - Identifies important pages

9. **Re-enqueue**: Add new URLs to frontier
   - Check robots.txt (cached)
   - Assign priority (external = lower)
   - Enqueue with politeness delay
   - Respect crawl-delay from robots.txt

10. **Recrawl Scheduling**: Mark URLs for refresh
    - Important pages: 1 day
    - Regular pages: 7 days
    - Old pages: 30 days
    - next_crawl_time = now + refresh_interval

---

## 6. Deep Dive

### Component 1: URL Frontier & Politeness

**Challenge**: Queue 100B URLs efficiently while respecting politeness constraints (max 1 request/sec per domain).

**Design Details**:
```
URL Frontier architecture:

Problem: If we queue all URLs globally and sort by priority,
we'd violate politeness for popular domains.

Example:
- Priority queue: [cnn.com, bbc.com, cnn.com, reddit.com, cnn.com, ...]
- Process sequentially: cnn.com gets 3 requests in 1 second (violates!)

Solution: Domain-based sharding with politeness queues

Structure:

Frontier Shard 0 (domains: a-c):
  Domain: apple.com
    ├─ Politeness queue (FIFO): [url1, url2, url3]
    ├─ Last access time: 1710675000
    ├─ Crawl delay: 2 sec (from robots.txt)
    ├─ Status: Ready (can crawl)

  Domain: bbc.com
    ├─ Politeness queue (FIFO): [url1, url2]
    ├─ Last access time: 1710675005
    ├─ Crawl delay: 1 sec
    ├─ Status: Waiting (next crawl allowed at time=6)

  Domain: cnn.com
    ├─ Politeness queue (FIFO): [url1, url2, url3, url4]
    ├─ Last access time: 1710675002
    ├─ Crawl delay: 1 sec
    ├─ Status: Waiting (next crawl allowed at time=3)

Work scheduling algorithm:

```
def get_next_work_batch(shard, crawlers_available=10):
  batch = []
  current_time = now()

  for domain in shard.domains:
    if domain.status == "WAITING":
      if current_time >= domain.next_crawl_time:
        domain.status = "READY"
      else:
        continue  // Skip, must wait

    if domain.status == "READY" and len(batch) < crawlers_available:
      url = domain.queue.dequeue()  // FIFO
      batch.append((domain, url))
      domain.last_access_time = current_time
      domain.status = "WAITING"
      domain.next_crawl_time = current_time + domain.crawl_delay

  return batch
```

Example execution:

t=1710675000 (now):
  apple.com: Ready (last access 0s ago, delay=2s → next at t+2s)
  bbc.com: Ready (last access 5s ago, delay=1s → next at t+0s)
  cnn.com: Waiting (last access 2s ago, delay=1s → next at t+1s)

Schedule:
  1. apple.com: Crawl url1, set next_crawl=t+2s
  2. bbc.com: Crawl url1, set next_crawl=t+1s
  → Return 2 URLs (respects politeness)

t=1710675001 (next):
  apple.com: Waiting (next_crawl=t+2s, current=t+1s)
  bbc.com: Ready (next_crawl=t+1s, current=t+1s)
  cnn.com: Ready (next_crawl=t+3s, current=t+1s... wait, error)

Fix: cnn.com last_access=t+2s, so next_crawl=t+3s
  cnn.com: Waiting (next_crawl=t+3s, current=t+1s)

Schedule:
  1. bbc.com: Crawl url2, set next_crawl=t+2s
  2. ... (other domains)

Efficiency:
- Respects politeness: Max 1 request per domain per crawl_delay
- Parallelism: Multiple domains crawled simultaneously
- Utilization: Keep all crawlers busy (different domains)

Robots.txt parsing:

robots.txt content:
  User-agent: *
  Disallow: /admin/
  Disallow: /private/
  Crawl-delay: 2
  Request-rate: 30/60  (30 requests per 60 seconds)

Parsed:
  disallowed_paths: ["/admin/", "/private/"]
  crawl_delay: 2 sec
  request_rate: 30/60 = 1 req/2 sec

Use crawl_delay OR request_rate (whichever is stricter):
  crawl_delay: 2 sec = 1 req/2 sec
  request_rate: 1 req/2 sec
  → Both same, use 2 sec delay

Caching robots.txt:

Before each URL crawl, check robots.txt:
  - Local cache (Redis): TTL 24 hours
  - If expired: Fetch fresh robots.txt
  - Cost: 1 request per domain per day

Example:
  t=0: Crawl apple.com/page1
       Fetch robots.txt (miss)
       Cache for 24 hours
  t=3600: Crawl apple.com/page2
          robots.txt cache hit (free)
  t=86400: Crawl apple.com/page3
           robots.txt cache expired
           Fetch fresh robots.txt
```

**Trade-offs**:

| Aspect | Option A: Global Priority | Option B: Domain Sharding ← | Option C: Weighted Lottery |
|--------|---|---|---|
| **Politeness** | Violated (bursty) | Perfect (1 req/sec) | Approximate |
| **Throughput** | High (but unfair) | Lower per domain | Medium |
| **Fairness** | Unfair (popular biased) | Fair (equal treatment) | Biased |
| **Implementation** | Simple | Medium | Complex |
| **Cache efficiency** | Low (many domains) | High (few active) | Medium |

**S3 Reality** (Google Googlebot): Uses **Option B (Domain Sharding)** for fairness and politeness.

---

### Component 2: Content Deduplication & Storage

**Challenge**: Store 100M pages/day (5 TB/day) efficiently. Identify and discard duplicates.

**Design Details**:
```
Deduplication strategy:

Problem: Many URLs have identical or near-identical content
- Mirrors: example.com vs www.example.com (same content)
- Multi-platform: Desktop vs mobile (different HTML, same meaning)
- Canonical URLs: Page accessible via multiple URLs, only one is "canonical"
- Boilerplate: Navigation, footer, ads (same across many pages)

Solution 1: Content hash deduplication

Algorithm:
1. Download page
2. Normalize content (remove dynamic elements)
3. Calculate hash (SHA256)
4. Check if hash seen before:
   - If yes: Link to existing content (don't duplicate)
   - If no: Store new content

Example:
  Page 1: https://example.com/article
    Content: "Breaking news: XYZ happens"
    Hash: abc123def456

  Page 2: https://example.com/article?utm=campaign
    Content: Same as Page 1 (UTM param ignored)
    Hash: abc123def456 (match!)
    Action: Don't store, link to Page 1

  Page 3: https://m.example.com/article
    Content: "Breaking news: XYZ happens" (simplified for mobile)
    Hash: xyz789abc456 (different, boilerplate stripped)
    Action: Store separately (different meaningful content)

Bloom filter for fast detection:

Bloom filter: Probabilistic data structure
- Memory: 100B URLs × 1 bit/URL = 12.5 GB
- False positive rate: 0.1% (acceptable)
- Lookup: O(k) where k=hash functions (typically 5-10)

Usage:
1. Check Bloom filter: Is hash_seen?
   - Result: "Maybe yes" (if yes in filter)
   - Result: "Definitely no" (if not in filter)
   - Cost: <1µs

2. If "Maybe yes": Query database to verify
   - Cost: ~10ms (one DB lookup)

3. If "Definitely no": Definitely new, store immediately
   - Cost: Savings from skipping DB query

Efficiency:
- 99% of lookups: Bloom hit (hit cache, skip DB)
- 1% of lookups: Bloom miss (query DB to verify)
- False positive: 0.1% need extra DB check

Storage savings:
- Without dedup: 100M pages × 50 KB = 5 TB/day
- With dedup: 95% new, 5% duplicates → 4.75 TB/day
- Savings: 250 GB/day × 30 days = 7.5 TB/month

Solution 2: Canonical URL resolution

robots.txt and page headers:
- rel=canonical: Page identifies "official" version

Example:
  Page 1: https://example.com/article?page=1&sort=date
    <link rel=canonical href="https://example.com/article">
    Canonical: https://example.com/article

  Page 2: https://example.com/article
    <link rel=canonical href="https://example.com/article">
    Canonical: https://example.com/article

Both pages map to same canonical URL
→ Only crawl canonical, skip duplicates

Implementation:
  url_metadata.is_canonical: true/false
  url_metadata.canonical_url: "https://example.com/article"

  When crawling:
    1. Check if URL is canonical
    2. If not: Find canonical URL
    3. If canonical already crawled: Skip current URL
    4. If canonical not crawled: Crawl canonical, mark current as duplicate

Solution 3: Near-duplicate detection (advanced)

Problem: Slightly different pages detected as unique
- Content partially changes: "Updated 2026-03-17"
- Ads vary: Different ad networks

Solution: Shingling
- Break page into shingles (small overlapping fragments)
- Compare similarity (Jaccard index)
- If similarity > 90%: Likely duplicate

Implementation:
- Expensive (CPU-intensive)
- Run asynchronously (batch job)
- Only for high-value pages (news, trending)

Storage architecture:

Sharded by URL hash (not domain):
  Shard 0: URLs 0, 100, 200, ...
  Shard 1: URLs 1, 101, 201, ...
  ...
  Shard 99: URLs 99, 199, 299, ...

Per shard:
  - 100M URLs × 50 KB = 5 TB
  - Compressed: 500 GB
  - 30-day retention: 500 GB × 30 = 15 TB hot
  - After 30 days: Move to Glacier (cold storage)

Deduplication during storage:
  1. Calculate hash of content
  2. Check Bloom filter (fast)
  3. Query DB if needed
  4. If new: Compress and store
  5. If duplicate: Store reference only

Database schema:

```sql
CREATE TABLE page_content (
  content_id BIGINT PRIMARY KEY,
  url_id BIGINT NOT NULL,
  url VARCHAR(4096),
  content_hash VARCHAR(64),
  compressed_content BYTEA,  -- Only if original, null if duplicate
  content_size_original INT,
  content_size_compressed INT,
  is_duplicate BOOLEAN,
  original_content_id BIGINT,  -- If duplicate, points to original

  INDEX idx_content_hash (content_hash),
  INDEX idx_url_hash (url)
);
```

Cost calculation:

Without dedup:
  5 TB/day × $0.02/GB/month = $3000/month

With dedup:
  4.75 TB/day × $0.02/GB/month = $2850/month
  Savings: $150/month = $1800/year
  Plus faster crawling (skip duplicate downloads)
```

**Trade-offs**:

| Aspect | Exact Hash | Canonical URL | Shingling (Similarity) |
|--------|---|---|---|
| **Accuracy** | Perfect | Good | Approximate (false positives) |
| **Complexity** | Low | Medium | High (CPU-intensive) |
| **Speed** | O(1) | O(1) | O(n) (content length) |
| **Dedup rate** | 5-10% | 10-15% | 15-25% |
| **Best for** | Most pages | e-commerce | News/trending |

---

### Component 3: Crawl Priority & PageRank

**Challenge**: Crawl 100B URLs, but only have capacity for 100M/day. Prioritize important pages.

**Design Details**:
```
Priority calculation:

Simple approach: Static priority
  - News sites: priority=10
  - E-commerce: priority=8
  - Blogs: priority=5
  - Personal sites: priority=2

Problem: Doesn't adapt to trending content
- Breaking news: Suddenly important
- Seasonal trends: Holiday shopping increases value

Dynamic approach: PageRank + freshness

PageRank algorithm:
  Ranks pages by importance (Brin-Page, 1998)

  Principle: Page is important if other important pages link to it

  Calculation:
  PR(A) = (1-d)/N + d × (PR(T1)/C(T1) + PR(T2)/C(T2) + ... + PR(Tn)/C(Tn))

  Where:
  - d = damping factor (0.85)
  - N = total pages
  - T1, T2, ... = pages linking to A
  - C(Ti) = number of outlinks from Ti

  Example:
  PageA: 3 inlinks from: PageB (PR=0.5), PageC (PR=1.0), PageD (PR=0.3)
  PageB: 2 outlinks
  PageC: 1 outlink
  PageD: 3 outlinks

  PR(A) = 0.15 + 0.85 × (0.5/2 + 1.0/1 + 0.3/3)
        = 0.15 + 0.85 × (0.25 + 1.0 + 0.1)
        = 0.15 + 0.85 × 1.35
        = 0.15 + 1.1475
        = 1.2975

Crawl priority = PageRank × Freshness decay

Freshness decay:
  days_since_crawl = (now - last_crawl_time) / 86400
  staleness_factor = 1 + log(days_since_crawl) / log(30)

  If last crawled 1 day ago: staleness = 1 + log(1)/log(30) = 1.0
  If last crawled 30 days ago: staleness = 1 + log(30)/log(30) = 2.0

  Crawl priority = PageRank × staleness_factor

Combined priority:

priority = (PageRank × Freshness_decay) + (Category_priority)

Calculation interval:
- PageRank: Weekly (computationally expensive)
- Crawl frequency: Daily

Implementation:

Weekly PageRank job:
1. Read entire link graph (100B URLs × 50 links = 5T edges)
2. Run iterative algorithm (20 iterations)
3. Store new PR scores in database
4. Each crawler uses updated scores in priority queue

Practical optimization (stream-based):
  Instead of full graph:
  1. Maintain moving average of PageRank
  2. Update incrementally as pages are crawled
  3. Faster convergence (daily updates)

Example crawl schedule:

Tier 1 (Daily crawl):
  - CNN, BBC, Reuters (news)
  - PageRank > 5.0, Staleness > 1.5
  - Examples: 10K pages
  - Crawl time: ~1 hour

Tier 2 (Every 3 days):
  - Medium-traffic sites
  - PageRank 2.0-5.0, Staleness > 1.2
  - Examples: 100K pages
  - Crawl time: ~10 hours

Tier 3 (Every 7 days):
  - Regular sites
  - PageRank 0.5-2.0, Staleness > 1.0
  - Examples: 1M pages
  - Crawl time: ~100 hours

Tier 4 (Every 30 days):
  - Low-traffic sites
  - PageRank < 0.5
  - Examples: 10M pages
  - Crawl time: ~1000 hours

Total: 10K + 100K + 1M + 10M = 11.1M pages
  But crawler capacity: 100M/day = 100M × 7 = 700M/week
  So actually crawl 700M/week across all tiers

  Practical distribution:
  - Tier 1: Crawl all (10K)
  - Tier 2: Crawl 50K (50% of 100K)
  - Tier 3: Crawl 500K (50% of 1M)
  - Tier 4: Crawl 5M (50% of 10M)
  - Other: Crawl 94M (fill remaining capacity)
  - Total: 99.56M ≈ 100M pages/day

Seed selection (initial crawling):

How to find 100B URLs to crawl?

Sources:
1. Open Directory Project (DMOZ): 4M sites
2. Web archives: Millions of URLs
3. User submissions: New sites
4. Link extraction: Discovered from crawling
5. Sitemaps: robots.txt points to sitemap.xml
6. Search engine query logs: Trending searches

Priority for discovery:
1. Well-known sites (Google, Wikipedia, etc.)
2. News sites (updated frequently)
3. E-commerce sites (product catalog)
4. User-generated (Reddit, Medium, etc.)
5. Lesser-known (specialty blogs, archives)

Continuous discovery:
- Monitor new domain registrations (whois)
- Track social media links (Twitter trends)
- Check search query volumes
- Identify trending topics
```

**Trade-offs**:

| Aspect | Static Priority | Simple PageRank | Stream PageRank |
|--------|---|---|---|
| **Accuracy** | Poor (outdated) | Good (accurate) | Good (almost) |
| **Computation** | O(1) | O(N log N) weekly | O(1) continuous |
| **Adaptation time** | Never | 1 week | Daily |
| **Trending detection** | No | Lagged 1 week | Near real-time |
| **Cost** | Cheap | Expensive (weekly) | Medium (incremental) |

---

## 7. Scalability & Performance

### Scaling Per Layer

#### HTTP Fetching (10K pages/sec)
```
Challenge: Download 10K pages/sec (500 MB/sec)

Scaling strategy:
1. Crawler worker pool: 1000 workers
   - Each worker: 10 concurrent connections
   - Total: 10K connections in parallel

2. Per worker resource:
   - 2 CPU cores (HTTP I/O bound)
   - 512 MB RAM (connection buffers)
   - Deployed on Kubernetes (auto-scale)

3. Connection optimization:
   - Connection pooling: Reuse TCP connections
   - Keep-alive: HTTP/1.1 persistent connections
   - Reduces 3-way handshake overhead (50% improvement)

4. Network bandwidth:
   - Peak: 10K pages/sec × 50 KB = 500 MB/sec
   - Available: 10 Gbps = 1250 MB/sec (sufficient)
   - Geographic distribution: 3 locations (US, EU, APAC)

5. Error recovery:
   - Timeout: 10 seconds per page
   - Retry: 3 attempts with exponential backoff
   - If all fail: Mark as FAILED, re-try later

Latency optimization:
- Connection: 50ms
- DNS: 10ms (cached locally)
- HTTP request: 20ms
- Download: 300-500ms (network + server)
- Total: 380-580ms average

P99 latency: 1-2 seconds (slow servers, retries)
```

#### URL Frontier (Deduplication at scale)
```
Challenge: Deduplicate 100B URLs with 100M new URLs/day

Approach:
1. Bloom filter (in-memory):
   - 100B URLs × 1 bit = 12.5 GB
   - Lookup: O(1), <1µs

2. Database (persistent):
   - 100B URLs × 500 bytes metadata = 50 TB
   - Sharded: 100 shards × 500 GB = 50 TB total
   - Query: <10ms (with index)

3. Two-level check:
   - Bloom filter: Fast pre-check (99.9% no)
   - Database: Verify (if yes in Bloom)

Throughput:
- 100M new URLs/day ÷ 86400 = 1157 URLs/sec
- Check latency: 1 Bloom check (1µs) + 1% DB query (10ms)
- Effective latency: ~0.1ms per URL
```

#### Content Storage (5 TB/day)
```
Challenge: Store 100M pages/day × 50 KB = 5 TB/day

Scaling strategy:
1. Sharding: 100 shards by URL hash
   - Each shard: 50 GB/day = 1.5 TB/month
   - Replication: 3x (durability)
   - Total per shard: 4.5 TB/month

2. Compression:
   - gzip: 10:1 ratio (500 GB/day)
   - Brotli (better): 15:1 ratio (330 GB/day)
   - Storage: 330 GB/day × 30 = 10 TB/month

3. Database write throughput:
   - 100M inserts/day ÷ 86400 = 1157 inserts/sec
   - Batch writes: 1000 per transaction
   - Effective: ~1 insert/ms per shard
   - 100 shards: 100 inserts/ms total

4. Retention policy:
   - Hot (30 days): Fast SSD storage
   - Warm (3 months): HDD storage
   - Cold (2+ years): Archive (Glacier)

Cost calculation:
- Hot storage (SSD): 10 TB/month × $0.15/GB = $1500/month
- Warm storage (HDD): 100 TB × $0.05/GB = $5000/month
- Cold storage (Glacier): 2 TB/month × $0.004/GB = $8/month
- Total: ~$6500/month for storage
```

### Performance Optimizations

```
1. DNS caching:
   - Local cache: 10K entries (1 hour TTL)
   - Reduces DNS queries by 95%
   - Latency: 0.1ms vs 100ms (1000x improvement)

2. HTTP connection pooling:
   - Reuse TCP connections
   - Reduces handshake overhead
   - 50% improvement in page fetch time

3. Content deduplication:
   - Skip downloading duplicate URLs
   - Saves 5-10% bandwidth

4. Link extraction parallelization:
   - Parse HTML while downloading next page
   - Overlap I/O with CPU
   - 20% speed improvement

5. Robots.txt caching:
   - Cache for 24 hours
   - Reduces per-domain checks
   - 99% cache hit rate

6. URL normalization:
   - Pre-process URLs (strip fragments, sort params)
   - Reduces canonical URL checking overhead
   - 30% faster deduplication

7. Batch processing:
   - Process URLs in batches (1000 per batch)
   - Reduce per-item overhead
   - 20% throughput improvement
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Recovery

| Failure Type | Detection | Impact | Recovery |
|---|---|---|---|
| **Crawler worker crash** | Heartbeat timeout (10s) | 10 URLs lost (re-queued) | Restart worker, reassign URLs |
| **Network timeout** | HTTP request timeout (10s) | Page not downloaded | Retry 3 times, mark as FAILED |
| **DNS failure** | DNS lookup timeout (2s) | Cannot resolve domain | Fallback to public DNS, retry |
| **Database shard down** | Connection errors | Cannot store pages | Failover to replica, async sync |
| **Frontier shard overload** | Queue latency >1s | Work scheduling slow | Scale up shard, redistribute load |
| **Robots.txt fetch fails** | HTTP error on robots.txt | Assume no restrictions | Use conservative defaults |
| **Disk full on storage node** | Free space <10% | Cannot store pages | Add new storage node, rebalance |
| **Bad link extraction** | Invalid URLs generated | Frontier poisoned | Validate extracted URLs, skip bad |

### Data Durability & Availability

```
Durability model:

Page content:
- Replicated: 3 copies (3 different storage nodes)
- Durability: 11 nines (99.999999999%)
- RPO: 0 (fully replicated before ACK)

URL metadata:
- PostgreSQL with streaming replication
- Primary + 2 standby replicas
- Durability: 11 nines
- RPO: <1 second

Availability:
- Crawler workers: 99.9% uptime
  (1 crash per worker per week acceptable)
- Frontier shards: 99.99% (quorum replication)
- Content storage: 99.99% (3 replicas)
- Overall: 99.95% (compound availability)

Recovery time objectives:

Worker crash: RTO <10 minutes
- Heartbeat timeout: 10 seconds
- Re-queue URLs: 1 minute
- Restart worker: 5 minutes

Shard failure: RTO <5 minutes
- Detect: 10 seconds (connection error)
- Failover: 30 seconds (switch to replica)
- Rebuild: Async (background job)

Page loss: RTO indefinite (re-crawl)
- RPO: <1 day (daily snapshots)
- Can re-download pages from internet (URLs still exist)
```

---

## 9. Monitoring & Observability

### Key Metrics Table

| Metric | Type | Alert Threshold | Tool |
|--------|------|---|---|
| **Crawl Throughput (pages/sec)** | Gauge | <8000 | Prometheus |
| **Average Page Fetch Latency** | Histogram | >1500ms | Prometheus |
| **Crawl Success Rate** | Counter | <95% | Prometheus |
| **DNS Resolution Latency** | Histogram | >100ms | Prometheus |
| **Frontier Queue Depth** | Gauge | >10M | Prometheus |
| **URL Deduplication Rate** | Gauge | <5% | Prometheus |
| **Storage Write Latency** | Histogram | >50ms | Prometheus |
| **Content Storage Used** | Gauge | >80% capacity | Prometheus |
| **Crawler Worker Utilization** | Gauge | <30% (underutilized) | Prometheus |
| **Domain Politeness Violations** | Counter | >0 | Prometheus |
| **PageRank Computation Time** | Histogram | >4 hours | Prometheus |
| **Robots.txt Cache Hit Rate** | Gauge | <90% | Prometheus |

### Logging & Tracing

```
Crawl logs (structured):

{
  "timestamp": "2026-03-17T09:00:00.123Z",
  "crawler_id": "crawler-42",
  "url": "https://example.com/page",
  "domain": "example.com",
  "http_status": 200,
  "fetch_time_ms": 850,
  "content_size_bytes": 51200,
  "links_found": 47,
  "is_duplicate": false,
  "error": null
}

Log pipeline:
Crawler → Kafka → ElasticSearch

Retention:
- Hot: Last 7 days
- Warm: Last 90 days
- Cold: Archived (2+ years for compliance)

Distributed tracing:

Trace path (crawl):
  Frontier → DNS → HTTP → Parser → Storage

Spans:
  1. frontier-lookup (10ms)
  2. dns-resolve (10ms)
  3. http-fetch (850ms)
  4. html-parse (50ms)
  5. dedup-check (1ms)
  6. storage-write (5ms)
  Total: 926ms

Tool: Jaeger
Sampling: 1% of pages, 100% of failures
```

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Option A | Option B (Chosen) | Option C |
|----------|----------|---|---|
| **Frontier Organization** | Global priority queue | Domain sharding (polite) ← | Hierarchical (complex) |
| **Deduplication** | No dedup (wasteful) | Content hash + Canonical ← | Shingling (expensive) |
| **Crawl Priority** | Static priority | PageRank + Freshness ← | Trending algorithms |
| **Robots.txt** | Ignore (unethical) | Cache 24 hours ← | Real-time fetch (slow) |
| **Storage** | No compression | gzip (10:1) ← | Brotli (slower to encode) |
| **Scaling** | Single machine | Distributed workers ← | Cloud functions (expensive) |
| **Content Keep** | All forever (expensive) | 30-day hot + archive ← | Keep last 10 only (risky) |

**Key Trade-off Rationales**:

1. **Domain Sharding for Politeness**:
   - Sharding respects crawl_delay per domain
   - Global queue would violate politeness (spam)
   - Trade-off: Slightly lower throughput (different domains)

2. **Content Hash + Canonical**:
   - Hashing catches exact duplicates (fast)
   - Canonical resolves URL variants (correct)
   - Shingling for near-duplicates not worth complexity

3. **PageRank + Freshness**:
   - PageRank identifies important pages
   - Freshness decay prioritizes stale content
   - Static priority too simplistic

4. **Robots.txt Caching**:
   - 24-hour cache: 1 fetch per domain per day
   - Real-time would require 100M robots.txt fetches/day (slow)
   - Conservative defaults acceptable if cache expires

5. **gzip Compression**:
   - 10:1 ratio: 5 TB → 500 GB/day
   - Brotli slightly better but slower to encode
   - gzip sweet spot for speed/compression

---

## 11. Summary

Distributed web crawlers require separating concerns into URL frontier management (respecting politeness via domain sharding), HTTP fetching (1000+ parallel workers), and content deduplication (bloom filters + content hashing). The frontier uses domain-based politeness queues to enforce <1 request/sec per domain while maintaining 10K pages/sec throughput.

Scale is achieved through geographic distribution of crawlers (US, EU, APAC), intelligent caching (robots.txt, DNS, content hashes), and compression (10:1 gzip). Priority is dynamically calculated via PageRank (importance) and freshness decay (staleness), ensuring important pages are crawled daily while less-important pages refresh weekly.

Deduplication via content hashing saves 5-10% bandwidth; canonical URL resolution handles URL variants; and tiered storage (hot SSD → warm HDD → cold archive) manages 150TB of page content. The architecture scales to crawl 100M pages/day across 1B URLs while respecting website policies and maintaining <1 second average page fetch latency.

Production implementations (Google Googlebot, Common Crawl, Scrapy Cluster) demonstrate this design's viability at internet scale, discovering and indexing billions of documents daily.

---

## 12. References

- **Designing Data-Intensive Applications** - Kleppmann, Chapter 10-11 (distributed systems): https://dataintensive.net/
- **Google Web Search Indexing Architecture** (OSDI 2010): https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/41666.pdf
- **Common Crawl** (open-source crawler): https://commoncrawl.org/
- **Scrapy** (Python web crawler framework): https://scrapy.org/
- **Heritrix** (IA crawler, open-source): https://github.com/internetarchive/heritrix3
- **The Anatomy of a Large-Scale Hypertextual Web Search Engine** (PageRank paper): https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/11161.pdf
- **A Few Useful Things to Know about Machine Learning** (Bloom filters section): https://homes.cs.washington.edu/~pedrod/papers/cacm12.pdf
- **Politeness in Web Crawling** (Best practices): https://en.wikipedia.org/wiki/Web_crawler#Politeness
