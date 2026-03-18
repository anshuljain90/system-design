# Hotel Reservation System Design

## 1. Requirements Clarification

### Functional Requirements
- Users can search for hotels by location, dates, and filters (price, rating, amenities)
- Users can view detailed hotel information, reviews, and availability
- Users can check room inventory and book rooms with guests/room preferences
- Reservation confirmation and cancellation with refund policies
- Room inventory management and overbooking prevention
- Payment processing and secure handling
- Email/SMS notifications for bookings
- Admin dashboard for hotel partners to manage properties

### Non-Functional Requirements
- Availability search response time: <200ms
- Support 10M daily active users (DAU) in peak season
- 99.99% uptime SLA
- Handle concurrent booking conflicts with ACID transactions
- Support 100K bookings per second (RPS) during peak
- Data consistency: no overbooking allowed
- Real-time inventory synchronization across channels

### Out of Scope
- In-app communication/chat between guests and hotels
- Housekeeping/maintenance scheduling
- Staff management systems
- Dynamic pricing algorithms (static pricing assumed)
- Loyalty program integration

---

## 2. Back-of-the-Envelope Estimation

### Scale Calculations
```
DAU: 10M users
Monthly bookings: ~1M bookings (10% conversion)
Peak RPS (bookings): 100K/second during peak hours
Average RPS (bookings): 1.15K/second (100K seconds in day, 115M bookings/year)
Search requests: 50M/day (~580 RPS average, 10K RPS peak)
Concurrent users: 500K peak
```

### Storage Estimation
```
Hotels (metadata):
- 500K hotels × 5KB = 2.5GB
- Images: 500K × 50MB average = 25TB (CDN cached)

Bookings (transactional):
- 1M bookings/month × 2KB = 2GB/month
- 2 years retention = 48GB

Rooms:
- 500K hotels × 300 rooms avg = 150M rooms
- 150M × 1KB = 150GB

Inventory snapshots (daily):
- 150M × 10 bytes = 1.5GB/day
- 365 days = 547.5GB

Total: ~750GB (excluding CDN for images)
```

### Bandwidth Estimation
```
Search queries: 50M/day × 5KB response = 250GB/day (2.9 Mbps)
Booking transactions: 1M/day × 10KB = 10GB/day (0.1 Mbps)
Image delivery: 25TB × 30% daily views = 7.5TB/day (694 Mbps via CDN)
Total: ~700 Mbps ingress, varies for egress
```

### Cache Estimation
```
Frequently accessed:
- Hotel metadata: 2.5GB
- Popular room rates: 500M × 200 bytes = 100GB
- Inventory for next 90 days: 150M × 90 × 1 byte = 13.5GB
Cache hit rate target: 80%
Redis/Memcached: 150GB cluster
```

---

## 3. API Design

### Search Hotels
```
GET /api/v1/hotels/search
Query Parameters:
  - location: string (city/coordinates)
  - checkIn: date (YYYY-MM-DD)
  - checkOut: date
  - guests: integer
  - roomType: enum (single, double, suite)
  - priceMin, priceMax: integer (USD)
  - rating: decimal (3.0-5.0)
  - amenities: array (wifi, pool, parking)
  - limit: integer (default 20)
  - offset: integer (pagination)

Response 200:
{
  "hotels": [
    {
      "id": "hotel_123",
      "name": "Grand Plaza",
      "location": {"lat": 40.7128, "lng": -74.0060},
      "rating": 4.5,
      "reviewCount": 2500,
      "pricePerNight": 150,
      "availableRooms": 8,
      "amenities": ["wifi", "pool"],
      "imageUrl": "https://cdn.example.com/hotel_123.jpg",
      "description": "..."
    }
  ],
  "totalCount": 245,
  "searchId": "search_xyz789"
}
```

### Get Hotel Details
```
GET /api/v1/hotels/{hotelId}

Response 200:
{
  "id": "hotel_123",
  "name": "Grand Plaza",
  "description": "...",
  "address": "123 Main St, NYC",
  "location": {"lat": 40.7128, "lng": -74.0060},
  "rating": 4.5,
  "reviews": [
    {
      "userId": "user_456",
      "rating": 5,
      "text": "Amazing stay!",
      "date": "2026-03-10"
    }
  ],
  "rooms": [
    {
      "id": "room_789",
      "type": "double",
      "capacity": 2,
      "price": 150,
      "amenities": ["AC", "TV", "WiFi"],
      "availabilityCount": 5
    }
  ],
  "amenities": ["pool", "gym", "restaurant"],
  "checkInTime": "15:00",
  "checkOutTime": "11:00"
}
```

### Check Availability
```
GET /api/v1/hotels/{hotelId}/availability
Query Parameters:
  - checkIn: date
  - checkOut: date
  - roomType: string

Response 200:
{
  "hotelId": "hotel_123",
  "checkIn": "2026-04-01",
  "checkOut": "2026-04-05",
  "rooms": [
    {
      "id": "room_789",
      "type": "double",
      "price": 150,
      "availableCount": 3
    }
  ],
  "holdToken": "hold_abc123",
  "holdExpiresAt": "2026-03-17T14:15:00Z"
}
```

### Create Booking
```
POST /api/v1/bookings

Request:
{
  "hotelId": "hotel_123",
  "roomId": "room_789",
  "checkIn": "2026-04-01",
  "checkOut": "2026-04-05",
  "guests": [
    {
      "firstName": "John",
      "lastName": "Doe",
      "email": "john@example.com",
      "phone": "+1234567890"
    }
  ],
  "specialRequests": "Late checkout preferred",
  "holdToken": "hold_abc123",
  "paymentMethodId": "pm_xyz"
}

Response 201:
{
  "bookingId": "booking_def456",
  "status": "confirmed",
  "hotelId": "hotel_123",
  "checkIn": "2026-04-01",
  "checkOut": "2026-04-05",
  "roomType": "double",
  "totalPrice": 600,
  "tax": 60,
  "grandTotal": 660,
  "confirmationCode": "ABC123XYZ",
  "confirmationEmail": "john@example.com",
  "cancellationPolicy": "free_until_48h_before",
  "createdAt": "2026-03-17T10:00:00Z"
}
```

### Cancel Booking
```
DELETE /api/v1/bookings/{bookingId}

Request:
{
  "reason": "change of plans"
}

Response 200:
{
  "bookingId": "booking_def456",
  "status": "cancelled",
  "refundAmount": 600,
  "refundStatus": "processing",
  "refundEstimate": "3-5 business days"
}
```

---

## 4. Data Model / Schema Design

### Database Choice
**Primary: PostgreSQL** for transactional ACID guarantees (booking conflicts, inventory)
**Secondary: Elasticsearch** for fast hotel search with complex filters
**Cache: Redis** for availability cache and rate limiting
**Document Store: MongoDB** for flexible hotel metadata/reviews

### Tables

#### hotels
```sql
CREATE TABLE hotels (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  address VARCHAR(500),
  city VARCHAR(100) NOT NULL,
  country VARCHAR(100),
  latitude DECIMAL(10, 8),
  longitude DECIMAL(11, 8),
  star_rating DECIMAL(2, 1),
  check_in_time TIME,
  check_out_time TIME,
  phone VARCHAR(20),
  email VARCHAR(255),
  partner_id INT NOT NULL REFERENCES partners(id),
  status ENUM('active', 'inactive'),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(partner_id, name),
  INDEX(city, status),
  INDEX(star_rating)
);
```

#### rooms
```sql
CREATE TABLE rooms (
  id SERIAL PRIMARY KEY,
  hotel_id INT NOT NULL REFERENCES hotels(id) ON DELETE CASCADE,
  room_number VARCHAR(10),
  room_type ENUM('single', 'double', 'suite'),
  capacity INT,
  total_count INT NOT NULL,
  base_price DECIMAL(10, 2),
  currency VARCHAR(3) DEFAULT 'USD',
  amenities JSON,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(hotel_id, room_number),
  INDEX(hotel_id, room_type)
);
```

#### inventory
```sql
CREATE TABLE inventory (
  id SERIAL PRIMARY KEY,
  room_id INT NOT NULL REFERENCES rooms(id),
  date DATE NOT NULL,
  available_count INT NOT NULL,
  price DECIMAL(10, 2),
  is_blocked BOOLEAN DEFAULT FALSE,
  block_reason VARCHAR(255),
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(room_id, date),
  INDEX(room_id, date)
);
```

#### bookings
```sql
CREATE TABLE bookings (
  id SERIAL PRIMARY KEY,
  confirmation_code CHAR(10) UNIQUE,
  hotel_id INT NOT NULL REFERENCES hotels(id),
  room_id INT NOT NULL REFERENCES rooms(id),
  user_id INT NOT NULL REFERENCES users(id),
  check_in DATE NOT NULL,
  check_out DATE NOT NULL,
  number_of_guests INT,
  total_price DECIMAL(10, 2),
  tax DECIMAL(10, 2),
  status ENUM('confirmed', 'pending', 'cancelled') DEFAULT 'confirmed',
  payment_id VARCHAR(255),
  payment_status ENUM('pending', 'completed', 'failed', 'refunded'),
  refund_amount DECIMAL(10, 2),
  cancellation_policy VARCHAR(100),
  special_requests TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  cancelled_at TIMESTAMP,
  INDEX(user_id, created_at),
  INDEX(hotel_id, check_in),
  INDEX(status, created_at)
);
```

#### guests
```sql
CREATE TABLE guests (
  id SERIAL PRIMARY KEY,
  booking_id INT NOT NULL REFERENCES bookings(id) ON DELETE CASCADE,
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  email VARCHAR(255),
  phone VARCHAR(20),
  is_primary BOOLEAN DEFAULT TRUE
);
```

#### reviews
```sql
CREATE TABLE reviews (
  id SERIAL PRIMARY KEY,
  hotel_id INT NOT NULL REFERENCES hotels(id),
  user_id INT NOT NULL REFERENCES users(id),
  booking_id INT REFERENCES bookings(id),
  rating INT CHECK (rating >= 1 AND rating <= 5),
  title VARCHAR(200),
  review_text TEXT,
  helpful_count INT DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(hotel_id, user_id, booking_id),
  INDEX(hotel_id, rating, created_at)
);
```

#### hold_tokens
```sql
CREATE TABLE hold_tokens (
  id SERIAL PRIMARY KEY,
  token VARCHAR(64) UNIQUE,
  hotel_id INT NOT NULL REFERENCES hotels(id),
  room_id INT NOT NULL REFERENCES rooms(id),
  check_in DATE,
  check_out DATE,
  available_count INT,
  expires_at TIMESTAMP,
  user_id INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  used BOOLEAN DEFAULT FALSE,
  INDEX(token),
  INDEX(expires_at)
);
```

---

## 5. High-Level Design

### Architecture Diagram
```
                           ┌─────────────────┐
                           │   CDN (Images)  │
                           │   CloudFront    │
                           └────────┬────────┘
                                    │
          ┌─────────────────────────┼─────────────────────────┐
          │                         │                         │
      ┌───┴────┐            ┌──────┴───────┐         ┌────────┴──────┐
      │  Web   │            │   Mobile     │         │  Admin Portal │
      │Clients │            │   Clients    │         │   (Partners)  │
      └───┬────┘            └──────┬───────┘         └────────┬──────┘
          │                         │                         │
          └─────────────────────────┼─────────────────────────┘
                                    │ HTTPS
                    ┌───────────────┴────────────────┐
                    │                                │
            ┌───────▼────────┐          ┌────────────▼──────┐
            │  Load Balancer │          │  API Gateway      │
            │   (NGINX/ALB)  │          │  (Rate Limiting)  │
            └───────┬────────┘          └────────────┬──────┘
                    │                                │
        ┌───────────┼────────────────────────────────┼───────────┐
        │           │                                │           │
   ┌────▼────┐ ┌────▼──────┐  ┌──────────┐  ┌──────▼────┐ ┌───▼────┐
   │  Search │ │ Booking   │  │ Inventory│  │  Payment  │ │ Admin  │
   │ Service │ │ Service   │  │ Service  │  │  Service  │ │Service │
   └────┬────┘ └────┬──────┘  └──────────┘  └──────┬────┘ └───┬────┘
        │           │              │               │           │
        │           │    ┌─────────┴─────────┐    │           │
        │           │    │                   │    │           │
   ┌────▼──┐   ┌────▼──┐ │  ┌──────┐  ┌────▼─┐  │      ┌────▼──┐
   │Redis  │   │Queue  │ │  │Cache │  │Queue │  │      │Queue  │
   │Cache  │   │(RabbitMQ/SQS)│   │  │      │  │      │       │
   └───────┘   └────┬──┘ │  └──────┘  └──────┘  │      └───────┘
               │         │                   │   │
               └─────────┼───────────────────┴───┘
                         │
    ┌────────────────────┼─────────────────────┐
    │                    │                     │
┌───▼──────┐    ┌────────▼────────┐    ┌──────▼──────┐
│PostgreSQL│    │   Elasticsearch │    │   MongoDB   │
│Primary DB│    │  (Search Index) │    │ (Metadata)  │
└───┬──────┘    └────────┬────────┘    └──────┬──────┘
    │                    │                     │
    └─ Primary Replica ───┴─────────────────────┘
       (Read Replicas)

    ┌──────────────────────────────────┐
    │   Monitoring & Observability      │
    │  (Prometheus, ELK, Jaeger)       │
    └──────────────────────────────────┘
```

### Component Table

| Component | Purpose | Technology | Scale |
|-----------|---------|-----------|-------|
| Load Balancer | Distribute traffic | NGINX/AWS ALB | 100K RPS |
| Search Service | Hotel search | Go/Java | 10K RPS, <200ms |
| Booking Service | Handle bookings | Go/Java | 100K RPS |
| Inventory Service | Manage availability | Go with Redis cache | Real-time sync |
| Payment Service | Process payments | Stripe/Square integration | 10K TPS |
| Notification Service | Email/SMS | SQS + SNS/SendGrid | 100K/hour |
| Admin Service | Partner dashboard | Node.js/React | 1K concurrent |
| PostgreSQL | Transactional data | Primary + 3 replicas | 100K QPS |
| Elasticsearch | Search index | 5-node cluster | 10K QPS |
| Redis | Caching layer | Cluster mode | 150GB data |
| MongoDB | Metadata/reviews | Sharded cluster | 50M documents |
| Message Queue | Async tasks | RabbitMQ/SQS | 100K messages/sec |

### Core Workflow with Sequence Diagram

**Workflow: User searches hotels, holds room, and completes booking**

```mermaid
sequenceDiagram
    participant User
    participant API as API Gateway
    participant Search as Search Service
    participant Cache as Redis Cache
    participant ES as Elasticsearch
    participant Booking as Booking Service
    participant Inv as Inventory Service
    participant DB as PostgreSQL
    participant Pay as Payment Service
    participant Queue as Message Queue
    participant Notify as Notification Service

    User->>API: Search hotels (location, dates)
    API->>Search: Query hotels
    Search->>Cache: Check cache
    Cache-->>Search: Cache miss
    Search->>ES: Full-text search + filters
    ES-->>Search: Hotel results
    Search->>Cache: Store results (5min TTL)
    Search-->>API: Hotels list
    API-->>User: Display results

    User->>API: Check availability for hotel
    API->>Inv: Get availability (hotel_id, dates)
    Inv->>Cache: Check inventory cache
    Cache-->>Inv: Hit: cached inventory
    Inv->>DB: Lock room rows for update
    DB-->>Inv: Rows locked
    Inv->>DB: Create hold_token
    DB-->>Inv: Token created
    Inv->>Cache: Update cache
    Inv-->>API: Hold token + availability
    API-->>User: Show available rooms

    User->>API: Create booking with hold_token
    API->>Booking: POST /bookings
    Booking->>DB: START TRANSACTION
    Booking->>DB: Verify hold_token still valid
    DB-->>Booking: Token valid
    Booking->>DB: Decrement inventory
    DB-->>Booking: Inventory updated
    Booking->>Pay: Charge payment method
    Pay-->>Booking: Payment successful
    Booking->>DB: Create booking record
    DB-->>Booking: Booking ID: 456
    Booking->>DB: Mark hold_token as used
    DB-->>Booking: COMMIT
    Booking->>Cache: Invalidate availability cache
    Booking->>Queue: Enqueue confirmation email
    Booking-->>API: Booking confirmed
    API-->>User: Show confirmation

    Queue->>Notify: Process email task
    Notify->>Notify: Render email template
    Notify->>Notify: Send via SendGrid
    Notify-->>Queue: Task complete
```

### Step-by-Step Workflow

1. **Search Phase**
   - User enters location, check-in/out dates, filters
   - Search Service queries Elasticsearch with filters (price, rating, amenities)
   - Results cached in Redis (5-minute TTL)
   - Response includes searchId for tracking

2. **Availability Check Phase**
   - User clicks on hotel to view details
   - Inventory Service locks relevant room rows in PostgreSQL
   - Checks availability for requested date range
   - If available, generates hold_token (5-minute expiration)
   - Holds inventory count (prevents overbooking)
   - Returns room options with hold_token

3. **Booking Phase**
   - User fills guest details and payment method
   - Client submits booking request with hold_token
   - Booking Service starts database transaction
   - Validates hold_token still active and inventory still available
   - Charges payment via Stripe/Square
   - Creates booking record with status='confirmed'
   - Decrements inventory count
   - Marks hold_token as used
   - Commits transaction (ACID guarantee)

4. **Confirmation Phase**
   - Booking Service enqueues confirmation email task
   - Invalidates inventory cache for that hotel
   - Returns bookingId and confirmation code to user
   - Notification Service asynchronously sends email/SMS
   - Admin receives notification to process check-in

---

## 6. Deep Dive

### 6.1 Inventory Management & Concurrency Control

**Challenge**: Prevent overbooking with concurrent bookings

| Approach | Pros | Cons | Best For |
|----------|------|------|----------|
| **Pessimistic Locking (Row Lock)** | Prevents all conflicts, ACID guaranteed | Higher latency, reduced throughput | Critical inventory |
| **Hold Tokens (5-min grace)** | Low latency, good UX | Complexity, potential false availability | Normal bookings |
| **Optimistic Locking (Version)** | High throughput | Retry complexity, eventual consistency | High volume, retry-friendly |
| **Distributed Transactions** | Strong consistency | Complex, slow (2-phase commit) | Multi-DB scenarios |

**Chosen: Hybrid - Pessimistic Lock + Hold Tokens**

```sql
-- Get availability with row lock
BEGIN TRANSACTION ISOLATION LEVEL SERIALIZABLE;
  SELECT available_count
  FROM inventory
  WHERE room_id = $1 AND date BETWEEN $2 AND $3
  FOR UPDATE;  -- Locks rows until transaction ends

  -- Check if available_count > 0 for all dates
  IF available > 0 FOR ALL dates THEN
    UPDATE inventory
    SET available_count = available_count - 1
    WHERE room_id = $1 AND date BETWEEN $2 AND $3;

    INSERT INTO hold_tokens VALUES (...);
    COMMIT;
  ELSE
    ROLLBACK;
  END IF;
```

**Impact**:
- Prevents race conditions completely
- Lock duration: <100ms (quick decision)
- Throughput: ~1000 bookings/second per DB node
- Scales to 100K RPS with 100 DB instances (sharded by hotel_id)

---

### 6.2 Search Optimization with Elasticsearch

**Challenge**: Support complex filters (price, rating, amenities, location) with <200ms response

| Index Strategy | Pros | Cons | Use Case |
|---|---|---|---|
| **Single flat index** | Simple queries | Inefficient for nested filters | Early stage |
| **Nested amenities index** | Query flexibility | Slower aggregations | Real implementation |
| **Separate indexes** (by region) | Fast searches | Management overhead | Scale-out |
| **Denormalized documents** | Simple, fast | Data duplication | Our choice |

**Chosen: Denormalized documents with geo-spatial indexing**

```json
{
  "mappings": {
    "properties": {
      "id": { "type": "keyword" },
      "name": { "type": "text", "analyzer": "standard" },
      "location": { "type": "geo_point" },
      "city": { "type": "keyword" },
      "rating": { "type": "float" },
      "price_min": { "type": "float" },
      "price_max": { "type": "float" },
      "amenities": {
        "type": "keyword",
        "eager_global_ordinals": true
      },
      "room_types": { "type": "keyword" },
      "availability_count": { "type": "integer" },
      "indexed_at": { "type": "date" }
    }
  }
}
```

**Query with caching**:
```javascript
// Pseudo-code
const searchKey = sha256(location, dates, filters);
const cached = redis.get(searchKey);
if (cached) return cached;

const results = elasticsearch.search({
  index: "hotels",
  query: {
    bool: {
      must: [
        { match: { city: location } },
        { range: { rating: { gte: minRating } } },
        { range: { price_min: { lte: maxPrice } } }
      ],
      filter: [
        { terms: { amenities: filterAmenities } }
      ]
    }
  },
  aggs: {
    avg_price: { avg: { field: "price_min" } }
  },
  size: 20
});

redis.setex(searchKey, 300, results);  // 5-min cache
return results;
```

**Performance**:
- Single query: 50-100ms (Elasticsearch)
- Cache hit: 5-10ms (Redis)
- 80% cache hit rate = avg 20ms
- Meets 200ms SLA with margin

---

### 6.3 Payment Processing & Idempotency

**Challenge**: Ensure exactly-once payment processing despite network failures

| Strategy | Pros | Cons | Trade-off |
|----------|------|------|----------|
| **Naive retry** | Simple | Charges twice | Unacceptable |
| **Idempotency Key** | Atomic, provider-native | Requires provider support | Our choice |
| **State machine** | Explicit control | Complex, error-prone | Alternative |
| **Distributed transactions** | ACID | Slow, complex | Overkill |

**Chosen: Idempotency Keys with Stripe**

```python
def create_booking(request, hold_token):
    booking_id = generate_uuid()
    idempotency_key = f"booking_{booking_id}_{user_id}"

    try:
        payment = stripe.Charge.create(
            amount=total_price * 100,  # cents
            currency='usd',
            source=payment_method_id,
            idempotency_key=idempotency_key  # Stripe deduplicates
        )

        db.bookings.insert({
            'id': booking_id,
            'payment_id': payment['id'],
            'status': 'confirmed'
        })
        return booking_id

    except StripeError as e:
        # Stripe already charged? Check idempotency
        existing = stripe.Charge.list(
            idempotency_key=idempotency_key
        )
        if existing:
            # Use existing charge, idempotent success
            return create_booking_from_charge(existing[0])
        else:
            # Actual error, log and retry
            queue.enqueue('retry_booking', request)
            raise
```

**Benefits**:
- Automatic deduplication by Stripe
- Safe to retry without side effects
- Network failures handled transparently
- Booking ID = idempotency key = payment tracking

---

## 7. Scalability & Performance

### Horizontal Scaling Strategy

**Search Layer**
```
- Scale search service by load balancer across 20+ instances
- Elasticsearch cluster: 9 nodes (3 master, 6 data)
- Index sharding: 5 shards per index (1 replica)
- Auto-scaling: Scale up when p99 latency > 150ms
- Cache layer: Redis cluster with 10 nodes, 16GB each = 160GB
```

**Booking Layer**
```
- Booking service: 50+ instances (load balanced)
- Bottleneck: Database transactions
- Solution: Horizontal sharding by hotel_id
  - 100 database shards (hash(hotel_id) % 100)
  - 3 replicas per shard = 300 total DB instances
  - Each shard handles 1000 bookings/second
  - Total: 100K bookings/second capacity
```

**Inventory Cache**
```
- Redis Cluster Mode: 10 nodes
- Consistent hashing by hotel_id
- Replication factor: 2
- Eviction policy: LRU when cache fills
- TTL on inventory: 5 minutes (auto-refresh)
```

### Optimization Techniques

**Database**
- Connection pooling: PgBouncer, 100 connections per app
- Query optimization: Composite indexes on (hotel_id, date)
- Batch processing: Insert 1000 bookings with single query
- Read replicas: 3 replicas per primary for reporting

**Search**
- Async indexing: Index updates batched every 30 seconds
- Bloom filter: Pre-filter non-existent hotels (memory-efficient)
- Bulk indexing: 1000 docs per bulk request

**API**
- Compression: gzip responses (50% reduction)
- Pagination: Cursor-based (faster than offset)
- Lazy loading: Images load on-demand

---

## 8. Reliability & Fault Tolerance

### Failure Scenarios

| Scenario | Impact | Detection | Recovery |
|----------|--------|-----------|----------|
| **DB node down** | 1/3 RPS on shard | Health check fail | Auto-failover to replica (5s) |
| **Redis cluster node down** | Cache miss spike | Node disconnect | Consistent hashing redistributes |
| **Payment API down** | Booking requests fail | 503 response | Exponential backoff + queue |
| **Elasticsearch cluster down** | Search unavailable | Cluster status check | Fallback to Redis search cache |
| **Network partition** | Split brain risk | Heartbeat timeout | Primary DB wins (30s quorum) |
| **Booking double-charge** | Payment duplicate | Idempotency mismatch | Detect via stripe, manual refund |
| **Inventory corrupt** | Overbooking | Nightly audit | Audit report + manual correction |

### Data Durability & Consistency

**PostgreSQL**
- Write-Ahead Logging (WAL): All writes persist before acknowledge
- Synchronous replication: Wait for replica ack before commit
- Point-in-time recovery: 30-day backup retention
- RTO: 5 minutes (promote replica to primary)
- RPO: 0 seconds (synchronous)

**Backup Strategy**
```
- Continuous WAL archiving to S3
- Daily snapshots to S3 (full backup)
- Weekly cross-region backup copies
- Monthly cold storage backup (Glacier)
- Recovery test: weekly restore from backup
```

### Availability

**Target SLA: 99.99% uptime**

```
Availability components:
- Load balancer: 99.95% (multi-AZ)
- API servers: 99.95% (auto-scaling)
- Database: 99.99% (multi-region + sync replica)
- Elasticsearch: 99.95% (cluster)
- Redis: 99.95% (cluster mode)

Combined: 99.99% × 99.99% × 99.95% × 99.95% × 99.95% ≈ 99.83%
Better via redundancy: 99.99%

Downtime allowed: 52 minutes/year
```

---

## 9. Monitoring & Observability

### Key Metrics

| Metric | Target | Alert Threshold | Tool |
|--------|--------|-----------------|------|
| **Search p99 latency** | <200ms | >500ms | Prometheus |
| **Booking p99 latency** | <500ms | >1000ms | Prometheus |
| **Booking error rate** | <0.1% | >0.5% | Prometheus |
| **DB transaction time** | <100ms | >500ms | Datadog |
| **Cache hit ratio** | >80% | <70% | Redis INFO |
| **Elasticsearch query time** | <100ms | >200ms | Elasticsearch metrics |
| **Payment success rate** | >99.5% | <99% | Stripe webhook |
| **Queue depth** | <1000 msgs | >5000 | RabbitMQ |
| **Disk usage (DB)** | 60% | >85% | Node exporter |
| **Memory usage (Redis)** | 70% | >90% | Redis info |
| **Booking RPS** | 1.15K avg | >2K (p99) | Custom counters |

### Logging & Tracing

**Structured Logging**
```json
{
  "timestamp": "2026-03-17T10:30:45Z",
  "service": "booking-service",
  "level": "info",
  "request_id": "req_abc123",
  "user_id": "user_456",
  "event": "booking_confirmed",
  "booking_id": "booking_789",
  "hotel_id": "hotel_123",
  "price": 660,
  "duration_ms": 245
}
```

**Distributed Tracing (Jaeger)**
```
Search request trace:
  search-service (entry) 120ms
    └─ elasticsearch query 95ms
    └─ cache write 5ms
  api-gateway 8ms (overhead)
```

**Log Aggregation**
- ELK Stack: Elasticsearch for logs, Kibana for dashboards
- Log retention: 30 days hot, 1 year cold (S3)
- Real-time alerts on error spikes (>1% error rate)

---

## 10. Trade-offs & Alternatives

| Decision | Choice | Rationale | Alternative |
|----------|--------|-----------|-------------|
| **Database for bookings** | PostgreSQL (ACID) | Prevent overbooking | MongoDB (eventual consistency, wrong for this) |
| **Search index** | Elasticsearch | Complex filters + geo | Manual SQL queries (slow) |
| **Cache layer** | Redis | In-memory, fast | Memcached (no data structure variety) |
| **Concurrency control** | Pessimistic locking | Zero overbooking | Optimistic (requires retry logic) |
| **Payment provider** | Stripe | Idempotency + SDKs | Custom integration (risky) |
| **Notification queue** | RabbitMQ | Durability, routing | SQS (vendor lock-in) |
| **Sharding key** | hotel_id | Balanced distribution | user_id (hot hotels bottleneck) |
| **Session storage** | Redis | Speed | Database (slower) |

---

## 11. Summary

The Hotel Reservation System is designed to handle 10M DAU with 100K bookings per second during peak, ensuring zero overbooking through ACID transactions and pessimistic locking on PostgreSQL. Search functionality leverages Elasticsearch with Redis caching to keep response times below 200ms. The system uses a hybrid approach: PostgreSQL for transactional consistency, Elasticsearch for complex search, and Redis for high-speed caching. Horizontal sharding by hotel_id enables the booking service to scale to 100K RPS. Payment processing uses Stripe's idempotency keys for exactly-once guarantees. The architecture targets 99.99% availability with multi-region redundancy, synchronous replication, and automated failover.

---

## 12. References

- PostgreSQL Official Documentation: https://www.postgresql.org/docs/current/
- Elasticsearch Guide: https://www.elastic.co/guide/en/elasticsearch/reference/current/
- Redis Design Philosophy: https://redis.io/
- Stripe Idempotency Guide: https://stripe.com/docs/api/idempotent_requests
- High Performance MySQL by Baron Schwartz (transaction isolation)
- Designing Data-Intensive Applications by Martin Kleppmann (consistency models)
- AWS Well-Architected Framework: https://aws.amazon.com/architecture/well-architected/
