# Web Crawler System Design

## 1. Requirements Clarification

### Functional Requirements
- Crawl web pages at massive scale (billions of URLs)
- Follow robots.txt and respect rate limits
- Extract and parse HTML content
- Extract links for further crawling
- Handle different content types (HTML, PDF, images)
- Support incremental crawling (update existing pages)
- Handle redirects and canonicalization
- Extract metadata (title, description, headers)
- Detect and remove duplicate content
- Support politeness policies (crawl delays)

### Non-Functional Requirements
- Crawl 600+ billion unique URLs (1.2T indexed)
- Crawl 100-200K pages per second
- Crawl depth: Up to 5-10 hops from seed URLs
- Page freshness: Re-crawl popular pages every 24 hours
- Availability: 99.95% (mostly non-critical)
- Latency per page: <5 seconds (socket timeout)
- Handle 500+ languages
- Support incremental crawling (efficient updates)
- Respect server resources (politeness)
- Detect spam and low-quality content

### Out of Scope
- JavaScript rendering (headless browser)
- Machine learning for content classification
- Duplicate detection (handled separately)
- Indexing pipeline (after crawling)
- Anti-bot evasion
- Deep web crawling (private databases)

---

## 2. Back-of-the-Envelope Estimation

### Scale Calculations
```
Total URLs to crawl: 1.2 trillion
Unique URLs currently known: 600 billion
URLs crawled per day: 50 billion (to cover known URLs in 12 days)
Crawl rate: 50B / (24 × 3600) = ~579K pages/second

Target crawl rate: 200K pages/second (for efficiency)
At 200K pages/sec: Cover 600B known URLs in 24-25 days

Estimated new URLs discovered: 1% of crawled = 5B new URLs/day

Crawl distribution:
- High priority: 10B pages/day (news, social media)
- Medium priority: 20B pages/day (dynamic content)
- Low priority: 20B pages/day (archives, legacy)
```

### Storage Estimation
```
Raw crawled pages:
- 600B pages × 100KB average = 60EB
- Compressed (3:1): 20EB for compressed storage
- Replicated: 20EB × 2 = 40EB total

Intermediate data:
- URLs to crawl: 600B × 100 bytes = 60GB
- Crawl queue: 100 million × 1KB = 100GB
- Duplicate URL hashes: 600B × 8 bytes = 4.8TB

Metadata:
- Page metadata: 600B × 2KB (title, desc, links) = 1.2PB
- Link graph: 600B docs × 100 avg links × 8 bytes = 480PB

Total storage: ~40EB (raw) + 1.7PB (metadata)
```

### Bandwidth Estimation
```
Page download:
- 200K pages/sec × 100KB = 20 GB/sec = 160 Gbps

DNS lookups:
- 200K pages/sec × 50% new domains = 100K DNS/sec
- DNS response: ~100 bytes = 10 MB/sec

HTTP headers + redirects: ~5 MB/sec

Total ingress: ~160 Gbps
Total egress: ~5 Gbps (reports, logging)

Network capacity: Distributed across multiple data centers
Per DC: ~20 Gbps ingress capacity
Total DCs: 10 (covers 200 Gbps aggregate)
```

### Cache & Queue Estimation
```
URLs to crawl (priority queue):
- High priority: 10B URLs × 100 bytes = 1TB
- Medium priority: 20B URLs × 100 bytes = 2TB
- Low priority: 20B URLs × 100 bytes = 2TB
- Total queue: ~5TB (too large for memory)

Solution: Distributed queue on disk/database

DNS cache:
- 1M unique domains × 50 bytes = 50GB
- Cache duration: 24 hours
- Hit rate: 95% (mostly repeat domains)

Link frontier (hot URLs to crawl):
- Top 1M URLs to crawl: 1M × 100 bytes = 100MB
- In-memory on crawler: <1GB total
```

---

## 3. API Design

### Crawler Configuration API
```
POST /api/v1/crawler/config
{
  "crawlId": "crawl_abc123",
  "seedUrls": [
    "https://example.com",
    "https://wikipedia.org"
  ],
  "robotsPolicy": "respect",
  "crawlDelay": 1.0,  // seconds between requests to same domain
  "maxDepth": 5,
  "maxUrlsPerDomain": 100000,
  "maxPageSize": 5242880,  // 5MB
  "timeout": 5,  // seconds
  "userAgent": "GoogleBot/2.1 (+http://www.google.com/bot.html)",
  "respectCanonical": true,
  "followRedirects": true,
  "maxRedirects": 5,
  "languages": ["en", "fr", "de"],
  "excludePatterns": [
    "/logout",
    "/search",
    "*.pdf$"
  ],
  "priorityHints": {
    "hostPatterns": {
      "news\\.": 10,  // News sites: high priority
      "archive\\.": 1  // Archives: low priority
    }
  }
}

Response 201:
{
  "crawlId": "crawl_abc123",
  "status": "running",
  "startTime": "2026-03-17T10:00:00Z",
  "urlsQueued": 50000000,
  "urlsCrawled": 0,
  "estimatedCompletion": "2026-03-18T10:00:00Z"
}
```

### Crawl Status API
```
GET /api/v1/crawler/status/{crawlId}

Response 200:
{
  "crawlId": "crawl_abc123",
  "status": "running",
  "progress": {
    "urlsCrawled": 5000000,
    "urlsRemaining": 45000000,
    "urlsFailed": 125000,
    "percentComplete": 10
  },
  "performance": {
    "pagesPerSecond": 156.25,
    "averagePageSize": 98765,
    "averageLatency": 2345,  // ms
    "p99Latency": 4800
  },
  "errors": {
    "timeout": 50000,
    "404": 30000,
    "500": 5000,
    "dns_failure": 40000
  },
  "statusByDomain": [
    {
      "domain": "wikipedia.org",
      "urlsCrawled": 100000,
      "urlsRemaining": 50000,
      "status": "active"
    }
  ]
}
```

### Page Submission API (for found URLs)
```
POST /api/v1/crawler/discovered-urls

{
  "sourceUrl": "https://example.com/page1",
  "discoveredUrls": [
    "https://example.com/page2",
    "https://example.com/page3",
    "https://example.com/page4"
  ],
  "depth": 1,
  "timestamp": "2026-03-17T10:30:00Z"
}

Response 202:
{
  "urlsQueued": 3,
  "duplicates": 0,
  "invalidUrls": 0,
  "crawlId": "crawl_abc123"
}
```

---

## 4. Data Model / Schema Design

### Database Choice
**Primary: Bigtable-like distributed database** (GFS + sorted map)
- Sorted order: Enables range queries by URL
- Scalability: Sharded by URL hash
- Durability: 3-way replication

**Queue: Distributed message queue (Kafka/Pulsar)**
- Low-latency URL delivery
- Replay capability (reprocess URLs)
- Partitioned by domain

**Analytics: HDFS + Hive** (batch processing)
- Crawl statistics
- Error analysis
- Link graph analysis

### Data Models

#### URL Frontier Table (Bigtable)
```
Key: domain_hash : url_hash : timestamp
Value:
{
  "url": "https://example.com/page",
  "priority": 5,  // 1-10 scale
  "depth": 2,
  "discoveredFrom": "https://example.com/index",
  "lastCrawled": "2026-03-16T10:00:00Z",
  "nextCrawlTime": "2026-03-17T10:00:00Z",
  "crawlCount": 3,
  "status": "queued",  // queued, crawling, completed, failed
  "failureCount": 0,
  "failureReasons": [],
  "robots_allowed": true,
  "crawlDelay": 1.0
}
```

#### Crawled Pages Table
```
Key: domain_hash : url_hash
Value:
{
  "url": "https://example.com/page",
  "httpStatus": 200,
  "contentType": "text/html",
  "contentLength": 98765,
  "charset": "utf-8",
  "title": "Example Page",
  "description": "This is an example page",
  "headers": {
    "content-type": "text/html; charset=utf-8",
    "cache-control": "max-age=3600",
    "etag": "abc123xyz",
    "last-modified": "2026-03-17T08:00:00Z"
  },
  "body": "raw_compressed_html_content",
  "bodyHash": "sha256_hash",
  "links": [
    {
      "href": "https://example.com/page2",
      "anchorText": "Click here",
      "isNofollow": false
    }
  ],
  "crawlTime": "2026-03-17T10:30:00Z",
  "crawlLatency": 2345,  // ms
  "charset": "utf-8"
}
```

#### Domain Metadata Table
```
Key: domain_hash
Value:
{
  "domain": "example.com",
  "robotsTxt": "crawl_delay: 1.0, user_agent: *",
  "lastRobotsFetch": "2026-03-17T00:00:00Z",
  "robotsCacheTTL": 86400,  // seconds
  "crawlDelay": 1.0,
  "requestRate": 10,  // requests per second (limit)
  "lastCrawlTime": "2026-03-17T10:30:00Z",
  "crawlCount": 5000,
  "totalPages": 1000000,
  "isActive": true,
  "priority": 5,
  "language": "en",
  "country": "US"
}
```

#### Duplicate Detection Table (URL Signatures)
```
Key: content_hash (using SimHash or MinHash)
Value:
{
  "canonicalUrl": "https://example.com/page",
  "duplicateUrls": [
    "https://example.com/page?tracking=123",
    "https://example.com/page#section1"
  ],
  "firstSeen": "2026-03-17T10:00:00Z",
  "contentLength": 98765,
  "language": "en"
}
```

---

## 5. High-Level Design

### Architecture Diagram
```
                    ┌──────────────────────────┐
                    │   Seed URLs / Crawl      │
                    │   Configuration          │
                    └──────────────┬───────────┘
                                   │
                    ┌──────────────▼───────────┐
                    │   Crawl Coordinator      │
                    │   (Priority Mgmt)        │
                    └──────────────┬───────────┘
                                   │
                ┌──────────────────┼──────────────────┐
                │                  │                  │
           ┌────▼──────┐   ┌──────▼──────┐  ┌────────▼───┐
           │ High      │   │ Medium      │  │ Low        │
           │ Priority  │   │ Priority    │  │ Priority   │
           │ Queue     │   │ Queue       │  │ Queue      │
           │           │   │             │  │            │
           │ (10B)     │   │ (20B)       │  │ (20B)      │
           └────┬──────┘   └──────┬──────┘  └────────┬───┘
                │                  │                  │
                └──────────────────┼──────────────────┘
                                   │ (Kafka distributed)
                ┌──────────────────▼──────────────────┐
                │   URL Frontier (Distributed)        │
                │   Bigtable: 600B URLs               │
                └──────────────────┬──────────────────┘
                                   │
        ┌──────────────────────────┼──────────────────────────┐
        │                          │                          │
   ┌────▼──────────┐       ┌──────▼────────┐       ┌─────────▼────┐
   │ Crawler Pool 1│       │ Crawler Pool 2│       │ Crawler Pool 3│
   │ (50K workers) │       │ (50K workers) │       │ (50K workers) │
   │               │       │               │       │               │
   │ ┌────────────┐│       │┌────────────┐ │       │┌────────────┐ │
   │ │DNS Resolver││       ││DNS Resolver│ │       ││DNS Resolver│ │
   │ ├────────────┤│       │├────────────┤ │       │├────────────┤ │
   │ │HTTP Fetcher││       ││HTTP Fetcher│ │       ││HTTP Fetcher│ │
   │ ├────────────┤│       │├────────────┤ │       │├────────────┤ │
   │ │HTML Parser ││       ││HTML Parser │ │       ││HTML Parser │ │
   │ ├────────────┤│       │├────────────┤ │       │├────────────┤ │
   │ │Link Extract││       ││Link Extract│ │       ││Link Extract│ │
   │ └────────────┘│       │└────────────┘ │       │└────────────┘ │
   └────┬──────────┘       └──────┬────────┘       └─────────┬────┘
        │                         │                         │
        └─────────────────────────┼─────────────────────────┘
                                  │
        ┌─────────────────────────▼─────────────────────────┐
        │                                                   │
   ┌────▼──────────────┐                      ┌────────────▼──┐
   │ Crawled Pages     │                      │ Duplicate     │
   │ Bigtable (40EB)   │                      │ Detection     │
   │ - Content        │                      │ (SimHash)     │
   │ - Metadata       │                      │               │
   │ - Links          │                      └───────────────┘
   └────┬──────────────┘
        │
        ├─────────────────────┬─────────────────────┐
        │                     │                     │
   ┌────▼────────┐    ┌──────▼──────┐    ┌────────▼────┐
   │ Domain      │    │ Statistics  │    │ Quality     │
   │ Metadata    │    │ HDFS        │    │ Signals     │
   │ (DNS cache) │    │ (Analytics) │    │ (Spam db)   │
   └─────────────┘    └─────────────┘    └─────────────┘

   ┌────────────────────────────────────────┐
   │ Monitoring, Logging, Alerting           │
   │ Prometheus, ELK, Grafana                │
   └────────────────────────────────────────┘
```

### Component Table

| Component | Purpose | Technology | Scale |
|-----------|---------|-----------|-------|
| Crawl Coordinator | Manage crawl, priority | Distributed service (Go) | Single, replicated 3x |
| URL Frontier | Queue of URLs | Bigtable + Kafka | 600B URLs |
| Crawler Workers | Fetch + parse pages | Distributed (C++) | 150K workers, 200K RPS |
| DNS Resolver | Resolve domains | Custom with cache | 100K lookups/sec |
| HTTP Fetcher | Download pages | Custom HTTP client | Connection pooling |
| HTML Parser | Extract content | libxml2/fast parser | Single-threaded per doc |
| Link Extractor | Extract links | Regex + DOM parser | Per-page |
| Duplicate Detector | Find duplicates | SimHash | Probabilistic |
| Domain Manager | Track domain state | In-memory + persistent | 1M domains |
| Page Storage | Store crawled pages | Bigtable (GFS) | 40EB compressed |
| Analytics | Crawl statistics | HDFS + Hive | Batch jobs |

### Core Workflow with Sequence Diagram

**Workflow: Start crawl, fetch page, extract links, queue new URLs**

```mermaid
sequenceDiagram
    participant Admin
    participant Coordinator as Crawl Coordinator
    participant Frontier as URL Frontier (Bigtable)
    participant Queue as Kafka Queue
    participant Worker as Crawler Worker
    participant DNS as DNS Resolver
    participant Web as Web Server
    participant Parser as Link Parser
    participant Storage as Page Storage
    participant DupDetect as Duplicate Detector

    Admin->>Coordinator: POST /crawler/config (seeds + config)
    Coordinator->>Frontier: Enqueue seed URLs with priority
    Frontier-->>Coordinator: Queued (10M initial URLs)

    Coordinator->>Coordinator: Initialize URL frontier queues
    Coordinator->>Queue: Start consuming URLs (high priority first)
    Queue-->>Coordinator: Partition to 50 crawlers (balanced by domain)

    Worker->>Queue: Subscribe to crawler partition
    Queue-->>Worker: URL batch (100 URLs)
    Worker->>Frontier: Fetch next URLs for my domain
    Frontier-->>Worker: Next 10 URLs for domain

    Worker->>DNS: Resolve domain
    DNS->>DNS: Cache hit (or lookup)
    DNS-->>Worker: IP address
    Worker->>Web: HTTP GET (with User-Agent, robots compliance)
    Web-->>Worker: 200 OK, HTML content, headers
    Worker->>Worker: Validate response (size, type)

    Worker->>Parser: Parse HTML and extract links
    Parser->>Parser: Find all <a href=> tags
    Parser->>Parser: Normalize URLs
    Parser-->>Worker: 150 links extracted

    Worker->>DupDetect: Check for duplicate content (SimHash)
    DupDetect->>DupDetect: Compute SimHash of page
    DupDetect-->>Worker: Content unique (new)

    Worker->>Storage: Store page metadata + compressed content
    Storage-->>Worker: Stored (doc_id = domain:url_hash)

    Worker->>Frontier: Update domain metadata
    Frontier-->>Worker: Updated (crawl time, count)

    Worker->>Queue: Enqueue discovered URLs
    Queue->>Frontier: New URLs added to frontier
    Frontier-->>Queue: Queued (150 URLs)
    Frontier->>Frontier: Dedup against existing frontier
    Frontier-->>Queue: 140 unique URLs queued

    Worker->>Worker: Sleep (respecting robots.txt delay)
    Worker->>Queue: Fetch next batch of URLs
    Queue-->>Worker: Next 10 URLs for domain
```

### Step-by-Step Workflow

1. **Crawl Initialization**
   - Admin submits crawl config with seed URLs
   - Coordinator validates config (max depth, rate limits, etc.)
   - Seed URLs added to URL frontier with high priority
   - Coordinator initializes domain managers and crawler workers

2. **URL Frontier Management**
   - URL frontier: Bigtable-backed sorted database
   - Partitioned by domain hash for locality
   - Kafka topics: High/medium/low priority queues
   - Coordinator polls queues and distributes to workers

3. **Crawler Worker Processing**
   - Worker fetches next URL from its assigned domain
   - Checks domain metadata (robots.txt, crawl delay, rate limit)
   - Enforces crawl delay (sleep between requests)
   - Makes HTTP GET request with appropriate headers

4. **DNS Resolution**
   - DNS resolver caches domain → IP mappings
   - Cache hit rate: 95% (mostly repeated domains)
   - Cache TTL: 24 hours
   - Parallel DNS lookups for multiple domains

5. **Page Fetching**
   - HTTP client with 5-second timeout
   - Follow redirects (up to 5 max)
   - Respect Cache-Control headers
   - Stream response to avoid memory overload

6. **Content Parsing**
   - HTML parser extracts:
     - Title, meta description, headers
     - All links (<a href>)
     - Language, charset
   - Content normalized (remove scripts, styles)
   - Page size limited (skip > 5MB)

7. **Link Extraction**
   - Extract all href attributes
   - Normalize URLs (resolve relative, remove fragments)
   - Apply crawl policy filters (exclude patterns)
   - Deduplicate links from same page

8. **Duplicate Detection**
   - Compute SimHash of page content
   - Query duplicate detector for similar content
   - If similar to existing page: Mark as duplicate
   - Store link between canonical and duplicate URLs

9. **Storage & Queue**
   - Store compressed page in Bigtable
   - Update domain metadata (last crawl time, count)
   - Update URL frontier (mark as crawled)
   - Enqueue discovered URLs back to frontier
   - Frontier deduplicates against existing URLs

10. **Feedback Loop**
   - Update domain crawl statistics
   - Adjust future priority based on content freshness
   - Log errors for analysis
   - Track metrics (URLs/sec, errors, latency)

---

## 6. Deep Dive

### 6.1 URL Frontier Management (50B+ URLs)

**Challenge**: Store and efficiently serve 600 billion URLs with priority scheduling.

| Approach | Pros | Cons | Trade-off |
|----------|------|------|----------|
| **In-memory priority queue** | Fast, simple | Can't scale beyond RAM | For <10M URLs |
| **Database-backed (Bigtable)** | Scalable, persistent | Slightly slower | Our choice |
| **Distributed queue (Kafka)** | Fast, distributed | Limited ordering | For streaming |
| **Hybrid: DB + in-memory cache** | Fast + scalable | Complex | Combined approach |

**Chosen: Bigtable-backed URL frontier with in-memory hot set**

```
Bigtable schema:
Row key: domain_hash : url_id
Column family: "metadata"
  - url: Full URL
  - priority: 1-10 scale
  - depth: Crawl depth
  - nextCrawlTime: When to crawl next
  - status: queued/crawling/completed/failed
  - crawlCount: Times crawled
  - robots_allowed: robots.txt allows crawl

Sorted by domain_hash: Enables locality (all URLs for a domain together)
Within domain: Sorted by URL ID for deterministic ordering

Query patterns:
1. Get next N URLs for domain (most common)
   - Range query: [domain_hash] + [0] to [MAX]
   - Scan in order until N URLs found

2. Update URL status after crawl
   - Single row write (fast)

3. Re-add failed URLs with new priority
   - Write new row with updated nextCrawlTime
```

**Distributed URL frontier**:
```
Bigtable sharded by domain_hash:
- Shard 0: domains 0x00000000-0x09999999 (100B URLs)
- Shard 1: domains 0x0A000000-0x13999999 (100B URLs)
- ...
- Shard 5: domains 0x50000000-0x59999999 (100B URLs)
- Total: 6 shards, each ~100GB

Replication: 3-way across different racks

Hot set (in-memory):
- Next 100M URLs to crawl: 100M × 100 bytes = 10GB
- Cached on coordinator + hot cache
- Refreshed every 10 seconds

Query distribution:
- 150K workers × 10 URLs/batch = 1.5M URLs fetched/10sec
- Load balanced across shards
- Domain affinity: Same worker fetches URLs for same domain
```

---

### 6.2 Robots.txt Parsing & Politeness

**Challenge**: Respect 1M+ robots.txt files, enforce rate limits, avoid overloading servers.

| Strategy | Pros | Cons | Trade-off |
|----------|------|------|----------|
| **Strict compliance** | Legally safe | Slow, misses content | Conservative |
| **Probabilistic skipping** | Faster crawling | Might violate rules | Risky |
| **Domain reputation** | Crawl fast for trusted sites | Complex to implement | Enterprise |
| **Adaptive rate limiting** | Maximize crawl rate | Requires monitoring | Our choice |

**Chosen: Strict robots.txt compliance + adaptive rate limiting**

```
robots.txt parsing:
User-agent: Googlebot
Crawl-delay: 1
Request-rate: 10/1s  // 10 requests per second
Disallow: /private/
Disallow: /search*
Allow: /search/public/

Parsed metadata:
{
  "crawl_delay": 1.0,  // seconds between requests
  "request_rate": 10,  // requests per second (if specified)
  "disallowed_paths": ["/private/", "/search"],
  "allowed_paths": ["/search/public/"],
  "cache_duration": 86400  // 24 hours
}

Enforcement:
1. Fetch robots.txt from domain (cached for 24 hours)
2. Parse rules for User-agent: Googlebot (or *)
3. Apply crawl_delay: Sleep 1 second between requests to same domain
4. Apply request_rate: Max 10 concurrent connections to domain
5. Check disallowed_paths: Skip URLs matching patterns

Example crawl for example.com (crawl_delay=1):
- Request 1: /index (time 0.0)
- Sleep (1.0)
- Request 2: /page1 (time 1.0)
- Sleep (1.0)
- Request 3: /page2 (time 2.0)
- ...effective rate: 1 page/second
```

**Adaptive rate limiting** (monitor server health):
```python
def get_crawl_delay(domain, robots_crawl_delay):
    base_delay = robots_crawl_delay  # From robots.txt

    # Monitor metrics
    error_rate = get_error_rate(domain)  # 5xx errors
    response_time = get_avg_response_time(domain)

    # Adjust delays
    if error_rate > 5%:
        # Server struggling, back off 2x
        return base_delay * 2.0
    elif response_time > 3000:  # 3 seconds
        # Slow server, increase delay
        return base_delay * 1.5
    elif response_time < 100 and error_rate < 1%:
        # Fast server, can slightly increase rate
        return max(base_delay * 0.8, 0.1)
    else:
        return base_delay

# Crawl-delay enforcement
domain_last_request_time = {}
crawl_delay = get_crawl_delay("example.com", 1.0)

while True:
    url = get_next_url("example.com")
    if url is None: break

    time_since_last = now() - domain_last_request_time.get("example.com", 0)
    if time_since_last < crawl_delay:
        sleep(crawl_delay - time_since_last)

    fetch(url)
    domain_last_request_time["example.com"] = now()
```

---

### 6.3 Duplicate Detection via SimHash

**Challenge**: Detect similar/duplicate pages among 600B documents efficiently.

| Approach | Pros | Cons | Trade-off |
|----------|------|------|----------|
| **Full content comparison** | Accurate | O(n²) comparisons, too slow | For small sets |
| **MD5/SHA1 hash** | Fast | Misses near-duplicates | Only exact matches |
| **SimHash** | Detects 70%+ similarity | False positives | Our choice |
| **Minhash** | Fast, locality-sensitive | Complex tuning | Alternative |

**Chosen: SimHash for similarity detection**

```python
# SimHash algorithm (Charikar)
def simhash(content, hash_bits=64):
    # Step 1: Hash each token
    tokens = tokenize(content)
    vector = [0] * hash_bits

    for token in tokens:
        token_hash = hash(token)
        for i in range(hash_bits):
            bit = (token_hash >> i) & 1
            if bit == 1:
                vector[i] += 1
            else:
                vector[i] -= 1

    # Step 2: Final hash
    simhash = 0
    for i in range(hash_bits):
        if vector[i] >= 0:
            simhash |= (1 << i)

    return simhash

# Similarity comparison
def hamming_distance(hash1, hash2):
    """Count differing bits"""
    xor = hash1 ^ hash2
    distance = 0
    while xor:
        distance += xor & 1
        xor >>= 1
    return distance

def similarity(content1, content2):
    """Score 0-1 (1 = identical)"""
    hash1 = simhash(content1)
    hash2 = simhash(content2)
    distance = hamming_distance(hash1, hash2)
    return 1.0 - (distance / 64.0)

# Example
page1 = "The quick brown fox jumps..."
page2 = "The quick brown fox leaps..."  # Minor change
score = similarity(page1, page2)  # ~0.95 (95% similar)
```

**Large-scale duplicate detection**:
```
Problem: Compare new page against 600B existing pages
Solution: Use SimHash signatures + probabilistic data structures

1. Precompute SimHash for all 600B pages
2. Store in Bloom filter or HyperLogLog for fast membership test

For each new crawled page:
1. Compute its SimHash
2. Check against Bloom filter (O(1))
3. If potential match:
   - Query Bigtable for similar hashes (Hamming distance < threshold)
   - Compare full content if needed
4. Store SimHash in duplicate detection table

Complexity:
- SimHash computation: O(page_size) per page
- Bloom filter check: O(1)
- Bigtable query: O(log N) where N = 600B
- Effective: Near O(1) for each page
```

---

## 7. Scalability & Performance

### Horizontal Scaling Strategy

**Crawler Workers**
```
Current: 150K workers across 10 data centers
- 15K workers per DC
- 200K pages/second capacity

Scaling:
- Add workers (stateless, auto-scale)
- Each worker: 1-2 pages/second throughput
- Load balanced by URL frontier (domain partitioning)

Bottleneck: Server network capacity
- Each worker: ~1 Mbps download
- 150K workers: 150 Gbps aggregate
- Available: 500 Gbps capacity (good margin)
```

**URL Frontier**
```
Bigtable sharding: 6 shards currently
- Shard: 100B URLs, ~100GB
- Can scale to 100 shards (1T URLs)
- Each shard: ~100GB (manageable)

Read/write throughput:
- 150K workers × 1 query/sec = 150K QPS
- Bigtable: Can handle 1M QPS per shard
- Headroom: 6.7x capacity

Scaling: Add Bigtable shards as needed (consistent hashing)
```

**DNS Resolution**
```
Bottleneck: External DNS servers
Current: 1M domains / 24 hours = 11.5K unique domains/second
Solution: Local DNS cache

Local cache:
- 1M domains × 50 bytes = 50GB
- Hit rate: 95%
- Cache misses: 11.5K/sec × 5% = 575 queries/sec
- Fallback to external DNS

External fallback:
- 575 queries/sec × 10 external providers = Well within limits
```

### Performance Optimizations

**Connection Reuse**
```
HTTP keep-alive for same domain
- Reduce overhead of TCP handshake + TLS
- Reuse connections within crawl_delay window
- 80% reduction in latency
```

**Batch Processing**
```
- Fetch 100 URLs before parsing
- Parse 100 pages in parallel
- Store 1000 pages in one Bigtable batch write
- Reduces per-page overhead
```

**Caching**
```
- robots.txt cache: 24 hours
- Domain metadata cache: 1 hour
- DNS cache: 24 hours
- Link signatures cache: Session-based
- Hit rates: 95-99%
```

**Early Termination**
```
- Skip pages > 5MB early
- Skip non-HTML content types
- Skip blocked robots.txt URLs before fetching
- Avoid parsing useless content
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Impact | Detection | Recovery |
|----------|--------|-----------|----------|
| **Crawler worker crash** | URLs in memory lost | Heartbeat timeout (10s) | Reassign URLs, retry |
| **Bigtable shard down** | Queries for shard fail | Query timeout | Promote replica (5s) |
| **DNS resolver down** | Can't resolve domains | Timeout + fallback | Use secondary resolver |
| **Network partition** | Some data centers isolated | Health check | Failover to other DCs |
| **Duplicate detection service down** | Can't detect duplicates | Service timeout | Skip dedup, re-check later |
| **Crawler gets blocked** | IP blacklisted | 403/429 responses | Rotate IP, reduce rate |
| **Content corrupted** | Index contains invalid data | Validation check | Re-crawl page |
| **Memory leak in worker** | Worker crashes over time | Memory monitoring | Restart worker daily |

### Data Durability

**Crawled Pages (Bigtable)**
- Replication: 3-way across racks
- Write-Ahead Logging: Persisted before ack
- RTO: 5 minutes (promote replica)
- RPO: 0 (synchronous replication)

**URL Frontier (Bigtable)**
- Replication: 3-way
- Point-in-time recovery: Daily snapshots
- Replay: Kafka topics for URL additions

**Backup Strategy**
```
- Daily snapshots of Bigtable
- Archive to cloud storage (multi-region)
- Weekly full backup copy
- Monthly cold storage archive
```

### Availability

**Target: 99.95% availability (acceptable for non-critical crawl)**

```
Component availability:
- Crawler workers: 99% (some failures expected)
- Bigtable: 99.99%
- URL frontier: 99.95%
- DNS: 99.9%
- Network: 99.95%

Combined: ~99.85% in practice
- Downtime acceptable: 13 hours/year
- Can tolerate 10-30% capacity loss
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Alert | Tool |
|--------|--------|-------|------|
| **Pages crawled/second** | 200K | <150K sustained | Prometheus |
| **Error rate** | <2% | >5% | Prometheus |
| **Average page latency** | 1000ms | >3000ms | Prometheus |
| **Crawl freshness** | <24h average | >48h | Custom |
| **Robots.txt compliance** | 100% | <99% | Audit |
| **DNS resolution latency** | <100ms p99 | >500ms | Prometheus |
| **Bigtable write latency** | <100ms p99 | >500ms | Bigtable metrics |
| **Duplicate detection accuracy** | >95% | <90% | A/B testing |
| **URL frontier size** | <600B steady | Growing | Custom metric |
| **Worker CPU/Memory** | <70% | >85% | Node exporter |

### Logging & Tracing

**Per-page logging**:
```json
{
  "timestamp": "2026-03-17T10:30:45Z",
  "url": "https://example.com/page",
  "worker_id": "worker_123",
  "domain": "example.com",
  "crawl_status": "success",
  "http_status": 200,
  "content_length": 98765,
  "crawl_latency_ms": 1234,
  "dns_latency_ms": 45,
  "page_hash": "simhash_abc123",
  "is_duplicate": false,
  "links_found": 150,
  "crawl_time": "2026-03-17T10:30:45Z"
}
```

**Distributed tracing**:
```
Page crawl trace:
  total: 1234ms
  ├─ DNS resolution: 45ms
  ├─ TCP connect: 230ms
  ├─ TLS handshake: 150ms
  ├─ HTTP request: 10ms
  ├─ Response download: 450ms
  ├─ HTML parsing: 200ms
  ├─ Link extraction: 100ms
  └─ Storage write: 49ms
```

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Rationale | Alternative |
|----------|--------|-----------|-------------|
| **URL queue** | Bigtable | Scalable to 600B | In-memory (limited scale) |
| **Priority scheme** | Domain + freshness | Good balance | Link popularity (complex) |
| **Duplicate detection** | SimHash | Fast, practical | MD5 (exact only), Minhash (slower) |
| **Robots.txt cache** | 24 hours | Standard, practical | 1 hour (more requests), 1 week (stale) |
| **Crawl rate** | Respect robots.txt | Legal, ethical | Aggressive (risk of blocking) |
| **Content parsing** | Streaming | Memory-efficient | Load all (memory spike) |
| **Replication factor** | 3-way | Survive 2 failures | 2-way (risky), 4-way (expensive) |
| **Storage compression** | gzip | Standard, good ratio | Brotli (slower), LZ4 (less compression) |
| **Duplicate threshold** | Hamming distance < 8 | 87.5% similarity | <4 (very strict), <16 (loose) |

---

## 11. Summary

The Web Crawler is a distributed system crawling 600+ billion unique URLs at 200K pages per second using 150K workers across 10 data centers. The URL frontier, backed by Bigtable, manages 600B URLs with priority scheduling (high/medium/low priority queues via Kafka). Each crawler worker respects robots.txt, enforces configurable crawl delays, and handles DNS resolution with aggressive caching (95% hit rate). Duplicate detection uses SimHash for fast similarity detection with O(1) lookup via Bloom filters. Crawled pages are stored compressed in Bigtable (40EB) with 3-way replication. The system achieves 99.95% availability through multi-region deployment, health monitoring, and automatic failover. Real-time metrics track pages/second, error rates, and crawl freshness to ensure crawling quality.

---

## 12. References

- Googlebot documentation: https://developers.google.com/search/docs/beginner/how-search-works
- Robots.txt specification: https://www.robotstxt.org/
- Sitemap protocol: https://www.sitemaps.org/
- Web Crawling at Scale: https://en.wikipedia.org/wiki/Web_crawler
- Bigtable design: https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/
- SimHash algorithm: https://www.cs.princeton.edu/courses/archive/spr05/cos598E/bib/CharikarEstimate.pdf
- Designing Data-Intensive Applications by Martin Kleppmann
- Google's "How Search Works": https://www.google.com/search/howsearchworks/
- HTTP/2 specification: https://datatracker.ietf.org/doc/html/rfc7540
- Connection pooling best practices: https://wiki.postgresql.org/wiki/Number_of_Database_Connections
