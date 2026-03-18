# System Design: Ads Aggregation System (Google Ads / Facebook Ads)

## 1. Requirements Clarification

### Functional Requirements (FRs)
- Match user queries/placements with relevant ads in real-time (<50ms)
- Support multiple ad types: search ads, display ads, video ads
- Provide click/impression tracking and bidding
- Serve contextually relevant ads based on keywords, user interests, device
- Rank ads by relevance score and bid amount
- Support A/B testing and campaign management
- Handle budget constraints and pacing

### Non-Functional Requirements (NFRs)
- **Availability**: 99.99% uptime (ads must always show)
- **Latency**: <50ms p99 to fetch and rank top 3 ads
- **Scale**: 10M ad requests/sec, 5M advertisers, 100M ad campaigns
- **Consistency**: Eventual consistency acceptable (1-5 min delay for budget updates)
- **Cost**: Optimize for cost per ad impression
- **Quality**: Maintain ad quality score and user experience

### Out of Scope
- Fraud detection and click fraud prevention
- Machine learning model training pipeline
- Dynamic bidding optimization algorithms
- Payment processing and billing
- Complex attribution modeling

---

## 2. Back-of-the-Envelope Estimation

### Traffic Estimates
- **Ad Requests/sec**: 10M RPS (100B ad requests/day)
- **Concurrent Ad Auctions**: 300k (10M RPS × 30ms = 300k concurrent)
- **Impressions/day**: 40B (40% of requests show ads)
- **Clicks/day**: 1.2B (3% CTR)
- **Advertisers**: 5M (each with 20 campaigns = 100M campaigns)
- **Active Users**: 2B (generating requests)

### Storage Estimation
- **Campaign Data**: 100M campaigns × 5KB = 500 GB
  - Campaign settings, budget, bid, targeting rules
- **Ad Creative**: 100M ads × 10KB (text + metadata) = 1 TB
  - Headlines, descriptions, display URLs
- **User Profiles**: 2B users × 1KB = 2 TB
  - Interests, demographics, browsing history
- **Impression Log**: 40B impressions/day × 100 bytes = 4 TB/day
  - Archival: 365 days = 1.5 PB
- **Click Log**: 1.2B clicks/day × 150 bytes = 180 GB/day
  - Archival: 365 days = 66 TB

### Bandwidth Estimation
- **Ad Request**: 10M RPS × 1 KB = 10 Gbps inbound
- **Ad Response**: 10M RPS × 50 KB = 500 Gbps outbound
  - Contains: ad content, creative assets, tracking pixels
- **Budget Updates**: 100k updates/sec × 200 bytes = 20 Mbps

### Cache Requirements
- **Campaign Index**: 100M campaigns × 500 bytes = 50 GB
- **User Interest Index**: 2B users × 2KB interests = 4 TB
- **Hot Ads Cache**: Top 10M ads × 10KB = 100 GB
- **Bid Floor Cache**: 5M advertisers × 1KB = 5 GB

---

## 3. API Design

### Ad Request API

```
# Request Ads
POST /api/v1/ads/request
Content-Type: application/json

Request:
{
  "request_id": "req_abc123",
  "user_id": "user_12345",
  "device": {
    "type": "mobile",
    "os": "iOS",
    "carrier": "Verizon"
  },
  "placement": {
    "page_type": "search_results",
    "keywords": ["iphone cases"],
    "url": "https://example.com/search?q=iphone"
  },
  "context": {
    "country": "US",
    "city": "San Francisco",
    "interests": ["tech", "shopping"],
    "price_range": "50-200"
  },
  "available_slots": 3,
  "auction_type": "second_price"
}

Response:
{
  "request_id": "req_abc123",
  "ads": [
    {
      "ad_id": "ad_1",
      "campaign_id": "camp_123",
      "advertiser_id": "adv_456",
      "rank": 1,
      "headline": "Best iPhone Cases Online",
      "description": "Premium protective cases, free shipping",
      "display_url": "example-ads.com/iphone-cases",
      "landing_url": "https://advertiser.com/iphone-cases",
      "relevance_score": 0.89,
      "bid_amount_cents": 250,
      "impression_tracking_url": "https://tracking.ads/imp/abc123",
      "click_tracking_url": "https://tracking.ads/click/abc123"
    },
    {
      "ad_id": "ad_2",
      "campaign_id": "camp_124",
      "rank": 2,
      "headline": "Durable Phone Protection",
      "description": "Military-grade cases, 30-day returns",
      "relevance_score": 0.85,
      "bid_amount_cents": 220
    },
    {
      "ad_id": "ad_3",
      "campaign_id": "camp_125",
      "rank": 3,
      "headline": "Affordable Phone Covers",
      "description": "Budget-friendly options, bulk discounts",
      "relevance_score": 0.78,
      "bid_amount_cents": 180
    }
  ],
  "auction_id": "auction_xyz789",
  "served_at": 1710704400000
}
```

### Campaign Management API

```
# Create Campaign
POST /api/v1/campaigns
Request:
{
  "advertiser_id": "adv_456",
  "name": "iPhone Cases - Q1 2026",
  "budget_cents": 500000,
  "daily_budget_cents": 50000,
  "bid_strategy": "maximize_clicks",
  "target_cpc_cents": 50,
  "status": "active",
  "start_date": "2026-03-17",
  "end_date": "2026-06-30",
  "targeting": {
    "keywords": ["iphone cases", "phone protection"],
    "interests": ["shopping", "tech"],
    "geographic": ["US", "CA"],
    "devices": ["mobile", "desktop"]
  },
  "ads": [
    {
      "headline": "Best iPhone Cases Online",
      "description": "Premium cases, free shipping",
      "display_url": "example.com/iphone",
      "landing_url": "https://advertiser.com/cases"
    }
  ]
}

Response:
{
  "campaign_id": "camp_123",
  "status": "active",
  "created_at": "2026-03-17T14:30:00Z"
}

# Update Budget
PATCH /api/v1/campaigns/{campaign_id}/budget
Request:
{
  "daily_budget_cents": 75000,
  "total_budget_cents": 750000
}

Response: { "status": "ok" }

# Track Metrics
GET /api/v1/campaigns/{campaign_id}/metrics
Query: { from: "2026-03-01", to: "2026-03-17" }

Response:
{
  "campaign_id": "camp_123",
  "impressions": 5000000,
  "clicks": 150000,
  "ctr": 0.03,
  "spend_cents": 7500000,
  "conversions": 4500,
  "roi": 2.5
}
```

### User Interaction API

```
# Log Impression
POST /api/v1/events/impression
{
  "request_id": "req_abc123",
  "ad_id": "ad_1",
  "campaign_id": "camp_123",
  "user_id": "user_12345",
  "timestamp": 1710704400000
}

# Log Click
POST /api/v1/events/click
{
  "request_id": "req_abc123",
  "ad_id": "ad_1",
  "user_id": "user_12345",
  "timestamp": 1710704405000,
  "cpc_cents": 250
}

# Log Conversion
POST /api/v1/events/conversion
{
  "click_id": "click_xyz",
  "ad_id": "ad_1",
  "campaign_id": "camp_123",
  "conversion_value_cents": 15000,
  "timestamp": 1710704600000
}
```

---

## 4. Data Model / Schema Design

### Technology Choices
- **Campaign Data**: PostgreSQL (strong consistency for budgets)
- **Ad Index**: Elasticsearch (for keyword matching)
- **User Profiles**: Redis (real-time interests, fast lookup)
- **Impression/Click Logs**: Cassandra (write-heavy, time-series)
- **Real-time Auction**: In-memory data structure (pre-loaded index)

### Core Schema

#### Campaigns Table (PostgreSQL)
```sql
CREATE TABLE campaigns (
  campaign_id BIGINT PRIMARY KEY,
  advertiser_id BIGINT NOT NULL,
  campaign_name VARCHAR(255),
  status VARCHAR(50), -- active, paused, archived

  -- Budget
  total_budget_cents BIGINT,
  daily_budget_cents BIGINT,
  spent_cents BIGINT DEFAULT 0,
  daily_spent_cents BIGINT DEFAULT 0,

  -- Bidding
  bid_strategy VARCHAR(50), -- cpc, cpm, cpa
  target_cpc_cents INT,
  max_bid_cents INT,

  -- Targeting
  keywords TEXT[], -- ARRAY type
  interests TEXT[],
  geographic_targets TEXT[],
  device_targets TEXT[],

  -- Dates
  start_date DATE,
  end_date DATE,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,

  FOREIGN KEY (advertiser_id) REFERENCES advertisers(advertiser_id),
  INDEX idx_advertiser_status (advertiser_id, status),
  INDEX idx_created_at (created_at)
) PARTITION BY RANGE (YEAR(created_at));

CREATE TABLE daily_budget_tracking (
  campaign_id BIGINT,
  date DATE,
  spent_cents BIGINT,
  impressions INT,
  clicks INT,
  PRIMARY KEY (campaign_id, date),
  FOREIGN KEY (campaign_id) REFERENCES campaigns(campaign_id)
);
```

#### Ads Table (PostgreSQL + Elasticsearch)
```sql
CREATE TABLE ads (
  ad_id BIGINT PRIMARY KEY,
  campaign_id BIGINT NOT NULL,
  status VARCHAR(50),

  -- Creative Content
  headline VARCHAR(255) NOT NULL,
  description TEXT,
  display_url VARCHAR(512),
  landing_url VARCHAR(2048),
  image_url VARCHAR(2048),

  -- Quality Metrics
  quality_score INT, -- 1-10
  click_through_rate FLOAT,
  conversion_rate FLOAT,

  -- Metadata
  created_at TIMESTAMP,
  updated_at TIMESTAMP,

  FOREIGN KEY (campaign_id) REFERENCES campaigns(campaign_id),
  INDEX idx_campaign_status (campaign_id, status),
  INDEX idx_quality_score (quality_score DESC)
);
```

#### Impression/Click Events (Cassandra - Time-Series)
```
CREATE TABLE impressions (
  event_id UUID PRIMARY KEY,
  date DATE,
  hour INT,
  campaign_id BIGINT,
  ad_id BIGINT,
  user_id BIGINT,
  request_id VARCHAR(255),
  timestamp BIGINT,
  click_tracking_url VARCHAR(2048),

  PRIMARY KEY ((campaign_id, date), hour, timestamp)
) WITH CLUSTERING ORDER BY (hour DESC, timestamp DESC);

CREATE TABLE clicks (
  event_id UUID PRIMARY KEY,
  date DATE,
  hour INT,
  campaign_id BIGINT,
  ad_id BIGINT,
  user_id BIGINT,
  click_id VARCHAR(255) UNIQUE,
  cpc_cents INT,
  timestamp BIGINT,

  PRIMARY KEY ((campaign_id, date), hour, timestamp)
) WITH CLUSTERING ORDER BY (hour DESC, timestamp DESC);
```

#### User Interests (Redis)
```
# Redis Structure
Hash: user:{user_id}:interests
  - "tech": 5 (score)
  - "shopping": 4
  - "fitness": 2

Set: interest:{interest_name}:users
  - user_1
  - user_2
  - user_3 (hundreds of millions)

Hash: user:{user_id}:profile
  - "age_range": "25-34"
  - "country": "US"
  - "device": "mobile"
  - "last_active": 1710704400000
```

#### Campaign Index (In-Memory, Pre-loaded)
```
Structure: Hash Map with sharding
- Key: keyword -> List<CampaignID>
- Key: interest -> List<CampaignID>
- Value: { campaign_id, budget_remaining, bid, quality_score }

Example:
"iphone cases" -> [camp_123, camp_124, camp_125]
   -> Campaign 123: { bid: 250, budget: 40k, quality: 8 }
   -> Campaign 124: { bid: 220, budget: 60k, quality: 9 }
   -> Campaign 125: { bid: 180, budget: 30k, quality: 7 }
```

---

## 5. High-Level Design

### Architecture Diagram

```
┌────────────────────────────────────────────────────────────────────┐
│              USERS / PUBLISHERS (10M requests/sec)                  │
│  Web pages, Mobile apps, Search results, Social feeds               │
└────────────────────────┬───────────────────────────────────────────┘
                         │
        ┌────────────────▼──────────────────┐
        │   API Gateway (with rate limiting)│
        │   - DeDoS protection              │
        │   - Request validation            │
        │   - Load balancing                │
        └────────────────┬──────────────────┘
                         │
        ┌────────────────▼──────────────────┐
        │    Ad Request Handler (400 nodes) │
        │  - User context enrichment        │
        │  - Contextual ad retrieval        │
        │  - Auction orchestration          │
        └────────────────┬──────────────────┘
                         │
        ┌────────────────┼──────────────────┐
        │                │                  │
        ▼                ▼                  ▼
    ┌──────────┐   ┌──────────┐   ┌──────────┐
    │Campaign  │   │User      │   │Ad        │
    │Index     │   │Interest  │   │Relevance │
    │(In-Mem)  │   │Cache     │   │Ranker    │
    │ 200MB    │   │(Redis)   │   │          │
    └──────────┘   └──────────┘   └──────────┘
        │                │                  │
        ▼                ▼                  ▼
    ┌──────────────────────────────────────────────┐
    │     AUCTION ENGINE                           │
    │  1. Bid-based ranking (auction logic)         │
    │  2. Budget constraints enforcement            │
    │  3. Quality score adjustments                 │
    │  4. Pacing and frequency capping              │
    │  5. Diversity constraints                     │
    └──────────┬───────────────────────────────────┘
               │
        ┌──────▼──────────────────┐
        │  Result Ranker           │
        │  - Relevance + Bid score │
        │  - Deduplication         │
        │  - Final ranking (top 3) │
        └──────┬──────────────────┘
               │
        ┌──────▼──────────────────┐
        │  Response Formatter      │
        │  - Add tracking URLs     │
        │  - Compress response     │
        └──────┬──────────────────┘
               │
        ┌──────▼──────────────────────────────────────┐
        │         RESPONSE (10M RPS × 50KB = 500 Gbps)│
        └──────┬──────────────────────────────────────┘
               │
    ┌──────────┼──────────────────┐
    │          │                  │
    ▼          ▼                  ▼
  User      Impression/Click    Event Processing
  Browser   Tracking Pixel      (async)
           (beacon)
               │
        ┌──────▼──────────────────┐
        │ Event Logger Service    │
        │ - Deduplicate events    │
        │ - Batch writes          │
        └──────┬──────────────────┘
               │
        ┌──────▼──────────────────┐
        │  Analytics Pipeline     │
        │ - Cassandra (events)    │
        │ - PostgreSQL (agg)      │
        │ - Budget tracking       │
        └────────────────────────┘

┌────────────────────────────────────────────┐
│      CAMPAIGN MANAGEMENT LAYER              │
│  - Campaign CRUD (PostgreSQL)               │
│  - Budget enforcement                       │
│  - Index updates                            │
│  - Quality scoring                          │
└────────────────────────────────────────────┘
```

### Component Table

| Component | Purpose | Tech | Scale |
|-----------|---------|------|-------|
| **API Gateway** | Validate, throttle, route requests | Kong / AWS ALB | 10M RPS |
| **Request Handler** | Parse user context, enrich data | Node.js (400 instances) | 25k RPS/instance |
| **Campaign Index** | Fast keyword/interest → campaign lookup | In-memory Hash Map | 200MB, 100M campaigns |
| **User Interests** | Real-time user interest cache | Redis Cluster (16 shards) | 2B users, 1M ops/sec |
| **Auction Engine** | Run bidding auction logic | Custom service (1,000 nodes) | 10k auctions/sec/node |
| **Relevance Ranker** | Score ads by relevance | ML model service | 1k TPS |
| **Budget Tracker** | Enforce daily/total budgets | PostgreSQL + Redis | 100k budget updates/sec |
| **Event Logger** | Log impressions/clicks | Kafka + Cassandra | 10B events/day |
| **Analytics DB** | Campaign performance metrics | PostgreSQL (OLAP) | Historical analytics |
| **Ad Quality** | Compute and update quality scores | Spark jobs (daily) | 100M ads |

### Core Workflow

#### Mermaid Sequence Diagram

```mermaid
sequenceDiagram
    actor User as User (Browser)
    participant Gateway as API Gateway
    participant Handler as Request Handler
    participant Index as Campaign Index
    participant Interests as Redis (Interests)
    participant Ranker as Relevance Ranker
    participant Auction as Auction Engine
    participant Logger as Event Logger
    participant Cassandra as Cassandra (Events)

    User->>Gateway: GET /page?keywords=iphone+cases
    Gateway->>Handler: POST /api/v1/ads/request (10M/sec)

    Handler->>Index: Get campaigns for "iphone cases"
    Index-->>Handler: [camp_123, camp_124, camp_125] (15ms)

    Handler->>Interests: GET user_12345:interests
    Interests-->>Handler: {tech: 5, shopping: 4} (2ms)

    Handler->>Index: Get campaigns for {tech, shopping}
    Index-->>Handler: [camp_126, camp_127, camp_128] (8ms)

    Handler->>Ranker: Score ads for relevance
    Ranker-->>Handler: [0.89, 0.85, 0.78] (5ms)

    Handler->>Auction: Run second-price auction
    Auction-->>Handler: Winning bids [250, 220, 180] (10ms)

    alt Budget Check
        Auction->>Cassandra: Check daily spend
        Cassandra-->>Auction: 40M of 50M remaining
    end

    Handler-->>User: Response with 3 ads (total p99: 50ms)
    User->>User: Render ads on page

    User->>Logger: impression tracking pixel
    Logger->>Cassandra: Log impression event

    alt User Clicks Ad
        User->>Logger: click tracking URL
        Logger->>Cassandra: Log click event
        Logger->>Handler: Decrement budget for campaign
    end
```

#### Step-by-Step Workflow

1. **Request Arrives at API Gateway**
   - Rate limiting per publisher (prevent abuse)
   - DDoS protection enabled
   - Forward to nearest request handler

2. **Request Handler Enriches Context**
   - Fetch user interests from Redis (2ms)
   - Get device/location context
   - Parse keywords/placement info

3. **Campaign Index Lookup**
   - Look up campaigns matching keywords (8ms)
   - Look up campaigns matching interests (8ms)
   - Filter by targeting rules (geography, device, age)
   - Result: 50-200 candidate campaigns

4. **Relevance Scoring**
   - ML model scores each ad (5ms)
   - Considers: keyword match, user interests, historical CTR
   - Filters out low-quality ads

5. **Auction Execution**
   - Run second-price auction
   - Rank by (quality_score × bid) (10ms)
   - Enforce budget constraints (real-time check)
   - Apply pacing (if daily budget near limit)

6. **Response Formation**
   - Select top 3 ads
   - Add impression/click tracking URLs
   - Compress response (50KB)

7. **Event Tracking**
   - Browser sends impression pixel (within 100ms)
   - Logger receives, deduplicates, batches
   - Writes to Cassandra (asynchronous)

8. **Click Handling**
   - User clicks ad, hits tracking URL
   - Logger records click (timestamp, CPC, user)
   - Decrement campaign budget
   - Return redirect to landing URL

---

## 6. Deep Dive: Critical Components

### Component 1: Auction Engine (Bidding Logic)

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Auction Type** | Second-price vs First-price | Second-price (incentive compatible, simpler for advertisers) |
| **Ranking Formula** | Bid × Quality vs Bid + Quality | Bid × Quality × Relevance (maximize value) |
| **Budget Enforcement** | Strict vs Soft limits | Soft limit with pacing (allow brief overage) |
| **Frequency Cap** | Per user vs Per request | Per user (prevent ad fatigue, 5 ads/day max) |
| **Parallelization** | Sequential vs Parallel | Parallel (1,000 node cluster, 10k auctions/sec/node) |

**Ranking Score Formula:**
```
final_score = bid_cents × quality_score × relevance_score × budget_multiplier × frequency_multiplier

Where:
  bid_cents: Advertiser's max bid (250 cents = $2.50)
  quality_score: 0.5-1.5 (based on historical CTR, landing page quality)
  relevance_score: 0.7-1.0 (ML model output)
  budget_multiplier: 0.5-1.0 (if daily budget near limit, reduce multiplier)
  frequency_multiplier: 0.0-1.0 (if user saw ad recently, reduce multiplier)

Example:
Campaign 123: 250 × 0.9 × 0.89 × 1.0 × 1.0 = 200.25
Campaign 124: 220 × 1.0 × 0.85 × 1.0 × 1.0 = 187.00
Campaign 125: 180 × 0.8 × 0.78 × 1.0 × 0.8 = 89.28
```

### Component 2: Budget Tracking & Enforcement

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Update Frequency** | Real-time vs Batch | Real-time (check every 100ms per campaign) |
| **Consistency Model** | Strong vs Eventual | Eventual (5-10 min staleness acceptable) |
| **Overflow Allowance** | Strict vs 10% buffer | 10% buffer (prevent underspend due to variance) |
| **Staleness Handling** | Refresh vs Cache | Cache with 5-min TTL + hourly refresh |
| **Concurrency** | Pessimistic vs Optimistic | Optimistic (accept occasional overage) |

**Budget Tracking Logic:**
```python
def check_budget(campaign_id, bid_amount):
    # Check in-memory cache (updated every 5 min)
    daily_spent = redis.get(f"campaign:{campaign_id}:daily_spent")
    daily_budget = redis.get(f"campaign:{campaign_id}:daily_budget")

    # Apply 10% buffer
    effective_budget = daily_budget * 1.10

    # Estimate spend based on bid
    estimated_spend = bid_amount * expected_ctr  # 3% CTR assumption

    if daily_spent + estimated_spend > effective_budget:
        return False  # Reject bid

    return True
```

### Component 3: Campaign Index (In-Memory Optimization)

| Aspect | Trade-off | Decision |
|--------|-----------|----------|
| **Index Size** | 200MB vs 500MB | 200MB (only active campaigns, aggressive filtering) |
| **Update Latency** | 1sec vs 30sec | 30sec (acceptable lag, reload entire index) |
| **Shard Count** | 16 vs 64 | 64 shards (reduce lock contention) |
| **Data Structure** | Hash Map vs Trie | Hash Map (simpler, fast lookups) |
| **Compression** | Compressed vs Uncompressed | Uncompressed (speed > memory) |

**Memory Layout:**
```
Campaign Index (200MB):
  - Keywords Index: 2M keywords × 50 campaign_ids × 8 bytes = 800MB
    (compressed to 200MB with bloom filters)
  - Interests Index: 10k interests × 5k campaign_ids × 8 bytes = 400MB
    (compressed to 100MB)
  - Campaign Data: 100M campaigns × 200 bytes = 20GB
    (store only active campaigns in hot cache: 100k × 200 bytes = 20MB)

Total: ~200MB (hot index), 20GB (full data on disk)
```

---

## 7. Scalability & Performance

### Scaling Per Layer

#### API Gateway
- **Current**: AWS ALB + Kong
- **Capacity**: 10M RPS (managed by AWS, auto-scales)
- **Latency**: <5ms p99

#### Request Handler (400 nodes)
- **RPS per node**: 25k
- **Total capacity**: 10M RPS
- **Vertical scaling**: 96 vCPU machines
- **Latency**: <50ms p99 (including all I/O)

#### Campaign Index
- **Size**: 200MB (in-memory)
- **Shards**: 64
- **Lookup time**: <1ms per lookup
- **Update frequency**: Every 30 seconds

#### Auction Engine (1,000 nodes)
- **Auctions per node**: 10k/sec
- **Total capacity**: 10M/sec
- **Parallelization**: Lock-free data structures
- **Latency**: <10ms p99 per auction

#### Event Logger (Kafka)
- **Throughput**: 10B events/day = 115k events/sec
- **Partitions**: 1,000 (10M RPS ÷ 10k events/partition)
- **Retention**: 3 days (for replay)

### Optimization Strategies

**Index Pre-loading:**
```
At startup:
1. Load campaign index from S3 (200MB)
2. Load top 1M advertisers' budgets from Redis
3. Warm up JIT compilation (30s warmup)
4. Begin accepting traffic gradually (1 min ramp)

Every 30s:
- Poll Redis for budget updates
- Reload campaign index from S3 if changed
```

**Query Optimization:**
```
Ad Request Path (50ms target):
  - Context enrichment: 10ms (Redis gets)
  - Index lookup: 8ms (campaign candidates)
  - Relevance scoring: 5ms (ML model)
  - Auction: 10ms (ranking, budget check)
  - Response formatting: 5ms
  - Network latency: 12ms (included in p99)

  Total: 50ms p99
```

**Caching Strategy:**
```
Campaign Index: In-memory (reload every 30s)
User Interests: Redis (update every 1 day)
Budget Cache: Redis (update every 5 min)
Quality Scores: PostgreSQL (compute daily)
Impression Logs: Cassandra (append-only, no cache needed)
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios & Mitigation

| Failure | Impact | Detection | Recovery |
|---------|--------|-----------|----------|
| **Index Node Fails** | Ads can't be fetched for that shard | Health check every 10s | Failover to replica (5sec) |
| **Auction Engine Down** | Can't serve ads | No auction response timeout | Return cached top 10 ads |
| **Budget Update Delayed** | Ads served past budget | Lag monitoring | Soft limit buffer (10%) |
| **Cassandra Down** | Events not logged | Write timeout | Buffer to Kafka, replay later |
| **User Context Unavailable** | Missing targeting data | Redis timeout | Use default context (neutral) |
| **ML Model Timeout** | Can't score relevance | Model response timeout | Use pre-computed score (1 day old) |
| **Network Partition** | Split-brain in auction | Heartbeat timeout (5s) | Consistent hash reduces requests |

### Data Durability

| Component | Durability | RPO | RTO |
|-----------|-----------|-----|-----|
| **Campaign Config (PG)** | 99.99999% (sync replicas) | 0 | <5 min |
| **Event Logs (Cassandra)** | 99.999% (RF=3) | <1 min | <1 hour (replay) |
| **Budget Tracking (Redis)** | 99% (acceptable loss) | <5 min | <1 min (regenerate) |
| **Campaign Index (S3)** | 99.9999% (11-9s) | <30 sec | <1 min (reload) |

---

## 9. Monitoring & Observability

### Key Metrics Table

| Category | Metric | Threshold | Alert |
|----------|--------|-----------|-------|
| **Latency** | p50 ad request | <25ms | >40ms for 2min |
| | p99 ad request | <50ms | >100ms for 2min |
| | Auction latency | <10ms p99 | >20ms for 1min |
| **Throughput** | Requests/sec | 10M | >11M for 5min |
| | Impressions/sec | 4M | <3.5M (drop) |
| | Clicks/sec | 120k | <100k (suspicious) |
| **Quality** | Invalid requests | <0.01% | >0.1% for 1min |
| | Auction errors | <0.001% | >0.01% for 1min |
| | Budget accuracy | <2% overage | >5% overage for 1hr |
| **Business** | Fill rate | >80% | <75% for 1hr |
| | CTR per campaign | Historic ±5% | >10% change for 1day |
| | eCPM (revenue/1k) | >$10 | <$8 for 1day |

### Logging & Tracing

**Event Log Structure (Cassandra):**
```json
{
  "event_id": "evt_abc123",
  "event_type": "impression",
  "timestamp": 1710704400000,
  "request_id": "req_xyz789",
  "user_id": "user_12345",
  "campaign_id": "camp_123",
  "ad_id": "ad_1",
  "publisher_id": "pub_456",
  "auction_id": "auction_xyz",
  "bid_amount_cents": 250,
  "cpc_cents": 250,
  "quality_score": 0.9,
  "relevance_score": 0.89,
  "final_rank": 1,
  "device_type": "mobile",
  "country": "US"
}
```

---

## 10. Trade-offs & Alternatives

| Decision | Chosen | Alternative | Rationale |
|----------|--------|-------------|-----------|
| **Auction Type** | Second-price | First-price | Second-price simpler for advertisers, less cutthroat bidding |
| **Index Storage** | In-memory + S3 | Redis only | In-memory faster, S3 cheaper backup |
| **Event Storage** | Cassandra | HBase | Cassandra better for write-heavy, time-series |
| **Ranking Model** | ML-based | Rule-based | ML captures complex patterns (CTR, quality) |
| **Budget Precision** | Eventual consistency | Strong consistency | Strong consistency slower, eventual sufficient |
| **Frequency Cap** | Redis-backed | Bloom filter | Redis allows precise tracking, simpler |
| **Latency Target** | 50ms | 100ms | 50ms acceptable for user experience |

---

## 11. Summary

This ads aggregation system matches 10M ad requests/sec to 100M campaigns using a high-performance in-memory campaign index (200MB), real-time auction engine with budget enforcement, and ML-based relevance ranking. The system achieves <50ms p99 latency through pre-loaded indexes, parallel auction processing (1,000 nodes), and cache-based budget tracking (eventual consistency with 10% buffer). Data durability is ensured via PostgreSQL for campaign metadata, Cassandra RF=3 for event logs, and S3 backups for campaign index. The architecture scales horizontally at every layer with ~99.99% availability through automated failover and graceful degradation.

---

## 12. References

- "How Google Ads Auction Works": https://support.google.com/adwords/answer/1752122
- "The Anatomy of an Ad Exchange": https://en.wikipedia.org/wiki/Ad_exchange
- "Second-Price Auction": https://en.wikipedia.org/wiki/Vickrey_auction
- "Building a Real-Time Bidding Engine": https://tech.meituan.com/2016/04/21/data-intensive-application.html
- Designing Data-Intensive Applications (Kleppmann): https://dataintensive.dev/
- "Google Ads Quality Score": https://support.google.com/google-ads/answer/140351
- "Cassandra for Time-Series Data": https://cassandra.apache.org/
- "Real-Time Bidding Landscape": https://www.iab.com/wp-content/uploads/2016/03/OpenRTB-Native-Ads-Specification-Final-1.0.pdf
