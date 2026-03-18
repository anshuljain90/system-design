# System Design: Yelp / Nearby Places (Location-Based Service)

## 1. Requirements Clarification

### Functional Requirements
1. **Search nearby places** — User provides location (lat/long) + search radius → return relevant places within radius
2. **Browse business details** — Display business info: name, address, hours, phone, ratings, reviews, photos
3. **Review & rating system** — Users can write reviews, rate (1-5 stars), see aggregated ratings
4. **Filter & sorting** — Filter by category, rating, price range; sort by distance, rating, review count
5. **Search by category** — Category search (restaurants, bars, hotels, etc.)
6. **Popular/trending businesses** — Show trending places in area
7. **Business management** — Owners can update business info, respond to reviews

### Non-Functional Requirements
1. **Latency** — P99 < 200ms for nearby search queries
2. **Scale** — 100M DAU, 500 RPS peak, 5B+ POI (Points of Interest) in database
3. **Availability** — 99.99% uptime (SLA)
4. **Consistency** — Eventual consistency acceptable for reviews/ratings; strong consistency for inventory/seat bookings
5. **Geo accuracy** — Support radius from 1 km to 50 km; accuracy within 100m

### Out of Scope
- Payment processing
- Reservation/booking (see ticket booking system)
- Maps rendering (delegated to Google Maps API)
- Real-time location tracking of mobile users
- Complex social features (friends, check-ins, tips)

---

## 2. Back-of-the-Envelope Estimation

### Traffic
- **DAU**: 100M users
- **Monthly active search**: ~30M DAU × 3 searches/day ≈ **90M searches/day**
- **Peak RPS**: 90M searches/day ÷ 86400 sec × peak factor 5-6 ≈ **~5,200 RPS**
- **Review writes**: 30M DAU × 0.1 reviews/day ≈ 3M reviews/day ≈ **35 RPS**

### Storage Estimation
- **POI data**: 5B businesses × 500 bytes (name, address, coords, hours, etc.) ≈ **2.5 TB**
- **Reviews**: 1B reviews/month × 500 bytes (text + metadata) ≈ **0.5 TB/month** → **6 TB/year**
  - Retention: 5 years ≈ **30 TB**
- **Ratings/aggregates**: 5B businesses × 100 bytes ≈ **500 GB**
- **Photos**: 1B reviews × 2 photos avg × 500 KB ≈ **1 PB** (stored in object storage)
- **Total DB**: ~3.5 TB structured; ~1 PB unstructured (photos)

### Bandwidth
- **Search queries**: 5,200 RPS × 20 KB/response ≈ **100 MB/s downstream**
- **Review reads**: Estimated 10% of searches view reviews ≈ **10 MB/s**
- **Photo fetches**: Estimated 1% of searches view photos ≈ **50 MB/s** (cached by CDN)
- **Total**: ~160 MB/s peak

### Cache Strategy
- **Query cache**: Hot businesses, recent searches, popular areas → 10% hit rate → ~5,200 × 10% = **520 cached RPS**
- **Cache size**: Top 10K businesses × 20 KB ≈ **200 MB** (Memcached)
- **Review cache**: Last 100 reviews per business × 500 bytes × 100K businesses ≈ **5 GB** (Redis)

---

## 3. API Design

### REST Endpoints

```
GET /api/v1/places/nearby
  Query params:
    - latitude (float, required)
    - longitude (float, required)
    - radius (int, default=1000 meters, max=50000)
    - category (string, optional): e.g., "restaurant", "hotel"
    - sort (string, default="distance"): "distance", "rating", "review_count"
    - min_rating (float, optional): 1-5
    - limit (int, default=20, max=100)
    - offset (int, default=0)

  Response 200:
  {
    "status": "success",
    "data": {
      "places": [
        {
          "id": "pl_123456",
          "name": "Joe's Pizza",
          "address": "123 Main St",
          "latitude": 40.7128,
          "longitude": -74.0060,
          "distance_meters": 245,
          "category": "restaurant",
          "rating": 4.5,
          "review_count": 1023,
          "is_open": true,
          "phone": "+1-555-0123",
          "website": "https://joespizza.com"
        }
      ],
      "total_count": 150,
      "has_more": true
    },
    "metadata": {
      "search_center": {"lat": 40.7580, "lng": -73.9855},
      "response_time_ms": 145
    }
  }

GET /api/v1/places/{place_id}
  Response 200:
  {
    "status": "success",
    "data": {
      "id": "pl_123456",
      "name": "Joe's Pizza",
      "address": "123 Main St",
      "category": "restaurant",
      "rating": 4.5,
      "review_count": 1023,
      "hours": [
        {"day": "Monday", "open": "08:00", "close": "22:00"}
      ],
      "price_range": 2,  // 1-4
      "photos": [
        {
          "id": "ph_001",
          "url": "https://cdn.yelp.com/photos/...",
          "uploaded_by": "user_123",
          "timestamp": "2024-01-15T10:30:00Z"
        }
      ],
      "reviews_summary": {
        "5_star": 500,
        "4_star": 300,
        "3_star": 150,
        "2_star": 50,
        "1_star": 23
      }
    }
  }

GET /api/v1/places/{place_id}/reviews
  Query params:
    - limit (int, default=10)
    - offset (int, default=0)
    - sort (string): "recent", "helpful", "rating"

  Response 200:
  {
    "status": "success",
    "data": {
      "reviews": [
        {
          "id": "rv_001",
          "author": {"id": "usr_123", "name": "Alice"},
          "rating": 5,
          "title": "Excellent pizza!",
          "text": "Best pizza in town...",
          "photos": ["url1", "url2"],
          "timestamp": "2024-01-15T10:30:00Z",
          "helpful_count": 45,
          "owner_response": {
            "text": "Thanks for your kind words!",
            "timestamp": "2024-01-16T12:00:00Z"
          }
        }
      ],
      "total_count": 1023
    }
  }

POST /api/v1/places/{place_id}/reviews
  Body:
  {
    "rating": 5,
    "title": "Excellent pizza!",
    "text": "Best pizza in town...",
    "photos": ["photo_ids"]
  }

  Response 201:
  {
    "status": "success",
    "data": {
      "id": "rv_001",
      "timestamp": "2024-01-15T10:30:00Z"
    }
  }

GET /api/v1/search
  Query params:
    - q (string): free text search
    - location (string): city name or coordinates
    - category (string, optional)

  Response 200: Similar to /nearby endpoint
```

---

## 4. Data Model / Schema Design

### Database Choice
**Primary Database**: PostgreSQL (geospatial indexes with PostGIS extension)
- Geospatial indexing with GIST/BRIN indexes on coordinates
- JSON support for flexible business attributes
- Strong ACID guarantees for critical data

**Secondary Stores**:
- **Elasticsearch**: Full-text search on business names, descriptions
- **Redis**: Cache for hot business data, rate limits
- **S3/CloudFront**: Photos and images (unstructured)

### Core Schema

```sql
-- Businesses/Places Table
CREATE TABLE places (
  id BIGSERIAL PRIMARY KEY,
  external_id VARCHAR(64) UNIQUE NOT NULL,  -- pl_123456
  name VARCHAR(255) NOT NULL,
  description TEXT,
  address VARCHAR(500) NOT NULL,
  city VARCHAR(100),
  state VARCHAR(50),
  country VARCHAR(100),
  postal_code VARCHAR(20),
  latitude DECIMAL(10, 8) NOT NULL,
  longitude DECIMAL(11, 8) NOT NULL,
  category_id BIGINT REFERENCES categories(id),
  phone VARCHAR(20),
  website VARCHAR(500),
  owner_id BIGINT REFERENCES users(id),
  price_range INT CHECK (price_range >= 1 AND price_range <= 4),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_location USING GIST (ll_to_earth(latitude, longitude)),
  FULLTEXT INDEX idx_name (name),
  INDEX idx_category (category_id),
  INDEX idx_city (city)
);

-- Reviews Table
CREATE TABLE reviews (
  id BIGSERIAL PRIMARY KEY,
  external_id VARCHAR(64) UNIQUE,
  place_id BIGINT NOT NULL REFERENCES places(id) ON DELETE CASCADE,
  author_id BIGINT NOT NULL REFERENCES users(id),
  rating INT CHECK (rating >= 1 AND rating <= 5),
  title VARCHAR(255),
  text TEXT,
  helpful_count INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP,
  is_deleted BOOLEAN DEFAULT FALSE,
  INDEX idx_place_id (place_id),
  INDEX idx_author_id (author_id),
  INDEX idx_created_at (created_at),
  INDEX idx_place_rating (place_id, rating)
);

-- Review Photos
CREATE TABLE review_photos (
  id BIGSERIAL PRIMARY KEY,
  review_id BIGINT NOT NULL REFERENCES reviews(id) ON DELETE CASCADE,
  s3_key VARCHAR(500) NOT NULL,
  url VARCHAR(1000),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Ratings Aggregate (denormalized, updated async)
CREATE TABLE place_ratings (
  place_id BIGINT PRIMARY KEY REFERENCES places(id),
  avg_rating DECIMAL(3, 2),
  total_reviews INT,
  rating_distribution JSONB,  -- {"5": 500, "4": 300, ...}
  updated_at TIMESTAMP,
  INDEX idx_avg_rating (avg_rating)
);

-- Business Hours
CREATE TABLE business_hours (
  id BIGSERIAL PRIMARY KEY,
  place_id BIGINT NOT NULL REFERENCES places(id),
  day_of_week INT CHECK (day_of_week >= 0 AND day_of_week <= 6),  -- 0=Sunday
  open_time TIME,
  close_time TIME,
  is_closed BOOLEAN DEFAULT FALSE,
  UNIQUE(place_id, day_of_week)
);

-- Categories
CREATE TABLE categories (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(100) UNIQUE,
  description TEXT,
  icon_url VARCHAR(500),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Users
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  external_id VARCHAR(64) UNIQUE,
  email VARCHAR(255) UNIQUE,
  name VARCHAR(255),
  avatar_url VARCHAR(500),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  INDEX idx_email (email)
);

-- Owner Responses to Reviews
CREATE TABLE review_responses (
  id BIGSERIAL PRIMARY KEY,
  review_id BIGINT NOT NULL REFERENCES reviews(id) ON DELETE CASCADE,
  owner_id BIGINT NOT NULL REFERENCES users(id),
  text TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP
);
```

### Indexes Strategy
- **Geospatial**: GIST index on `(latitude, longitude)` for radius queries
- **Full-text**: Elasticsearch for business name/description search
- **Time-based**: On `created_at` for trending/recent queries
- **Composite**: `(place_id, rating)` for rating distribution queries

---

## 5. High-Level Design

### Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client Layer                             │
│           Mobile App / Web Browser / Third-party APIs           │
└──────────────────────────────┬──────────────────────────────────┘
                               │
                ┌──────────────┴──────────────┐
                │                             │
        ┌───────▼────────┐          ┌────────▼────────┐
        │   CDN / WAF    │          │ API Gateway     │
        │  (CloudFlare)  │          │  (Rate Limit)   │
        └───────┬────────┘          └────────┬────────┘
                │                            │
                │        ┌───────────────────┘
                │        │
        ┌───────▼────────▼────────┐
        │  Load Balancer (Round  │
        │  Robin / Least Conn)   │
        └───────┬──────────────────┘
                │
    ┌───────────┼───────────┬─────────────┐
    │           │           │             │
┌───▼──┐  ┌─────▼───┐  ┌────▼────┐  ┌────▼────┐
│ API  │  │   API   │  │   API   │  │   API   │
│Srv 1 │  │  Srv 2  │  │  Srv 3  │  │  Srv N  │
└───┬──┘  └─────┬───┘  └────┬────┘  └────┬────┘
    │           │           │            │
    └───────────┼───────────┼────────────┘
                │
    ┌───────────┼───────────┬────────────┬──────────────┐
    │           │           │            │              │
┌───▼──────┐ ┌──▼────┐ ┌────▼──────┐ ┌──▼────┐ ┌──────▼──┐
│PostgreSQL│ │Redis  │ │ElasticS.  │ │RabbitMQ│ │  S3    │
│ + PostGIS│ │ Cache │ │ Search    │ │ Queue  │ │ Photos │
└──────────┘ └───────┘ └───────────┘ └────────┘ └────────┘
     │                                    │
     │                                    │
     └────────────┬──────────────────────┘
                  │
          ┌───────▼────────┐
          │ Cache Warming  │
          │ & Async Jobs   │
          │ (Worker Pool)  │
          └────────────────┘
```

### Component Table

| Component | Technology | Responsibility |
|-----------|-----------|-----------------|
| **API Gateway** | Kong / AWS API Gateway | Rate limiting, request validation, auth |
| **Load Balancer** | HAProxy / AWS ALB | Distribute traffic across API servers |
| **API Server** | Go / Python (FastAPI) | Business logic, geospatial queries |
| **PostgreSQL** | PostgreSQL 14+ with PostGIS | Persistent storage, geospatial index |
| **Redis** | Redis Cluster | In-memory cache for hot data, sessions |
| **Elasticsearch** | Elasticsearch 8.x | Full-text search on business names |
| **RabbitMQ** | RabbitMQ 3.x | Async jobs (ratings, photos, notifications) |
| **S3/CloudFront** | AWS S3 + CloudFront | Photo storage with CDN distribution |
| **Worker Pool** | Go workers / Bull | Background job processing |
| **Search Index** | PostGIS GIST | Geospatial nearest-neighbor search |

### Core Workflow — Nearby Search

```mermaid
sequenceDiagram
    participant User as User (Mobile)
    participant Gateway as API Gateway
    participant LoadBalancer as Load Balancer
    participant APIServer as API Server
    participant Cache as Redis Cache
    participant DB as PostgreSQL<br/>(PostGIS)
    participant ES as Elasticsearch

    User->>Gateway: GET /nearby?lat=40.7&lng=-74&radius=1000
    Gateway->>Gateway: Validate params,<br/>Rate limit check
    Gateway->>LoadBalancer: Route request
    LoadBalancer->>APIServer: Forward to server

    APIServer->>Cache: Check cache key<br/>nearby:40.7:-74:1000
    alt Cache Hit
        Cache-->>APIServer: Return cached results
        APIServer-->>Gateway: 20 places (200ms)
    else Cache Miss
        APIServer->>DB: Query with PostGIS<br/>WHERE earth_distance(...) < 1000
        DB->>DB: Use GIST index<br/>on (lat, lng)
        DB-->>APIServer: 150 matching places

        APIServer->>APIServer: Fetch ratings for<br/>top 20 by distance
        APIServer->>Cache: Cache result<br/>(TTL: 5 min)
        Cache-->>APIServer: ACK
        APIServer-->>Gateway: 20 places with ratings
    end

    Gateway-->>User: {places: [...],<br/>total_count: 150,<br/>response_time: 145ms}
```

### Step-by-Step Workflow

1. **Request Validation**
   - API Gateway validates latitude/longitude format
   - Check radius constraints (1-50,000 meters)
   - Implement rate limiting (100 req/min per user)

2. **Cache Lookup**
   - Generate cache key: `nearby:{lat}:{lng}:{radius}:{category}:{sort}`
   - Round coordinates to 3 decimals for consistency
   - Redis lookup with 5-minute TTL

3. **Geospatial Query** (on cache miss)
   - PostGIS query using `earth_distance()` or `ST_DWithin()`
   - Leverages GIST index for fast spatial lookup
   - Initial query returns K-nearest neighbors (e.g., top 100)

4. **Fetch Ratings & Aggregates**
   - Batch fetch `place_ratings` for top 20 results
   - Redis cache ratings with 1-hour TTL (updated async)

5. **Filtering & Sorting**
   - Apply client-side filters (min_rating, category)
   - Sort by distance, rating, or review count
   - Pagination with limit/offset

6. **Response Assembly**
   - Enrich with business hours, is_open status
   - Include photo URLs (cached by CDN)
   - Add search metadata (response time, total count)

7. **Cache Population**
   - Store result in Redis with appropriate TTL
   - Async job updates ratings every 10 minutes

---

## 6. Deep Dive

### Component 1: Geospatial Indexing & Query Optimization

**Challenge**: With 5B POIs, naive distance calculations are prohibitively slow. For a 1km radius query in Manhattan, we need sub-100ms response times.

**Solution Strategy**: Multi-level indexing using PostGIS GIST
- **GIST Index**: Generalized Search Tree for spatial data
  - Leaf nodes store bounding boxes of nearby points
  - Non-leaf nodes aggregate child bounding boxes
  - Supports `<->` distance operator for nearest-neighbor queries
  - Typical query: `SELECT * FROM places WHERE ll_to_earth(lat, lng) <@> ll_to_earth(40.7, -74) < 1000 LIMIT 20`

**Query Optimization**:
```sql
-- Create GIST index on geography type (meter-based)
CREATE INDEX idx_location_gist ON places USING GIST (
  geography(ST_Point(longitude, latitude))
);

-- Optimized query with geography type
SELECT id, name, address, latitude, longitude,
       earth_distance(
         ll_to_earth(latitude, longitude),
         ll_to_earth(40.7128, -74.0060)
       ) as distance_meters
FROM places
WHERE earth_box(ll_to_earth(40.7128, -74.0060), 1000) @>
      ll_to_earth(latitude, longitude)
ORDER BY distance_meters
LIMIT 20;
```

**Performance Characteristics**:
- Index lookup: O(log N) where N = 5B POIs
- Typical query plan: Index scan → 100-500 rows checked → filter by radius
- Estimated time: 10-30ms on warm cache

**Trade-offs**:

| Aspect | GIST | R-Tree | Quadtree |
|--------|------|--------|----------|
| **Implementation** | Built-in PostGIS | Not native in PG | Manual (app-level) |
| **Insertion** | O(log N) | O(log N) | O(log N) |
| **Range Query** | 10-30ms | 10-30ms | 20-50ms |
| **Nearest-Neighbor** | Excellent | Good | Requires refinement |
| **Sharding Strategy** | Geo-partitioning | Geo-partitioning | Natural sharding |
| **Complexity** | Low | Medium | High |

**Recommendation**: Use GIST for simplicity + performance; implement geo-sharding at application layer if single DB can't handle load.

### Component 2: Review System & Rating Aggregation

**Challenge**: 1B reviews/month creates massive read amplification. Every place detail page reads 100+ reviews. Aggregated ratings (avg, histogram) must be eventually consistent.

**Solution Strategy**: Denormalized aggregates with async updates

**Architecture**:
```
Review Write Flow:
  User POST /reviews → API → PostgreSQL (reviews table)
    → RabbitMQ (review_created event)
    → Worker: Update cache + place_ratings table
    → Send notification to owner

Review Read Flow:
  Client GET /reviews → Redis cache hit (90%) OR PostgreSQL
  Aggregates (avg_rating, histogram) → Cached in place_ratings
```

**Implementation Details**:

```go
// Review write handler
func CreateReview(placeID, userID int64, rating int, text string) {
    // 1. Insert review
    reviewID := db.InsertReview(placeID, userID, rating, text)

    // 2. Publish event
    event := ReviewCreatedEvent{
        PlaceID: placeID,
        ReviewID: reviewID,
        Rating: rating,
    }
    rabbitmq.Publish("reviews.created", event)

    // 3. Update Redis cache (eventually consistent)
    cache.IncrementCounter("place:{placeID}:review_count", 1)
    cache.AppendToList("place:{placeID}:recent_reviews", reviewID)
}

// Async worker
func ProcessReviewEvent(event ReviewCreatedEvent) {
    // Recalculate aggregate ratings
    ratings := db.GetAllRatings(event.PlaceID)
    avg := calculateAverage(ratings)
    histogram := buildHistogram(ratings)

    // Update denormalized table
    db.UpdatePlaceRatings(event.PlaceID, avg, histogram)

    // Update cache
    cache.Set("place:{placeID}:rating", avg, 1*time.Hour)
    cache.Set("place:{placeID}:histogram", histogram, 1*time.Hour)

    // Notify owner
    notifyOwner(event.PlaceID, event.ReviewID)
}
```

**Consistency Model**:
- **Strong consistency**: Rating shown in review creation response is from Redis (optimistic)
- **Eventually consistent**: Aggregated avg_rating updated within 5 seconds via async worker
- **Trade-off**: Users see slightly stale averages but immediate feedback on own review

**Cache Strategy**:

| Data | Cache Key | TTL | Hit Rate | Update Trigger |
|------|-----------|-----|----------|-----------------|
| Recent 10 reviews | `place:{id}:reviews:0-10` | 1 hour | 85% | New review posted |
| Avg rating | `place:{id}:rating` | 10 hours | 95% | 100 new reviews |
| Rating histogram | `place:{id}:histogram` | 10 hours | 95% | 100 new reviews |
| Photo URLs | `place:{id}:photos` | 24 hours | 90% | New photo upload |

**Scalability Considerations**:
- Reviews shard by `place_id % num_shards` for parallel writes
- Rating aggregation uses sliding window (last 1000 reviews) to limit compute
- Histogram updates batched (every 100 reviews) vs. single-review updates

### Component 3: Search & Full-Text Query Handling

**Challenge**: Users search by free text ("best pizza in Manhattan", "Italian near me"). PostgreSQL LIKE is too slow at 5B scale.

**Solution Strategy**: Elasticsearch + Hybrid Search (Geo + Full-text)

**Architecture**:
```
Write Path:
  New business → PostgreSQL + RabbitMQ event
  → Worker: Index in Elasticsearch

Read Path:
  User search "pizza Manhattan" → API
  → Elasticsearch (full-text) + PostgreSQL (geo)
  → Merge results by relevance score
```

**Elasticsearch Mapping**:
```json
{
  "mappings": {
    "properties": {
      "id": {"type": "long"},
      "name": {
        "type": "text",
        "analyzer": "english",
        "fields": {
          "keyword": {"type": "keyword"}
        }
      },
      "description": {"type": "text", "analyzer": "english"},
      "address": {"type": "text"},
      "category": {"type": "keyword"},
      "location": {
        "type": "geo_point"
      },
      "avg_rating": {"type": "float"},
      "review_count": {"type": "integer"},
      "created_at": {"type": "date"}
    }
  }
}
```

**Query Example**:
```json
POST /places/_search
{
  "query": {
    "bool": {
      "must": [
        {
          "multi_match": {
            "query": "pizza",
            "fields": ["name^2", "description"]
          }
        }
      ],
      "filter": [
        {
          "geo_distance": {
            "distance": "5km",
            "location": {"lat": 40.7128, "lon": -74.0060}
          }
        },
        {
          "range": {
            "avg_rating": {"gte": 3.5}
          }
        }
      ]
    }
  },
  "sort": [
    {"_score": {"order": "desc"}},
    {"avg_rating": {"order": "desc"}}
  ]
}
```

**Hybrid Search Ranking**:
- **TF-IDF score** from Elasticsearch (relevance to keywords)
- **Geo distance score** from PostGIS (proximity bonus)
- **Popularity score** (review_count, avg_rating)
- **Combined score** = 0.4 × TF-IDF + 0.4 × geo_score + 0.2 × popularity

**Sync Strategy**:
- Dual writes: PostgreSQL + Elasticsearch (application-side)
- Async worker reconciles discrepancies (daily batch job)
- Elasticsearch index rebuilt weekly (zero-downtime with blue-green deployment)

**Performance**:
- Elasticsearch query: 5-15ms (P99)
- PostgreSQL geo query: 10-30ms (P99)
- Merge + ranking: 2-5ms
- **Total P99**: <100ms

**Trade-offs**:

| Approach | Pros | Cons | Use Case |
|----------|------|------|----------|
| **ES-only** | Simple, fast | Less accurate geo | Category search |
| **PG-only** | No sync issues | Slow text search | Nearby search |
| **Hybrid** | Best of both | Eventual consistency | All searches |

---

## 7. Scalability & Performance

### Scaling Per Layer

**API Server Layer**:
- Stateless architecture: horizontally scalable
- Run 100+ instances behind load balancer
- Target: 50 RPS per instance (5,200 RPS / 50 = 104 instances)
- Auto-scaling: CPU > 70% → add instances; < 30% → remove

**Database Layer — PostgreSQL**:
- **Vertical scaling**: Upgrade CPU, RAM (up to 256GB RAM instances)
- **Read replicas**: 3 read-only replicas for analytics, backups
- **Geo-sharding**: Shard by geographic region
  - Shard 1: US (lat 25-50, lng -130--65)
  - Shard 2: Europe (lat 35-70, lng -10-45)
  - Shard 3: Asia-Pacific (lat -50-60, lng 60-180)
  - Route queries to correct shard based on coordinates
- **Connection pooling**: PgBouncer (1000 active connections per DB)

**Cache Layer — Redis**:
- **Redis Cluster**: 6 nodes (3 primary, 3 replica) with sharding
- **Key distribution**: Consistent hashing on `{location}:{category}` to minimize hot spots
- **Eviction policy**: LRU (Least Recently Used) when memory full
- **Backup**: Hourly RDB snapshots to S3

**Search Layer — Elasticsearch**:
- **Cluster**: 5 data nodes + 3 master nodes
- **Sharding**: 10 shards, 1 replica per shard
- **Index rotation**: Daily indices (places_2024-03-17, places_2024-03-18)
- **Auto-scaling**: Add data nodes if indexing latency > 1s

### Database Sharding Strategy

```
User Query: lat=40.7128, lng=-74.0060 (NYC)

1. Determine shard:
   region = getRegion(40.7128, -74.0060) → "US"
   shard = hashRegion("US") % NUM_SHARDS → shard_2

2. Route to PostgreSQL shard_2
3. Query local index (500M POIs instead of 5B)
4. Return results

Secondary shards queried only for nearby boundary results
(e.g., results near CA border when querying CA)
```

### Optimizations

**Query Optimization**:
- Pre-compute hot queries: "restaurants in NYC", "hotels in Manhattan"
- Cache results for 1 hour
- Use prepared statements to avoid parsing overhead

**Index Optimization**:
- Partial indexes on `is_open = true` (40% smaller, faster)
- Covering indexes including frequently accessed columns
- Regular ANALYZE to update statistics

**Network Optimization**:
- Gzip compression for responses > 1KB
- HTTP/2 push: send business photos pre-emptively
- Connection reuse: HTTP keep-alive

**Caching Layers** (3-tier):
1. **Client cache** (browser): 5 min TTL for recent searches
2. **CDN cache** (CloudFront): 24 hours for photos, static assets
3. **Application cache** (Redis): 5 min for hot places, 1 hour for aggregates

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Impact | Mitigation |
|----------|--------|-----------|
| **Database down** | Complete service outage | Read replicas + fast failover (RTO < 1min) |
| **Cache miss (Redis down)** | Increased latency 10→100ms | Fallback to PostgreSQL, graceful degradation |
| **Elasticsearch down** | Free text search broken | Fallback to keyword search in PostgreSQL (slow but working) |
| **API server crash** | Some requests fail | Load balancer removes unhealthy instances, auto-restart |
| **S3 down (photos)** | Photos fail to load | CloudFront serves cached versions; fallback to placeholder |
| **Network partition** | Some replicas unreachable | Quorum consensus: 2/3 nodes agree on state |
| **RabbitMQ down** | Async jobs queue backlog | Disk-based persistence; jobs retry on reconnect |
| **DNS failure** | Requests can't route | Multiple DNS providers + health checks |

### Durability & Availability

**Durability** (Data Loss Prevention):
- **PostgreSQL WAL (Write-Ahead Log)**: All writes persisted before acknowledged
- **Replication**: Synchronous replication to ≥1 standby before ACK
- **Backup strategy**:
  - Hourly incremental snapshots
  - Daily full snapshots archived to S3 Glacier
  - RPO (Recovery Point Objective) < 1 hour
  - RTO (Recovery Time Objective) < 15 minutes

**Availability** (99.99% SLA):
```
99.99% uptime = 52.6 minutes downtime/year

Multi-region deployment:
- Primary region (us-east-1): 3 AZs, 10+ API servers, 3 DB replicas
- Secondary region (us-west-2): Active-active or standby
- Failover: Route 53 health checks → automatic routing within 30s
- Cross-region replication: < 100ms latency (async)
```

**Disaster Recovery**:
- **RPO**: < 1 hour (hourly backups)
- **RTO**: < 15 minutes (pre-warmed standby in secondary region)
- **Blast radius**: Limit data loss to 1 hour window
- **Chaos testing**: Monthly failover drills in non-prod environments

### Circuit Breakers & Graceful Degradation

```go
// Example: Degradation when cache fails
func GetNearbyPlaces(lat, lng float64) ([]Place, error) {
    // Try Redis cache first
    if cached := redis.Get(key); cached != nil {
        return cached, nil  // 50ms response
    }

    // Cache miss or down → try DB
    if cached == nil && redis.IsHealthy() == false {
        // Fallback to DB with circuit breaker
        if circuitBreaker.Allow() {
            places := queryPostGIS(lat, lng)
            return places, nil  // 100ms response
        }
        // Circuit open → return cached stale data or error
        return staleCache.Get(key), ErrServiceDegraded
    }

    return queryPostGIS(lat, lng), nil
}
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Alert Threshold | Purpose |
|--------|--------|------------------|---------|
| **Query Latency (P99)** | < 200ms | > 300ms | API responsiveness |
| **Cache Hit Ratio** | > 80% | < 60% | Cache efficiency |
| **Error Rate** | < 0.1% | > 0.5% | Service health |
| **Database CPU** | < 60% | > 80% | DB overload |
| **Replication Lag** | < 1s | > 10s | Standby staleness |
| **Search Index Staleness** | < 5min | > 30min | ES sync issue |
| **RabbitMQ Queue Depth** | < 100K messages | > 1M | Job backlog |
| **Disk Usage** | < 70% | > 85% | Storage pressure |

### Logging & Tracing

**Structured Logging** (JSON format):
```json
{
  "timestamp": "2024-03-17T10:15:32.123Z",
  "service": "places-api",
  "level": "info",
  "request_id": "req_abc123",
  "user_id": "usr_xyz",
  "endpoint": "GET /nearby",
  "latency_ms": 145,
  "status_code": 200,
  "cache_hit": true,
  "query_count": 1,
  "location": {"lat": 40.7128, "lng": -74.0060}
}
```

**Distributed Tracing** (Jaeger):
- Trace ID propagates through API → Cache → DB
- Visualize critical path: API Server (5ms) → Redis (2ms) → PostgreSQL (10ms)
- Identify bottlenecks per operation

**Alerting** (PagerDuty):
- P99 latency > 300ms → Page on-call engineer
- Error rate > 0.5% → Page on-call engineer
- Database replication lag > 10s → Page on-call engineer
- Cache eviction rate > 50% → Notify ops team (scale cache)

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Rationale | Alternative Cost |
|----------|--------|-----------|-------------------|
| **Geospatial DB** | PostgreSQL + PostGIS | Built-in support, GIST index, ACID | Separate geo DB (Elasticsearch Geo) = higher latency |
| **Reviews Storage** | PostgreSQL (denormalized ratings) | Write-optimized, eventual consistency OK | Cache-aside with Redis = higher code complexity |
| **Search** | Elasticsearch + PostgreSQL | Hybrid approach, best of both | ES-only = missing strong geo accuracy; PG-only = slow text search |
| **Caching Strategy** | Redis Cluster + local cache | Multi-level resilience, low latency | Single Redis = single point of failure |
| **Async Processing** | RabbitMQ + worker pool | Decoupled writes, durable queue | In-process queue = data loss on crash |
| **Sharding Key** | Geographic region | Balanced load, geo-locality | By place_id = queries span all shards |
| **Review Consistency** | Eventual consistency | Fast writes, acceptable staleness | Strong consistency = high latency on every write |
| **Photo Storage** | S3 + CloudFront | Scalable, cheap, global CDN | PostgreSQL BLOB = database bloat, slow reads |

---

## 11. Summary

This design for Yelp-like location services handles 100M DAU and 5B POIs through multi-layer caching, geospatial indexing with PostGIS GIST, and a hybrid search combining Elasticsearch (full-text) with PostgreSQL (geo-proximity). The system achieves P99 latency < 200ms via aggressive caching (80%+ hit rate), geographic sharding at the database layer, and async processing for review aggregation with eventual consistency. Reliability is guaranteed through multi-region failover, synchronous replication, hourly backups, and graceful degradation when subsystems fail, maintaining 99.99% availability.

---

## 12. References

- **Geospatial Indexing**: Uber's H3 (Hexagonal Hierarchical Geospatial Indexing System) — https://h3geo.org/
- **Review Systems Scale**: Facebook's TAO (Distributed Data Store) — https://www.usenix.org/conference/atc13/technical-sessions
- **Caching Strategies**: Twitter's cache invalidation challenges — https://blog.twitter.com/engineering
- **Search at Scale**: Elasticsearch: Definitive Guide — https://www.elastic.co/guide/en_US/elasticsearch/guide/current/
- **PostGIS Optimization**: PostGIS Documentation — https://postgis.net/docs/
- **Distributed Systems**: Designing Data-Intensive Applications (DDIA) by Martin Kleppmann, Chapters 4-5 (Replication, Partitioning)
