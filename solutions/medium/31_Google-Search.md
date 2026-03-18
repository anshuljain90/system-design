# Google Search Engine Design

## 1. Requirements Clarification

### Functional Requirements
- Users can enter search query and receive ranked results
- Support simple and advanced search operators (quotes, minus, OR, site:)
- Display relevant search results with title, snippet, URL
- Support pagination of results
- Autocomplete/search suggestions
- Did-you-mean feature for misspellings
- Search for different content types (web, images, news, videos)
- Regional and language support
- Personalized results based on user history
- Safe search filtering

### Non-Functional Requirements
- Search latency: <100ms for 95th percentile
- Support 8.5 billion search queries per day (100K RPS average)
- Index ~600 billion web pages
- 99.99% availability
- Real-time index updates (seconds to minutes)
- Support 50+ languages and regional variants
- Distributed across multiple geographies
- Handle 1.2 trillion unique URLs
- Manage 500+ exabytes of indexed data

### Out of Scope
- Ranking algorithm details (PageRank, BERT specifics)
- Image recognition/OCR
- Real-time crawling (web crawler separately designed)
- Advertisement serving
- User account management details

---

## 2. Back-of-the-Envelope Estimation

### Scale Calculations
```
Daily searches: 8.5 billion = 98K RPS average, 500K RPS peak
Web pages indexed: 600 billion
Unique URLs: 1.2 trillion
Total indexed content: ~500 EB (exabytes)

Search result set:
- Results per query: 10 (typical first page)
- Average result size: 2KB (title, snippet, URL, metadata)
- Results per query: 20KB
- Daily total: 8.5B queries × 20KB = 170TB data transferred

Queries stored for analytics: 8.5B/day
Retention: 90 days = 2.5 trillion queries
Storage: 2.5T queries × 1KB = 2.5PB
```

### Storage Estimation
```
Inverted index (full-text search):
- Index size ≈ 15-20% of indexed content
- Indexed content: 500EB
- Index size: 75-100 EB (distributed)
- Per data center: ~10EB (sharded across 10K machines)

Index structure per word:
- Word: 10 bytes
- Document frequency: 8 bytes
- Posting list (doc_id, position): 4 + 4 bytes per occurrence
- Avg occurrences per document: 500
- Example: "the" appears in 100B documents × 500 avg = 50B postings

Raw page repository:
- 600B pages × 100KB avg = 60EB
- Stored compressed (3:1 ratio) = 20EB
```

### Bandwidth Estimation
```
Query traffic (8.5B searches/day):
- Query size: 30 bytes average
- Daily volume: 8.5B × 30 bytes = 255GB
- Bandwidth: 2.4 Mbps

Result delivery (8.5B × 20KB results):
- Daily: 170TB
- Bandwidth: ~1.6 Tbps egress

Crawler traffic (continuous):
- 600B pages crawled every 30 days
- 600B / (30 × 86400) = ~232K pages/sec
- 232K pages × 100KB = 23.2 TB/s ingress
- Actual: ~500 Gbps ingress (after compression, prioritization)

Total: ~2 Tbps egress, ~500 Gbps ingress
```

### Cache Estimation
```
Hot queries (Pareto):
- 80% of traffic on 20% of queries = 1.7B queries/day
- Query cache hits: 80% of 1.7B = 1.36B hits
- Top 1M queries (1 month unique): 1M × 2KB = 2GB
- Cache size: 500GB (results for top 100M queries)

Document cache (frequently accessed docs):
- Top 100M documents: 100M × 100KB (cached snippet) = 10TB
- Accessed by 50% of queries = 4.25B queries × 10% hit = 425M cache hits
- Cache hit rate: ~40% of searches

Total cache: ~510GB (queries) + 10TB (documents) = 10.5TB
Replicated 3x for locality: 31.5TB total cache
```

---

## 3. API Design

### Search Query
```
GET /search
Query Parameters:
  - q: string (search query, required)
  - start: integer (pagination, 0-based, default 0)
  - num: integer (results per page, 1-100, default 10)
  - safe: enum (active, off; default active)
  - filter: enum (on, off; duplicate filtering, default on)
  - hl: string (language code, e.g., 'en', 'fr')
  - gl: string (country code, e.g., 'us', 'uk')
  - tbs: string (time range; h=past hour, d=past day, m=past month, y=past year)
  - tbm: string (content type; isch=images, vid=videos, nws=news)
  - lr: string (language restriction)

Response 200:
{
  "searchMetadata": {
    "totalResults": "1230000000",
    "searchTime": 0.042,
    "spelling": {
      "correctedQuery": "machine learning algorithms"
    }
  },
  "queries": {
    "request": [
      {
        "title": "Google Search",
        "totalResults": "1230000000",
        "searchTerms": "machine learning"
      }
    ],
    "nextPage": [
      {
        "title": "Page 2",
        "startIndex": 10,
        "startPage": 2
      }
    ]
  },
  "items": [
    {
      "kind": "customsearch#result",
      "title": "Machine Learning - Wikipedia",
      "htmlTitle": "Machine Learning - <b>Wikipedia</b>",
      "link": "https://en.wikipedia.org/wiki/Machine_learning",
      "displayLink": "en.wikipedia.org",
      "snippet": "Machine learning is a method of data analysis that automates analytical model building...",
      "htmlSnippet": "Machine learning is a method...",
      "cacheId": "abc123xyz",
      "formattedUrl": "https://en.wikipedia.org/wiki/Machine_learning",
      "htmlFormattedUrl": "https://en.wikipedia.org/wiki/<b>Machine</b>_learning",
      "pagemap": {
        "metatags": [{
          "og:title": "Machine Learning",
          "og:description": "..."
        }]
      }
    },
    {
      "kind": "customsearch#result",
      "title": "Machine Learning Mastery",
      "link": "https://machinelearningmastery.com",
      "snippet": "Practical machine learning tutorials and recipes...",
      "position": 2
    }
  ]
}
```

### Autocomplete/Suggestions
```
GET /complete/search
Query Parameters:
  - q: string (partial query)
  - hl: string (language)
  - output: enum (json, toolbar; default json)

Response 200:
{
  "query": "machine le",
  "predictions": [
    {
      "suggestion": "machine learning",
      "type": "PREDICTION"
    },
    {
      "suggestion": "machine learning algorithms",
      "type": "PREDICTION"
    },
    {
      "suggestion": "machine learning course",
      "type": "PREDICTION"
    }
  ]
}
```

### Did-You-Mean
```
Included in main search response:
{
  "searchMetadata": {
    "spelling": {
      "correctedQuery": "machine learning algorithms",
      "htmlCorrectedQuery": "machine <b>learning</b> algorithms"
    }
  }
}
```

### Search Suggestions API (for dropdown)
```
GET /api/v1/search/suggestions
Query Parameters:
  - query: string
  - language: string (optional)
  - limit: integer (default 5)

Response 200:
{
  "suggestions": [
    {
      "text": "machine learning",
      "type": "frequent_search",
      "score": 0.95
    },
    {
      "text": "machine learning course",
      "type": "frequent_search",
      "score": 0.87
    }
  ]
}
```

---

## 4. Data Model / Schema Design

### Database Choice
**Distributed Inverted Index**: Custom distributed system (BigTable-like)
- Sharded by term hash (horizontal scaling)
- Replicated 3x for durability
- Optimized for read-heavy (99% reads)

**Document Store**: GFS-like distributed file system
- Raw HTML/text of pages
- Replicated, fail-safe
- Compression (gzip, Brotli)

**Analytics Store**: BigQuery-like columnar DB
- Query logs + click data
- Real-time aggregation
- For trending queries, personalization

**Cache Layer**: Distributed cache (Memcached-like)
- Query results cache
- Spelling corrections cache
- Popular pages cache

### Inverted Index Format

**Structure** (simplified):
```
Term: "machine"
PostingList: [
  {docId: 1001, positions: [5, 23, 105], boost: 1.2},
  {docId: 1002, positions: [10, 50], boost: 0.9},
  {docId: 1003, positions: [1], boost: 1.5},
  ...
]

Metadata:
- Document frequency (DF): 50M documents contain "machine"
- Inverse document frequency (IDF): log(600B / 50M) = 4.08
- Term frequency (TF): varies per document
```

**Inverted Index Shard** (simplified schema):
```
Key: hash(term) % SHARD_COUNT
Value:
{
  "term": "machine",
  "metadata": {
    "df": 50000000,
    "first_seen": "2020-01-15",
    "last_updated": "2026-03-17"
  },
  "postings": [
    {
      "docId": 1001,
      "positions": [5, 23],
      "bodyScore": 1.2,
      "titleScore": 1.5,
      "anchorScore": 0.8
    },
    ...
  ],
  "nextPointer": "shard_123:offset_456"  // For large posting lists
}
```

### Query Log Table (BigQuery)
```
CREATE TABLE query_logs (
  timestamp TIMESTAMP,
  query_hash STRING,
  query_text STRING,
  user_id STRING,
  region STRING,
  language STRING,
  num_results INT64,
  result_count_estimate INT64,
  query_time_ms INT64,
  clicked_result_position INT64,
  click_timestamp TIMESTAMP,
  result_url STRING,
  result_title STRING,
  user_agent STRING,
  ip_hash STRING,
  search_type STRING
)
PARTITION BY DATE(timestamp)
CLUSTER BY region, language, query_hash;
```

### Web Document Table
```
CREATE TABLE web_documents (
  doc_id BIGINT PRIMARY KEY,
  url VARCHAR(2000) UNIQUE,
  title VARCHAR(500),
  body TEXT,  -- Compressed
  headers MAP<STRING, STRING>,
  inbound_links LIST<BIGINT>,
  outbound_links LIST<BIGINT>,
  page_rank FLOAT,
  crawl_date TIMESTAMP,
  last_modified TIMESTAMP,
  language VARCHAR(10),
  content_hash VARCHAR(40),
  content_length INT,
  status_code INT,
  canonical_url VARCHAR(2000),
  robots_meta VARCHAR(200)
)
SHARDED BY HASH(doc_id) INTO 10000;
```

### Autocomplete/Spelling Correction Table
```
CREATE TABLE query_suggestions (
  query_prefix VARCHAR(100) PRIMARY KEY,
  suggestions ARRAY<STRUCT<
    suggestion STRING,
    frequency BIGINT,
    click_through_rate FLOAT
  >>,
  language VARCHAR(10),
  region VARCHAR(10),
  updated_at TIMESTAMP
)
REPLICATED 3x;

CREATE TABLE spelling_corrections (
  misspelled VARCHAR(100) PRIMARY KEY,
  corrected VARCHAR(100),
  frequency BIGINT,
  confidence FLOAT
)
REPLICATED 3x;
```

---

## 5. High-Level Design

### Architecture Diagram
```
                    ┌──────────────────────┐
                    │   User (Browser)     │
                    │   Search Interface   │
                    └──────────┬───────────┘
                               │ HTTPS
                    ┌──────────▼───────────┐
                    │  Query Dispatcher    │
                    │  (Frontend)          │
                    │  Rate Limiting       │
                    └──────────┬───────────┘
                    ┌──────────┴───────────┐
                    │  Regional CDN        │
                    │  Cache Results       │
                    └──────────┬───────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
   ┌────▼──────┐      ┌────────▼────────┐      ┌────▼──────┐
   │Autocomplete│      │ Query Engine    │      │Spelling   │
   │Service     │      │ (Search Service)│      │Correction │
   │            │      │                 │      │Service    │
   └────┬──────┘      └────────┬────────┘      └────┬──────┘
        │                      │                    │
   ┌────▼──────┐      ┌────────▼────────┐      ┌────▼──────┐
   │Suggestion │      │Query Planning   │      │Phonetic   │
   │Cache      │      │                 │      │Index      │
   └───────────┘      └────────┬────────┘      └───────────┘
                               │
                ┌──────────────┼──────────────┐
                │              │              │
          ┌─────▼──┐    ┌──────▼──┐   ┌──────▼─┐
          │ Shard  │    │  Shard  │   │ Shard  │
          │ Set 1  │    │  Set 2  │   │Set 3...│
          │(0-3B)  │    │ (3B-6B) │   │        │
          └─────┬──┘    └──────┬──┘   └──────┬─┘
                │              │              │
          ┌─────▼──────────────┼──────────────▼────┐
          │                                        │
      ┌───▼─────┐  ┌──────┐  ┌──────┐  ┌────────▼───┐
      │Inverted │  │Query │  │Click │  │  Document │
      │Index    │  │Cache │  │Cache │  │  Cache    │
      │(BigTable│  │(Redis│  │(HBase│  │  (GFS-   │
      │-like)   │  │Cluster)  │Store)   │  like)   │
      └────┬────┘  └──────┘  └──────┘  └──────┬────┘
           │                                   │
      ┌────▼───────────────────────────────────▼────┐
      │                                             │
   ┌──▼──────┐  ┌──────────┐  ┌────────┐  ┌──────▼──┐
   │GFS Dist.│  │BigQuery  │  │Pipeline│  │PageRank │
   │FileSystem│  │Analytics │  │(Ranking) │  │Service  │
   │          │  │          │  │          │  │         │
   └──────────┘  └──────────┘  └────────┘  └─────────┘

   ┌────────────────────────────────┐
   │ Web Crawler (separate system)   │
   │ + Indexing Pipeline             │
   └────────────────────────────────┘

   ┌────────────────────────────────┐
   │ Monitoring, Logging, Tracing    │
   │ Prometheus, ELK, Jaeger         │
   └────────────────────────────────┘
```

### Component Table

| Component | Purpose | Technology | Scale |
|-----------|---------|-----------|-------|
| Query Dispatcher | Distribute query | Load balancer | 500K RPS |
| Query Engine | Parse + execute query | Custom (C++) | 100K RPS, <100ms |
| Inverted Index | Full-text search | BigTable-like shard | 600B docs |
| Query Cache | Cache top queries | Redis/Memcached cluster | Top 100M queries |
| Spelling Corrector | Fix misspellings | Trie + phonetic index | 100K RPS |
| Autocomplete | Suggest queries | Trie + frequency | 100K RPS |
| Document Cache | Cache pages | Distributed cache | Top 100M pages |
| PageRank | Score documents | Iterative graph | Offline daily |
| GFS | Store raw pages | Distributed file system | 20EB compressed |
| BigQuery | Query analytics | Columnar database | 2.5PB query logs |
| Web Crawler | Index pages | Distributed crawler | 500 Gbps ingest |
| Indexing Pipeline | Build inverted index | MapReduce-like | Real-time (seconds) |

### Core Workflow with Sequence Diagram

**Workflow: User searches, receives results, and clicks on result**

```mermaid
sequenceDiagram
    participant User
    participant DNS as DNS/LoadBalancer
    participant FE as Frontend/Cache
    participant QEngine as Query Engine
    participant Parser as Query Parser
    participant Ranker as Ranking Service
    participant Index as Inverted Index (Shards)
    participant DocCache as Document Cache
    participant BigQuery as Analytics/BigQuery
    participant ClickLog as Click Logger

    User->>DNS: Type search query "machine learning"
    DNS->>FE: Route to nearest frontend
    FE->>FE: Check query cache
    FE-->>FE: Cache miss
    FE->>QEngine: Execute search

    QEngine->>Parser: Parse query terms
    Parser-->>QEngine: Tokens: ["machine", "learning"]

    QEngine->>Index: Query shards for "machine" AND "learning"
    Index->>Index: Shard 0: Fetch posting list for "machine"
    Index->>Index: Shard 1: Fetch posting list for "learning"
    Index-->>QEngine: 150M combined results
    QEngine->>QEngine: Intersect postings (docs with both terms)
    QEngine-->>QEngine: 45M matching documents

    QEngine->>Ranker: Rank top 1000 candidates
    Ranker->>Ranker: Calculate relevance score
    Ranker->>Ranker: Apply personalization (user history)
    Ranker->>Ranker: Apply freshness boost
    Ranker-->>QEngine: Top 100 ranked results

    QEngine->>DocCache: Fetch snippets for top 10
    DocCache->>DocCache: Cache hit for results 1-7
    DocCache-->>QEngine: 7 results from cache
    QEngine->>Index: Fetch full docs for results 8-10
    Index-->>QEngine: Full document text

    QEngine->>QEngine: Generate snippets
    QEngine->>FE: Return 10 results
    FE->>FE: Cache results (10 min TTL)
    FE-->>User: Display SERP (100ms total)

    User->>User: Read results, click on result #3
    User->>ClickLog: Click on result (result_position=3)
    ClickLog->>BigQuery: Log click data
    BigQuery-->>ClickLog: Logged
    ClickLog-->>User: Navigate to result
```

### Step-by-Step Workflow

1. **Query Reception**
   - User types search query in browser
   - Query sent via HTTPS to frontend server (load-balanced)
   - Query logged with timestamp, region, language
   - Rate limiting applied per IP/user

2. **Cache Lookup**
   - Check distributed query cache (Redis cluster)
   - If hit: Return cached results immediately (~10-20ms)
   - Cache validity: 10 minutes (queries don't change often)

3. **Query Parsing**
   - Tokenize query: "machine learning" → ["machine", "learning"]
   - Handle operators: quotes (""), minus (-), OR, site:
   - Remove stopwords (optional, context-dependent)
   - Detect query intent (informational, navigational, transactional)

4. **Index Lookup**
   - Hash each term to determine shard: hash("machine") % SHARD_COUNT
   - Query appropriate shards for posting lists
   - Posting lists contain document IDs and metadata
   - Intersection of posting lists: docs with all terms

5. **Initial Candidate Set**
   - Retrieval: 150M documents match "machine" AND "learning"
   - Too many for full ranking: Select top candidates (1000-10000)
   - Early ranking: BM25 + static signals (PageRank)

6. **Ranking**
   - Apply ranking signals:
     - Relevance: TF-IDF, BM25
     - Importance: PageRank, domain authority
     - Freshness: Recency boost for recent content
     - User signals: Click-through rate, dwell time
   - Machine learning models: BERT, RankBrain
   - Personalization: User search history, location

7. **Snippet Generation**
   - For top 10 results, fetch full document from cache or GFS
   - Find query terms in document
   - Extract context around terms (50 chars before/after)
   - Highlight query terms in snippet

8. **Result Delivery**
   - Format results as HTML/JSON
   - Include title, URL, snippet, knowledge panel (if applicable)
   - Send to client (target <100ms total)
   - Cache results for 10 minutes

9. **Click Tracking**
   - User clicks on result #3
   - Click logged: timestamp, result_position, URL, dwell_time
   - Data sent to BigQuery for analytics
   - Feeds into ranking feedback loop

---

## 6. Deep Dive

### 6.1 Inverted Index Sharding Strategy

**Challenge**: 600 billion documents, 1.2 trillion unique terms. Index too large for single machine.

| Approach | Pros | Cons | Trade-off |
|----------|------|------|----------|
| **Term-based sharding** | Each shard handles all docs for term range | Some terms very hot (the, a) | Our choice |
| **Document-based sharding** | Even doc distribution | Cross-shard search for all queries | Less common |
| **Hybrid sharding** | Combine both strategies | Complex | For ultra-scale |

**Chosen: Term-based sharding with load rebalancing**

```
Shard assignment:
hash(term) % NUM_SHARDS = shard_id

Example:
Shard 0: Terms starting with a-c
Shard 1: Terms starting with d-f
...
Shard 99: Terms starting with y-z
(100 shards total, each on 10-100 machines for replication)

Hot term handling:
- "the" appears in 95% of docs
- Distribute "the" across 10 shards via secondary hash
- hash("the") % 10 → shards [0, 10, 20, 30, ...]

Shard size example:
- Avg shard: 6T documents
- With replication 3x: 18T document references
- Per shard: ~18 million documents on average
- But hot terms: much larger (billions of references)
```

**Index structure per shard**:
```cpp
struct ShardedInvertedIndex {
  map<string, PostingList> term_to_postings;
  // Compressed posting lists
  // ~1GB per term for very common words
  // ~1MB per term for rare words
};

struct PostingList {
  vector<DocumentPosting> postings;
  uint64_t document_frequency;
  bool is_compressed;
};

struct DocumentPosting {
  uint32_t doc_id;
  vector<uint16_t> positions;
  float body_score;
  float title_score;
  float anchor_score;
  // Total: ~20 bytes per posting
};
```

**Query Execution**:
```
Query: "machine learning"
1. hash("machine") % 100 = 23 → Shard 23
2. hash("learning") % 100 = 45 → Shard 45
3. Send parallel requests to Shards 23 and 45
4. Intersection: docs in both posting lists
5. Early termination: Return top 1000 by score (don't process all)
```

---

### 6.2 Query Caching & Cache Invalidation

**Challenge**: Cache 8.5 billion queries per day. 80% hit rate on 20% of queries = need smart cache.

| Strategy | Pros | Cons | Trade-off |
|----------|------|------|----------|
| **LRU cache** | Simple, fair eviction | Misses bursty queries | Baseline |
| **Frequency-based** | Prioritize popular queries | Doesn't adapt to trends | Better |
| **Time-decay** | Recent queries valued more | Requires scoring | Our choice |
| **Machine learning** | Predict future queries | Complex, slow | Research |

**Chosen: Frequency-based cache with time decay**

```python
# Cache scoring function
def cache_score(query, freq, last_accessed, current_time):
    days_old = (current_time - last_accessed).days

    # Frequency component (logarithmic)
    freq_score = log(freq + 1)

    # Recency component (exponential decay)
    recency_score = exp(-0.1 * days_old)

    # Combined score
    return freq_score * recency_score

# Cache eviction
def should_cache(query, freq, age_days):
    score = cache_score(query, freq, age_days, now)

    if score > THRESHOLD:
        return True  # Cache this query
    return False

# Cache hit for popular query
Query: "how to learn python"
Frequency: 50 million/month
Last accessed: 2 hours ago
Score: log(50M) * exp(-0.1 * 0.08) ≈ 16.7 * 0.99 ≈ 16.5
Decision: CACHE (above typical threshold of 10)

# No cache for rare query
Query: "homemade sourdough starter san francisco weather"
Frequency: 2/month
Last accessed: 20 days ago
Score: log(2) * exp(-0.1 * 20) ≈ 0.69 * 0.14 ≈ 0.1
Decision: NO CACHE (below threshold)
```

**Cache management**:
```
Redis cluster: 10 nodes, 50GB total
Hot queries: Top 100M unique queries (cache 2KB results each)
Cache storage: 100M × 2KB = 200GB > 50GB available

Tiered cache:
- Tier 1 (L1): Top 1M queries in RAM on each frontend (distributed)
- Tier 2 (L2): Top 100M queries in Redis cluster (replicated 3x)
- Tier 3 (L3): Recent queries in local SSD (no network latency)

Invalidation:
- Time-based: Cache expires after 10 minutes
- Dependency-based: New index update invalidates cache (unlikely)
- Manual: Admin overrides for emergency
- Event-based: High ranking change → invalidate related queries
```

---

### 6.3 Ranking Algorithm (Simplified)

**Challenge**: Rank 150 million candidates for "machine learning" in milliseconds.

| Strategy | Pros | Cons | Trade-off |
|----------|------|------|----------|
| **Static signals** (PageRank) | Fast, stable | Doesn't evolve | Not alone |
| **Content relevance** (TF-IDF) | Accurate | Ignores user context | Not alone |
| **Learned-to-rank** (ML models) | Accurate + evolving | Complex, slow | Our choice |
| **Neural networks** (BERT) | State-of-art | Slow (~500ms) | Re-ranking only |

**Chosen: Multi-stage ranking pipeline**

```
Stage 1: Retrieval (Fast, recall-focused)
- Inverted index lookup
- Return top 1000 docs by BM25
- Time: ~50ms

Stage 2: Lightweight ranking (Medium speed, precision)
- Apply static signals: PageRank, domain authority
- Apply user signals: Click-through rate
- Apply freshness: Recency boost
- Return top 100 docs
- Time: ~20ms

Stage 3: Full neural ranking (Slow, best precision)
- Apply BERT model on top 100 docs
- Query-document relevance from neural network
- Apply personalization factors
- Return top 10 docs
- Time: ~20ms
```

**Stage 1: BM25 relevance scoring**
```
BM25(D, Q) = Σ(IDF(qi) * ((TF(qi,D) * (k1 + 1)) /
             (TF(qi,D) + k1 * (1 - b + b * (|D| / avgdl)))))

For query "machine learning":
Document 1 (Wikipedia):
  - TF(machine) = 15 (appears 15 times in 5000-word doc)
  - TF(learning) = 12
  - IDF(machine) = log(600B / 50M) = 4.08
  - IDF(learning) = log(600B / 100M) = 3.71
  - BM25 score = 4.08*(...) + 3.71*(...) ≈ 8.5

Document 2 (Random blog):
  - TF(machine) = 1
  - TF(learning) = 1
  - BM25 score ≈ 2.1
```

**Stage 2: Static signals**
```
PageRank(D) = 0.15 + 0.85 * Σ(PageRank(Li) / |Oi|)
// Links from pages (L), outgoing links (O)

Domain authority:
- Wikipedia: 0.95/1.0
- Random blog: 0.3/1.0

Recency boost:
- Published today: +2.0
- Published 1 week ago: +1.0
- Published 1 year ago: 0 (no boost)

Combined score (Stage 2):
= BM25 * 0.4
  + log(PageRank + 1) * domain_authority * 0.3
  + freshness_boost * 0.2
  + engagement_signals * 0.1

Document 1: 8.5*0.4 + 2.0*0.95*0.3 + 1.0*0.2 = 4.23
Document 2: 2.1*0.4 + 0.5*0.3*0.3 + 0.5*0.2 = 1.2
```

**Stage 3: BERT neural ranking (top 100 → 10)**
```
BERT model:
- Input: [CLS] query [SEP] document [SEP]
- Output: relevance score (0-1)
- Fine-tuned on click data + human judgments

Example:
Input: "[CLS] machine learning [SEP] Machine learning is a subset..."
Output: 0.92 (very relevant)

This stage reranks top 100 from stage 2, producing final results.
```

---

## 7. Scalability & Performance

### Horizontal Scaling Strategy

**Query Engine (100K RPS)**
```
Bottleneck: Query execution speed
Solution:
- Frontend servers: 1000+ instances (load balanced)
- Each frontend: Cache top 1M queries locally
- Query engine instances: 500+ (per shard)
- Cache hit rate: 80% (avoids index lookup)

Scaling strategy:
- Add frontends for capacity (stateless)
- Add index shards for throughput
- Index shards: Currently 100 shards
- Each shard: 10-100 machines for replication
- Queries parallelized across shards
```

**Inverted Index**
```
Current shards: 100 (hash-based term distribution)
Per shard: 10 machines (3-way replication)
Total machines: 1000

Future growth:
- 1.2T unique URLs × 2 = 2.4T (2x growth)
- Need 200 shards → 2000 machines
- Resharding: Consistent hashing with minimal redistribution
```

**Caching Layers**
```
L1 (Frontend): Local cache of top 1M queries (100MB per frontend)
L2 (Redis): Top 100M queries, 50GB cluster
L3 (Document cache): Top 100M pages, 10TB distributed

Cache hit rates:
- L1: 60% (user searches same queries)
- L2: 20% (other users' popular queries)
- L3: 15% (page snippets)
- Combined: ~80% cache hit rate
```

### Performance Optimizations

**Inverted Index**
- Compression: Posting lists compressed 10:1 (variable-length encoding)
- Caching: Keep top 1% of posting lists in memory
- Early termination: Stop iterating posting list after top candidates found
- Bloom filters: Quickly reject non-matching documents

**Query Execution**
- Query parsing: Cached parse trees for common patterns
- Index lookup: Parallel shard queries (99% of time on critical path)
- Snippet generation: Precomputed snippets, on-demand highlight

**Ranking**
- Staged pipeline: Fast retrieval → light ranking → neural
- Early termination: Stop if score difference > threshold
- Feature caching: Pre-compute TF, PageRank (updated daily)

**Network**
- Result compression: gzip 50% reduction
- Delta encoding: Only send changes from cached version
- HTTP/2: Multiplexing reduces latency

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Impact | Detection | Recovery |
|----------|--------|-----------|----------|
| **Index shard down** | Reduced recall, slower | Query timeout | Fallback to replica (1-2s) |
| **Frontend down** | Some users affected | Health check | Auto-remove from load balancer |
| **Query cache miss** | Latency spike | Increased p99 | Auto-refresh from index |
| **Ranking service down** | Lower quality results | Timeout | Use Stage 2 scores + PageRank |
| **Full data center down** | All users affected | No responses | Fail-over to backup DC (5s) |
| **Index corrupted** | Results nonsense | Validation check | Rebuild from raw pages |
| **Spelling index stale** | Poor suggestions | Freshness check | Fallback to simpler dictionary |

### Data Durability & Consistency

**Inverted Index**
- Replication: 3 copies across different machines/racks/DCs
- Rebuild: From raw page repository (GFS)
- Freshness: Updated continuously from crawler
- Point-in-time recovery: Daily snapshots

**Query Cache**
- Non-critical: Loss acceptable, will rebuild from queries
- Durability: Checkpoint to disk every 5 minutes

**Analytics Data (BigQuery)**
- Durability: 3-way replication across DCs
- Backup: Daily snapshots to cloud storage
- ACID compliance: Transactional

**Raw Pages (GFS)**
- Durability: 3-way replication + erasure coding
- Backup: Multi-regional copies
- Recovery: Rebuild index if needed

### Availability

**Target: 99.99% uptime**

```
Component reliability:
- Frontend: 99.99% (1000+ instances, any 10 can fail)
- Index shards: 99.99% (3-way replication)
- Query cache: 99.9% (non-critical)
- Document cache: 99.95% (non-critical)
- Ranking service: 99.95% (can degrade to Stage 2)

Combined: 99.99% (dominated by critical path)
Downtime allowed: 52 minutes/year

Redundancy:
- Multi-region deployment (US-E, US-W, EU, Asia-Pacific)
- Failover: Automatic based on health checks
- Recovery time: <5 seconds for most failures
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Alert | Tool |
|--------|--------|-------|------|
| **Query p50 latency** | 30ms | >50ms | Prometheus |
| **Query p99 latency** | 100ms | >200ms | Prometheus |
| **Query error rate** | 0.01% | >0.05% | Prometheus |
| **Cache hit ratio** | 80% | <70% | Custom |
| **Index freshness** | <30s old | >5 min old | Monitoring |
| **Results relevance** | CTR baseline | -10% vs baseline | Analytics |
| **Shard query latency** | <50ms | >100ms | Per-shard monitoring |
| **Spelling correction accuracy** | >95% | <90% | A/B testing |
| **Index size growth** | <1%/week | >5%/week | Disk monitoring |
| **Document deduplication** | >99.9% | <99% | Crawler metrics |

### Logging & Tracing

**Query-level logging** (BigQuery):
```json
{
  "timestamp": "2026-03-17T10:30:45Z",
  "query_id": "q_abc123",
  "user_id": "u_456",
  "query_text": "machine learning",
  "num_results": 1230000000,
  "query_time_ms": 42,
  "cache_hit": true,
  "results": [
    {"position": 1, "url": "en.wikipedia.org/...", "clicked": true, "dwell_time_ms": 5230}
  ],
  "region": "us",
  "language": "en"
}
```

**Distributed tracing** (Jaeger):
```
Query execution trace:
  total: 42ms
  ├─ query_parse: 1ms
  ├─ cache_lookup: 2ms (hit)
  └─ (cache hit, result ready)

Query miss trace:
  total: 95ms
  ├─ query_parse: 1ms
  ├─ cache_lookup: 2ms (miss)
  ├─ shard_queries: 50ms (parallel)
  │  ├─ shard_23 ("machine"): 48ms
  │  └─ shard_45 ("learning"): 45ms
  ├─ intersection: 5ms
  ├─ ranking (stage 1): 20ms
  ├─ ranking (stage 2): 8ms
  ├─ snippet_gen: 7ms
  └─ serialize: 2ms
```

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Rationale | Alternative |
|----------|--------|-----------|-------------|
| **Index type** | Inverted index | Fast retrieval | Graph DB (slow), Vector search (complex) |
| **Sharding** | Term-based | Even distribution, hot terms handled | Doc-based (uneven recall) |
| **Ranking** | Multi-stage | Balance speed + quality | Single neural model (slow), Static only (poor) |
| **Cache** | LRU with decay | Practical, good hit rate | ML prediction (complex), Simple LRU (poor) |
| **Freshness** | Continuous crawl | Always up-to-date | Batch crawl (stale), On-demand (slow) |
| **Replication** | 3-way | Survive 2 failures | 2-way (risky), 4-way (expensive) |
| **Multi-region** | Active-active | Latency to nearest DC | Active-passive (failover lag) |
| **Query language** | Natural language | User-friendly | Boolean (expert only), Keyword (limited) |

---

## 11. Summary

Google Search is a distributed system indexing 600 billion documents across 100 sharded inverted indices, serving 100K queries per second with <100ms latency. Query execution uses a tiered pipeline: fast retrieval via inverted index lookup, lightweight ranking with PageRank and CTR signals, and optional neural ranking on top candidates. Caching is crucial: 80% hit rate on top 100M queries via distributed Redis. The ranking algorithm combines BM25 relevance, static signals (PageRank, domain authority), and neural networks (BERT) for precision. Replication (3-way) and multi-region deployment ensure 99.99% availability. Real-time analytics (BigQuery) feed back into ranking via click data and impressions.

---

## 12. References

- Google Search Architecture (academic papers): https://ai.google/research/
- BigTable: Distributed storage system for structured data: https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/
- MapReduce: Simplified data processing on large clusters: https://research.google/pubs/mapreduce-simplified-data-processing-on-large-clusters/
- PageRank algorithm: https://en.wikipedia.org/wiki/PageRank
- Elasticsearch documentation: https://www.elastic.co/guide/en/elasticsearch/reference/current/
- Lucene Search Engine: https://lucene.apache.org/
- BERT: https://ai.google/research/pubs/bert-pre-training-of-deep-bidirectional-transformers-for-language-understanding/
- Web Crawling at Scale: https://en.wikipedia.org/wiki/Web_crawler
- Information Retrieval textbook by van Rijsbergen: http://www.dcs.gla.ac.uk/Keith/Preface.html
- Designing Data-Intensive Applications by Martin Kleppmann (chapters on search systems)
