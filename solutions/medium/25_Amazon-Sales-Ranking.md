# System Design: Amazon Sales Ranking by Category

## 1. Requirements Clarification

### Functional Requirements (FRs)
- Display top N (50, 100, 500) best-selling products per category
- Update rankings in near real-time (refresh every hour)
- Support multiple ranking categories: Overall, New Releases, Movers & Shakers
- Filter by: Date range, region, price tier, brand
- Historical ranking trends (position changes over time)
- API to retrieve ranked products with rank metadata
- Web display of "Best Sellers" category page

### Non-Functional Requirements (NFRs)
- **Latency**: Ranking API < 500ms P99
- **Availability**: 99.9% uptime
- **Consistency**: 1-hour eventual consistency (rankings can be stale)
- **Throughput**: 50K RPS for ranking queries
- **Storage**: 5 years of ranking history (100MB/day × 365 × 5 = 180GB)
- **Accuracy**: Aggregate sales from all regions

### Out of Scope
- Personalized rankings (covered by recommendation engine)
- Fraud detection in sales (separate system)
- Real-time sales analytics dashboard
- Seller-specific sales rankings
- International tax/pricing adjustments

---

## 2. Back-of-the-Envelope Estimation

### Scale & Traffic
- **Categories**: ~30,000 product categories
- **Products per category**: ~100 (avg), 1000 (large categories)
- **Total products ranked**: 30M
- **Rank refresh frequency**: Hourly (1440 updates/day)
- **API RPS**:
  - Category rankings: 30K RPS
  - Historical trends: 10K RPS
  - Admin ranking adjustments: 100 RPS
  - **Total: ~50K RPS**

### Storage Estimation

| Component | Quantity | Size | Total |
|-----------|----------|------|-------|
| Current Rankings | 30K categories × 500 products | 5KB/entry | 75GB |
| Product Sales Data | 30M products × last 90 days | 1KB/day | 2.7TB |
| Ranking History | 30K categories × 500 products × 365 days × 5 years | 5KB | 27TB |
| Sales Events (raw) | 10B orders/year × 2.5 items | 1KB/event | 25TB/year |
| Cache (hot rankings) | 30K categories × top 50 | 1KB | 1.5GB |
| **Total Database** | — | — | **~30TB** |
| **Archive Storage** | — | — | **100TB+** |

### Bandwidth Estimation
- **Ranking API responses**: 50K RPS × 100KB = 5 Gbps
- **Image delivery** (thumbnails): 30K RPS × 20KB = 600 Mbps
- **Admin portal**: 100 RPS × 200KB = 20 Mbps
- **Total**: ~6 Gbps baseline

### Computation & Aggregation
- **Sales data sources**: 30 regional warehouses + online
- **Aggregation**: 30M products × 1KB sales data = 30GB per aggregation
- **Computation**: Sort 1M products/category = O(n log n) = 20M comparisons per category
- **Total per run**: 30K categories × 20M ops = 600B operations
- **Time available**: 1 hour (3600 seconds) → need 166M ops/sec
- **Parallelization**: 100 worker threads × 2M ops/thread/sec = feasible

---

## 3. API Design

### REST Endpoints

#### Get Ranked Products
```
GET /api/v1/categories/:category_id/best-sellers?limit=50&offset=0&region=US
- Query Params:
  - limit: 50 (default), 100, 500
  - offset: 0 (pagination)
  - region: US, EU, APAC, JP, IN (optional, global if not specified)
  - time_range: 1d, 7d, 30d (default: 7d)
  - refresh: true (force latest, useful for testing)

- Response: {
    category_id, category_name,
    rank_metadata: {
      generated_at, refresh_interval, is_stale: false
    },
    products: [
      {
        rank: 1,
        product_id, asin, title, brand,
        current_price, original_price,
        rating, review_count,
        sales_volume_estimate, rank_change: +2,
        thumbnail_url, is_prime_eligible,
        rank_score: 95.2
      },
      ...
    ]
  }

Status Codes:
- 200: Success
- 304: Cached (if-modified-since)
- 404: Category not found
- 429: Rate limit exceeded
```

#### Get Ranking Trends
```
GET /api/v1/categories/:category_id/ranking-trends/:product_id
- Query Params:
  - days: 30 (default)
  - region: US (optional)

- Response: {
    product_id, asin, title,
    trends: [
      { date, rank, sales_volume, rank_score }
    ],
    current_rank: 1,
    avg_rank_last_7d: 1.5,
    rank_momentum: "rising" | "stable" | "falling"
  }
```

#### Get Multiple Categories
```
GET /api/v1/categories/best-sellers?category_ids=1,2,3&limit=10
- Response: {
    categories: [
      { category_id, category_name, products: [...] }
    ]
  }
```

#### Get Category Info
```
GET /api/v1/categories/:category_id
- Response: {
    id, name, parent_id, image_url,
    product_count, last_rank_update
  }
```

#### Admin: Trigger Manual Refresh
```
POST /api/v1/admin/categories/:category_id/refresh-rankings
- Requires: Admin auth token
- Response: { status: "queued", job_id }

GET /api/v1/admin/jobs/:job_id
- Response: { id, status: "running|completed", progress: 75% }
```

#### Admin: View Ranking Computation Stats
```
GET /api/v1/admin/rankings/stats
- Response: {
    total_categories: 30000,
    updated_last_hour: 1440,
    avg_computation_time_ms: 45,
    next_refresh_at, last_refresh_duration_ms
  }
```

---

## 4. Data Model / Schema Design

### Database Choice
- **Primary DB**: PostgreSQL (current rankings, products metadata)
- **Time-Series DB**: TimescaleDB (ranking history, trends)
- **Real-Time Aggregation**: Spark Streaming (sales events)
- **Cache**: Redis (hot rankings, computation status)
- **Object Storage**: S3 (intermediate aggregation results)
- **OLAP**: Redshift or ClickHouse (historical analysis)

### Schema Design

#### Products Table
```sql
CREATE TABLE products (
  id BIGINT PRIMARY KEY,
  asin VARCHAR(20) UNIQUE,
  title VARCHAR(500),
  brand VARCHAR(255),
  primary_category_id INT,
  price DECIMAL(10,2),
  rating FLOAT,
  review_count INT,
  created_at TIMESTAMP,
  INDEX idx_category(primary_category_id)
);
```

#### Categories Table
```sql
CREATE TABLE categories (
  id INT PRIMARY KEY,
  name VARCHAR(255) UNIQUE,
  parent_id INT,
  product_count INT,
  description TEXT,
  image_url TEXT,
  created_at TIMESTAMP,
  INDEX idx_parent(parent_id)
);
```

#### Current_Rankings Table
```sql
CREATE TABLE current_rankings (
  id BIGINT PRIMARY KEY,
  category_id INT NOT NULL,
  product_id BIGINT NOT NULL,
  rank INT NOT NULL,
  rank_score FLOAT,
  sales_volume_estimate INT,
  region VARCHAR(10),
  time_range VARCHAR(10),
  generated_at TIMESTAMP,
  updated_at TIMESTAMP,
  is_current BOOLEAN DEFAULT TRUE,
  FOREIGN KEY (category_id) REFERENCES categories(id),
  FOREIGN KEY (product_id) REFERENCES products(id),
  UNIQUE KEY unique_rank(category_id, product_id, region, time_range),
  INDEX idx_category_rank(category_id, rank),
  INDEX idx_updated_at(updated_at DESC)
);
```

#### Ranking_History Table (TimescaleDB - Time-Series)
```sql
CREATE TABLE ranking_history (
  time TIMESTAMP NOT NULL,
  category_id INT NOT NULL,
  product_id BIGINT NOT NULL,
  rank INT NOT NULL,
  rank_score FLOAT,
  sales_volume INT,
  region VARCHAR(10),
  time_range VARCHAR(10),
  PRIMARY KEY (time, category_id, product_id, region)
) PARTITION BY RANGE (time);

-- Enables efficient range queries and automatic cleanup
SELECT create_hypertable('ranking_history', 'time');
SELECT add_retention_policy('ranking_history', INTERVAL '5 years');
```

#### Sales_Events Table (Streaming Aggregation)
```sql
CREATE TABLE sales_events (
  event_id UUID PRIMARY KEY,
  product_id BIGINT NOT NULL,
  order_id BIGINT,
  quantity INT,
  price DECIMAL(10,2),
  region VARCHAR(10),
  timestamp TIMESTAMP,
  processed BOOLEAN DEFAULT FALSE,
  INDEX idx_product_timestamp(product_id, timestamp),
  INDEX idx_processed(processed)
);
```

#### Ranking_Computation_Log Table
```sql
CREATE TABLE ranking_computation_log (
  id BIGINT PRIMARY KEY,
  started_at TIMESTAMP,
  completed_at TIMESTAMP,
  status VARCHAR(50),
  total_categories INT,
  processed_categories INT,
  errors INT,
  total_duration_ms INT,
  average_category_time_ms INT,
  data_source VARCHAR(100),
  notes TEXT
);
```

#### Ranking_Score_Factors Table (Configuration)
```sql
CREATE TABLE ranking_factors (
  id INT PRIMARY KEY,
  factor_name VARCHAR(100),
  weight FLOAT,
  description TEXT,
  active BOOLEAN DEFAULT TRUE
);

-- Sample data:
INSERT INTO ranking_factors VALUES
(1, 'sales_volume', 0.40, 'Number of units sold in period', true),
(2, 'sales_velocity', 0.25, 'Rate of sales change', true),
(3, 'review_rating', 0.15, 'Average customer rating', true),
(4, 'review_recency', 0.10, 'Freshness of reviews', true),
(5, 'return_rate', -0.05, 'Product return rate (negative)', true),
(6, 'inventory_level', 0.05, 'Stock availability (tiebreaker)', true);
```

---

## 5. High-Level Design

### Architecture Diagram
```
┌─────────────────────────────────────────────────────────────┐
│                   CLIENT LAYER                              │
│          (Web, Mobile, Admin Portal)                         │
└────────────────┬──────────────────────────────────────────┬─┘
                 │ HTTPS                                    │
         ┌───────▼────────┐                        ┌────────▼──────┐
         │ Cache Layer    │                        │  API Gateway  │
         │ (CloudFront)   │                        │  (AWS ALB)    │
         │ Ranking pages  │                        │ Auth, RateLimit
         └────────────────┘                        └────────┬──────┘
                                                           │
            ┌──────────────────┬───────────────────────────┴──────┬────────────┐
            │                  │                                  │            │
        ┌───▼──────┐      ┌────▼──────┐                   ┌──────▼──┐   ┌────▼───┐
        │ Ranking  │      │ Historical │                   │ Ranking │   │ Ranking│
        │ Query    │      │ Trends     │                   │ Engine  │   │ Admin  │
        │ Service  │      │ Service    │                   │ Batch   │   │Portal  │
        │ (50 svcs)│      │(20 svcs)   │                   │(Spark)  │   │(10svcs)│
        └───┬──────┘      └────┬───────┘                   └──────┬──┘   └────┬───┘
            │                  │                                  │           │
            └──────────┬───────┴──────────────┬───────────────────┘           │
                       │                      │                              │
                   ┌───▼──────────────────────▼────┐                         │
                   │   Cache Layer (Redis)         │                         │
                   │ - Hot rankings (30K × 50)     │◄───────────────────────┘
                   │ - Computation status          │
                   │ - Query result cache (5min)   │
                   └───┬──────────────┬────────────┘
                       │              │
            ┌──────────▼──┐     ┌────▼────────┐
            │ PostgreSQL  │     │TimescaleDB  │
            │ - Current   │     │ - History   │
            │   Rankings  │     │ - Trends    │
            │ - Products  │     │ - 5y retain │
            │ - Categories│     │             │
            └──────┬──────┘     └────────────┘
                   │
            ┌──────▼──────────────────────┐
            │   Spark Streaming Cluster   │
            │ Consumes sales events from  │
            │ Kafka, aggregates by        │
            │ product/category/region     │
            │ Every 15 min snapshots      │
            └──────┬─────────────────────┘
                   │
            ┌──────▼──────────────────────┐
            │   Kafka (Event Bus)         │
            │ Sales events from order     │
            │ service (100K events/min)   │
            └─────────────────────────────┘

Batch Processing Pipeline (Hourly):
┌─────────────────────────────────────────────────────────────┐
│  Spark Batch Job (Ranking Computation)                       │
│  Runs every hour @ HH:00                                     │
│                                                               │
│  1. Load sales data (past 7/30 days) from PostgreSQL        │
│  2. For each region (US, EU, APAC, JP, IN)                  │
│  3. For each category:                                       │
│     a. Aggregate: sales_volume, velocity, ratings           │
│     b. Calculate rank_score per product                     │
│     c. Sort by rank_score (descending)                      │
│     d. Assign ranks 1-500                                   │
│  4. Bulk insert into current_rankings                       │
│  5. Insert into ranking_history (TimescaleDB)               │
│  6. Update Redis cache with top 50 per category             │
│  7. Publish rankings_updated event to Kafka                 │
│                                                               │
│  Performance: 30K categories × 1M products = 600B ops       │
│  Time: ~45 minutes (parallelized across 100 cores)         │
└─────────────────────────────────────────────────────────────┘
```

### Component Table

| Component | Technology | Purpose | Scale |
|-----------|-----------|---------|-------|
| Ranking Query Service | Node.js/Go | Serve rankings from cache/DB | 50-100 instances |
| Trends Service | Node.js | Query ranking history | 20-30 instances |
| Admin Portal | React + Node | Manual adjustments, monitoring | 10 instances |
| Ranking Engine (Batch) | Spark + Scala | Hourly ranking computation | 100-core cluster |
| Cache | Redis Cluster | Hot rankings, query cache | 5-10 nodes, 50GB |
| Primary DB | PostgreSQL | Current rankings, products | 5-node replica set |
| Time-Series DB | TimescaleDB | Ranking history (5-year retention) | 3-node cluster |
| Streaming Engine | Kafka + Spark Streaming | Real-time sales aggregation | 5-node Kafka |
| Object Storage | S3 | Intermediate aggregation results | AWS S3 |
| OLAP | Redshift | Historical analysis, reports | On-demand |

### Core Workflow with Sequence Diagram

```mermaid
sequenceDiagram
    participant User as User
    participant Web as Web Client
    participant Gateway as API Gateway
    participant RankSvc as Ranking Service
    participant Cache as Redis Cache
    participant DB as PostgreSQL
    participant TSDb as TimescaleDB

    User->>Web: View "Best Sellers" in Electronics
    Web->>Gateway: GET /categories/123/best-sellers?limit=50

    Gateway->>RankSvc: Retrieve rankings
    RankSvc->>Cache: GET rankings:category:123:50
    alt Cache Hit
        Cache-->>RankSvc: Rankings (fresh, <1 hour old)
    else Cache Miss
        RankSvc->>DB: SELECT * FROM current_rankings WHERE category_id=123 LIMIT 50
        DB-->>RankSvc: Ranked products
        RankSvc->>Cache: SET rankings:category:123:50 (TTL: 1 hour)
    end

    RankSvc-->>Gateway: Format response
    Gateway-->>Web: { products: [...], metadata }
    Web-->>User: Render Best Sellers page

    User->>Web: Check ranking history for Product X
    Web->>Gateway: GET /categories/123/trends/product_456
    Gateway->>RankSvc: Get trends
    RankSvc->>Cache: GET trends:product:456
    alt Cache Miss
        RankSvc->>TSDb: SELECT rank, date FROM ranking_history WHERE product_id=456 ORDER BY time DESC LIMIT 30
        TSDb-->>RankSvc: Historical data
        RankSvc->>Cache: SET trends:product:456 (TTL: 6 hours)
    end
    RankSvc-->>Gateway: Trend data

    par Background: Batch Ranking Update (Hourly)
        Spark->>Kafka: Consume sales_events (past hour)
        Kafka->>Spark: 1M sales events aggregated
        Spark->>DB: SELECT products, sales data
        DB-->>Spark: Current sales metrics

        Spark->>Spark: FOR each category:
        Note over Spark: Compute rank_score per product
        Note over Spark: Sort by rank_score DESC
        Note over Spark: Assign ranks

        Spark->>DB: UPSERT INTO current_rankings
        DB-->>Spark: Updated 30K categories
        Spark->>TSDb: INSERT INTO ranking_history
        TSDb-->>Spark: History recorded
        Spark->>Cache: Invalidate rankings:category:* keys
        Spark->>Kafka: emit rankings_updated event
    end
```

### Core Workflow - Step by Step

1. **Query Ranking (Real-time)**
   - User requests top 50 products in Electronics category
   - API Gateway routes to Ranking Query Service
   - Service checks Redis cache first (< 1ms hit)
   - If hit and not stale (< 1 hour old), return immediately
   - If miss, query PostgreSQL current_rankings table
   - Results formatted with rank, product info, metadata
   - Cached for 1 hour (TTL)

2. **Ranking Computation (Hourly Batch)**
   - Spark job triggered every hour at HH:00
   - Reads sales events from Kafka (past hour: ~100K events)
   - Loads current product prices/ratings from PostgreSQL
   - For each of 30K categories, for each region:
     - Aggregates sales volume, velocity, reviews
     - Calculates weighted rank_score per product
     - Sorts products by score descending
     - Assigns ranks 1, 2, 3, ...
   - Bulk upserts into current_rankings table
   - Inserts time-series data into TimescaleDB
   - Invalidates Redis cache (triggers refresh on next query)
   - Publishes rankings_updated event

3. **Ranking Score Calculation**
   ```
   rank_score = (
       sales_volume_norm × 0.40 +           // 40% of score
       sales_velocity_norm × 0.25 +         // 25% (momentum)
       review_rating_norm × 0.15 +          // 15% (quality)
       review_recency_norm × 0.10 +         // 10% (freshness)
       inventory_norm × 0.05 -              // 5% (availability)
       return_rate_norm × 0.05              // -5% (returns penalize)
   )

   Example:
   Product A: 1000 units/week, 4.8 rating, 10% returns
             → score = 85 → rank 1
   Product B: 500 units/week, 4.6 rating, 15% returns
             → score = 65 → rank 2
   ```

4. **Trends / Historical Data**
   - User queries ranking history for a product
   - Service checks Redis cache (6-hour TTL)
   - If miss, queries TimescaleDB with time range
   - TimescaleDB efficiently returns compressed historical data
   - Returns trend data: { date, rank, sales_volume }
   - Computed metrics: momentum (rising/stable/falling)

5. **Admin Manual Adjustment**
   - Admin can boost/demote specific product in ranking
   - Creates override record in database
   - Next batch computation respects overrides
   - Temporary (expires after 7 days or until next refresh)
   - Logged for audit trail

---

## 6. Deep Dive

### 6.1 Ranking Score Calculation Algorithm

#### Problem
- Fair ranking across diverse products (books vs electronics)
- Weight multiple factors (sales, quality, freshness)
- Handle outliers (viral products, clearance sales)
- A/B testable (tweak weights to improve engagement)

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Simple Rule (Sales Volume)** | Easy, understandable | Biased to old products |
| **Weighted Scoring** (chosen) | Balanced, tunable, interpretable | Complex, requires calibration |
| **ML-based Ranking** | Learns optimal weights, personalized | Black box, requires training data |
| **User Feedback** | Directly optimizes engagement | Slower feedback loop |

#### Implementation
```
Scoring Formula:

Step 1: Normalize metrics to 0-100 scale
  sales_norm = min(sales_volume / max_sales, 1.0) × 100
  velocity_norm = min(sales_velocity / max_velocity, 1.0) × 100
  rating_norm = (avg_rating - 2.0) / 3.0 × 100    // 2-5 stars → 0-100
  recency_norm = days_since_review ≤ 7 ? 100 : (1 - days/365) × 100
  inventory_norm = min(available / threshold, 1.0) × 100
  returns_norm = (1 - returns_rate) × 100

Step 2: Apply weights
  rank_score = Σ(norm_value × weight)
  Weights: sales(0.40), velocity(0.25), rating(0.15), recency(0.10),
           inventory(0.05), returns(-0.05)

Step 3: Boost/Penalty factors
  - New product boost: +10 (first 30 days)
  - Seasonal boost: ±5 (category-specific)
  - Manual override: +/- 20
  - Violation penalty: -50 (policy breach)

Step 4: Tiebreaker (deterministic)
  If rank_scores equal:
    1. Higher revenue (price × volume)
    2. Lower product_id (oldest product wins)

Example Calculation:
  Product: "Wireless Earbuds"
  - sales_volume: 500 units/week → 75/100
  - sales_velocity: +20% week-over-week → 80/100
  - rating: 4.6 stars → 87/100
  - recent reviews: 2 days ago → 100/100
  - inventory: 200 units → 85/100
  - returns: 5% → 95/100
  - new product: +10 boost

  rank_score = (75×0.40 + 80×0.25 + 87×0.15 + 100×0.10 +
                85×0.05 + 95×(-0.05) + 10) = 82.7
```

#### Validation & A/B Testing
```
Shadow Ranking (Offline Validation):
- Run new scoring algorithm on last 30 days sales data
- Compare rankings to actual sales distribution
- If correlation < 0.85, reject algorithm
- A/B test: 10% traffic uses new weights
  - Metric: engagement (click-through, conversion, time-on-page)
  - Duration: 2 weeks minimum
  - Rollout: if improvement > 2% and p-value < 0.05

Outlier Detection:
- Flag products with suspicious patterns
- Manual review queue (10 items/day typical)
- Prevent gaming via bulk purchases
```

---

### 6.2 Efficient Batch Computation & Spark Job

#### Problem
- 30K categories × 1M products = 30B potential comparisons
- Must complete within 1 hour
- Handle multi-region aggregation
- Deal with data skew (some categories have 10K products)

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Single-threaded loop** | Simple, debugging easy | Infeasible (would take 8 hours) |
| **MapReduce (Spark)** (chosen) | Scalable, fault-tolerant, distribution | Complexity, operational overhead |
| **Incremental computation** | Faster, less data movement | Complex state management |
| **Real-time rankings** | Always fresh | Continuous computation cost |

#### Implementation
```
Spark Job Architecture:

Input:
  - PostgreSQL: products, sales_metrics (past 7/30 days)
  - Kafka: sales_events (raw real-time events)
  - S3: cached computation results (for restart safety)

Stages:

Stage 1: Load & Aggregate Sales Data
  source = spark.read.jdbc(postgresql_config)
    .filter("timestamp >= NOW() - INTERVAL 7 days")
    .groupBy("product_id", "region")
    .agg(
      sum("quantity").alias("sales_volume"),
      (sum("quantity") / 7).alias("daily_avg"),
      avg("price").alias("avg_price"),
      (count(*) / 7).alias("daily_orders")
    )

Stage 2: Enrich with Product Metadata
  products = spark.read.jdbc(postgresql_config)
    .select("id", "title", "rating", "review_count")
  enriched = source.join(products, source.product_id == products.id)

Stage 3: Calculate Ranking Scores
  scored = enriched
    .withColumn("velocity", col("daily_avg") / lag("daily_avg").over(window))
    .withColumn("recency", datediff(col("latest_review"), now()))
    .withColumn("rank_score", calculate_score_udf(
      col("sales_volume"), col("velocity"), col("rating"), ...))

Stage 4: Partition by Category & Region
  partitioned = scored
    .withColumn("category_id", get_category_udf(col("product_id")))
    .repartition("category_id", "region")

Stage 5: Sort & Assign Ranks
  ranked = partitioned
    .window(
      rank().over(Window.partitionBy("category_id", "region")
        .orderBy(col("rank_score").desc))
    )
    .filter(col("rank") <= 500)  // Keep top 500 per category/region

Stage 6: Write Results
  ranked.write
    .mode("overwrite")
    .jdbc(postgresql_jdbc_url, "current_rankings", properties)

  ranked.write
    .format("timescale")
    .mode("append")
    .save("ranking_history")

Performance:
  - Map (load): 100 partitions × 300K products = parallelized
  - Shuffle (aggregation): 30K categories × 10 partitions
  - Sort (rank assignment): 300K partitions (1 per category)
  - Write: Bulk insert with batch size 10K

  Timeline:
    Input: 1M rows (2-3 min)
    Processing: 15 min (sort/aggregation)
    Write: 10 min (UPSERT)
    Total: ~45 minutes (within 1-hour window)

Monitoring:
  - Job duration tracked (alert if > 55 min)
  - Errors logged and retried (3 attempts)
  - Metrics: rows processed, shuffle spill (minimize)
  - Notifications on completion or failure
```

---

### 6.3 Multi-Region Consistency

#### Problem
- Sales happen in 5 regions simultaneously
- Rankings must be consistent within region
- Global rankings must reflect all regions
- Latency of aggregating 5 regions' data

#### Trade-offs

| Approach | Pros | Cons |
|----------|------|------|
| **Per-region rankings only** | Simple, low latency | Can't show global rankings |
| **Async aggregation** (chosen) | Global rankings, reasonable latency | Eventual consistency (1h lag) |
| **Real-time aggregation** | Always consistent | High latency (complex queries) |

#### Implementation
```
Multi-Region Strategy:

Storage:
  current_rankings table has (category_id, product_id, region, rank)
  Regions: US, EU, APAC, JP, IN

  Example:
  | category | product | region | rank |
  |----------|---------|--------|------|
  | 123      | 456     | US     | 1    |
  | 123      | 456     | EU     | 3    |
  | 123      | 456     | APAC   | 2    |
  | 123      | 457     | GLOBAL | 1    | (aggregate)

Batch Job Workflow:

For each hour:
  1. Collect sales data from 5 regional warehouses (parallel)
  2. For each region independently:
     a. Compute regional rankings (US, EU, APAC, JP, IN)
     b. Insert into current_rankings
  3. For global rankings:
     a. Aggregate sales: SUM(region sales)
     b. Compute global scores
     c. Insert region='GLOBAL'

Query Response:
  GET /categories/123/best-sellers?region=US
    → SELECT * WHERE region='US'

  GET /categories/123/best-sellers
    → SELECT * WHERE region='GLOBAL'

Consistency:
  - All regions updated simultaneously (same Spark job)
  - Each region independently consistent
  - Global = weighted average of regions (by population)
  - Eventual consistency: 1-hour stale acceptable
```

---

## 7. Scalability & Performance

### Computation Scaling
```
Spark Job Optimization:
  - Parallelism: 100 cores × 10 tasks each = 1000 concurrent tasks
  - Memory: 50GB per executor (50 executors)
  - Partitions: 300K (1 per category × 10 for shuffle)
  - Shuffle optimization: hash-based partitioning

Current Bottleneck: PostgreSQL write (10K rows/sec)
  - Enable batch inserts: 10K row batches
  - Parallel writers: 10 parallel connections
  - With optimization: 100K rows/sec (45 min → 18 min)
```

### Query Scaling
```
Ranking Query Service:
  - 50K RPS load
  - 100 instances @ 500 req/instance/sec each
  - Auto-scale based on P99 latency (target < 500ms)

Cache Hit Ratio: 95%+ (1-hour TTL on rankings)
  - Cache miss cost: 50ms (DB query)
  - Cache hit cost: < 1ms (Redis)
  - Effective latency: 1 × 50ms + 0.99 × 1ms ≈ 51ms

Database Scaling:
  - Read replicas: 3 replicas for read queries
  - Write: single primary (rankings updated hourly, low contention)
  - Connection pooling: PgBouncer (1K virtual connections)
```

### Storage Scaling
```
Current Rankings: 30K categories × 500 products × 5 regions = 75GB
  Growth rate: ~10GB/year (more categories/products)
  Partitioning: by category_id (table sharding if > 500GB)

Ranking History (TimescaleDB): 75GB × 365 days × 5 years = 136TB
  Compression: 10:1 with TimescaleDB compression
  Effective: ~13.6TB
  Retention: automated expiry (> 5 years deleted automatically)
  Partitions: weekly (52 per year × 5 = 260 partitions)
```

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|-----------|
| **Spark job fails** | Rankings stale for 1h | Retry logic (3 attempts), alert ops, serve cached rankings |
| **PostgreSQL down** | Query fails, fallback to cache | Read replicas, 99.95% uptime SLA |
| **Cache down** | Queries slow but work | Fallback to DB (50ms vs 1ms), circuit breaker |
| **TimescaleDB down** | Trends unavailable | Fallback to PostgreSQL ranking_history table |
| **Kafka down** | Sales events lost (< 1h recovery) | Retry from warehouse DB, backfill on recovery |

### Durability
```
Rankings Data:
- PostgreSQL: synchronous replication to 2 replicas (ACID)
- Backups: nightly snapshots to S3 (7-day retention)
- Point-in-time recovery: WAL archival

History Data (TimescaleDB):
- Replication: synchronous 2x
- Compressed on-disk (10:1 compression ratio)
- Immutable: no updates, only inserts
```

### Availability
```
Target: 99.9% (43 min/month downtime)

Redundancy:
- Ranking Query Service: 100 instances, 99 failures tolerated
- Database: 3-node replicas, automatic failover
- Cache: Redis Cluster, 3 replicas per shard
- Spark: job retry up to 3 times

Failover:
  DB primary down → switch to replica (30s)
  Cache node down → instant failover via Redis Cluster
  Query service down → route to healthy instances (< 10s detection)
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Tool | Alert Threshold |
|--------|--------|------|-----------------|
| **Query Latency (P99)** | < 500ms | Prometheus | > 1000ms |
| **Cache Hit Ratio** | > 95% | Redis INFO | < 90% |
| **Ranking Freshness** | < 1h stale | Custom metric | > 1.5h |
| **Job Duration** | < 45 min | Spark metrics | > 55 min |
| **Data Consistency (cache vs DB)** | 100% match | Validation job | > 0.1% divergence |
| **Query Error Rate** | < 0.01% | Application logs | > 0.1% |
| **Database Replication Lag** | < 100ms | PostgreSQL metrics | > 1s |

### Logging & Tracing

```
Structured Logging:
  { timestamp, service, trace_id, category_id, event, duration_ms, status }

Events:
  - rank_query_served: { category, latency, cache_hit }
  - ranking_job_completed: { duration, categories_processed, errors }
  - ranking_job_failed: { stage, error_msg, stack_trace }
  - cache_invalidation: { category_ids, reason }

Visualization:
  - Grafana: ranking freshness, job duration trends
  - ELK: error logs, query latency distribution
  - Custom dashboard: top categories, movers & shakers
```

---

## 10. Trade-offs & Alternatives

### Decision Summary Table

| Decision | Choice | Rationale | Alternative |
|----------|--------|-----------|-------------|
| **Ranking DB** | PostgreSQL | ACID, fast indexed queries, proven at scale | MongoDB (slower indexed queries) |
| **History DB** | TimescaleDB | Time-series optimized, compression, auto-retention | InfluxDB (not ACID), PostgreSQL (slower) |
| **Batch Framework** | Spark | Distributed, fault-tolerant, scales to 30K categories | Flink (real-time but higher latency), MapReduce (outdated) |
| **Refresh Rate** | Hourly | Balances freshness vs computation cost | Real-time (cost 10x), daily (stale rankings) |
| **Score Weights** | Hard-coded (configurable) | Operationally simple, A/B testable | ML-optimized (black-box, harder to debug) |
| **Cache TTL** | 1 hour | Aligns with batch job frequency, good hit ratio | 30 min (more frequent eviction), 6h (too stale) |
| **Multi-region** | Separate rankings per region + global | Clear separation, independent failures | Single global ranking (unfair to regions) |

---

## 11. Summary

Amazon's Sales Ranking system computes best-seller rankings for 30,000 product categories hourly using a Spark batch job that aggregates sales volume, velocity, product quality, and freshness metrics into a weighted ranking score. PostgreSQL stores current rankings with multi-region support (US, EU, APAC, JP, IN), while TimescaleDB archives 5 years of historical data for trend analysis. Redis caching delivers rankings to 50K RPS queries with 95%+ hit ratio and sub-100ms latency. The Ranking Query Service fetches from cache (< 1 hour TTL) or PostgreSQL, automatically falling back if cache misses. A fault-tolerant Spark pipeline with 3-attempt retry logic completes the hourly computation in 45 minutes, processing 30 billion product-category combinations. Distributed tracing and comprehensive monitoring track job duration, data consistency, and ranking freshness to maintain 99.9% availability.

---

## 12. References

- "Scaling Ranking Services at Amazon" - Engineering blog (hypothetical)
- Spark SQL: Official documentation and performance tuning guide
- TimescaleDB: Time-series database case studies and best practices
- "Designing Data-Intensive Applications" - Martin Kleppmann (Chapters 5-7)
- PostgreSQL: Replication, indexing, and query optimization
- Kafka Architecture: Event-driven systems
- Redis Cluster: In-memory data structure store for caching
- "High Scalability" blog: Real-world ranking system case studies
